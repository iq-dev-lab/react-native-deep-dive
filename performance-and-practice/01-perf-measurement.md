# 성능 측정 — Flipper·React DevTools·Systrace·Instruments를 경계별로

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- "RN 앱이 느리다"를 측정하려면 정확히 어느 경계를 봐야 하는가?
- Flipper·React DevTools·Systrace·Instruments는 각각 어느 스레드/계층을 보여주는가?
- JS 스레드의 60 FPS 유지 여부와 UI 스레드의 60 FPS 유지 여부를 어떻게 분리해서 측정하는가?
- Bridge/JSI 큐 깊이를 어떻게 들여다보는가?
- 메모리 측정은 JS heap, 네이티브 heap, 그래픽 메모리를 어떻게 구분하는가?

---

## 🔍 왜 이게 존재하는가

### 문제: "느리다"는 어디서 오는가

```
화면이 끊긴다 — 가능한 원인:
  [A] JS 스레드가 막혔다 (긴 setState, 무거운 reducer, JSON 파싱)
  [B] UI 스레드가 막혔다 (큰 비트맵 디코딩, 메인 스레드 측 레이아웃)
  [C] Bridge 큐에 메시지가 쌓였다 (구형 아키텍처)
  [D] JSI/TurboModule 호출이 동기지만 본문이 느리다
  [E] 네이티브 모듈에서 동기 락 대기
  [F] GC 일시정지 (Hermes는 짧고 V8/JSC는 길 수 있음)
  [G] GPU 합성 단계가 느리다 (오버드로우, 큰 텍스처)

같은 "60 FPS 못 미친다"가 이 모든 곳에서 나온다.
원인을 모르면 개선도 추측이다.
```

```
도구별 시야:
  Flipper            — JS+Bridge 메시지 + 네트워크 + 레이아웃 가시화
  React DevTools     — React 컴포넌트 트리 + Profiler (commit 시간)
  Systrace / perfetto — Android 모든 스레드(JS·UI·RenderThread·Binder)
  Instruments (Time Profiler / Core Animation) — iOS Main 스레드·GPU·메모리
  Hermes Profiler    — JS 함수 단위 sampling profile (.cpuprofile)
  
한 도구가 모든 경계를 보여주지 않는다.
경계별로 다른 도구를 써야 원인이 좁혀진다.
```

---

## 😱 잘못된 이해

### Before: FPS만 보면 된다

```js
// ❌ 잘못된 이해
// "Flipper FPS 모니터가 30 FPS라고 표시한다 → 일단 어디든 최적화하면 된다"

// ✅ 실제:
// Flipper의 FPS는 "JS 스레드 FPS"와 "UI 스레드 FPS" 두 개가 있다.
// 둘이 항상 같이 떨어지지 않는다.
// JS 60, UI 30  → 메인 스레드 측 문제 (큰 이미지·복잡한 뷰 계층)
// JS 30, UI 60  → JS 측 문제 (무거운 setState·잦은 리렌더)
// JS 30, UI 30  → 양쪽 다 (혹은 Bridge 큐 과부하)
// 어느 쪽인지 모르고 useMemo만 추가해도 안 고쳐진다.
```

### Before: console.log로 시간을 잰다

```js
// ❌ 잘못된 이해
console.time('render')
heavyWork()
console.timeEnd('render')
// "이 함수가 200ms 걸린다 → 여기가 병목이다"

// ✅ 실제:
// console은 JSON 직렬화 후 호스트로 전송된다 (Bridge 시절엔 매우 비쌌음).
// 측정 자체가 측정 대상을 느리게 만든다.
// 또 RN의 JS 스레드는 메시지 루프 위에서 돈다.
// 한 함수가 200ms 걸린다는 사실보다, 그 200ms 동안 어떤 마이크로태스크가
// 큐를 막고 어떤 네이티브 콜이 응답을 못 받았는가가 더 중요하다.
// sampling profiler가 함수 단위 분포를 보여줘야 진짜 원인이 보인다.
```

### Before: 시뮬레이터에서 측정한다

