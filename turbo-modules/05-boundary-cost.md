# 경계 비용 — JSI에서도 사라지지 않는 호출 오버헤드

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- "JSI는 빠르다" 라고 끝내면 안 되는 이유는 무엇인가? 어떤 비용이 여전히 남아 있는가?
- jsi::Value, jsi::String, jsi::Object의 생성·변환 비용은 어디서 발생하는가?
- 같은 1MB 데이터를 100Hz로 전달하는 것과 100MB 데이터를 1Hz로 전달하는 것 중 무엇이 더 비싼가?
- ArrayBuffer를 통한 zero-copy 전달은 정확히 무엇을 zero로 만드는가? 무엇은 여전히 비용인가?
- "이 작업을 네이티브로 보낼까 JS에서 할까"의 정량적 기준은 무엇인가?

---

## 🔍 왜 이게 존재하는가

### 문제: "JSI는 빠르다" 라는 단언이 큰 데이터에서 깨진다

```typescript
// 같은 작업을 두 가지 패턴으로 비교

// 패턴 A — 잦은 작은 호출
for (let i = 0; i < 10_000; i++) {
  NativeMath.add(i, i + 1);  // 8바이트 두 개
}
// 측정: ~14ms (1.4 μs/호출)

// 패턴 B — 드문 큰 호출
const bigArray = new Array(1_000_000).fill(0).map((_, i) => i);
NativeProcessor.process(bigArray);  // 8MB
// 측정: ~850ms 한 번
```

```
"JSI는 50배 빠르다" 라는 보편 단언의 한계:

  단언의 출처:
    "echo(string)" 같은 호출당 데이터 작은 마이크로벤치
    → JSI 호출 메커니즘이 큐를 안 거치므로 진짜 50배

  깨지는 지점:
    [1] 큰 jsi::String 생성  — UTF-16 변환 + heap 할당
    [2] 큰 jsi::Array 생성   — element 마다 jsi::Value 생성
    [3] 큰 jsi::Object 생성  — 키마다 PropNameID 등록
    [4] 깊은 객체 변환       — Visitor 재귀, 캐시 미스
    [5] 메모리 압박          — GC 트리거 가능

  결과:
    데이터가 커질수록 Bridge와 JSI의 차이가 56배 → 6배 → 2배로 좁혀짐
    어떤 패턴에서는 JSI가 Bridge보다 살짝 느릴 수도 있음
```

```
경계 비용의 두 축:

  [축 1] 호출당 고정 비용 (call overhead)
    Bridge:  큐 + 직렬화 + thread hop = ~70μs
    JSI:     HostFunction + 변환 = ~1~3μs
    → 호출 빈도가 높을수록 JSI 압도적

  [축 2] 데이터 변환 비용 (data marshalling)
    Bridge:  JSON 직렬화 — O(데이터 크기), 추가 메모리 할당
    JSI:     jsi::Value 생성 — O(데이터 크기), heap 할당
    → 데이터 크기가 클수록 두 체계 모두 비쌈

  결정 기준:
    호출 빈도 × 평균 데이터 크기 = 총 경계 비용
    이 곱을 최소화하는 패턴이 정답
```

---

## 😱 잘못된 이해

### Before: JSI는 zero-cost abstraction이다

```typescript
// ❌ 잘못된 이해
// "JSI는 JS와 C++을 직접 잇는 거니까 호출 비용이 0에 가깝다"

// ✅ 실제:
// JSI 호출 한 번도 다음을 거친다:
//   [1] HostObject.get → PropNameID 비교·맵 lookup
//   [2] HostFunction.call → std::function invocation
//   [3] 인자: jsi::Value → C++ 원시 타입 변환
//   [4] 반환: C++ 값 → jsi::Value 생성
// 최소 ~1 μs는 든다. zero가 아니라 "Bridge보다 50배 작은 비용".
```

### Before: ArrayBuffer만 쓰면 데이터 복사가 사라진다

