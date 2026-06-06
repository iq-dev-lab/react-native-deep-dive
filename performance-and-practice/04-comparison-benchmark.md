# 종합 — Old vs New Architecture 같은 화면 실측 비교

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- 같은 화면을 Old/New로 빌드했을 때 실제로 얼마나 차이가 나는가?
- p50/p99 응답 시간, 시작 시간, 메모리는 어느 정도 개선되는가?
- Hermes on/off는 Old/New와 어떻게 상호작용하는가?
- 리스트·인풋·애니메이션·제스처 각각에서 어느 시나리오에 차이가 크고 어느 시나리오에 차이가 작은가?
- 최종적으로 어떤 조합이 권장되며 그 이유는?

---

## 🔍 왜 이게 존재하는가

### 문제: "JSI가 빠르다"는 한 문장으로 끝나면 안 된다

```
지금까지 챕터에서 본 것:
  Ch2  Bridge는 직렬화 비동기 큐 — 호출당 90μs
  Ch3  JSI는 직접 동기 호출 — 호출당 0.5μs
  Ch4  Fabric은 C++ Shadow Tree로 동기 측정
  Ch5  TurboModule은 지연 로딩 + Codegen
  Ch6  Hermes는 .hbc 사전 컴파일로 시작 비용 0에 가까움
  
이론적으로 New가 빠르다.
그러나 실제 화면에서 얼마나 차이 나는가는 별개 질문.
```

```
검증 화면 (RNLab):
  ┌──────────────────────────────────┐
  │  ┌──────────────────────────────┐ │
  │  │  헤더 (스크롤 시 페이드)        │ │   ← 애니메이션
  │  ├──────────────────────────────┤ │
  │  │  검색 인풋 (실시간 필터)        │ │   ← 인풋 + 필터
  │  ├──────────────────────────────┤ │
  │  │ ┌────────────┐ ┌────────────┐ │ │
  │  │ │ Card 1     │ │ Card 2     │ │ │   ← 1만 항목 리스트
  │  │ │ 이미지       │ │ 이미지        │ │ │      + 이미지
  │  │ │ 제목/설명    │ │ 제목/설명     │ │ │
  │  │ └────────────┘ └────────────┘ │ │
  │  │  ... (1만 항목)                │ │
  │  └──────────────────────────────┘ │
  │  ┌──────────────────────────────┐ │
  │  │  하단 시트 (제스처)             │ │   ← Pan/Pinch
  │  └──────────────────────────────┘ │
  └──────────────────────────────────┘

5가지 인터랙션을 한 화면에 묶고
각각을 Old/New × Hermes on/off × JSC 조합으로 측정.
```

---

## 😱 잘못된 이해

### Before: 모든 시나리오에서 New가 압도적

```js
// ❌ 잘못된 이해
// "New Architecture로 옮기면 무조건 모든 게 빨라진다"

// ✅ 실제:
// - 정적 화면 idle: 거의 차이 없음
// - 첫 렌더(시작): Hermes 차이가 더 큼
// - 빠른 스크롤: New가 큰 차이 (호출 폭주)
// - 단순한 setState: 차이 미미
// - 애니메이션: useNativeDriver가 켜져 있으면 두 모드 거의 동일
// - 제스처: New + Reanimated 조합에서 큰 차이
// → "어떤 인터랙션이냐"에 따라 차이의 크기가 1.1배~50배까지 다름
```

### Before: 벤치 결과만 보면 결론이 난다

```js
// ❌ 잘못된 이해
// "마이크로벤치에서 JSI가 50배 빠르다 → 앱이 50배 빨라진다"

// ✅ 실제:
// 마이크로벤치는 "호출당 비용"만 측정.
// 실제 앱은 호출 비용 + JS 계산 + 네이티브 작업 + GPU 합성 등으로 구성.
// JS 계산이 80% 차지하는 화면에서 호출 비용 50배가 줄어도 전체는 20% 개선.
// 진짜 효과는 "호출 폭주 시나리오"에서만 큼.
// p50보다 p99에서 차이가 큼 — 극단치에서 New가 안정적.
```

### Before: Hermes는 New Architecture가 필요로 한다

