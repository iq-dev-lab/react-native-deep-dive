# 두 세계 — JS 세계와 네이티브 세계의 분리

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- "JS 세계"와 "네이티브 세계"는 각각 무엇으로 구성되어 있는가?
- 두 세계는 왜 서로 다른 메모리 공간을 가져야 하는가?
- "경계가 곧 비용"이라는 명제의 정확한 의미는?
- 같은 정보(예: 사용자 이름 문자열)가 두 세계에 동시에 존재하는 이유는?
- Bridge와 JSI는 모두 "두 세계를 잇는" 다리인데, 왜 둘이 본질적으로 다른가?

---

## 🔍 왜 이게 존재하는가

### 문제: JS 엔진과 OS 네이티브는 같은 메모리·같은 ABI를 공유하지 못한다

```
JS 엔진(Hermes/JSC/V8)의 세계:
  - JS 객체는 엔진이 정한 형식 (JSObject, JSString, JSValue)
  - GC가 자동 관리
  - 호출 규약은 JS 함수 호출 (Call/Construct)
  - 타입 시스템: 동적 (number, string, object, function, ...)
  - 메모리 표현: NaN-boxing 또는 태그 포인터 등 엔진 고유

OS 네이티브의 세계 (iOS/Android):
  - 객체는 ObjC/Swift/Kotlin/Java가 정한 형식
  - ObjC: refcount(ARC), Swift: ARC, Java/Kotlin: JVM GC
  - 호출 규약은 C ABI 또는 ObjC msgSend, Java JNI
  - 타입 시스템: 정적 (UIView*, String, int, ...)
  - 메모리 표현: 일반 C 구조체 + 헤더

문제:
  JS의 { name: "alice" } 와 ObjC의 NSDictionary는
  메모리 표현이 완전히 다르다.
  서로의 객체를 그대로 들고 만질 수 없다.
```

```
같은 정보가 두 세계에 동시에 존재해야 하는 순간:

  화면에 표시된 사용자 이름 "Alice"
    JS 세계: const name = "Alice" (JSString)
    네이티브 세계: UILabel.text = @"Alice" (NSString)
    → 두 표현이 메모리에 모두 살아 있고, JS가 바꾸면 네이티브도 바꿔야

  버튼 onPress 콜백
    JS 세계: const handler = () => { ... } (JSFunction)
    네이티브 세계: UIButton의 target-action
    → 네이티브에서 터치 발생 시 JS로 "이 핸들러를 호출하라" 메시지

  이 두 세계의 동기화가 RN의 핵심 과제다
```

---

## 😱 잘못된 이해

### Before: JS 객체가 네이티브 객체와 같다

```javascript
// ❌ 잘못된 이해
const view = <View ref={r => myRef = r} />;
// "myRef는 진짜 UIView 객체다. 메서드도 다 부를 수 있다"

// ✅ 실제:
// myRef는 JS 측이 들고 있는 "프록시" 또는 "ID 토큰"이다.
// 진짜 UIView 객체는 메인 스레드의 RAM에 따로 존재한다.
// myRef.measure() 호출은 "tag=42 뷰의 크기를 알려달라"는
// 명령을 경계 너머로 보내는 행위지, UIView의 method를
// JS가 직접 부르는 행위가 아니다.
```

### Before: JS에서 만든 객체를 네이티브가 그대로 받는다

```javascript
// ❌ 잘못된 이해
const userData = { name: "Alice", age: 30 };
NativeModules.UserModule.saveUser(userData);
// "userData 객체 그대로 네이티브 함수에 전달된다"

// ✅ 실제 (Bridge 시절):
// userData → JSON.stringify → '{"name":"Alice","age":30}'
// → 큐에 push → 네이티브가 pop → JSON.parse → NSDictionary/HashMap
// 즉 "복제본"이 만들어지고 원본과 끊긴다.
//
// New Architecture (JSI)에서도:
// → JSI가 jsi::Object를 읽어 새 NSDictionary/HashMap을 구성
// → 직렬화는 없지만 "표현 변환"은 여전히 있다
// 완전히 무비용은 아니다.
```

### Before: 경계는 한 번만 넘으면 끝이다

