# Bridge → JSI 비교 — 직렬화 비동기 vs 직접 동기

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- 같은 호출(작은 수 더하기, 큰 배열 전달, 객체 전달)을 Bridge와 JSI로 보내면 정확히 어디가 달라지는가?
- 직렬화 비용·비동기 강제·디스패치 지연을 각각 어떻게 측정하는가?
- "작은 자주 호출"과 "큰 일회 호출"에서 차이가 다른 이유는?
- ArrayBuffer를 JSI로 zero-copy 전달하는 게 어떻게 가능한가?
- 모든 호출을 JSI로 옮기는 게 정답이 아닌 경우는?

---

## 🔍 왜 이게 존재하는가

### 문제: 비용 모델이 달라서 같은 코드가 다르게 작동한다

```javascript
// 동일한 JS 코드 — 두 아키텍처에서 동작은 같아 보임
const result = NativeImageModule.process(largeImageBytes);

// 그러나 실제 비용은:
// Bridge에서:
//   1) largeImageBytes를 JSON 직렬화 (1MB → ~10MB 문자열)
//   2) 큐에 push
//   3) 네이티브 스레드가 pop, 역직렬화 (~10MB → ~1MB 바이트)
//   4) 처리
//   5) 결과를 다시 직렬화 → 큐 → 역직렬화
//   총 비용: 직렬화 ~150ms + 디스패치 ~16ms + 처리 ~50ms

// JSI에서:
//   1) jsi::ArrayBuffer 핸들 전달 (포인터 1개)
//   2) C++에서 직접 접근, 복사 없음
//   3) 처리
//   4) 결과 Value 반환
//   총 비용: 디스패치 ~0.1μs + 처리 ~50ms
```

```
비용 모델 비교 (이론):

  Bridge:
    호출 비용 = 직렬화(payload) + 큐 락 + 비동기 디스패치 + 역직렬화(payload)
              = O(N) + O(1) + O(tick) + O(N)
              ≈ O(N) + O(16ms)

  JSI:
    호출 비용 = vtable 분기 + HostFunction 진입
              ≈ O(1)

  같은 N에서:
    N 큼   → Bridge 비용은 N에 비례, JSI는 일정
    N 작음 → Bridge의 O(tick)이 지배, JSI는 거의 0
    호출 자주 → Bridge는 누적, JSI는 누적 적음
```

이 문서의 목적은 그 차이를 단순히 "X배 빠르다"가 아니라 어디서 얼마나 차이가 나는지로 분해하는 것이다.

---

## 😱 잘못된 이해

### Before: JSI는 항상 X배 빠르다

```
❌ 잘못된 이해
"JSI는 Bridge보다 N배 빠르니까 모든 걸 JSI로 옮기면 좋다"

✅ 실제:
배수는 시나리오에 따라 5배~수백 배까지 다르다.
- 작은 호출 자주: 50~200배 (디스패치 비용이 절대 비용)
- 큰 데이터 한 번: 50~1000배 (직렬화 비용이 절대 비용)
- 무거운 native 작업 한 번: 1.1~2배 (native 처리 시간이 지배)

같은 함수라도 호출 패턴에 따라 차이의 크기가 완전히 다름.
```

### Before: JSI는 비동기를 제거한다

```
❌ 잘못된 이해
"Bridge는 비동기, JSI는 동기 — JSI를 쓰면 모든 게 동기가 된다"

✅ 실제:
JSI는 동기 호출을 "가능하게" 한 것이지 강제하는 게 아니다.
TurboModule도 비동기 메서드를 그대로 지원 (Promise 반환).
중요한 변화: "비동기 강제"가 사라지고 선택의 자유가 생긴 것.
즉 가벼운 측정은 동기, 무거운 I/O는 비동기 — 양쪽 다 가능.
```

### Before: Bridge는 사라졌다

```
❌ 잘못된 이해
"New Architecture에서는 Bridge가 완전히 제거됐다"

✅ 실제:
RN 0.74+의 New Architecture에서도 일부 코드가 Bridge fallback에 의존.
구형 NativeModule (TurboModule이 아닌)은 여전히 Bridge로 호출됨.
RN 팀은 Bridge를 0.75+에서 제거 작업 중 (interop 레이어로 호환 유지).
즉 지금 시점 (2026)에는 "기본 경로는 JSI, fallback은 Bridge" 혼재.
```

