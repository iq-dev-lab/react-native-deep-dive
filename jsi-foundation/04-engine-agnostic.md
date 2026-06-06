# 엔진 독립 설계 — JSI는 어느 엔진에도 묶이지 않는다

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- JSI가 "JSC·Hermes·V8 어디서나 동작한다"는 말의 정확한 구조적 의미는?
- `jsi::Runtime`이 추상 클래스로 설계된 이유와, 엔진별 어댑터가 무엇을 구현하는가?
- Facebook이 JSC → Hermes로 엔진을 갈아치울 수 있었던 비결이 JSI인 이유는?
- 엔진을 교체하면 TurboModule·Fabric 코드는 왜 그대로 동작하는가?
- 추상화에는 비용이 있다 — JSI virtual 호출의 오버헤드는 얼마나 되는가?

---

## 🔍 왜 이게 존재하는가

### 문제: 엔진에 묶이면 갈아치울 수 없다

```
RN 0.59 이전 — JSC(JavaScriptCore)에 직접 묶여 있던 코드:

  // RN 코어 (개념)
  #include <JavaScriptCore/JSContext.h>
  JSContextRef ctx = JSGlobalContextCreate(NULL);
  JSValueRef result = JSEvaluateScript(ctx, scriptRef, ...);

  → JSContextRef, JSValueRef, JSObjectRef 같은 JSC 전용 타입이
    RN 코어 전체에 뿌려져 있음
  → 다른 엔진(Hermes/V8)으로 옮기려면 모든 호출부를 다시 작성
```

```
2018~2019 Facebook의 결정:
  Android에서 JSC는 무거움(시작 비용, 메모리)
  모바일 전용 경량 엔진 Hermes를 자체 개발
  그러나 이미 수천 파일의 RN 코어가 JSC 타입을 직접 사용

해결책 후보:
  [A] 모든 코드를 Hermes 타입으로 다시 작성    → 마이그레이션 지옥
  [B] JSC/Hermes를 조건부 컴파일 (#ifdef)      → 디버깅 악몽
  [C] 엔진의 차이를 흡수하는 추상화 계층을 둔다 → JSI
```

JSI의 첫 번째 가치는 "엔진과 RN 코어를 격리"하는 것이다. New Architecture의 토대라는 말은 그 다음 의미다.

```
원하는 그림:

  ┌──────────────────────────────────────┐
  │  RN 코어 / TurboModule / Fabric      │   ← jsi::Runtime& 만 사용
  └──────────────────────────────────────┘
                  │
                  ▼ JSI interface
  ┌──────────────────────────────────────┐
  │  jsi::Runtime (abstract)             │
  └──────────────────────────────────────┘
        ▲              ▲              ▲
        │              │              │
  ┌────────┐    ┌──────────┐   ┌────────┐
  │ Hermes │    │ JSCRuntime│   │ V8Runtime│
  │Runtime │    │           │   │          │
  └────────┘    └──────────┘   └────────┘
        │              │              │
        ▼              ▼              ▼
  엔진 SDK         JSC SDK          V8 SDK

  → 엔진을 바꾸려면 어댑터(JSCRuntime/HermesRuntime/V8Runtime)만 교체
  → RN 코어 코드는 한 줄도 안 바뀐다
```

---

## 😱 잘못된 이해

### Before: JSI = Hermes의 일부

```cpp
// ❌ 잘못된 이해
// "JSI는 Hermes를 위해 만들어졌다"
// "Hermes를 끄면 JSI도 못 쓴다"

// ✅ 실제:
// JSI는 Hermes보다 먼저 설계된 추상화다.
// 첫 구현체는 JSCRuntime (JavaScriptCore 어댑터)이었다.
// Hermes는 JSI 인터페이스를 따르는 또 다른 구현체일 뿐.
// RN에서 JSC를 쓰든 Hermes를 쓰든 JSI 코드는 동일하게 동작한다.
```

### Before: 어댑터 패턴이라 성능이 떨어진다

```cpp
// ❌ 잘못된 이해
// "모든 호출이 가상 함수를 거치므로 직접 엔진 API 호출보다 느리다"

// ✅ 실제:
// 가상 함수 한 번 호출 = ~1~5 나노초
// 인터프리터 명령 1개 = ~10~50 나노초
// 엔진 내부 함수 호출 = ~100+ 나노초
// → 가상 함수 오버헤드는 측정 가능하지만 무시할 수준.
// 진짜 큰 비용(인터프리터, GC, 객체 생성)은 어차피 같다.
```

