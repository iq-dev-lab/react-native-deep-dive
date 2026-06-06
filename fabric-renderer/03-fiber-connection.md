# React Fiber와 연결 — Fiber 트리가 Shadow Node로

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- React의 Fiber 트리와 Fabric의 ShadowTree는 같은 것인가, 다른 것인가?
- reconciler가 정확히 어떤 함수 호출로 ShadowNode를 만드는가?
- `createNode`·`cloneNode`·`appendChild`는 누가 호출하고, JSI를 통해 어디로 가는가?
- React reconciler의 host config은 RN에서 무엇으로 구현되어 있는가?
- "Fiber 작업"과 "ShadowTree 갱신"의 경계는 어디인가?

---

## 🔍 왜 이게 존재하는가

### 문제: React 트리는 JS에 산다, 그러나 렌더 결과는 C++ 트리여야 한다

```javascript
// React의 출력은 무엇인가?
// JSX <View><Text>Hi</Text></View> 가 컴파일되면:
React.createElement(View, null,
  React.createElement(Text, null, 'Hi')
);
// → React.Element 객체 (가벼운 description)

// reconciler가 이걸 받아 Fiber 트리를 만든다:
//   FiberNode(View)
//     └ FiberNode(Text)
//          └ FiberNode(text="Hi")
//
// Fiber 트리의 위치:
//   JS heap. React 모듈이 들고 있는 자바스크립트 객체들.
//   reconciler가 마음대로 만들고 비교하고 버리는 자기 자료구조.

// 그런데 화면에 진짜로 무언가 보이려면?
// → 네이티브 뷰까지 가야 함
// → 그 사이에 Fabric의 ShadowTree (C++ 객체)가 필요
```

```javascript
// 그래서 reconciler는 "출력 어댑터" 가 필요하다
// React DOM에선 그게 document.createElement 같은 DOM 호출
// React Native + Fabric에선 그게 FabricUIManager의 JSI 메서드

// react-reconciler가 정의한 host config:
const config = {
  createInstance(type, props, rootContainer, hostContext, fiber) { ... },
  appendChild(parentInstance, child) { ... },
  removeChild(parent, child) { ... },
  finalizeInitialChildren(...) { ... },
  prepareUpdate(...) { ... },
  commitUpdate(...) { ... },
  // 약 30개 함수
};

// React Native Fabric에선:
// createInstance → FabricUIManager.createNode (C++ ShadowNode 생성)
// appendChild   → FabricUIManager.appendChild (C++ children 갱신)
// commitUpdate  → FabricUIManager.cloneNodeWithNewProps (불변 갱신)
```

```
문제의 정체:
  React 트리(Fiber)        : JS heap의 mutable 객체 그래프
  Fabric 트리(ShadowTree)  : C++ heap의 불변 객체 트리
  
  둘은 "같은 것을 표현"하지만 *모델이 다르고 위치가 다르다*
  → 둘을 매끄럽게 잇는 호출 규약이 필요
  → react-native-renderer가 그 역할
```

---

## 😱 잘못된 이해

### Before: Fiber가 곧 ShadowNode다

```javascript
// ❌ 잘못된 이해
// "Fiber 노드 하나당 ShadowNode 하나"
// "둘이 같은 객체의 다른 이름"

// ✅ 실제:
// Fiber는 reconciler의 작업 단위. 함수 컴포넌트, host 컴포넌트, fragment 등
// *모든 종류*가 Fiber다.
// ShadowNode는 native host 컴포넌트만 대응됨 (View, Text, Image 같은 것).
// 함수 컴포넌트의 Fiber에는 대응되는 ShadowNode가 없다.
//
// 즉 ShadowTree는 Fiber 트리의 *host 컴포넌트만 추출한* 트리.
```

### Before: ShadowTree는 reconciler가 직접 만든다

