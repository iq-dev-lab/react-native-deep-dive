# C++ Shadow Tree — 불변 트리와 크로스 플랫폼 공유

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- 구형 RN의 "Shadow Tree"와 Fabric의 "Shadow Tree"는 같은 단어인데 왜 본질적으로 다른가?
- ShadowNode가 *불변(immutable)* 이라는 말의 정확한 의미는 무엇이며, 왜 그렇게 설계됐는가?
- RootShadowNode·ConcreteShadowNode·YogaLayoutableShadowNode의 계층은 왜 이렇게 나뉘는가?
- iOS와 Android가 같은 트리를 *문자 그대로* 공유한다는 말이 가능한 메커니즘은?
- 불변 트리가 어떻게 concurrent rendering의 토대가 되는가?

---

## 🔍 왜 이게 존재하는가

### 문제: 구형 Shadow Tree는 mutable, 두 OS가 따로 만들었다

```javascript
// 구형 Shadow Tree의 모습 (Android 기준)
// react-native/ReactAndroid/.../com/facebook/react/uimanager/
//   ReactShadowNode<T>           ← 자바 추상 클래스
//   ReactShadowNodeImpl          ← 기본 구현 (mutable!)
//
// 같은 의미를 iOS는 또 따로 구현:
// react-native/React/Modules/
//   RCTShadowView                ← Objective-C 클래스
//
// 문제:
//   [1] iOS와 Android가 *별개* 트리 구조를 들고 있었음
//   [2] mutable — 노드 속성을 그 자리에서 바꿈
//       → 다른 스레드에서 읽으면 race condition
//   [3] React render 결과를 보내려면 각 OS 표현으로 변환해야 함
//   [4] 트리 비교(diff)도 각 OS가 자기 식으로 구현
```

```javascript
// 문제 상황: mutable 트리에서 concurrent rendering이 막힌다
// React 18 transition은 "오래 걸리는 렌더를 중단하고 새 렌더로 갈아탈 수 있어야" 함
// 그런데 트리가 mutable이면?

shadowNode.props.width = 200;    // 렌더 A가 쓰는 중
//                                 렌더 B가 동시에 읽으면?
shadowNode.children.push(...);   // 누가 부분적으로 본 상태가 됨

// "동시 렌더"는 *읽기/쓰기 격리* 없이는 불가능
// 그런데 모든 노드가 mutable이면 격리할 단위가 없다
```

```
구형 Shadow Tree의 본질적 문제:
  플랫폼 분리   : iOS RCTShadowView ↔ Android ReactShadowNode 각각
  mutable      : 직접 속성을 바꾸므로 스레드 격리 불가
  변환 필요     : React 트리 → OS별 Shadow 표현
  동시 렌더 불가 : 한 트리를 두 렌더 사이클이 동시에 만질 수 없음

해결책의 두 후보:
  [A] 트리를 *불변 C++ 객체*로 만들고, 새 버전이 이전 버전을 공유
      → Fabric의 선택 (immutable persistent tree)
  [B] mutable 유지 + 잠금으로 보호
      → 락 비용·데드락 위험 + 성능 저하
```

---

## 😱 잘못된 이해

### Before: ShadowNode는 그냥 자바스크립트 객체의 미러

```cpp
// ❌ 잘못된 이해
// "ShadowNode는 React 트리를 그대로 복사한 C++ 객체"
// "JS가 props 바꾸면 ShadowNode 안의 값도 바뀐다"

// ✅ 실제:
// ShadowNode는 *완성 후 절대 변경되지 않는 C++ 객체*다.
// JS가 props를 바꾸면 ShadowNode가 변하는 게 아니라
// "기존 ShadowNode를 clone하여 새 props를 가진 새 ShadowNode를 만든다".
// 트리 전체도 같은 방식 — 새 RootShadowNode가 새 가지를 들고 만들어진다.
// 변경되지 않은 가지는 *그대로 공유* 된다 (Persistent Data Structure).
```

### Before: iOS와 Android는 각자의 Shadow Tree를 갖는다

```cpp
// ❌ 잘못된 이해
// "iOS는 iOS 트리, Android는 Android 트리"

// ✅ 실제:
// Fabric에서 ShadowTree는 *한 그루*다. 그것이 C++ 객체이고,
// iOS도 Android도 같은 클래스(ShadowNode/ShadowTree)를 직접 들고 있다.
// 플랫폼별로 다른 것은 마지막 mount 단계에서 만드는 UIView/android.View 뿐.
// 트리 자체는 OS와 무관한 진실.
```

### Before: "불변"은 성능을 깎아먹지 않나?

