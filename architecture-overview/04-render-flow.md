# 렌더 흐름 한눈에 — React 트리에서 네이티브 뷰까지

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- `<View>` JSX 한 줄이 화면 픽셀이 되기까지 정확히 몇 단계를 거치는가?
- 각 단계는 어느 스레드에서 일어나고, 어떤 자료구조를 만들거나 소비하는가?
- React Fiber 트리와 Shadow Tree는 같은 것인가 다른 것인가?
- Yoga 레이아웃은 왜 별도 단계여야 하는가? React에 합칠 수는 없었나?
- Old Architecture와 New Architecture의 렌더 흐름은 어디에서 갈라지는가?

---

## 🔍 왜 이게 존재하는가

### 문제: "React 트리"와 "네이티브 뷰"는 직접 연결되지 않는다

```
React가 만드는 것:
  - 컴포넌트 함수들의 호출 결과
  - HostComponent 노드의 트리 ('RCTView', 'RCTText', ...)
  - 각 노드의 props (style, onPress, ...)

  → 본질적으로 "JS 메모리 안의 데이터 구조"
  → 픽셀과 무관

네이티브가 필요로 하는 것:
  - UIView/android.View 인스턴스
  - 절대 좌표 (x, y, width, height)
  - 부모-자식 관계가 set up된 실제 뷰 계층

  → 본질적으로 "Main 스레드의 객체 트리"
  → JS와 메모리도 스레드도 다름

격차를 메우려면 중간 단계가 필요하다:
  [1] React 트리 → 변경사항 추출 (reconciliation)
  [2] 변경사항 → 레이아웃 계산 가능한 형태 (Shadow Tree)
  [3] 레이아웃 계산 → 좌표 부여 (Yoga)
  [4] 좌표 부여 트리 → 실제 네이티브 뷰 (mount)

  이 네 단계가 RN 렌더 파이프라인의 본체다
```

---

## 😱 잘못된 이해

### Before: React가 직접 네이티브 뷰를 만든다

```javascript
// ❌ 잘못된 이해
function App() {
  return <View />;
}
// "React가 View 컴포넌트를 만나면 즉시 UIView를 alloc한다"

// ✅ 실제:
// React는 어떤 네이티브 객체도 만들지 않는다.
// React가 하는 일: Fiber 트리에 HostComponent 노드를 만들고
// renderer (react-native-renderer)에게 "이런 트리가 됐다" 라고 알림.
// 실제 UIView 생성은 그 알림이 경계를 넘어 네이티브 측에
// 도달한 뒤, Main 스레드에서 일어난다.
```

### Before: 레이아웃은 CSS처럼 즉시 정해진다

```javascript
// ❌ 잘못된 이해
<View style={{ width: 100, height: 50 }} />
// "이 시점에 width=100, height=50이 결정되어 있다"

// ✅ 실제:
// style은 "Yoga에게 전달할 입력값" 일 뿐.
// Flexbox는 부모와 형제, 자식의 크기·플렉스 비율을 모두 알아야
// 최종 좌표를 결정할 수 있다.
// 따라서 트리 전체가 모인 뒤 Shadow 스레드에서 한 번에 계산된다.
// width: 100을 줘도 부모의 제약에 따라 다른 값이 될 수 있다.
```

### Before: setState하면 트리 전체를 다시 만든다

```javascript
// ❌ 잘못된 이해
setState({ count: count + 1 });
// "트리 전체 createView가 다시 호출되어 뷰가 처음부터 다시 생성된다"

// ✅ 실제:
// React 재조정이 "달라진 부분만" 식별하고
// 그것만 update 명령(updateView)을 발행한다.
// 네이티브 뷰는 변경된 props만 setState/setProperty로 갱신.
// 즉 "마운트 한 번 → 평생 업데이트만" 이 정상 경로.
// 새 노드 추가/제거가 있을 때만 manageChildren이 호출됨.
```

---

## ✨ 올바른 이해와 패턴