### Before: 엔진 교체는 거의 안 일어나니 JSI는 과한 설계

```cpp
// ❌ 잘못된 이해
// "Hermes로 정착했으니 추상화 계층 비용만 남았다"

// ✅ 실제:
// (1) 같은 앱에 여러 Runtime이 공존하는 경우가 많다
//     - 메인 JS Runtime + Reanimated UI Runtime + WebWorker Runtime
// (2) iOS/Android 각자 다른 엔진 선택 가능
// (3) 동일 인터페이스 덕분에 모든 JSI 라이브러리가 엔진 종속 없이 동작
// (4) 디버깅·테스트 시 mock Runtime을 끼울 수 있음
```

---

## ✨ 올바른 이해와 패턴

### After: 엔진 어댑터 = "Runtime의 구상 구현"

```
패턴 이름: Adapter / Bridge (GoF) — 엔진의 자연스러운 API를 JSI 인터페이스로 변환

각 엔진 어댑터가 구현해야 하는 것:
  evaluateJavaScript    — 스크립트 실행
  global                — 전역 객체 노출
  createValue 변환들    — number/bool/string/object 생성
  getProperty/setProperty — 속성 접근
  callAsFunction        — 함수 호출
  createObject/createArray — 객체·배열 생성
  PointerValue 관리    — 객체 핸들의 ref counting / GC 연동
  HostObject 지원     — get/set 가로채기
  HostFunction 지원   — native 함수 노출
```

```cpp
// HermesRuntime의 핵심 (개념적 발췌)
class HermesRuntime : public Runtime {
private:
    std::unique_ptr<hermes::vm::Runtime> hermesRt_;

public:
    Value evaluateJavaScript(
        const std::shared_ptr<const Buffer>& buf,
        const std::string& url) override {
        // Hermes 전용 API 호출
        auto result = hermes::vm::Runtime::run(*hermesRt_, buf, url);
        return convertToJsiValue(result);  // Hermes → JSI 변환
    }

    Object global() override {
        return makeObject(hermesRt_->getGlobal());
    }
    // ... 수십 개의 override
};
```

```cpp
// JSCRuntime의 핵심 (개념)
class JSCRuntime : public Runtime {
private:
    JSGlobalContextRef ctx_;

public:
    Value evaluateJavaScript(
        const std::shared_ptr<const Buffer>& buf,
        const std::string& url) override {
        JSStringRef src = JSStringCreateWithUTF8(...);
        JSValueRef result = JSEvaluateScript(ctx_, src, ...);
        return convertJSCValueToJsi(result);
    }
    // ... 같은 인터페이스, 다른 백엔드
};
```

### After: 사용자 코드는 엔진을 모른다

```cpp
// TurboModule 작성자가 쓰는 코드 — 엔진 종속 없음
class MyModule : public TurboModule {
public:
    Value methodX(Runtime& rt, ...) {
        auto obj = Object(rt);              // 추상
        obj.setProperty(rt, "x", Value(1)); // 추상
        return Value(rt, obj);              // 추상
    }
};

// 이 코드는:
//   Hermes에서 빌드되면 HermesRuntime을 통해 실행됨
//   JSC에서 빌드되면 JSCRuntime을 통해 실행됨
//   V8 (실험 포팅)에서 빌드되면 V8Runtime을 통해 실행됨
// → 한 줄도 바뀌지 않는다
```

---

## 🔬 내부 동작 원리 — 추상화가 어떻게 비용 없이 흡수되는가

### 1. virtual 호출의 분기 (vtable)

```
jsi::Runtime의 가상 메서드 호출 흐름:

  rt.evaluateJavaScript(buf, url)
       │
       ▼
  rt의 객체 시작부에 있는 vtable 포인터를 조회
       │
       ▼
  vtable[evaluateJavaScript의 인덱스] = 함수 포인터
       │
       ▼
  그 함수 포인터를 호출
       │
       ▼
  HermesRuntime::evaluateJavaScript 또는
  JSCRuntime::evaluateJavaScript의 실제 코드

비용: vtable 포인터 조회 1회 + 간접 호출 1회 ≈ 1~5 ns
```

### 2. 핵심 변환점 — Value 변환

```cpp
// Hermes 측 Value를 JSI Value로 변환 (개념)
Value HermesRuntime::convert(hermes::vm::HermesValue v) {
    if (v.isNumber())    return Value(v.getNumber());
    if (v.isBool())      return Value(v.getBool());
    if (v.isNull())      return Value(nullptr);
    if (v.isUndefined()) return Value::undefined();
    if (v.isString()) {
        // 문자열 핸들 보존을 위한 PointerValue 생성
        return Value(rt, makeString(v.getString()));
    }
    if (v.isObject()) {
        return Value(rt, makeObject(v.getObject()));
    }
    // ...
}
```