```javascript
// ❌ 잘못된 이해
// "react-reconciler 안에 ShadowTree 생성 코드가 있다"

// ✅ 실제:
// reconciler는 *host 함수만 호출* 한다. 그 함수들의 본체는 react-native에 있다.
// react-reconciler의 호출:
//   createInstance('RCTView', props, ...) → return instance
// 누가 이 함수를 구현했나?
//   → react-native-renderer가 구현
//   → 본체는 FabricUIManager.createNode를 JSI로 호출하는 한 줄
// reconciler는 ShadowTree의 존재를 모른다. 그저 "instance"라는 불투명 핸들만 든다.
```

### Before: createNode가 그 즉시 화면에 뷰를 만든다

```javascript
// ❌ 잘못된 이해
FabricUIManager.createNode(...);  // "이걸 부르면 화면에 뷰가 나타난다"

// ✅ 실제:
// createNode는 *C++ ShadowNode 객체*를 만들 뿐.
// 트리에 붙이려면 appendChild, 트리를 commit하려면 completeRoot가 필요.
// 진짜 화면 마운트는 그 commit이 mount phase로 진입한 *뒤*에야 일어난다.
// createNode 한 번에 즉시 UIView가 생기지 않는다.
```

---

## ✨ 올바른 이해와 패턴

### After: 4계층의 흐름

```
[1] React Element (JS heap)
       JSX가 컴파일된 description 객체
       <View><Text>Hi</Text></View> → 객체 두 개
            │
            ▼  React가 처음 본다
[2] Fiber 트리 (JS heap, react-reconciler)
       reconciler가 들고 다니는 작업 단위
       함수 컴포넌트·host 컴포넌트·fragment 모두 Fiber
            │
            ▼  reconciler가 host 함수를 호출 (createInstance 등)
[3] react-native-renderer (JS, RN 측 host config)
       host 함수 본체. JSI로 FabricUIManager 호출
            │
            ▼  JSI 통과
[4] ShadowTree (C++ heap, Fabric)
       불변 ShadowNode 객체 트리
       이게 commit → mount되면 진짜 뷰가 됨
```

### After: reconciler ↔ Fabric 매핑 표

```
reconciler가 호출하는 host 함수     →  RN이 매핑한 FabricUIManager 메서드
─────────────────────────────────────────────────────────────────
createInstance(type, props, ...)    →  createNode(tag, name, surfaceId, props, state)
createTextInstance(text, ...)       →  createNode(tag, 'RCTRawText', ...)
appendInitialChild(parent, child)   →  appendChild(parent, child)
appendChild(parent, child)          →  appendChild(parent, child)
removeChild(parent, child)          →  (트리에서 child를 제거한 clone)
insertBefore(parent, child, before) →  (children 재정렬한 clone)

prepareUpdate(...)                  →  (diff props 계산해서 payload 반환)
commitUpdate(instance, payload, ...) → cloneNodeWithNewProps(node, newProps)

resetAfterCommit(container)         →  completeRoot(surfaceId, childSet)
                                       ← 이 시점에 ShadowTree::commit 발생
```

```javascript
// react-native/Libraries/Renderer/implementations/ReactFabric-prod.js 일부 (개념)
const HostConfig = {
  createInstance(type, props, rootContainer, hostContext, fiber) {
    const tag = ReactNativeViewConfigRegistry.allocateTag();
    const viewConfig = getViewConfig(type);
    
    // ★ JSI 호출 — 여기가 JS→C++ 경계
    const node = nativeFabricUIManager.createNode(
      tag,
      viewConfig.uiViewClassName,  // 'RCTView' 등
      rootContainer.containerTag,
      validatedProps,
      fiber.stateNode               // EventEmitter용
    );
    return node;   // 이게 reconciler가 들고 다니는 instance
  },
  
  appendChild(parent, child) {
    nativeFabricUIManager.appendChild(parent, child);
  },
  
  // 불변 갱신을 위한 cloneInstance 계열
  cloneInstance(instance, updatePayload, type, oldProps, newProps, ...) {
    return nativeFabricUIManager.cloneNodeWithNewProps(instance, newProps);
  },
};
```