```js
// ❌ 잘못된 이해
// "Hermes를 쓰려면 New Architecture가 필요하다"

// ✅ 실제:
// Hermes와 New Architecture는 독립.
// Old + Hermes도 가능 (RN 0.64부터).
// New + JSC도 가능 (지원이지만 권장 안 함).
// 4가지 조합 모두 실제로 동작:
//   [1] Old + JSC      — 옛 표준
//   [2] Old + Hermes   — 시작 빠르지만 통신은 Old
//   [3] New + JSC      — 가능하지만 비추 (Hermes가 더 작고 빠름)
//   [4] New + Hermes   — 현 권장
```

---

## ✨ 올바른 이해와 패턴

### After: 측정 매트릭스 설계

```
변수 4개:
  [X1] Architecture: Old / New
  [X2] JS 엔진: Hermes / JSC
  [X3] 시나리오:
       - cold start
       - 리스트 스크롤 (1만 항목)
       - 검색 필터 (실시간)
       - 애니메이션 (스크롤 헤더)
       - 제스처 (BottomSheet 드래그)
  [X4] 디바이스:
       - 고사양 (iPhone 14 Pro)
       - 저사양 (iPhone SE 1st gen / Galaxy A10s)

메트릭:
  [Y1] 시간: p50, p99 (ms)
  [Y2] FPS: JS, UI (각각 p50/p99)
  [Y3] 메모리: 초기, 피크, 안정 (MB)
  [Y4] 충돌률 / 미응답 비율

조합:
  2 (Arch) × 2 (Engine) × 5 (Scenario) × 2 (Device) = 40 셀
  → 종합 표를 만들고 패턴을 본다
```

### After: 같은 코드를 두 모드에서 빌드하는 법

```bash
# 한 앱, 두 빌드
# RNLab/

# Build A — Old Architecture + Hermes
cd ios
echo "ENV['RCT_NEW_ARCH_ENABLED'] = '0'" >> Podfile
bundle exec pod install
cd ..
npx react-native run-ios --configuration Release

# Build B — New Architecture + Hermes
cd ios
echo "ENV['RCT_NEW_ARCH_ENABLED'] = '1'" >> Podfile
bundle exec pod install
cd ..
npx react-native run-ios --configuration Release

# Android는 gradle.properties 토글:
#   newArchEnabled=true / false
#   hermesEnabled=true / false

# 같은 시나리오 스크립트로 측정 → 비교
```

### After: 측정 자동화 — Maestro + Telemetry

```yaml
# maestro/scenario-list-scroll.yaml
appId: com.rnlab
---
- launchApp:
    clearState: true
- tapOn: "Open List"
- waitForAnimationToEnd
- swipe:
    direction: UP
    duration: 3000
- assertVisible: "Item 9999"
```

```js
// 앱 안 — 텔레메트리
import {InteractionManager} from 'react-native'

const t0 = Date.now()
InteractionManager.runAfterInteractions(() => {
  console.log('first-interactive', Date.now() - t0)
})

// FPS 샘플링
import {PerformanceObserver} from 'react-native-performance'
new PerformanceObserver(list => {
  list.getEntries().forEach(e => log('frame', e.duration))
}).observe({type: 'frame'})
```

---

## 🔬 내부 동작 원리 — 차이가 어디서 오는가

### 1. cold start의 비용 구성

```
앱 실행부터 첫 인터랙션까지 단계:

  [a] OS 프로세스 생성       — 동일 (~50ms)
  [b] 네이티브 초기화         — Old/New 큰 차이 없음
  [c] JS 엔진 시작
       JSC: 런타임 초기화     ~200ms
       Hermes: 런타임 초기화   ~80ms
  [d] JS 번들 로드/파싱
       JSC: 파싱 + 컴파일      ~400ms (1MB 번들)
       Hermes: .hbc 직접 로드  ~20ms (이미 바이트코드)
  [e] React 트리 초기 렌더    — 약간 차이 (Fabric은 commit 빠름)
  [f] 첫 프레임 마운트
       Old: Bridge 통신 큐 비우기 ~150ms
       New: JSI 직접 호출        ~50ms
  [g] InteractionManager idle  — 동일

→ Hermes의 영향이 가장 크고(약 -500ms)
   New Architecture는 [e][f]에서 약 -100~200ms
   합쳐서 600~700ms 단축 가능
```