```javascript
// ❌ 잘못된 이해
function App() {
  return (
    <View>
      <Image source={require('./logo.png')} />
      <Text>{user.name}</Text>
    </View>
  );
}
// "이 트리는 한 번에 통째로 네이티브로 전달된다"

// ✅ 실제:
// 각 컴포넌트의 각 prop이 개별 명령으로 경계를 넘는다.
// createView, updateView, manageChildren이 수십~수백 번 호출된다.
// 트리가 깊거나 자식이 많으면 경계 호출 수가 폭증한다.
// → 이게 "큰 리스트가 느린" 근본 원인 중 하나
```

---

## ✨ 올바른 이해와 패턴

### After: 두 세계의 독립적 표현

```
JS 세계 (JS 스레드의 힙):

  ┌──────────────────────────────────────────┐
  │ Fiber 트리                               │
  │   ┌──────┐ ┌──────┐ ┌──────┐             │
  │   │ View │→│ Text │→│ Btn  │             │
  │   └──┬───┘ └──────┘ └──────┘             │
  │      ↓                                   │
  │ ShadowNode 참조 (Old) / Tag (New)        │
  │                                          │
  │ JS 측 상태/이벤트 핸들러/사용자 코드     │
  └──────────────────────────────────────────┘

                  ↕ 경계 (Bridge / JSI)

네이티브 세계 (Main 스레드의 힙):

  ┌──────────────────────────────────────────┐
  │ UIView/android.View 트리                 │
  │   ┌──────┐ ┌──────┐ ┌──────┐             │
  │   │RCTView│→│RCTText│→│RCTBtn│           │
  │   └──┬───┘ └──────┘ └──────┘             │
  │      ↓                                   │
  │ 시스템 자원 (Layer, Surface, GPU 버퍼)   │
  │                                          │
  │ 시스템 이벤트 (터치, 키보드)             │
  └──────────────────────────────────────────┘
```

```javascript
// 두 세계가 서로를 부르는 방법

// [JS → 네이티브]
//   직접 호출 불가. 반드시 경계를 통과한 "의도" 만 전달
NativeModules.SomeModule.doStuff(args);
// Bridge: enqueueNativeCall → 직렬화 → 네이티브 측 dispatch
// JSI   : HostFunction 호출 → C++에서 args를 JSI 타입으로 읽음

// [네이티브 → JS]
//   직접 호출 불가. JS 콜백 ID 또는 jsi::Function 보관 필요
[bridge enqueueJSCall:@"Module" method:@"callback" args:@[result]];
// 또는 JSI: callback.call(runtime, result)
```

### After: 데이터가 두 세계를 오갈 때의 표현 변환

```
JS 측 표현       경계         네이티브 측 표현
─────────────────────────────────────────────────────
JSNumber       →  Bridge JSON →  NSNumber / Double
                  JSI 직접   →  double (C++)

JSString       →  Bridge JSON →  NSString / java.lang.String
                  JSI 직접   →  jsi::String 읽어 std::string

JSObject       →  Bridge JSON →  NSDictionary / WritableMap
                  JSI 직접   →  jsi::Object 키/값 순회

JSFunction     →  Bridge ID  →  Callback ID로 호출
                  JSI 직접   →  jsi::Function 보관, runtime에서 call

JS undefined   →  Bridge      →  NSNull / null
                  JSI         →  jsi::Value(undefined)
```

```cpp
// JSI에서 "표현 변환"이 어떻게 이뤄지는지 (개념)
// react-native의 react/jsi 코드 흐름

jsi::Value myNativeFunction(jsi::Runtime& rt,
                            const jsi::Value& thisVal,
                            const jsi::Value* args,
                            size_t count) {
  // JS에서 받은 string을 C++로 변환
  std::string name = args[0].asString(rt).utf8(rt);
  
  // JS에서 받은 object를 키별로 순회
  auto obj = args[1].asObject(rt);
  auto age = obj.getProperty(rt, "age").asNumber();
  
  // 네이티브 결과를 JS object로 만들어 반환
  jsi::Object result(rt);
  result.setProperty(rt, "ok", jsi::Value(true));
  return result;
}

// 핵심: 직렬화는 없지만 "Value 객체 생성/해석" 은 여전히 비용이다.
//       특히 깊은 객체나 큰 배열에서는 이 변환이 누적된다.
```

---

## 🔬 내부 동작 원리 — "경계 = 비용"의 정체

### 1. 경계 비용의 다섯 가지 원천