---

## 🔬 내부 동작 원리 — 한 컴포넌트가 마운트되는 정확한 경로

### 1. 첫 마운트: createElement → 화면

```
JS 코드:
  <View><Text>Hi</Text></View>

[Step 1] React가 element 생성 (createElement)
   element_View
     props.children → element_Text
       props.children → 'Hi'

[Step 2] reconciler가 work loop 시작
   beginWork(rootFiber) → beginWork(viewFiber) → beginWork(textFiber)
   각 Fiber의 type을 보고 host 컴포넌트인지 판단

[Step 3] completeWork에서 host 함수 호출
   completeWork(textFiber):
     hostConfig.createTextInstance('Hi', ...)
       → nativeFabricUIManager.createNode(tag=2, 'RCTRawText', ...)
       → C++ TextShadowNode 생성
       → JS에 node 핸들 반환
   
   completeWork(viewFiber):
     hostConfig.createInstance('RCTView', {...}, ...)
       → nativeFabricUIManager.createNode(tag=1, 'RCTView', ...)
       → C++ ViewShadowNode 생성
     hostConfig.appendInitialChild(viewNode, textNode)
       → nativeFabricUIManager.appendChild(viewNode, textNode)

[Step 4] commitWork (전체 작업 완료 후)
   hostConfig.resetAfterCommit(rootContainer)
     → nativeFabricUIManager.completeRoot(surfaceId, childSet)
     → C++ ShadowTree::commit 실행
     → 백그라운드 스레드에서 Yoga 레이아웃
     → MountingCoordinator가 mutation 생성
     → MainThread에서 UIView/android.View 적용
```

### 2. 갱신: setState 한 번의 여정

```
[Step 1] setState 호출
   useState의 setter → reconciler가 scheduleUpdate(fiber, lane)

[Step 2] work loop 재시작 (다음 microtask 또는 transition)
   reconciler가 fiber 트리를 다시 work

[Step 3] 변경된 host fiber에서 prepareUpdate
   prepareUpdate(viewFiber, oldProps, newProps):
     return diffProps(oldProps, newProps)
     // 예: { backgroundColor: 'red' }

[Step 4] commitUpdate가 cloneNode 호출
   hostConfig.commitUpdate(instance, payload, ...):
     return nativeFabricUIManager.cloneNodeWithNewProps(instance, payload)
   // C++: 기존 ShadowNode를 clone하여 새 props 가진 새 노드 생성
   // 나머지 자식은 그대로 공유

[Step 5] 부모도 cloneNodeWithNewChildren (변경 경로 위로 전파)
   reconciler가 각 단계에서 자동으로 처리

[Step 6] completeRoot
   nativeFabricUIManager.completeRoot(surfaceId, newChildSet)
   → ShadowTree::commit
   → diff 계산 (이전 트리 ↔ 새 트리, 포인터 비교로 빠름)
   → ShadowViewMutation 리스트 생성 (UPDATE viewNode)
   → MainThread mount
```

### 3. JSI 호출의 실체 — createNode 한 줄을 따라가면

```cpp
// react-native/ReactCommon/react/renderer/uimanager/UIManagerBinding.cpp
auto createNode = jsi::Function::createFromHostFunction(
    runtime, jsi::PropNameID::forAscii(runtime, "createNode"), 5,
    [uiManager](jsi::Runtime &runtime,
                jsi::Value const &thisVal,
                jsi::Value const *args,
                size_t count) -> jsi::Value {
      auto tag      = args[0].asNumber();
      auto name     = args[1].asString(runtime).utf8(runtime);
      auto surface  = args[2].asNumber();
      auto props    = parseProps(runtime, args[3]);
      auto state    = parseState(runtime, args[4]);
      
      auto shadowNode = uiManager->createNode(
        tag, name, surface, props, state);
      
      // ShadowNode를 JS가 들고 다닐 수 있는 ShadowNodeRef로 래핑
      return jsi::Object::createFromHostObject(
        runtime,
        std::make_shared<ShadowNodeWrapper>(shadowNode)
      );
    });
```

