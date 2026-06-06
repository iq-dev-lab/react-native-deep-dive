# 동기 호출 — 직렬화 없이 같은 스레드에서 직접 호출

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- "JSI는 동기 호출이 가능하다"는 말의 정확한 콜스택 의미는?
- `jsi::Function::call`이 호출되면 어느 스레드에서 무엇이 실행되는가?
- Bridge에서 불가능했던 `measure(view) → 즉시 width 반환`이 JSI에서 가능한 이유는?
- 동기 호출이 가능해진다는 게 왜 위험하기도 한가?
- "동기 가능"과 "항상 동기로 호출해야 함"은 어떻게 다른가?

---

## 🔍 왜 이게 존재하는가

### 문제: 비동기 강제는 UI 흐름을 깨뜨린다

```javascript
// 문제 상황 1: 레이아웃 측정 후 즉시 결정해야 하는 UI
// 예: 텍스트가 한 줄이면 정렬을 가운데, 두 줄 이상이면 좌측 정렬

// 구형 Bridge
this.measureText(text, (width, height) => {
  // 이 콜백은 다음 batch tick에 도착
  // 그 사이에 이미 한 번 렌더링이 일어남
  // → 첫 프레임에서 잘못된 정렬로 그려졌다가
  //   두 번째 프레임에서 교정되며 "깜빡임"
  this.setState({ align: height > 20 ? 'left' : 'center' });
});
```

```javascript
// 문제 상황 2: 제스처 응답 — 손가락 위치에 즉시 반응
// 예: 드래그 중인 요소 아래의 가장 가까운 drop target 찾기

// 구형 Bridge
onTouchMove(event) {
  // 매 프레임(16ms)마다 호출됨
  NativeModules.LayoutQuery.findDropTarget(x, y, (targetId) => {
    // 이미 다음 프레임이 지나가버림
    // 손가락은 이미 다른 위치
    // → 한 프레임 지연된 하이라이트
  });
}
```

```
비동기 강제가 만드는 실제 증상:
  레이아웃 깜빡임   — 잘못 그렸다가 한 프레임 뒤 교정
  제스처 지연       — 손가락 추적이 한 박자 늦음
  스크롤 끊김       — 동기 측정 불가로 헤더 위치 보정이 지연
  애니메이션 점프   — 키프레임 사이의 보간 값을 동기로 못 받음

근본 원인:
  Bridge는 메시지 큐 기반 → 모든 호출이 "다음 tick"으로 미뤄짐
  현재 프레임에서 결과를 받을 방법이 구조적으로 없음

해결:
  메시지 큐 자체를 없애고 같은 스레드에서 함수 호출로 만든다 → JSI
```

---

## 😱 잘못된 이해

### Before: "JSI는 동기다" = "모든 호출을 동기로 써야 한다"

```javascript
// ❌ 잘못된 사용 패턴
// "JSI니까 콜백/Promise 안 쓰고 동기로 쓰자"
function downloadAndSave(url) {
  const bytes = global.HttpClient.fetchSync(url);     // 500ms 네트워크
  global.FileSystem.writeSync('/tmp/file', bytes);    // 200ms 디스크
  // → JS 스레드 700ms 차단, UI 완전 멈춤
}

// ✅ 실제:
// JSI는 "동기 호출을 가능하게" 할 뿐 모든 호출을 동기로 만들지 않는다.
// 무거운 작업은 여전히 비동기로 보내야 한다.
// 동기는 "그 자리에서 답이 나와야 하는 짧은 호출"용.
```

### Before: 같은 스레드라는 게 항상 JS 스레드라는 뜻

```cpp
// ❌ 잘못된 이해
// "JSI는 같은 스레드에서 호출되므로 항상 JS 스레드에서 실행된다"

// ✅ 실제:
// JSI는 "Runtime이 살아 있는 스레드"에서 호출됨.
// 일반적으로 그 스레드가 JS 스레드인 것뿐.
// Fabric의 일부 호출은 Background 스레드의 Runtime에서 실행될 수 있음.
// Worklet(Reanimated)은 별도 UI 스레드의 Runtime을 만들어 거기서 동기 호출.
```

### Before: 동기 호출 = 빠른 호출

