# New Architecture 마이그레이션 — interop 레이어와 점진 전환

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- 기존 RN 앱을 New Architecture로 전환할 때 정확히 무엇이 바뀌고 무엇이 그대로인가?
- interop 레이어는 어떤 호환을 보장하고 어디서 깨지는가?
- Codegen은 왜 도입해야 하며 기존 모듈은 어떻게 마이그레이션하는가?
- 점진 전환 단계와 각 단계의 검증 항목은 무엇인가?
- 한 번에 전환하면 안 되는 이유는?

---

## 🔍 왜 이게 존재하는가

### 문제: 수년치 RN 앱을 하루에 바꿀 수는 없다

```
실제 상황:
  - 3년차 RN 앱, 의존성 80개
  - 자체 작성 NativeModules 12개 (구형 Bridge 기반)
  - 사용 중인 외부 라이브러리 중 New Architecture 지원 30%
  - 매주 출시 일정

선택지:
  [A] Big Bang — 한 번에 New Architecture로
       → 모든 의존성이 호환되어야 시작
       → 80개 라이브러리 중 50개가 Old Arch 전용 → 막힘
       → 자체 모듈 12개도 동시에 마이그레이션 필요
       → 현실적으로 불가능

  [B] 점진 전환 (interop으로 공존)
       → 새 화면부터 Fabric/TurboModules
       → 구형 모듈은 interop 레이어가 어댑터로 감쌈
       → 의존성을 하나씩 마이그레이션하며 비교 측정
       → 실패 시 롤백 가능

  → RN 0.71부터 interop이 들어오면서 [B]가 표준이 됨
```

```
interop의 역할:
  ┌─────────────────────────────────────┐
  │  New Architecture (JSI 기반)          │
  ├─────────────────────────────────────┤
  │  Fabric 렌더러                       │
  │  TurboModule 시스템                  │
  │                                     │
  │  ┌──────────────────────────────┐  │
  │  │  Interop 레이어              │  │
  │  │  ┌────────────────────────┐ │  │
  │  │  │ 구형 Bridge 어댑터       │ │  │  ← 옛 모듈을 새 시스템처럼
  │  │  │ 구형 View 어댑터        │ │  │     보이게 wrapping
  │  │  └────────────────────────┘ │  │
  │  └──────────────────────────────┘  │
  └─────────────────────────────────────┘
  
  새 코드는 새 API로 작성
  옛 모듈은 어댑터를 통해 호출
  → 한 앱 안에 두 세계 공존
```

---

## 😱 잘못된 이해

### Before: New Architecture를 켜면 다 빠르다

```js
// ❌ 잘못된 이해
// gradle.properties / Podfile에서 newArchEnabled=true
// → "이제 모든 모듈이 JSI로 동작한다"

// ✅ 실제:
// New Architecture를 켜도:
//   - TurboModule로 마이그레이션 안 된 NativeModule은 interop을 통해 호출
//   - interop은 결국 Bridge 메시지 큐를 가짜로 흉내
//   - 자체 모듈만 빠르고 외부 모듈은 그대로 (또는 더 느릴 수도)
// 진짜 이득을 보려면 핵심 hotpath 모듈을 TurboModule로 마이그레이션해야 함.
```

### Before: interop이 있으면 호환은 무한정

```js
// ❌ 잘못된 이해
// "interop 덕분에 옛날 모듈을 영원히 그대로 둬도 된다"

// ✅ 실제:
// interop는 임시 호환 레이어 — 영구 보장 아님.
// RN 메이저 버전마다 interop이 deprecated 되는 항목이 늘어남.
// 0.74에서 interop 경고, 0.76에서 제거 예정인 항목 있음.
// "interop으로 일단 돌아가니까" 미루면 결국 한꺼번에 마이그레이션 부채로 돌아옴.
// 점진 전환의 핵심은 "interop으로 시간을 벌면서 옮긴다"지 "interop에 영원히 의존한다"가 아님.
```

### Before: Codegen은 선택 사항

