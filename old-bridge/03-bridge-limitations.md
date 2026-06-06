# Bridge의 한계 — 직렬화 비용·비동기 강제·배치 지연

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- Bridge의 세 가지 본질적 한계는 무엇이며, 이 셋은 어떻게 서로 결합되는가?
- 5ms 배치 지연은 왜 5ms인가? 더 짧게 만들면 안 되는 이유는?
- "동기 측정이 불가능하다"는 말이 화면에서 정확히 어떤 깜빡임으로 나타나는가?
- 페이로드가 작아도 호출이 잦으면 왜 느려지는가?
- 이 한계들을 알면서도 RN이 이 설계로 7년간 유지된 이유는?

---

## 🔍 왜 이게 존재하는가

### 문제: 단순함의 대가는 응답성이다

```
구형 Bridge의 설계 선택:
  [선택 1] JSON 직렬화        → 호환성 ↑, 호출당 인코딩 비용
  [선택 2] 비동기 큐           → 두 스레드 분리, 동기 반환 불가
  [선택 3] 5ms 배치 윈도우      → throughput ↑, latency 누적

세 선택은 모두 합리적이었다. 그러나 결합되면:
  "호출 1건은 약 0.3ms + 5ms 배치 대기"
  "응답을 받으려면 다시 큐를 한 바퀴"
  "큰 페이로드면 직렬화로 한 프레임을 잡아먹음"
  "동기 측정 결과를 받을 방법이 없음"
  → UI 응답성이 본질적으로 제한된다.
```

```jsx
// 실제 시나리오 — 텍스트 입력 측정 후 풍선 위치
function Bubble({ text }) {
  const ref = useRef();
  const [pos, setPos] = useState({ x: 0, y: 0 });

  useEffect(() => {
    ref.current.measure((x, y, w, h) => {
      setPos({ x: x + w + 8, y });  // 텍스트 옆에 풍선
    });
  }, [text]);

  return (
    <View>
      <Text ref={ref}>{text}</Text>
      <View style={[styles.bubble, { left: pos.x, top: pos.y }]} />
      {/* ⚠️ Bridge에서 measure는 비동기 */}
      {/* 첫 프레임: 풍선이 (0,0)에 그려짐 → 깜빡임 */}
      {/* 두 번째 프레임: 측정값이 도착 → 풍선 위치 갱신 */}
    </View>
  );
}
```

위 코드는 매 텍스트 변경마다 한 프레임의 깜빡임을 일으킨다. 원인은 `measure`가 네이티브에 메시지를 보내고 결과를 비동기로 받기 때문이다. 동기 측정이 가능했다면 위 코드는 한 번에 올바른 위치로 그려진다.

---

## 😱 잘못된 이해

### Before: "Bridge는 작은 페이로드면 충분히 빠르다"

```js
// ❌ 잘못된 이해
// "1KB 정도면 직렬화 비용은 무시 가능"

// ✅ 실제:
// 페이로드 크기가 작아도 호출 빈도가 높으면 누적된다.
// 16 bytes × 60 calls/sec = 1ms/sec 정도지만
// 16 bytes × 600 calls/sec = 10ms/sec (전체 JS 시간의 10%)
// 또한 작은 호출에도 "5ms 배치 지연 + 큐 오버헤드 + 응답 5ms"가 붙는다.
// 스크롤 같은 시나리오: 16ms 프레임 예산 안에 두 번 왕복 불가
```

### Before: "비동기는 항상 좋다"

```js
// ❌ 잘못된 이해
// "비동기로 만들면 메인 스레드가 안 막힌다"
// "Bridge가 비동기인 것은 오히려 좋은 설계다"

// ✅ 실제:
// 일부 작업은 본질적으로 동기 응답이 필요하다:
//   - 레이아웃 측정 (다음 프레임 결정에 필요)
//   - 키보드 높이 (Layout 직전에 알아야 함)
//   - 디스플레이 픽셀 밀도 (이미지 해상도 결정)
// 이런 경우 비동기 강제는:
//   [1] 한 프레임 늦게 화면이 갱신됨 → 깜빡임
//   [2] 측정 결과를 기다리는 동안 placeholder 그림 → UX 저하
//   [3] 측정에 의존하는 후속 계산이 모두 비동기 체인이 됨 → 복잡도 폭발
```

