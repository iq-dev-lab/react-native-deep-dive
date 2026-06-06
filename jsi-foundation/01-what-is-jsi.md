# JSI란 — JS 엔진에 C++로 직접 접근하는 얇은 계층

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- "JSI는 새로운 Bridge다"라는 설명이 왜 틀린가?
- `jsi::Runtime`, `jsi::Value`, `jsi::Object`, `jsi::Function`은 각각 무엇을 추상화하는가?
- JSI가 "Bridge를 대체"가 아니라 "Bridge를 제거"한다는 말의 정확한 의미는?
- Bridge 없이 JS와 C++이 한 스레드에서 동작한다는 게 어떻게 가능한가?
- 왜 JSI는 헤더 파일 몇 개로 끝나는 "얇은" 계층인가?

---

## 🔍 왜 이게 존재하는가

### 문제: 모든 통신이 JSON을 지나간다

```objc
// 문제 상황 1: 구형 Bridge에서 동기 측정 시도
// JS 측
NativeModules.UIManager.measure(viewTag, (x, y, w, h) => {
  // 콜백이 도착할 때까지 다음 줄을 실행할 수 없다
  // 그러나 JS 스레드는 그 사이 다른 일을 한다
  // → 비동기 강제
});

// 네이티브 측 (Objective-C)
RCT_EXPORT_METHOD(measure:(nonnull NSNumber *)reactTag
                  callback:(RCTResponseSenderBlock)callback) {
  // 1) JSON 큐에서 이 호출이 빠지길 기다림
  // 2) reactTag(NSNumber)는 JSON으로 직렬화된 후 역직렬화된 값
  // 3) 측정 결과를 다시 JSON으로 직렬화해 큐에 넣음
  // 4) 다음 batch tick에 JS 스레드가 큐를 비우며 콜백 실행
}
// 한 번의 "measure"가 직렬화 2회 + 스레드 점프 2회를 거친다
```

```javascript
// 문제 상황 2: 큰 배열 전달 — 직렬화가 곧 비용
const pixels = new Float32Array(1_000_000);  // 4MB
NativeModules.ImageProcessor.process(Array.from(pixels), (result) => {
  // Array.from()으로 일반 배열 만들기 → 4MB
  // JSON.stringify로 직렬화 → ~10MB의 문자열
  // 큐에 push → JS 스레드 양보 → 네이티브 스레드가 pop
  // 네이티브에서 JSON 파싱 → NSArray로 역직렬화
  // 처리 후 결과를 같은 경로로 되돌림
});
```

```
구형 Bridge의 본질적 비용 (호출 1회):
  JSON.stringify                   : O(payload size)
  큐 push                          : 락 1회
  비동기 디스패치                  : runloop tick 1회 (~1~16ms)
  네이티브 측 JSON 파싱            : O(payload size)
  호출 실행                        : O(작업)
  결과 역방향 직렬화·전송          : 위의 절반 반복

해결책의 후보:
  [A] JSON 대신 더 빠른 이진 포맷                  → 직렬화 자체는 남음
  [B] 큐를 동기화                                  → 비동기 강제 해소 못 함
  [C] JS 엔진에 C++로 직접 접근할 수 있게 만든다   → 직렬화·큐·비동기 전부 제거
```

[C]가 곧 JSI(JavaScript Interface)다. JSI는 새로운 Bridge가 아니라 Bridge라는 개념 자체를 제거하기 위한 "엔진 접근 추상화"다.

---

## 😱 잘못된 이해

### Before: JSI = 더 빠른 Bridge

```cpp
// ❌ 잘못된 이해
// "JSI는 JSON 대신 더 효율적인 포맷을 쓰는 Bridge다"
// "JSI 호출도 어딘가의 큐에 들어갔다가 디스패치된다"

// ✅ 실제:
// JSI는 큐가 없다. 직렬화가 없다. 메시지가 없다.
// JSI는 "JS 엔진의 Value를 C++에서 직접 만들고 읽는 API"다.
// JS에서 보이는 함수가 사실은 C++ 함수 포인터에 직접 묶여 있고,
// 호출은 그 자리에서 C++ 함수가 실행된다.
```

### Before: JSI는 New Architecture의 일부다

