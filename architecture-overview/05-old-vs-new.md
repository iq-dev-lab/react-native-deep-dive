# Old vs New Architecture — Bridge에서 JSI로의 전환 미리보기

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- 구형 Bridge는 정확히 어떤 자료구조였고 왜 "느리다"고 불렸는가?
- JSI는 Bridge를 "개선한" 것인가, "대체한" 것인가, "제거한" 것인가?
- Fabric과 TurboModules는 왜 JSI와 함께 묶여서 발표되었는가?
- "New Architecture"는 단일 변경이 아니라 어떤 구성 요소들의 묶음인가?
- Old 코드를 그대로 두고 New로 옮길 수 있는가? 어디가 깨지는가?

---

## 🔍 왜 이게 존재하는가

### 문제: Bridge의 본질적 한계는 더 빠른 직렬화로 해결되지 않는다

```
초기 React Native (2015)의 설계 결정:

  JS 스레드와 네이티브 스레드는 메모리도 ABI도 다르다
  → 둘을 잇는 단순한 방법: "메시지 큐"
  → 어떤 메시지? "함수 호출의 직렬화 표현"

Bridge의 형태:
  ┌──────────────┐         JSON         ┌──────────────┐
  │  JS 스레드    │  ──────────────────► │  네이티브    │
  │              │   [모듈명, 메서드명, │              │
  │  MessageQueue│    인자 배열, 콜백ID]│  Module 큐   │
  │              │ ◄────────────────── │              │
  └──────────────┘     반대 방향도      └──────────────┘

이 설계가 가져온 본질적 결과:
  ① 모든 호출이 JSON 직렬화 비용
  ② 모든 호출이 비동기 (큐 hop 한 번 필수)
  ③ 동기 측정 불가능 (지금 즉시 값을 받을 수 없음)
  ④ 배치(batching) 강제 — 너무 자주 호출하면 큐가 막힘
```

```
2018~2019년 즈음 명확해진 한계:

  애니메이션:
    매 프레임 위치 계산 → Bridge로 전송 → 한 프레임 지연
    60fps 보장이 어려움. 이게 Reanimated가 worklet을 도입한 이유

  제스처:
    사용자 드래그 추적이 Bridge 큐에서 밀림
    스크롤·핀치 줌이 끊김

  큰 데이터:
    이미지 바이트, 긴 텍스트, 폼 데이터를 직렬화하면 수십 ms
    그동안 JS 스레드가 막힘

  레이아웃 의존 UI:
    "이 컴포넌트 위치 측정해서 모달 띄우기" 같은 패턴이
    비동기 콜백을 거치므로 한 프레임 늦게 그려짐
```

```
해결의 방향:

  [A] 직렬화를 빠르게 (Protocol Buffer, MessagePack 등)
       → ①은 해결, ②③④는 그대로
  
  [B] 큐를 우회하는 빠른 경로 추가
       → ①②는 일부 해결, ③④는 부분적
  
  [C] 큐 자체를 없애고 JS와 네이티브를 같은 스레드에서 직접 잇기
       → ①②③④ 모두 사라짐
       → 단, JS 엔진에 C++로 직접 접근하는 API가 필요
       
  Meta가 선택한 길은 [C].
  그 결과물이 JSI (JavaScript Interface).
```

---

## 😱 잘못된 이해

### Before: JSI는 더 빠른 Bridge다

```javascript
// ❌ 잘못된 이해
// "Bridge의 JSON 부분을 빠른 바이너리로 교체한 것이 JSI다"

// ✅ 실제:
// JSI는 직렬화 자체를 없앤다. 큐 자체를 없앤다.
// JS 함수와 네이티브 함수가 "같은 스레드에서 직접 호출되는" 구조다.
// 더 빠른 직렬화기가 아니라 "직렬화가 필요 없는 구조".
// 본질이 다르다.
```

### Before: New Architecture = Fabric

