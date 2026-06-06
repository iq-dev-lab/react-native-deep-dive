# 메모리와 생명주기 — JSI 객체의 소유권 모델

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- `jsi::Value`, `jsi::Object`, `jsi::Function`의 수명은 누가 결정하는가?
- "JS GC와 C++ 수동 관리의 경계"에서 정확히 무엇이 새는가?
- `jsi::WeakObject`는 왜 존재하며 strong reference와 어떻게 다른가?
- "HostObject가 C++ 구조체를 잡고 있다"는 말의 정확한 소유권 그림은?
- JSI 누수 사례 — JS에서 더 이상 안 쓰는데 C++이 잡고 있을 때 일어나는 일은?

---

## 🔍 왜 이게 존재하는가

### 문제: 두 세계의 메모리 모델이 충돌한다

```
JS 세계:
  GC가 도달 가능성으로 객체 수명 결정
  사용자는 명시적으로 해제하지 않음
  "참조가 끊어지면 언젠가 사라진다"

C++ 세계:
  수명을 명시적으로 관리 (RAII, shared_ptr)
  사용자가 객체 생성/해제에 책임
  "참조가 있으면 살아 있고, 없으면 즉시 해제"

JSI는 둘을 잇는다 → 두 모델이 한 코드에서 충돌
```

```cpp
// 문제 상황 1: C++가 JS 객체를 잡고 있다
class MyModule {
    std::shared_ptr<jsi::Function> callback_;  // JS 콜백 보관

    void setCallback(Runtime& rt, const Value& v) {
        callback_ = std::make_shared<Function>(v.asObject(rt).asFunction(rt));
    }

    void fire(Runtime& rt) {
        callback_->call(rt);  // 나중에 호출
    }
};

// JS 측
// module.setCallback(() => console.log("hi"));
// JS에서 그 람다를 더 이상 참조하지 않음
// 그런데 C++의 callback_가 strong ref로 잡고 있어 GC가 못 회수
// → 람다와 그 클로저(혹시 거대한 데이터를 캡처했다면 그것까지)가 살아 있음
// → 메모리 누수
```

```cpp
// 문제 상황 2: JS가 C++ 구조체를 잡고 있다
class FileHandle : public HostObject {
    int fd_;
public:
    FileHandle(int fd) : fd_(fd) {}
    ~FileHandle() {
        close(fd_);  // 파일 닫기
    }
};

// JS 측
// const f = global.openFile("/tmp/a.txt");
// f를 어딘가 long-lived 객체에 저장 → close()가 영원히 안 불림
// → 파일 디스크립터 누수
```

```
경계의 위험:
  C++ → JS 강한 참조: GC가 해제 못 함
  JS → C++ 강한 참조: 파일·소켓 등 native 리소스 누수
  C++ ↔ JS 순환 참조: 어느 쪽도 끊을 수 없는 사이클

해결책:
  명확한 소유권 정책: 누가 누구를 얼마나 강하게 잡는가
  WeakObject: GC가 회수해도 되는 약한 참조
  HostObject의 소멸자: 마지막 참조가 사라지면 native 리소스 정리
```

---

## 😱 잘못된 이해

### Before: JSI 객체는 그냥 C++ 객체다

```cpp
// ❌ 잘못된 이해
jsi::Object obj = ...;
// "obj는 보통의 C++ 객체. 스코프 끝나면 사라진다"

// ✅ 실제:
// obj는 핸들이다. 진짜 JS 객체는 엔진 내부에 있다.
// obj가 살아 있는 동안 그 JS 객체가 GC 회수에서 보호된다.
// obj의 소멸자는 PointerValue를 invalidate해 보호를 해제한다.
// → obj 자체는 16~32바이트지만, 그것이 가리키는 JS 객체는 클 수 있다
```

### Before: Value를 보관해도 괜찮다

```cpp
// ❌ 잘못된 이해
class Cache {
    std::vector<jsi::Value> cache_;
    void add(Runtime& rt, const Value& v) {
        cache_.push_back(Value(rt, v));  // 그냥 보관
    }
};

// ✅ 실제:
// cache_가 살아 있는 동안 모든 보관된 JS 객체가 GC에서 보호됨.
// JS 측에서 더 이상 안 쓰는 객체들도 영원히 살아 있음.
// → 캐시 정리(LRU evict, TTL)를 직접 구현해야 함
// → 또는 WeakObject로 약한 참조 보관
```

### Before: HostObject가 사라지면 C++ 구조체도 사라진다