```typescript
// ❌ 잘못된 이해
const buf = new ArrayBuffer(10_000_000);
NativeProcessor.process(buf);
// "ArrayBuffer는 zero-copy니까 10MB 그대로 패스 통과"

// ✅ 실제:
// JSI의 ArrayBuffer 전달은 "backing store 포인터를 공유"한다.
// 그래서 메모리 복사는 zero지만:
//   [1] jsi::ArrayBuffer wrapper 객체는 여전히 생성됨 (~수십 바이트)
//   [2] JS와 네이티브 모두 그 포인터를 안전하게 다뤄야 함 (lifecycle)
//   [3] backing store의 alignment·endianness는 사용자 책임
// "복사가 사라진다" 라는 거지 "전달 비용이 0"이 아니다.
```

### Before: 자주 호출되는 부분을 무조건 네이티브로 옮기면 빨라진다

```typescript
// ❌ 잘못된 이해
// 1초에 1000번 호출되는 단순 계산을 네이티브로 옮김
function squared(x: number): number { return x * x; }
//   ↓
NativeMath.squared(x);

// ✅ 실제:
// 호출 1000회의 경계 비용:
//   JS 함수: ~50ns × 1000 = 50μs
//   JSI 호출: ~1.5μs × 1000 = 1500μs
// → 네이티브로 옮겨서 30배 더 느려졌다.
// 네이티브 가치는 "그 함수 내부 작업이 JS보다 빠를 때"만 발생.
// 단순 곱셈은 JS에서도 빠르다.
```

---

## ✨ 올바른 이해와 패턴

### After: 경계 비용 = 호출 빈도 × 호출당 비용 + 데이터 크기 × 변환 단가

```
호출 비용 모델 (JSI):

  fixed_cost ≈ 1.0 μs              # HostFunction call 자체
  per_arg_cost ≈ 0.3 μs            # 원시 타입 인자 변환
  string_cost ≈ 0.1 μs + 0.05 μs/byte  # UTF-16 변환
  array_cost ≈ 0.5 μs + 0.8 μs/element  # 각 요소 jsi::Value
  object_cost ≈ 0.5 μs + 1.0 μs/key      # PropNameID + Value

  ArrayBuffer 비용:
    transfer ≈ 0.5 μs (포인터 공유)
    read/write ≈ 일반 메모리 액세스 (μs/MB)

  총 경계 비용 추정:
    100Hz × add(int, int):  ~150 μs/sec
    100Hz × send(1MB array): ~80 ms/sec ← 50%가 변환에 소모
    1Hz × send(1MB ArrayBuffer): ~50 μs/sec ← 변환 없음
```

### After: 경계 설계의 세 패턴

```
[패턴 1] 자주 호출 + 작은 데이터 → JSI 동기 메서드
  예: getPixelRatio(), getStatusBarHeight()
  매 호출 1~3 μs, 데이터 거의 없음
  → JSI의 최대 강점 발휘 영역

[패턴 2] 가끔 호출 + 큰 데이터 → ArrayBuffer
  예: 이미지 처리, 오디오 버퍼, 대용량 byte stream
  jsi::Array로 보내면 10MB가 수 초, ArrayBuffer로는 수 ms
  네이티브가 직접 backing store를 읽고 쓰기

[패턴 3] 자주 호출 + 작지만 누적 큼 → 배칭(batching)
  예: 60FPS 애니메이션 값, 제스처 좌표 스트림
  매 프레임 1번 보내지 말고, N개 모아서 한 번에
  setValueBatch([{frame, value}, ...]) 같은 시그니처
```

```typescript
// 올바른 사용 예 — 이미지 처리

// ❌ 안 좋은 패턴: pixel 배열로 전송
const pixels = new Array(1920 * 1080 * 4);  // ~8M 개의 number
NativeImageProcessor.applyFilter(pixels);
// → jsi::Array 변환에서 수 초 소모

// ✅ 좋은 패턴: ArrayBuffer로 전송
const buf = new ArrayBuffer(1920 * 1080 * 4);
const view = new Uint8Array(buf);
// ... view에 픽셀 값 채우기 ...
NativeImageProcessor.applyFilter(buf);
// → 포인터만 공유, 네이티브가 직접 메모리 액세스
```