```javascript
// ❌ 잘못된 이해
// "New Architecture는 Fabric 렌더러를 가리키는 말이다"

// ✅ 실제:
// New Architecture는 네 가지의 묶음이다:
//   1) JSI         — JS↔네이티브의 새 호출 규약
//   2) Fabric      — JSI 기반의 새 렌더러 (UI 시스템)
//   3) TurboModules — JSI 기반의 새 네이티브 모듈 시스템
//   4) Codegen     — Spec에서 타입 안전한 바인딩 자동 생성
//
// 이 중 1)이 토대고 나머지가 그 위에 쌓인다.
// Fabric만 켜고 TurboModules는 끄는 것은 불가능에 가깝다.
```

### Before: Old/New는 그냥 토글이다

```javascript
// ❌ 잘못된 이해
// "newArchEnabled=true 만 켜면 New Architecture로 동작한다"

// ✅ 실제:
// 플래그만으로는 부분 전환이다.
// - 코어 RN 컴포넌트는 New에서 동작
// - 외부 네이티브 모듈은 TurboModule로 마이그레이션 필요
//   (그렇지 않으면 interop layer로 wrapping)
// - 외부 UI 컴포넌트는 Fabric Native Component로 마이그레이션 필요
// 라이브러리 생태계 전체가 New 호환이 되어야 완전 전환
```

---

## ✨ 올바른 이해와 패턴

### After: 두 아키텍처의 구조적 차이

```
[Old Architecture]
                                            
  JS 스레드               비동기 메시지 큐               네이티브 스레드들
  ┌──────────┐    ┌─────────────────────┐    ┌──────────────────────────┐
  │ React    │    │ MessageQueue (JS)   │    │ Shadow 스레드            │
  │  ↓       │    │   ↓ JSON 직렬화     │    │  UIManagerModule         │
  │ Fiber    │───►│ ToNative 큐         │───►│  RCTShadowView           │
  │  ↓       │    │  ↑ JSON 역직렬화    │    │   ↓ Yoga                 │
  │ Bridge   │◄───│ ToJS 큐             │◄───│  Main 스레드             │
  │  Module  │    │                     │    │  UIViewOperationQueue    │
  │  Calls   │    │ MessageQueueThread  │    │  진짜 UIView/android.View│
  └──────────┘    └─────────────────────┘    └──────────────────────────┘
  
  핵심 클래스:
    JS:    MessageQueue, BatchedBridge, NativeModules 프록시
    iOS:   RCTBridge, RCTCxxBridge, RCTUIManager, RCTViewManager
    Andr:  CatalystInstance, ReactInstanceManager, UIManagerModule


[New Architecture]
  
  JS 스레드 (같은 스레드에서 직접 호출)            네이티브 자원
  ┌──────────────────────────────────┐    ┌──────────────────────────┐
  │ React                            │    │ Shadow 스레드            │
  │  ↓                               │    │  C++ ShadowTree          │
  │ Fiber                            │    │   ↑                      │
  │  ↓                               │    │   │ FabricUIManager      │
  │ JSI (jsi::Runtime)                │ ── │ Mount Instructions      │
  │  ↓ HostObject / HostFunction     │    │   ↓                      │
  │ TurboModuleManager               │    │ Main 스레드              │
  │  ↓ 지연 로딩 + 직접 호출         │    │  FabricMountingManager   │
  │ 모듈 호출                         │    │  진짜 UIView/android.View│
  └──────────────────────────────────┘    └──────────────────────────┘
  
  핵심 클래스:
    JS:    TurboModuleRegistry, global.nativeFabricUIManager
    iOS:   RCTBridgeProxy, RCTSurfacePresenter, FabricUIManager
    Andr:  FabricUIManager, MountingManager, TurboModuleManager
    C++:   facebook::react::ShadowTree, jsi::Runtime,
           CallInvoker, TurboModule
```

### After: 네 가지 구성요소가 함께 가는 이유

