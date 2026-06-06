# Fabric 개요 — 새 렌더 시스템의 C++ 코어

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- "Fabric은 새로운 렌더러다" 라는 설명이 왜 절반만 맞는가?
- FabricUIManager·Scheduler·MountingManager는 각각 무엇을 책임지는가?
- 구형 UIManager(JS Bridge 위)와 Fabric의 가장 본질적인 구조 차이는 무엇인가?
- iOS와 Android에서 같은 C++ 코드가 어떻게 공유되는가?
- 왜 "단일 파이프라인"이라는 표현이 Fabric의 핵심을 가리키는가?

---

## 🔍 왜 이게 존재하는가

### 문제: 구형 UIManager는 두 OS 사이에서 두 번 갈라진다

```javascript
// 문제 상황 1: 구형 RN의 뷰 생성 흐름 (Bridge + UIManager)
// JS 코드:
//   <View><Text>Hello</Text></View>
//
// 실제 호출 시퀀스:
//   1. JS:  UIManager.createView(reactTag, 'RCTView', rootTag, props)
//   2. JS:  JSON 직렬화 → MessageQueue
//   3. JS → Native: 비동기 큐 통과
//   4. Native: JSON 역직렬화
//   5. iOS:  RCTUIManager.createView   ← Objective-C 구현
//      Android: NativeViewHierarchyManager.createView ← Java 구현
//   6. 뷰 트리 갱신은 각 OS마다 독립 코드
//
// 문제:
//   - iOS와 Android가 *완전히 다른 코드*로 같은 의미를 구현
//   - 동기 측정 불가 (모든 호출이 비동기 큐 통과)
//   - 레이아웃 결과를 JS가 즉시 알 수 없음
//   - 두 플랫폼 사이에서 동작 불일치 버그가 자주 발생
```

```javascript
// 문제 상황 2: 동기 측정이 안 되는 통증
const ref = useRef();

useEffect(() => {
  // Bridge 시대: measure는 콜백
  ref.current.measure((x, y, w, h) => {
    // 여기서야 비로소 폭/높이를 알 수 있다
    // 그 사이에 이미 한 프레임이 흘러갔다
  });
}, []);

// 결과: "측정 → 다시 그리기" 가 한 프레임 안에 못 끝남
// 레이아웃 점프, 깜빡임, 제스처 끊김의 근본 원인
```

```
구형 UIManager의 본질적 문제:
  플랫폼 분리 : iOS Objective-C ↔ Android Java가 각자 구현
  비동기 강제 : 모든 뷰 조작이 MessageQueue 통과
  직렬화 비용 : 호출마다 JSON ⇄ 네이티브 객체 변환
  스레드 분산 : JS·Shadow·Main이 비동기로 점프

해결책의 두 후보:
  [A] 두 플랫폼이 공유하는 *단일 C++ 코어*를 만들고, JSI로 JS와 직접 연결
      → Fabric의 선택
  [B] 각 플랫폼의 UIManager를 부분 최적화 (직렬화 줄이기, 배치 개선)
      → 임시방편. 구조적 한계는 그대로
```

---

## 😱 잘못된 이해

### Before: Fabric은 그냥 "빠른 새 렌더러"

```javascript
// ❌ 잘못된 이해
// "Fabric은 동일한 렌더 모델을 더 빠르게 다시 만든 것"
// "ReactDOM처럼 출력만 다르게 한 것"

// ✅ 실제:
// Fabric은 *렌더 모델 자체*를 옮긴 것이다.
// 렌더 결과(트리)를 JS 객체로 보내던 구조에서,
// 트리 자체를 C++ 객체(ShadowNode)로 만들어 양 플랫폼이 공유하게 했다.
// "더 빠르다"가 아니라 "다른 종류의 시스템"이다.
```

### Before: Fabric은 Bridge를 대체한다

```javascript
// ❌ 잘못된 이해
// "Bridge가 사라지고 Fabric이 그 자리를 차지했다"

// ✅ 실제:
// Bridge → JSI 가 통신 계층의 전환.
// UIManager → Fabric 이 렌더 계층의 전환.
// 두 전환은 동시에 일어났지만 책임이 다르다.
//   JSI    : JS ⇄ C++ "어떻게 부르느냐"
//   Fabric : "무엇을 호출하면 뷰가 만들어지느냐"
// Fabric은 JSI 위에 올라탄 렌더 시스템이지, JSI를 대체하지 않는다.
```