```
[원천 1] 표현 변환
  JSString ↔ NSString/std::string
  JSObject ↔ NSDictionary/Map
  깊이가 깊을수록 누적

[원천 2] 직렬화 (Old Bridge만)
  JSON.stringify → 문자열
  JSON.parse → 객체
  큰 데이터(이미지 byte, 긴 문자열)에서 치명적

[원천 3] 큐 hop (Old Bridge만)
  JS 큐 → 네이티브 큐로 dispatch
  최소 한 프레임 지연
  비동기 강제

[원천 4] 호출 자체의 오버헤드
  함수 포인터 호출, 가드, 예외 처리
  횟수가 많으면 합산이 커짐

[원천 5] 스레드 동기화
  네이티브 자원을 JS 스레드에서 만지려면 dispatch 필요
  반대 방향도 마찬가지
```

### 2. 호출 한 번의 실제 비용 분해 — 같은 동작 두 가지 방식

```
시나리오: { items: [1,2,3,...,1000] } 을 네이티브로 보낸다

[Bridge 경로]
  JS 스레드:
    JSON.stringify(payload)         → 1500μs (1000개 직렬화)
    MessageQueue.enqueueNative()    → 100μs (큐 push)
  네이티브:
    JSON 파싱                       → 2000μs
    NSArray/ArrayList 구성          → 500μs
  합계: ~4100μs (4ms)
  + 호출이 비동기 → 다음 tick까지 대기

[JSI 경로]
  JS 스레드:
    HostFunction 호출              → 5μs
  C++ 측:
    jsi::Array 순회 1000회          → 200μs
    NSArray/ArrayList 구성          → 200μs
  합계: ~400μs (0.4ms)
  + 동기 호출 → 즉시 반환
  
  → 약 10배 빠름. 더 중요한 건 "비동기 강제"가 없다는 점.
```

### 3. 왜 큰 페이로드가 특히 치명적인가

```
경계를 넘는 페이로드의 크기별 비용 (Old Bridge)

  100 바이트   :   0.05 ms
  1 KB        :   0.3 ms
  10 KB       :   2 ms
  100 KB      :   18 ms (한 프레임 초과)
  1 MB        :   180 ms (앱이 멈춘 듯)
  10 MB       :   1800 ms (확실히 멈춤)

원인: JSON 직렬화/파싱이 O(N) + GC 압력
      특히 이미지 바이트나 로그 데이터를 그대로 보내면 즉시 한계
      
설계 원칙:
  "데이터 자체"가 아니라 "ID + 메타데이터" 만 경계로 보낸다
  실제 데이터는 네이티브 측 저장소 / 공유 메모리에 두고
  JS는 그것의 핸들을 들고 다닌다 (RCTImageLoader의 캐시 ID 등)
```

### 4. 경계의 본질적 비대칭성

```
JS → 네이티브:
  쉬움. 직렬화/JSI로 인자만 넘기면 됨.
  
네이티브 → JS:
  어려움. JS는 자기 스레드에서만 실행 가능.
  → 네이티브가 비동기로 dispatch 해서 JS 측 콜백을 깨워야 함
  → 이벤트는 모두 "지연된 호출"
  
결과: 터치 → JS 콜백 → 상태 변경 → 화면 갱신의 사이클이
      반드시 비대칭 비용을 가짐
      이게 RN에서 "이벤트 응답 지연" 의 본질적 이유
```

---

## 💻 실험으로 확인하기

### 실험 1: 같은 데이터를 N번 왕복시켜 보기

```javascript
import { NativeModules } from 'react-native';
const { EchoModule } = NativeModules;

async function measureRoundTrip(payload, iterations = 1000) {
  const start = Date.now();
  for (let i = 0; i < iterations; i++) {
    await EchoModule.echo(payload);
  }
  return Date.now() - start;
}

// 페이로드 크기별 측정
const tiny  = { x: 1 };
const small = { items: Array(10).fill('a') };
const large = { items: Array(1000).fill('hello world') };

measureRoundTrip(tiny, 1000);  // 예: 50ms
measureRoundTrip(small, 1000); // 예: 300ms
measureRoundTrip(large, 1000); // 예: 4000ms
// → 페이로드가 클수록 경계 비용이 선형 이상으로 증가
```

### 실험 2: 두 세계의 객체 수명 분리 확인