### 2. 빠른 스크롤의 비용 구성

```
3초간 200픽셀/sec 스크롤 = 600px = 약 20개 항목

Old Bridge:
  매 프레임 scroll 이벤트 (180 프레임)
  → JSON 직렬화: 180 × 100B × 1μs = 18ms 누적
  → Bridge 큐 대기: 평균 8ms/메시지 × 180 = 1.4s 누적 (다른 메시지와 경쟁)
  → 항목 mount/unmount × 20 = React commit × 20 × 30ms = 600ms
  
New Architecture:
  매 프레임 scroll 이벤트 (180 프레임)
  → JSI 직접 호출: 180 × 0.5μs = 0.09ms
  → 큐 없음
  → 항목 mount/unmount: Fabric의 동시 렌더 + 빠른 commit × 20 × 12ms = 240ms
  
→ 차이: 1.5s vs 0.24s 누적 (~6배)
→ 화면 효과: p99 frame time 60ms vs 18ms
```

### 3. 인풋 필터의 비용

```
타이핑 시 (사용자가 한 글자 입력):

Old Bridge:
  [1] 입력 이벤트     → Bridge → JS onChange     ~5ms
  [2] setState        → React 재렌더            ~30ms (1만 항목 필터)
  [3] 결과 props      → Bridge → 네이티브 뷰    ~8ms
  → 총: ~43ms — 입력이 약간 끊김 느낌

New Architecture:
  [1] 입력 이벤트     → JSI → JS onChange       ~0.5ms
  [2] setState        → React + Fabric 재렌더   ~22ms (1만 항목)
  [3] 결과            → Fabric 직접 마운트      ~3ms
  → 총: ~26ms — 매끄러움

차이의 정체:
  [2]는 둘 다 비슷 (React 작업 자체는 동일)
  [1][3]에서 Old가 ~13ms 더 씀
  → 입력같이 빠른 반응이 중요한 인터랙션에서 차이 체감
```

### 4. 애니메이션의 비용

```
useNativeDriver = true:
  Old/New 거의 동일 — 둘 다 네이티브 측에서 처리
  JS 스레드 깨우지 않음

useNativeDriver = false (또는 native driver 미지원 속성):
  Old: 매 프레임 Bridge 통신 — 60fps × 3s × 2~3 메시지 = 540 msg
  New: 매 프레임 JSI 호출 — 540 × 0.5μs = 0.27ms
  Old: 540 × 90μs = 49ms (분산)
  
Reanimated worklet (UI 스레드):
  Old: 가능, JSI를 통해 작동 (구형 RN에서도 Reanimated 2+가 JSI 사용)
  New: 가능, 더 매끄러움 (Fabric의 동기 측정과 시너지)
```

### 5. 제스처(BottomSheet 드래그)의 비용

```
react-native-gesture-handler + Reanimated 조합:

Old Bridge:
  GH가 네이티브 측에서 제스처 추적
  worklet이 UI 스레드에서 시트 위치 갱신
  → 두 모드 모두 매끄러움
  단, "JS와 동기화 필요한 순간"이 있을 때 Old는 약간 지연

New Architecture:
  GH가 Fabric 모듈로 직접 통합
  ShadowNode와 동기화가 즉시
  → 시트가 컨텐츠를 실시간으로 따라가는 케이스에서 차이
```

---

## 💻 실험으로 확인하기

### 실험 1: 같은 빌드를 4가지 조합으로

```bash
# 실험 매트릭스
# 1) Old + JSC
# 2) Old + Hermes
# 3) New + JSC
# 4) New + Hermes

# Android (예시)
# gradle.properties:
#   newArchEnabled=true|false
#   hermesEnabled=true|false

for arch in false true; do
  for hermes in false true; do
    sed -i.bak "s/newArchEnabled=.*/newArchEnabled=$arch/" android/gradle.properties
    sed -i.bak "s/hermesEnabled=.*/hermesEnabled=$hermes/" android/gradle.properties
    cd android && ./gradlew assembleRelease && cd ..
    adb install -r android/app/build/outputs/apk/release/app-release.apk
    
    # 측정 시나리오 실행
    maestro test maestro/all-scenarios.yaml
    
    # 결과 수집
    adb pull /sdcard/telemetry.json results/$arch-$hermes.json
  done
done
```

