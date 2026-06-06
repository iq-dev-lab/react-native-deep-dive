# 3스레드 흐름 — JS→Shadow→Main의 비동기 점프

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- RN의 세 스레드(JS · Shadow · Main)는 각자 무엇을 소유하고 있는가?
- `setState` 한 번이 화면 픽셀이 되기까지 몇 번의 스레드 경계를 넘는가?
- 왜 레이아웃은 Shadow 스레드에서, 페인트는 Main 스레드에서 일어나는가?
- 한 프레임을 만드는 데 걸리는 시간의 분포는?
- 어느 한 스레드가 막히면 다른 두 스레드는 어떻게 되는가?

---

## 🔍 왜 이게 존재하는가

### 문제: 한 스레드로는 부족하다

```
단일 스레드의 한계 시나리오:
  [1] JS가 React 재조정 중 (수십 ms 소요)
  [2] 그동안 화면이 60fps로 갱신되어야 함 (16.7ms 안에 1프레임)
  [3] 사용자 터치도 즉시 응답해야 함

  → 한 스레드로 모두 하면:
     React 재조정 중에는 화면이 멈추고 터치도 무시됨

  분리의 동기:
  - React 계산은 별도 스레드(JS)에서
  - 화면 갱신은 메인(UI) 스레드에서
  - 레이아웃 계산은 두 스레드 사이의 중간 스레드(Shadow)에서
  → 세 스레드가 독립적으로 진행하면서 메시지로 협력
```

```
역할 분담:
  JS 스레드      : React 트리, 이벤트 핸들러, 사용자 코드 실행
                  소유: React Fiber 트리, JS 힙
                  못 함: UIView/android.View 직접 조작

  Shadow 스레드  : Yoga 레이아웃 계산, Shadow Tree 관리
                  소유: RCTShadowView / Yoga 노드
                  못 함: 실제 픽셀 그리기

  Main 스레드    : UIView/android.View 마운트·페인트·터치 입력
                  소유: 네이티브 뷰 계층
                  못 함: 무거운 계산 (블록되면 fps 떨어짐)

세 스레드 사이의 통신은 모두 Bridge 메시지로 흐른다.
```

---

## 😱 잘못된 이해

### Before: "RN은 두 스레드(JS + Main)다"

```js
// ❌ 잘못된 이해
// "JS 스레드와 Main 스레드, 두 개로 끝"

// ✅ 실제:
// 구형 RN에는 최소 세 스레드:
//   - JS 스레드
//   - Shadow 스레드 (Android: NativeModulesQueueThread, iOS: com.facebook.react.ShadowQueue)
//   - Main 스레드
// 게다가 Bridge 자체의 큐 처리 스레드, NativeModule 전용 큐도 있음.
// "두 세계"라는 추상화는 맞지만, "두 스레드"는 잘못된 모델이다.
```

### Before: "Main 스레드가 레이아웃도 한다"

```js
// ❌ 잘못된 이해
// "iOS/Android 네이티브가 그렇듯 Main 스레드가 측정·레이아웃도 담당"

// ✅ 실제:
// 구형 RN의 Shadow 스레드는 Yoga 레이아웃을 별도로 돌린다.
// 이유:
//   [1] Main 스레드는 60fps 그리기로 바쁘다 → 레이아웃이 끼면 fps 저하
//   [2] Yoga는 순수 C++ 계산 → UIView 접근 없이 트리만 계산 가능
//   [3] Shadow Tree(가벼운 추상)로 미리 계산 후 결과만 Main에 전달
// 단점: Shadow가 계산한 frame을 Main이 받기까지 또 한 번의 메시지가 흘러야 함
```

### Before: "스레드 사이 점프는 빠르다"

```js
// ❌ 잘못된 이해
// "메모리 공유하니까 스레드 사이 통신은 즉시"

// ✅ 실제:
// RN의 세 스레드 점프는 모두 Bridge 메시지(또는 dispatch_async)로 일어남.
// 점프당 비용:
//   - 큐에 push: 0.05~0.5ms
//   - 다음 RunLoop 깨우기: 0.1~1ms
//   - 평균 점프 비용: 약 1ms
// 한 프레임에 세 스레드를 다 거치면 최소 2~3ms는 점프에만 소비.
// 16.7ms 예산에서는 의미 있는 비중.
```