```javascript
// JS 측에서 ref를 들고 있어도 네이티브 측이 정리하면 끝
let savedRef;

function Holder() {
  return <View ref={r => savedRef = r} />;
}

// 컴포넌트 언마운트 후
// savedRef는 여전히 JS 객체로는 살아 있지만
// 실제 UIView는 메인 스레드에서 해제됨
// savedRef.measure((x,y,w,h) => ...) 호출 시
// → 콜백이 안 오거나 (0,0,0,0) 반환
// → "유효한 컴포넌트가 아닙니다" 경고
```

### 실험 3: JSI HostObject로 두 세계의 객체 공유 흉내

```cpp
// 네이티브 측 데이터를 JS 객체처럼 노출
class UserStore : public jsi::HostObject {
  std::unordered_map<std::string, std::string> data_;
public:
  jsi::Value get(jsi::Runtime& rt, const jsi::PropNameID& name) override {
    auto key = name.utf8(rt);
    auto it = data_.find(key);
    return it != data_.end() 
      ? jsi::String::createFromUtf8(rt, it->second) 
      : jsi::Value::undefined();
  }
};

// JS 측:
// const store = global.__userStore;
// console.log(store.alice); // → C++의 data_["alice"] 가 lookup됨
// 데이터 복제 없이 두 세계가 같은 정보에 접근
```

---

## 📊 측정

```
경계 비용의 패턴별 측정 — iPhone 13, RN 0.74

  단순 함수 호출 (인자 없음):
    Bridge : 0.5 ms (왕복) — 비동기 강제로 다음 tick 대기
    JSI    : 0.005 ms (왕복) — 동기 직접 호출
    → 100배 차이

  작은 객체 전달 ({x: 1, y: 2}):
    Bridge : 0.6 ms
    JSI    : 0.01 ms
    → 60배 차이

  1000개 아이템 배열:
    Bridge : 4 ms
    JSI    : 0.4 ms
    → 10배 차이

  100KB 문자열:
    Bridge : 18 ms (한 프레임 초과)
    JSI    : 0.8 ms
    → 22배 차이

  10MB 바이너리:
    Bridge : 1800 ms (앱이 멈춤)
    JSI    : 80 ms (여전히 비싸지만 가능)
    JSI + ArrayBuffer 공유 : 1 ms (포인터만 전달)
    → 큰 데이터는 표현 변환 자체를 회피해야

핵심:
  Bridge에서는 호출 빈도와 페이로드 크기 둘 다 비용
  JSI에서도 페이로드 크기는 비용 (변환 필요)
  진짜 큰 데이터는 공유 메모리/ArrayBuffer로 우회
```

---

## 🤔 트레이드오프

```
두 세계 분리의 본질:
  ✅ JS 엔진의 GC와 네이티브의 메모리 모델을 깔끔히 분리
  ✅ JS 엔진 교체(JSC→Hermes)가 네이티브에 영향 적음
  ✅ 네이티브 OS 업데이트와 JS 로직 변경이 독립
  ❌ 모든 통신이 비용 → "JS는 가볍게, 자주 부르지 말기" 가 RN 작성의 핵심
  ❌ 객체 동기화가 자동이 아님 → ref 관리, 캐시 무효화가 까다로움
  ❌ 디버깅이 어려움 (두 세계를 동시에 봐야)

언제 경계를 신경 쓰지 않아도 되나:
  단발성 호출 (앱 시작 시 모듈 초기화 등)
  작은 데이터의 가끔 호출
  사용자가 알아챌 수 없는 백그라운드 작업

언제 경계 비용이 결정적인가:
  매 프레임 호출 (애니메이션, 제스처 추적)
  큰 데이터 반복 전송 (이미지, 로그)
  많은 컴포넌트의 동시 갱신 (큰 리스트)
  네이티브 결과를 즉시 받아야 하는 경우 (동기 측정)
```

---

## 📌 핵심 정리