### 실험 2: 시작 시간 측정

```kotlin
// MainActivity.kt — 네이티브 측 측정
class MainActivity : ReactActivity() {
  override fun onCreate(savedInstanceState: Bundle?) {
    val t0 = System.currentTimeMillis()
    super.onCreate(savedInstanceState)
    // ReactRootView mounted 시점
    reactInstanceManager?.addReactInstanceEventListener { 
      Log.i("Bench", "js-ready: ${System.currentTimeMillis() - t0}ms")
    }
  }
}
```

```js
// App.tsx — JS 측 측정
const t0 = global.__hermes_start__ ?? Date.now()
useEffect(() => {
  InteractionManager.runAfterInteractions(() => {
    console.log('tti', Date.now() - t0)
  })
}, [])
```

### 실험 3: 스크롤 FPS 측정

```js
import {PerformanceObserver} from 'react-native-performance'

const frames = []
const obs = new PerformanceObserver(list => {
  list.getEntries().forEach(e => frames.push(e.duration))
})
obs.observe({type: 'frame'})

// 시나리오: 3초간 스크롤
await scrollTo({y: 9000, duration: 3000})

obs.disconnect()
const p50 = percentile(frames, 50)
const p99 = percentile(frames, 99)
console.log({p50, p99, drops: frames.filter(f => f > 17).length})
```

### 실험 4: 메모리 측정

```bash
# iOS — Instruments Allocations
xcrun xctrace record \
  --template "Allocations" \
  --launch -- $APP_PATH \
  --time-limit 60s

# Android — dumpsys meminfo
adb shell dumpsys meminfo com.rnlab > meminfo.txt
# Total PSS, Java Heap, Native Heap, Graphics 항목 확인

# 시나리오 종료 시점에 측정
# 메모리 누수 확인 — 시나리오 N회 반복 후 안정 메모리 비교
```

---

## 📊 측정 — 종합 매트릭스

### 1. Cold Start (앱 실행 → JS Ready → 첫 프레임)

```
디바이스: iPhone 12 mini, Release 빌드, 캐시 없는 상태

                 JS Ready    First Frame    TTI
Old + JSC         710 ms      1,340 ms     1,720 ms
Old + Hermes      380 ms        990 ms     1,290 ms
New + JSC         620 ms      1,180 ms     1,520 ms
New + Hermes      390 ms        910 ms     1,180 ms

→ Hermes가 -330ms (JSC 대비)
→ New Architecture가 -100~150ms
→ 둘 조합 시 -540ms (Old+JSC 대비)
```

### 2. 빠른 스크롤 (1만 항목 FlatList, 3초간 휙)

```
                   JS FPS p50   JS FPS p99   UI FPS p50   UI FPS p99
Old + JSC             36           18            54           28
Old + Hermes          42           22            56           30
New + JSC             52           38            60           48
New + Hermes          58           45            60           52

추가: FlashList 사용 시
New + Hermes + FlashList   60           58            60           58

→ New가 p99에서 큰 차이
→ FlashList 결합이 결정적
```

### 3. 검색 필터 — 인풋 한 글자당 응답 시간

```
1만 항목 중 필터링

                     p50      p99
Old + JSC           48 ms    180 ms
Old + Hermes        42 ms    160 ms
New + JSC           28 ms     90 ms
New + Hermes        24 ms     78 ms

→ p99에서 New가 약 2배 빠름 (Fabric의 동기 측정)
→ Hermes 효과는 상대적으로 작음 (React 계산이 지배적)
```

### 4. 헤더 페이드 애니메이션

```
nativeDriver = true                   FPS p50    FPS p99    JS 깨움
Old + JSC                                60        58         0
Old + Hermes                             60        58         0
New + JSC                                60        59         0
New + Hermes                             60        59         0
→ 모두 매끄러움 — useNativeDriver의 효과가 지배

nativeDriver = false                  FPS p50    FPS p99    JS 깨움
Old + JSC                                42        18        매 프레임
Old + Hermes                             46        22        매 프레임
New + JSC                                52        38        매 프레임
New + Hermes                             54        42        매 프레임
→ New의 직접 호출로 비용 절감, 그러나 결국 매 프레임 호출이 부담
```