---

## ✨ 올바른 이해와 패턴

### After: 세 스레드의 분업과 메시지 흐름

```
한 setState가 픽셀이 되기까지:

  [JS 스레드]                           
   ┌──────────────────────────────┐
   │ onPress → setState           │
   │ React 재조정                  │
   │ Fiber → UIManager 호출 생성   │
   │   - createView(...)          │
   │   - setChildren(...)         │
   │   - updateView(...)          │
   └──────────────────────────────┘
              │ Bridge 메시지 (5ms 배치)
              ▼
  [Shadow 스레드]
   ┌──────────────────────────────┐
   │ ShadowView 트리 갱신          │
   │ Yoga 노드 업데이트             │
   │ calculateLayout() 호출        │
   │ 각 노드의 (x,y,w,h) 계산      │
   └──────────────────────────────┘
              │ dispatch to Main
              ▼
  [Main 스레드]
   ┌──────────────────────────────┐
   │ UIView frame 적용             │
   │ subview 추가/제거             │
   │ setNeedsDisplay → 다음 프레임 │
   │ 디스플레이 컴포지터가 그림     │
   └──────────────────────────────┘

총 점프: 3회 (JS→Shadow, Shadow→Main, 응답이 필요한 경우 다시 JS)
```

### After: 각 스레드의 소유권과 동기화 책임

```
JS 스레드:
  소유: Fiber 트리, JS 변수, NativeModulesProxy
  read: 자기 힙만
  write: 자기 힙만 + Bridge 큐에 메시지 push

Shadow 스레드 (Android: mNativeModulesQueueThread):
  소유: RCTShadowView, YGNode, ViewHierarchy 명세
  read: Bridge 큐에서 UIManager 메시지 pop
  write: Shadow Tree 갱신 + UIBlock(클로저) 큐에 push

Main 스레드:
  소유: 모든 UIView, android.View, gesture recognizer
  read: UIBlock 큐 + 사용자 입력
  write: View frame, subview, 텍스트, 다음 프레임 예약
```

```jsx
// 위 흐름을 만드는 코드 예시
function Card({ title }) {
  return (
    <View style={{ padding: 16, borderRadius: 8 }}>
      <Text>{title}</Text>
    </View>
  );
}
// 이 컴포넌트가 setState로 mount되면:
//   JS: createView(viewTag=1, "RCTView", {padding:16,borderRadius:8})
//   JS: createView(viewTag=2, "RCTText", {text:title})
//   JS: setChildren(viewTag=1, [2])
//   ↓ Bridge 메시지 4건 묶음
//   Shadow: ShadowView 트리에 동일 노드 생성
//           Yoga로 (0,0,w,h) 측정
//   ↓ UIBlock 메시지
//   Main: UIView 생성, addSubview, frame 설정, setNeedsDisplay
```

---

## 🔬 내부 동작 원리 — 메시지가 세 스레드를 흐르는 메커니즘

### 1. JS → Shadow: UIManager 모듈 호출

```objc
// RCTUIManager.m — Shadow 스레드에서 동작
RCT_EXPORT_METHOD(createView:(nonnull NSNumber *)reactTag
                   viewName:(NSString *)viewName
                    rootTag:(nonnull NSNumber *)rootTag
                      props:(NSDictionary *)props)
{
  // 이 메서드는 com.facebook.react.ShadowQueue에서 실행됨
  RCTComponentData *componentData = _componentDataByName[viewName];
  RCTShadowView *shadowView = [componentData createShadowViewWithTag:reactTag];
  [shadowView setReactTag:reactTag];
  [componentData setProps:props forShadowView:shadowView];
  _shadowViewRegistry[reactTag] = shadowView;
}
```

```java
// UIManagerModule.java — Android의 동일 역할
@ReactMethod(isBlockingSynchronousMethod = false)
public void createView(int tag, String className, int rootViewTag, ReadableMap props) {
    // mNativeModulesQueueThread에서 실행됨
    mUIImplementation.createView(tag, className, rootViewTag, props);
}
```