### Before: "배치 지연은 throughput 향상이라 좋다"

```js
// ❌ 잘못된 이해
// "5ms 배치는 호출을 묶어 효율을 높이는 최적화다"

// ✅ 실제:
// 배치는 양날의 검이다.
//   ✅ 호출 100개를 한 번에 보내면 JSON 인코딩 O(1) 진입비 절감
//   ❌ 첫 호출이 무조건 5ms 대기 → 가장 지연이 중요한 1개가 가장 손해
// 60fps 화면에서 한 프레임은 16.7ms.
// 5ms 배치 + 5ms 응답 = 10ms 왕복 → 한 프레임에 1.5회만 가능
// 제스처처럼 매 프레임 측정+갱신이 필요한 경우 부족하다.
```

---

## ✨ 올바른 이해와 패턴

### After: Bridge의 세 한계는 결합되어 응답성을 결정한다

```
세 한계의 관계:

  [한계 1] 직렬화 비용 ──┐
                       ├─ 페이로드 클수록 한 호출이 비싸짐
  [한계 2] 비동기 강제 ──┤
                       ├─ 동기 결과 필요한 작업이 불가능해짐
  [한계 3] 배치 지연 ────┘
                        └ 호출 빈도 높을수록 지연 누적

  세 한계의 곱:
    페이로드 1MB × 비동기 × 5ms 배치
    = 120ms 직렬화 + 5ms 배치 + 120ms 역직렬화 + 5ms 응답
    = 250ms 왕복
    → "RN으로는 4K 실시간 처리 불가"의 정량적 근거

  반대 극단:
    페이로드 16B × 동기성 무관 × 호출 1회
    = 0.3ms — 무시 가능
    → "RN으로 분석 이벤트는 충분히 빠름"의 근거
```

### After: 각 한계가 만드는 구체적 증상

```
[한계 1] 직렬화 비용 ─→ 큰 객체 전송이 프레임을 끊는다
  증상:
    - 이미지를 base64로 받을 때 화면 정지
    - 큰 JSON 응답 도착 시 일시적 fps 저하
    - 큰 폼 데이터 제출 시 버튼 눌림 지연
  완화:
    - 페이지네이션, 청크 분할
    - 이미지는 URL/경로만 전달, 실제 데이터는 네이티브 측에서 직접

[한계 2] 비동기 강제 ─→ 동기 측정이 불가능해 깜빡임 발생
  증상:
    - measure 후 위치 보정 — 첫 프레임 잘못된 위치
    - 키보드 높이 적용 — 입력창이 가렸다 풀림
    - 동적 레이아웃 — 컨테이너가 두 번 그려짐
  완화:
    - onLayout으로 placeholder를 먼저 보이지 않게 처리
    - 측정이 필요 없는 상대 레이아웃(Flexbox)로 우회
    - 절대적 해결은 JSI/Fabric의 동기 호출

[한계 3] 배치 지연 ─→ 잦은 호출의 응답성 저하
  증상:
    - 스크롤 onScroll이 60fps보다 듬성듬성 도착
    - PanResponder 드래그 시 손가락보다 느림
    - Animated 값 업데이트가 native side에 늦게 반영
  완화:
    - useNativeDriver=true로 JS-Native 왕복 제거
    - 이벤트 throttle 적용
    - 동기 호출이 가능한 JSI 기반으로 전환
```

---

## 🔬 내부 동작 원리 — 한계의 메커니즘

### 1. 5ms 배치 지연의 정체

```js
// MessageQueue.js (단순화)
const MIN_TIME_BETWEEN_FLUSHES_MS = 5;

enqueueNativeCall(moduleID, methodID, params, onFail, onSucc) {
  // ... params에 callback ID 추가 ...
  this._queue[0].push(moduleID);
  this._queue[1].push(methodID);
  this._queue[2].push(params);

  const now = Date.now();
  if (global.nativeFlushQueueImmediate &&
      now - this._lastFlush >= MIN_TIME_BETWEEN_FLUSHES_MS) {
    global.nativeFlushQueueImmediate(this._queue);
    this._queue = [[], [], [], this._queue[3] + 1];
    this._lastFlush = now;
  }
  // 5ms 안이면 큐에 쌓아두고 다음 기회에 일괄 전송
}
```