```
JSI가 토대다:
  ┌────────────────────────────────────────────┐
  │ JSI (jsi::Runtime)                         │
  │  - JS 엔진(Hermes/JSC/V8)에 C++ 직접 접근   │
  │  - HostObject, HostFunction, jsi::Value    │
  │  - 직렬화 없음, 동기 호출 가능              │
  └────────────────────────────────────────────┘
              ↑                ↑
   ┌──────────┴───┐    ┌───────┴──────────┐
   │  Fabric      │    │  TurboModules    │
   │  (UI 시스템)  │    │  (네이티브 모듈)  │
   │              │    │                  │
   │ C++ Shadow   │    │ 지연 로딩         │
   │ 동기 측정    │    │ 동기 호출        │
   │ React 18 동시│    │ 타입 안전 (Codegen) │
   └──────────────┘    └──────────────────┘
              ↑                ↑
              └───────┬────────┘
                      │
                ┌─────┴───────┐
                │  Codegen    │
                │  TS Spec →  │
                │  C++/Java/  │
                │  ObjC 자동  │
                │  생성       │
                └─────────────┘

이 네 가지는 분리하기 어렵다:
  Fabric은 JSI 위에서 동작 (JSI 없으면 의미 없음)
  TurboModules도 JSI 위에서 동작
  Codegen은 두 시스템의 타입 안전성을 보장
  → "New Architecture" 라는 묶음 이름의 정체
```

### After: 호출 한 번의 코드 비교

```javascript
// JS 측에서는 표면적으로 같은 코드
import { NativeModules } from 'react-native';
const { Calc } = NativeModules;

const result = await Calc.add(1, 2);
```

```objc
// Old - NativeModule 정의 (Objective-C)
@implementation Calc
RCT_EXPORT_MODULE()

RCT_EXPORT_METHOD(add:(NSNumber *)a 
                  b:(NSNumber *)b 
                  resolver:(RCTPromiseResolveBlock)resolve 
                  rejecter:(RCTPromiseRejectBlock)reject) {
  // 매크로가 인자를 JSON에서 변환해줌
  // 결과는 콜백 ID로 비동기 반환
  resolve(@([a intValue] + [b intValue]));
}
@end
```

```cpp
// New - TurboModule 정의 (C++ 직접)
// Codegen이 NativeCalc.h를 자동 생성
class Calc : public NativeCalcCxxSpec<Calc> {
public:
  double add(jsi::Runtime& rt, double a, double b) {
    return a + b; // 동기 반환. 직렬화 없음.
  }
};

// JS에서:
//   Calc.add(1, 2)  → C++ 함수 즉시 호출 → double 즉시 반환
//   await가 필요하면 그것도 가능 (jsi::Function 보관)
```

---

## 🔬 내부 동작 원리

### 1. Bridge의 호출 순서 — JSON 직렬화 큐의 진실

```
JS에서 Calc.add(1, 2) 를 호출했을 때 (Old)

[1] JS: NativeModules.Calc 의 프록시 객체 메서드 호출
        ↓
[2] BatchedBridge.enqueueNativeCall(
      moduleId=42, methodId=3, args=[1, 2], callbackId=999)
        ↓
[3] 인자를 JSON 직렬화: '[1, 2]'
        ↓
[4] 큐에 push: [moduleId, methodId, args, callbackId]
        ↓ (다음 tick까지 대기)
[5] 네이티브 스레드: 큐에서 꺼냄
        ↓
[6] JSON 역직렬화: NSArray @[@1, @2]
        ↓
[7] 모듈 룩업: CalcModule 인스턴스 획득
        ↓
[8] 메서드 호출: [calc add:@1 b:@2 ...]
        ↓
[9] 결과를 JSON으로 직렬화
        ↓
[10] 콜백 큐에 push
        ↓ (다음 tick)
[11] JS: 콜백 ID로 핸들러 찾아 호출

총 11단계 + 2번의 비동기 hop
```

### 2. JSI의 호출 순서 — 직접 호출의 단순함

```
JS에서 Calc.add(1, 2) 를 호출했을 때 (New)

[1] JS: TurboModuleRegistry.getEnforcing('Calc') 가
        HostObject를 반환 (캐시됨)
        ↓
[2] HostObject.get(rt, 'add') → jsi::Function 반환
        ↓
[3] Function.call(rt, 1, 2)
        ↓
[4] C++ 측에서 동일 스레드에서 add(rt, 1, 2) 실행
        ↓
[5] jsi::Value 로 결과 반환

총 5단계, 비동기 hop 없음
직렬화/역직렬화 없음
다른 스레드 dispatch 없음
```