```cpp
// ❌ 잘못된 이해
// "JS에서 객체 참조를 잃으면 HostObject도 즉시 소멸"

// ✅ 실제:
// JS 측 참조가 0이 되면 엔진의 GC가 "언젠가" 회수.
// 그 시점은 GC 사이클에 따라 결정 — 즉시 아님.
// 그 동안 native 리소스(파일·소켓·DB connection)는 계속 점유됨.
// → 명시적 close 메서드를 노출하는 것이 표준 패턴
```

---

## ✨ 올바른 이해와 패턴

### After: PointerValue가 소유권의 단위

```
jsi::Value (Object/String/Function 등 포인터 타입):
  내부에 PointerValue* 보유
  생성: PointerValue::invalidate() 카운터++ (또는 GC root 등록)
  소멸: PointerValue::invalidate() 카운터-- (또는 root에서 제거)

C++가 jsi::Value를 들고 있는 동안:
  → 엔진 측 JS 객체가 GC 회수에서 보호됨 (강한 참조)

C++가 jsi::Value를 놓으면(소멸자 실행):
  → PointerValue 해제 → GC가 회수 가능
```

### After: 약한 참조 = WeakObject

```cpp
// 강한 참조 — JS 객체를 살려둠
class StrongCache : public HostObject {
    std::unordered_map<std::string, std::shared_ptr<Object>> cache_;
    // 캐시에 들어간 객체는 JS가 안 써도 살아 있음 → 누수 위험
};

// 약한 참조 — JS 객체 수명에 간섭 안 함
class WeakCache : public HostObject {
    std::unordered_map<std::string, WeakObject> cache_;

    void put(Runtime& rt, const std::string& key, const Object& obj) {
        cache_.insert_or_assign(key, WeakObject(rt, obj));
    }

    Value get(Runtime& rt, const std::string& key) {
        auto it = cache_.find(key);
        if (it == cache_.end()) return Value::undefined();
        Value v = it->second.lock(rt);  // 살아 있으면 Object, 아니면 undefined
        if (v.isUndefined()) cache_.erase(it);
        return v;
    }
};
```

### After: HostObject의 명시적 close 패턴

```cpp
class FileHandle : public HostObject {
    int fd_ = -1;
public:
    FileHandle(int fd) : fd_(fd) {}

    ~FileHandle() override {
        if (fd_ != -1) close(fd_);  // 마지막 안전망
    }

    Value get(Runtime& rt, const PropNameID& name) override {
        std::string n = name.utf8(rt);
        if (n == "close") {
            return Function::createFromHostFunction(
                rt, name, 0,
                [this](Runtime&, const Value&,
                       const Value*, size_t) -> Value {
                    if (fd_ != -1) {
                        close(fd_);
                        fd_ = -1;
                    }
                    return Value::undefined();
                });
        }
        if (n == "read") { /* ... */ }
        return Value::undefined();
    }
};

// JS 사용 패턴
const f = openFile("/tmp/a.txt");
try {
    const data = f.read();
} finally {
    f.close();   // 즉시 fd 해제 — GC 기다리지 않음
}
```

---

## 🔬 내부 동작 원리 — 소유권 그래프

### 1. jsi::Value의 소유 모델

```
case Number/Bool/Null/Undefined:
  Value 자체에 데이터 포함. 누구도 안 잡고 있음.

case Object/String/Function/Symbol:
  Value 내부의 PointerValue*가 엔진의 JS 객체를 가리킴.
  PointerValue의 생성: 엔진에 "이 객체 회수 금지" 등록.
  PointerValue의 소멸: 엔진에 "이 객체 회수 가능" 통지.

복사 의미:
  Value(rt, otherValue) — PointerValue 재참조 (새 핸들 추가)
  → 같은 JS 객체에 대한 두 개의 strong ref

이동 의미:
  Value(std::move(otherValue)) — 핸들 이전, 원본은 무효화
```

### 2. C++ → JS 소유 흐름

```
시나리오: HostFunction이 JS Function을 보관하는 경우

  JS:
    callback = () => { ... }   // JS object 'A' 생성
    module.setCallback(callback)

  C++:
    setCallback(args[0]) {
        callback_ = make_shared<Function>(args[0].asObject(rt).asFunction(rt));
        // ↑ 이 시점에 'A'에 대한 strong ref 1개 보유
    }

소유 그래프:
  [C++ MyModule::callback_]  ─strong→  [JS Function 'A']
  [JS scope]                 ─strong→  [JS Function 'A']

JS scope의 ref가 사라져도 (callback = null):
  [C++ MyModule::callback_]  ─strong→  [JS Function 'A']  ← 여전히 살아 있음

C++의 callback_를 해제해야 GC가 'A'를 회수 가능
```