```
5ms가 선택된 이유:
  [1] 60fps의 절반인 30fps에서도 한 프레임 안에 1.5회 통신 가능
  [2] 매번 JSC/JNI 경계 진입이 비싸므로 (30~100μs) 너무 자주 flush 안 됨
  [3] 5ms × 200회 = 1초 — 한 초에 200회 flush로 비교적 부드러움

5ms가 만드는 문제:
  - 측정 결과를 기다리는 동기 작업에 5ms가 무조건 추가됨
  - 60fps 화면에서 16.7ms / (5ms 배치 + 0.5ms 처리 + 5ms 응답) ≈ 1.5
  - 즉 한 프레임에 1.5회 왕복이 한계
```

### 2. 동기 측정이 불가능한 이유

```objc
// RCTUIManager.m (단순화)
RCT_EXPORT_METHOD(measure:(nonnull NSNumber *)reactTag
                  callback:(RCTResponseSenderBlock)callback)
{
  // 이 메서드는 Main 스레드에서 실행되어야 한다 (UIView 접근)
  [self addUIBlock:^(RCTUIManager *uiManager, NSDictionary<NSNumber *, UIView *> *viewRegistry) {
    UIView *view = viewRegistry[reactTag];
    CGRect frame = view.frame;
    // 계산 결과를 callback으로 비동기 반환
    callback(@[@(frame.origin.x), @(frame.origin.y),
               @(frame.size.width), @(frame.size.height)]);
  }];
}
```

```
동기 반환이 불가능한 본질적 이유:
  [1] JS 호출은 JS 스레드 → 큐 → Bridge 스레드 → Main 스레드 큐로 흐름
  [2] Main 스레드의 다음 RunLoop에서야 UIView에 접근 가능
  [3] 결과는 다시 Bridge → JS 스레드의 다음 flush에서 수신
  → JS 입장에서는 결과가 "지금 함수에서 return"되지 못함
  → callback / Promise만 가능

JSI에서는 가능해진 이유:
  - JSI 함수는 JS 스레드에서 직접 C++ 함수를 호출
  - Fabric Shadow Tree는 JS 스레드에서 접근 가능한 C++ 객체
  - 따라서 leaf 측정이 JS 스레드 자체에서 동기 가능
```

### 3. 깜빡임이 발생하는 메커니즘

```
시간축으로 본 측정 후 갱신 시나리오 (Bridge):

  t=0ms    JS: setState({text:'hello'}) — 새 text 결정
  t=0ms    JS: ref.measure(callback) 호출 — 큐에 push
           JS: render() — text 그리지만 풍선 위치는 (0,0)
  t=5ms    [큐 flush] 네이티브에 measure 메시지 도착
  t=8ms    Main 스레드: 다음 RunLoop, view.frame 계산
  t=10ms   결과 큐로 응답 push
  t=15ms   [큐 flush] JS가 callback 수신
  t=15ms   JS: setState({pos: {...}}) — 풍선 위치 갱신
  t=16.7ms 프레임 1 완료 — 풍선이 (0,0)에 있음 ← 깜빡임
  t=33ms   프레임 2 — 풍선이 올바른 위치로 이동 ← 끝

  → 사용자 눈에 "풍선이 잠깐 잘못된 위치에서 점프"
```

### 4. 호출 빈도 vs 응답성

```
한 프레임 (16.7ms) 동안 가능한 Bridge 왕복 수:

  단순 왕복 비용 (작은 페이로드):
    JS enqueue          0.05 ms
    flush 진입          0.1 ms
    네이티브 디스패치    0.2 ms
    응답 enqueue        0.2 ms
    flush 응답          0.2 ms
    JS callback         0.05 ms
    배치 대기 (반)       2.5 ms
    합                  ~3.3 ms / 왕복

  16.7 / 3.3 ≈ 5회 왕복 / 프레임
  단, "다른 작업과 동시에"라면 1~2회로 감소

  PanResponder는 매 프레임 1~2회 왕복이 자연 한계 → 손가락 느낌 지연 발생
```