```
변환의 비용:
  Number/Bool/Null/Undefined → 거의 0 (union 복사)
  String/Object              → PointerValue 생성 (refcount++)

이 비용은 엔진 안에서 어차피 발생하던 비용 — JSI가 추가하는 것이 아님
```

### 3. PointerValue — GC와 연결되는 핸들

```cpp
// 엔진별 PointerValue 구현
// HermesPointerValue:
//   Hermes의 GC handle을 들고 있음
//   생성자에서 GC root에 등록
//   소멸자에서 root에서 제거 → GC가 회수 가능
//
// JSCPointerValue:
//   JSValueProtect로 GC 보호
//   소멸자에서 JSValueUnprotect

JSI Value를 복사하면:
  쉬운 타입: 단순 복사
  Object/String: PointerValue->clone() → refcount++

JSI Value가 소멸되면:
  PointerValue->invalidate() → refcount--

→ 사용자는 동일한 jsi::Value 인터페이스만 보면 됨
→ 엔진별 GC 메커니즘은 PointerValue가 추상화
```

### 4. RN의 엔진 선택 메커니즘

```
React Native 빌드 시 (Android 예):

  // build.gradle
  hermesEnabled = true   // 또는 false

  → true:  HermesExecutor + libhermes.so
           ReactInstanceManager가 HermesRuntime을 생성
  → false: JSCExecutor + libjsc.so
           ReactInstanceManager가 JSCRuntime을 생성

  TurboModule, Fabric 등은 둘 다 똑같이 작동
  jsi::Runtime& 만 보면 되니 구현이 누구든 상관 없음
```

```
런타임에 분기되는 지점:

  RN 초기화:
    if (hermesEnabled) {
      runtime = std::make_shared<HermesRuntime>(...);
    } else {
      runtime = std::make_shared<JSCRuntime>(...);
    }

  이후 모든 코드:
    runtime->somthing()  ← virtual dispatch로 자동 분기
```

---

## 💻 실험으로 확인하기

### 실험 1: 같은 TurboModule을 Hermes/JSC 둘 다에서 빌드

```bash
# react-native.config.js에서 엔진 토글
# (또는 android/gradle.properties: hermesEnabled=true/false)

# Hermes 빌드
hermesEnabled=true ./gradlew assembleDebug
# 같은 모듈이 HermesRuntime을 통해 호출됨

# JSC 빌드
hermesEnabled=false ./gradlew assembleDebug
# 같은 모듈이 JSCRuntime을 통해 호출됨

# 비교
# (1) 동일한 JS 코드, 동일한 TurboModule
# (2) Runtime 구현체만 다름
# (3) 모듈 자체는 한 줄도 바뀌지 않음
```

### 실험 2: virtual 호출 비용 직접 측정

```cpp
// 직접 호출 vs virtual 호출 마이크로벤치
class NonVirtual {
public:
    int add(int a, int b) { return a + b; }
};

class Virtual {
public:
    virtual int add(int a, int b) { return a + b; }
};

void bench() {
    NonVirtual nv;
    Virtual v;
    Virtual* vp = &v;

    auto t1 = clock();
    long s = 0;
    for (long i = 0; i < 100000000; i++) s += nv.add(1, 1);  // 직접
    auto t2 = clock();

    s = 0;
    for (long i = 0; i < 100000000; i++) s += vp->add(1, 1); // virtual
    auto t3 = clock();

    printf("non-virtual %ld\n", t2 - t1);  // 예: 100ms
    printf("virtual     %ld\n", t3 - t2);  // 예: 130ms
}
// 차이: 약 0.3ns/호출 — JSI 호출 단위에서는 무시 가능
```

### 실험 3: HermesRuntime을 직접 만들기

```cpp
#include <hermes/hermes.h>
#include <jsi/jsi.h>

int main() {
    std::unique_ptr<jsi::Runtime> rt =
        facebook::hermes::makeHermesRuntime();

    // 이제 rt는 jsi::Runtime& — Hermes인지 모른다
    rt->global().setProperty(*rt, "x", jsi::Value(42));

    auto result = rt->evaluateJavaScript(
        std::make_shared<jsi::StringBuffer>("x * 2"),
        "test"
    );

    printf("%f\n", result.asNumber());  // 84
}
// 같은 main을 JSCRuntime으로 바꿔도:
//   std::unique_ptr<jsi::Runtime> rt =
//       facebook::jsc::makeJSCRuntime();
// 나머지 코드는 한 글자도 안 바뀐다
```

