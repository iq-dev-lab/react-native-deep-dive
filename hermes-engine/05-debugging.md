# 디버깅 — Chrome DevTools 프로토콜과 sampling profiler

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- Chrome DevTools Protocol(CDP)은 무엇이며 왜 Hermes가 이를 구현했는가?
- 모바일 디바이스(또는 시뮬레이터)의 Hermes를 데스크톱 Chrome DevTools에 어떻게 붙이는가?
- 바이트코드 수준 추적은 일반적 JS 디버깅과 무엇이 다른가?
- "sampling profiler"는 왜 프로덕션에서도 켤 수 있는가? V8 instrumenting profiler와 무엇이 다른가?
- 메모리 프로파일링과 heap snapshot이 Hermes에서 어떻게 작동하는가?

---

## 🔍 왜 이게 존재하는가

### 문제: 모바일 JS 디버깅은 원래 끔찍했다

```
Hermes 이전 RN 디버깅의 현실:

  [방식 1] console.log
    - 가장 기본적이고 가장 많이 쓰임
    - 변수 한두 개 찍는 데도 코드 수정·재빌드
    - 흐름 추적이 불가능

  [방식 2] Chrome 원격 디버그 (구형)
    - JS 코드를 Chrome 안에서 실행 (모바일 디바이스 아님!)
    - 시뮬레이터/디바이스의 RN 코드가 데스크톱 V8에서 실행
    - 결과: "동작은 다르지만 디버그 가능"
    - 모바일 엔진(JSC/Hermes) 버그 재현 불가
    - 실제 성능 측정 불가능

  [방식 3] Safari Inspector (iOS만)
    - 그나마 진짜 디바이스에서 동작
    - macOS + Safari 필요
    - Android 사용자 소외

  [방식 4] Flipper
    - RN 플러그인 환경
    - 네이티브 측 도구 (네트워크, 레이아웃)
    - JS 디버깅은 여전히 제한적
```

```javascript
// 문제 상황: 같은 코드, 다른 엔진
//
// const arr = [];
// for (let i = 0; i < 1000; i++) arr.push({x: i});
// const result = arr.reduce((a, b) => a + b.x, 0);
//
// 데스크톱 Chrome (V8)에서 디버그:
//   ✓ 중단점 동작
//   ✗ 그러나 실제 디바이스에서는 Hermes로 동작 중
//   ✗ 성능, 메모리, 동작 미세 차이가 사라짐
//
// 진짜 필요한 것:
//   "디바이스에서 실행 중인 Hermes에 직접 디버거를 연결"
//
// 해결책:
//   Hermes가 Chrome DevTools Protocol(CDP)을 직접 구현
//   → 데스크톱 Chrome DevTools가 디바이스 Hermes에 붙음
//   → "내 코드가 실제로 도는 환경"을 그대로 디버그
```

---

## 😱 잘못된 이해

### Before: Chrome DevTools는 V8 전용이다

```javascript
// ❌ 잘못된 이해
// "Chrome DevTools는 Chrome(V8) 내부 도구라 다른 엔진에선 못 씀"

// ✅ 실제:
// Chrome DevTools는 두 부분으로 분리됨:
//  [1] DevTools Frontend — 패널 UI (HTML/JS, V8 무관)
//  [2] Debug Protocol (CDP) — JSON-RPC 프로토콜
// 어떤 엔진이든 CDP를 구현하면 DevTools에서 접속 가능.
// Hermes는 CDP 서버를 자체 구현 → DevTools UI를 그대로 사용.
// Node.js도 같은 방식으로 디버깅된다.
```

### Before: profiler는 프로덕션에서 못 쓴다

```javascript
// ❌ 잘못된 이해
// "프로파일러는 오버헤드가 커서 개발 중에만 사용"

// ✅ 실제:
// 두 종류의 profiler가 있다:
//  [1] Instrumenting profiler — 모든 함수 진입/종료에 코드 삽입
//      → 정확하지만 50%+ 오버헤드
//      → 프로덕션 불가
//  [2] Sampling profiler — N ms마다 스택 trace 한 장 찍기
//      → 약간의 부정확, ~1% 오버헤드
//      → 프로덕션에서도 켤 수 있음
// Hermes는 sampling profiler를 제공한다.
// 실제 사용자 디바이스에서 켜놓고 1주일 데이터 모아 분석 가능.
```