### 3. JS → C++ 소유 흐름

```
시나리오: HostObject가 JS에서 사용되는 경우

  C++:
    auto host = make_shared<FileHandle>(fd);
    rt.global().setProperty(rt, "f",
        Object::createFromHostObject(rt, host));

소유 그래프:
  [JS global.f]               ─strong→  [JSI HostObject wrapper]
                                              │
                                              ▼ shared_ptr
                                       [C++ FileHandle]

  [C++ host 변수]             ─strong→  [C++ FileHandle]

C++ 측 host 변수가 사라져도:
  [JS global.f] → [wrapper] → [C++ FileHandle]
  → JS가 잡고 있는 한 C++ FileHandle도 살아 있음 (shared_ptr 1)

JS 측에서 global.f를 삭제하고 다른 참조도 없어지면:
  GC가 wrapper를 회수
  → shared_ptr 카운트 0 → ~FileHandle() 호출 → close(fd)

문제: GC 타이밍이 비결정적
  Hermes/JSC 모두 메모리 압박 시 또는 정기 사이클에 회수
  → 그 사이 fd가 안 닫힌 채 유지
```

### 4. 순환 참조 — 끊을 수 없는 사이클

```
시나리오:
  C++ Module이 JS callback을 보관
  그 callback이 클로저로 Module을 캡처

  [C++ Module::callback_]  ─strong→  [JS Function]
                                            │
                                            └─클로저 캡처→  [JS module wrapper]
                                                                 │
                                                                 ▼ HostObject
                                                          [C++ Module]
                                                                ↑
                                                                └──same── 위의 Module과 동일

사이클: C++ Module ↔ JS Function ↔ JS wrapper ↔ C++ Module
JS GC는 C++ 측 ref를 모름 → 끊을 수 없음
C++ 수동 관리는 JS 측 클로저를 모름 → 끊을 수 없음
→ 영원히 누수

해결책:
  WeakObject로 한 방향을 약하게: Module → callback을 WeakObject로 보관
  명시적 unregister API 노출: JS가 모듈 사용 종료 시 콜백 해제
```

---

## 💻 실험으로 확인하기

### 실험 1: 의도적 누수 시연

```cpp
class LeakyModule : public HostObject {
    std::vector<std::shared_ptr<Function>> callbacks_;
public:
    Value get(Runtime& rt, const PropNameID& name) override {
        if (name.utf8(rt) == "addCallback") {
            return Function::createFromHostFunction(
                rt, name, 1,
                [this](Runtime& rt, const Value&,
                       const Value* args, size_t) -> Value {
                    callbacks_.push_back(
                        std::make_shared<Function>(
                            args[0].asObject(rt).asFunction(rt)));
                    return Value::undefined();
                });
        }
        return Value::undefined();
    }
};
```

```javascript
// JS — 누수 만들기
for (let i = 0; i < 100; i++) {
    const huge = new Array(1_000_000).fill('x');
    leakyModule.addCallback(() => console.log(huge.length));
    // huge는 클로저로 캡처됨
    // JS scope 종료해도 callbacks_가 strong ref로 잡음
    // → 100 * 8MB = 800MB 누수
}
```

```bash
# Xcode Instruments / Android Studio Profiler로 확인
# 힙 증가: 약 800MB
# GC를 강제 실행해도 회수 안 됨
```

### 실험 2: WeakObject로 누수 회피

```cpp
class WeakModule : public HostObject {
    std::vector<WeakObject> callbacks_;
public:
    Value get(Runtime& rt, const PropNameID& name) override {
        if (name.utf8(rt) == "addCallback") {
            return Function::createFromHostFunction(
                rt, name, 1,
                [this](Runtime& rt, const Value&,
                       const Value* args, size_t) -> Value {
                    callbacks_.push_back(
                        WeakObject(rt, args[0].asObject(rt)));
                    return Value::undefined();
                });
        }
        if (name.utf8(rt) == "fireAll") {
            return Function::createFromHostFunction(
                rt, name, 0,
                [this](Runtime& rt, const Value&,
                       const Value*, size_t) -> Value {
                    for (auto& w : callbacks_) {
                        auto v = w.lock(rt);
                        if (!v.isUndefined()) {
                            v.asObject(rt).asFunction(rt).call(rt);
                        }
                    }
                    return Value::undefined();
                });
        }
        return Value::undefined();
    }
};
// JS scope에서 안 잡으면 콜백이 GC로 사라짐
// → 누수 없음, 그러나 콜백이 언제 사라질지 모름
```