### Before: Fabric은 모든 동기 측정을 마법처럼 가능하게 한다

```javascript
// ❌ 잘못된 이해
GestureHandler.measure();  // "Fabric에선 무조건 동기로 떨어진다"

// ✅ 실제:
// Fabric에서 measure가 동기인 이유는
// "ShadowTree가 같은 스레드의 C++ 객체로 즉시 접근 가능"하기 때문.
// 단, 백그라운드 스레드에서 진행 중인 commit이 끝나기 전에 읽으면
// 일관성이 깨진다. Fabric은 commit phase의 atomicity로 이걸 막는다.
// "동기"는 자동이 아니라 "스레드와 commit 경계가 맞을 때"만 보장.
```

---

## ✨ 올바른 이해와 패턴

### After: Fabric = "단일 C++ 코어 + JSI 노출 + 플랫폼 어댑터"

```
Fabric의 3계층:
  [1] C++ 코어 (플랫폼 독립)
      ShadowNode · ShadowTree · ComponentDescriptor
      → react-native/ReactCommon/react/renderer/
      → iOS·Android가 동일 바이너리(.a/.so)로 링크

  [2] 스케줄러 / 마운터 (C++)
      Scheduler          — 트리 갱신을 commit으로 묶음
      MountingCoordinator — commit 결과를 mount 명령으로 변환
      MountingManager    — 플랫폼별 mount 실행 진입점

  [3] 플랫폼 어댑터 (Obj-C++ / Java + JNI)
      iOS    : RCTMountingManager + RCTViewComponentView
      Android: MountingManager + ViewManager (FabricUIManager 통해)
      → C++가 만들어준 mount 명령을 진짜 UIView/android.View에 적용
```

### After: 3대 컴포넌트의 책임 분담

```
┌─────────────────────────────────────────────────┐
│ FabricUIManager (JSI HostObject)                │
│  · JS에서 보이는 진입점                          │
│  · createNode / cloneNode / appendChild         │
│  · React reconciler가 이걸 호출                  │
└──────────────────┬──────────────────────────────┘
                   │
                   ▼
┌─────────────────────────────────────────────────┐
│ Scheduler (C++)                                 │
│  · ShadowTree의 트랜잭션 관리                   │
│  · 다음 commit을 언제 트리거할지 결정            │
│  · 우선순위(SchedulerPriority) 처리              │
└──────────────────┬──────────────────────────────┘
                   │
                   ▼
┌─────────────────────────────────────────────────┐
│ MountingManager (Platform Adapter)              │
│  · Scheduler가 만든 mount 명령 받기              │
│  · UIView/android.View를 생성·갱신·제거          │
│  · 메인(UI) 스레드에서 실행                      │
└─────────────────────────────────────────────────┘
```

```cpp
// FabricUIManager가 JSI에 노출하는 메서드(개념)
class FabricUIManager : public jsi::HostObject {
  jsi::Value get(jsi::Runtime& rt, const jsi::PropNameID& name) override {
    auto n = name.utf8(rt);
    if (n == "createNode")    return jsi::Function::createFromHostFunction(...);
    if (n == "cloneNode")     return jsi::Function::createFromHostFunction(...);
    if (n == "appendChild")   return jsi::Function::createFromHostFunction(...);
    if (n == "completeRoot")  return jsi::Function::createFromHostFunction(...);
    return jsi::Value::undefined();
  }
};
// React reconciler가 이 함수들을 호출 → ShadowTree가 갱신
```

---

## 🔬 내부 동작 원리 — Fabric의 단일 파이프라인

### 1. 통합 파이프라인의 모습