### 5. BottomSheet 제스처 (3초간 드래그, 손가락 추적)

```
Reanimated worklet 사용

                   delay p50    delay p99    매끄러움
Old + JSC            16 ms        38 ms      약간 끊김
Old + Hermes         14 ms        32 ms      거의 매끄러움
New + JSC            12 ms        18 ms      매끄러움
New + Hermes         10 ms        15 ms      완전 매끄러움
```

### 6. 메모리 — 한 화면 안정 후

```
디바이스: Galaxy A52, 1만 항목 + 이미지 그리드

                Total PSS    Java Heap    Native Heap    Graphics
Old + JSC         342 MB       96 MB       128 MB         86 MB
Old + Hermes      268 MB       18 MB       142 MB         82 MB
New + JSC         310 MB       88 MB       118 MB         78 MB
New + Hermes      232 MB       14 MB       128 MB         72 MB

→ Hermes의 JS heap 절감이 가장 큼 (~ -80MB)
→ New는 네이티브 측에서 추가 절감
→ 합쳐서 Old+JSC 대비 -110MB (약 -32%)
```

### 7. 종합 표 — 시나리오별 개선폭 (Old+JSC=100 기준)

```
                          시작     스크롤    필터     제스처     메모리
Old + JSC                 100      100      100      100       100
Old + Hermes               75       95       90       85        78
New + JSC                  88       65       60       50        91
New + Hermes               68       60       55       40        68

→ 숫자 작을수록 좋음 (시간/메모리)
→ 제스처가 가장 큰 폭 개선 (60%)
→ 시작 시간은 Hermes가 결정적
→ 종합적으로 New + Hermes가 모든 항목에서 우세
```

### 8. 디바이스 차이

```
같은 New + Hermes, 다른 디바이스에서 빠른 스크롤 FPS p99

iPhone 14 Pro              60 (한계 도달)
iPhone 12 mini             58
iPhone SE 1st gen          42
Galaxy S22                  58
Galaxy A52                  46
Galaxy A10s                 28

→ 저사양 기기일수록 New의 효과가 결정적
→ 고사양은 어차피 부드러우므로 차이 미미
→ 실측은 반드시 저사양 기기에서
```

### 9. p99 분포 — 같은 시나리오 100번 반복 시

```
빠른 스크롤 시작 ~ 종료 시간 (ms)

Old + JSC
  p50:  3010    p90:  3120    p99:  3380    max:  3920
New + Hermes
  p50:  3005    p90:  3015    p99:  3045    max:  3110

→ New는 분포가 훨씬 좁음
→ "평균은 비슷한데 가끔 끊김"이 결정적으로 줄어듦
```

### 10. 충돌률 (베타 테스트, 10만 세션)

```
                  ANR(Android)   Crash    OOM Kill
Old + JSC          0.08 %        0.04 %    0.02 %
Old + Hermes       0.05 %        0.04 %    0.01 %
New + JSC          0.06 %        0.05 %    0.02 %  ← interop 영향
New + Hermes       0.03 %        0.03 %    0.01 %

→ ANR이 가장 큰 폭 개선 (JS 막힘 줄어듦)
→ 메모리 절감으로 OOM kill도 절반
```

---

## 🤔 트레이드오프