```
호출 흐름 (단일 스레드, 동기):
  JS:   nativeFabricUIManager.createNode(...)
  JSI:  HostFunction 진입, args 파싱
  C++:  UIManager::createNode → ComponentDescriptor::createShadowNode
        → new ViewShadowNode(...)
  C++:  shared_ptr<ShadowNode> 반환
  JSI:  ShadowNodeWrapper로 감싸서 JS에 반환
  JS:   reconciler가 이걸 instance로 보관
  
  전체 비용: 1~5 μs (직렬화 없음, 비동기 큐 없음)
```

---

## 💻 실험으로 확인하기

### 실험 1: createNode 호출 가로채기

```javascript
// 디버그 빌드에서
const original = global.nativeFabricUIManager.createNode;
let counter = 0;

global.nativeFabricUIManager.createNode = function (...args) {
  counter++;
  console.log(`[${counter}] createNode:`, args[1]); // component name
  return original.apply(this, args);
};

// 간단한 컴포넌트 렌더
render(<View><Text>Hi</Text><Text>Bye</Text></View>);

// 콘솔 출력 예:
//   [1] createNode: RCTRawText        ← 'Hi' 텍스트
//   [2] createNode: RCTText
//   [3] createNode: RCTRawText        ← 'Bye' 텍스트
//   [4] createNode: RCTText
//   [5] createNode: RCTView           ← 루트 View
//
// 순서가 *깊이 우선, 후위*인 것에 주목: 자식이 먼저 만들어지고 부모가 만들어진다.
// completeWork가 후위 순회 시점에 호출되기 때문.
```

### 실험 2: setState 시 호출 패턴

```javascript
function App() {
  const [color, setColor] = useState('blue');
  return (
    <View style={{ flex: 1 }}>
      <View style={{ width: 100, height: 100, backgroundColor: color }} />
      <Button title="toggle" onPress={() => setColor(c => c === 'blue' ? 'red' : 'blue')} />
    </View>
  );
}

// 버튼 누르면 출력 (cloneNode* 만 가로채기):
//   cloneNodeWithNewProps (inner View, backgroundColor 바뀐 props)
//   cloneNodeWithNewChildren (outer View)
//   cloneNodeWithNewChildren (RootView)
//   completeRoot
//
// → 변경 경로 위 노드만 clone, 형제 노드는 건드리지 않음
```

### 실험 3: Fiber와 ShadowNode 대응 확인

```javascript
// React DevTools를 켜고 Fiber 트리 보기
//   - 함수 컴포넌트 Fiber (App, MyComponent ...) → ShadowNode 없음
//   - host Fiber (View, Text, Image)            → ShadowNode 있음
//   - Fragment, Context.Provider                 → ShadowNode 없음
//
// 검증: native Fabric inspector에서 ShadowTree dump
//   → host Fiber 개수 ≈ ShadowNode 개수
```

---

## 📊 측정