```js
// ❌ 잘못된 이해
// "iPhone 시뮬레이터가 빠르니까 시뮬레이터에서 측정한다"

// ✅ 실제:
// 시뮬레이터는 호스트 CPU + Metal 가속을 그대로 쓴다.
// JS 엔진도 호스트 CPU에서 돈다.
// 실기 대비 2~10배 빠른 환경이라 병목이 묻힌다.
// 특히 이미지 디코딩과 GPU 합성은 시뮬레이터에서 거의 0초.
// 실제 측정은 반드시 실기에서, 가급적 저사양 기준(예: iPhone SE 1세대, 저가 Android).
```

---

## ✨ 올바른 이해와 패턴

### After: 경계별로 도구를 매핑한다

```
                  ┌──────────────────────────────────────┐
                  │           RN 앱 실행 모델             │
                  └──────────────────────────────────────┘

JS 스레드 (Hermes/JSC/V8)
  ├ React 렌더 (Fiber)             → React DevTools Profiler
  ├ 이벤트 핸들러                   → Hermes sampling profiler (.cpuprofile)
  ├ JS heap                         → Chrome DevTools Memory (Hermes 디버그)
  └ 마이크로태스크 큐                → Flipper React DevTools / 로그

경계
  ├ Bridge 큐 (Old)                 → Flipper "React Native Logs" + Bridge 패널
  └ JSI 호출 / TurboModule 호출      → Systrace 마커 (native trace)

Shadow / Yoga 스레드
  ├ 레이아웃 측정                    → Fabric: Systrace "FabricUIManager"
  └ 트리 diff                        → perfetto "ReactShadowQueue"

Main(UI) 스레드 (iOS UIKit / Android View)
  ├ 뷰 마운트                        → Instruments Time Profiler / Systrace
  ├ 비트맵 디코딩                    → Instruments Allocations + Systrace "decodeBitmap"
  └ Core Animation 합성              → Instruments Core Animation

RenderThread (Android) / Render Server (iOS)
  ├ GPU 명령 생성                    → perfetto "RenderThread", Instruments GPU
  └ 합성                            → Android GPU Inspector / Instruments

네이티브 모듈 (Kotlin/Swift)
  └ 동기 락, 디스크 I/O              → Systrace 사용자 정의 마커 / os_signpost
```

### After: 60 FPS의 정확한 의미를 분리한다

```
"60 FPS"가 의미하는 것은 두 줄짜리 명제다:
  [1] JS 스레드가 매 vsync(16.7ms)마다 결과를 준비했는가
  [2] UI 스레드가 매 vsync마다 그 결과를 화면에 합성했는가

  ┌─JS─┐   ┌─JS─┐   ┌─JS─┐   ┌─JS─┐         ← 매 16.7ms 안에 끝나야 함
  ──────────────────────────────────────► time

  ┌UI┐    ┌UI┐    ┌UI┐    ┌UI┐               ← UI도 매 16.7ms 안
  ──────────────────────────────────────► time

JS만 늦으면: 인터랙션이 늦지만 기존 화면은 부드럽게 그려진다 (이전 프레임 그대로 합성)
UI만 늦으면: 인터랙션은 즉시 처리되지만 화면이 깜빡인다
둘 다 늦으면: 잭(jank) 발생

Flipper의 두 FPS 게이지를 따로 봐야 하는 이유.
```

### After: 측정은 시나리오와 메트릭을 같이 쓴다

```
시나리오:
  - "리스트 천 개 첫 스크롤"
  - "키보드 띄우면서 인풋 입력"
  - "이미지 그리드 화면 진입"

메트릭:
  - JS FPS (p50/p99)
  - UI FPS (p50/p99)
  - JS 메인 함수 분포 (sampling profile)
  - 메모리 (시작/피크/안정 후)
  - TTI(Time To Interactive) — 화면 진입부터 첫 입력 가능까지

매번 "시나리오 × 메트릭"으로 표를 만들고 비교하면
"느려진다"가 정량적 차이로 바뀐다.
```

---

## 🔬 내부 동작 원리 — 도구가 보는 데이터의 출처

### 1. Flipper