```js
// ❌ 잘못된 이해
// "Codegen 없이도 TurboModule을 직접 작성하면 되지 않나?"

// ✅ 실제:
// 이론적으로는 가능하지만 사실상 필수.
// Codegen이 하는 일:
//   - TS Spec → C++/Java/Obj-C 인터페이스 자동 생성
//   - JS 측 타입과 네이티브 측 시그니처를 일치시킴 (빌드 타임 검증)
//   - JSI 바인딩 코드 자동 생성
// 안 쓰면:
//   - 타입 불일치가 런타임에 폭발 (잘못된 인자 → segfault 가능)
//   - 매 메서드마다 수동 JSI 바인딩 작성 (수십 줄)
//   - RN 버전업 시 시그니처 변경 따라가기 어려움
// 새 모듈은 Codegen으로, 옛 모듈은 마이그레이션 시 도입.
```

---

## ✨ 올바른 이해와 패턴

### After: 마이그레이션의 5단계

```
Step 0: 사전 점검
  - RN 0.71+ 인지 (interop 도입 버전)
  - 의존성 호환 매트릭스 작성
  - 핫스팟 모듈 식별 (성능 영향 큰 자체 모듈)

Step 1: 플래그 활성화 (개발 환경)
  - newArchEnabled=true
  - 기존 코드 그대로 빌드/실행
  - interop이 옛 모듈을 자동 wrapping
  - 첫 검증: 기능 회귀 여부

Step 2: 핫스팟 모듈 TurboModule 전환
  - 자체 작성 핵심 모듈 1~2개 선택 (예: 인증, 결제, 미디어)
  - TypeScript Spec 작성
  - Codegen 실행 → C++/Java/Obj-C 인터페이스 생성
  - 네이티브 구현을 새 인터페이스로 마이그레이션
  - 단위 테스트 + 성능 비교

Step 3: Fabric View 마이그레이션
  - 자체 작성 View Component 선택
  - ShadowNode/Component descriptor 작성
  - 기존 ViewManager 코드를 Fabric Component Descriptor로 옮김
  - 레이아웃과 props 동작 검증

Step 4: 외부 의존성 업데이트
  - 라이브러리별 New Arch 호환 버전으로 업그레이드
  - 호환 안 되는 라이브러리는:
       (a) Pull Request로 기여
       (b) Fork해서 자체 유지
       (c) 대체 라이브러리 검토
       (d) interop으로 임시 유지

Step 5: 프로덕션 출시 + 정리
  - A/B 또는 점진 출시 (5% → 20% → 100%)
  - 메트릭 모니터링 (FPS, 메모리, 충돌)
  - interop 의존 모듈을 우선순위로 마이그레이션 백로그
```

### After: 호환되는 것과 깨지는 것

```
호환되는 것 (interop으로 자동):
  ✅ Bridge 기반 NativeModules 호출 (성능은 옛날 수준)
  ✅ ViewManager로 등록한 ViewComponent
  ✅ react-native의 표준 컴포넌트 (View, Text, Image, ScrollView)
  ✅ 표준 API (Animated, Linking, AsyncStorage 등 – 단, 모듈마다 확인)
  ✅ Redux, Zustand 등 상태 관리 (JS only이므로 무관)

조심해야 할 것:
  ⚠️ Animated의 useNativeDriver=true는 작동하지만 일부 케이스 다름
  ⚠️ Modal, Portal 동작 미세 차이 (Fabric의 트리 모델 차이)
  ⚠️ onLayout 콜백 타이밍 (Fabric에서 더 빨라짐)
  ⚠️ measureInWindow 같은 동기 측정 API – Fabric에서 정확해지지만 의존 코드 영향

깨지는 것:
  ❌ UIManager.dispatchViewManagerCommand 직접 호출
       → Fabric에서 시그니처 다름, ref 기반으로 마이그레이션
  ❌ 일부 third-party react-native 모듈의 내부 hack (UIManager 직접 접근)
  ❌ console.log를 매 프레임 호출하는 코드 (Fabric에서 더 비싸짐)
  ❌ 일부 setNativeProps 사용 (대신 Reanimated 또는 ref로)
```