---

## 💻 실험으로 확인하기

### 실험 1: measure 깜빡임 재현

```jsx
import React, { useState, useRef, useEffect } from 'react';
import { View, Text } from 'react-native';

export default function MeasureBlink() {
  const [count, setCount] = useState(0);
  const textRef = useRef();
  const [bubbleX, setBubbleX] = useState(0);

  useEffect(() => {
    textRef.current.measure((x, y, w) => setBubbleX(x + w + 8));
  }, [count]);

  return (
    <View onTouchEnd={() => setCount(c => c + 1)}>
      <Text ref={textRef}>count: {count}</Text>
      <View style={{
        position: 'absolute', left: bubbleX, top: 0,
        width: 12, height: 12, backgroundColor: 'red',
      }} />
    </View>
  );
}
// 터치할 때마다 빨간 점이 한 프레임 동안 (0,0)에 보였다가 옆으로 이동
// 화면 녹화로 슬로우 재생하면 확인 가능
```

### 실험 2: 큰 페이로드 송수신 시간 측정

```js
// 네이티브 측에 echo 모듈을 만들고 (받은 인자 그대로 콜백)
const sizes = [1, 100, 10_000, 100_000, 1_000_000];
for (const n of sizes) {
  const payload = 'x'.repeat(n);
  const t0 = performance.now();
  await new Promise(res => NativeModules.Echo.run(payload, res));
  const t1 = performance.now();
  console.log(`payload ${n} B: ${(t1 - t0).toFixed(1)} ms`);
}
// 예상 출력:
//   payload 1 B:       0.5 ms
//   payload 100 B:     0.7 ms
//   payload 10000 B:   1.8 ms
//   payload 100000 B:  13.0 ms  ← 1프레임 초과 시작
//   payload 1000000 B: 130.0 ms ← 8프레임 점유
```

### 실험 3: 5ms 배치 지연 직접 관측

```js
// 즉시 호출 후 응답까지의 시간 측정
const t0 = performance.now();
NativeModules.Trivial.noop(() => {
  console.log(`round-trip: ${(performance.now() - t0).toFixed(2)} ms`);
});
// 출력 예: round-trip: 5.3 ms ~ 10.8 ms
// 배치 대기 + 응답 배치 대기 합이 약 5~10ms 사이로 흩어진다
```

### 실험 4: 호출 빈도가 JS 스레드를 얼마나 점유하는지

```js
const counts = [10, 100, 1000, 10000];
for (const n of counts) {
  let acked = 0;
  const t0 = performance.now();
  for (let i = 0; i < n; i++) {
    NativeModules.Trivial.noop(() => { if (++acked === n) {
      console.log(`${n} calls: ${(performance.now() - t0).toFixed(1)} ms`);
    }});
  }
}
// 예상 출력:
//   10 calls:    8 ms
//   100 calls:   25 ms
//   1000 calls:  180 ms
//   10000 calls: 1500 ms  ← 1.5초간 JS 스레드 점유
```

---

## 📊 측정

```
세 한계의 정량 (iPhone 12, RN 0.68, JSC)

[한계 1] 직렬화 비용
  16 B  payload : 0.3 ms / call
  1 KB  payload : 0.5 ms
  100 KB payload: 12 ms     (60fps 1프레임 = 16.7ms의 72%)
  1 MB  payload : 130 ms    (약 8프레임 점유)

[한계 2] 비동기 강제 — measure 1회 비용
  Bridge: 약 11ms (요청 + Main 스레드 RunLoop + 응답)
  JSI   : 약 0.05ms (JS 스레드에서 Shadow Tree 직접 조회)
  → Bridge는 측정 1회에 항상 한 프레임이 비어버림

[한계 3] 배치 지연
  최소 round-trip: 5ms (배치 대기 + 응답 배치 대기 평균)
  실측 round-trip: 5~11ms (작은 호출 기준)
  60fps 한 프레임에 가능한 왕복: 1~2회 (다른 작업 병행 시)

세 한계의 결합 예시:
  PanResponder 드래그 시:
    매 프레임 onMove → measure → setState → render
    각 1회 왕복 5ms × 2 = 10ms / 프레임
    → 남은 6ms로 React 재조정 + 다른 JS 작업
    → 빠른 드래그 시 손가락보다 1~2프레임 지연 명확

스크롤 동기화 시:
    onScroll throttled 16ms로 받음
    동기화할 다른 뷰 update 1회 왕복 5~10ms
    → 16ms 안에 들어오기 빠듯 → 종종 한 프레임 늦음
```