```cpp
// ❌ 잘못된 이해
// "동기로 부르니까 빠르다"

// ✅ 실제:
// "동기"는 "응답을 기다린다"는 뜻이지 "빠르다"가 아니다.
// 무거운 동기 호출은 JS 스레드를 완전히 막는다.
// 빠른 것은 "디스패치 비용"이지 "실행 시간"이 아니다.
// Bridge: 디스패치 ~5μs + 실행 N
// JSI   : 디스패치 ~0.1μs + 실행 N
// → N이 1초라면 둘 다 ~1초. JSI가 자동으로 빠르지 않다.
```

---

## ✨ 올바른 이해와 패턴

### After: 동기 호출 = "같은 콜스택에서 답이 나옴"

```
정의:
  JSI 동기 호출 = "JS 함수 호출에서 시작한 콜스택이
                  C++ 프레임을 거쳐 다시 JS로 돌아올 때까지
                  스레드를 떠나지 않고, 큐를 거치지 않고,
                  중간에 다른 작업이 끼어들지 않는다"

콜스택의 모습:
  [JS]   fn(arg)
  [C++]  jsi::Function::call
  [C++]  HostFunction lambda
  [C++]  nativeImpl(arg)
         ↓ 결과 계산
  [C++]  return Value(result)
  [C++]  콜스택 popping
  [JS]   const x = fn(arg);  // x에 즉시 값이 들어옴
  [JS]   다음 줄 실행
```

### After: "그 자리에서 답이 나와야 하는 호출"에만 동기

```javascript
// ✅ 동기가 맞는 경우
const w = global.UIManager.measure(viewTag);  // 즉시 width 필요
if (w > 200) { ... }

// ✅ 비동기가 맞는 경우 (JSI여도)
const data = await global.Database.query(sql);   // 디스크 I/O
const img = await global.ImageLoader.load(url);  // 네트워크

// 핵심 판단 기준:
//  "이 호출이 16ms 안에 끝나는가?"
//  "끝나야만 다음 줄이 의미 있는가?"
//  둘 다 YES → 동기, 하나라도 NO → 비동기로 보내라
```

```cpp
// C++ 측에서 "이건 무거우니 비동기로" 같은 결정을 내릴 수도 있다
auto query = Function::createFromHostFunction(
    rt, PropNameID::forAscii(rt, "query"), 1,
    [](Runtime& rt, const Value&, const Value* args, size_t) {
        std::string sql = args[0].asString(rt).utf8(rt);

        // Promise 반환 — JS는 await로 받음
        auto Promise = rt.global().getPropertyAsFunction(rt, "Promise");
        auto executor = Function::createFromHostFunction(
            rt, PropNameID::forAscii(rt, "executor"), 2,
            [sql](Runtime& rt, const Value&,
                  const Value* args, size_t) -> Value {
                auto resolve = std::make_shared<Function>(
                    args[0].asObject(rt).asFunction(rt));

                // 백그라운드 스레드에서 실행
                std::thread([&rt, sql, resolve]() {
                    auto result = runHeavyQuery(sql);
                    // JS 스레드로 돌아와서 resolve 호출 (jsCallInvoker 사용)
                    callOnJsThread([&rt, resolve, result]() {
                        resolve->call(rt, Value(result));
                    });
                }).detach();

                return Value::undefined();
            });
        return Promise.callAsConstructor(rt, executor);
    });
```

---

## 🔬 내부 동작 원리 — 콜스택이 한 줄로 이어진다

### 1. JS 측에서 함수 호출이 일어나는 순간

```
Hermes 바이트코드에서 함수 호출 (개념):

  bytecode: CALL r0, r1, 2
            ; r0 = result, r1 = function, 2 = arg count

  인터프리터 루프:
    1) r1의 Value를 가져옴 → 그 안의 pointer가 NativeFunction을 가리킴
    2) NativeFunction은 C++ 함수 포인터를 들고 있음
    3) 그 자리에서 C++ 함수 호출 → return value를 r0에 저장
    4) 인터프리터는 다음 바이트코드로 진행
```

### 2. HostFunction의 정체

```cpp
// 등록 시점 (C++)
auto fn = Function::createFromHostFunction(
    rt,
    PropNameID::forAscii(rt, "measure"),
    1,
    [](Runtime& rt, const Value&, const Value* args, size_t) -> Value {
        int viewTag = (int)args[0].asNumber();
        auto dim = nativeMeasure(viewTag);  // 동기 측정
        auto obj = Object(rt);
        obj.setProperty(rt, "width",  Value(dim.w));
        obj.setProperty(rt, "height", Value(dim.h));
        return Value(rt, obj);
    });
rt.global().setProperty(rt, "measure", fn);
```

