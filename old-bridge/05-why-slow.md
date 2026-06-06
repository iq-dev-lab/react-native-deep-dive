# 왜 느린가 — 스크롤·제스처·애니메이션이 끊기는 시나리오

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- ScrollView의 `onScroll`이 왜 60Hz에 못 미치는가? 어디서 손실되는가?
- PanResponder의 손가락 지연은 정확히 어느 단계에서 누적되는가?
- Animated의 `useNativeDriver`가 왜 필요한가? JS 측 업데이트와 무엇이 다른가?
- "통신량이 많으면 느려진다"의 정량적 관계는?
- 같은 화면을 native 코드로 짜면 RN과 비교해 얼마나 빨라지는가?

---

## 🔍 왜 이게 존재하는가

### 문제: 매 프레임의 인터랙션이 Bridge의 한계와 정면충돌한다

```
스크롤·제스처·애니메이션의 공통 요구사항:
  [1] 매 프레임 측정 (현재 위치, 속도)
  [2] 매 프레임 업데이트 (다른 뷰 위치, transform)
  [3] 사용자 입력에 즉시 반응 (수 ms 이내)

이 요구가 Bridge의 한계와 만나면:
  매 프레임 측정 = 매 프레임 JS↔네이티브 왕복
  16.7ms / (5ms 배치 + 5ms 응답) ≈ 1.5회 왕복 한계
  60fps 가속도 + 동기 측정 = 본질적으로 불가능

  → 사용자 경험 저하의 명확한 원인
```

```jsx
// 시나리오 — 스크롤 위치에 따라 헤더가 페이드
function Screen() {
  const [opacity, setOpacity] = useState(1);

  return (
    <View>
      <View style={[styles.header, { opacity }]}>
        <Text>Header</Text>
      </View>
      <ScrollView
        onScroll={(e) => {
          // 스크롤 위치에 따라 헤더 투명도 계산
          const y = e.nativeEvent.contentOffset.y;
          setOpacity(Math.max(0, 1 - y / 200));
        }}
        scrollEventThrottle={16}
      >
        {/* 긴 콘텐츠 */}
      </ScrollView>
    </View>
  );
}
// 문제:
//   [1] onScroll이 16ms 간격으로 도착하길 원함 (60fps)
//   [2] 실제로는 30~50ms 간격 (스크롤 동안 종종 끊김)
//   [3] setState → 재조정 → header 업데이트가 다음 프레임에 적용
//   → 헤더가 스크롤에 한 박자 늦게 따라온다
```

---

## 😱 잘못된 이해

### Before: "scrollEventThrottle만 낮추면 부드러워진다"

```jsx
// ❌ 잘못된 이해
<ScrollView scrollEventThrottle={1} ... />
// "throttle을 1ms로 하면 매 프레임 받을 수 있다"

// ✅ 실제:
// scrollEventThrottle은 native 측에서 onScroll 이벤트를 emit하는 최소 간격일 뿐.
// 실제 JS 측에 도달하기 위해 거치는 단계:
//   [1] Main 스레드: 스크롤 이벤트 발생
//   [2] EventDispatcher → Bridge 큐로
//   [3] 5ms 배치 후 JS 스레드에 도착
//   [4] onScroll 핸들러 실행 → setState
//   [5] 재조정 → Bridge → Shadow → Main
// throttle=1이라도 위 단계가 합쳐 8~15ms 소요
// → 60fps 동기화는 본질적으로 어려움
```

### Before: "Animated는 그냥 setState보다 빠른 React Hook"

```js
// ❌ 잘못된 이해
const fade = useRef(new Animated.Value(0)).current;
Animated.timing(fade, { toValue: 1, duration: 300 }).start();
// "Animated는 단순히 setState를 최적화한 것"

// ✅ 실제:
// 기본 Animated는 JS 측에서 매 프레임 값을 계산하고
// setNativeProps로 네이티브 측에 전송 — 이것도 Bridge 통신
// duration=300이면 60fps * 0.3 = 18회 Bridge 호출
// useNativeDriver=true이면:
//   - 애니메이션 정의를 한 번에 native로 보냄
//   - 매 프레임 값 계산을 native가 직접 수행
//   - JS 스레드는 더 이상 개입하지 않음 → JS가 막혀도 부드러움
```

### Before: "Bridge가 느린 게 모든 원인"