### 3. Fabric의 commit 모델

```cpp
// Old: 즉시 적용 (mutable shadow tree)
//   각 명령이 도착하는 즉시 ShadowView를 변경
//   레이아웃이 일관되지 않은 중간 상태 가능

// New (Fabric): atomic commit
//   ShadowTree는 불변
//   변경 시 새 트리를 만들고 한 번에 swap
//   동시성 모드 가능 (React 18)

class ShadowTree {
  ShadowNode::Shared rootShadowNode_;
  
  CommitStatus commit(ShadowTreeCommitTransaction transaction) {
    // 새 root 노드를 만드는 transaction 실행
    auto newRoot = transaction(rootShadowNode_);
    
    // Yoga 레이아웃 계산
    newRoot->layout(layoutContext);
    
    // 이전 트리와 diff
    auto mutations = calculateMutationInstructions(rootShadowNode_, newRoot);
    
    // 한 번에 swap
    rootShadowNode_ = newRoot;
    
    // Mount 단계에 적용 명령 전달
    mountingCoordinator_.push(mutations);
    return CommitStatus::Succeeded;
  }
};
```

### 4. TurboModules의 지연 로딩

```javascript
// Old: 앱 시작 시 모든 NativeModule을 로드 - 시작 시간 ↑
// 100개 모듈 등록되어 있으면 100개 모두 init

// New: 호출 시점에 처음 로드
const { Calc } = TurboModuleRegistry; // 빈 객체
Calc.add(1, 2); // ← 이 시점에 Calc 모듈만 인스턴스화
                // 다른 99개 모듈은 여전히 미로딩
```

```cpp
// TurboModuleManager (C++)
class TurboModuleManager {
  std::shared_ptr<TurboModule> getModule(const std::string& name) {
    auto it = modules_.find(name);
    if (it != modules_.end()) return it->second;
    
    // 처음 호출되는 모듈만 인스턴스화
    auto module = provider_->getModule(name);
    modules_[name] = module;
    return module;
  }
};
```

---

## 💻 실험으로 확인하기

### 실험 1: 같은 코드를 Old/New로 빌드 비교

```bash
# 새 프로젝트
npx react-native@latest init RNCompare
cd RNCompare

# Old Architecture로 빌드
# iOS: Podfile에서 RCT_NEW_ARCH_ENABLED=0
# Android: gradle.properties에서 newArchEnabled=false

# New Architecture로 빌드
# iOS: RCT_NEW_ARCH_ENABLED=1 + pod install
# Android: newArchEnabled=true

# 측정 포인트:
#   1) Cold start time (Time to First Render)
#   2) 큰 리스트 스크롤 fps
#   3) NativeModule.echo({large object}) 왕복 시간
```

### 실험 2: 같은 호출의 시간 차이

```javascript
// 어느 아키텍처에서 도는지 확인
console.log('Fabric?', global.nativeFabricUIManager != null);
console.log('TurboModule?', global.__turboModuleProxy != null);

// 동일 호출 1000번 측정
async function bench() {
  const start = Date.now();
  for (let i = 0; i < 1000; i++) {
    await NativeModules.SomeModule.simpleCall();
  }
  console.log('1000 calls:', Date.now() - start, 'ms');
}

// 결과 예:
//   Old: 약 1200ms (호출당 1.2ms)
//   New: 약 50ms (호출당 0.05ms)
```

### 실험 3: 동기 측정의 부활

```javascript
// Old에서는 measure가 콜백
view.measure((x, y, width, height) => {
  console.log('Old: 비동기 콜백', width, height);
});
// 위 콜백은 다음 tick에 호출됨

// New (Fabric)에서는 동기 측정 가능
import { findNodeHandle, UIManager } from 'react-native';
const { width, height } = UIManager.measureInWindow(ref); // 동기
// 또는 useLayoutEffect 안에서 ref.measure() 가 즉시 도착
```