### After: 4단계 파이프라인

```
                  RN 렌더 파이프라인 (한 장 요약)

  [JS 스레드]                                          [Shadow 스레드]                          [Main 스레드]
  ┌──────────────────────────┐                         ┌──────────────────────────┐             ┌──────────────────────────┐
  │ ① React Render            │                         │ ③ Layout                 │             │ ④ Mount                   │
  │                          │                         │                          │             │                          │
  │  JSX                     │                         │  ShadowNode 트리         │             │  UIView/                 │
  │   ↓ 컴포넌트 호출         │                         │   ↓ Yoga                 │             │  android.View            │
  │  Fiber 트리              │                         │  Flexbox 계산            │             │   ↑                      │
  │   ↓ reconciler           │   경계  (Bridge or JSI) │   ↓                      │   경계      │  RCTView /                │
  │  Mount/Update 의도        │  ───────────────────►  │  각 노드의                │  ─────────► │  ReactViewGroup           │
  │  (createView, update,    │                         │  x, y, w, h 결정         │             │  생성/갱신                │
  │   manageChildren ...)    │                         │                          │             │                          │
  └──────────────────────────┘                         └──────────────────────────┘             └──────────────────────────┘
            ↑                                                                                              ↓
            │                                                                                              │
            │                                                                            ┌─────────────────────────────────┐
            └────────── 이벤트 (터치) ─────────────────────────────────────────────────  │ ⑤ Paint / Composite              │
                                                                                          │  Core Animation / SurfaceFlinger │
                                                                                          │  → 픽셀                         │
                                                                                          └─────────────────────────────────┘

  단계별 자료구조:
    JSX           : 함수 호출의 트리 (JSX는 컴파일되면 React.createElement)
    Fiber 트리    : reconciler가 관리하는 작업 단위
    Mount/Update  : 경계 너머로 보낼 "의도" (네이티브 명령)
    ShadowNode    : 레이아웃을 위한 트리 (Old는 Java/ObjC, New는 C++)
    UIView/View   : 실제 네이티브 인스턴스
    Layer/Surface : OS가 합성에 쓰는 단위
```

### After: 단계별 책임

```
[① React Render] — JS 스레드
  입력: 컴포넌트 함수, 현재 상태/props
  처리: 컴포넌트 호출 → JSX 평가 → Fiber 트리 구성/재조정
  출력: 변경된 노드의 mount/update 의도 목록
  자료구조: Fiber (JS 객체)
  핵심 클래스: ReactReconciler, FiberNode

[② Diff & Commit Intent] — JS 스레드
  입력: 새 Fiber 트리, 이전 Fiber 트리
  처리: 어떤 노드가 추가/제거/갱신되었는지 결정
  출력: 경계 너머로 보낼 명령 시퀀스
       - createView(tag, viewName, props)
       - updateView(tag, props)
       - manageChildren(tag, add/remove)
  핵심 함수: UIManager.createView 등 (Old) 또는
            FabricUIManager의 mount 명령 (New)

[③ Shadow Tree & Layout] — Shadow 스레드
  입력: mount/update 명령
  처리: ShadowNode 갱신 → Yoga 트리에 반영 → 레이아웃 계산
  출력: 각 노드의 절대 좌표 (frame)
  자료구조: 
    Old: UIManagerModule + RCTShadowView (ObjC) / ReactShadowNode (Java)
    New: ShadowTree (C++) — facebook::react::ShadowTree

[④ Mount] — Main 스레드
  입력: 좌표가 결정된 ShadowNode 트리
  처리: 네이티브 뷰 인스턴스 생성/갱신/삭제, addSubview/addView, frame 적용
  출력: 실제 UIView/android.View 트리
  핵심 클래스:
    Old: UIViewOperationQueue (Java), RCTUIManager (ObjC)
    New: FabricMountingManager (Java/ObjC)

[⑤ Paint / Composite] — OS가 담당
  입력: 변경된 뷰 트리, Layer 또는 Surface
  처리: Core Animation (iOS) / SurfaceFlinger (Android) 가 합성
  출력: 실제 픽셀
  → RN 코드는 직접 관여하지 않음
```