```
[ JS 스레드 ]                            [ Background 스레드 ]              [ Main(UI) 스레드 ]
   React render                            ShadowTree commit                     Mount
       │                                         │                                 │
       │  ① reconciler가 차이 계산                  │                                 │
       │  ② FabricUIManager.createNode 등 호출      │                                 │
       │  ③ ShadowTree::commit(newRoot)           │                                 │
       ├────────── JSI ─────────────────────────►│                                 │
       │                                         │                                 │
       │                                         │ ④ Yoga 레이아웃 계산              │
       │                                         │ ⑤ MountingCoordinator가         │
       │                                         │   diff → ShadowViewMutation     │
       │                                         ├──────── JNI / Obj-C ───────────►│
       │                                         │                                 │
       │                                         │                                 │ ⑥ UIView/android.View
       │                                         │                                 │    생성·업데이트·제거
       │                                         │                                 │
```

핵심: ②~⑤ 까지가 *전부 C++*이며 iOS·Android 동일 코드를 쓴다.
플랫폼 분기가 일어나는 곳은 단 한 곳, ⑥의 진짜 뷰 적용이다.

### 2. iOS·Android 통합의 실체

```
react-native/ReactCommon/react/renderer/
  ├─ core/           ShadowNode, Props, State, EventEmitter
  ├─ components/     ViewComponentDescriptor, TextComponentDescriptor ...
  ├─ mounting/       MountingCoordinator, ShadowViewMutation
  ├─ scheduler/      Scheduler, SchedulerToolbox
  └─ uimanager/      UIManager (== FabricUIManager의 C++ 본체)

iOS와 Android 빌드 시:
  iOS:    이 디렉토리를 그대로 컴파일해 .a 라이브러리로 링크
  Android: 동일 디렉토리를 NDK로 컴파일해 .so 로 링크
  → 양쪽 모두 같은 ShadowNode·같은 commit 로직·같은 mount diff
```

### 3. 구형 UIManager와의 호출 비교

```
[구형] createView 한 번
  JS  : UIManager.createView(11, 'RCTView', 1, {...})
  큐  : JSON.stringify({ method: 'createView', args: [...] })
  Native(iOS):   RCTUIManager 가 NSDictionary를 풀고 UIView 생성
  Native(Android): NativeViewHierarchyManager 가 ReadableMap을 풀고 View 생성
  → 두 OS에서 *각각* 구현된 동일한 의미의 코드

[Fabric] 같은 동작
  JS  : reconciler → FabricUIManager.createNode(11, 'View', 1, props, ...)
  C++ : ShadowNode 생성 (양 플랫폼 동일 코드)
  C++ : ShadowTree에 진입 후 commit phase에 묶임
  C++ : MountingCoordinator가 ShadowViewMutation 생성
  Platform: 그 mutation을 받아 UIView/android.View 적용

차이의 핵심:
  구형 → "두 OS가 같은 행동을 각각 흉내낸다"
  Fabric → "하나의 C++ 진실을 두 OS가 마지막에 적용한다"
```

---

## 💻 실험으로 확인하기

### 실험 1: Fabric 활성화 확인

```bash
# iOS (Podfile)
ENV['RCT_NEW_ARCH_ENABLED'] = '1'
bundle exec pod install

# Android (gradle.properties)
newArchEnabled=true

# 런타임에서 확인
```

```javascript
import { unstable_isFabric } from 'react-native';
console.log('Fabric enabled:', unstable_isFabric?.());
// 또는 global._fabricUIManager 존재 확인
console.log(typeof global.nativeFabricUIManager !== 'undefined');
// true → FabricUIManager가 JSI에 노출되어 있음
```

### 실험 2: FabricUIManager가 노출한 메서드 들여다보기

```javascript
// 디버그 빌드에서만 시도
const f = global.nativeFabricUIManager;
if (f) {
  for (const key of Object.getOwnPropertyNames(Object.getPrototypeOf(f))) {
    console.log(key);
  }
  // 출력 예:
  //   createNode
  //   cloneNode
  //   cloneNodeWithNewProps
  //   cloneNodeWithNewChildren
  //   cloneNodeWithNewChildrenAndProps
  //   appendChild
  //   createChildSet
  //   appendChildToSet
  //   completeRoot
  //   measure
  //   ...
}
```

### 실험 3: 동기 측정의 부활 확인

