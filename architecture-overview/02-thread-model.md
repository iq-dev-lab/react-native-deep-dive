# 스레드 모델 — JS·Main·Shadow 스레드의 분업

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- RN 앱이 실행될 때 정확히 몇 개의 스레드가 뜨고, 각각 무엇을 소유하는가?
- "JS 스레드가 막히면 UI가 안 멈춘다" 라는 말은 어떤 의미에서 사실인가?
- Shadow 스레드는 어디에서 왔고, 왜 별도 스레드여야 했는가?
- 메인(UI) 스레드에서 절대 하지 말아야 할 일은 무엇인가?
- React의 `setState`가 UI에 반영되기까지 몇 개의 스레드를 거치는가?

---

## 🔍 왜 이게 존재하는가

### 문제: 한 스레드가 모든 일을 하면 사용자가 끊김을 느낀다

```
모바일 디스플레이의 물리적 제약:
  60Hz : 한 프레임 = 16.67ms
  120Hz : 한 프레임 = 8.33ms

  → 이 시간 안에 "다음 프레임을 그릴 준비"가 끝나야 한다
  → 끝나지 않으면? 같은 프레임을 한 번 더 표시 = "끊김(jank)"
```

```javascript
// 한 스레드 모델이라면 어떻게 되는가
function handleScroll(event) {
  const items = generateThousands(); // 50ms 계산
  setState({ items });               // React 트리 재구성 20ms
  // → 총 70ms = 4프레임이 통째로 사라진다
  // → 그 동안 스크롤 위치도 멈춘다 (사용자가 즉시 알아챔)
}
```

```
세 종류의 일은 서로 다른 특성을 가진다:

  [A] 사용자 코드 (JS) — React 트리 평가, 비즈니스 로직
      특성: 양은 많지만, 한 프레임 안에 안 끝나도 "치명적"이진 않다
            (잠깐 멈췄다가 다시 갱신되어도 사용자가 어느 정도 용인)

  [B] 레이아웃 계산 — Flexbox(Yoga)
      특성: CPU 바운드, 순수 함수적, JS 결과를 받아 좌표를 만든다
            JS와 분리 가능하고 분리하면 둘이 동시에 일할 수 있다

  [C] 화면 갱신 — UIView/android.View 조작, 이벤트 수신
      특성: 절대 끊기면 안 됨. 시스템이 정해진 시점에만 호출
            iOS는 CADisplayLink, Android는 Choreographer

  → 셋을 한 스레드에 묶으면 [C]가 [A]/[B]에 의해 막혀버린다
  → 셋을 분리하면 [C]는 항상 부드럽게 유지된다
```

---

## 😱 잘못된 이해

### Before: RN은 멀티스레드니까 알아서 빠르다

```javascript
// ❌ 잘못된 이해
// "JS 스레드, UI 스레드, Shadow 스레드가 있으니 자연스럽게 병렬 처리되고 빠르다"

// ✅ 실제:
// JS 스레드는 단일 스레드다. 무거운 작업을 그대로 쓰면 막힌다.
// UI 스레드도 단일 스레드다. 네이티브 측에서 무거운 일을 하면 끊긴다.
// "스레드가 여러 개"라는 사실은 "각각이 분업한다"는 의미일 뿐
// "모든 일이 자동 병렬화"가 아니다.
```

### Before: setState하면 즉시 화면이 바뀐다

```javascript
// ❌ 잘못된 이해
this.setState({ count: 1 });
// "이 줄 다음에는 화면에 새 값이 그려져 있다"

// ✅ 실제:
// setState는 JS 스레드에서 "다시 그리세요"라는 의도를 발행할 뿐.
// 실제 화면 갱신은 적어도 3단계를 거친다:
//   1) JS 스레드: React 트리 재구성
//   2) Shadow 스레드: Yoga 레이아웃 계산
//   3) Main 스레드: 네이티브 뷰 업데이트 + 다음 vsync에서 픽셀 합성
// 즉 setState 호출 시점과 화면 변화 시점 사이에는 비동기 격차가 있다.
```

### Before: JS 스레드가 끊기면 앱이 다 멈춘다