---

## 🔬 내부 동작 원리

### 1. React Fiber → Shadow Node 의 매핑

```javascript
// JSX
<View style={{ width: 100 }}>
  <Text>Hi</Text>
</View>

// React Fiber 트리 (JS 메모리)
//   FiberNode { type: 'RCTView', stateNode: undefined, props: {...} }
//     └─ FiberNode { type: 'RCTText', stateNode: undefined, props: {...} }
//
//   stateNode가 undefined인 이유: HostComponent는 자기 인스턴스를
//   JS에서 들지 않는다. tag(정수 ID)로만 참조.
```

```cpp
// Fabric New Architecture에서의 Shadow Node (C++)
// react/renderer/components/view/ViewShadowNode

class ViewShadowNode : public ConcreteShadowNode<
    ViewProps,
    ViewEventEmitter,
    ViewState> {
  // Tag, Props, State, children을 갖는 불변 노드
  // React Fiber와 같은 트리 모양을 갖지만 별도 메모리
};

// 매핑 흐름 (개념):
// React Fiber 트리 변경 →
// react-native-renderer 의 finalizeInitialChildren / commitUpdate →
// FabricUIManager.createNode / cloneNode / appendChild →
// C++ ShadowTree에 새 ShadowNode 트리가 만들어짐
```

### 2. Yoga 레이아웃 한 사이클

```cpp
// Shadow 스레드에서 Yoga가 하는 일 (단순화)

YGNodeRef root = yogaTree.root;
YGNodeStyleSetWidth(root, 375);   // 화면 너비
YGNodeStyleSetHeight(root, 812);  // 화면 높이

// 자식들에는 style에서 받은 값을 세팅
YGNodeStyleSetFlex(child, 1);
YGNodeStyleSetPadding(child, YGEdgeAll, 16);

// 단일 호출로 트리 전체 계산
YGNodeCalculateLayout(root, ygUndefined, ygUndefined, YGDirectionLTR);

// 결과 읽기 (각 노드별)
float left   = YGNodeLayoutGetLeft(child);
float top    = YGNodeLayoutGetTop(child);
float width  = YGNodeLayoutGetWidth(child);
float height = YGNodeLayoutGetHeight(child);
```

```
Yoga의 본질:
  - C++로 구현된 Flexbox 엔진
  - 입력: 트리 + 각 노드의 style + 루트 크기
  - 출력: 각 노드의 절대 좌표
  - 순수 함수적 (입력 같으면 출력 같음)
  - JS 스레드와 분리 가능 → Shadow 스레드에서 비동기로 실행

왜 별도 단계인가:
  Flexbox는 트리 전체를 봐야 결과를 알 수 있다
  (부모 -> 자식 -> 부모로 다시 올라가는 2-pass 알고리즘)
  React reconciliation 중간에 끼울 수 없고,
  네이티브 뷰 생성 후에 하기엔 너무 늦다
```

### 3. Mount 단계의 명령 시퀀스

```objc
// Old Architecture - iOS의 UIView 조작
// RCTUIManager의 dispatch

[RCTUIManager createView:@42 
              viewName:@"RCTView" 
              rootTag:@1 
              props:@{@"backgroundColor":@"red"}];

[RCTUIManager createView:@43 
              viewName:@"RCTText" 
              rootTag:@1 
              props:@{}];

[RCTUIManager manageChildren:@42 
              addAtIndices:@[@0] 
              addChildReactTags:@[@43]];

// 이 명령들은 Main 스레드에서 차례로 실행되어
// 진짜 UIView 인스턴스를 만들고 뷰 계층을 구성한다
```