```
RN은 본질적으로 두 세계가 분리된 시스템
  JS 세계  : JS 엔진의 힙, GC, 동적 타입
  네이티브 세계: OS 객체, refcount/JVM GC, 정적 타입

두 세계는 메모리 표현이 다르다
  같은 정보가 양쪽에 별도로 존재
  변환·복제·동기화가 필요

경계 = 비용
  표현 변환 (모든 경계)
  직렬화 (Old Bridge만)
  큐 hop과 비동기 강제 (Old Bridge만)
  호출 자체의 오버헤드
  스레드 동기화

설계 원칙
  데이터 자체가 아니라 "ID + 메타데이터" 만 경계로
  큰 데이터는 네이티브 측에 두고 핸들만 공유
  Bridge에서는 호출 빈도와 페이로드 크기 둘 다 줄이기
  JSI에서도 깊은 객체 변환은 비용

다음 챕터 예고
  04 → 렌더 흐름 전체를 ASCII 다이어그램으로
  05 → Bridge → JSI의 본질적 전환
```

---

## 🤔 생각해볼 문제

**Q1.** "두 세계 사이에 같은 정보가 두 번 존재한다"는 명제가 RN 앱의 메모리 사용에 어떻게 나타나는가? 1만 개 아이템 리스트를 표시한다면 메모리는 어떻게 쌓이는가?

**Q2.** Flutter는 "두 세계"가 없다. Dart 코드와 렌더링 엔진이 같은 프로세스 안에서 같은 객체 모델을 공유한다. 이 차이가 RN 대비 어떤 장점과 단점을 만드는가?

**Q3.** "경계는 곧 비용"이라는 명제를 받아들이면, RN의 새 아키텍처가 "Bridge를 더 빠르게 만들기"가 아니라 "Bridge를 제거하기" 로 방향을 잡은 이유를 어떻게 설명할 수 있는가?

> 💡 **해설**
>
> **Q1.** 메모리는 양 세계에 거의 두 배로 쌓인다. 1만 개 아이템 각각이 JS에서 객체(이름, 가격, ...)로 존재하고, 네이티브에서도 UILabel/TextView가 각각 텍스트 값을 보존한다. 이미지가 있다면 JS는 URI 문자열만 들지만 네이티브는 디코딩된 비트맵(이미지 크기 × 4바이트)을 GPU에 올린다. 또 React Fiber 트리, Shadow 트리, 네이티브 뷰 트리가 세 곳에 동시에 존재할 수 있다. 그래서 큰 리스트에는 가상화(FlatList/FlashList)가 필수 — 화면에 보이지 않는 항목의 네이티브 뷰는 해제되고 JS 데이터만 유지된다. 만약 가상화 없이 1만 개를 전부 마운트하면 보통 100~300MB의 추가 메모리가 사용된다.
>
> **Q2.** Flutter는 Dart VM 안에 위젯 트리, Element 트리, RenderObject 트리가 모두 같은 Dart 객체로 존재한다. 즉 "두 세계의 동기화" 라는 문제 자체가 없다. 장점: 데이터 변환·복제 비용이 0이고, 렌더링과 로직이 같은 스레드에서 같은 메모리를 공유해 매우 예측 가능한 성능 곡선을 가진다. 단점: 진짜 네이티브 뷰(UIScrollView, UITextField)를 쓰지 않으므로 OS의 시스템 컴포넌트 통합이 모두 자체 구현이 되어야 한다. iOS 17에 다이내믹 아일랜드가 나와도 Flutter 앱은 자동으로 따라가지 못한다. 즉 RN은 "두 세계의 비용을 감수하면서 시스템 통합을 얻고", Flutter는 "시스템 통합을 포기하면서 비용을 없앤다".
>
> **Q3.** Bridge의 본질적 한계는 단순한 속도가 아니라 ① 직렬화가 항상 일어남 ② 비동기 큐 모델 강제 ③ 동기 측정 불가 였다. 더 빠른 직렬화기를 만들거나 큐를 최적화해도 ②③은 사라지지 않는다 — 구조적 한계다. 그래서 답은 "Bridge 자체를 제거하고 JS와 네이티브를 같은 스레드에서 직접 잇는다"가 되었다. JSI는 JS 엔진에 C++로 직접 접근하는 얇은 계층이라 직렬화도 큐도 없다. 표현 변환의 비용은 남지만 ②③ 문제는 사라진다. "더 좋은 Bridge"가 아니라 "Bridge가 없는 RN"이 New Architecture의 핵심이다.

---

<div align="center">

**[⬅️ 이전: 스레드 모델](./02-thread-model.md)** | **[다음: 렌더 흐름 한눈에 ➡️](./04-render-flow.md)**

</div>