```
엔진 내부에 등록되는 것:
  global.measure → NativeFunction 객체
                   └─ hostFunction_ : std::function<Value(...)>
                                     ↑ 등록한 람다 그대로

JS에서 measure(123) 호출 시:
  1) 인터프리터: global.measure를 가져옴
  2) NativeFunction.hostFunction_을 그 자리에서 호출
  3) 람다 본문이 같은 스레드에서 실행
  4) 반환된 Value를 JS 스택에 푸시
```

### 3. 동기 호출 흐름 다이어그램

```
시간축 →

JS 스레드:
  ┌─────────────────────────────────────────┐
  │ JS code                                 │
  │  ┌──── measure(view) ────┐              │
  │  │                       │              │
  │  │ [C++ HostFunction]    │              │
  │  │   nativeMeasure(...)  │              │
  │  │                       │              │
  │  └───────────────────────┘              │
  │  const w = ...;  // 즉시 사용 가능       │
  │  if (w > 200) ...                       │
  └─────────────────────────────────────────┘

같은 스레드, 끊김 없음.

비교 — 구형 Bridge:
JS 스레드:                  Native 스레드:
  ┌──────────────┐
  │ measure(...) │── 큐 ────►┌─────────────┐
  │ (콜백 등록)  │            │ 큐 pop      │
  └──────────────┘            │ 측정        │
                              │ 결과 큐 push│
  ┌──────────────┐            └─────────────┘
  │ 다른 일      │                  │
  └──────────────┘                  │
  ┌──────────────┐                  │
  │ 콜백 실행    │◄──── 큐 ─────────┘
  └──────────────┘
  → 시간 차이 ~16ms, 중간에 다른 일 끼어듦
```

### 4. 동기여도 무거우면 위험한 이유

```
JS 스레드의 책임:
  React 재조정, 이벤트 디스패치, 타이머, 마이크로태스크 등

JSI 호출이 100ms 동안 동기로 실행되면:
  [JS thread] ────[100ms blocked]────────
                              ↑
                  그 시간 동안 마이크로태스크, 타이머,
                  pending 이벤트 모두 멈춤
                  → UI 응답성 즉시 저하

규칙:
  동기 JSI 호출의 본문은 "16ms 훨씬 아래"에서 끝나야 한다.
  주로 메모리 조회, 캐시 히트, 동기 측정, 작은 계산.
  네트워크/디스크/큰 계산은 동기여서는 안 된다.
```

---

## 💻 실험으로 확인하기

### 실험 1: 동기 측정으로 깜빡임 제거

```cpp
// 동기 measure 노출
auto measureFn = Function::createFromHostFunction(
    rt, PropNameID::forAscii(rt, "nativeMeasure"), 1,
    [](Runtime& rt, const Value&, const Value* args, size_t) {
        int tag = (int)args[0].asNumber();
        auto dim = uiManager.measure(tag);  // C++ 동기 호출
        auto obj = Object(rt);
        obj.setProperty(rt, "w", Value(dim.w));
        obj.setProperty(rt, "h", Value(dim.h));
        return Value(rt, obj);
    });
rt.global().setProperty(rt, "nativeMeasure", measureFn);
```

```jsx
// JS — 첫 렌더에 정확한 위치 잡기
function Tag({ viewRef, text }) {
  const [layout, setLayout] = useState(null);

  useLayoutEffect(() => {
    if (viewRef.current) {
      const { w, h } = global.nativeMeasure(viewRef.current);
      // 동기 — 다음 렌더 사이클이 아닌 즉시 사용
      setLayout({ w, h });
    }
  }, []);

  // Bridge 시절: 깜빡임 발생 (첫 프레임 빈 layout, 다음 프레임 채워짐)
  // JSI       : 첫 렌더부터 정확한 위치
  return <View style={{ width: layout?.w }}>{text}</View>;
}
```

### 실험 2: 동기 호출의 콜스택 캡처