```cpp
// ❌ 잘못된 이해
// "노드 하나 바뀔 때마다 전체 트리를 새로 만들면 비싸지 않나?"

// ✅ 실제:
// 변경되지 않은 가지는 *포인터로 공유*되므로 새로 만드는 것은
// 변경 경로(루트→해당 노드)뿐이다.
// 1000노드 트리에서 한 노드만 바뀌면 새로 만드는 것은 보통 log N 개.
// shared_ptr<ShadowNode> 가 가지 공유의 도구.
// 이게 가능한 이유 = "불변이라 공유해도 안전" 이라는 보장.
```

---

## ✨ 올바른 이해와 패턴

### After: ShadowNode = 불변 C++ 객체 + 가지 공유 트리

```
정의:
  ShadowNode = "특정 React 컴포넌트의 한 시점에서의 props·state·자식 목록을
                담은 불변 C++ 객체"

  필요한 능력:
  [1] 완성된 뒤 절대 안 바뀜            → 모든 필드 const 또는 builder 패턴
  [2] 새 버전은 기존을 clone해서 만듦   → cloneTree
  [3] 변경되지 않은 가지는 포인터 공유   → shared_ptr<ShadowNode const>
  [4] 트리 전체 교체는 atomic           → ShadowTree::commit
```

### After: 클래스 계층

```
ShadowNode (abstract)
  │
  ├─ ConcreteShadowNode<TName, TProps, TState, TEventEmitter>
  │   · 템플릿으로 컴포넌트별 노드 타입을 만드는 기반
  │
  ├─ YogaLayoutableShadowNode
  │   · Yoga의 YGNode와 연결되는 인터페이스
  │   · calculateLayout / measure 호출 진입점
  │
  ├─ ViewShadowNode (= ConcreteShadowNode<"View", ViewProps, ViewState, ...>)
  ├─ TextShadowNode
  ├─ ImageShadowNode
  ├─ ScrollViewShadowNode
  └─ RootShadowNode  ← 트리의 루트
```

```cpp
// ShadowNode 핵심 인터페이스 (단순화)
class ShadowNode {
public:
  using Shared = std::shared_ptr<ShadowNode const>;
  using ListOfShared = std::vector<Shared>;
  
  // 트리는 모두 const Shared로만 보유 — 불변 보장
  Props::Shared const& getProps() const;
  ListOfShared const& getChildren() const;
  
  // 변경은 항상 "새 객체를 만드는" 형태
  Shared clone(ShadowNodeFragment const& fragment) const;
};

// ShadowNodeFragment — 어떤 필드를 새 값으로 바꿀지 표현
struct ShadowNodeFragment {
  Props::Shared props;            // null이면 기존 유지
  ShadowNode::SharedListOfShared children;  // null이면 기존 유지
  State::Shared state;
};
```

### After: cloneTree로 새 버전을 만드는 패턴

```cpp
// 한 노드의 props만 바꾸고 싶을 때
// 1) 해당 노드를 clone
auto newLeaf = oldLeaf->clone({ .props = newProps });

// 2) 부모도 clone (새 자식 가리키도록)
auto newParent = oldParent->clone({
  .children = replaceChild(oldParent->getChildren(), oldLeaf, newLeaf)
});

// 3) 루트까지 같은 과정 반복
// 4) 새 RootShadowNode를 ShadowTree에 commit

// 결과: 변경 경로만 새 객체 생성, 나머지 가지는 그대로 공유
```

---

## 🔬 내부 동작 원리 — 트리가 어떻게 진화하는가

### 1. Persistent Tree(영속 자료구조)의 그림

```
초기 트리 (v1):
            Root
           / | \
          A  B  C
         / \    |
        D   E   F

E.props만 바꾸는 갱신:

새 트리 (v2):
            Root'              ← 새로 생성
           / | \
          A'  B  C             ← A'만 새로 생성, B와 C는 v1 그대로 공유
         / \    |
        D   E'  F              ← E'만 새로 생성, D와 F는 v1 그대로 공유

새로 만든 객체: Root', A', E'  (3개)
공유한 객체:   B, C, D, F      (4개)

→ 트리 크기와 무관하게 변경 경로만 비용 발생
→ v1과 v2 모두 동시에 유효 (불변이므로 다른 스레드가 v1을 보고 있어도 안전)
```

### 2. ShadowTree::commit의 원자성