```
Flipper 구조:
  ┌──────────────────┐         WebSocket          ┌──────────────────┐
  │  RN 앱 (Flipper- │ ◄────────────────────► │  Flipper Desktop │
  │  Kit 네이티브)   │                            │  (Electron)      │
  └──────────────────┘                            └──────────────────┘

플러그인이 각자 데이터 소스를 가진다:
  React DevTools     : JS 스레드에서 react-devtools-core가 메시지 전송
  Network            : iOS/Android의 HTTP 인터셉터
  Logs               : LogCat / NSLog 캡처
  React Native       : MessageQueue를 가로채서 JS↔네이티브 메시지 덤프
  Hermes Debugger    : Chrome DevTools 프로토콜
  Layout             : 네이티브 뷰 계층을 직접 읽음

→ Flipper는 "여러 소스를 한 화면에 모아주는 허브"
   각 플러그인이 실제로는 다른 곳에서 데이터를 가져온다
```

### 2. React DevTools Profiler

```
원리:
  React가 commit 단계에서 onPostCommitFiberRoot 훅을 호출한다.
  DevTools가 이 훅을 받아 각 컴포넌트의 actualDuration을 기록.
  Flamegraph는 "이번 commit에서 어떤 노드가 얼마나 걸렸는가"를 보여준다.

주의:
  - "commit이 8ms"라고 나오면 그건 React 작업 시간일 뿐.
    실제 UI에 반영되기까지는 Fabric의 mount까지 더해야 한다.
  - 개발 빌드에서는 React가 더 많이 일한다(propTypes, 경고).
    프로덕션 측정값이 다를 수 있다.
```

### 3. Systrace / perfetto

```
Android 커널의 ftrace + atrace 마커:
  RN은 핵심 지점에 atrace 마커를 박는다.
    "JSCallbacks"      — JS→네이티브 콜
    "createView"       — 뷰 생성
    "FabricUIManager"  — Fabric 작업
    "Bridge"           — 구형 Bridge 처리

수집:
  python systrace.py -o trace.html -t 10 -a com.example.app
  또는 perfetto (최신):
    adb shell perfetto -o /data/misc/perfetto-traces/trace -t 10s sched freq idle am wm gfx view

분석:
  https://ui.perfetto.dev 에서 trace 열기
  각 스레드(JS Thread, mqt_native_modules, UI Thread)의 활동을
  나노초 단위로 본다.
```

### 4. Instruments

```
iOS의 dtrace 기반 측정 도구:
  Time Profiler        — 1ms마다 모든 스레드의 콜스택 샘플링
  Allocations          — 메모리 할당/해제 추적
  Core Animation       — 레이어 합성 시간, FPS, 오프스크린 렌더
  System Trace         — 커널 스케줄링까지 보여줌
  Network              — URLSession 호출 단위

RN 특화:
  Hermes 심볼은 .dSYM 또는 hermes-symbols로 디심볼화 필요.
  하이브리드 콜스택(Native + JS)을 보려면 별도 합성 도구가 필요.
```

### 5. Hermes sampling profiler

```js
// React Native에서 Hermes 프로파일 시작/종료
import {Profiler} from 'react-native'

// 또는 코드 안에서:
HermesInternal?.enableSamplingProfiler?.()
// ... 시나리오 실행
const profile = HermesInternal?.dumpSamplingProfile?.()

// 결과는 .cpuprofile 또는 .json
// hermes-profile-transformer로 Chrome DevTools 포맷으로 변환:
//   npx hermes-profile-transformer profile.json > chrome.json
// Chrome DevTools "Performance" 탭에서 import 후 flamegraph로 분석
```

---

## 💻 실험으로 확인하기

### 실험 1: JS FPS와 UI FPS 분리 측정

```js
// 의도적으로 JS만 막는 컴포넌트
function BlockJS() {
  const [n, setN] = useState(0)
  return (
    <Pressable onPress={() => {
      const start = Date.now()
      while (Date.now() - start < 500) {} // 500ms JS 점유
      setN(n+1)
    }}>
      <Text>Block JS ({n})</Text>
    </Pressable>
  )
}

// 의도적으로 UI만 막는 컴포넌트 (큰 이미지 디코딩)
function BlockUI() {
  const [src, setSrc] = useState(null)
  return (
    <Pressable onPress={() => setSrc({uri: 'https://.../huge-12mp.jpg'})}>
      {src && <Image source={src} style={{width:300,height:300}} />}
      <Text>Block UI</Text>
    </Pressable>
  )
}

// Flipper의 FPS 게이지에서 어느 쪽이 떨어지는지 직접 본다.
```