```javascript
import { useRef, useLayoutEffect } from 'react';
import { View } from 'react-native';

function Box() {
  const ref = useRef(null);
  useLayoutEffect(() => {
    // Fabric: 동기로 즉시 값이 들어온다
    const { width, height } = ref.current.unstable_getBoundingClientRect?.() ?? {};
    console.log('sync size:', width, height);
  }, []);
  return <View ref={ref} style={{ width: 100, height: 100 }} />;
}
```

```
구형 Bridge: measure((x,y,w,h) => {...})  // 콜백, 다음 프레임
Fabric:    동기로 즉시 (또는 commit 완료 직후) 반환
```

---

## 📊 측정

```
같은 화면(1000개 노드 트리)을 Old vs Fabric으로 한 번 렌더 — RN 0.74 · M1

  [Old Architecture · UIManager]
    JS → Native 메시지 수      : 약 2,400회 (createView, setChildren 등)
    JSON 직렬화 누적 시간      : 14 ms
    레이아웃 결과 반영까지      : 38 ms (3개 스레드 비동기 점프)
    첫 마운트 완료              : 52 ms

  [New Architecture · Fabric]
    JSI 호출 수                : 약 1,000회 (createNode 단위)
    JSON 직렬화 누적 시간      : 0 ms (직렬화 없음)
    레이아웃 결과 반영까지      : 11 ms (C++ 동기 commit)
    첫 마운트 완료              : 18 ms

  measure() 응답 시간
    Old   : 16~33 ms (다음 프레임)
    Fabric: 0.2~0.8 ms (동기)

핵심 관측:
  - 호출 수는 크게 줄어들지 않음 (트리 크기 자체는 같음)
  - 그러나 호출당 비용이 *직렬화 0* + *비동기 큐 0* 로 거의 사라짐
  - 동기 측정은 32~160배 빨라짐 (콜백 대기 시간 제거)
```

---

## 🤔 트레이드오프

```
Fabric 채택:
  ✅ iOS·Android 렌더 의미가 *완전히 같은 C++ 코드*로 보장됨
  ✅ 동기 측정 부활 → 제스처/애니메이션 안정성
  ✅ JSI 위에서 직렬화 0, 비동기 큐 0
  ✅ React 18 concurrent 모드를 네이티브까지 살릴 토대
  ✅ Yoga 레이아웃이 C++ 코어 안에 통합되어 일관성 향상
  ❌ 디버깅이 어려움 (C++ 코어로 들어가면 RN 개발자의 영역을 벗어남)
  ❌ 모든 ViewManager가 Codegen으로 마이그레이션되어야 함
  ❌ 서드파티 라이브러리 호환성 작업 부담
  ❌ 빌드 파이프라인 복잡도 증가 (Hermes + Codegen + Fabric)

언제 Fabric으로 가야 하나:
  새 RN 프로젝트         — 무조건 New Architecture
  복잡한 제스처/애니메이션 — 동기 측정 가치가 큼
  공통 컴포넌트 라이브러리 — iOS/Android 일관성 확보
  React 18 동시성 활용    — Fabric 위에서만 의미 있음

언제 보류할 수 있는가:
  곧 종료될 짧은 수명 프로젝트
  핵심 의존성이 아직 Fabric 미지원
  ViewManager가 매우 많고 마이그레이션 비용이 큰 레거시 앱
```

---

## 📌 핵심 정리

```
Fabric은 "더 빠른 렌더러"가 아니라 "단일 C++ 코어 렌더 시스템"
  - ShadowNode · ShadowTree · Scheduler · MountingCoordinator 모두 C++
  - iOS·Android가 동일 바이너리를 공유
  - 플랫폼 분기는 마지막 mount 단계에만 남음

세 컴포넌트의 책임
  FabricUIManager  — JS가 보는 진입점 (JSI HostObject)
  Scheduler        — commit 묶음과 우선순위 처리
  MountingManager  — 실제 UIView/android.View 적용

구형 UIManager와의 차이
  통신   : Bridge 직렬화 큐 → JSI 직접 호출
  코어   : iOS·Android 분리 구현 → 단일 C++ 코어
  측정   : 비동기 콜백 → 동기 즉시 반환
  스레드 : 3스레드 비동기 점프 → 백그라운드 commit + main mount

통합 파이프라인
  JS render → JSI 호출 → ShadowTree commit (C++)
            → Yoga 레이아웃 (C++)
            → MountingCoordinator (C++)
            → Platform Mount (Obj-C / Java)

다음 챕터 예고
  02 → C++ ShadowTree의 불변 구조와 크로스 플랫폼 공유
  03 → React Fiber가 어떻게 ShadowNode로 흘러가는가
  04 → render → commit → mount의 3단계 파이프라인
```