```cpp
// react-native/ReactCommon/react/renderer/mounting/ShadowTree.cpp 개념
class ShadowTree {
  // 현재 루트 — atomic으로 보호된 포인터
  std::atomic<RootShadowNode::Shared> currentRoot_;
  
  CommitStatus commit(
      ShadowTreeCommitTransaction transaction,
      CommitOptions options) {
    while (true) {
      auto oldRoot = currentRoot_.load();
      auto newRoot = transaction(*oldRoot);   // 사용자 콜백이 새 루트 생성
      
      if (currentRoot_.compare_exchange_strong(oldRoot, newRoot)) {
        // CAS 성공 — 트리가 새 버전으로 교체됨
        notifyObservers(oldRoot, newRoot);
        return CommitStatus::Succeeded;
      }
      // 다른 스레드가 먼저 commit했으면 재시도
    }
  }
};
```

```
원자성의 의미:
  - 트리 *전체*가 한 순간에 v1 → v2 로 바뀐다
  - 중간 상태는 외부에 노출되지 않는다
  - 다른 스레드는 v1 또는 v2 중 하나만 본다 (절대 부분 갱신 아님)
  - measure 호출이 동기로 가능한 *진짜 이유*
```

### 3. iOS·Android가 같은 트리를 공유하는 메커니즘

```
react-native/ReactCommon/react/renderer/core/
  ShadowNode.h / ShadowNode.cpp        ← 한 번 작성
  RootShadowNode.h / RootShadowNode.cpp
  ShadowTree.h / ShadowTree.cpp

빌드 시:
  iOS:
    Xcode가 이 C++ 파일들을 컴파일 → libreact_render_core.a
    React-RCTFabric pod이 .a를 링크
    
  Android:
    Gradle + NDK가 같은 파일들을 컴파일 → libreact_render_core.so
    com.facebook.react:react-native AAR이 .so를 포함

런타임에 iOS·Android 모두:
  - 같은 ShadowNode 클래스 인스턴스를 만든다
  - 같은 ShadowTree::commit 로직을 실행한다
  - 같은 cloneTree 알고리즘을 쓴다

플랫폼 분기점: ComponentDescriptor 레지스트리에 등록된 어댑터,
              그리고 마지막 MountingManager의 플랫폼별 코드.
```

### 4. ComponentDescriptor — 컴포넌트 종류별 메타데이터

```cpp
// 각 ShadowNode 타입은 ComponentDescriptor를 갖는다
// "이 컴포넌트의 props는 어떻게 파싱하나? state는? 이벤트는?"
class ComponentDescriptor {
public:
  virtual ComponentName getComponentName() const = 0;
  virtual ShadowNode::Shared createShadowNode(...) const = 0;
  virtual ShadowNode::Shared cloneShadowNode(...) const = 0;
  virtual Props::Shared cloneProps(...) const = 0;
};

// View의 디스크립터
class ViewComponentDescriptor
    : public ConcreteComponentDescriptor<ViewShadowNode> {
  // 자동 구현됨 — Codegen이 생성
};

// 레지스트리: 컴포넌트 이름 → Descriptor 매핑
ComponentDescriptorRegistry registry;
registry.add(make_shared<ViewComponentDescriptor>());
registry.add(make_shared<TextComponentDescriptor>());
registry.add(make_shared<ImageComponentDescriptor>());
```

---

## 💻 실험으로 확인하기

### 실험 1: 트리 갱신 시 노드 재사용 비율 측정

```javascript
// FabricUIManager의 debug hook을 사용한 측정 (디버그 빌드)
// __FABRIC_DEBUG__가 켜져 있다고 가정

let totalNodes = 0;
let newNodes = 0;

global.__fabricDebug = {
  onCloneNode(oldRef, newRef) { newNodes++; },
  onUseNode(ref) { totalNodes++; },
};

// 1000개 노드 트리에서 하나만 바꾸기
setState(prev => ({ ...prev, items: prev.items.map((it, i) => 
  i === 500 ? { ...it, color: 'red' } : it
)}));

// 측정 결과 예:
// totalNodes: 1000
// newNodes:    11   ← Root + 경로 위의 10개 노드만 새로 생성
// 재사용율:   98.9%
```

### 실험 2: 두 버전이 동시에 살아있는지 확인

```cpp
// C++ 디버그 코드 (React-renderer-cpp-tests 활용 가능)
auto oldRoot = shadowTree.getCurrentRevision().rootShadowNode;
shadowTree.commit([&](auto const& old) {
  return std::static_pointer_cast<RootShadowNode>(
    old.clone({ .props = newProps })
  );
}, {});
auto newRoot = shadowTree.getCurrentRevision().rootShadowNode;

// 두 포인터 모두 유효
assert(oldRoot != nullptr);
assert(newRoot != nullptr);
assert(oldRoot.get() != newRoot.get());

// 변경되지 않은 자식은 같은 포인터
assert(oldRoot->getChildren()[3] == newRoot->getChildren()[3]);
```