### 실험 2: React DevTools Profiler로 commit 시간 측정

```js
// Profiler 컴포넌트로 특정 트리만 측정
import {Profiler} from 'react'

<Profiler id="List" onRender={(id, phase, actual, base, start, commit) => {
  console.log({id, phase, actual})
}}>
  <ProductList items={items} />
</Profiler>

// items.length가 100 → 1000 → 10000으로 증가할 때
// actual duration이 어떻게 자라는지 확인
// 예상: 100 → 8ms, 1000 → 90ms, 10000 → 1200ms
```

### 실험 3: Systrace로 Bridge 큐 깊이 보기

```bash
# 구형 아키텍처 앱에서
python systrace.py -o bridge.html -t 5 -a com.example.app

# bridge.html을 Chrome에서 열고
# "mqt_js" 스레드 검색
# 메시지 처리 막대들이 줄지어 있으면 큐 깊이 = 막대 수
# 각 막대 사이 간격이 곧 응답 지연
```

### 실험 4: Hermes 프로파일로 JS 핫스팟 찾기

```js
// App.js
import {NativeModules} from 'react-native'
const {Hermes} = NativeModules // (예시 — 실제 API는 HermesInternal)

export function startProfile() {
  HermesInternal?.enableSamplingProfiler?.()
}
export function stopProfile() {
  const file = '/data/data/com.example.app/files/profile.json'
  HermesInternal?.dumpSamplingProfile?.(file)
  return file
}

// 셸:
//   adb pull /data/data/.../profile.json
//   npx hermes-profile-transformer profile.json > chrome.cpuprofile
//   open in Chrome DevTools → Performance → Load profile
```

---

## 📊 측정

### Flipper FPS 게이지 — 동일 화면, 다른 막는 위치

```
시나리오                     JS FPS(p50/p99)   UI FPS(p50/p99)   체감
─────────────────────────────────────────────────────────────────────
정상 (idle 리스트)            60 / 58          60 / 59           부드러움
JS 500ms 블록                  9 / 2           60 / 30           탭 반응 늦음
UI 큰 이미지 디코딩            60 / 55           7 / 4           스크롤 끊김
양쪽 동시                       8 / 2            6 / 3           멈춤
GC 길게(JSC, 큰 객체 트리)     45 / 12          58 / 50           가끔 끊김
GC 길게(Hermes, 같은 트리)     58 / 50          60 / 56           거의 못 느낌
```

### React DevTools Profiler — FlatList vs FlashList

```
리스트 1만 항목, 한 번 스크롤(반쯤 내림)

                         commit 횟수    평균 commit(ms)    최장 commit(ms)
FlatList (memo 없음)         42              28               118
FlatList (memo + keyExtractor) 38            12               44
FlashList                    12               4               11

→ FlashList는 commit 자체가 적고 짧다 (재활용 큰 폭)
```

### 메모리 (Instruments Allocations, iPhone 12 mini, 실기)

```
화면                              JS heap     Native heap    Graphics
───────────────────────────────────────────────────────────────────
빈 RN 앱 (Hermes)                  6 MB       45 MB          12 MB
빈 RN 앱 (JSC)                    18 MB       42 MB          12 MB
1만 항목 FlatList                  24 MB       62 MB          38 MB
1만 항목 FlashList                 16 MB       55 MB          18 MB
이미지 그리드 (200장 12MP)        18 MB       42 MB         320 MB
이미지 그리드 + react-native-fast-image 320 MB → 캐시 적정
```

### Systrace로 본 큐 깊이 — Old vs New

```
시나리오: 빠른 스크롤 3초

Old Bridge:
  JS→Native 메시지: 1,820개 (스크롤 이벤트 + setState 결과)
  Bridge 큐 평균 깊이: 8.4
  Bridge 큐 최대 깊이: 47
  메시지당 평균 지연: 12 ms

New Architecture (JSI + Fabric):
  JS→Native 호출: 1,840개 (거의 동일)
  큐 없음 — 직접 동기 호출
  호출당 평균: 0.18 ms (직렬화 제거, 큐 대기 없음)
```