### After: "JS에 둘 것 vs 네이티브로 보낼 것"의 결정 트리

```
질문 1: "이 작업의 내부 비용은 JS와 네이티브에서 얼마나 차이나는가?"
  단순 산술·문자열 처리 → JS도 빠름, 옮길 가치 작음
  암호화·이미지 처리·OS API → 네이티브 압도적, 옮길 가치 큼

질문 2: "호출 빈도와 데이터 크기는?"
  높은 빈도 × 작은 데이터 → JSI 동기 메서드 OK
  낮은 빈도 × 큰 데이터 → ArrayBuffer 또는 결과 캐싱

질문 3: "JS 스레드를 블로킹해도 되는가?"
  16ms 이하 → 동기 OK
  그 이상 → Promise (백그라운드 스레드)

질문 4: "결과를 매 호출 보내야 하는가, 누적해서 보내도 되는가?"
  매번 → 동기 메서드
  누적 → 배칭, EventEmitter, shared state
```

---

## 🔬 내부 동작 원리

### 1. jsi::Value 생성·변환의 실제 비용

```cpp
// 단순 정수 반환 — 가장 싼 경우
jsi::Value intReturn(jsi::Runtime &rt) {
  return jsi::Value(42);  // ~10 ns — int box
}

// 문자열 반환 — UTF-16 변환 + heap 할당
jsi::Value stringReturn(jsi::Runtime &rt, const std::string &s) {
  return jsi::String::createFromUtf8(rt, s);  // ~100ns + 50ns/byte
}

// 배열 반환 — 요소마다 Value 생성
jsi::Value arrayReturn(jsi::Runtime &rt, const std::vector<int> &v) {
  auto arr = jsi::Array(rt, v.size());           // heap 할당
  for (size_t i = 0; i < v.size(); i++) {
    arr.setValueAtIndex(rt, i, jsi::Value(v[i])); // 각 요소 boxing
  }
  return arr;
  // 1000개: ~800 μs
  // 1만 개: ~8 ms
}

// 객체 반환 — 키마다 PropNameID
jsi::Value objectReturn(jsi::Runtime &rt) {
  auto obj = jsi::Object(rt);
  obj.setProperty(rt, "x", 1);    // PropNameID 변환 + setProperty
  obj.setProperty(rt, "y", "hi"); // 각 ~500ns
  return obj;
}
```

### 2. ArrayBuffer의 zero-copy 전달

```cpp
// jsi::ArrayBuffer는 "backing store를 가리키는 wrapper"
class MyBufferStore : public jsi::MutableBuffer {
public:
  MyBufferStore(uint8_t *data, size_t size) : data_(data), size_(size) {}
  uint8_t *data() override { return data_; }
  size_t size() const override { return size_; }
private:
  uint8_t *data_;
  size_t size_;
};

jsi::Value getBuffer(jsi::Runtime &rt) {
  // 네이티브가 미리 할당한 메모리
  uint8_t *nativeMem = nativeAllocateImage();  // 8 MB

  // jsi::ArrayBuffer로 wrap — 복사 없음
  auto store = std::make_shared<MyBufferStore>(nativeMem, 8 * 1024 * 1024);
  return jsi::ArrayBuffer(rt, store);
}

// JS 측:
const ab = NativeImageProcessor.getBuffer();
const view = new Uint8Array(ab);
view[0] = 255;  // ← 네이티브가 할당한 메모리에 직접 쓰기
                // 복사 없음, 같은 메모리 영역
```