```kotlin
// New Architecture - Android의 FabricMountingManager
// react/fabric/mounting/MountingManager

class FabricMountingManager {
  fun createView(surfaceId: Int, componentName: String, reactTag: Int, ...) {
    val viewManager = viewManagerRegistry.get(componentName)
    val view = viewManager.createViewInstance(themedReactContext)
    viewRegistry.put(reactTag, view)
  }
  
  fun updateProps(reactTag: Int, props: ReadableMap) {
    val view = viewRegistry.get(reactTag)
    viewManager.updateProperties(view, ReactStylesDiffMap(props))
  }
  
  fun appendChild(parentTag: Int, childTag: Int, index: Int) {
    val parent = viewRegistry.get(parentTag) as ViewGroup
    val child = viewRegistry.get(childTag)
    parent.addView(child, index)
  }
}
```

### 4. Old vs New의 파이프라인 차이

```
[Old Architecture]
  JS → MessageQueue (직렬화) → 네이티브 큐 → Shadow 스레드 (UIManagerModule)
                                                    ↓
                                              Yoga (비동기)
                                                    ↓
                                           Main 스레드 (UIViewOperationQueue)
                                                    ↓
                                              네이티브 뷰
  특징:
    - 모든 통신이 직렬화 + 비동기
    - 동기 측정 불가
    - JS에서 레이아웃 결과를 즉시 받지 못함

[New Architecture - Fabric]
  JS → JSI (직접 호출) → C++ ShadowTree → Yoga (동기 가능)
                                                ↓
                                       Mount Instructions
                                                ↓
                                Main 스레드 (FabricMountingManager)
                                                ↓
                                            네이티브 뷰
  특징:
    - 직렬화 없음
    - 동기 호출 가능 (같은 스레드에서)
    - JS에서 레이아웃 결과를 즉시 사용 가능
    - C++ Shadow Tree가 iOS/Android 공통 (코드 중복 제거)
```

---

## 💻 실험으로 확인하기

### 실험 1: 렌더 트리거를 추적

```javascript
// 컴포넌트 안에 콘솔 로그를 심어 각 단계 확인
function Counter() {
  const [n, setN] = useState(0);
  console.log('[JS] render', n);
  
  useLayoutEffect(() => {
    console.log('[JS] layout effect', n);
  });
  
  useEffect(() => {
    console.log('[JS] effect', n);
  });
  
  return (
    <View onLayout={(e) => console.log('[Native] onLayout', e.nativeEvent.layout)}>
      <Text>{n}</Text>
      <Button title="+" onPress={() => setN(n + 1)} />
    </View>
  );
}

// 출력 순서:
//   [JS] render
//   [JS] layout effect    ← React가 mount 후 동기 호출
//   [Native] onLayout      ← Shadow Tree가 측정 완료한 후 콜백
//   [JS] effect            ← paint 후 비동기 호출
```

### 실험 2: ShadowNode 트리 시각화

```bash
# Fabric (New Arch)에서 디버그 빌드
# Metro 시작 후 D 키 → "Open React DevTools"
# Components 탭에서 노드 선택 → 우측 패널의 "Show ShadowTree" 옵션

# 또는 Xcode/AS Layout Inspector
# Xcode: Debug → View Debugging → Capture View Hierarchy
# AS    : Tools → Layout Inspector

# 비교:
#   React DevTools : Fiber 트리 (JS 측)
#   Layout Inspector : 진짜 네이티브 뷰 트리
#   둘이 모양은 비슷하지만 메모리 영역이 다르다
```

### 실험 3: Yoga 단독으로 돌려보기

```cpp
// Yoga는 RN 없이도 단독 빌드 가능
#include <yoga/Yoga.h>

YGNodeRef root = YGNodeNew();
YGNodeStyleSetWidth(root, 500);
YGNodeStyleSetHeight(root, 300);
YGNodeStyleSetFlexDirection(root, YGFlexDirectionRow);

YGNodeRef child = YGNodeNew();
YGNodeStyleSetFlex(child, 1);
YGNodeInsertChild(root, child, 0);

YGNodeCalculateLayout(root, YGUndefined, YGUndefined, YGDirectionLTR);

printf("child: x=%.0f y=%.0f w=%.0f h=%.0f\n",
       YGNodeLayoutGetLeft(child),
       YGNodeLayoutGetTop(child),
       YGNodeLayoutGetWidth(child),
       YGNodeLayoutGetHeight(child));
// 출력: child: x=0 y=0 w=500 h=300

// RN의 Shadow 스레드가 매 변경마다 하는 일이 정확히 이것
```