### After: Codegen Spec 작성

```ts
// MyModule.ts (Spec 파일)
import {TurboModule, TurboModuleRegistry} from 'react-native'

export interface Spec extends TurboModule {
  // 동기 메서드 — 직접 반환
  add(a: number, b: number): number
  
  // 비동기 메서드 — Promise 반환
  fetchProfile(userId: string): Promise<{name: string; age: number}>
  
  // 콜백 — 일회성 결과
  startListening(callback: (event: {type: string}) => void): void
  
  // 상수 — 모듈 로드 시 1회 노출
  getConstants(): {SDK_VERSION: string; MAX_SIZE: number}
}

export default TurboModuleRegistry.getEnforcing<Spec>('MyModule')

// 빌드 시 Codegen이 생성:
//   - C++: NativeMyModuleSpec.h (JSI 바인딩 베이스)
//   - Android: NativeMyModuleSpec.java
//   - iOS: RCTNativeMyModuleSpecBase.h (Objective-C++)
// 
// 개발자는 위 베이스를 상속/구현하기만 하면 됨
```

---

## 🔬 내부 동작 원리

### 1. interop이 옛 Bridge 모듈을 어떻게 흉내내는가

```
구형 NativeModule 호출 (RN 0.69 기준):
  JS: NativeModules.MyModule.doWork(payload)
       → MessageQueue.callNativeModule
       → Bridge 큐에 메시지 push
       → 네이티브: ModuleHolder → invoke → 결과 큐에 push
       → JS callback 실행

New Architecture + interop:
  JS: NativeModules.MyModule.doWork(payload)
       → TurboModuleRegistry가 "MyModule" 조회
       → TurboModule 등록이 없으면 InteropTurboModule fallback
       → InteropTurboModule이 내부적으로 옛 Bridge MessageQueue로 위임
       → 옛 ModuleHolder → invoke → 결과 → JS

  → JS 측 API는 동일
  → 성능은 옛날 수준 (직렬화 + 비동기 큐 그대로)
  → 단지 "충돌 없이 돌아가는" 호환을 보장
```

### 2. interop의 실제 코드 위치

```
react-native (소스 트리):
  ReactCommon/react/nativemodule/core/platform/cxx/
    ReactCommon::TurboModule       ← 새 인터페이스
  ReactCommon/react/bridging/
    bridging<T>                    ← JSI ↔ 네이티브 타입 변환
  
  iOS:
    React/Modules/RCTBridgeModuleDecorator
    React/Modules/RCTLegacyInteropComponents
  Android:
    ReactAndroid/.../bridgeless/
      BridgelessReactInstance      ← 새 인스턴스
      ReactInstanceProxy           ← 옛 모듈 어댑터
    ReactAndroid/.../interop/
      InteropEventEmitter
      InteropViewManagerDelegate
```

### 3. Fabric의 ViewComponent interop

```
구형 ViewManager:
  ┌─────────────────────────┐
  │ MyButtonManager (Java)   │
  │   - getName(): String   │
  │   - createViewInstance() │
  │   - setColor(view, color)│
  └─────────────────────────┘
       │
       ▼ ViewManagerRegistry
       │
       ▼ UIManager (Bridge)
       │
       ▼ JS: createView('MyButton', {color: 'red'})

Fabric ViewComponent:
  ┌─────────────────────────┐
  │ MyButtonComponentDescriptor (C++) │
  │ MyButtonShadowNode (C++)         │
  │ MyButtonProps (C++)              │
  │ MyButtonViewManager (per platform)│
  └─────────────────────────┘
       │
       ▼ ComponentRegistry
       │
       ▼ Fabric (직접 호출)
       │
       ▼ JS: <MyButton color="red"/>

interop (Fabric에서 구형 ViewManager 사용 시):
  Fabric 트리에 InteropComponentDescriptor 등록
  → 내부적으로 구형 ViewManager를 호출
  → 동작은 같지만 layout/props 흐름이 두 시스템을 오가는 비용
```

### 4. Codegen의 빌드 타임 동작