### Before: 바이트코드는 디버깅에 방해된다

```javascript
// ❌ 잘못된 이해
// "사전 컴파일된 바이트코드는 원본 소스랑 너무 멀어서 디버깅 어려움"

// ✅ 실제:
// .hbc 안에 소스 위치 정보가 포함되어 있다.
// 각 바이트코드 명령은 (file, line, col)로 매핑됨.
// Hermes 디버거는 이를 이용해:
//  - 원본 .ts/.tsx 파일에 중단점 가능
//  - 스택 트레이스를 원본 라인으로 변환
//  - 소스맵 없이도 디버깅 가능
// 동시에 바이트코드 레벨 추적도 별도로 가능 (저수준 분석).
```

---

## ✨ 올바른 이해와 패턴

### After: CDP — JSON-RPC over WebSocket

```
Chrome DevTools Protocol의 본질:

  ┌──────────────────────────────────┐
  │ Chrome DevTools (Frontend)        │
  │  ───────────                      │
  │  Sources, Console, Performance,   │
  │  Memory, Network 패널              │
  └──────────────────────────────────┘
                    ↕ WebSocket
                    ↕ JSON-RPC
  ┌──────────────────────────────────┐
  │ Hermes CDP Server                 │
  │  Debugger.setBreakpoint           │
  │  Debugger.evaluateOnCallFrame    │
  │  Runtime.evaluate                 │
  │  Profiler.start / stop            │
  │  HeapProfiler.takeSnapshot       │
  │  ...                              │
  └──────────────────────────────────┘
                    │
                    ▼
              Hermes VM 내부 hook

샘플 메시지:
  Frontend → Server:
    {"id":1,"method":"Debugger.setBreakpointByUrl",
     "params":{"lineNumber":42,"url":"app.js"}}
  
  Server → Frontend:
    {"id":1,"result":{"breakpointId":"1:42:0:app.js",
     "locations":[{"scriptId":"5","lineNumber":42}]}}

  Server (이벤트) → Frontend:
    {"method":"Debugger.paused",
     "params":{"callFrames":[...],"reason":"other"}}
```

### After: Metro의 inspector proxy

```
실제 RN 디버깅 연결 흐름:

  ┌─────────────────────┐
  │ 디바이스 / 시뮬레이터 │
  │  Hermes VM           │
  │  CDP Server :포트     │
  └─────────────────────┘
            │
            ▼ WebSocket
  ┌─────────────────────┐
  │ Metro Inspector Proxy│
  │  :8081/inspector     │
  │  (개발 머신)          │
  └─────────────────────┘
            │
            ▼ WebSocket
  ┌─────────────────────┐
  │ Chrome DevTools     │
  │  (또는 React DevTools)│
  └─────────────────────┘

연결 단계:
  1) RN 앱 실행 (개발 모드)
  2) Metro가 8081 포트에 inspector proxy 띄움
  3) Hermes가 자기 CDP 서버를 Metro에 등록
  4) 사용자가 chrome://inspect 또는 React DevTools 열기
  5) Proxy를 통해 디바이스 Hermes에 메시지 전달
```

### After: profiler가 두 가지로 갈라지는 이유

```
Hermes Profiler 두 종류:

  [1] Sampling Profiler (Profiler.start)
      방식: 매 1ms마다 현재 스택 trace 찍기
      오버헤드: ~1%
      정확도: 통계적 — 충분한 샘플로 hot 함수 식별
      용도:
        - 프로덕션 모니터링 (테스트군에 켜놓기)
        - 사용자 디바이스에서 실행 추적
        - "어떤 함수에 시간을 많이 쓰는가" 답하기

  [2] Instrumenting Profiler (Performance.mark/measure)
      방식: 함수 진입/종료마다 코드 삽입
      오버헤드: 30~50%
      정확도: 정확 — 모든 호출 추적
      용도:
        - 개발 중 정밀 측정
        - 특정 함수의 호출 빈도·정확한 시간
        - 마이크로벤치
```

---

## 🔬 내부 동작 원리

### 1. CDP 서버 — Hermes 안의 디버그 hook