---

## 📊 측정

```
일반적인 화면 (FlatList 50개 아이템 갱신) 의 단계별 시간 - iPhone 13

  ① React Render        : 4~10 ms
       Fiber 재조정, 컴포넌트 호출
  ② 경계 통신 (Old)     : 3~8 ms
                  (New) : 0.3~1 ms
  ③ Shadow Tree + Yoga  : 0.5~2 ms
       50 노드 Flexbox
  ④ Mount               : 1~3 ms
       UIView 생성/업데이트
  ⑤ Composite           : <1 ms (다음 vsync에서 GPU가)
  
  합계 (Old) : ~10~25 ms (한 프레임에 빠듯)
  합계 (New) : ~6~16 ms (여유 있음)

큰 트리 (1000개 노드 초기 마운트):
  ① React Render        : 80~150 ms
  ② 경계 통신 (Old)     : 100~250 ms
                  (New) : 15~40 ms
  ③ Yoga                : 15~40 ms
  ④ Mount               : 30~80 ms
  
  → Old에서 1000노드 초기 마운트는 0.5초 가까이 걸린다
  → New에서는 절반 이하
  → 핵심: 경계 통신이 큰 트리에서 가장 큰 비중
```

---

## 🤔 트레이드오프

```
이 파이프라인 구조의 결과:
  ✅ 단계가 분리되어 각자 최적화 가능
  ✅ Yoga는 순수 함수적이라 테스트/디버깅 용이
  ✅ Shadow 스레드가 JS와 동시에 일할 수 있음
  ❌ setState부터 픽셀까지의 지연이 4단계 누적
  ❌ 동기 측정 어려움 (Old) → 일부 UI 패턴이 까다로움
  ❌ Fiber·Shadow·Native의 세 트리가 메모리에 동시 존재

설계자가 단계를 줄이지 않은 이유:
  React Fiber는 JS 측 추상화 (concurrent rendering, time slicing)
  Yoga는 C++ 측 최적화 (캐시 친화적, 크로스 플랫폼)
  네이티브 뷰는 OS 책임 (시스템 통합)
  → 각 단계가 다른 사람의 책임이고 다른 언어로 작성됨

New Architecture가 바꾼 것:
  ② 경계 통신을 직렬화 비동기 → 직접 동기로
  ShadowTree를 ObjC/Java → C++ 통합
  Fabric 마운팅을 한 단계의 atomic commit으로
  → 단계 수는 같지만 각 단계의 비용과 동기성이 개선
```

---

## 📌 핵심 정리

```
RN 렌더 흐름은 4(+1)단계
  ① React Render — JS 스레드, Fiber 트리
  ② 경계 통신   — Bridge or JSI
  ③ Shadow Tree + Layout — Shadow 스레드, Yoga
  ④ Mount        — Main 스레드, UIView/android.View
  ⑤ Composite   — OS가 담당, GPU 합성

세 가지 트리가 동시에 존재한다
  Fiber 트리   : JS 메모리, React가 관리
  ShadowNode 트리 : 별도 메모리, 레이아웃 계산용
  Native View 트리 : 진짜 픽셀이 그려질 객체들

Yoga가 별도 단계인 이유
  Flexbox는 트리 전체를 봐야 풀 수 있음
  C++ + 캐시 친화적이라 빠름
  JS 스레드를 막지 않고 병렬 실행 가능

Old vs New의 갈림길
  Old: MessageQueue (직렬화 비동기)
  New: JSI + C++ Shadow Tree (직접 동기)
  단계 자체는 같지만 비용과 가능성(동기 측정)이 달라짐

다음 챕터 예고
  05 → Bridge → JSI 전환의 본질 (직렬화 비동기 큐의 한계)
  Ch2~3 → 각 단계를 챕터 단위로 깊이 들여다봄
```