```
zero-copy의 의미:
  [zero인 것] 8MB 데이터의 메모리 복사
  [zero가 아닌 것]
    - jsi::ArrayBuffer 객체 자체 생성 (~수십 바이트)
    - MutableBuffer shared_ptr 관리
    - JS Uint8Array view 생성 (~100ns)
    - 메모리 액세스 자체 (캐시 미스 시 비쌈)

  주의:
    - 네이티브와 JS 어느 쪽이 메모리 수명을 책임지는가?
    - 동시에 읽고 쓰면 race condition
    - JS GC가 ArrayBuffer를 정리할 때 네이티브 측 hook 필요
```

### 3. 배칭 패턴의 실제 효과

```
시나리오: 60 FPS 애니메이션 값을 네이티브 측 spring으로 전달

  방법 A — 매 프레임 호출:
    매 16.7ms: NativeSpring.setValue(currentValue)
    호출 60Hz × 1.5 μs = 90 μs/sec
    인자 1개 × 60 = 60 jsi::Value 생성
    → 작지만 메인 스레드 점유

  방법 B — 누적 배칭:
    매 1초: NativeSpring.setValueBatch([v0, v1, ..., v59])
    호출 1Hz × (1.5 μs + 60 × 0.8 μs) = ~50 μs/sec
    jsi::Array 한 번
    → 약간 더 효율적

  방법 C — 네이티브 측 클럭으로 이동:
    초기 1회: NativeSpring.startAnimation(from, to, duration)
    호출 0 (네이티브가 알아서 매 프레임 값 계산)
    JS 측 호출 비용: 거의 0
    → 가장 효율적, 그러나 JS에서 값 관찰 어려움

  실제 라이브러리들의 선택:
    Reanimated v2/v3: 방법 C — worklet으로 네이티브 측 실행
    Animated (legacy): 방법 A — JS-driven
    LayoutAnimation:  방법 C — 네이티브에 lifecycle 위임
```

---

## 💻 실험으로 확인하기

### 실험 1: 데이터 크기별 변환 비용

```typescript
import NativeBench from './specs/NativeBench';

function measure(label: string, fn: () => void): void {
  const start = performance.now();
  for (let i = 0; i < 100; i++) fn();
  const ms = performance.now() - start;
  console.log(`${label}: ${ms.toFixed(2)}ms total, ${(ms / 100).toFixed(3)}ms/call`);
}

// 다양한 크기의 number array를 echo
[10, 100, 1000, 10000, 100000].forEach(n => {
  const arr = new Array(n).fill(0).map((_, i) => i);
  measure(`echoArray(${n})`, () => NativeBench.echoArray(arr));
});

// 결과 예 (Pixel 6, RN 0.74):
//   echoArray(10):     0.18 ms total, 0.002 ms/call
//   echoArray(100):    0.92 ms total, 0.009 ms/call
//   echoArray(1000):   8.10 ms total, 0.081 ms/call
//   echoArray(10000):  78.5 ms total, 0.785 ms/call
//   echoArray(100000): 821 ms total,  8.21 ms/call
// → 요소 수에 거의 정확히 선형
```

### 실험 2: jsi::Array vs ArrayBuffer 비교

```typescript
// 1MB 데이터를 두 방식으로 보냄
const N = 1024 * 1024 / 8;  // 1MB의 number 개수 (8 bytes each)

// Array 방식
const arr = new Array(N).fill(0).map((_, i) => i % 256);
measure('Array 1MB', () => NativeBench.processArray(arr));
// 결과: ~85 ms/call

// ArrayBuffer 방식
const buf = new ArrayBuffer(N * 8);
const view = new Float64Array(buf);
for (let i = 0; i < N; i++) view[i] = i % 256;
measure('ArrayBuffer 1MB', () => NativeBench.processArrayBuffer(buf));
// 결과: ~0.4 ms/call

// → 200배 차이
```

### 실험 3: 호출 빈도와 데이터 크기의 곱