```js
// ❌ 잘못된 이해
// "RN이 느린 건 Bridge 때문이다. JSI로 바꾸면 다 해결된다"

// ✅ 실제:
// Bridge가 큰 원인이지만 단일 원인은 아니다:
//   - JS 엔진 자체의 속도 (Hermes/JSC)
//   - React 재조정 알고리즘의 비용
//   - Yoga 레이아웃 계산
//   - 큰 리스트의 뷰 재생성 오버헤드
//   - 이미지 디코딩/메모리
// JSI는 통신 비용을 거의 0으로 만들지만 위 다른 원인은 그대로다.
// 따라서 New Architecture = JSI + Fabric + TurboModules + Hermes의 결합 효과.
```

---

## ✨ 올바른 이해와 패턴

### After: 인터랙션이 느린 이유는 시나리오별로 다르다

```
시나리오 1: 스크롤 동기화 (onScroll → 다른 뷰 업데이트)
  병목 단계:
    [1] Main → JS 이벤트 점프 (~0.5ms)
    [2] JS 재조정 + setState (~2~5ms)
    [3] JS → Shadow → Main 업데이트 (~5~7ms)
  총 ~8~13ms / 이벤트
  60fps 16.7ms 안에 들어가지만 다른 작업 병행 시 종종 초과
  → 한 프레임 늦은 동기화로 보임

시나리오 2: 제스처 (PanResponder)
  병목 단계:
    [1] 매 손가락 이동마다 onMove
    [2] JS에서 translate 계산
    [3] setNativeProps 또는 setState로 위치 갱신
  매 프레임 두 번의 Bridge 왕복 → 5fps 떨어짐 흔함
  → 손가락보다 1~2프레임 늦게 따라오는 느낌

시나리오 3: 애니메이션 (Animated 기본값)
  병목 단계:
    매 프레임 JS가 값 계산 → 네이티브에 setNativeProps
    300ms 페이드면 18회 호출
  JS 스레드가 다른 일로 바쁘면 프레임 드롭
  → 끊김

해결책: useNativeDriver=true
  애니메이션 명세를 한 번 네이티브에 등록
  값 계산을 네이티브가 직접 수행
  Bridge 통신 0회 → JS 스레드와 독립
```

### After: 각 시나리오의 회피 패턴

```jsx
// 패턴 1: 스크롤 동기화 — Animated.event + useNativeDriver
function Header() {
  const scrollY = useRef(new Animated.Value(0)).current;
  const opacity = scrollY.interpolate({
    inputRange: [0, 200],
    outputRange: [1, 0],
  });

  return (
    <View>
      <Animated.View style={[styles.header, { opacity }]}>
        <Text>Header</Text>
      </Animated.View>
      <Animated.ScrollView
        onScroll={Animated.event(
          [{ nativeEvent: { contentOffset: { y: scrollY } } }],
          { useNativeDriver: true }
        )}
        scrollEventThrottle={16}
      >
        {/* 콘텐츠 */}
      </Animated.ScrollView>
    </View>
  );
}
// 이제 스크롤 → Animated.Value 갱신 → opacity 적용 전부 native에서
// JS 스레드 개입 0 → 완벽한 60fps
```

```jsx
// 패턴 2: 제스처 — react-native-gesture-handler + Reanimated
import { GestureDetector, Gesture } from 'react-native-gesture-handler';
import Animated, { useSharedValue, useAnimatedStyle } from 'react-native-reanimated';

function DraggableBox() {
  const translateX = useSharedValue(0);
  const translateY = useSharedValue(0);

  const pan = Gesture.Pan()
    .onUpdate((e) => {
      // 이 콜백은 JS 스레드가 아닌 UI 스레드(Reanimated worklet)에서 실행
      translateX.value = e.translationX;
      translateY.value = e.translationY;
    });

  const style = useAnimatedStyle(() => ({
    transform: [
      { translateX: translateX.value },
      { translateY: translateY.value },
    ],
  }));

  return (
    <GestureDetector gesture={pan}>
      <Animated.View style={[styles.box, style]} />
    </GestureDetector>
  );
}
// 손가락 이동 → UI 스레드의 worklet → 즉시 transform
// Bridge 통신 0 → 손가락 따라가는 느낌
```

---

## 🔬 내부 동작 원리 — 끊김이 발생하는 메커니즘

### 1. 스크롤 동기화의 실제 흐름