```javascript
// ❌ 잘못된 이해
while (true) { /* JS 무한 루프 */ }
// "이 순간 앱 전체가 멈춘다"

// ✅ 실제:
// JS 스레드는 멈춰도 Main(UI) 스레드는 계속 돈다.
// → 이미 표시된 화면의 스크롤은 OS 수준에서 계속 가능 (UIScrollView 자체 동작)
// → 시스템 애니메이션, 키보드 입력 표시는 계속됨
// → 단, "JS가 응답해야 하는 동작" (버튼 onPress 후 상태 변경 등)은 막힘
// "전체가 멈추는 듯한 느낌"의 정체는 JS 의존 동작들 때문이지
// 메인 스레드가 멈춘 것은 아니다.
```

---

## ✨ 올바른 이해와 패턴

### After: 세 스레드의 분업

```
RN 앱 프로세스 내부:

  ┌─────────────────────────────────────────────────────────┐
  │ [JS 스레드]                                             │
  │   소유:                                                 │
  │     - React Fiber 트리                                  │
  │     - 모든 사용자 정의 코드 (컴포넌트 함수, 이벤트)     │
  │     - JS 엔진 (Hermes/JSC) 인스턴스 1개                 │
  │     - MessageQueue (Old Arch) / JSI runtime (New)       │
  │   할 수 있는 것: 트리 결정, 이벤트 핸들러, 비즈니스     │
  │   할 수 없는 것: 직접 픽셀 그리기, 동기 측정(Old)       │
  └─────────────────────────────────────────────────────────┘

  ┌─────────────────────────────────────────────────────────┐
  │ [Shadow 스레드]                                         │
  │   소유:                                                 │
  │     - ShadowNode 트리 / Fabric의 C++ ShadowTree         │
  │     - Yoga 레이아웃 엔진 (C++)                          │
  │   할 수 있는 것: Flexbox 계산, 좌표 결정                │
  │   할 수 없는 것: 네이티브 뷰 조작, JS 호출              │
  └─────────────────────────────────────────────────────────┘

  ┌─────────────────────────────────────────────────────────┐
  │ [Main(UI) 스레드]                                       │
  │   소유:                                                 │
  │     - UIView/android.View 트리 (진짜 인스턴스)          │
  │     - 시스템 이벤트 큐 (터치, 키보드)                   │
  │     - 디스플레이 콜백 (CADisplayLink/Choreographer)     │
  │   할 수 있는 것: 뷰 조작, 이벤트 수신, 렌더 트리거      │
  │   할 수 없는 것: 막히면 안 됨 (사용자 즉시 인지)        │
  └─────────────────────────────────────────────────────────┘

  + 모듈별 백그라운드 스레드 (네트워크, 이미지 디코딩 등)
```

### After: 이벤트와 갱신의 흐름

```javascript
// 사용자가 버튼을 누른 순간의 스레드 여행

function MyButton() {
  return <Button onPress={() => setCount(c => c + 1)} />;
}

// [Main 스레드] 터치 이벤트 수신 → RCTEventDispatcher가 이벤트 객체 생성
//        ↓ 경계를 넘김
// [JS 스레드] onPress 콜백 실행, setCount → React 스케줄러
//        ↓ Fiber 재조정
// [JS 스레드] 새 트리 계산, 변경된 props를 mount/update 명령으로 발행
//        ↓ 경계를 넘김
// [Shadow 스레드] ShadowNode 갱신, Yoga 레이아웃 다시 계산
//        ↓
// [Main 스레드] 네이티브 뷰의 frame/text 등을 업데이트
//        ↓
// 다음 vsync에서 Core Animation/SurfaceFlinger가 픽셀 합성
```

```objc
// iOS에서 JS 스레드의 정체 — RCTJSCExecutor / Hermes 실행 스레드
// 정확히 1개의 dispatch_queue 위에서 JS 코드가 실행된다

@implementation RCTCxxBridge {
  dispatch_queue_t _jsThread; // ← 모든 JS 코드가 여기
}

- (void)executeApplicationScript:(NSData *)script {
  dispatch_async(_jsThread, ^{
    // JS 엔진이 이 스레드에서만 호출 가능
    // 다른 스레드에서 JSValue를 만지면 즉시 크래시
  });
}
@end
```

```kotlin
// Android에서 JS 스레드의 정체 — MessageQueueThread

class CatalystInstanceImpl {
  private val jsThread: MessageQueueThread // ← Looper + Handler
  
  fun callFunction(module: String, method: String, args: NativeArray) {
    jsThread.runOnQueue {
      // JS 엔진 호출은 반드시 이 스레드에서만
    }
  }
}
```

---

## 🔬 내부 동작 원리

### 1. JS 스레드 — 단일 이벤트 루프