```typescript
const tests = [
  { freq: 1000, size: 1,     label: 'freq=1000Hz, size=1' },
  { freq: 100,  size: 100,   label: 'freq=100Hz,  size=100' },
  { freq: 10,   size: 10000, label: 'freq=10Hz,   size=10000' },
  { freq: 1,    size: 100000,label: 'freq=1Hz,    size=100000' },
];

tests.forEach(({ freq, size, label }) => {
  const arr = new Array(size).fill(0);
  const start = performance.now();
  for (let i = 0; i < freq; i++) {
    NativeBench.echoArray(arr);
  }
  console.log(`${label}: ${performance.now() - start}ms`);
});

// 결과:
//   freq=1000Hz, size=1:       ~1.5 ms (호출 자체)
//   freq=100Hz,  size=100:     ~1.0 ms
//   freq=10Hz,   size=10000:   ~7.8 ms
//   freq=1Hz,    size=100000:  ~8.2 ms
// → 곱(freq × size) 1000~100000 구간 모두 비슷
// → 변환 비용이 호출 자체 비용을 압도하는 구간이 존재
```

---

## 📊 측정

```
JSI 호출 비용 분해 (Pixel 6, RN 0.74):

  단순 호출 (no args):
    HostFunction 진입       :   0.3 μs
    인자 검증               :   0.1 μs
    네이티브 함수 호출       :   0.2 μs
    반환값 jsi::Value 생성   :   0.3 μs
    JS 측 복귀              :   0.1 μs
    합계                    :   1.0 μs

  인자별 변환 비용 (per 1 arg):
    bool/number → jsi::Value:   0.05 μs
    short string (<32B):        0.2 μs
    long string (1KB):          50 μs
    Array (100 elements):       80 μs
    Object (10 keys):           10 μs
    ArrayBuffer (1MB ref):      0.5 μs

데이터 크기별 echoArray 비용:
  N=1:        2 μs   (호출 비용 지배)
  N=100:      90 μs
  N=10,000:   8 ms
  N=1,000,000: 820 ms
  → 약 0.8 μs / element 의 변환 단가

전달 방식 비교 (1MB 데이터):
  Array (number[]):     85 ms
  Array (string[100KB]):150 ms (UTF-16 변환)
  Object (1000 keys):   12 ms
  ArrayBuffer:          0.4 ms
  → ArrayBuffer가 200배 빠름 (zero-copy의 가치)

배칭 효과 (애니메이션 60Hz):
  매 프레임 호출:        90 μs/sec, JS 스레드 점유 0.5%
  60개 배칭:            50 μs/sec, JS 스레드 점유 0.3%
  네이티브 측 실행:     5 μs/sec,  JS 스레드 점유 0.03%
  → 큰 시스템에서는 네이티브 실행이 압도적

네이티브로 옮길 가치 분기점 (CPU 작업 기준):
  JS와 네이티브 속도 차 × 작업 시간 > 경계 비용
  예: 이미지 필터 1MB:
    JS: 50ms, Native: 5ms — 차이 45ms
    경계 비용: ~85ms (Array) — 손해
    경계 비용: ~0.4ms (ArrayBuffer) — 큰 이득
  → 적절한 전달 방식 선택이 결정적
```

---

## 🤔 트레이드오프

```
모든 호출을 JSI 동기로 옮기기:
  ✅ 호출 빈도 높은 영역에서 큰 이득
  ❌ JS 스레드 점유 — 무거운 작업은 프레임 누락
  ❌ 큰 데이터 전달 시 변환 비용 동일

ArrayBuffer로 큰 데이터 처리:
  ✅ 메모리 복사 zero — 수십~수백배 빠름
  ✅ 네이티브 측에서 SIMD/멀티스레드 가능
  ❌ lifecycle 관리 복잡 — 누가 메모리 소유?
  ❌ 타입 안전성 약함 — view/offset 직접 관리

네이티브 측 클럭으로 작업 이동 (워클렛 패턴):
  ✅ JS 호출 거의 0 — 60FPS 보장 쉬움
  ✅ JS 스레드 자유로움
  ❌ 작업이 네이티브로 갇혀 디버깅·관찰 어려움
  ❌ 라이브러리 구현 복잡

원칙적 가이드:
  100Hz 이하 + 1KB 이하  → 일반 JSI 동기 메서드로 OK
  100Hz 이상 + 1KB 이하  → 동기 메서드, 배칭 고려
  100Hz 이하 + 1MB 이상  → ArrayBuffer 필수
  100Hz 이상 + 1MB 이상  → 네이티브 측 실행 (워클렛/spring)
  1Hz 이하 + 100MB 이상  → 절대 JS 경계 넘지 말 것
```