```javascript
// JS — 의도적으로 예외 던지기
function inspect() {
  global.throwingHostFunction();
}

// throwingHostFunction은 C++에서 std::runtime_error 던짐
// → JSI가 JSError로 변환 → JS Error로 전파
try {
  inspect();
} catch (e) {
  console.log(e.stack);
}

// 출력 예:
//   Error: native exception
//     at throwingHostFunction (native)  ← C++ 프레임이 스택에 보임
//     at inspect (App.js:5)
//     at handler (App.js:12)
// → 한 콜스택임이 증명됨
```

### 실험 3: 동기 호출이 JS 스레드를 막는 것 시연

```jsx
function Demo() {
  const [progress, setProgress] = useState(0);

  // 0.1초마다 progress++ — 정상이면 1초에 10번 증가
  useEffect(() => {
    const id = setInterval(() => setProgress(p => p + 1), 100);
    return () => clearInterval(id);
  }, []);

  const heavySync = () => {
    global.nativeBusyLoop(2000);  // C++에서 2초 동안 동기 루프
  };

  return (
    <>
      <Text>{progress}</Text>
      <Button title="Heavy sync" onPress={heavySync} />
    </>
  );
}
// 버튼 누른 후 2초 동안 progress가 멈춤
// → 동기여도 JS 스레드를 막으면 UI는 정지
```

---

## 📊 측정

```
1만 번 호출 반복 — iPhone 15, RN 0.74, Hermes

  Bridge measure (구형):
    총 시간       : ~165ms
    호출당 평균   : ~16.5μs
    UI 영향       : 각 호출이 다음 frame까지 도착, 깜빡임 빈도 ↑

  JSI measure (동기):
    총 시간       : ~3.2ms
    호출당 평균   : ~0.32μs
    UI 영향       : 같은 프레임에 결과 사용, 깜빡임 0

차이 분해:
  Bridge 16.5μs = 직렬화 5 + 큐 4 + 디스패치 5 + 역직렬화 2.5
  JSI    0.32μs = HostFunction 호출 0.1 + 측정 0.2 + Value 변환 0.02

레이아웃 측정 후 setState — 깜빡임 횟수 (3분 사용)
  Bridge: 평균 27회
  JSI   : 0회

동기 호출의 위험성 — JSI 호출 본문이 100ms 걸린다면
  JS 스레드 100ms 차단
  60fps 환경에서 ≈ 6프레임 드롭
  → 동기는 "디스패치 비용" 절감 도구이지 "긴 작업 처리" 도구가 아니다.
```

---

## 🤔 트레이드오프

```
동기 JSI 채택:
  ✅ 같은 프레임 안에서 측정 → setState 가능 (깜빡임 제거)
  ✅ 콜스택이 이어져 디버깅·예외 전파가 자연스러움
  ✅ 디스패치 오버헤드 사실상 0
  ✅ Promise/콜백 관리 비용 0
  ❌ 본문이 길면 JS 스레드 차단 → 즉시 UI 멈춤
  ❌ 동기 안에서 또 비동기를 호출하면 데드락 위험
  ❌ 백그라운드 스레드의 작업을 동기로 받으려면 별도 패턴 필요

동기로 가야 할 호출:
  메모리 조회·캐시 히트         (<100μs)
  레이아웃/뷰 측정             (<1ms)
  작은 계산·바이트 검사        (<1ms)
  설정값 조회                  (<10μs)

비동기로 가야 할 호출 (JSI여도):
  네트워크 요청
  디스크 I/O
  무거운 이미지·비디오 디코딩
  암호화·압축 (KB 이상)
  데이터베이스 쿼리

다음 챕터로 이어짐:
  HostObject가 동기 호출을 객체 인터페이스로 노출
  TurboModule이 동기/비동기 호출을 자동 코드 생성
```

---

## 📌 핵심 정리

```
동기 호출의 정의
  같은 스레드, 같은 콜스택에서 답이 나옴
  큐 없음, 직렬화 없음, 디스패치 지연 없음
  콜스택: [JS frame] → [C++ HostFunction] → [C++ nativeImpl] → return

가능해진 것
  레이아웃 측정 후 즉시 setState (깜빡임 제거)
  제스처 중간에 동기 hit-test
  C++ 콜스택과 JS 콜스택이 이어진 디버깅
  예외가 자연스럽게 전파

여전히 조심해야 할 것
  무거운 호출을 동기로 부르면 JS 스레드 차단
  동기여도 16ms 안에 끝나야 60fps 유지
  네트워크/디스크/대용량 처리는 비동기로 분리

"동기 가능"과 "항상 동기"는 다르다
  JSI는 두 선택지를 모두 준 것뿐
  무엇을 동기로, 무엇을 비동기로 보낼지는 모듈 작성자 책임

다음 챕터 예고
  03 → HostObject: 동적 프로퍼티/메서드를 C++로 구현
  05 → 메모리·생명주기: 동기 호출 안에서 잡은 Value의 수명
  06 → Bridge vs JSI 정량 비교
```