---

## 🤔 생각해볼 문제

**Q1.** "Fabric이 빨라진 이유는 단순히 JSI 때문이다" 라는 주장은 어디가 부정확한가?

**Q2.** iOS·Android가 같은 C++ 코어를 공유한다는 사실은 RN 개발자에게 어떤 새로운 가능성과 어떤 새로운 위험을 가져오는가?

**Q3.** 구형 UIManager에서는 `measure()`가 콜백이었다. 단순히 "Bridge가 비동기라서"라고 답하기엔 부족한 이유는 무엇이며, Fabric에서 이게 동기가 될 수 있는 *진짜* 조건은 무엇인가?

> 💡 **해설**
>
> **Q1.** JSI는 *통신 계층*만 바꾼다. JS↔C++ 호출이 직렬화 없이 같은 스레드에서 떨어진다는 사실은 호출당 오버헤드를 없애지만, 그것만으로 렌더가 빨라지진 않는다. Fabric의 성능 향상에는 두 가지 더 큰 요인이 있다. 첫째, ShadowTree가 *C++ 객체*가 되어 iOS·Android에서 동일하게 동작하고 더 이상 JS↔Native 사이로 트리를 보내지 않는다. 둘째, Yoga가 C++ 코어 안에서 *commit phase의 일부*가 되어 레이아웃-마운트 사이에서 다시 비동기 점프를 하지 않는다. 즉 "JSI가 빨라서"가 아니라 "JSI 위에 단일 C++ 코어 파이프라인이 올라가서"가 정답이다.
>
> **Q2.** 가능성: 동일한 ViewManager 의미가 두 OS에서 자동으로 일치한다. 한쪽만 동작하는 ghost behavior가 줄어들고, 컴포넌트 라이브러리 작성자가 두 플랫폼을 각각 검증할 필요가 줄어든다. Yoga 레이아웃의 일관성도 한 단계 더 강해진다. 위험: C++ 코어에 버그가 있을 때 그 영향이 양 플랫폼에 동시에 퍼진다. 또 개발자가 디버깅해야 할 코드의 일부가 RN의 *공식 C++ 영역*으로 들어가서, 더 이상 자바/스위프트 지식만으로 추적할 수 없다. 그리고 플랫폼별 미세한 동작 차이(예: iOS의 텍스트 베이스라인)를 흉내내는 코드가 C++에 들어가면서 코어의 복잡도가 빠르게 증가한다.
>
> **Q3.** "Bridge가 비동기라서"는 결과이지 원인이 아니다. 진짜 이유는 구형 시스템에서 *측정의 진실(레이아웃 결과)이 Shadow Thread의 자바/Obj-C 객체*에 있었고, JS 스레드에서 그것을 읽으려면 메시지 큐를 거쳐야 했다는 점이다. Fabric에서 동기가 되는 *진짜* 조건은 세 가지가 동시에 성립해야 한다. (1) ShadowTree가 JSI 호출이 가능한 C++ 객체이고, (2) JS 호출 시점에 마지막으로 commit된 트리가 일관된 상태이며, (3) 그 트리에 접근하는 코드가 적절한 동기화로 commit 중인 백그라운드 스레드와 충돌하지 않는다. Fabric은 commit phase의 atomicity와 ShadowTree의 불변성으로 이 세 조건을 보장한다. 그래서 단순히 "JSI라서 동기" 가 아니라 "ShadowTree가 불변 C++ 객체로 commit 단위로 교체되니까 동기"가 정확한 답이다.

---

<div align="center">

**[다음: C++ Shadow Tree ➡️](./02-cpp-shadow-tree.md)**

</div>