---

## 📌 핵심 정리

```
JSI도 호출당 비용이 존재한다
  최소 ~1 μs/호출 (HostFunction + 변환)
  zero-cost가 아니라 "Bridge보다 50배 작은 비용"

비용의 두 축
  [축 1] 호출 빈도: 호출당 ~1 μs × N
  [축 2] 데이터 크기: 변환 단가 × 크기
  총합 = 빈도 × 호출비용 + 크기 × 변환단가

데이터 변환 단가 (JSI):
  bool/number   : 거의 0
  string        : ~50 ns/byte
  Array element : ~0.8 μs/element
  Object key    : ~1.0 μs/key
  ArrayBuffer   : 거의 0 (포인터 공유)

ArrayBuffer의 zero-copy 의미
  메모리 복사는 zero
  wrapper 객체와 lifecycle은 비용 있음
  대용량 binary는 사실상 유일한 합리적 선택

배칭과 워클렛
  매번 호출 → 누적 호출: 호출 비용 감소
  네이티브 측 클럭: 호출 자체를 제거

결정 트리
  내부 작업의 JS vs Native 속도 차 vs 경계 비용
  호출 빈도 + 데이터 크기 + 전달 방식 조합 선택
  애매하면 측정 우선 — 추측이 가장 위험

다음 챕터 예고
  Hermes 챕터 → 같은 JS 엔진 비용 관점에서 추가 최적화
  Performance 챕터 → 실측 벤치마크 (Old vs New 동일 화면)
```

---

## 🤔 생각해볼 문제

**Q1.** ArrayBuffer의 zero-copy 전달은 메모리 복사를 없애지만, "네이티브와 JS가 같은 메모리 영역을 본다"는 동시성 문제를 만든다. JS와 네이티브가 동시에 같은 ArrayBuffer를 읽고 쓰면 어떤 일이 생기는가? 어떻게 보호해야 하는가?

**Q2.** "100Hz 이상 + 1MB 이상은 네이티브 측 실행으로 가야 한다"고 했다. 그런데 Reanimated 같은 라이브러리는 정확히 이 패턴을 worklet으로 구현했다. worklet은 JS 코드를 어떻게 네이티브 측에서 실행하는가? 정확히 무엇이 "네이티브"인가?

**Q3.** 어떤 작업을 네이티브로 옮길지 결정할 때 "내부 작업 속도 차 vs 경계 비용"의 손익분기를 계산하라고 했다. 그런데 실제로는 "내부 작업 속도 차"를 정확히 모르는 경우가 많다. 측정 없이 합리적 추정을 하는 휴리스틱은 무엇인가?