---

## ✨ 올바른 이해와 패턴

### After: 정량 비교를 위한 격자

```
호출 빈도 ×  payload 크기 = 4분면

                작은 payload (<1KB)        큰 payload (>100KB)
              ┌─────────────────────────┬─────────────────────────┐
  자주 호출  │ A) 핫 루프 측정          │ B) 스트리밍 (현실 드뭄)  │
  (>100/s)   │  Bridge: 디스패치 누적   │  Bridge: 즉시 OOM/멈춤   │
              │  JSI:    무시 가능       │  JSI:    ArrayBuffer zero │
              ├─────────────────────────┼─────────────────────────┤
  드물게     │ C) 설정 조회             │ D) 이미지/파일 일회 처리 │
  (<10/s)    │  Bridge: 한 번 16ms      │  Bridge: 직렬화 비용 큼  │
              │  JSI:    한 번 0.1μs     │  JSI:    복사 없음        │
              └─────────────────────────┴─────────────────────────┘

A에서 JSI 효과 가장 큼 (디스패치 비용 누적이 사라짐)
B에서 JSI는 ArrayBuffer로 zero-copy 가능 (Bridge는 사실상 불가능)
C는 차이가 절대 시간으로 작지만 UX (16ms tick 지연)에서 크게 다름
D는 직렬화 비용 차이가 명확히 보임
```

### After: ArrayBuffer로 큰 데이터 zero-copy

```cpp
// JSI 측 — ArrayBuffer를 받아 직접 접근
auto processImage = Function::createFromHostFunction(
    rt, PropNameID::forAscii(rt, "processImage"), 1,
    [](Runtime& rt, const Value&, const Value* args, size_t) -> Value {
        auto obj = args[0].asObject(rt);
        auto buf = obj.getArrayBuffer(rt);
        uint8_t* data = buf.data(rt);   // ★ JS 메모리에 직접 포인터
        size_t   len  = buf.size(rt);

        // 복사 없음 — 같은 메모리를 C++에서 직접 read/write
        for (size_t i = 0; i < len; i++) data[i] = ~data[i];

        return Value::undefined();
    });
```

```javascript
// JS — Bridge라면 Array.from + JSON으로 변환해야 했지만
const bytes = new Uint8Array(1_000_000);
global.processImage(bytes.buffer);
// 같은 메모리 — 복사 없음
```

---

## 🔬 내부 동작 원리 — 비용을 단계별로 분해

### 1. Bridge 호출 한 번의 모든 비용

```
JS 측:
  ①  args 검증 (typeof, isArray)         ~  0.5 μs
  ②  JSON.stringify(args)                ~  N * 100 ns (N = bytes)
  ③  Bridge.sendMessage 호출             ~  0.5 μs
  ④  큐 push (락 acquire/release)         ~  1.0 μs
  ⑤  runloop tick 대기                   ~  0~16 ms (avg ~8 ms)
                                          ─────────
                                          ~ 8 ms + N*100ns

네이티브 측:
  ⑥  큐 pop                             ~  1.0 μs
  ⑦  JSON.parse                          ~  N * 80 ns
  ⑧  Method dispatch (RCTBridgeModule)   ~  3.0 μs
  ⑨  실제 native 작업                    ~  M (작업 자체)
  ⑩  결과 직렬화                          ~  R * 100 ns (R = result bytes)
  ⑪  큐 push 응답                         ~  1.0 μs
                                          ─────────
                                          M + (N+R)*80~100 ns

JS 측 복귀:
  ⑫  runloop tick 대기                   ~  0~16 ms
  ⑬  큐 pop, JSON.parse                  ~  R * 80 ns
  ⑭  콜백 호출                            ~  0.5 μs
                                          ─────────

총합 = 16 ms (tick × 2) + (N+R) * 200 ns + native 작업 M
```

### 2. JSI 호출 한 번의 모든 비용