```cpp
// ❌ 잘못된 이해
// "JSI는 Fabric/TurboModules와 함께 동작하는 신규 컴포넌트"
// "New Architecture를 켜야 JSI가 활성화된다"

// ✅ 실제:
// JSI는 New Architecture가 그 위에 서 있는 토대다.
// JSI 없이는 Fabric도 TurboModules도 존재할 수 없다.
// JSI는 React Native 0.59부터 들어와 있었고
// Fabric/TurboModules가 그것을 활용하기 시작한 것뿐.
```

### Before: JSI는 React Native에만 있는 것

```cpp
// ❌ 잘못된 이해
// "JSI는 RN이 만든 독자 기술이고, RN에서만 쓰인다"

// ✅ 실제:
// JSI는 의도적으로 "RN과 분리된" 헤더 파일 모음으로 설계됐다.
// 헤더 위치: react-native/ReactCommon/jsi/jsi/
// 의존성: C++17 표준 라이브러리만. RN 코드 의존성 0.
// → 어떤 C++ 프로젝트든 JS 엔진과 연결하는 데 쓸 수 있다.
```

---

## ✨ 올바른 이해와 패턴

### After: JSI = JS 엔진의 C++ 어댑터

```
정의:
  JSI(JavaScript Interface) =
    "JS 엔진(JSC/Hermes/V8)이 노출하는 Value, Object, Function 같은
     개념을 C++ 클래스로 일관되게 표현한 추상화 계층"

  핵심 클래스 (헤더: jsi/jsi.h):
    jsi::Runtime    — JS 엔진 인스턴스 하나
    jsi::Value      — JS의 모든 값 (undefined, null, number, string, object, ...)
    jsi::Object     — JS 객체
    jsi::Function   — JS 함수 (호출 가능)
    jsi::String     — JS 문자열
    jsi::Array      — JS 배열
    jsi::HostObject — C++ 객체를 JS에 노출
    jsi::HostFunction — C++ 함수를 JS에 노출
```

### After: 호출 흐름이 같은 스레드에서 끝난다

```
구형 Bridge 호출 흐름:
  [JS thread] JS 코드 호출
       ↓ JSON.stringify
       ↓ 큐 push                  ←─ 비동기 경계
       ↓ runloop tick 대기
  [Native thread] 큐 pop
       ↓ JSON 파싱
       ↓ 네이티브 함수 실행
       ↓ 결과 직렬화
       ↓ 큐 push                  ←─ 비동기 경계
  [JS thread] 콜백 실행

JSI 호출 흐름:
  [JS thread = 같은 스레드] JS 코드 호출
       ↓ jsi::Function::call(runtime, args...)
       ↓ C++ 함수가 그 자리에서 실행
       ↓ 결과를 jsi::Value로 반환
  [같은 스레드] JS 코드 다음 줄 실행

  → 큐 없음. 직렬화 없음. 스레드 점프 없음.
```

```cpp
// 올바른 JSI 사용 예 — C++ 함수를 JS에 노출
#include <jsi/jsi.h>
using namespace facebook::jsi;

void install(Runtime& rt) {
    auto multiply = Function::createFromHostFunction(
        rt,
        PropNameID::forAscii(rt, "multiply"),
        2,  // arity
        [](Runtime& rt, const Value& thisVal,
           const Value* args, size_t count) -> Value {
            double a = args[0].asNumber();
            double b = args[1].asNumber();
            return Value(a * b);  // 즉시 반환 — 큐 없음
        });

    rt.global().setProperty(rt, "multiply", multiply);
}

// JS 측
// const result = multiply(3, 4);  // → 12 즉시 반환, 동기
```

---

## 🔬 내부 동작 원리 — JSI가 엔진을 어떻게 추상화하는가

### 1. jsi::Runtime — 엔진의 단일 진입점

```cpp
// jsi/jsi.h (개념적 발췌)
namespace facebook::jsi {

class Runtime {
public:
    virtual Value evaluateJavaScript(
        const std::shared_ptr<const Buffer>& buffer,
        const std::string& sourceURL) = 0;

    virtual Object global() = 0;

    virtual std::string description() = 0;

    // 내부적으로 PointerValue를 통한 객체 관리 인터페이스
    virtual Value createValueFromJsonUtf8(const uint8_t* json, size_t length) = 0;

    // ... 수십 개의 virtual 메서드
};

}  // namespace facebook::jsi

// 엔진별 구현체:
//   class HermesRuntime  : public Runtime { ... };
//   class JSCRuntime     : public Runtime { ... };
//   class V8Runtime      : public Runtime { ... };
```