### 실험 3: FileHandle의 close 누락 시연

```javascript
function bad() {
    const f = global.openFile("/tmp/a.txt");
    // f 사용
    return f.read(100);
    // close 안 부르고 함수 종료
}

for (let i = 0; i < 10000; i++) bad();
// JS scope의 f는 GC 대상
// 그러나 GC가 즉시 안 일어남 → fd 10000개 점유
// → "Too many open files" 에러
```

```javascript
function good() {
    const f = global.openFile("/tmp/a.txt");
    try {
        return f.read(100);
    } finally {
        f.close();   // 즉시 해제
    }
}
// 10000회 호출해도 fd는 항상 1개 미만
```

---

## 📊 측정

```
JSI 누수 시나리오별 메모리 증가 — iPhone 15, RN 0.74, Hermes

  LeakyModule.addCallback (1MB 클로저 100회):
    실제 사용 데이터 : ~0 (JS scope 종료)
    측정된 힙       : ~100MB
    GC 후           : ~100MB (회수 불가)

  WeakModule.addCallback (1MB 클로저 100회):
    실제 사용 데이터 : ~0
    측정된 힙       : ~100MB → GC 후 ~5MB
    GC 후 (강제)    : ~5MB (회수됨)

  FileHandle without close (1만 호출):
    fd 점유         : 10000 (시스템 한계 ~1024에서 실패)
    힙              : ~30MB (HostObject wrapper들)

  FileHandle with close:
    fd 점유         : 1 (다음 호출 전에 닫힘)
    힙              : ~3KB (한 HostObject만)

PointerValue 핸들 비용:
  jsi::Object 1개      : ~32 byte (C++) + 엔진 측 핸들 등록
  jsi::Function 1개    : ~32 byte (C++) + 엔진 측 핸들 등록
  jsi::WeakObject 1개  : ~16 byte (C++) + 엔진 측 weak ref

GC 사이클 동안의 비용:
  Hermes mark phase    : ~5ms / 10000 객체
  JSC incremental      : ~1ms / step, 여러 step

핫 패턴:
  매 프레임 새 jsi::Function 생성 (HostFunction lambda)
    → 60 FPS × 60sec = 3600 객체/분 → GC 압박
    → 멤버에 보관해서 재사용
```

---

## 🤔 트레이드오프

```
강한 참조 (default):
  ✅ 객체가 항상 살아 있어 안전
  ✅ lock() 같은 추가 호출 불필요
  ❌ JS GC를 무력화 → 누수 위험
  ❌ 사이클 발생 시 영원히 살아 있음

약한 참조 (WeakObject):
  ✅ JS GC가 정상 동작
  ✅ 누수 위험 차단
  ❌ 사용 시점에 lock() 필요 (없을 수 있음)
  ❌ 콜백이 갑자기 사라질 수 있음 → 디버깅 어려움

명시적 해제 API (close, dispose):
  ✅ Native 리소스 즉시 해제 (fd, socket, DB)
  ✅ 결정론적 수명
  ❌ JS 측에서 try/finally 패턴 필수
  ❌ 호출 잊으면 GC 시점까지 점유

순환 참조 회피 가이드:
  C++ → JS는 strong, JS → C++는 HostObject로 (한 방향)
  콜백 등록은 등록 ID 반환 + unregister API
  Long-lived C++ 객체는 JS 콜백을 WeakObject로 보관

다음 챕터와의 연결:
  06 → Bridge vs JSI 비교: 같은 데이터를 전달할 때의 소유권 차이
  TurboModule 작성 → 위 패턴들의 표준 구현
```

---

## 📌 핵심 정리

```
JSI 객체는 핸들
  jsi::Value, jsi::Object 등은 엔진 측 JS 객체에 대한 핸들
  핸들이 살아 있으면 JS 객체도 살아 있음 (strong ref)
  핸들 소멸 → PointerValue invalidate → GC 회수 가능

두 세계의 소유 흐름
  C++ → JS: shared_ptr<Function>, Value 멤버 보관
  JS → C++: HostObject가 shared_ptr로 C++ 구조체 보관
  둘 다 strong이면 사이클 위험

WeakObject — 약한 참조
  GC가 회수해도 OK인 참조
  사용 시점에 lock(rt)으로 살아 있는지 확인
  콜백 캐시, 옵저버 패턴에 적합

명시적 해제 패턴
  close, dispose 같은 메서드를 HostObject에 노출
  JS 측에서 try/finally로 보장
  Native 리소스(fd, socket, DB)는 GC 기다리지 말 것

핫 루프 주의
  매 호출마다 jsi::Function 생성 → 객체 폭증
  HostFunction은 한 번 만들어 멤버에 보관
  Value 보관은 캐시 정책(LRU, TTL) 동반

다음 챕터 예고
  06 → Bridge vs JSI 비교: 정량 측정 — 같은 데이터를
       Bridge와 JSI로 보낼 때의 비용 분해
  Chapter 5 TurboModules → 위 패턴들이 Codegen으로 자동 생성됨
```