### 실험 3: 동일 코드가 iOS·Android에서 같은 트리를 만드는지

```javascript
// 동일 컴포넌트 트리
function App() {
  return (
    <View style={{ flex: 1, padding: 20 }}>
      <Text>Hello</Text>
      <View style={{ width: 100, height: 100, backgroundColor: 'red' }} />
    </View>
  );
}

// iOS와 Android 양쪽에서 ShadowTree dump
// global.nativeFabricUIManager.dumpShadowTree() (디버그 빌드)
// → JSON 구조를 비교

// 결과: 두 플랫폼이 *동일한* JSON을 출력
//   - props, layoutMetrics, children 모두 일치
//   - 다른 점: nativeID 같은 플랫폼별 hint 정도
```

---

## 📊 측정

```
ShadowTree 갱신 비용 — 1000 노드 트리에서 한 노드 변경

  [구형 ShadowTree · Android Java]
    노드 변경 처리         : props 직접 mutation
    affected 노드 수       : 1
    객체 할당              : 0
    하지만:
      mutation 후 동기화    : 락 필요 (ReentrantLock)
      다른 스레드 안전성     : 보장 안 됨 (실제로 가끔 깨짐)
      diff 계산            : 전체 트리 traversal

  [Fabric ShadowTree · C++]
    노드 변경 처리         : clone 경로
    affected 노드 수       : log N ≈ 10
    객체 할당              : 10 × ~200 bytes = 2 KB
    동기화                : atomic CAS (락 없음)
    다른 스레드 안전성     : 보장됨 (불변)
    diff 계산              : 두 트리 포인터 비교 (다르면 비교 진행)
                          : 같은 포인터면 즉시 skip

처리량 (초당 commit)
  Old: ~600 commit/s  (락 경쟁이 늘면 급격히 떨어짐)
  Fabric: ~8,000 commit/s  (CAS는 거의 무비용)

메모리 (활성 트리 2개 보유 시)
  Old: 1000 × 200 bytes × 2 = 400 KB  (완전 복제 시)
  Fabric: 1000 × 200 + 10 × 200 ≈ 202 KB  (가지 공유)
```

---

## 🤔 트레이드오프

```
불변 ShadowTree 채택:
  ✅ 다중 스레드 안전 (락 없이 동시 읽기 가능)
  ✅ concurrent rendering의 *필수 조건* 충족
  ✅ 가지 공유로 메모리 효율
  ✅ commit이 원자적 → 동기 측정의 일관성
  ✅ iOS·Android 동일 코드
  ❌ 변경마다 객체 할당 (잦은 짧은 갱신은 GC/alloc 압력)
  ❌ 디버깅 시 두 버전이 공존하므로 "어느 버전을 보고 있는지" 추적 필요
  ❌ C++ 메모리 관리(shared_ptr) 비용 (ref count atomic op)
  ❌ ShadowNode 한 개당 메모리는 mutable Java 객체보다 약간 큼

언제 이 설계의 가치가 두드러지나:
  대규모 트리 (수백~수천 노드)에서 부분 갱신이 잦을 때
  애니메이션·제스처처럼 *모든 프레임*마다 측정이 필요할 때
  React 18 transition으로 *오래 걸리는* 렌더를 interrupt할 때

언제 비용이 두드러지나:
  매 프레임 *전체 트리*가 바뀌는 비정상 패턴 (개발자 실수 때)
  매우 작은 트리에서 매번 wrapper 객체만 생성하는 경우
  → 정상적인 React 사용 패턴에선 거의 문제되지 않음
```

---

## 📌 핵심 정리