```
JS → Shadow의 실제 점프:
  [1] JS가 NativeModules.UIManager.createView(...) 호출
  [2] MessageQueue가 (moduleId, methodId, args)를 큐에 push
  [3] 다음 flush 시점에 nativeFlushQueueImmediate가 C++로 진입
  [4] C++ Bridge가 RCTModuleData.queue로 디스패치
  [5] UIManagerModule의 큐는 Shadow 스레드의 NSOperationQueue / Handler
  [6] Shadow 스레드의 RunLoop가 깨어나 메서드 실행
```

### 2. Shadow → Main: UIBlock으로 변환

```objc
// RCTUIManager.m — Shadow에서 호출
- (void)flushUIBlocks {
  // Shadow Tree에서 Yoga 계산 후, 결과를 적용할 블록 큐 생성
  NSArray<RCTViewManagerUIBlock> *uiBlocks = [self _uiBlocks];
  dispatch_async(dispatch_get_main_queue(), ^{
    // Main 스레드에서 모든 블록 실행
    for (RCTViewManagerUIBlock block in uiBlocks) {
      block(self, _viewRegistry);
    }
  });
}
```

```kotlin
// UIViewOperationQueue.kt (Android 단순화)
fun dispatchViewUpdates(batchId: Int) {
    val operations = mOperations  // 큐에서 꺼냄
    mOperations = mutableListOf()
    // Main 스레드에 post
    UiThreadUtil.runOnUiThread {
        operations.forEach { it.execute() }
    }
}
```

### 3. Main → JS: 이벤트의 역방향 흐름

```objc
// RCTTouchHandler.m — 사용자 터치 처리
- (void)handleTouches:(NSSet<UITouch *> *)touches withEvent:(UIEvent *)event {
  for (UITouch *touch in touches) {
    NSDictionary *touchInfo = @{
      @"identifier": @(touch.hash),
      @"locationX": @(point.x),
      @"locationY": @(point.y),
      @"timestamp": @(touch.timestamp)
    };
    // Main에서 Bridge 통해 JS로 전달
    [_eventDispatcher sendInputEventWithName:@"touchMove" body:touchInfo];
  }
}
```

```
Main → JS의 실제 점프:
  [1] UIGestureRecognizer가 터치 콜백
  [2] EventDispatcher가 (eventName, body) 메시지 생성
  [3] RCTEventEmitter 모듈을 통해 JS의 RCTDeviceEventEmitter.emit 호출
  [4] JSExecutor가 JS 컨텍스트에 진입 (Bridge 큐 또는 직접)
  [5] JS의 이벤트 리스너 실행 → onTouch 핸들러
```

### 4. 한 프레임의 전체 타임라인

```
시간축 (60fps = 16.7ms 예산)

t=0   ms  [Main]   디스플레이 V-Sync — 새 프레임 시작
                   사용자 터치 입력 도착
                   EventDispatcher → JS로 메시지 enqueue
t=1   ms  [Main]   render loop 시작 (이전 프레임 commit 적용)
t=2   ms  [JS]     Bridge flush — 터치 이벤트 수신
                   onTouch → setState
                   React 재조정 시작
t=5   ms  [JS]     재조정 완료
                   UIManager.createView/updateView 메시지들 큐에 push
t=7   ms  [JS]     Bridge flush (5ms 배치 만료)
                   메시지가 Shadow 스레드 큐로 전달
t=8   ms  [Shadow] ShadowView 트리 업데이트
                   YogaCalculateLayout — frame 계산
t=10  ms  [Shadow] UIBlock 생성 후 Main 큐에 post
t=12  ms  [Main]   UIBlock 실행 — UIView frame 적용, addSubview
                   setNeedsDisplay
t=16.7ms  [Main]   다음 V-Sync — 새로 그려진 프레임 표시 ★

  → 한 번의 터치가 화면에 반영되는 데 약 16ms
  → 다음 프레임에 간신히 들어옴
  → 만약 JS 재조정이 6ms 이상이면 한 프레임 늦음 (16.7+16.7 = 33ms 지연)
```