```
React 갱신 → ShadowNode 변경까지의 호출 비용 — RN 0.74, M1

  단일 host props 변경 (간단한 트리 50 노드, 갱신 노드 1개):
    reconciler work loop      : 0.4 ms
    host config 함수 호출     : ~6회 (변경 경로 위로 clone들)
    JSI 호출 누적             : 0.3 ms
    ShadowTree::commit        : 0.1 ms
    Yoga 레이아웃             : 0.5 ms (트리 작아서 빠름)
    Mount phase 진입까지      : 1.4 ms
    UIView 적용 (Main)        : 0.6 ms
    총합                     : 2.0 ms

  대규모 트리 (1000 노드), 50개 노드 props 변경:
    reconciler work loop      : 4 ms
    host config 함수 호출     : ~180회 (clone 경로들)
    JSI 호출 누적             : 1.2 ms
    ShadowTree::commit        : 0.3 ms
    Yoga 레이아웃             : 5 ms
    Mount phase 진입까지      : 11 ms
    UIView 적용 (Main)        : 4 ms
    총합                     : 15 ms

Bridge 시대 동일 시나리오 비교 (1000 노드, 50개 갱신):
    JS 직렬화 시간           : 12 ms
    Bridge 큐 통과           : 3 ms (스케줄링 지연)
    Native 역직렬화          : 8 ms
    Shadow 레이아웃          : 5 ms
    Main 마운트              : 4 ms
    총합                     : 32 ms

핵심 관측:
  - reconciler 자체 시간은 Bridge/Fabric에서 비슷 (React 자체는 같음)
  - JSI가 직렬화 비용 ~20 ms를 제거
  - 호출 수는 비슷하지만 호출당 단가가 압도적으로 작음
```

---

## 🤔 트레이드오프

```
reconciler ↔ Fabric 분리 구조:
  ✅ React 코어는 RN 비종속적 유지 (DOM·다른 host에도 동일)
  ✅ host config만 갈아끼우면 Fabric/구형 UIManager 양쪽 지원
  ✅ Fiber 트리와 ShadowTree가 *독립적 모델*이라 각자 최적화 가능
  ✅ 함수 컴포넌트·Hook의 모든 React 기능이 그대로 동작
  ❌ 호출 한 번이 reconciler → host config → JSI → C++ 의 4단 점프
  ❌ Fiber와 ShadowNode 둘 다 관리해야 하므로 메모리 사용 증가
  ❌ 디버깅이 두 모델을 오가야 함 (DevTools는 Fiber만, Fabric Inspector는 ShadowTree만)

대안과 비교:
  Flutter: dart의 Element 트리가 곧 RenderObject로 직결됨
           → 분리 비용 없음. 그러나 React 사용 불가.
  웹 ReactDOM: host 함수가 직접 DOM API 호출
           → JSI 같은 중간 경계가 없음. 그러나 DOM 자체가 비싸다.
  RN Fabric: reconciler를 그대로 두고 host 함수만 JSI로 매핑
           → React 호환성과 native 성능을 동시에 잡은 절충.

언제 이 분리가 비용으로 두드러지나:
  매 프레임 *수백 개* 노드를 갱신하는 비정상 패턴
  reconciler work에서 *너무 자주* host 함수를 호출하는 경우
  → useMemo·React.memo·transition으로 갱신 양 자체를 줄여야 함
```

---

## 📌 핵심 정리

```
Fiber와 ShadowNode는 다른 트리
  Fiber 트리 (JS)
    - reconciler의 작업 단위
    - 모든 종류의 컴포넌트(함수·Fragment·Provider·host)
    - mutable, React가 관리
  ShadowTree (C++)
    - 렌더 결과
    - host 컴포넌트만 대응 (View·Text·Image 등)
    - 불변, Fabric이 관리

연결의 메커니즘: host config
  react-reconciler가 정의한 인터페이스 (createInstance 등)
  RN의 ReactFabric.js가 이 인터페이스를 구현
  본체는 nativeFabricUIManager.* 호출 — 즉 JSI

핵심 매핑
  createInstance        → createNode      (ShadowNode 생성)
  appendChild           → appendChild     (자식 추가)
  commitUpdate          → cloneNodeWithNewProps (불변 갱신)
  resetAfterCommit      → completeRoot    (ShadowTree::commit 트리거)

후위 순회로 만들어진다
  completeWork 시점에 host 함수 호출
  → 자식이 먼저 createNode, 그 다음 부모가 createNode + appendChild

불변 갱신
  setState → reconciler가 변경 경로 fiber만 다시 work
  → cloneNodeWithNewProps로 변경 노드만 새로 만듦
  → 부모는 cloneNodeWithNewChildren로 새 자식 가리키도록 새로 만듦
  → 루트까지 도달하면 completeRoot

비용 구조
  reconciler 자체 = React가 결정
  JSI = 직렬화 0, 비동기 0
  ShadowTree commit = atomic CAS
  → 전체 비용에서 JSI는 거의 무료, 진짜 비용은 Yoga 레이아웃과 mount

다음 챕터 예고
  04 → render·commit·mount의 3단계와 동기 측정
  05 → Yoga 레이아웃이 commit phase에서 어떻게 작동하는가
```