---

## 🤔 생각해볼 문제

**Q1.** "React Fiber 트리"와 "ShadowNode 트리"와 "네이티브 뷰 트리"는 모두 같은 화면의 표현이다. 왜 세 개가 모두 필요한가? 둘로 합치는 설계는 왜 채택되지 않았을까?

**Q2.** Yoga는 C++로 작성되어 Shadow 스레드에서 도는데, RN이 발표된 당시 React Native 코어는 ObjC/Java였다. 왜 굳이 C++ 엔진을 도입했을까? Java/ObjC로 Flexbox를 구현할 수 없었나?

**Q3.** 동일한 1000노드 트리를 Old Architecture에서 초기 마운트하면 약 500ms가 걸리고, New에서는 약 200ms가 걸린다. 이 300ms 차이의 대부분은 어디에서 사라지는가?

> 💡 **해설**
>
> **Q1.** 세 트리는 책임이 다르다. Fiber는 "JS 측 React 추상화" 로서 컴포넌트 함수, 훅, concurrent rendering 같은 React 고유 기능을 담는다. ShadowNode는 "레이아웃 계산을 위한 트리" 로서 Yoga가 다루기 좋은 형태(불변, 트리 구조, 좌표 캐시 가능)다. 네이티브 뷰는 "시스템과 픽셀의 접점" 으로 OS가 다루는 객체다. 만약 Fiber와 ShadowNode를 합치면 Yoga가 JS 스레드에서 돌아야 하고 JS 스레드 막힘이 즉시 레이아웃 멈춤이 된다. ShadowNode와 네이티브 뷰를 합치면 모든 작업이 Main 스레드에서 일어나 끊김이 자주 발생한다. 분리는 비용이지만 동시에 책임 분배의 도구이기도 하다.
>
> **Q2.** 두 가지 이유. ① 성능 — Flexbox 계산은 트리 전체를 2번 순회해야 한다. ObjC의 NSObject나 Java의 HashMap 기반은 캐시 미스가 많고 GC가 끼어든다. C++로 작성된 Yoga는 인라인 가능한 작은 함수와 fixed-layout 구조체로 캐시 적중률이 높고 수십 배 빠르다. ② 크로스 플랫폼 — 같은 Flexbox 동작이 iOS·Android·웹·기타 환경에서 동일해야 디자이너와 개발자가 신뢰할 수 있다. C++로 구현하면 한 코드베이스가 모든 곳에서 똑같이 돈다. New Architecture에서 ShadowTree 자체가 C++로 옮겨간 것도 같은 동기 — "성능 + 단일 진실의 원천" 이다.
>
> **Q3.** 거의 모두 ② 경계 통신에서 사라진다. Old의 1000노드 마운트는 createView 1000번, manageChildren 수백 번이 모두 JSON 직렬화되어 큐를 통과한다. 직렬화·역직렬화·큐 hop의 누적이 100~250ms를 차지한다. New는 JSI로 직접 호출하므로 직렬화가 0이고 큐 hop도 없다. C++ ShadowTree로의 데이터 전달도 메모리 공유에 가깝다. Yoga 시간(15~40ms), Mount 시간(30~80ms), React render(80~150ms) 는 New에서도 거의 동일하다. 즉 "남은 단계가 빨라진 게 아니라 사라진 단계의 비용만큼 빨라진" 것이다. 이게 Bridge 제거가 단순한 최적화가 아니라 구조 개편인 이유다.

---

<div align="center">

**[⬅️ 이전: 두 세계](./03-two-worlds.md)** | **[다음: Old vs New Architecture ➡️](./05-old-vs-new.md)**

</div>