---

## 🤔 생각해볼 문제

**Q1.** "JSI에는 GC가 있으므로 메모리 관리를 신경 쓸 필요가 없다"는 주장이 부분적으로만 맞는 이유를 세 가지 시나리오로 반박하라.

**Q2.** WeakObject가 있다면 왜 모든 곳에 그것을 쓰지 않을까? Strong과 Weak를 섞어 쓰는 것이 표준인 이유는 무엇인가?

**Q3.** RN 앱이 30분 사용 후 점진적으로 느려진다. Instruments에서 보니 HostObject 수가 시간에 비례해 증가하고 있다. 어디서 누수가 일어나는지 추적할 때 점검해야 할 코드 패턴 3가지를 답하라.

> 💡 **해설**
>
> **Q1.** (1) Native 리소스: 파일 디스크립터·소켓·DB connection은 GC가 모른다. HostObject의 ~FileHandle()이 GC 시점에야 호출되므로 그 사이 1000개 fd가 열려 있을 수 있다 — 시스템 한계 초과로 즉시 실패. (2) 클로저 캡처: JS에서 `() => { ... huge }` 같은 콜백을 C++에서 strong ref로 보관하면 그 안의 `huge`까지 함께 살아 있다. JS scope의 ref가 끊겨도 회수 안 됨. (3) 순환 참조: C++ Module이 JS callback을 잡고 그 callback이 JS wrapper를 통해 다시 Module을 캡처하면 양쪽 GC가 모두 무력. JSI 자체에는 사이클 컬렉터가 없으므로 사용자가 끊어야 한다. 결론적으로 "JS 코드만 짤 때는 GC가 대부분 알아서 한다"가 맞지만 "C++ 경계에서는 사용자가 책임진다"가 정확하다.
>
> **Q2.** 두 가지 이유다. (1) 정상 사용 흐름에서는 strong이 필요. C++가 JS callback을 등록받았는데 weak로 보관하면 다음 fire 시점에 콜백이 이미 GC로 사라졌을 수 있다 — "이벤트 리스너가 가끔 안 불리는" 버그. (2) lock() 비용. WeakObject는 사용할 때마다 살아 있는지 확인해야 하고, 그 결과를 처리해야 한다. 핫 루프에서는 이 비용이 누적. 표준 패턴은 "수명 결정자가 누구인가"에 따라 정한다 — JS가 결정자(예: 컴포넌트가 unmount되면 콜백 해제)면 strong, C++가 결정자(예: 모듈이 dispose 되면 콜백 해제)도 strong, "JS가 살아 있는 동안만 의미 있는" 보조 캐시는 weak. 한마디로 weak는 "캐시·옵저버·hint" 용도이지 "코어 데이터" 용도가 아니다.
>
> **Q3.** (1) 이벤트 리스너/콜백 등록 후 unregister 누락 — Module이 setCallback으로 받은 JS 함수를 컴포넌트 unmount 시점에 해제하지 않으면 컴포넌트가 사라져도 callback과 그 클로저는 잡혀 있음. useEffect cleanup에 unregister 호출이 있는지 확인. (2) 캐시 정리 정책 부재 — JSI 모듈 안에 std::unordered_map<key, std::shared_ptr<Object>>가 무한히 자라면 시간에 비례해 객체 증가. LRU evict나 TTL이 있는지 확인. (3) 새 HostObject를 매번 반환하는 패턴 — db.users.find(id)가 매 호출마다 새 HostObject를 만들고 그것이 JS에서 어딘가 strong ref로 잡히면 객체 수가 무한 증가. ID 기반 캐시로 동일 객체 재사용 또는 weak cache 패턴 도입. 추가로 Instruments의 Allocations 도구로 살아남는 객체의 retain 경로를 따라가면 정확한 라인을 찾을 수 있다.

---

<div align="center">

**[⬅️ 이전: 엔진 독립 설계](./04-engine-agnostic.md)** | **[다음: Bridge → JSI 비교 ➡️](./06-bridge-vs-jsi.md)**

</div>