```
JS 측:
  ①  args를 JSI Value로 감싸기            ~  10~50 ns
  ②  Function::call vtable 분기            ~  1~5 ns
                                            ─────────
                                            ~ 50 ns

C++ HostFunction:
  ③  HostFunction lambda 진입             ~  10 ns
  ④  args 추출 (asNumber/asObject)         ~  10 ns × arg
  ⑤  실제 native 작업                     ~  M
  ⑥  반환 Value 구성                       ~  10~50 ns

JS 측 복귀:
  ⑦  Value를 JS 값으로 변환                ~  10 ns
                                            ─────────

총합 = ~100~300 ns + native 작업 M
       payload 크기 N에 비례하지 않음 (Value/ArrayBuffer는 핸들)
```

### 3. 비교 다이어그램

```
호출 한 번의 시간축:

Bridge (작은 payload):
  ├──[direct sync]──[serialize 0.1μs]──[queue]──┤
  │                                              │
  └─── tick 대기 (0~16ms 무작위) ────────────────┤
                                                 │
                                          [native 작업 M]
                                                 │
  └─── tick 대기 (0~16ms 무작위) ────────────────┤
                                                 │
                                          [JS 콜백]

  → 총: 8~32 ms + M

JSI:
  ├─[HostFunction 진입 ~100ns]─[native 작업 M]─[Value 반환]─┤
                                                            │
  → 총: ~100 ns + M
```

---

## 💻 실험으로 확인하기

### 실험 1: 동일한 add 함수를 Bridge / JSI로 1만 회

```javascript
// Bridge 버전 — NativeModule
const t1 = Date.now();
for (let i = 0; i < 10000; i++) {
    NativeModules.MathModule.add(1, 2);  // Promise 또는 callback
}
console.log("Bridge:", Date.now() - t1);  // 예: 1650ms

// JSI 버전 — HostFunction
const t2 = Date.now();
for (let i = 0; i < 10000; i++) {
    global.nativeAdd(1, 2);
}
console.log("JSI:", Date.now() - t2);     // 예: 8ms

// 차이: 약 200배
// 호출당: Bridge ~165μs, JSI ~0.8μs
```

### 실험 2: 1MB Float32Array 전달

```javascript
const data = new Float32Array(250_000);  // 1 MB

// Bridge
console.time("bridge");
NativeModules.Process.consume(Array.from(data));  // Array 변환 필수
console.timeEnd("bridge");        // 예: 280 ms

// JSI - ArrayBuffer 직접
console.time("jsi");
global.consumeBuffer(data.buffer);
console.timeEnd("jsi");           // 예: 3 ms

// 차이: 약 90배
// 내역:
//   Bridge: Array.from ~50ms + stringify ~90ms + 디스패치 ~16ms + parse ~120ms
//   JSI   : 포인터 전달 ~0.1μs + zero-copy 처리 ~3ms
```

### 실험 3: 자주 호출되는 측정 함수

```jsx
// 스크롤 동안 매 프레임 측정 (60fps × 5초 = 300회)
function Component() {
    useEffect(() => {
        const id = setInterval(() => {
            // Bridge: 콜백 + JSON
            NativeModules.UIManager.measure(tag, (x, y, w, h) => {
                // 다음 tick에 도착
            });
        }, 16);
        return () => clearInterval(id);
    }, []);
}

// 측정 결과 (5초 동안):
//   Bridge: 누적 ~165 ms 차지, 깜빡임 다수
//   JSI   : 누적 ~0.5 ms, 깜빡임 0
```

### 실험 4: 마이크로 벤치 — HostFunction 자체 비용

```cpp
auto nop = Function::createFromHostFunction(
    rt, PropNameID::forAscii(rt, "nop"), 0,
    [](Runtime&, const Value&, const Value*, size_t) -> Value {
        return Value::undefined();
    });
rt.global().setProperty(rt, "nop", nop);
```

```javascript
const t = Date.now();
for (let i = 0; i < 1_000_000; i++) global.nop();
console.log("nop x 1M:", Date.now() - t);  // 예: 110ms
// 호출당 ~110 ns — JSI의 floor 비용
```

---

## 📊 측정