---

## 💻 실험으로 확인하기

### 실험 1: 스레드 이름과 호출 위치 확인

```objc
// RCTUIManager 안에 로그 추가
RCT_EXPORT_METHOD(createView:(nonnull NSNumber *)reactTag ...)
{
  NSLog(@"createView called on thread: %@", [NSThread currentThread]);
}
// 출력: createView called on thread: <NSThread: ...>{name=com.facebook.react.ShadowQueue}
```

```kotlin
// Android: UIManagerModule에 로그
@ReactMethod
fun createView(tag: Int, className: String, rootTag: Int, props: ReadableMap?) {
    Log.d("RN", "createView on ${Thread.currentThread().name}")
    // 출력: createView on mqt_native_modules
}
```

### 실험 2: Systrace로 세 스레드의 활동 시각화

```bash
# Android
adb shell atrace --async_start -a com.example.rnlab -c -t 5 sched gfx view wm am
# 5초간 화면 인터랙션 후
adb shell atrace --async_stop > trace.txt
# Perfetto에서 trace.txt 열기
# 보이는 것:
#   - JS 스레드(mqt_js): React 재조정 청크
#   - Shadow 스레드(mqt_native_modules): UIManager 호출
#   - UI 스레드(main): 뷰 적용 + 디스플레이
```

### 실험 3: 한 프레임 만드는 시간 분해

```jsx
import { InteractionManager, View, Text } from 'react-native';

function TimedButton() {
  const [c, setC] = useState(0);
  const press = () => {
    const t0 = performance.now();
    setC(x => x + 1);
    // setState 후 다음 commit까지
    requestAnimationFrame(() => {
      const t1 = performance.now();
      console.log(`JS render: ${(t1 - t0).toFixed(2)} ms`);
    });
    // Native 측 commit 후 화면 갱신까지는 InteractionManager 활용
    InteractionManager.runAfterInteractions(() => {
      const t2 = performance.now();
      console.log(`Visible after: ${(t2 - t0).toFixed(2)} ms`);
    });
  };
  return (
    <View onTouchEnd={press}>
      <Text>tap me: {c}</Text>
    </View>
  );
}
// 예상 출력:
//   JS render: 4.2 ms
//   Visible after: 17.8 ms   ← 약 한 프레임 지연
```

### 실험 4: JS 스레드 차단이 다른 스레드에 미치는 영향

```js
// JS 스레드를 인위적으로 200ms 차단
const t0 = performance.now();
while (performance.now() - t0 < 200) {} // busy wait

// 차단 동안:
//   - Bridge 큐가 비워지지 않음 → Shadow가 새 메시지를 못 받음
//   - 그러나 Main 스레드는 계속 60fps 그림 (이미 그려진 화면)
//   - 사용자 터치는 받지만 JS로 전달이 큐에 쌓임 → 200ms 후 한 번에 처리
// → "스크롤은 부드러운데 버튼이 늦게 반응"이 발생하는 메커니즘
```

---

## 📊 측정

```
세 스레드 점프 비용 (iPhone 12, RN 0.68)

JS → Shadow:
  큐 push                 : 0.05 ms
  flush 진입(JNI/JSI)     : 0.1 ms
  ShadowQueue dispatch    : 0.2 ms
  배치 대기 (평균)         : 2.5 ms
  합                      : 약 3 ms

Shadow → Main:
  UIBlock 생성             : 0.1 ms
  dispatch_async to main   : 0.3 ms
  Main RunLoop 깨어남       : 0.5~1.5 ms (다른 작업과 경쟁)
  합                       : 약 1~2 ms

Main → JS (이벤트):
  EventDispatcher.emit     : 0.1 ms
  Bridge 큐 push           : 0.05 ms
  flush 진입               : 0.1 ms
  JS callFunction 진입     : 0.3 ms
  합                       : 약 0.5 ms

한 프레임 만드는 전체 시간 (단순한 setState):
  JS 재조정             : 2~5 ms
  JS → Shadow 점프      : ~3 ms
  Shadow Yoga 계산      : 0.5~2 ms (트리 크기 비례)
  Shadow → Main 점프    : 1~2 ms
  Main UIView 적용      : 1~3 ms
  컴포지터 렌더          : 다음 V-Sync까지 대기
  합                    : 약 8~15 ms (한 프레임 16.7ms에 간신히 맞음)

JS 스레드가 막힐 때:
  Shadow 메시지 미수신    → 화면 갱신 정지 (이미 그려진 프레임 유지)
  Main은 계속 60fps       → 스크롤 등 native-side 애니메이션은 부드러움
  이벤트 큐만 누적         → JS 풀리는 순간 한 번에 처리 → 버튼 늦게 반응
```