```
Hermes 인터프리터의 디버그 hook:

  표준 실행 (디버거 OFF):
    ┌──────────────────┐
    │ fetch opcode      │
    │ dispatch          │
    │ execute           │
    │ next instruction  │
    └──────────────────┘
    한 명령당 ~수십 ns

  디버그 모드 (디버거 ON):
    ┌──────────────────┐
    │ check breakpoint  │ ← 새로 추가
    │ check pause flag  │ ← 새로 추가
    │ fetch opcode      │
    │ dispatch          │
    │ execute           │
    │ next instruction  │
    └──────────────────┘
    한 명령당 ~수십~수백 ns (체크 비용)

중단점 처리:
  setBreakpoint(file=app.js, line=42)
    → 해당 위치의 바이트코드 명령 식별
    → 명령을 OP_DEBUGGER로 교체 (원본 보존)
    → 실행 중 OP_DEBUGGER에 도달하면 pause
    → CDP로 Debugger.paused 이벤트 전송
    → 사용자가 resume할 때까지 대기
    → resume 시 원본 명령 복원하고 실행
```

### 2. Sampling Profiler — 어떻게 가벼운가

```
Sampling Profiler의 동작:

  타이머 (~1ms 간격) → 메인 스레드 인터럽트 → 스택 캡처

  1) 프로파일러 스레드 (별도)
  2) sleep(1ms)
  3) JS 메인 스레드의 호출 스택 캡처 (atomic snapshot)
     - 현재 함수 포인터 + 부모 함수 + ... → 스택 트레이스
  4) 트레이스를 카운터에 +1
  5) 반복

오버헤드 분석:
  1ms마다 한 번:
    - 스택 캡처: ~50μs
    - 메모리 쓰기: ~10μs
    합: 60μs / 1ms = 6%
  
  실제로는 1ms 간격이 정확하지 않고
  스택 캡처는 더 빠를 수 있음 → 실측 ~1%

instrumenting profiler와 비교:
  instrumenting: 1만 함수 호출 = 1만 번 측정 코드 실행
  sampling: 1만 함수 호출이 1ms 안에 끝나면 측정 1번
            → 측정 횟수가 시간 단위
            → 함수 호출 수와 무관한 비용
```

### 3. Heap Snapshot

```
Hermes Heap Snapshot 생성:

  1) GC 한 번 실행 (정리)
  2) Heap 전체 순회
     - 모든 객체 식별
     - 객체 간 참조 그래프 구축
  3) 통계 + 그래프를 JSON으로 직렬화
     {
       "nodes": [...],     // 모든 객체
       "edges": [...],     // 참조 관계
       "strings": [...]    // 문자열 풀
     }
  4) DevTools에 전송 → Memory 패널에서 시각화

크기:
  앱 힙 10MB → snapshot JSON 30~50MB
  → 모바일에서 전송하기에 크지만 가능
  → 압축 옵션도 있음

사용 시나리오:
  - 메모리 누수 추적
  - 특정 객체 유형의 인스턴스 수 확인
  - "왜 이 객체가 살아 있는가" — retainer path 분석
```

### 4. 디버깅 정보의 .hbc 임베드

```
.hbc 파일의 Debug Section (선택적 포함):

  Debug Info Header
    ├─ DebugString[] (파일 이름들)
    └─ DebugInfoHeader[]
        ├─ Function 0
        │   └─ Source Locations
        │       ├─ Offset 0x0042 → file=app.js, line=12, col=4
        │       ├─ Offset 0x0048 → file=app.js, line=13, col=8
        │       └─ ...
        ├─ Function 1
        └─ ...

이 정보로 가능한 것:
  - 바이트코드 offset → 원본 (file, line, col)
  - 원본 line → 어떤 바이트코드 명령들에 매핑
  - 스택 트레이스 → 원본 위치로 변환
  - 중단점 → 적절한 바이트코드 offset

빌드 옵션:
  hermesc -O                       — 최적화, debug info 포함
  hermesc -g                       — 추가 debug info
  hermesc -strip-function-names    — function name 제거 (프로덕션)
```

---

## 💻 실험으로 확인하기

### 실험 1: Chrome DevTools로 Hermes 디버그

```bash
# 1) RN 앱 실행 (Metro)
npx react-native start

# 2) Android 디바이스에 빌드
npx react-native run-android

# 3) 디바이스에서 개발 메뉴 (Shake)
#    "Open DevTools" 또는 새 디버거(Hermes) 선택

# 4) Chrome에서 chrome://inspect 열기
#    → "Discover network targets" 옵션 켜기
#    → localhost:8081 추가
#    → 잠시 후 디바이스 Hermes가 나타남
#    → "inspect" 클릭

# 5) DevTools 열림
#    Sources 패널에서 .ts 파일에 중단점 설정
#    Console에서 변수 검사
#    Performance 탭에서 프로파일링
```