### 시작 시간 (cold start, iPhone 12 mini)

```
빌드                                Time-to-JS-runtime   Time-to-first-frame
────────────────────────────────────────────────────────────────────────────
JSC (Old Arch)                        780 ms              1,420 ms
Hermes (Old Arch)                     410 ms              1,050 ms
Hermes (New Arch + Fabric)            420 ms                920 ms
Hermes + 큰 .hbc 번들 (5MB)           480 ms              1,080 ms
```

---

## 🤔 트레이드오프

```
Flipper
  ✅ 한 화면에 여러 플러그인, 데스크탑 GUI
  ✅ React DevTools, 네트워크, 레이아웃이 통합
  ❌ Flipper 자체가 메모리/CPU를 잡아먹어 측정값을 왜곡 가능
  ❌ React Native 0.74+에서 Flipper 통합이 deprecated (호스트 측 도구 권장)

React DevTools
  ✅ React 트리/렌더 시간을 정확히
  ❌ 네이티브 측은 못 봄
  ❌ commit 외의 시간(이벤트 대기, layout)은 안 보임

Systrace / perfetto
  ✅ 모든 스레드를 나노초 단위로
  ✅ 무료, 오버헤드 적음
  ❌ Android 전용 (iOS는 Instruments)
  ❌ 학습 곡선 가파름, JS 측 의미는 별도 마커로 박아야 보임

Instruments
  ✅ iOS 네이티브 측 최강
  ✅ Allocations로 메모리 정밀 추적
  ❌ JS 콜스택 디심볼화 필요
  ❌ macOS 전용

Hermes Sampling Profiler
  ✅ 프로덕션 빌드에서도 켤 수 있음
  ✅ 함수 단위 분포가 정확
  ❌ JS 측만 보임 (네이티브와 합성하려면 직접 매칭)
  ❌ sampling이라 짧은 burst는 놓칠 수 있음

언제 어떤 도구:
  React 컴포넌트가 느릴 때           → React DevTools Profiler
  JS 함수 단위 핫스팟                → Hermes Sampling Profiler
  네이티브 측까지 보고 싶다          → Systrace (Android) / Instruments (iOS)
  Bridge 큐 의심                    → Flipper React Native 플러그인
  메모리 누수                       → Instruments Allocations / Hermes heap dump
  시작 시간                         → 네이티브 cold start 측정 + TTI 마커
```

---

## 📌 핵심 정리

```
"느리다"는 경계마다 다르다
  JS 스레드  : React 렌더, JS 계산, 이벤트 핸들러
  Shadow     : Yoga 레이아웃, diff
  UI(Main)   : 뷰 마운트, 비트맵 디코딩
  RenderThread/GPU: 합성, 텍스처
  네이티브 모듈: 동기 락, 디스크 I/O

도구 매핑
  Flipper        : 통합 허브 (JS 측 + Bridge 메시지 + 네트워크)
  React DevTools : React commit 시간
  Hermes Profiler: JS 함수 단위 sampling
  Systrace/perfetto: Android 모든 스레드
  Instruments    : iOS Main 스레드 + 메모리 + GPU

60 FPS는 두 줄
  JS FPS와 UI FPS는 따로 떨어진다
  어느 쪽이 떨어졌는지 알아야 고친다

측정의 원칙
  시뮬레이터 대신 실기 (가급적 저사양)
  console.time 대신 sampling profiler
  체감 대신 p50/p99 분포

다음 챕터 예고
  02 → 흔한 병목 — 통신 폭주·큰 리스트·이미지 디코딩
  03 → New Architecture 마이그레이션과 interop
  04 → Old vs New 같은 화면 실측 비교
```

---

## 🤔 생각해볼 문제

**Q1.** Flipper에서 "JS FPS는 60인데 UI FPS가 25"로 나온다. 가능한 원인을 3가지 들고 각각을 어떤 도구로 좁힐 수 있는가?

**Q2.** 프로덕션 빌드에서 사용자가 "어떤 화면에서만 느리다"고 신고했다. 개발 빌드에서는 재현되지 않는다. 어떻게 측정 파이프라인을 짤 것인가?