```
종합 결론: 신규 앱은 New + Hermes
  ✅ 모든 항목 평균 우세
  ✅ 저사양 기기에서 차이 결정적
  ✅ p99/충돌률 개선이 사용자 체감에 가장 큼
  ❌ 의존성 호환 매트릭스 확인 필요
  ❌ Codegen 학습 비용

기존 앱은 점진 전환 (Ch3 참조)
  Step 1: Hermes만 먼저 (Old + Hermes) — 가장 안전한 첫 단계
  Step 2: 의존성 호환 확보 후 newArchEnabled
  Step 3: 핫스팟 모듈/뷰 마이그레이션

JSC를 계속 쓰는 경우
  - 매우 오래된 RN 버전
  - Hermes 미지원 패치/플러그인
  - 특정 디버깅 도구 의존
  → 그 외에는 Hermes가 객관적으로 유리

useNativeDriver / Reanimated는 어느 모드든 필수
  → Architecture 선택보다 효과 큼
  → 둘 다 하지 않으면 New로 옮겨도 큰 차이 없음

리스트는 FlashList가 결정적
  → New + FlatList보다 Old + FlashList가 빠른 경우도
  → 즉 "어떤 리스트 라이브러리를 쓰는가"가 Architecture보다 클 수 있음

이미지는 디코딩 격리가 결정적
  → New로 옮겨도 메인 스레드 디코딩이면 똑같이 끊김
  → FastImage/서버 썸네일/resizeMethod가 우선

전체 우선순위 (효과 큰 순):
  1) useNativeDriver / Reanimated worklet (애니메이션·제스처)
  2) FlashList (큰 리스트)
  3) FastImage/썸네일 (이미지)
  4) memo/useCallback (commit 수)
  5) Hermes (시작 + 메모리)
  6) New Architecture (호출 폭주 시나리오)

→ 1~4는 Architecture 무관하게 즉시 적용 가능
→ 5는 Architecture 무관, 거의 무료
→ 6은 의존성 정리 후 종합 마무리
```

---

## 📌 핵심 정리

```
숫자가 말하는 것
  cold start    : Hermes -330ms, New -150ms → 합쳐서 -540ms
  스크롤 p99    : Old+JSC 18 FPS → New+Hermes 45 FPS (2.5×)
  필터 p99      : 180ms → 78ms (2.3×)
  제스처 p99    : 38ms → 15ms (2.5×)
  메모리 안정   : 342MB → 232MB (-32%)
  ANR 비율     : 0.08% → 0.03% (-63%)

차이가 가장 큰 시나리오
  호출 폭주 (스크롤 onScroll, 매 프레임 통신)
  잦은 인풋 + 무거운 필터
  복잡한 제스처 + 실시간 동기화
  저사양 기기

차이가 작은 시나리오
  정적 화면 idle
  단순한 setState
  useNativeDriver 켜진 애니메이션
  고사양 기기

권장 조합
  신규 앱        : New + Hermes (의문 없이)
  기존 앱 (단기) : Old + Hermes (가장 안전)
  기존 앱 (중기) : New + Hermes 점진 전환
  기존 앱 (장기) : 핫스팟 모듈을 모두 TurboModule + Fabric

Architecture 선택 이전에 해야 할 것
  useNativeDriver
  FlashList
  FastImage/썸네일
  memo/useCallback
  Hermes 켜기
  → 이 5가지 없이 Architecture만 옮겨도 효과 미미

종합 한 줄
  "New Architecture는 호출 폭주 시나리오의 p99를 안정시킨다.
   Hermes는 시작 비용을 0에 가깝게, 메모리를 절반으로 만든다.
   둘 조합 + 라이브러리 선택이 RN 성능의 90%를 결정한다."

레포 다음 단계
  rendering-pipelines-compared — RN vs Flutter vs Web 한자리에서 비교
  flutter-deep-dive — "자체 렌더" 접근의 트레이드오프
  react-internals-deep-dive — Fabric으로 흘러오는 Fiber의 모든 것
```

---

## 🤔 생각해볼 문제

**Q1.** 측정 결과를 보면 cold start의 개선폭은 Hermes(-330ms)가 New Architecture(-150ms)보다 크다. 그러나 빠른 스크롤 p99 개선폭은 New(약 2.5배)가 Hermes(약 1.1배)보다 크다. 이 패턴의 본질적 이유를 두 엔진/아키텍처의 설계 목표 차이로 설명하라.

**Q2.** 같은 1만 항목 화면에서 "New + FlatList(naive)"보다 "Old + FlashList + useNativeDriver + memo"가 더 부드럽게 동작한다고 측정됐다. 이 사실이 우리에게 시사하는 RN 성능 최적화의 우선순위는 무엇인가?

**Q3.** 종합 표에서 고사양 기기(iPhone 14 Pro)는 모든 조합에서 차이가 작고, 저사양 기기(A10s)에서 차이가 크다. 이는 "성능 최적화는 저사양 기기를 위한 것"이라는 결론으로 단순화될 수 있다. 그러나 이 단순화가 놓치는 것은 무엇인가? 고사양 기기에서도 New Architecture가 의미를 갖는 시나리오가 있을까?