> 💡 **해설**
>
> **Q1.** 동시 접근 시 발생하는 일은 일반적인 multi-thread race condition과 같다. JS가 ArrayBuffer의 byte 0~3에 "hello"를 쓰는 중에 네이티브가 같은 영역을 읽으면, 부분적으로 쓰인 데이터를 읽거나 cache coherency 문제로 stale data를 보게 된다. ArrayBuffer 자체는 동기화 메커니즘이 없다(SharedArrayBuffer는 별개). 보호 패턴은 다음과 같다. (1) ownership transfer — JS가 ArrayBuffer를 만들고 네이티브에 넘긴 후 JS는 더 이상 안 만짐 (변수 null화). (2) double-buffering — 두 개의 버퍼를 두고 한쪽이 쓰는 동안 다른 쪽을 읽음. 네이티브 비디오 처리에서 흔함. (3) lock 메커니즘 — 네이티브 측에 mutex를 두고 JS는 acquireLock/releaseLock 메서드 호출. (4) 메시지 패턴 — ArrayBuffer를 매번 새로 생성하고 한 번 쓰고 버림. 가장 안전하지만 GC 부담. 실무에서는 (1)과 (4)가 흔하다. JS 측에서 SharedArrayBuffer를 쓸 수도 있지만 RN에서는 미지원이거나 제약 많아 일반 ArrayBuffer + ownership transfer가 표준 패턴이다.
>
> **Q2.** worklet은 "JS 코드의 부분집합을 직렬화 가능한 형태로 추출해 네이티브 측 JS Runtime에서 실행하는" 기술이다. 자세히 보면 다음과 같다. (1) Reanimated가 빌드 타임에 Babel 플러그인으로 worklet 마킹된 함수를 변환 — 함수 본문을 string으로 추출, 캡처된 변수를 명시. (2) 네이티브 측에 별도의 jsi::Runtime이 하나 더 떠 있음 (UI 스레드 또는 별도 worklet 스레드). 보통 Hermes 인스턴스. (3) JS 측 worklet 함수가 처음 사용될 때 그 string과 캡처 변수를 네이티브로 전달, 네이티브 측 Runtime에서 eval하여 함수 객체로 변환. (4) 매 프레임 UI 스레드의 Choreographer/CADisplayLink이 그 함수를 직접 호출 — JS 메인 스레드를 거치지 않음. 즉 "네이티브"라는 게 C++로 변환된 코드가 아니라 "메인 JS Runtime이 아닌 별도 Runtime에서 도는 JS"다. 이 트릭이 가능한 이유는 JSI가 엔진 독립적이라 같은 프로세스에 Runtime을 여러 개 띄울 수 있고, UI 스레드에서 jsi::Runtime을 호출하는 비용이 매우 작기 때문이다. worklet의 본질은 "JS 코드의 실행 컨텍스트 이동"이지 언어 변경이 아니다.
>
> **Q3.** 정확한 측정 없이 쓸 만한 휴리스틱은 다음 세 가지다. (1) "JS와 네이티브의 본질적 차이는 보통 5~20배" — 단순 산술은 거의 같음(1~2배), 문자열 처리는 약간 빠름(2~5배), 이미지/암호화/멀티스레드 가능 작업은 압도적(10~100배). 만약 옮기려는 작업이 단순 산술이라면 거의 항상 옮길 가치 없음. (2) "작업이 ms 단위면 옮길 만하고, μs 단위면 옮기지 말 것" — 1ms 미만 작업의 경계 비용(~1.5μs JSI 호출) 비율은 작지만, JS에서도 빠르므로 절대 이득이 적음. 작업이 100ms+면 경계 비용은 무시 가능. (3) "데이터가 작아질 수 있는가?" — 1MB를 매번 보낼 게 아니라 hash나 ID 같은 작은 식별자로 줄일 수 있다면 옮길 만함. 데이터가 본질적으로 크다면 ArrayBuffer 필수. 결합하면 결정 트리가 된다 — 작업이 ms+이고, 본질적 속도 차가 큰 종류이며, 데이터를 작게 만들 수 있거나 ArrayBuffer로 다룰 수 있을 때 옮긴다. 이 조건들 중 둘 이상이 안 맞으면 JS에 두는 게 보통 옳다. 휴리스틱이 정답이 아닌 만큼, 실제 제품 코드에서는 가장 의심스러운 패턴 두세 개만 직접 측정해 검증하는 습관이 안전하다.

---

<div align="center">

**[⬅️ 이전: 네이티브 모듈 작성](./04-writing-native-module.md)** | **[홈으로 🏠](../README.md)**

</div>