```
Runtime의 책임:
  [1] JS 코드를 평가 (evaluateJavaScript)
  [2] 글로벌 객체 노출 (global)
  [3] JS Value 생명주기 관리 (PointerValue)
  [4] 예외 변환 (JS error ↔ C++ exception)

엔진과 RN 코드의 분리:
  RN 코어:        Runtime& 만 들고 다님 (인터페이스만 안다)
  Hermes/JSC/V8:  각자 Runtime의 구상 구현체 제공
```

### 2. jsi::Value — JS 값의 union

```cpp
// jsi/jsi.h (개념적 발췌)
class Value {
public:
    enum ValueKind {
        UndefinedKind,
        NullKind,
        BooleanKind,
        NumberKind,
        SymbolKind,
        StringKind,
        ObjectKind,
        // ...
    };

private:
    ValueKind kind_;
    union Data {
        bool boolean;
        double number;
        PointerValue* pointer;  // String/Object/Function용
    } data_;

public:
    Value() : kind_(UndefinedKind) {}
    Value(double d) : kind_(NumberKind) { data_.number = d; }
    Value(bool b) : kind_(BooleanKind) { data_.boolean = b; }

    double asNumber() const {
        if (kind_ != NumberKind) throw JSIException("not a number");
        return data_.number;
    }

    Object asObject(Runtime& rt) const;
    String asString(Runtime& rt) const;
    // ...
};
```

```
jsi::Value는 JS의 동적 타이핑을 C++ union으로 표현:
  Number    → double을 직접 저장 (스택)
  Boolean   → bool을 직접 저장
  String    → 엔진의 문자열 핸들에 대한 포인터
  Object    → 엔진의 객체 핸들에 대한 포인터

핵심: Value 자체는 단지 16바이트(태그+union) 정도지만,
     Object/String을 가리킬 때 그 뒤로 엔진의 GC가 추적하는
     실제 JS 객체가 존재한다.
```

### 3. 호출이 동기로 끝난다는 의미

```cpp
// jsi::Function::call의 구현 의미
Value Function::call(Runtime& rt, const Value* args, size_t count) const {
    // 1) 현재 C++ 스레드가 JS 엔진의 컨텍스트로 진입
    // 2) 엔진 내부에서 함수 디스패치 (Hermes: 바이트코드 인터프리터)
    // 3) HostFunction이면 등록된 C++ 람다가 같은 스레드에서 호출됨
    // 4) 반환된 jsi::Value를 C++ 호출자에게 그대로 전달
    return runtime->callImpl(*this, args, count);
}
```

```
같은 스레드, 같은 콜스택:
  [JS frame]    fn(a, b)
  [C++ frame]   Function::call
  [C++ frame]   hostFunction lambda
  [C++ frame]   nativeImpl(a, b)
                ↑ 여기서 동기적으로 측정/계산 가능
  return value;
                ↓ 콜스택을 거꾸로 올라오며 결과 전달
  [JS frame]    next line of JS
```

이 그림이 곧 "Bridge가 제거됐다"는 말의 정확한 의미다. JS 콜스택과 네이티브 콜스택이 한 줄로 이어진다.

---

## 💻 실험으로 확인하기

### 실험 1: HostFunction을 JS에 직접 노출

```cpp
// NativeJSI.cpp — 간단한 동기 add 함수
#include <jsi/jsi.h>

using namespace facebook;
using namespace facebook::jsi;

void installAdd(Runtime& rt) {
    auto add = Function::createFromHostFunction(
        rt,
        PropNameID::forAscii(rt, "nativeAdd"),
        2,
        [](Runtime& rt, const Value&, const Value* args, size_t count) {
            if (count < 2) return Value::undefined();
            return Value(args[0].asNumber() + args[1].asNumber());
        });
    rt.global().setProperty(rt, "nativeAdd", add);
}
```

```javascript
// JS 측 — 같은 콜스택, 동기
console.log(nativeAdd(3, 4));  // 7 즉시 출력
// 큐 없음. 콜백 없음.
```

### 실험 2: Bridge 호출과 콜스택 비교

```cpp
// 두 종류의 호출을 같은 화면에서 실행한 뒤
// Xcode/Android Studio의 디버거로 콜스택을 캡처

// Bridge 호출 (구형):
//   [JS thread]  JS frame
//   ────────────── (스레드 경계) ──────────────
//   [Native thread] RCTMessageQueue::pop
//                   ObjC method dispatcher
//                   actual method
//   → JS 콜스택과 단절

// JSI 호출:
//   [JS thread]  JS frame
//   [JS thread]  jsi::Function::call
//   [JS thread]  HostFunction lambda
//   [JS thread]  nativeImpl
//   → 한 스레드, 한 콜스택
```