```
build.gradle (Android):
  apply plugin: "com.facebook.react"
  react {
    codegenDir = file("../node_modules/react-native-codegen")
  }

빌드 흐름:
  1) react-native-codegen이 *.ts Spec 파일 스캔
  2) 각 Spec → 중간 JSON schema
  3) generator-cxx → C++ 헤더 (네이티브 인터페이스)
     generator-java → Java 인터페이스
     generator-obj-c → Obj-C 프로토콜
  4) JSI 바인딩 코드 자동 생성 (호출 변환·타입 검사)
  5) 일반 빌드와 함께 컴파일
  
타입 검사:
  Spec에 number로 정의 → 네이티브에서 String 받으면 컴파일 에러
  Spec에 Promise<T> 정의 → 네이티브에서 동기 반환하면 시그니처 불일치
  → JS↔네이티브 타입 안정성이 빌드 타임에 보장됨
```

---

## 💻 실험으로 확인하기

### 실험 1: newArchEnabled 토글하기

```bash
# iOS
# ios/Podfile
ENV['RCT_NEW_ARCH_ENABLED'] = '1'
cd ios && bundle exec pod install

# Android
# android/gradle.properties
newArchEnabled=true

# 재빌드 후 같은 시나리오로:
#   - 앱 시작 시간
#   - 메모리
#   - 자체 모듈 호출 지연
# 측정해서 표 만들기
```

### 실험 2: 옛 NativeModule을 그대로 newArch에서 호출

```js
// 마이그레이션 전 모듈 (구형 Bridge)
// android/src/main/java/com/myapp/MyModule.java
@ReactModule(name = "MyModule")
public class MyModule extends ReactContextBaseJavaModule {
  @ReactMethod
  public void doWork(String payload, Promise promise) {
    promise.resolve("done: " + payload)
  }
}

// JS에서 사용:
import {NativeModules} from 'react-native'
const result = await NativeModules.MyModule.doWork('hello')
// newArchEnabled=true 상태에서도 동작
// interop이 자동으로 wrapping
```

### 실험 3: 핫스팟 모듈을 TurboModule로 마이그레이션

```ts
// 1) Spec 작성: src/NativeMyModule.ts
import {TurboModule, TurboModuleRegistry} from 'react-native'

export interface Spec extends TurboModule {
  doWork(payload: string): Promise<string>
  doSync(payload: string): string  // 동기 메서드
}

export default TurboModuleRegistry.getEnforcing<Spec>('MyModule')

// 2) Codegen 실행 (빌드 시 자동)
// 3) Android 구현
// android/src/main/java/com/myapp/MyModuleImpl.java
public class MyModuleImpl extends NativeMyModuleSpec {
  @Override public void doWork(String payload, Promise promise) {...}
  @Override public String doSync(String payload) {
    return "sync: " + payload  // 동기 반환 가능
  }
}

// 4) Package에 등록
// 5) 사용:
import MyModule from './src/NativeMyModule'
const r1 = await MyModule.doWork('hi')   // 비동기
const r2 = MyModule.doSync('hi')         // 동기 — Bridge에선 불가능했던 것
```

### 실험 4: 마이그레이션 전후 호출 비용 비교

```js
// 같은 모듈 N회 호출
function bench(N) {
  const start = performance.now()
  for (let i = 0; i < N; i++) {
    NativeModules.MyModule.doSync('payload')
  }
  return performance.now() - start
}

// 결과 예:
//   Bridge (구형 + interop x):     N=10000, 920ms (호출당 92μs)
//   Bridge + interop (옛 모듈):     N=10000, 980ms (호출당 98μs)
//   TurboModule (Codegen):         N=10000,  18ms (호출당 1.8μs)
//   → 50배 차이
```

---

## 📊 측정

### 마이그레이션 단계별 효과 (실 앱, 화면 30개)