```
60fps 스크롤 중 onScroll → setState 흐름:

t=0    [Main]  스크롤 1px 이동 → onScroll 이벤트 생성
t=0.5  [Main]  EventDispatcher → Bridge 큐 push
t=3    [JS]   5ms 배치 후 onScroll 수신
              setOpacity 호출 → 새 state
t=6    [JS]   React 재조정 → updateView 메시지 생성
t=9    [Shadow] updateView 수신 → Yoga 레이아웃
t=11   [Main]  UIBlock 실행 → opacity 적용
t=16.7 [Main]  V-Sync — 새 프레임 표시

다음 스크롤 이벤트(t=16.7에 발생)는:
t=16.7 → t=33.4까지의 사이클이 같은 패턴 반복

문제:
  scrollEventThrottle=16ms → 16ms마다 emit
  그러나 다음 setState가 적용되는 데 ~17ms
  → 매 이벤트가 다음 프레임에 간신히 적용
  → 한 번이라도 JS 재조정이 길어지면 한 프레임 드롭
```

### 2. PanResponder가 손가락보다 늦는 메커니즘

```objc
// RCTTouchHandler.m — Main 스레드
- (void)touchesMoved:(NSSet<UITouch *> *)touches withEvent:(UIEvent *)event {
  // 손가락 이동 즉시 발생
  [_eventDispatcher sendInputEventWithName:@"touchMove" body:touchInfo];
}
```

```js
// PanResponder.js — JS 스레드
const responder = PanResponder.create({
  onPanResponderMove: (evt, gestureState) => {
    // gestureState.dx, dy로 위치 계산
    this.box.setNativeProps({
      style: { transform: [{ translateX: gestureState.dx }] }
    });
  },
});
```

```
손가락이 100px 이동하는 동안:
  t=0      손가락 (100, 200) 위치 감지
  t=0.5    Main → Bridge 큐
  t=3      JS: onPanResponderMove 호출, setNativeProps
  t=6      JS → Bridge → Shadow
  t=9      Shadow → Main 큐
  t=12     Main: 박스 transform 적용
  t=16.7   화면에 반영

손가락이 t=0에 (100,200), t=16.7에 (110,210)이라면:
  박스는 t=16.7에 (100,200)로 그려짐 → 10px 뒤처짐
  사용자 눈에는 "박스가 손가락을 1프레임 늦게 따라옴"

이 지연은 누적되지 않지만 매 프레임 일정한 지연으로 인지된다.
빠른 드래그에서는 2~3프레임 지연도 흔함.
```

### 3. Animated.timing이 끊기는 이유

```js
// Animated 기본 동작 (useNativeDriver=false)
Animated.timing(fade, { toValue: 1, duration: 300 }).start();

// 내부:
//   매 프레임 JS가 현재 진행 비율을 계산
//   easing 함수 적용 → 새 값
//   setNativeProps({ opacity: 새값 }) 호출 → Bridge 통신
//   18회 호출 (300ms / 16.7ms)
```

```
JS 스레드가 다른 작업으로 바쁘면:
  프레임 5에서 JS가 막힘
  프레임 5의 setNativeProps 미발송
  화면은 프레임 4의 opacity 유지 → 끊김 인지

useNativeDriver=true 일 때:
  애니메이션 정의 한 번만 Bridge로 전달
  네이티브가 매 프레임 직접 opacity 계산·적용
  JS가 막혀도 60fps 유지
  단점: 일부 속성(width/height 등 레이아웃 영향)에는 못 씀
```

### 4. useNativeDriver가 가능한 속성과 그 이유

```
useNativeDriver=true 가능:
  opacity, transform (translate, scale, rotate)
  → 이 속성들은 GPU의 컴포지터 단계에서 직접 적용 가능
  → 레이아웃 재계산 불필요
  → 네이티브 측이 단독으로 처리 가능

useNativeDriver=true 불가:
  width, height, padding, margin, flex, top, left
  → 이 속성들은 레이아웃(Yoga) 재계산을 트리거
  → Yoga는 Shadow 스레드에서 돌고 결과를 Main에 전달해야 함
  → 매 프레임 두 스레드 협조 필요 → 네이티브 단독 불가
  → 결국 JS가 관여해야 함

이 한계가 곧:
  "왜 RN에서 width 애니메이션은 끊기는가"
  의 정확한 답.

New Architecture(Fabric)는 Shadow Tree가 더 가벼워지고
JS 스레드에서 직접 접근 가능해져 일부 한계가 완화된다.
```