---

## 🤔 트레이드오프

```
Bridge의 한계를 알고도 RN이 유지된 이유:

✅ 한계에도 불구하고 가치 있는 이유
  - 대부분의 RN 앱은 호출 빈도가 낮음 (사용자 입력당 N회)
  - 폼·리스트·내비게이션 위주의 앱은 한계가 드러나지 않음
  - 디버깅 가능성 + 핫리로딩 + JS의 빠른 개발 사이클이 더 큰 이득
  - 네이티브 측에 작업을 위임하면(useNativeDriver, FlatList의 windowing) 한계 회피 가능

❌ 한계가 드러나는 사용처
  - 실시간 카메라 처리 (60fps 프레임 가공)
  - 복잡한 제스처 (지도 핀치/패닝, 차트 줌)
  - 화려한 트랜지션 (각 프레임 측정 후 보정)
  - 큰 리스트 가상화 (windowing 빈도 높음)
  - 차트·게임 (모든 픽셀 JS 제어)
  → 이런 시나리오들이 New Architecture 필요성의 모티브

언제 Bridge가 충분한가:
  - "사용자 인터랙션 → 짧은 처리 → 화면 갱신" 패턴
  - 페이로드 < 10KB, 빈도 < 60Hz
  - 동기 측정이 필요 없는 레이아웃

언제 Bridge가 한계인가:
  - 60Hz 이상 빈도의 통신 (제스처, 애니메이션)
  - 동기 측정 결과를 다음 렌더에 써야 하는 경우
  - 100KB 이상의 페이로드를 자주 주고받는 경우
  → 정확히 이 세 가지가 JSI·Fabric·TurboModules가 해결하는 문제
```

---

## 📌 핵심 정리

```
세 가지 본질적 한계
  [1] 직렬화 비용     — 페이로드 크기에 O(n)
  [2] 비동기 강제      — 동기 반환 불가, 동기 측정 불가
  [3] 배치 지연        — 5ms 평균, 최대 10ms 왕복

세 한계는 결합된다
  큰 페이로드 + 잦은 호출 + 동기 측정 요구 = 절대 못 푼다
  하나만 약화시켜도(작은 페이로드, 낮은 빈도) 견딜 만함

5ms 배치 지연의 정체
  MIN_TIME_BETWEEN_FLUSHES_MS = 5
  60fps 화면 안에서 1~2회 왕복 가능한 수준
  더 짧게 하면 JSC/JNI 경계 진입비가 가시화됨

동기 측정 불가의 결과
  measure 후 위치 보정 시 한 프레임 깜빡임
  키보드 높이 적용 시 한 프레임 가림
  대안: onLayout, Flexbox 상대 위치, JSI/Fabric 마이그레이션

한계의 회피 패턴 (Bridge 위에서 가능한 것)
  useNativeDriver=true  — Animated를 네이티브에서 실행
  FlatList windowing    — 큰 리스트의 통신 빈도 감소
  네이티브 측 작업 위임   — 무거운 가공을 NativeModule 내부에서
  이벤트 throttle        — 호출 빈도 직접 제한

본질적 해결의 방향
  JSI: 직렬화 제거 + 동기 호출
  Fabric: 동기 측정 + C++ Shadow Tree
  TurboModules: 지연 로딩 + 직접 호출
  Hermes: 시작 비용 별도 해결

다음 챕터 예고
  04 → 3스레드 사이를 메시지가 흐르는 흐름 추적
  05 → 스크롤·제스처·애니메이션 끊김의 구체적 시나리오
```

---

## 🤔 생각해볼 문제