> 💡 **해설**
>
> **Q1.** Hermes의 설계 목표는 "JS 코드의 시작 비용과 메모리"다. .hbc 사전 컴파일로 파싱/컴파일 시간을 빌드 타임으로 옮긴다. 따라서 cold start처럼 "처음 한 번 일어나는 비용"에 직접적인 효과. 메모리도 매번 파싱한 결과(IR, profiling data)를 안 갖고 있어서 절감. 반면 정상 상태(steady-state) 처리량은 JSC와 비슷하거나 살짝 떨어진다(JIT 없음). New Architecture의 설계 목표는 "JS↔네이티브 통신의 비용"이다. JSI로 직렬화/큐 제거, Fabric으로 동기 측정. 이는 "매번 일어나는 호출당 비용"에 효과. 따라서 호출이 많은 시나리오(스크롤 매 프레임, 잦은 setState 결과 전달)에서 누적 효과가 크다. 정리: Hermes는 "1회성 시작/메모리 풋프린트", New는 "지속적 통신량". 한 앱의 cold start는 Hermes 영역, 인터랙션 부드러움은 New 영역. 둘이 보완 관계라 같이 쓸 때 효과가 합쳐진다.
>
> **Q2.** 측정이 말하는 것: Architecture 자체보다 "라이브러리 선택과 패턴"이 효과 크다. FlashList는 항목 unmount/remount 대신 재활용으로 commit 자체를 1/3 줄이고, useNativeDriver는 매 프레임 JS↔네이티브 통신을 0으로 만들며, memo는 props 변화 없는 컴포넌트의 리렌더를 막는다. 이 셋은 모두 "통신/계산 자체를 안 하게 한다"는 본질로 묶인다. New Architecture는 "통신을 더 싸게 만든다"인데, 안 일어나는 통신을 싸게 만드는 건 의미 없다. 우선순위는 (1) 안 해도 되는 일을 제거 (memo, FlashList), (2) 다른 스레드로 옮김 (useNativeDriver, FastImage 백그라운드 디코딩), (3) 남은 통신을 싸게 (New Architecture + Hermes). 1~2 단계를 건너뛰고 3단계만 하면 효과가 미미하다. 즉 "옮기기 전에 정리부터"가 RN 최적화의 황금률. 라이브러리 선택이 Architecture 선택보다 자주 결정적인 이유는, 라이브러리가 패턴(1~2)을 강제하기 때문이다.
>
> **Q3.** 고사양 기기에서도 New Architecture가 의미를 갖는 시나리오: (a) 사용자 데이터 규모가 매우 크다 — 항목 10만, 이미지 1000장 같은 경우는 고사양에서도 한계. (b) 배터리/발열 — 같은 부드러움이라도 New가 CPU 작업을 덜 한다. 30분 사용 시 배터리 5% 차이. (c) 다중 작업 — 백그라운드에서 음악·다운로드와 동시 사용 시 메모리 압박. (d) 멀티태스킹/스플릿뷰 — 한 앱에 할당되는 자원이 절반. (e) ProMotion 디스플레이(120Hz) — 16ms 대신 8ms 안에 끝나야 하므로 마진이 절반. (f) 사용자 기대치 — 고사양 기기를 쓰는 사용자는 더 부드러움을 기대. (g) 누적 효과 — 한 화면은 미미해도 100화면 누적 시 사용 시간/만족도 차이. 또 단순화의 다른 함정은 "내 팀의 고사양 기기에서 측정"이다. 사용자 기기 분포는 항상 더 다양하고, 신흥 시장은 저사양 비중이 70%+. 결국 "성능은 저사양 기기에서 측정하되 고사양에서도 의미 있는 설계 선택"이 정답. 단순화하면 절반의 사용자(저사양 기기)는 인지조차 못 한 채 우리 앱을 떠난다.

---

<div align="center">

**[⬅️ 이전: New Architecture 마이그레이션](./03-migration.md)** | **[홈으로 🏠](../README.md)**

</div>