---

## 🤔 생각해볼 문제

**Q1.** 어떤 RN 개발자가 "JSI를 켰으니 모든 네이티브 호출을 동기로 바꾸자"고 한다. 이 결정이 어떤 시나리오에서 앱을 더 느리게 만들 수 있는지 구체적인 예와 함께 설명하라.

**Q2.** 동기 JSI 호출 안에서 백그라운드 스레드로 작업을 던지고 결과를 즉시 받고 싶다고 한다. 이게 왜 데드락 또는 잘못된 패턴인가? 올바른 대안은 무엇인가?

**Q3.** `useLayoutEffect`에서 `global.nativeMeasure(viewRef)`를 호출한다고 가정하자. 같은 코드를 `useEffect`에서 호출하는 것과 어떤 차이가 있는가? JSI의 동기성이 이 차이에서 어떤 역할을 하는가?

> 💡 **해설**
>
> **Q1.** 디스크 I/O, 네트워크, 큰 계산을 동기로 바꾸면 JS 스레드가 그 시간만큼 완전히 차단된다. 예를 들어 사용자 프로필을 동기로 디스크에서 읽는 코드는 캐시 미스 시 50~200ms를 잡아먹고, 그 사이 모든 UI 이벤트·타이머·애니메이션 프레임이 멈춘다. Bridge라면 그 작업이 백그라운드에서 진행되는 동안 UI는 살아 있다. 즉 "디스패치 비용"은 줄어들지만 "총 사용자 체감 시간"은 더 나빠진다. 핵심은 "그 자리에서 답이 나와야 의미 있는 짧은 호출"에만 동기를, 나머지는 명시적 비동기로 유지해야 한다는 것이다.
>
> **Q2.** 동기 HostFunction 안에서 `std::thread`로 작업을 던지고 그 결과를 `future.get()`으로 기다리면, JS 스레드가 그 동안 멈춘다. 더 나쁜 경우는 백그라운드 스레드가 결과를 JS 스레드에 돌려주려고 `jsCallInvoker->invokeAsync`로 큐에 푸시할 때다. JS 스레드는 future.get으로 멈춰 있으므로 큐를 비울 기회가 없다 → 영원히 대기. 올바른 대안은 두 가지다. (1) 동기 호출 안에서 끝낼 수 있을 만큼만 동기로 처리하고 무거운 부분은 Promise/콜백으로 비동기 반환. (2) C++ 측에서 백그라운드 작업을 시작하고 즉시 작업 ID만 반환한 뒤 완료 시 JS에 콜백. "동기로 호출하지만 응답은 비동기"가 합리적 분리.
>
> **Q3.** `useEffect`는 페인트 이후 실행 — 사용자가 빈 화면을 한 프레임 보고 난 뒤 측정 결과로 다시 그려진다. `useLayoutEffect`는 React가 DOM/Native 트리를 커밋한 직후, 페인트 이전에 실행 — 같은 프레임 안에서 측정 후 setState하면 React가 두 번째 렌더링을 동기로 처리해 페인트는 한 번만 일어난다. 여기서 핵심은 useLayoutEffect 자체가 동기 측정을 요구한다는 점이다. measure가 비동기(Bridge)라면 useLayoutEffect 안에서 호출해도 결과가 다음 tick에 도착하므로 효과가 없다 — 결국 깜빡임이 생긴다. JSI의 동기성이 useLayoutEffect를 의미 있게 만든다. 즉 React의 동기 효과 훅과 JSI의 동기 호출 가능성이 결합해 "첫 프레임에 정확한 레이아웃"이 가능해진다.

---

<div align="center">

**[⬅️ 이전: JSI란](./01-what-is-jsi.md)** | **[다음: HostObject ➡️](./03-host-object.md)**

</div>