### 실험 2: 프로그램으로 Profiler 시작/중지

```javascript
// 디바이스에서 코드로 직접 프로파일러 켜기
declare const HermesInternal: any;

// Sampling profiler 시작
HermesInternal.enableSamplingProfiler();

// 측정할 작업
for (let i = 0; i < 1000; i++) {
  someExpensiveFunction();
}

// 종료 + 결과 가져오기
const profile = HermesInternal.dumpSampledTraceToFile('/data/local/tmp/profile.cpuprofile');
console.log('profile saved');

// 호스트로 가져오기
// $ adb pull /data/local/tmp/profile.cpuprofile
// Chrome DevTools → Performance → Load profile
```

### 실험 3: Heap snapshot 저장

```javascript
// Hermes에서 heap snapshot 생성
HermesInternal.createHeapSnapshot('/data/local/tmp/snapshot.heapsnapshot');

// adb로 가져와서 Chrome DevTools Memory 패널에서 로드
// $ adb pull /data/local/tmp/snapshot.heapsnapshot
// Chrome DevTools → Memory → Load
//   → Class 별 인스턴스 수
//   → Retainer chain (왜 살아 있는가)
//   → 두 snapshot 비교 (누수 식별)
```

### 실험 4: 바이트코드 추적

```bash
# hermesc로 추적 가능한 .hbc 생성
hermesc -emit-binary -O -g -out app.hbc app.js

# 바이트코드 + debug info 함께 덤프
hermesc -dump-bytecode -O -g app.js
# 출력 예:
# Function<f>(2 params, 8 registers, 0 symbols):
# Offset in file: 0x100
#   0x0042  LoadParam        r0, 1
#           ; line=12, col=4 in app.js: function f(a, b) {
#   0x0046  LoadParam        r1, 2  
#           ; line=12, col=7
#   0x004A  Add              r2, r0, r1
#           ; line=13, col=10 in app.js: return a + b;
#   0x004E  Ret              r2
#           ; line=13, col=4
```

### 실험 5: Performance API 사용

```javascript
// React 컴포넌트의 render 시간 측정
function MyComponent() {
  performance.mark('render-start');
  
  const data = expensiveCalculation();
  
  performance.mark('render-end');
  performance.measure('render', 'render-start', 'render-end');
  
  return <View>...</View>;
}

// 결과 가져오기
const entries = performance.getEntriesByName('render');
entries.forEach(e => {
  console.log(`${e.name}: ${e.duration.toFixed(2)}ms`);
});

// Chrome DevTools Performance 패널에 보임
// 또는 prgrammatic으로 수집해 분석
```

---

## 📊 측정

```
Hermes 디버깅 도구들의 비용

  Console.log (Metro로 전송):
    한 줄당 비용         : 200~500 μs (네트워크 포함)
    영향 (1000 logs/s)   : 200~500 ms (심각)
    프로덕션 OFF 시       : 0
    → 프로덕션에서 절대 켜지 마

  중단점 (개발 시):
    체크 비용 (off)       : ~0 ns
    체크 비용 (on)        : ~30 ns / 명령
    인터프리터 속도 영향   : -15% (모든 중단점 검사)
    한 번 hit 시          : ~수 ms (UI 응답 + 데이터 전송)

  Sampling Profiler:
    오버헤드             : ~1%
    1분 프로파일 데이터    : ~500 KB
    프로덕션 가능?         : YES
    실제 Meta 사례        : 일부 사용자에 켜놓고 분석

  Heap Snapshot:
    생성 시간 (50MB heap) : ~500 ms (앱 일시정지)
    파일 크기             : ~150 MB (전체 그래프)
    프로덕션 가능?         : NO (사용자 경험 영향)

CDP 메시지 latency (개발 시):
  setBreakpoint           : ~5 ms
  evaluateOnCallFrame    : ~3 ms
  takeHeapSnapshot        : ~500 ms

비교 — JSC 디버깅 (Safari Inspector):
  중단점 hit             : 비슷 (~수 ms)
  Profiler              : 정확 instrumenting only (오버헤드 높음)
  Heap snapshot         : 더 큰 파일 (V8 기반 형식)
  연결 가능 OS          : macOS 만
```