**Q3.** Systrace에서 "mqt_js" 스레드의 큐 처리 막대 사이에 500ms 간격이 보인다. 이게 의미하는 것은 무엇이며 어떤 코드 패턴을 의심해야 하는가?

> 💡 **해설**
>
> **Q1.** UI 스레드만 막힌다는 것은 네이티브 메인 스레드가 JS 결과를 기다리는 게 아니라 자체적으로 일을 많이 한다는 신호다. 가능한 원인은 (a) 이미지 디코딩 — 큰 비트맵을 메인 스레드에서 풀면 한 프레임을 통째로 잡아먹는다. Instruments Time Profiler로 메인 스레드 콜스택을 보면 `ImageIO`나 `Bitmap.decodeStream`이 보일 것. 회피책은 react-native-fast-image나 `resizeMethod="resize"`로 디코딩을 백그라운드 스레드로 보내는 것. (b) 복잡한 뷰 계층 — 깊은 중첩이나 그림자/투명도가 많으면 Core Animation 합성이 vsync를 놓친다. Instruments Core Animation에서 "Color Offscreen-Rendered Yellow"로 오프스크린 렌더를 확인. (c) 네이티브 모듈의 동기 락 — TurboModule 호출 안에서 디스크 I/O나 mutex 대기가 있으면 호출자(UI 스레드)가 직접 막힌다. Systrace에서 UI 스레드의 sleep 구간을 보고 어느 native 함수에서 대기하는지 확인.
>
> **Q2.** 프로덕션 only 문제는 보통 (a) 데이터 규모 차이(실제 사용자는 항목 1만 개), (b) 네트워크 조건, (c) 디바이스 사양, (d) 메모리 누수로 시간이 지나며 악화되는 경우다. 측정 파이프라인을 (1) 사용자 보고와 자동 텔레메트리를 묶기 — 화면 진입/이탈 시 TTI와 평균 FPS를 sentry/firebase로 전송. (2) Hermes sampling profiler를 프로덕션에 기능 플래그로 켤 수 있게 — 특정 사용자에게만 5초간 켜서 .cpuprofile을 서버로 업로드. (3) 같은 디바이스 모델(예: iPhone SE 2)을 따로 두고 실제 데이터를 dump해서 재현. (4) RAM이 적은 디바이스에서 OS가 메모리 압박 시 GC를 다르게 트리거하므로 메모리 footprint를 함께 본다. 개발 빌드는 react-devtools가 매번 commit을 보내고, hot reload를 위한 추가 비용이 있어 오히려 프로덕션보다 느릴 수도 있다 — 실측은 항상 release 모드에서.
>
> **Q3.** "mqt_js" 처리 간격이 500ms라는 것은 JS 스레드가 메시지 큐를 비우지 못하고 한 작업에 그만큼 시간을 쓰고 있다는 뜻이다. RN의 JS 스레드는 단일 스레드 이벤트 루프 위에서 도므로 한 메시지가 500ms를 잡으면 그 동안 어떤 인터랙션도 처리되지 않는다. 의심할 패턴: (a) 거대한 reducer/selector — Redux나 Zustand store의 셀렉터가 큰 객체 트리를 깊이 비교. (b) 동기 JSON.parse — 큰 응답을 그대로 파싱. 100KB가 50ms, 1MB가 500ms+. (c) 첫 렌더의 무거운 컴포넌트 — Modal 안에 천 개 짜리 트리를 한 번에 마운트. (d) 무한 루프나 await 누락의 폭주. Hermes sampling profiler로 그 500ms 구간을 캡처하면 어떤 함수가 어느 비율로 시간을 썼는지 보인다. 회피는 (a) reselect로 셀렉터 메모화, (b) JSON streaming parser나 별도 워커, (c) `InteractionManager.runAfterInteractions`로 무거운 마운트를 사용자 인터랙션 뒤로 미루기, (d) `requestIdleCallback` 패턴(RN에는 InteractionManager.createInteractionHandle)으로 큰 작업을 청크로 쪼개기.

---

<div align="center">

**[다음: 흔한 병목 ➡️](./02-common-bottlenecks.md)**

</div>