```
JS 스레드 내부 구조:

  ┌────────────────────────────────────────────┐
  │ JS 엔진 (Hermes 또는 JSC)                  │
  │   - Heap                                   │
  │   - Call stack                             │
  │   - 마이크로태스크 큐 (Promise)            │
  └────────────────────────────────────────────┘
  ┌────────────────────────────────────────────┐
  │ 이벤트 루프 (RN이 추가하는 외부 루프)      │
  │   - setTimeout/setInterval 타이머          │
  │   - 네이티브에서 도착한 콜백               │
  │   - requestAnimationFrame                  │
  └────────────────────────────────────────────┘

매 tick의 일:
  1) 네이티브에서 도착한 메시지 처리 (이벤트, 콜백 결과)
  2) JS 큐의 콜백 실행
  3) 마이크로태스크 비우기
  4) React가 스케줄한 작업 실행 (concurrent mode면 분할)
  5) flush — JS 측에서 만든 mount/update 명령을 경계 너머로 전송
```

### 2. Shadow 스레드 — Yoga의 집

```cpp
// Fabric에서 Shadow Tree는 C++ 객체다 (ReactCommon/react/renderer/components)

class ShadowNode {
  Tag tag_;
  ComponentName componentName_;
  Props::Shared props_;
  std::vector<ShadowNode::Shared> children_;
  YGNodeRef yogaNode_; // ← Yoga 노드 포인터
  
  // 레이아웃 계산 진입점
  void layout(LayoutContext context) {
    YGNodeCalculateLayout(yogaNode_, width, height, direction);
    // 결과는 yogaNode_ 안에 저장됨, 이후 mount 단계에서 읽음
  }
};

// 이 모든 호출은 Shadow 스레드에서 일어난다.
// JS 스레드, Main 스레드 어디서도 ShadowNode를 직접 만지면 안 됨.
```

### 3. Main 스레드 — 시스템과의 접점

```objc
// iOS Main 스레드의 디스플레이 콜백
// CADisplayLink가 vsync(60Hz 또는 120Hz)마다 호출

[CADisplayLink displayLinkWithTarget:self selector:@selector(onVsync:)];

- (void)onVsync:(CADisplayLink *)link {
  // 1) 이번 프레임에 적용할 뷰 변경사항 flush
  // 2) Core Animation에게 layer tree 제출
  // 3) GPU가 합성하여 다음 프레임 표시
  // 이 한 사이클이 16.67ms 안에 끝나야 60fps 유지
}
```

```kotlin
// Android Main 스레드의 디스플레이 콜백
Choreographer.getInstance().postFrameCallback { frameTimeNanos ->
  // 1) View 트리 measure/layout/draw
  // 2) Surface에 그려서 SurfaceFlinger로 전달
}
```

### 4. 스레드 간 통신 — Bridge / JSI

```
[Old Architecture — Bridge]
  JS 스레드와 Native(Main/Shadow) 사이를 비동기 메시지 큐로 잇는다
  
  JS → 네이티브: MessageQueue.enqueue() → JSON 직렬화 → 네이티브 큐로 push
  네이티브 → JS: 콜백 ID와 결과를 직렬화해 JS 큐로 push
  
  특징:
    - 모든 통신이 비동기
    - 직렬화 비용 (특히 큰 객체)
    - 동기 측정 불가 → 레이아웃 정보를 즉시 못 받음

[New Architecture — JSI]
  JS 엔진의 객체를 C++에서 직접 만질 수 있는 인터페이스
  
  JS → 네이티브: HostFunction을 직접 호출 (함수 포인터)
  네이티브 → JS: jsi::Function::call() 직접 호출
  
  특징:
    - 호출 스레드 = JS 스레드 (동기 호출 가능)
    - 직렬화 없음
    - 단, 여전히 다른 스레드의 자원을 만질 때는 명시적 dispatch 필요
```

---

## 💻 실험으로 확인하기

### 실험 1: 스레드 이름 출력

```javascript
// JS에서는 자기 스레드 이름을 직접 볼 수 없지만,
// 네이티브 모듈을 통해 확인할 수 있다.
import { NativeModules } from 'react-native';

const { ThreadInfoModule } = NativeModules;
ThreadInfoModule.getCurrentThreadName().then(name => {
  console.log('Native side reports:', name);
});
```

```kotlin
// Android 모듈
@ReactMethod
fun getCurrentThreadName(promise: Promise) {
  promise.resolve(Thread.currentThread().name)
  // 출력: "mqt_js" 또는 "mqt_native_modules" (Old)
  //       New Arch에서는 호출 스레드 그대로
}
```