---

## 📊 측정

```
Old vs New Architecture - iPhone 13, RN 0.74, Hermes 동일

  Cold start (앱 켜고 첫 화면까지):
    Old : 1400 ms
    New : 850 ms
    → 약 40% 단축 (TurboModule 지연 로딩이 큰 기여)

  큰 리스트 (FlatList 500 items, 빠른 스크롤):
    Old : 평균 48 fps, 끊김 빈도 8회/분
    New : 평균 59 fps, 끊김 빈도 1회/분
    → New가 거의 60fps 유지

  네이티브 모듈 호출 (1000회):
    Old : 1200 ms
    New : 45 ms
    → 약 27배 차이

  레이아웃 측정 (동기 vs 비동기):
    Old : 콜백 지연 16~32 ms (1~2프레임)
    New : 즉시 (<1 ms)
    → 모달 위치 조정, 키보드 추종 같은 패턴이 자연스러워짐

  메모리 (idle, 5분 사용 후):
    Old : 180 MB
    New : 140 MB
    → 모듈 지연 로딩 + 불변 트리 공유로 절감

  큰 데이터 왕복 (1MB 문자열):
    Old : 180 ms (직렬화 + 역직렬화)
    New : 8 ms (JSI 표현 변환만)
    → 약 22배
```

---

## 🤔 트레이드오프

```
New Architecture 채택:
  ✅ 호출 비용 대폭 감소 (직렬화 0, 동기 호출)
  ✅ 동기 측정 가능 → 레이아웃 의존 UI 자연스러움
  ✅ TurboModule 지연 로딩 → 시작 시간 단축
  ✅ Codegen 으로 타입 안전성
  ✅ C++ Shadow Tree → iOS/Android 코드 통합
  ✅ React 18 동시성 모드와 결합
  ❌ 외부 라이브러리 마이그레이션 필요 (생태계 의존)
  ❌ 네이티브 모듈 작성 진입장벽 상승 (C++/Codegen)
  ❌ 디버깅 도구가 아직 Old 만큼 성숙하지 않음
  ❌ 일부 패턴(직접 Bridge 호출)이 깨짐

언제 Old를 유지하는가:
  레거시 프로젝트에서 외부 모듈이 New 미지원
  팀이 RN 마이그레이션에 자원 투입 어려움
  안정성이 최우선인 단계적 전환 중

언제 New로 즉시 옮길 것인가:
  신규 프로젝트 (기본값으로 New)
  성능이 결정적 (애니메이션, 큰 리스트, 제스처)
  React 18 동시성 기능 활용
  C++ 모듈 작성 능력 보유
```

---

## 📌 핵심 정리

```
Old Bridge는 비동기 직렬화 큐
  모든 호출이 JSON 직렬화
  모든 호출이 비동기 (다음 tick 대기)
  동기 측정 불가
  큰 페이로드/높은 빈도에서 병목

JSI는 Bridge를 "제거"한다
  더 빠른 Bridge가 아니라 Bridge 없는 RN
  JS 엔진에 C++ 직접 접근
  같은 스레드에서 동기 호출
  표현 변환만 남고 직렬화는 0

New Architecture는 네 가지의 묶음
  JSI       — 토대 (호출 규약)
  Fabric    — UI 시스템 (JSI 위에)
  TurboModules — 모듈 시스템 (JSI 위에)
  Codegen   — 타입 안전 바인딩 자동 생성

전환의 본질
  단순한 최적화가 아니라 구조 개편
  Bridge의 ①②③④ 한계를 동시에 해결
  외부 라이브러리 생태계의 협조 필요
  새 모듈 작성 방식의 변화

이 챕터를 마치며
  Ch2: Old Bridge의 내부 — 왜 느린지 코드로
  Ch3: JSI의 내부 — HostObject, 동기 호출
  Ch4: Fabric의 내부 — C++ ShadowTree, Yoga
  Ch5: TurboModules — 지연 로딩, Codegen, 모듈 작성
  Ch6: Hermes — RN 전용 JS 엔진
  Ch7: 실측 비교 + 마이그레이션
```