---

## 🤔 트레이드오프

```
Hermes 디버깅의 이득:
  ✅ Chrome DevTools UI 그대로 사용 (학습 비용 없음)
  ✅ 실제 디바이스/시뮬레이터에서 디버그 (환경 불일치 0)
  ✅ Sampling profiler는 프로덕션도 가능
  ✅ 바이트코드 수준 + 소스 수준 동시 추적
  ✅ Heap snapshot 표준 형식 (.heapsnapshot)

비용:
  ❌ 중단점 활성화 시 인터프리터 속도 -10~20%
  ❌ instrumenting profiler 오버헤드 큼 (개발 중에만)
  ❌ Heap snapshot 크기 큼 → 모바일에서 전송 부담
  ❌ Metro inspector proxy 거쳐야 함 (직접 연결 불가)
  ❌ Release 빌드는 debug info 빠질 수 있음 → 디버깅 제약

언제 어떤 도구:
  ┌─────────────────────┬─────────────────────────┐
  │ "왜 안 도는가"       │ Sources + 중단점 + Console │
  │ "왜 느린가"           │ Sampling Profiler         │
  │ "왜 메모리 가득 차"   │ Heap Snapshot            │
  │ "프로덕션 추적"        │ Sampling + 로그 집계      │
  │ "바이트코드 분석"      │ hermesc -dump-bytecode   │
  └─────────────────────┴─────────────────────────┘

피해야 할 안티 패턴:
  ❌ 프로덕션 빌드에 console.log 다수 남기기
  ❌ instrumenting profiler를 사용자 디바이스에서 켜기
  ❌ heap snapshot을 사용자에게 트리거하기 (UX 망가짐)
```

---

## 📌 핵심 정리

```
Chrome DevTools Protocol (CDP)
  JSON-RPC over WebSocket 프로토콜
  Hermes가 자체 CDP 서버 구현
  → Chrome DevTools UI를 직접 사용

연결 경로
  Hermes ↔ Metro Inspector Proxy ↔ Chrome DevTools
  Metro가 디바이스와 데스크톱 사이의 메시지 라우터

두 종류의 Profiler
  [1] Instrumenting (개발 중)
        - Performance API (mark/measure)
        - 정확하지만 오버헤드 큼
  [2] Sampling (프로덕션 가능)
        - HermesInternal.enableSamplingProfiler
        - ~1% 오버헤드
        - 1ms 단위 stack 캡처 → hot 함수 통계

Heap Profiling
  HermesInternal.createHeapSnapshot
  표준 .heapsnapshot 형식 (V8 호환)
  Chrome DevTools Memory 패널에서 로드

바이트코드 수준 디버깅
  hermesc -dump-bytecode -g
  Debug info가 .hbc에 임베드 (선택적)
  바이트코드 ↔ 원본 line 양방향 매핑

도구 명령
  npx react-native start              — Metro
  chrome://inspect                    — Chrome 디버거 진입
  hermesc -dump-bytecode app.js      — 디스어셈블
  hermesc -emit-binary -g app.js     — debug info 포함 빌드
  HermesInternal.enableSamplingProfiler  — 코드로 profiler 켜기

요약 한 줄
  "Hermes 디버깅 = 데스크톱 DevTools + 실제 디바이스 엔진 +
                   프로덕션 친화적 sampling profiler"

학습 마무리
  Chapter 1~6를 통해
  RN의 두 세계 경계, Bridge → JSI 전환, Fabric 렌더러,
  TurboModules, Hermes 엔진의 모든 층을 살펴봤다.
  Chapter 7은 실전 — Old vs New Architecture를 같은 화면으로 측정한다.
```

---

## 🤔 생각해볼 문제

**Q1.** Hermes가 CDP를 자체 구현했다고 했다. 그렇다면 Node.js의 디버거(`node --inspect`)와 Hermes 디버거는 동일한 Chrome DevTools에서 거의 같은 경험을 제공해야 한다. 어떤 점에서 동일하고, 어떤 점에서 다를까?

**Q2.** Sampling profiler가 "1%만 오버헤드를 추가한다"고 했다. 그렇다면 왜 default로 항상 켜두지 않고 명시적으로 enable해야 하는가?