```swift
// iOS 모듈
@objc func getCurrentThreadName(_ resolve: @escaping RCTPromiseResolveBlock,
                                rejecter reject: RCTPromiseRejectBlock) {
  resolve(Thread.current.name ?? "unknown")
  // 출력 예: "com.facebook.react.JavaScript"
}
```

### 실험 2: JS 스레드를 막아보기

```javascript
function blockJS() {
  const start = Date.now();
  while (Date.now() - start < 3000) {
    // 3초간 JS 스레드 점유
  }
}

// 이 동안 관찰:
//  ✅ 표시된 ScrollView는 손가락으로 스크롤 가능 (UIScrollView 자체 관성)
//  ✅ 시스템 키보드는 정상 표시/숨김
//  ❌ 버튼 onPress는 작동하지 않음 (JS가 막혀서)
//  ❌ React 상태 변경 후 렌더는 멈춤
//  → "메인 스레드가 멈춘 것이 아니라 JS 스레드가 멈춘 것"
```

### 실험 3: Main 스레드를 막아보기

```kotlin
// Android 모듈 — 절대 프로덕션에서 하지 말 것
@ReactMethod
fun blockMainThread() {
  UiThreadUtil.runOnUiThread {
    Thread.sleep(3000) // ← Main 스레드 점유
  }
}

// 이 3초 동안:
//  ❌ 모든 터치가 무시됨
//  ❌ 스크롤이 안 됨
//  ❌ ANR(Application Not Responding) 다이얼로그 가능
//  → 메인 스레드는 절대 막으면 안 된다는 것을 체감
```

---

## 📊 측정

```
스레드별 일감의 시간 분포 — 일반적인 RN 화면 (FlatList 50개 아이템 갱신)

  JS 스레드:
    React reconciliation : 4~10ms
    이벤트 핸들러 평가   : 0.5~2ms
    flush 명령 발행      : 1~3ms
    합계               : ~6~15ms

  Shadow 스레드 (Yoga):
    50 노드 레이아웃     : 0.5~2ms
    1000 노드            : 5~15ms
    → 의외로 빠름. C++ + 캐시 친화적 트리 구조 덕분

  Main 스레드:
    UIView 업데이트      : 1~3ms (트리 깊이에 비례)
    Core Animation 제출  : <1ms
    GPU 합성            : 시스템이 담당

  경계 비용 (Old Bridge):
    50개 업데이트의 직렬화: 3~8ms
    역직렬화 + 적용      : 3~8ms
    → 전체 갱신 비용의 30~50%가 경계에서 발생

  경계 비용 (New JSI):
    50개 업데이트       : <1ms
    → 직렬화 비용 사실상 0
```

```
JS 스레드를 막은 동안의 사용자 인지

  100ms 막힘 : 거의 못 느낌
  300ms 막힘 : 버튼 누른 후 살짝 늦게 반응 (인지 가능)
  500ms 막힘 : 명확한 끊김
  1000ms 막힘: "앱이 멈춘 것 같다" 라는 느낌
  5000ms 막힘: ANR/WatchDog 발동 가능
```

---

## 🤔 트레이드오프

```
RN의 멀티스레드 모델 채택:
  ✅ JS가 막혀도 메인 스레드는 계속 → 사용자 인지 품질 유지
  ✅ Yoga가 별도 스레드 → JS와 동시에 작업 가능
  ✅ 책임 분리가 명확 → 디버깅/프로파일링 용이
  ❌ 스레드 간 통신 = 모든 동작의 비용 (Old Bridge 시절 특히)
  ❌ 동기 측정 어려움 (Old) → 레이아웃 의존 코드가 까다로움
  ❌ 학습 곡선: 어떤 코드가 어느 스레드에서 도는지 늘 의식해야

언제 별도 스레드를 더 띄울 것인가:
  무거운 계산(이미지 디코딩, 데이터 가공) → 네이티브 워커 스레드
  JS 측이라도 InteractionManager.runAfterInteractions() 활용

언제 Worklet/UI 스레드 직접 실행이 필요한가:
  Reanimated 3의 worklet — JS 스레드를 거치지 않고 UI 스레드에서 직접 실행
  60fps 보장 애니메이션이 핵심일 때
```

---

## 📌 핵심 정리