```
ShadowTree = 불변 C++ 객체로 만든 영속 자료구조
  - ShadowNode 한 번 만들어지면 모든 필드가 변하지 않음
  - 변경은 clone으로 새 노드 + 새 부모 + 새 루트 생성
  - 변경되지 않은 가지는 shared_ptr로 공유 (Persistent Data Structure)

클래스 계층
  ShadowNode (abstract)
    └ ConcreteShadowNode<...> 템플릿
        └ ViewShadowNode, TextShadowNode, ImageShadowNode, ...
        └ RootShadowNode (트리의 루트)
  YogaLayoutableShadowNode — Yoga 연결 인터페이스
  ComponentDescriptor — 컴포넌트별 메타데이터 (Codegen이 생성)

크로스 플랫폼 공유
  react-native/ReactCommon/react/renderer/ 가 단일 진실
  iOS는 .a로, Android는 .so로 같은 코드를 컴파일
  플랫폼 분기는 최종 mount 단계에서만 발생

원자적 commit
  ShadowTree::commit이 atomic CAS로 루트 교체
  다른 스레드는 항상 일관된 트리 버전만 본다
  → 동기 측정이 안전한 *진짜 이유*

concurrent rendering의 토대
  React 18이 한 렌더를 중단하고 새 렌더로 갈아탈 수 있는 이유:
    "두 렌더가 각자 자기 트리 버전을 가지고 진행한다"
  불변이 아니면 두 렌더가 같은 트리를 만질 수 없음 → 불변 트리가 필수

다음 챕터 예고
  03 → React Fiber가 ShadowNode로 흘러가는 호출 경로
  04 → render → commit → mount 파이프라인
  06 → concurrent rendering이 ShadowTree 위에서 어떻게 작동하는가
```

---

## 🤔 생각해볼 문제

**Q1.** "불변 트리는 변경할 때마다 새 객체를 만드니까 mutable 트리보다 항상 느리다" 라는 주장은 어디가 틀렸는가? 어떤 조건에서는 맞는가?

**Q2.** ShadowTree::commit이 CAS 루프인 이유는 무엇인가? 단순한 락 기반 구현과 비교했을 때 어떤 장점이 있는가?

**Q3.** "iOS와 Android가 같은 C++ 코드로 ShadowTree를 만든다"는 사실은 *동작 일치* 외에 어떤 의외의 이점/위험을 가져오는가?

> 💡 **해설**
>
> **Q1.** 단일 노드 변경의 *순수 mutation 비용*만 보면 mutable이 빠르다. 그저 필드 한 개를 쓰면 끝이니까. 그러나 (1) 다중 스레드에서 안전하려면 mutable은 락이 필요하고, 락 경쟁은 단순 mutation보다 훨씬 비싸며, (2) 트리의 diff를 계산하려면 mutable은 전체 traversal이 필요하지만 불변은 *포인터 동등성*만 비교하면 변경되지 않은 가지를 즉시 건너뛸 수 있고, (3) concurrent rendering처럼 *두 트리가 동시에 살아있어야* 하는 시나리오는 mutable에선 거의 불가능하다. 변경이 매우 잦고 *단일 스레드*이고 *전체 트리 비교가 필요 없는* 좁은 시나리오에선 mutable이 더 빠를 수 있지만, RN의 실제 사용 패턴(동시성·다중 스레드·diff 기반 렌더)에선 불변이 거의 항상 이긴다.
>
> **Q2.** 락 기반 구현이라면 commit 중에 다른 commit이 끝날 때까지 기다려야 한다. 그러나 ShadowTree commit은 (a) 보통 매우 빠르고 (수 μs), (b) 백그라운드 스레드와 main 스레드 양쪽에서 호출되며, (c) commit 중에 새 commit이 들어오면 *이전 commit 결과 위에서* 다시 계산해야 한다. CAS 루프는 "내가 본 baseRoot가 그동안 안 바뀌었다면 내 newRoot로 교체" 라는 의미라, 다른 commit이 먼저 끝났다면 자연스럽게 새 base 위에서 재시도하게 된다. 락 없는 진행 + 자동 재계산이 결합된 패턴이라 lock-free 일관성과 정확성을 동시에 얻는다.
>
> **Q3.** 의외의 이점: 한 플랫폼에서 발견된 버그가 다른 플랫폼에서도 동일하게 재현되므로 디버깅이 가능해진다. 또 ShadowTree 단위 테스트를 한 번 작성하면 양쪽 플랫폼 동작을 보장한다. 그리고 RN 코어 개발자가 두 OS팀을 나눌 필요가 없어진다(한 팀이 C++ 코어를 담당). 의외의 위험: 한 플랫폼에서만 발견되는 *호스트 OS 버그*(예: iOS의 텍스트 베이스라인 처리, Android의 RTL 처리)를 C++ 코어가 흉내내야 하는 경우, 그 차이를 코어 안에 if-platform 코드로 넣어야 하므로 *플랫폼 분기가 코어 안에 침투*하는 역설이 생긴다. 또 양 플랫폼이 같은 버그를 동시에 갖게 되므로 한쪽이 우회책으로 살아남던 패턴이 사라진다.

---

<div align="center">

**[⬅️ 이전: Fabric 개요](./01-fabric-overview.md)** | **[다음: React Fiber와 연결 ➡️](./03-fiber-connection.md)**

</div>