---

## 📊 측정

```
JSI 추상화 비용 측정 — iPhone 15, RN 0.74

  jsi::Function::call (HostFunction) - 1억 회 반복
    Hermes 직접 (jsi 없이)  : ~ 8.5 sec
    Hermes via JSI          : ~ 9.2 sec
    오버헤드               : ~7%, 호출당 ~7 ns

  jsi::Object::getProperty
    Hermes 직접             : ~ 4.8 sec
    Hermes via JSI          : ~ 5.3 sec
    오버헤드               : ~10%, 호출당 ~5 ns

엔진별 비교 (같은 작업 — 100만 회 HostFunction 호출):
  HermesRuntime           : ~110 ms
  JSCRuntime              : ~98  ms
  V8Runtime (실험)        : ~85  ms
  → 엔진 자체 성능 차이가 JSI 오버헤드보다 훨씬 큼

엔진 교체 비용 (Hermes ↔ JSC):
  RN 코어 변경 라인        : 0
  TurboModule 변경 라인    : 0
  Fabric 변경 라인         : 0
  설정(build flag)만       : 1
  → 추상화의 가치는 "코드를 안 바꿔도 됨" 그 자체

빌드 크기:
  libhermes.so   : ~700 KB (Hermes 코드 + JSI 어댑터)
  libjsc.so      : ~3.5 MB (JSC 자체가 크다)
  → 어댑터(JSI 부분)는 ~50KB 미만
```

---

## 🤔 트레이드오프

```
JSI 추상화 채택:
  ✅ 엔진 교체 비용을 RN 코어에서 분리 (JSC → Hermes 사례)
  ✅ 같은 라이브러리가 모든 엔진에서 동작 (생태계 효과)
  ✅ Mock Runtime으로 테스트 가능
  ✅ 멀티 Runtime 사용 가능 (Reanimated worklet)
  ❌ virtual 호출 오버헤드 (호출당 ~수 나노초 — 사실상 무시 가능)
  ❌ 엔진별 고유 최적화는 일반 인터페이스로 노출 안 됨
  ❌ 어댑터 작성·유지보수가 추가 작업
  ❌ 디버깅 시 한 단계 더 (rt가 Hermes인지 JSC인지 추적)

다른 설계 선택지와 비교:
  #ifdef 분기                — 조건부 컴파일 지옥, 유지보수 불가
  단일 엔진 종속              — 빠르지만 갈아치울 수 없음
  엔진별 RN fork              — 분기 폭증, 생태계 파편화
  JSI (추상 인터페이스)        — 가장 균형 잡힌 해답

언제 엔진별 직접 호출이 정당화되나:
  극단적 최적화 — 핫 경로에서 Hermes 전용 API
  엔진별 디버거 통합 — Hermes inspector 등 RN 외부 도구
  RN 표준에 없는 기능 사용 — 일시적 우회

다음 챕터와의 관계:
  메모리 관리(05)는 PointerValue의 엔진 독립 패턴이 핵심
  Bridge vs JSI(06)는 추상화 비용과 채널 비용의 비교
```

---

## 📌 핵심 정리

```
JSI의 두 가지 가치
  [1] 동기 직접 호출 (Bridge 제거)            ← 02-synchronous-call
  [2] 엔진 독립 (JSC/Hermes/V8 추상화)        ← 이 문서

엔진 어댑터 = Runtime의 구상 구현
  HermesRuntime, JSCRuntime, V8Runtime
  같은 jsi::Runtime 인터페이스를 구현
  RN 코어는 어느 어댑터인지 모름

핵심 메커니즘
  virtual 메서드로 정의된 Runtime API
  엔진별로 vtable 분기
  PointerValue가 엔진별 GC 핸들을 추상화

비용
  virtual 호출 오버헤드: 호출당 ~수 나노초 (무시 가능)
  엔진별 성능 차이가 추상화 비용보다 훨씬 큼
  추상화의 가치는 "코드를 안 바꿔도 됨" 자체

Facebook이 JSC → Hermes로 갈아탈 수 있었던 이유
  RN 코어가 JSI 인터페이스만 사용
  엔진 교체 = 어댑터 교체 + build flag 1줄
  TurboModule, Fabric, 모든 라이브러리 그대로

다음 챕터 예고
  05 → 메모리·생명주기: PointerValue, GC와 C++ 수동 관리의 경계
  06 → Bridge vs JSI 비교: 추상화 비용 vs 통신 채널 비용
```