---

## 💻 실험으로 확인하기

### 실험 1: scrollEventThrottle이 도달하는 실제 빈도 측정

```jsx
function ScrollMeasure() {
  const lastT = useRef(performance.now());
  const intervals = useRef([]);

  return (
    <ScrollView
      scrollEventThrottle={1}  // 가능한 최대로
      onScroll={() => {
        const now = performance.now();
        intervals.current.push(now - lastT.current);
        lastT.current = now;
        if (intervals.current.length === 100) {
          const avg = intervals.current.reduce((a,b) => a+b) / 100;
          console.log(`avg interval: ${avg.toFixed(1)} ms`);
          intervals.current = [];
        }
      }}
    >
      {/* 긴 콘텐츠 */}
    </ScrollView>
  );
}
// 예상 출력:
//   avg interval: 21.4 ms   ← 60fps(16.7ms)에 못 미침
//   특히 부하 시 50ms 이상 끊김 발생
```

### 실험 2: useNativeDriver on/off의 fps 비교

```jsx
function FadeTest({ useNative }) {
  const fade = useRef(new Animated.Value(0)).current;
  useEffect(() => {
    Animated.loop(
      Animated.sequence([
        Animated.timing(fade, { toValue: 1, duration: 1000, useNativeDriver: useNative }),
        Animated.timing(fade, { toValue: 0, duration: 1000, useNativeDriver: useNative }),
      ])
    ).start();
  }, []);

  // JS 스레드를 의도적으로 부하
  useEffect(() => {
    const id = setInterval(() => {
      const t = performance.now();
      while (performance.now() - t < 8) {} // 매 100ms마다 8ms 부하
    }, 100);
    return () => clearInterval(id);
  }, []);

  return <Animated.View style={{ opacity: fade, ... }} />;
}

// useNative=false: 페이드가 끊김 (JS 부하 때문)
// useNative=true : 페이드가 부드러움 (JS 부하 무관)
```

### 실험 3: PanResponder의 지연 시각화

```jsx
function DragWithMarker() {
  const [pos, setPos] = useState({ x: 0, y: 0 });
  const [finger, setFinger] = useState({ x: 0, y: 0 });
  const responder = useMemo(() => PanResponder.create({
    onStartShouldSetPanResponder: () => true,
    onPanResponderMove: (e, g) => {
      setFinger({ x: g.moveX, y: g.moveY });
      setTimeout(() => setPos({ x: g.moveX, y: g.moveY }), 0);
    },
  }), []);

  return (
    <View {...responder.panHandlers} style={{ flex:1 }}>
      <View style={[styles.dot, { left: pos.x, top: pos.y, backgroundColor:'red' }]} />
      <View style={[styles.dot, { left: finger.x, top: finger.y, backgroundColor:'blue' }]} />
    </View>
  );
}
// 빨간 점(box)가 파란 점(finger 위치 setState)보다 한 프레임 더 늦음 — 시각적으로 보임
```

### 실험 4: Bridge 호출 빈도와 fps 관계

```jsx
function StressBridge({ rate }) {
  useEffect(() => {
    const id = setInterval(() => {
      for (let i = 0; i < rate; i++) {
        NativeModules.Trivial.noop(() => {});
      }
    }, 1000);
    return () => clearInterval(id);
  }, [rate]);

  return <SomeAnimatedScreen />;
}

// rate=100: fps 유지
// rate=1000: fps 50대로 떨어짐
// rate=10000: fps 20대로 떨어짐, 화면 끊김 시각화
```

---

## 📊 측정

```
시나리오별 정량 (iPhone 12, RN 0.68, JSC)

스크롤 onScroll 도달 빈도:
  scrollEventThrottle=16 (이론 60Hz):
    실제 평균    : 24~30 Hz (간격 35~42 ms)
    부하 시      : 10~15 Hz (간격 70~100 ms)
  setState 적용까지 추가 지연: ~10 ms

PanResponder 손가락 지연:
  정상 부하   : 1 프레임 (~17 ms)
  중간 부하   : 2 프레임 (~33 ms)
  높은 부하   : 3~4 프레임 (~50~70 ms)

Animated.timing 끊김 (useNativeDriver=false, 1초 페이드):
  무부하      : 60 fps 유지
  setInterval 8ms 부하: 평균 45 fps (드롭 25%)
  setInterval 12ms 부하: 평균 30 fps (드롭 50%)

useNativeDriver=true 같은 조건:
  무부하/부하 무관 : 60 fps 유지

Bridge 호출 빈도 vs fps:
  100 calls/sec   : 60 fps (영향 없음)
  500 calls/sec   : 58 fps
  1,000 calls/sec : 50 fps
  5,000 calls/sec : 35 fps
  10,000 calls/sec: 18 fps (심한 끊김)

native 코드 대비 RN의 인터랙션 지연:
  네이티브 swipe : ~5 ms (Main 스레드 직접)
  RN swipe      : ~20 ms (Bridge 왕복)
  → 약 4배 차이. 사용자 인지 임계점(50ms)과의 관계에서 RN은 한계가 가까움
```