---

## 🤔 트레이드오프

```
세 스레드 분리의 장단점:

✅ 장점
  - JS 무거운 계산이 화면을 직접 멈추지 않음
  - Main 스레드의 60fps 목표가 안정적
  - Shadow가 Yoga 계산을 전담 → Main 부담 감소
  - 각 스레드의 책임이 명확 (소유권 충돌 없음)

❌ 단점
  - 점프마다 메시지·큐·dispatch 비용 누적
  - 한 사이클(터치→재조정→측정→그리기)에 최소 두 번의 점프
  - 한 스레드가 막히면 그 사이 메시지가 모두 정체
  - 디버깅이 복잡 (어느 스레드에서 일어났는지 추적해야)

언제 세 스레드가 잘 작동하나:
  - 사용자 인터랙션 빈도가 낮음 (분당 수십 회)
  - 한 인터랙션의 작업이 한 프레임 안에 끝남
  - JS 무거운 계산은 사용자 입력이 적은 시점에 실행

언제 세 스레드가 부족한가:
  - 매 프레임 측정 + 갱신이 필요한 인터랙션 (드래그)
  - 동기 측정 후 같은 프레임에 보정이 필요한 레이아웃
  - JS 무거운 작업과 화면 갱신이 동시에 필요한 경우
  → New Architecture는 같은 세 스레드를 유지하지만 점프 비용을 크게 줄임
     (Shadow ↔ Main이 C++ 코어를 공유, Bridge 메시지 대신 직접 호출)
```

---

## 📌 핵심 정리

```
세 스레드와 소유권
  JS 스레드      Fiber 트리, JS 힙, NativeModulesProxy
  Shadow 스레드   RCTShadowView, Yoga 노드
  Main 스레드    UIView/android.View, 사용자 입력

한 setState가 픽셀이 되는 흐름
  [1] JS: setState → 재조정 → UIManager 메시지 묶음 생성
  [2] Bridge: 5ms 배치 후 Shadow 큐로 전달
  [3] Shadow: ShadowView 갱신, Yoga 레이아웃 계산
  [4] Shadow → Main: UIBlock으로 dispatch_async
  [5] Main: UIView frame/subview 적용, setNeedsDisplay
  [6] 컴포지터: 다음 V-Sync에 픽셀로

스레드 점프의 비용
  JS → Shadow: ~3 ms (큐+배치+dispatch)
  Shadow → Main: ~1~2 ms
  Main → JS (이벤트): ~0.5 ms
  한 사이클 총 ~5 ms (배치 대기 포함)

스레드 막힘의 비대칭적 영향
  JS 막힘     : 새 화면 갱신 멈춤, native 측 60fps는 유지
  Shadow 막힘 : 레이아웃 결과가 Main에 안 옴 → 화면 정체
  Main 막힘   : 모든 것이 멈춘 듯 보임 (사용자 입력도 받지 않음)

세 스레드가 만드는 응답성 한계
  단순 setState도 한 프레임 끝까지 사용
  복잡한 트리는 두 프레임 이상 필요
  매 프레임 동기 측정이 필요한 인터랙션은 본질적으로 불가능

다음 챕터 예고
  05 → 스크롤·제스처·애니메이션이 끊기는 구체적 시나리오
       세 스레드 흐름 안에서 정확히 어느 단계가 병목인지
```

---

## 🤔 생각해볼 문제

**Q1.** 만약 RN이 Shadow 스레드를 없애고 JS에서 직접 Yoga를 호출하게 만들었다면 어떤 장단점이 있었을까? 실제로 New Architecture는 어떤 방향을 택했는가?