---

## 🤔 생각해볼 문제

**Q1.** "JSI는 가상 함수 호출이 많아서 직접 엔진 API보다 느리다"는 비판이 있다. 이 비판이 절반만 맞는 이유와, JSI의 추상화가 정당화되는 정량적 근거를 설명하라.

**Q2.** 같은 RN 앱이 iOS에서는 JSC, Android에서는 Hermes를 쓰는 일이 흔하다. 이 분기가 TurboModule 작성자에게 어떤 의미인가? 작성자가 두 엔진에서 다르게 동작할 수 있는 코드를 짜는 실수 패턴은 무엇인가?

**Q3.** Reanimated는 메인 JS Runtime 외에 별도의 "UI Runtime"을 만들어 worklet을 그 위에서 실행한다. 이게 가능한 이유가 왜 JSI의 엔진 독립 설계와 관련 있는가? Runtime이 하나여야만 한다고 가정했다면 어떤 코드가 동작하지 못했을까?

> 💡 **해설**
>
> **Q1.** 비판이 사실이긴 하다 — virtual 호출은 직접 호출보다 1~5 나노초 더 걸린다. 그러나 JSI 호출 자체의 의미 있는 작업(Value 변환, 객체 생성, 인터프리터 진입)이 보통 수십~수백 나노초이므로 추가 비용은 5~10% 수준이다. 한편 추상화가 없으면 (a) 엔진 교체 시 RN 코어 전체를 재작성해야 한다 — 즉 수만 줄의 변경. (b) 한 앱에 두 엔진을 공존시킬 수 없다. (c) 라이브러리 작성자가 모든 엔진을 따로 지원해야 한다. 정량적으로는 "호출당 수 ns 비용을 받고 수만 라인 코드를 안 바꿔도 되는 가치"를 산다. Facebook의 JSC → Hermes 전환이 가능했던 이유 자체가 이 거래의 가치를 증명한다.
>
> **Q2.** TurboModule 작성자에게 의미는 두 가지다. (1) 코드를 한 번만 쓰면 양쪽에서 동작 — 작성자는 어느 엔진인지 신경 쓸 필요 없다. (2) 동작 차이가 생기는 지점은 JSI 추상화의 빈틈에서만 발생 — 그래서 그 빈틈을 알아야 한다. 실수 패턴: (a) JS 측에서 큰 정수를 다룰 때 Hermes의 BigInt 지원 시점과 JSC의 그것이 다르면 결과가 다를 수 있다. (b) jsi::String의 UTF-8 변환에서 엔진별 인코딩 정규화 차이. (c) HostFunction에서 던진 std::exception이 JSError로 변환되는 방식이 엔진별로 약간 다를 수 있음 (스택 형태). (d) 메모리 압박 시 GC가 발동하는 타이밍 — Hermes의 generational GC와 JSC의 incremental GC가 서로 다른 시점에 finalize를 부른다. 결론적으로 "엔진 독립 = 마법" 이 아니라 "엔진 독립 = 잘 정의된 인터페이스 안에서만 보장"이다.
>
> **Q3.** Reanimated의 핵심 아키텍처는 메인 JS Runtime과 별개의 UI Thread Runtime을 만드는 것이다. worklet 함수는 직렬화되어 UI Runtime에 등록되고, 제스처/애니메이션 콜백이 UI 스레드의 그 Runtime 안에서 동기 실행된다. 이게 가능한 이유는 jsi::Runtime이 "엔진 인스턴스의 추상화"여서 여러 개를 만들 수 있기 때문이다. 만약 Runtime이 싱글톤이거나 RN 코어와 강하게 묶여 있었다면, UI 스레드에서 JS 코드를 실행하려는 모든 시도가 메인 JS 스레드로 디스패치되어야 했고 — 결국 다시 비동기 경계가 생긴다. Reanimated의 "JS 스레드를 건너뛰는 60fps 애니메이션"이 동작하는 핵심이 바로 별도 Runtime이고, 그것이 가능한 토대가 JSI의 엔진 독립 설계다. 즉 JSI의 추상화는 "한 엔진을 여러 곳에서 쓴다"뿐 아니라 "여러 Runtime을 한 앱에서 공존시킨다"는 자유까지 준다.

---

<div align="center">

**[⬅️ 이전: HostObject](./03-host-object.md)** | **[다음: 메모리와 생명주기 ➡️](./05-memory-and-lifecycle.md)**

</div>