**Q3.** Production 환경에서 사용자의 RN 앱이 가끔 일시적 freeze한다는 보고가 들어왔다. 재현이 어렵다. Hermes의 디버깅 도구로 이 문제를 추적하는 전략은?

> 💡 **해설**
>
> **Q1.** 동일한 부분: (1) Sources 패널 — 두 환경 모두 JS 파일을 열고 중단점, step over/in/out, watch가 같은 방식으로 동작. CDP의 Debugger 도메인을 둘 다 구현했기 때문. (2) Console 패널 — Runtime.evaluate가 표준이라 같은 동작. (3) 기본 프로파일링 UI — 두 환경 모두 CPU/Memory 프로파일을 같은 형식으로 보냄. 다른 부분: (1) 엔진 내부 정보 — V8(Node)은 hidden class, IC 상태, deoptimization 같은 V8 특화 정보가 보이지만 Hermes는 인터프리터라 그런 개념이 없음. (2) 성능 특성 — Node에서 빠른 함수가 Hermes에서 느릴 수 있음(JIT 차이). 디버깅 속도 자체도 다르다. (3) 일부 ES 기능 — Hermes가 지원 안 하는 동적 기능은 evaluateOnCallFrame에서 에러. (4) Heap snapshot 형식은 호환되지만 객체 종류가 다름 — Hermes에는 V8의 hidden class 같은 메타 객체가 없음. 결론: UI는 같고, 의미는 엔진에 종속적.
>
> **Q2.** 1%는 평균값이고 특정 상황에서 더 클 수 있다. (1) 매우 짧은 함수가 많을 때 — 1ms마다 캡처해도 함수가 너무 짧으면 통계가 무의미하면서 비용은 그대로. (2) 디스크/메모리 — 1분 데이터가 500KB, 1시간이면 30MB. 항상 켜두면 디스크 채우고 모바일 저장공간 압박. (3) 배터리 — 백그라운드 스레드가 계속 돌면 절전 모드 진입 방해. 1% 추가 CPU 사용은 배터리 수명에 미세하게 영향. (4) 보안·프라이버시 — profile 데이터에는 함수명, 호출 패턴이 있어 민감한 정보 노출 가능. (5) 책임 — "기본 켜짐"이면 사용자가 의식하지 못한 채 데이터가 수집되어 동의 문제. 일반적 정책: A/B 테스트 일부 그룹에만 enable, 또는 사용자가 "버그 리포트 보내기" 누를 때만 enable, 또는 개발자가 원격으로 활성화하는 메커니즘. "1% 비용도 누군가는 부담"이 항상 켜둘 수 없는 이유.
>
> **Q3.** Freeze 추적 전략 단계별: (1) 어떤 freeze인가 분류 — JS 스레드가 멈춘 것? Main 스레드? GC pause? 진단의 첫 단계. Performance API로 frame time을 기록해 어디서 끊기는지 본다. (2) Sampling profiler를 일부 사용자에 활성화 — Production 빌드에서 1% 정도 사용자에게 sampling profiler를 enable. CodePush나 feature flag로 제어. (3) 로그 집계로 패턴 찾기 — `HermesInternal.getInstrumentedStats()`를 주기적으로 측정해 GC 빈도, 힙 크기 추적. freeze 직전의 패턴을 찾는다. 큰 GC 직후 freeze가 잦다면 GC가 원인. (4) Heap snapshot 자동 캡처 — freeze 감지 시(예: 메인 스레드 100ms+ 무응답) snapshot 자동 캡처해 서버 전송. 단 사용자 동의와 데이터 마스킹 필수. (5) 바이트코드 분석 — profile에서 hot 함수 식별 후 `hermesc -dump-bytecode`로 그 함수가 실제 어떻게 실행되는지 확인. 의외로 단순한 함수가 큰 객체 할당을 트리거하는 경우가 있다. (6) 재현 환경 구축 — 통계로 좁힌 시나리오를 개발자 디바이스에서 재현하고 Chrome DevTools로 단계별 추적. 핵심: production은 sampling으로 패턴을 찾고, 개발에서는 정밀 도구로 root cause를 잡는 두 단계 접근.

---

<div align="center">

**[⬅️ 이전: 메모리와 GC](./04-memory-and-gc.md)** | **[홈으로 🏠](../README.md)**

</div>