```
단계                             앱 시작(cold)  자체모듈 호출  메모리   호환성
─────────────────────────────────────────────────────────────────────────────
Step 0 — Old Architecture          1,420 ms      ~90 μs/call    180 MB   ✅
Step 1 — newArchEnabled (interop만) 1,380 ms     ~95 μs/call    175 MB   ✅
Step 2 — 핵심 5개 → TurboModule    1,340 ms      ~2 μs/call*    168 MB   ✅
Step 3 — 핵심 View → Fabric         1,200 ms      동일           160 MB   ⚠️*
Step 4 — 외부 의존성 업그레이드     1,100 ms      동일           155 MB   ✅
Step 5 — interop 잔존 모듈 정리     1,050 ms      동일           150 MB   ✅

*핵심 모듈만. interop으로 남은 모듈은 옛 비용
⚠️ Step 3에서 Modal/Portal 관련 미세 회귀 발생, 패치 필요
```

### 의존성 호환 매트릭스 (2024년 기준 예시)

```
라이브러리                          New Arch    Codegen   주의사항
─────────────────────────────────────────────────────────────────────
react-native-reanimated 3.x        ✅          ✅        worklet API 변경
react-native-gesture-handler 2.x   ✅          ✅        - 
react-native-screens 3.x           ✅          ✅        nativeFabric 옵션
@react-navigation/native 6.x        ✅           N/A      JS-only
react-native-svg 14.x              ✅           ✅        ViewComponent
react-native-fast-image            ⚠️           ❌        fork/PR 진행 중
react-native-camera (deprecated)   ❌            ❌        → vision-camera로 대체
react-native-firebase 18.x         ✅          ✅        모듈별 다름
react-native-mmkv 2.x              ✅          ✅        JSI 기반 이미 빠름
```

### TurboModule 호출 비용 (M1 Pro, iOS Simulator)

```
호출 패턴                         Bridge     interop    TurboModule
─────────────────────────────────────────────────────────────────
빈 함수 (인자 없음)                 78 μs      85 μs       0.4 μs
String 인자 (1KB)                  92 μs     105 μs       0.6 μs
JSON 인자 (10KB)                  340 μs     390 μs       2.1 μs
배열 인자 (1000개 number)         2,800 μs   3,100 μs     8.5 μs
동기 반환 (10ms 작업)              불가         불가        10.2 ms
콜백 호출 (1000번)                12 ms       14 ms       0.8 ms
```

### Fabric 마이그레이션 효과 (custom View Component, 200개 렌더)

```
패턴                                  렌더(ms)    레이아웃(ms)  마운트(ms)
──────────────────────────────────────────────────────────────────────────
ViewManager (구형)                     45         180            85
ViewManager (Fabric + interop)         48         220            72
ComponentDescriptor (Fabric 네이티브)   42          85            38

→ Fabric 네이티브가 레이아웃에서 가장 큰 이득 (Yoga 동기 측정)
```

### 점진 출시 충돌률 (실 앱 예시, 100만 DAU)

```
출시 단계        New Arch 비율   충돌률 변화    되돌릴 여지
──────────────────────────────────────────────────────────
v3.0 — 5%        5%              +0.02%         A/B 종료
v3.1 — 20%       20%             +0.01%         feature flag
v3.2 — 50%       50%             ±0.00%         feature flag
v3.3 — 100%      100%            -0.05%         hotfix
v3.4 — interop 제거   100%       -0.03%         (코드 정리)

→ 점진 출시로 충돌이 발견되는 시점에서 비율을 줄일 수 있음
```

---

## 🤔 트레이드오프