---

## 🤔 트레이드오프

```
Bridge의 한계 위에서 RN 앱이 부드러울 수 있는 이유:

✅ 대부분의 인터랙션은 Bridge 한계 안에 들어옴
  - 버튼 탭, 폼 입력, 페이지 전환 → 한 프레임 안에 충분
  - 큰 리스트도 windowing으로 통신량 제어
  - 정적인 UI는 한 번 렌더 후 통신이 거의 없음

✅ 회피 패턴이 잘 정립됨
  - useNativeDriver, Reanimated, gesture-handler
  - InteractionManager.runAfterInteractions로 무거운 작업 지연
  - FlatList의 windowSize, getItemLayout으로 리스트 최적화
  - 이미지 캐싱, FastImage 등으로 디코딩 비용 분산

❌ 회피로도 안 되는 경계
  - 매 프레임 측정 + 보정이 필요한 복잡한 인터랙션
  - 60fps 이상 빈도의 입력(고주사율 디스플레이)
  - 실시간 영상/오디오 처리

언제 RN(Bridge)으로 충분한가:
  - 일반 비즈니스 앱 (대부분의 카테고리)
  - 인터랙션이 한 번에 한 작업
  - 페이지당 데이터 < 100KB

언제 RN 한계인가:
  - 게임, 차트 인터랙션, 카메라 후처리
  - 120Hz/144Hz 디스플레이 활용
  - 고정된 화면 외 모든 곳에 애니메이션
  → New Architecture가 이 경계를 넓힌다
```

---

## 📌 핵심 정리

```
세 가지 대표 시나리오와 병목

[스크롤 동기화]
  onScroll 도달 빈도: 이론 60Hz, 실제 30Hz
  setState 적용까지: ~10ms 추가
  결과: 한 박자 늦은 동기화
  해결: Animated.event + useNativeDriver

[제스처 (PanResponder)]
  손가락 지연: 1~3 프레임
  매 프레임 Bridge 왕복이 누적
  해결: react-native-gesture-handler + Reanimated worklet

[애니메이션 (Animated)]
  매 프레임 JS가 값 계산 → setNativeProps
  JS 부하 시 끊김
  해결: useNativeDriver=true (transform, opacity 한정)

useNativeDriver의 가능/불가 경계
  가능: opacity, transform → GPU 컴포지터 단계에서 처리
  불가: width, height, top, left → Yoga 재계산 필요

Bridge 호출 빈도가 fps에 미치는 영향
  100 calls/sec  → 영향 없음
  1000 calls/sec → 60→50 fps
  10000 calls/sec→ 20fps 이하

본질적 해결의 방향
  JSI: 직렬화·배치 지연 제거 → Bridge 통신비를 ~0으로
  Fabric: 동기 측정 → 매 프레임 측정·보정이 한 프레임에 끝남
  TurboModules: 지연 로딩 + 동기 호출 → 시작·실행 모두 개선
  Hermes: JS 자체 실행을 가볍게 → 다른 작업 여유 증가

회피 패턴의 본질
  "Bridge 호출 빈도를 0에 가깝게"
  - useNativeDriver = JS↔Native 매 프레임 통신 제거
  - Reanimated worklet = JS 대신 native 측에서 콜백 실행
  - FlatList windowing = 보이는 화면만 JS 측에서 관리
  → 모두 "Bridge를 가능한 한 거치지 마라"는 같은 처방

핵심 통찰
  RN의 끊김은 통신량의 함수다.
  통신을 줄이면 부드러워지고, 늘리면 끊긴다.
  New Architecture는 통신 자체를 가볍게 만든다.
```

---

## 🤔 생각해볼 문제