```
종합 비교표 — iPhone 15, RN 0.74, Hermes
(M = native 작업 자체 시간, 결과는 M=0 기준)

  시나리오                  Bridge        JSI         배수
  ─────────────────────────────────────────────────────────
  add(1, 2) × 10,000        1650 ms       8 ms        ~200x
  read 16바이트 × 10,000     1700 ms       9 ms        ~190x
  process 1KB × 1,000        220 ms        2 ms        ~110x
  process 1MB × 1            280 ms        3 ms        ~90x
  process 10MB × 1           2700 ms       28 ms       ~95x
  measure × 100              ~7 ms (각 16ms) 30 μs     ~230x
  fetch (네트워크 100ms)     106 ms        102 ms      ~1.04x

호출당 평균 (작은 payload):
  Bridge : ~ 165 μs (16ms tick 분산)
  JSI    : ~ 0.1~1 μs

호출당 평균 (1MB payload):
  Bridge : ~ 280 ms (직렬화 비용 지배)
  JSI    : ~ 3 ms (실제 처리 비용만)

ArrayBuffer zero-copy의 의미:
  Bridge로 1MB 전달: ~280MB/sec 처리율
  JSI ArrayBuffer:   ~3GB/sec 처리율 (메모리 대역폭 한계)
  → 100배 차이

UX 측정 (스크롤 헤더 동기화):
  Bridge: 평균 1프레임 지연 (16ms), 빠른 스크롤 시 더 큼
  JSI   : 같은 프레임 안에 측정·반영 가능

마이그레이션 효과 (실제 RN 앱 사례):
  스타트업 시간   : -30% (TurboModule 지연 로딩 효과)
  스크롤 jank   : -85% (동기 측정 가능)
  메모리        : -10% (직렬화 캐시 사라짐)
```

---

## 🤔 트레이드오프

```
모든 호출을 JSI로 옮기는 것의 문제:
  ❌ TurboModule 작성 비용 (Codegen 학습)
  ❌ 디버깅 도구 일부 호환성 (Flipper Bridge 탭은 JSI 일부 추적 안 됨)
  ❌ 동기 호출 남용 → JS 스레드 차단 위험
  ❌ 기존 라이브러리들이 아직 Bridge 기반인 경우 호환 레이어 필요

남겨두는 게 합리적인 경우:
  잘 동작하는 기존 NativeModule + 호출이 드물고 무거움
  → Bridge 비용이 native 작업 시간에 묻힘
  무거운 비동기 작업 (네트워크, 파일 I/O)
  → 어차피 비동기, Bridge 오버헤드가 상대적으로 작음
  외부 라이브러리가 TurboModule을 안 제공
  → 우선순위에 따라 wrap 대신 그대로 사용

JSI로 옮겨야 할 강한 후보:
  스크롤·제스처와 결합된 측정/계산 (매 프레임)
  큰 바이너리 처리 (이미지, 비디오, 암호화)
  자주 호출되는 작은 함수 (수만~수십만 회)
  동기 응답이 UX에 중요한 호출 (레이아웃, hit-test)

판단 기준의 한 줄 요약:
  "호출 빈도 × payload 크기 = 비용"
  이 값이 크면 JSI 마이그레이션의 ROI가 명확
```

---

## 📌 핵심 정리

```
비용 모델
  Bridge: O(payload) + O(tick) — 직렬화·큐·비동기 디스패치
  JSI   : O(1) — vtable 분기, payload는 핸들로 전달

배수의 의미
  배수는 "Bridge의 고정 오버헤드 ÷ JSI의 작은 오버헤드"
  native 작업 자체 시간이 커질수록 배수는 작아짐
  ("X배 빠르다"는 시나리오 의존적)

ArrayBuffer zero-copy
  JSI는 JS의 typed array를 같은 메모리로 C++에서 접근
  Bridge는 모든 데이터를 JSON 직렬화 → 복사 2회
  → 1MB 이상 데이터에서 결정적 차이

UX 영향
  Bridge의 16ms tick = 한 프레임 지연 → 깜빡임·끊김
  JSI 동기 측정 = 같은 프레임 안에서 반영 → UX 향상

마이그레이션 의사결정
  자주 호출 + 작은 payload      → JSI 강력 추천
  드문 호출 + 큰 payload         → JSI 추천 (ArrayBuffer)
  드문 호출 + 작은 payload       → 효과 작음 (그래도 안전)
  드문 호출 + 무거운 native 작업 → 효과 미미 (native 시간 지배)

다음 챕터 예고 (Chapter 4 - Fabric, Chapter 5 - TurboModules)
  TurboModule    → JSI 위의 자동 생성된 표준 인터페이스
  Codegen        → spec → JSI 바인딩 자동화
  Fabric         → JSI를 통한 C++ Shadow Tree와 React Fiber 연결
  Hermes         → JSI Runtime 구현체로서 모바일 최적화
```