```
점진 전환 (interop 활용)
  ✅ 한 번에 위험 부담 없음
  ✅ 의존성 호환 매트릭스에 맞춰 진행
  ✅ A/B 출시로 실측 비교 가능
  ❌ interop 레이어 자체의 메모리/CPU 비용
  ❌ 두 시스템 공존으로 디버깅 복잡도 증가
  ❌ 기술 부채 누적 (정리 안 하면 영구화)

빅뱅 전환
  ✅ 빠른 정리, interop 비용 없음
  ✅ 한 가지 시스템만 유지
  ❌ 의존성 모두 호환되어야 시작 가능
  ❌ 회귀 위험 매우 큼
  ❌ 출시 일정과 충돌

Codegen 도입 시점
  ✅ 빠를수록 좋음 — 타입 안전성, 빌드 타임 검증
  ❌ Spec 작성 학습 곡선
  ❌ 기존 NativeModule 마이그레이션 시 일부 시그니처 변경 필요
  → 새 모듈은 처음부터 Codegen, 옛 모듈은 핫스팟부터

Fabric View Component 마이그레이션
  ✅ 동기 측정으로 레이아웃 성능 큰 폭 개선
  ✅ React 18 동시성과 결합
  ❌ ShadowNode/ComponentDescriptor 작성 학습 비용 큼
  ❌ 외부 라이브러리 호환 가장 늦음
  → 기본 View는 표준 제공, 자체 ViewComponent는 마지막 단계

언제 마이그레이션을 시작하나
  ✅ RN 0.71+ 사용 중 (interop 안정화)
  ✅ 의존성 핵심 라이브러리가 호환
  ✅ 자체 모듈에 성능 핫스팟 있음
  ❌ 출시 1개월 전 — 절대 시작하지 말 것
  ❌ 의존성 호환률 30% 미만 — 기다리는 게 나음
```

---

## 📌 핵심 정리

```
점진 전환이 표준
  Big Bang은 의존성 호환 매트릭스 때문에 사실상 불가능
  interop 레이어가 옛 모듈을 wrapping해 한 앱 안에 공존

interop의 정체
  옛 NativeModule → InteropTurboModule로 자동 wrapping
  옛 ViewManager → Fabric의 InteropComponentDescriptor로 등록
  동작은 보장, 성능은 옛날 수준
  → 호환을 위한 임시 다리, 영구 의존 금물

마이그레이션 5단계
  Step 0  사전 점검 (의존성, 핫스팟)
  Step 1  newArchEnabled (interop으로 옛 모듈 그대로)
  Step 2  핫스팟 모듈 → TurboModule + Codegen
  Step 3  핫스팟 View → Fabric ComponentDescriptor
  Step 4  외부 의존성 업그레이드
  Step 5  잔존 interop 정리

Codegen은 사실상 필수
  TS Spec → C++/Java/Obj-C 자동 생성
  타입 안정성을 빌드 타임에 보장
  새 모듈은 처음부터 Codegen으로

호환과 깨지는 것
  ✅ 표준 컴포넌트, Bridge NativeModule (interop)
  ⚠️ Modal/Portal/onLayout 타이밍
  ❌ UIManager 직접 호출, 일부 setNativeProps, 옛 hack

검증 패턴
  같은 시나리오를 Old/New에서 측정 — 회귀 발견
  A/B 점진 출시 — 5% → 20% → 100%
  핫스팟 모듈부터 — 효과 큰 곳 먼저

다음 챕터 예고
  04 → Old vs New 같은 화면을 두 모드로 실측 비교
       리스트·인풋·애니메이션·제스처 + Hermes on/off까지
```

---

## 🤔 생각해볼 문제

**Q1.** 어떤 RN 앱이 의존성 50개 중 30개가 New Architecture 호환이 안 된다. 비호환 라이브러리 중 5개가 핵심이다(예: 결제, 인증). 마이그레이션을 시작해야 하는가, 기다려야 하는가? 의사결정 기준은?

**Q2.** interop으로 wrap된 NativeModule과 직접 TurboModule로 마이그레이션한 모듈의 호출 비용 차이는 50배가 넘는다. 그런데 어떤 모듈은 마이그레이션해도 체감 성능 차이가 없다. 어떤 모듈이 그런가? 마이그레이션 우선순위를 어떻게 정해야 하는가?

**Q3.** Codegen이 빌드 타임에 타입을 검증한다고 했다. 그런데도 런타임에 깨지는 경우가 존재한다. 어떤 시나리오가 가능한가? Spec과 구현이 일치해도 깨질 수 있는가?