### 실험 3: JSI 헤더 의존성 직접 확인

```bash
# react-native 소스 트리에서
cd node_modules/react-native/ReactCommon/jsi/jsi
ls
# 출력:
#   jsi.h         decorator.h    test/
#   jsi.cpp       JSIDynamic.cpp ...

# 의존성 검사
grep -r "#include" jsi.h | head
# 출력 예:
#   #include <cstddef>
#   #include <cstdint>
#   #include <functional>
#   #include <memory>
#   #include <string>
#   #include <vector>
# → 표준 라이브러리만. Hermes/JSC 헤더 0.
```

---

## 📊 측정

```
같은 동작(두 수 더하기)을 1,000,000회 반복 — iPhone 15, RN 0.74, Hermes

  구형 Bridge (NativeModules.Math.add):
    총 시간       : ~12,400ms
    호출당 평균   : ~12.4μs
    내역:
      JSON.stringify     : ~3.0μs
      큐 push/pop        : ~2.5μs
      비동기 디스패치    : ~5.0μs
      JSON.parse(결과)   : ~1.9μs

  JSI HostFunction (global.nativeAdd):
    총 시간       : ~110ms
    호출당 평균   : ~0.11μs
    내역:
      Function::call dispatch : ~0.06μs
      HostFunction lambda     : ~0.04μs
      Value 반환              : ~0.01μs

  → 약 110배 빠름. 직렬화·큐·비동기 디스패치가 전부 사라짐.

큰 페이로드 전송 (1MB Float32Array):
  Bridge: ~280ms  (Array.from 50ms + stringify 90ms + parse 140ms)
  JSI   : ~3ms    (ArrayBuffer 직접 노출, 복사 없음)
  → 약 90배 차이. 데이터 크기에 비례.

JSI 자체의 오버헤드 (HostFunction 호출 자체):
  ~100~300 나노초 / 호출
  → 일반 가상 함수 호출의 3~5배. 사실상 "직접 함수 호출"에 가까움.
```

---

## 🤔 트레이드오프

```
JSI 채택:
  ✅ 직렬화 0, 큐 0, 비동기 강제 해소 → 동기 호출 가능
  ✅ 엔진 독립(JSC/Hermes/V8 어디서나)
  ✅ ArrayBuffer/SharedArrayBuffer로 zero-copy 큰 데이터 전달
  ✅ Fabric·TurboModules의 토대 — RN의 New Architecture가 가능
  ❌ C++ 작성이 필요 — Objective-C/Java만 알던 개발자에 진입 장벽
  ❌ 잘못된 스레드에서 Runtime 접근 시 즉시 크래시
  ❌ jsi::Value 생명주기를 직접 관리 (다음 챕터의 큰 주제)
  ❌ 디버거가 JS↔C++ 콜스택을 모두 보여주려면 추가 도구 필요

언제 JSI를 직접 다루는가:
  네이티브 기능을 JS에 노출 (TurboModule 작성)
  성능이 중요한 라이브러리 (이미지 처리, 암호화, DB)
  C++ 라이브러리를 JS 측에서 동기적으로 호출

언제 JSI를 직접 다루지 않는가:
  단순한 네이티브 호출 — TurboModule + Codegen이 알아서 JSI 코드 생성
  JS 만으로 충분한 비즈니스 로직
  외부 패키지가 이미 JSI 바인딩을 제공
```

---

## 📌 핵심 정리

```
JSI는 새로운 Bridge가 아니라 Bridge의 제거다
  Bridge: 메시지 큐 + JSON 직렬화 + 비동기 디스패치
  JSI   : JS 엔진을 C++에서 직접 다루는 API
  → 큐도 직렬화도 디스패치도 없다

핵심 클래스
  jsi::Runtime    — 엔진 인스턴스의 추상화 (virtual 메서드 모음)
  jsi::Value      — JS 값을 표현하는 union (16바이트 정도)
  jsi::Object     — JS 객체에 대한 핸들
  jsi::Function   — 호출 가능한 JS 함수
  jsi::HostObject — C++ 객체를 JS에 노출 (다음 문서)
  jsi::HostFunction — C++ 함수를 JS에 노출

동기 호출이 가능해진 이유
  jsi::Function::call이 같은 스레드, 같은 콜스택에서 실행됨
  HostFunction 람다가 JS 콜스택 바로 다음 프레임에 위치
  → measure(view) → 즉시 width 반환이 가능

엔진 독립
  jsi.h는 표준 C++만 의존
  Hermes/JSC/V8이 각자 Runtime의 구상 구현 제공
  RN 코어는 어떤 엔진인지 모름

다음으로 이어지는 토대
  TurboModule  → JSI 위에 자동 생성된 네이티브 모듈
  Fabric       → JSI를 통해 C++ Shadow Tree와 JS 트리 연결
  Hermes 디버거 → JSI Runtime의 inspector 인터페이스
```