**Q2.** "JS 스레드가 막혀도 스크롤은 부드럽다"는 현상은 RN의 어떤 설계 덕분에 가능한가? 그러나 이 설계는 동시에 어떤 문제를 만드는가?

**Q3.** 세 스레드 모델에서 디버깅이 까다로운 이유 중 하나는 스택 트레이스가 스레드 경계에서 끊긴다는 점이다. RN은 이를 어떻게 완화하려 했고, 왜 본질적 해결은 어려운가?

> 💡 **해설**
>
> **Q1.** JS에서 직접 Yoga를 호출하려면 [1] JS 엔진에 Yoga의 C++ 바인딩을 노출해야 하고 (구형 Bridge로는 직렬화 비용 때문에 불가, JSI라면 가능), [2] Yoga 계산이 JS 스레드를 점유하므로 큰 트리는 JS의 다른 작업(이벤트 처리)을 지연시킨다. 장점은 측정 결과를 동기로 받을 수 있어 깜빡임이 해소된다. 단점은 JS 스레드 점유 시간이 늘어남. New Architecture(Fabric)는 절충안을 택했다: Shadow Tree는 여전히 C++이지만 JS 스레드에서 접근 가능한 객체로 만들어, 측정·갱신·읽기는 JS 스레드에서 동기로, 무거운 commit·diff는 별도 스레드에서. 이로써 동기 측정의 이점과 별도 스레드의 분업을 동시에 확보했다.
>
> **Q2.** JS 스레드가 막힌 동안에도 스크롤이 부드러운 이유는 [1] Main 스레드가 독립적으로 60fps로 컴포지터를 돌리고, [2] ScrollView 같은 핵심 컴포넌트는 onScroll 콜백을 throttling해 JS 의존성을 줄이며, [3] useNativeDriver로 Animated를 native 측에서 실행하면 JS 막혀도 애니메이션이 계속 돈다. 이는 큰 장점이지만 동시에 [1] JS가 막힌 동안 사용자 입력(버튼 탭)에 반응하지 않으면서 화면은 멀쩡해 보임 → 사용자가 "탭이 안 먹힌다"고 인식, [2] 큰 리스트의 windowing(다음 화면 로딩)이 JS에 의존하므로 빠른 스크롤 시 빈 화면이 보임, [3] 무거운 JS 작업의 영향이 즉시 느껴지지 않아 진단이 어려워진다는 문제를 만든다. New Architecture는 이를 일부 해소했지만 본질은 같다 — JS가 막히면 JS 의존 작업은 막힌다.
>
> **Q3.** 스레드 경계에서 스택 트레이스가 끊기는 이유는 메시지를 큐에 push한 시점과 다른 스레드에서 pop해 실행하는 시점이 다르기 때문이다. push 시점의 스택은 휘발되고, pop 시점에는 새 콜스택에서 시작한다. RN은 이를 완화하려고 [1] __DEV__ 모드에서 push 시점의 스택을 캡처해 메시지에 첨부, [2] Error.stack을 Bridge 메시지에 포함, [3] Hermes 디버거가 두 스레드의 호출을 결합 표시하는 기능을 추가했다. 그러나 본질적 해결은 어렵다. 원인은 [1] 비동기 점프 자체가 인과 관계를 자료구조(메시지)로 흩뜨려, "이 setState가 어디서 발생했나"를 메시지 본문만 보고는 알 수 없음, [2] 메시지 단위로 보존하면 메모리 비용이 폭증, [3] 큐가 묶음 처리되면 어느 메시지가 어느 원인이었는지 짝짓기 어려움. 결과적으로 "왜 이 createView가 일어났는가"를 추적하려면 React DevTools와 Flipper, Hermes 디버거를 동시에 켜고 시간순으로 맞춰봐야 한다. 이 복잡성은 다른 멀티스레드 시스템의 공통 문제이기도 하다.

---

<div align="center">

**[⬅️ 이전: Bridge의 한계](./03-bridge-limitations.md)** | **[다음: 왜 느린가 ➡️](./05-why-slow.md)**

</div>