> 💡 **해설**
>
> **Q1.** 의사결정 기준은 (a) interop이 그 비호환 라이브러리를 wrapping할 수 있는가, (b) 핵심 라이브러리가 기능 회귀 없이 동작하는가, (c) 마이그레이션 일정 vs 비호환 라이브러리 호환 일정. 만약 핵심 5개가 모두 interop으로 동작한다면 마이그레이션을 시작해도 됨(단, 성능 이득은 그 5개에선 없음). interop으로도 동작 안 한다면(예: UIManager 직접 호출 hack을 쓰는 결제 SDK) 마이그레이션을 미루는 게 맞음. 호환되지 않는 핵심 라이브러리의 PR을 직접 보내는 것도 옵션. 또 fork 비용을 감수할 수 있다면 fork해서 자체 유지. 일반론: 핵심 라이브러리 호환률 70% 이상 + interop으로 나머지 동작 보장이면 시작 가능. 그 미만이면 의존성 maintainer들과 일정 조율부터. 큰 회사라면 임시 fork+패치를 적극 활용, 작은 팀은 메이저 라이브러리들이 호환 안정화될 때까지 기다리는 게 합리적. RN 0.74+ 시점이면 주요 라이브러리들은 대부분 호환되므로 망설일 이유가 적음.
>
> **Q2.** 마이그레이션 효과가 없는 모듈의 특징: (a) 호출 빈도가 낮음(앱 시작 시 1회, 설정 변경 시 1회 등) — 50× 줄어도 절대값이 작음. (b) 본문 작업이 무거워서 호출 오버헤드가 무시되는 경우 — 디스크 I/O 100ms 모듈의 호출 오버헤드 90μs는 0.09%. (c) 비동기 결과만 받는 모듈 — 어차피 await 동안 다른 일 할 수 있음. (d) 한 화면 진입 시에만 사용. 우선순위 정하는 법: 프로덕션에서 "호출 횟수 × 호출당 비용 = 총 시간"을 측정. 예: 결제 인증 모듈 — 호출 1회, 본문 2초, 오버헤드는 무의미. 반대로 데이터베이스 wrapper(MMKV) — 호출 1만 회, 본문 짧음, 오버헤드가 누적되면 매우 큼. 또 hot loop 안에서 호출되는 것(예: 매 프레임 위치 정보 조회) — 오버헤드 누적이 직접 FPS에 영향. 마이그레이션 우선순위: hot loop > 빈도 높은 짧은 호출 > 시작 시 1회 호출 > 백그라운드 1회 호출.
>
> **Q3.** Codegen은 시그니처와 정적 타입을 검증할 뿐, 런타임 의미를 보장하지 않는다. 깨질 수 있는 경우: (a) nullability — Spec에 `string` 으로 선언했는데 네이티브 구현이 특정 조건에서 null/undefined를 반환하는 경우. 컴파일은 통과하지만 JS 측에서 `value.length` 호출 시 에러. (b) 배열 요소 타입 — `Array<number>`로 선언했는데 네이티브에서 mixed type 배열을 반환. 변환 단계에서 일부가 NaN으로 캐스팅. (c) Promise reject — Spec은 resolve 타입만 명시하므로 reject 시 던지는 에러 객체의 모양은 검증 안 됨. (d) 객체 키 누락 — `{name: string, age: number}` Spec인데 네이티브가 age를 빼고 반환. 일부 환경에선 undefined로 통과, 다른 곳에선 에러. (e) 타입은 맞지만 의미가 다른 경우 — number라고 했지만 네이티브가 ms 대신 초 단위 반환. (f) 동시성 가정 — Spec에는 안 보이지만 네이티브가 특정 스레드에서만 호출 가능하다고 가정하고 다른 스레드에서 호출 시 race condition. 회피책은 (1) Spec 작성 시 nullable 명시(`string | null`), (2) 단위 테스트로 의미 계약 검증, (3) 네이티브 측에서 입력 검증 + 명확한 에러 던지기, (4) TS strict 모드 + null check, (5) Codegen이 만든 베이스에 더해 runtime validator(예: Zod) 추가.

---

<div align="center">

**[⬅️ 이전: 흔한 병목](./02-common-bottlenecks.md)** | **[다음: 종합 — Old vs New 실측 ➡️](./04-comparison-benchmark.md)**

</div>