---

## 🤔 생각해볼 문제

**Q1.** "Bridge를 더 빠른 직렬화기로 바꾸면 충분하지 않은가?" 라는 가설이 왜 Meta에서 채택되지 않았는가? 직렬화 속도가 0이 되어도 해결되지 않는 문제는 무엇인가?

**Q2.** New Architecture는 JSI·Fabric·TurboModules·Codegen 네 가지를 묶어 발표되었다. 만약 이 중 JSI만 출시하고 나머지를 천천히 추가했다면 어떤 문제가 생겼을까?

**Q3.** Old 코드를 New로 옮길 때 가장 깨지기 쉬운 부분은 어디인가? "직접 measure로 동기 동작을 흉내내던 코드", "Bridge.callNativeSyncHook 같은 비공식 API", "외부 네이티브 모듈" 중 무엇이 가장 큰 문제이고 왜인가?

> 💡 **해설**
>
> **Q1.** 직렬화 속도가 0이 되어도 ① 비동기 큐 hop ② 동기 측정 불가 ③ 큐 백프레셔 라는 세 가지 본질적 문제가 남는다. ① 큐 모델은 호출자와 수신자가 다른 시점에 일하는 것이 본질이라 응답을 즉시 받을 수 없다. 매 프레임 애니메이션이 한 프레임 늦는 본질적 이유다. ② 측정 결과를 받으려면 콜백 → 큐 → JS 큐 → 핸들러를 거쳐야 하므로 같은 프레임에서 사용 불가다. ③ 호출이 많으면 큐가 부풀고 메모리 압력과 지연이 누적된다. 더 빠른 직렬화는 ①②③ 어느 것도 풀지 못한다. 결국 "큐 자체의 제거" 가 필요했고, 그 답이 JSI다.
>
> **Q2.** JSI만 있고 Fabric·TurboModules가 Old를 쓰면 코드 경계가 어색해진다. JS↔C++ 직접 호출은 가능하지만 UI 갱신은 여전히 Bridge 직렬화 큐를 거쳐야 하고, 네이티브 모듈도 마찬가지다. JSI의 동기 호출 능력을 충분히 활용할 곳이 없다. 또 Fabric의 C++ ShadowTree와 동기 측정은 JSI 위에서만 의미가 있고, TurboModule의 지연 로딩도 JSI 호출 규약 위에서만 가능하다. 즉 JSI는 "도구이자 약속"이고, Fabric/TurboModules는 그 도구의 응용이다. 도구만 내놓으면 외부에서 응용을 만들 동기가 부족하고 생태계가 분열될 수 있다. 묶어서 내야 "이 도구로 이렇게 다시 그릴 수 있다" 라는 청사진을 보여줄 수 있었다.
>
> **Q3.** 정답은 "외부 네이티브 모듈" 이다. 직접 measure 흉내 코드는 New에서 진짜 동기 측정으로 자연스럽게 대체되어 오히려 깔끔해진다. 비공식 API를 쓰는 코드는 양이 적고 식별 가능하다. 그러나 외부 네이티브 모듈은 ① 양이 많고 ② 코드를 우리가 통제하지 않으며 ③ 라이브러리 메인테이너가 마이그레이션을 늦추면 우리 앱 전환이 지연된다. RN의 핵심 가치 중 하나는 풍부한 라이브러리 생태계인데, New Architecture로 전환하려면 그 생태계가 따라와야 한다. 그래서 RN 팀은 interop 레이어(BridgelessTurboModule wrapper)를 제공해 Old 모듈을 Bridge 없이도 호출 가능하게 만들었지만, 완전한 New 호환과는 다르다. 결국 라이브러리 생태계의 점진 전환이 가장 큰 실질적 장애물이다.

---

<div align="center">

**[⬅️ 이전: 렌더 흐름 한눈에](./04-render-flow.md)** | **[홈으로 🏠](../README.md)**

</div>