**Q1.** "Reanimated의 worklet은 JS 스레드가 아닌 UI 스레드에서 실행된다"는 말은 어떤 의미인가? 일반 JS 함수처럼 보이는데 어떻게 다른 스레드에서 실행되는가?

**Q2.** useNativeDriver는 `transform`은 지원하지만 `top/left`는 지원하지 않는다. 두 속성이 시각적으로는 비슷한 효과(요소 이동)를 내는데도 이런 차이가 생기는 이유는 무엇인가?

**Q3.** "Bridge가 느린 이유는 직렬화 + 비동기 + 배치"라고 했다. 그런데 같은 코드를 native 코드로 짜도 메인 스레드에서 무거운 React 같은 계산을 하면 fps가 떨어진다. RN의 본질적 한계와 단순히 "프레임 예산 부족"은 어떻게 구분되는가?

> 💡 **해설**
>
> **Q1.** Reanimated의 worklet은 빌드 타임 / 런타임에 특수 처리를 거치는 JavaScript 함수다. `'worklet'` 지시자가 붙은 함수는 Reanimated가 Babel 플러그인으로 추출해 별도의 JS 런타임(UI 스레드 위에 있는 또 하나의 JavaScript 컨텍스트)에 복사한다. UI 스레드는 별도의 JSCRuntime/HermesRuntime 인스턴스를 가지고, worklet은 그 런타임에서 실행되므로 JS 스레드의 React 코드와 완전히 격리된다. 또한 capture된 변수(shared value 등)는 JSI를 통해 두 런타임 사이에서 안전하게 접근 가능하다. 결과: worklet은 매 프레임 UI 스레드에서 직접 실행되어 Bridge 왕복이 없고, JS 스레드가 막혀도 영향받지 않는다. "같은 JS 코드처럼 보이는데 다른 스레드에서 동작"의 정체는 두 개의 격리된 JS 런타임이다.
>
> **Q2.** `transform`은 GPU 컴포지터 단계에서 행렬 곱셈으로 적용된다. 뷰의 픽셀 위치는 그대로지만 합성 시점에 변환된다. 따라서 레이아웃(Yoga)이나 그리기(painting) 단계를 거치지 않고 마지막 컴포지팅 단계에서만 변경되며, 네이티브 컴포지터가 단독으로 처리할 수 있다. 반면 `top/left`는 뷰의 frame.origin 자체를 바꾼다. 이는 [1] Yoga 트리에서 절대 좌표 갱신, [2] 형제 뷰들의 z-order 재계산 영향 가능, [3] 자식 뷰의 frame 재계산, [4] 그리기 트리에서 dirty rect 다시 계산을 요구한다. 즉 transform은 "합성만 바꿈", top/left는 "레이아웃을 바꿈"이다. RN에서 Yoga는 Shadow 스레드에 있고 JS의 참여가 필요하므로 native 측 단독 처리가 불가능하다. 이 본질적 차이가 useNativeDriver 지원 여부를 갈랐다.
>
> **Q3.** 두 가지를 구분하는 기준은 "원인이 어디에 있는가"다. RN의 본질적 한계는 통신 구조에 있다 — 같은 React 코드를 더 빠른 머신에서 돌려도 Bridge가 5ms 배치를 갖는 한 매 프레임 측정+보정이 불가능하다. 반면 프레임 예산 부족은 머신·코드의 함수다 — 더 빠른 CPU, 더 단순한 컴포넌트 트리, 더 적은 props로 줄일 수 있다. 구분의 단서: [1] React 재조정 시간을 React Profiler로 측정. 그게 5ms 미만인데 화면이 끊기면 통신 구조의 문제, 10ms 이상이면 코드의 문제, [2] useNativeDriver/Reanimated로 우회한 시나리오가 여전히 끊긴다면 통신 외 원인, [3] 같은 화면을 네이티브로 짜본 후 비교. 네이티브에서도 끊긴다면 알고리즘 문제, 부드럽다면 RN 한계. 본질적 한계와 코드/머신 한계를 구분해야 올바른 처방(코드 최적화 vs New Architecture 마이그레이션)이 나온다. 단순히 "RN이 느려서"라고 결론짓는 것은 대개 진단 부족이다.

---

<div align="center">

**[⬅️ 이전: 3스레드 흐름](./04-three-thread-flow.md)** | **[홈으로 🏠](../README.md)**

</div>