---

## 🤔 생각해볼 문제

**Q1.** 어떤 RN 앱이 NativeModule을 JSI 기반 TurboModule로 마이그레이션했지만 사용자 체감 성능이 거의 같다. 이게 가능한 시나리오를 두 가지 제시하라.

**Q2.** ArrayBuffer를 JSI로 zero-copy 전달할 때, JS 측에서 그 ArrayBuffer를 다른 작업에 사용하려고 동시 접근하면 어떤 일이 생길 수 있는가? 어떻게 안전을 보장할 것인가?

**Q3.** "Bridge가 느리니까 JSI로 전부 옮기자"는 결정이 오히려 앱을 더 느리게 만들 수 있는 경로를 설명하라. 동기 호출의 위험과 연결지어 답하라.

> 💡 **해설**
>
> **Q1.** (1) 마이그레이션한 모듈이 호출 빈도가 낮고 작업이 무겁다면 — 예: 5초마다 한 번 1초 걸리는 이미지 처리. Bridge 오버헤드 ~16ms는 1000ms 작업에 묻혀 사용자가 체감할 차이가 없음. (2) 모듈을 JSI로 옮기긴 했지만 JS 측에서 여전히 Promise를 await 하는 패턴이면, 코드 흐름에서 비동기 대기가 동일하게 발생 — 결국 UI 응답성은 변함 없음. 핵심 교훈은 "JSI 마이그레이션의 가치는 호출 패턴이 적합할 때만 나타난다"이다. 호출 빈도와 payload 크기가 충분히 크지 않으면 측정 가능한 차이는 나도 사용자 체감으로는 안 보인다. 그래서 최적화 결정 전에 항상 프로파일링이 먼저다.
>
> **Q2.** zero-copy는 같은 메모리를 두 세계가 공유한다는 뜻이라 data race가 발생할 수 있다. 시나리오: C++가 ArrayBuffer를 받아 백그라운드 스레드에서 처리하는 동안 JS 측에서 같은 buffer.set(...)으로 다른 값을 쓰면, C++는 도중에 값이 바뀌는 것을 보게 된다. JSI HostFunction이 JS 스레드에서 동기 실행되는 동안은 안전 (JS 코드가 멈춰 있음). 그러나 백그라운드로 디스패치하면 race. 안전 보장 방법: (1) JSI 호출 안에서 즉시 처리하고 반환 — 가장 단순. (2) 백그라운드로 보내야 한다면 처리 동안 buffer를 detach (TransferableBuffer 패턴) — JS 측에서 더 이상 접근 못 하게. (3) 명시적 lock 메서드 노출 — buffer.lock() 동안 JS 쓰기 금지, 처리 후 unlock. RN 표준은 (1)이고 무거운 작업은 (2)가 권장.
>
> **Q3.** 잘못된 마이그레이션이 성능을 악화시키는 경로 세 가지. (1) 비동기 호출을 동기로 바꾸면 — 디스크 I/O를 JSI 동기로 호출하면 한 번에 50~200ms JS 스레드 차단. Bridge로는 백그라운드에서 처리되어 UI는 살아 있던 작업이 UI를 멈춤. (2) 매 호출마다 객체 할당 — HostFunction을 매번 새로 생성해 반환하면 GC 압박이 늘고 메모리·CPU 모두 악화. Bridge는 한 번 등록한 핸들러를 재사용하므로 객체 할당이 적었을 수도 있음. (3) 잘못된 ArrayBuffer 사용 — JS 측에서 typed array를 다른 곳에도 쓰는데 C++가 변형하면 의도치 않은 데이터 손상. 마이그레이션 패치가 버그 수정으로 회수되며 성능 측정과 안정성 모두 후퇴. 결론: "JSI = 무조건 빠름"이 아니라 "JSI = 적합한 패턴일 때 빠름". 마이그레이션 전후로 프로파일링·메모리·실패율을 모두 측정해야 진짜 이득이 보인다.

---

<div align="center">

**[⬅️ 이전: 메모리와 생명주기](./05-memory-and-lifecycle.md)** | **[홈으로 🏠](../README.md)**

</div>