**Q1.** RN 0.68 시점에 `MIN_TIME_BETWEEN_FLUSHES_MS`를 5ms에서 1ms로 줄였다면 응답성은 좋아졌을까? 어떤 새로운 문제가 생겼을까?

**Q2.** "동기 측정이 불가능하다"는 한계를 회피하기 위해 RN은 어떤 패턴들을 권장했는가? 그 패턴들이 왜 본질적 해결이 될 수 없는가?

**Q3.** 같은 코드(예: Animated 트랜지션)가 Bridge에서는 끊기다가 JSI에서는 부드러워진다. 세 한계 중 어느 것의 제거가 가장 큰 역할을 했는가? 만약 직렬화만 제거하고 비동기는 유지했다면 차이가 있었을까?

> 💡 **해설**
>
> **Q1.** 1ms로 줄이면 한 프레임당 왕복 수가 산술적으로 5회 → 16회로 늘어난다. 단순 계산으로는 응답성이 3배 좋아질 것 같다. 그러나 실제로는 [1] 매 flush마다 JSC/JNI 경계 진입(약 50~100μs)이 5배 자주 발생해 그 자체로 5ms/sec를 잡아먹음, [2] 작은 호출 묶음을 5번 분할 전송하면 JSON 인코더의 진입비가 5배가 되고, 페이로드의 헤더(`[[],[],[],n]`)도 5배 중복, [3] 네이티브 측에서 작업 분산도가 너무 잦아져 메인 스레드 RunLoop가 작업을 더 자주 깨워야 함. 결과적으로 throughput은 떨어지고, latency도 미세하게만 개선되거나 오히려 나빠진다. 5ms는 실제 측정에 기반한 균형점이었다. 진짜 해결은 배치 윈도우 자체를 제거하는 JSI(즉시 동기 호출)다.
>
> **Q2.** RN은 동기 측정 불가를 회피하기 위해 [1] `onLayout` 이벤트로 측정값을 React 트리에 끌어와 다음 렌더에 사용, [2] `useNativeDriver=true`로 Animated의 매 프레임 JS 왕복을 제거, [3] `useNativeProps`(Animated.View 등)으로 props 변경을 네이티브에서 직접 처리, [4] Flexbox 상대 좌표로 절대 측정을 회피하는 패턴을 권장했다. 그러나 이들은 우회일 뿐 본질적 해결이 아니다. 이유는 [1] onLayout도 결국 한 번의 렌더 후에야 도착하므로 첫 프레임은 잘못된 상태로 그려짐, [2] useNativeDriver는 transform/opacity 같은 일부 속성만 지원, [3] 레이아웃·측정·이벤트가 결합된 복잡한 인터랙션은 결국 JS-Native 왕복이 필요. 본질적 해결은 동기 호출이 가능한 JSI와 Shadow Tree가 JS 스레드에서 접근 가능한 Fabric이다.
>
> **Q3.** Animated 같은 시나리오에서 가장 큰 변화는 "비동기 강제 해제"와 "배치 지연 제거"의 결합이다. 직렬화 비용만 제거하고 비동기를 유지했다면(가설), 한 호출당 0.3ms → 0.003ms로 빨라져 호출 수가 많은 경우는 큰 도움이 되지만, 여전히 measure→setState→render 체인 안에 5ms 배치 대기가 끼어든다. 따라서 동기 측정 필요한 시나리오는 여전히 한 프레임 깜빡임을 겪는다. 반대로 비동기만 해제하고 직렬화는 유지하면 단일 호출은 동기로 처리되지만, 페이로드 큰 호출에서 JS 스레드가 직렬화로 막힌다(드물게 안전성 위반 가능). 결과적으로 세 가지가 동시에 해결되어야 부드러운 시나리오가 보장된다. 그리고 그 셋의 동시 해결이 곧 JSI의 본질이다 — JSI는 직렬화 없이 동기로 호출하는 단일 메커니즘이다.

---

<div align="center">

**[⬅️ 이전: 직렬화 통신](./02-serialized-communication.md)** | **[다음: 3스레드 흐름 ➡️](./04-three-thread-flow.md)**

</div>