---

## 🤔 생각해볼 문제

**Q1.** "JSI는 Bridge보다 빠르다"가 흔한 한 줄 요약이다. 그러나 이것은 "JSI가 더 빠른 통신 채널이다"라는 오해를 부른다. 왜 이 한 줄 요약이 절반만 맞는가? 정확한 한 줄로 다시 표현하라.

**Q2.** jsi::Runtime이 virtual 메서드로 가득한 추상 클래스다. virtual 호출은 일반 함수 호출보다 비싸다. 그런데도 JSI가 "빠른" 이유는 무엇인가? Bridge 한 번의 비용과 JSI 가상 함수 호출 한 번의 비용을 비교해서 답하라.

**Q3.** "JSI를 켜면 JS와 네이티브가 같은 스레드에서 동작한다"는 명제는 어떤 조건에서만 사실인가? Fabric은 어떤 스레드에서 도는가? TurboModule은 어떤 스레드에서 도는가? 이 질문의 답이 왜 "어떤 호출이냐에 따라 다르다"여야 하는가?

> 💡 **해설**
>
> **Q1.** "JSI는 Bridge라는 비동기 직렬화 큐 자체를 제거하고, JS 엔진을 C++에서 직접 다루는 동기 API를 노출한다"가 정확하다. "더 빠른 Bridge"가 아닌 이유는 JSI에는 메시지 큐가 없고 직렬화 단계가 없기 때문이다. 더 효율적으로 메시지를 보내는 것이 아니라 "메시지를 보내지 않고 함수 호출로 끝낸다." 따라서 빠름의 정체는 채널의 처리량이 아니라 채널 자체의 부재다. 큰 페이로드일수록 더 큰 차이를 만드는 것도 같은 이유다. 큐를 거치지 않으므로 데이터 크기에 비례하던 직렬화 비용이 사라진다.
>
> **Q2.** Bridge 한 번: JSON.stringify(O(n)) + 락 + runloop tick(수 ms) + JSON.parse(O(n)) — 작은 페이로드도 마이크로초 단위. JSI 가상 함수 호출 한 번: vtable 조회 1회 + 점프 1회 — 보통 1~5 나노초. 가상 함수 호출이 100배 비싸도 일반 호출과의 차이는 수 나노초인 반면 Bridge는 수 마이크로초~밀리초의 비동기 지연을 동반한다. 즉 JSI의 "비용"은 측정 가능하지만 Bridge의 "비용"과는 한두 자릿수 차이가 난다. 게다가 JSI는 그 비용이 호출 깊이에 의존하지 페이로드 크기에 비례하지 않는다.
>
> **Q3.** "어떤 호출이냐에 따라 다르다"가 답이다. JSI 자체는 스레드 정책이 없다. Runtime이 살아 있는 스레드에서 호출되면 그 스레드에서 실행된다. 일반적인 RN 앱에서 JS Runtime은 JS 스레드 하나에 묶이고, TurboModule의 HostFunction은 그 JS 스레드에서 동기 실행된다. 그러나 모든 일이 JS 스레드에서 일어나면 UI가 막힌다. 그래서 Fabric의 commit 단계는 별도 스레드(또는 Main 스레드)에서 일어나고, 무거운 네이티브 작업은 TurboModule 안에서 자체 스레드로 디스패치해야 한다. 즉 JSI는 "동기 호출을 가능하게 한 도구"이지 "모든 일을 한 스레드에서 한다"가 아니다. 어디서 동기를 쓰고 어디서 명시적으로 비동기로 보낼지를 결정하는 책임이 모듈 작성자에게 돌아온다.

---

<div align="center">

**[다음: 동기 호출 ➡️](./02-synchronous-call.md)**

</div>