---

## 🤔 생각해볼 문제

**Q1.** "Fiber 트리와 ShadowTree는 같은 정보를 두 번 들고 있으니 메모리 낭비다" 라는 주장은 어디까지 맞고 어디부터 틀리는가?

**Q2.** `completeWork` 시점에 host 함수를 후위 순회로 호출하는 이유는 무엇인가? 만약 전위 순회로 호출하면 어떤 문제가 생기는가?

**Q3.** React reconciler는 RN/DOM/다른 host에 대해 *동일한 코드*다. 그런데도 React DOM과 React Native의 동작이 다른 이유를 host config 관점에서 설명하라.

> 💡 **해설**
>
> **Q1.** 두 트리가 같은 컴포넌트를 표현한다는 점에선 정보 중복이 맞다. 하지만 (1) Fiber는 함수 컴포넌트·Hook 상태·effect queue 같은 React 전용 메타데이터를 들고 있고, (2) ShadowNode는 props·layoutMetrics·EventEmitter 같은 렌더 전용 데이터를 들고 있어 *역할이 분리*되어 있다. 또 ShadowTree는 *불변*이라 가지 공유로 메모리를 절약하지만 Fiber는 mutable이라 그런 절약이 없다. 즉 "정보가 두 번 있다"가 아니라 "역할이 다른 두 자료구조가 있다"가 정확하다. 메모리 비용은 보통 ShadowNode 한 개당 200~500 bytes 정도라 1000 노드 트리에서도 500 KB 안팎으로 모바일 앱에 큰 부담은 아니다.
>
> **Q2.** 부모의 createInstance는 자식 instance를 *appendInitialChild로 받아야* 하므로 자식이 먼저 만들어져 있어야 한다. 전위 순회로 부모 먼저 만들면 자식 instance가 아직 없으니 "임시 placeholder"를 만들었다가 나중에 replace해야 하는데, 이는 불필요한 alloc과 mutation을 강제한다. 후위 순회는 자식 → 부모 순으로 한 번에 완성된 instance를 만든다. 또 Fiber의 completeWork는 *모든 자식 작업이 끝난 뒤* 호출되도록 설계되어 있어 자연스럽게 후위 순회 시점이 되고, 이때 host 함수를 부르는 게 reconciler의 설계 의도와 일치한다.
>
> **Q3.** reconciler가 호출하는 host 함수의 *본체*가 다르기 때문이다. React DOM에서 `createInstance('div', props)`는 `document.createElement('div')` 후 props를 attribute로 적용한다. React Native Fabric에서 같은 호출은 `nativeFabricUIManager.createNode(tag, 'RCTView', ...)` 가 되어 C++ ShadowNode를 만든다. reconciler는 그저 "createInstance가 instance를 돌려준다" 만 알 뿐, 그 instance가 DOM Element인지 ShadowNode인지 모른다. 이게 React의 host-agnostic 설계의 핵심이며, ReactDOM·ReactNative·ReactThreeFiber 등 다양한 host가 같은 reconciler 위에 올라탈 수 있는 이유다. 그래서 useState나 transition 같은 reconciler-level 기능은 모든 host에서 동일하게 작동하지만, *어떤 픽셀이 어떻게 그려지는지*는 host config이 결정한다.

---

<div align="center">

**[⬅️ 이전: C++ Shadow Tree](./02-cpp-shadow-tree.md)** | **[다음: 렌더 파이프라인 ➡️](./04-render-pipeline.md)**

</div>