```
RN 앱의 핵심 스레드는 셋
  JS 스레드   : React 트리 + 사용자 코드, 단일 스레드
  Shadow 스레드: Yoga 레이아웃, ShadowNode 트리
  Main 스레드 : UIView/android.View, 시스템 이벤트, 디스플레이

소유권은 엄격하다
  JS 객체는 JS 스레드에서만
  ShadowNode는 Shadow 스레드에서만
  UIView/android.View는 Main 스레드에서만
  → 어기면 즉시 크래시 또는 정의되지 않은 동작

스레드 간 통신 = 경계
  Old Bridge : 직렬화 비동기 큐
  New JSI    : 직접 동기 호출 (같은 스레드 안에서)

setState의 여행
  JS 스레드 (Fiber 재조정)
    → Shadow 스레드 (Yoga)
    → Main 스레드 (뷰 적용)
    → 다음 vsync (픽셀 합성)

다음 챕터 예고
  03 → "두 세계"라는 개념과 경계가 곧 비용인 이유
  04 → 세 스레드의 협업을 한 장 다이어그램으로
  05 → 경계의 진화 (Bridge → JSI) 미리보기
```

---

## 🤔 생각해볼 문제

**Q1.** RN 앱에서 "JS 스레드가 100ms 동안 막혀도 사용자가 알아채지 못하는 경우"와 "100ms 만에 바로 알아채는 경우"의 차이는 어디에서 오는가?

**Q2.** Reanimated 3의 worklet은 UI 스레드에서 직접 실행된다. 이것이 왜 60fps 애니메이션에 결정적인가? 일반 JS 애니메이션과 무엇이 다른가?

**Q3.** Old Architecture에서 "동기 측정"이 불가능하다는 말의 정확한 의미는? 이것이 어떤 코드 패턴을 어렵게 만드는가?

> 💡 **해설**
>
> **Q1.** 핵심은 "그 100ms 동안 사용자가 JS에 의존하는 동작을 했는가" 다. 스크롤(UIScrollView 자체 동작), 키보드 표시, 시스템 애니메이션 등은 Main 스레드와 OS가 처리하므로 JS가 막혀도 부드럽다. 반면 버튼 onPress, 텍스트 입력 후 검증, setState 기반 화면 변경은 JS 스레드 응답을 기다리므로 100ms가 그대로 보인다. 결론: 사용자가 "Touch up → 화면 변화"를 기대하는 순간에 JS가 막혀 있으면 인지된다. 그 외엔 의외로 가려진다. 이게 RN의 멀티스레드 분리가 주는 실질적 이득이다.
>
> **Q2.** 일반 JS 애니메이션은 매 프레임 JS 스레드에서 값을 계산해 Bridge/JSI를 통해 네이티브로 보낸다 — 60fps라면 16ms 안에 ① JS 계산 ② 경계 통신 ③ 뷰 적용이 다 끝나야 한다. JS 스레드에 다른 일이 끼면 곧바로 dropped frame. Reanimated 3의 worklet은 JS 함수를 빌드 타임에 추출해 별도 JS 런타임으로 UI 스레드에서 실행한다. 즉 매 프레임 값 계산이 JS 스레드와 무관하게 일어나며, 결과를 같은 UI 스레드에서 바로 뷰에 반영한다. 경계 통신 0, JS 스레드 의존 0. 그래서 무거운 JS 작업이 있어도 애니메이션은 부드럽다.
>
> **Q3.** "동기 측정"은 "지금 이 순간 뷰의 실제 크기/위치를 즉시 얻기" 다. Old Bridge에서는 measure() 호출이 비동기 콜백 — JS가 호출하면 메시지가 큐에 들어가고, 다음 tick에서 Shadow/Main 스레드가 처리한 뒤 다시 JS로 콜백이 도착한다. 따라서 "측정 → 그 결과로 다른 뷰 위치 계산 → 즉시 적용"이 불가능하다. 한 프레임 늦는다. 이게 모달 위치 조정, 키보드에 맞춘 입력창 이동, 툴팁의 정확한 부착 같은 패턴을 까다롭게 만든다. New Architecture(JSI/Fabric)에서는 이 측정이 동기 호출이 되어 같은 프레임에서 위치 결정·적용이 가능하다 — 이게 React 18 동시성 모드와 결합되는 이유 중 하나다.

---

<div align="center">

**[⬅️ 이전: React Native란](./01-what-is-react-native.md)** | **[다음: 두 세계 ➡️](./03-two-worlds.md)**

</div>
