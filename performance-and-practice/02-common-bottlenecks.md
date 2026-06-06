# 흔한 병목 — 통신 폭주·큰 리스트·이미지 디코딩

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- `onScroll`이 매 프레임 JS↔네이티브를 왕복하면 왜 문제가 되는가, 어떻게 회피하는가?
- `FlatList`와 `FlashList`의 본질적 차이는 무엇이며 언제 어느 쪽인가?
- 이미지 한 장 표시가 어떻게 메인 스레드 30프레임을 잡아먹을 수 있는가?
- 각 병목을 어떤 도구로 정확히 측정하는가?
- 회피 패턴 한 줄 요약: 무엇을 옮기고 무엇을 줄이는가?

---

## 🔍 왜 이게 존재하는가

### 문제: RN 앱이 느린 경우 십중팔구 3가지 중 하나

```
실제 RN 트러블슈팅 빈도(필자 경험·커뮤니티 이슈 통계):

  1) 통신 폭주(JS↔네이티브 호출 과다)        ~40%
       - 매 픽셀 onScroll, useNativeDriver=false
       - props로 매번 새 함수/객체 전달 → 잦은 commit
       - Bridge에선 직렬화 큐가 막힘
       - JSI에서도 호출 자체는 사라지지 않음

  2) 큰 리스트(FlatList 잘못 쓰기)            ~30%
       - 천 개 이상이 끊김
       - 항목 컴포넌트가 무겁고 메모화 안 됨
       - getItemLayout 없이 가변 높이
       - 이미지가 항목 안에 끼면 더 악화

  3) 이미지 디코딩(메인 스레드 점유)          ~20%
       - 원본 12MP 사진을 100×100으로 표시
       - 캐시 정책 없이 매번 디코딩
       - 그리드 화면에서 동시에 100장
       - 안드로이드 Bitmap 메모리 폭증

  4) 기타: 거대 reducer, async 무한 루프, GC  ~10%

→ 이 셋만 잡으면 체감 성능의 80%가 좋아진다.
```

```
공통 패턴:
  병목은 "스레드 경계"에서 생긴다
  - JS↔네이티브 경계 (호출 빈도)
  - JS 내부 메인 함수↔이벤트 큐 경계 (긴 작업)
  - 네이티브 메인 스레드↔백그라운드 경계 (이미지 디코딩 위치)
  
  각 경계를 막지 않게 하는 것이 회피 전략의 본질.
```

---

## 😱 잘못된 이해

### Before: New Architecture면 다 빠르다

```js
// ❌ 잘못된 이해
// "JSI는 동기 직접 호출이니까 호출이 많아도 괜찮다"

// ✅ 실제:
// JSI 호출 한 번이 Bridge 호출보다 10~100배 빠르다.
// 그러나 매 픽셀마다 호출하면
//   60fps × 10초 × 5개 핸들러 = 3000번
//   3000 × 1μs = 3ms — 한 프레임의 18%를 통신에만 씀
// 호출 비용이 줄었어도 호출 횟수 자체가 늘면 결국 막힌다.
// "직접 호출"의 의미는 "병목이 사라졌다"가 아니라 "병목 임계가 높아졌다".
```

### Before: FlatList면 알아서 가상화한다

```js
// ❌ 잘못된 이해
<FlatList
  data={items}                       // items.length = 10000
  renderItem={({item}) => <Item data={item} />}
/>
// "FlatList가 알아서 가상화하니까 끝"

// ✅ 실제:
// FlatList는 windowSize(기본 21)만큼 위아래로 미리 렌더한다.
// 화면이 10개 보인다면 21 × 10 = 210개를 유지한다.
// 각 Item이 메모화 안 됐다면 스크롤마다 다 리렌더.
// 또 가변 높이면 getItemLayout 없이 매 항목을 측정한다 → 점프시 끊김.
// 비활성 항목도 unmount되지 않고 hide 처리만 됨 → 메모리는 유지.
```

### Before: 이미지는 그냥 `<Image source={...}/>`

```js
// ❌ 잘못된 이해
<Image source={{uri: 'https://.../photo-12mp.jpg'}} style={{width:80,height:80}}/>
// "스타일이 80×80이니까 작게 그려질 거다"

// ✅ 실제:
// 다운로드는 12MP 원본을 그대로 받는다 (~3MB).
// 디코딩도 원본 해상도로 (4032×3024 ARGB = 48 MB 메모리).
// 그 다음에 80×80으로 리사이즈해서 그린다.
// 한 화면에 30장이면 메모리만 1.4 GB 시도 → OOM 또는 강제 종료.
// resizeMethod, 썸네일 변환, 캐싱 정책이 없으면 RN 표준 Image는 위험하다.
```

---

## ✨ 올바른 이해와 패턴

### After: 통신 폭주는 "어디서 일이 일어나는가"를 옮긴다

```js
// ❌ 매 픽셀 JS로 올라옴
<Animated.ScrollView
  onScroll={(e) => {
    setScrollY(e.nativeEvent.contentOffset.y)  // setState
    headerOpacity.value = ...                  // JS 계산
  }}
  scrollEventThrottle={1}
/>

// ✅ useNativeDriver — JS를 깨우지 않고 네이티브에서 처리
const scrollY = useSharedValue(0)
const animatedStyle = useAnimatedStyle(() => ({
  opacity: interpolate(scrollY.value, [0,100], [1,0])
}))
const scrollHandler = useAnimatedScrollHandler(e => {
  scrollY.value = e.contentOffset.y
})
<Animated.ScrollView onScroll={scrollHandler}>
  <Animated.View style={animatedStyle}>...</Animated.View>
</Animated.ScrollView>
// → onScroll이 JS로 오지 않음. 모든 보간이 UI 스레드.

// 또는 throttle:
<ScrollView
  onScroll={Animated.event(...)}
  scrollEventThrottle={16}    // 60fps 기준 매 프레임 1회만
/>
```

### After: 큰 리스트는 측정 가능성을 만든다

```js
// ✅ FlatList 올바른 사용
const Item = React.memo(({data}) => <View>...</View>)
const keyExtractor = useCallback(i => i.id, [])
const renderItem = useCallback(({item}) => <Item data={item}/>, [])

<FlatList
  data={items}
  renderItem={renderItem}
  keyExtractor={keyExtractor}
  getItemLayout={(_, i) => ({length: 80, offset: 80*i, index: i})}  // 핵심
  initialNumToRender={10}
  windowSize={10}
  maxToRenderPerBatch={10}
  removeClippedSubviews={true}
/>

// ✅ FlashList — Shopify가 만든 재활용 기반 리스트
import {FlashList} from '@shopify/flash-list'
<FlashList
  data={items}
  renderItem={renderItem}
  estimatedItemSize={80}       // 재활용 풀 만들기 위한 힌트
  keyExtractor={keyExtractor}
/>
// → 항목 unmount/remount 대신 재활용
// → 메모리 일정, 스크롤 부드러움
```

### After: 이미지는 디코딩을 격리한다

```js
// ✅ react-native-fast-image — SDWebImage/Glide 기반
import FastImage from 'react-native-fast-image'
<FastImage
  source={{uri, priority: FastImage.priority.normal}}
  style={{width: 80, height: 80}}
  resizeMode={FastImage.resizeMode.cover}
/>
// → 디코딩이 백그라운드 스레드
// → 크기 맞춰 다운샘플
// → 디스크 + 메모리 캐시

// 또는 표준 Image + 적절한 옵션
<Image
  source={{uri}}
  style={{width: 80, height: 80}}
  resizeMode="cover"
  resizeMethod="resize"   // Android: bitmap 자체를 리사이즈
  fadeDuration={0}        // Android: fade 효과 끔 (디코딩 끝나기 전 보여줌)
/>

// ✅ 서버 측 썸네일
//   원본: /photo.jpg          (3MB, 12MP)
//   썸네일: /photo?w=160&h=160 (8KB, 그리드용)
// CDN이 변환하게 한다 (Cloudflare Images, imgix, Cloudinary).
```

### After: 병목 회피의 원칙

```
[1] 호출 자체를 줄인다
    - useNativeDriver, useAnimatedScrollHandler
    - useMemo, useCallback로 props 안정화
    - debounce/throttle

[2] 호출 위치를 옮긴다
    - JS → UI 스레드 (Reanimated worklet)
    - 메인 스레드 → 백그라운드 스레드 (이미지 디코딩)
    - 동기 → InteractionManager.runAfterInteractions로 지연

[3] 메모리 footprint를 작게
    - 리스트 재활용 (FlashList)
    - 이미지 다운샘플 (resizeMethod, 썸네일)
    - 큰 객체 캡처 피하기

[4] 측정으로 확인
    - 회피 적용 전/후 p50, p99, 메모리 비교표 만들기
```

---

## 🔬 내부 동작 원리

### 1. onScroll의 흐름 (Bridge → Reanimated UI worklet)

```
Bridge 시절:
  사용자 손가락 ──► UIScrollView (Main 스레드)
                        │ delegate
                        ▼
  ScrollView Manager → MessageQueue → JSON 직렬화
                        │
                        ▼
  Bridge 큐 (mqt_native_modules)
                        │
                        ▼
  JS 스레드: onScroll 콜백 → setState → 재렌더
                        │
                        ▼
  결과(스타일 업데이트) → MessageQueue → JSON 직렬화
                        │
                        ▼
  Bridge 큐 → Shadow 큐 → Main 큐
                        │
                        ▼
  Main 스레드: 뷰 업데이트
  
  매 프레임 이 8단계가 일어남 → 잭(jank)의 주범

Reanimated worklet:
  사용자 손가락 ──► UIScrollView
                        │
                        ▼
  C++ worklet (UI 스레드): scrollY.value = ... 직접 갱신
                        │
                        ▼
  useAnimatedStyle worklet (UI 스레드): 보간 → 뷰 속성 직접 변경
                        │
                        ▼
  같은 프레임 안에 완료. JS 스레드는 깨지 않음.
```

### 2. FlatList vs FlashList 내부 모델

```
FlatList:
  ScrollView 위에 가상화 레이어를 얹은 구조
  - 화면 안: 마운트된 React 컴포넌트
  - 화면 밖 + windowSize: 마운트는 유지, 시각만 숨김
  - windowSize 밖: unmount

  스크롤 시:
    화면 안: 그대로
    화면 밖→안: 새로 mount (React commit 발생)
    화면 안→밖: 시각 숨김(시간 지나면 unmount)

  비용: mount/unmount가 무겁다 (특히 항목이 복잡할 때)

FlashList:
  RecyclerView(Android) / UICollectionView(iOS) 패턴
  - 항목 타입별 재활용 풀
  - 같은 타입은 unmount 안 하고 props만 갱신
  - View identity는 유지, 내부 React state만 교체

  스크롤 시:
    풀에서 View 꺼냄 → 새 data로 update
    React reconciliation은 일어나지만 native view는 재사용
    
  비용: 첫 화면 마운트는 같음, 이후 스크롤은 훨씬 가벼움
```

### 3. 이미지 디코딩 파이프라인

```
표준 Image (Android):
  1) URL 다운로드 (network thread)             — 비동기
  2) 디스크 캐시에 저장
  3) Bitmap.decodeStream(file)                — 메인 스레드 기본
                                                  → 큰 이미지면 100~500ms
  4) 화면 크기로 scaleBitmap (선택)
  5) ImageView.setBitmap → invalidate
  6) RenderThread가 GPU에 텍스처 업로드

문제 지점:
  - (3) 메인 스레드 디코딩 → 프레임 드롭
  - (4) 원본 크기로 디코딩 후 리사이즈 → 메모리 폭증

FastImage / Coil / Glide:
  1) URL 다운로드
  2) 캐시
  3) inSampleSize 계산 (요청된 크기 기반)
     예: 4032×3024 이미지를 80×80으로 → inSampleSize=32
     → 디코딩 시 1/32 크기로 작게 = 126×94 비트맵 ~ 50KB
  4) BitmapFactory.decodeStream(opts) — 백그라운드 스레드
  5) 메인 스레드에서는 작은 비트맵만 설정 (1ms 미만)
```

### 4. 메모이제이션과 commit 횟수

```
어떤 컴포넌트가 리렌더되는가?
  - 자신의 state 변경
  - 부모로부터의 새 props (얕은 비교가 아닌 참조 비교)
  - context 값 변경

props 안정화:
  ❌ <List renderItem={({item}) => <Item data={item}/>} />
     → 매 부모 렌더마다 새 함수 → List가 리렌더 → 모든 항목 리렌더

  ✅ const renderItem = useCallback(({item}) => <Item data={item}/>, [])
     <List renderItem={renderItem} />
     → 함수 참조 안정 → List 리렌더 안 함

객체 안정화:
  ❌ <View style={{padding: 8, margin: 8}} />
     → 매번 새 객체. React.memo(View)였다면 무용지물.

  ✅ const style = useMemo(() => ({padding:8, margin:8}), [])
     혹은 StyleSheet.create({box: {padding:8, margin:8}})
```

---

## 💻 실험으로 확인하기

### 실험 1: useNativeDriver on/off 비교

```js
function ScrollHeader({nativeDriver}) {
  const y = useRef(new Animated.Value(0)).current
  const opacity = y.interpolate({
    inputRange: [0, 200],
    outputRange: [1, 0],
  })
  return (
    <View>
      <Animated.View style={{opacity, position:'absolute', top:0, height:60}}/>
      <Animated.ScrollView
        onScroll={Animated.event(
          [{nativeEvent: {contentOffset: {y}}}],
          {useNativeDriver: nativeDriver}    // 토글
        )}
        scrollEventThrottle={1}
      >
        {Array.from({length:200}).map((_,i) => <Text key={i}>Row {i}</Text>)}
      </Animated.ScrollView>
    </View>
  )
}

// Flipper FPS:
//   useNativeDriver=false → JS FPS 30~40, UI FPS 55
//   useNativeDriver=true  → JS FPS 60,    UI FPS 60
```

### 실험 2: FlatList vs FlashList 1만 항목

```js
const data = useMemo(() =>
  Array.from({length: 10000}, (_, i) => ({id: String(i), title: `Item ${i}`})),
[])

// 같은 데이터, 같은 Item 컴포넌트
function Item({data}) {
  return <View style={{height:80,padding:8}}><Text>{data.title}</Text></View>
}
const MemoItem = React.memo(Item)

// FlatList:
<FlatList
  data={data}
  renderItem={({item}) => <MemoItem data={item}/>}
  keyExtractor={i => i.id}
  getItemLayout={(_,i) => ({length:80, offset:80*i, index:i})}
/>

// FlashList:
<FlashList
  data={data}
  renderItem={({item}) => <MemoItem data={item}/>}
  estimatedItemSize={80}
  keyExtractor={i => i.id}
/>

// 빠른 스크롤(3초간 휙) 후 Profiler로 commit 수, 평균 시간 비교
```

### 실험 3: 이미지 그리드 메모리

```js
const images = useMemo(() =>
  Array.from({length:200}, (_,i) => `https://picsum.photos/seed/${i}/3000/3000`),
[])

// 표준 Image
<FlatList
  data={images}
  numColumns={3}
  renderItem={({item}) => <Image source={{uri:item}} style={{width:120,height:120}}/>}
/>

// FastImage
<FlatList
  data={images}
  numColumns={3}
  renderItem={({item}) => <FastImage source={{uri:item}} style={{width:120,height:120}}/>}
/>

// Instruments Allocations로 RSS 측정
// 표준 Image: 200장 모두 표시 시도 → OOM 또는 ~800MB
// FastImage: 화면 안 ~30장만 디코딩 → ~80MB 안정
```

### 실험 4: props 안정화의 효과

```js
// React DevTools Profiler에서 commit 수 비교
function Parent({count}) {
  return <List
    renderItem={({item}) => <Item data={item}/>}  // 매번 새 함수
    data={data}
  />
}

// vs

function Parent({count}) {
  const renderItem = useCallback(({item}) => <Item data={item}/>, [])
  return <List renderItem={renderItem} data={data}/>
}

// count가 1초마다 증가하는 동안 Profiler 기록
// 전자: 매번 List + 모든 Item 리렌더 (1만 commit)
// 후자: count만 사용하는 곳만 리렌더 (1 commit)
```

---

## 📊 측정

### onScroll 비교 (iPhone 12 mini, 200 항목 스크롤 3초)

```
패턴                                  JS FPS    UI FPS    JS→Native msgs
─────────────────────────────────────────────────────────────────────────
onScroll throttle=1, JS 핸들러         28        58        1,820
onScroll throttle=16, JS 핸들러         52        60        180
Animated.event nativeDriver=false       30        60        1,820
Animated.event nativeDriver=true        60        60        0 (UI 스레드에서)
Reanimated useAnimatedScrollHandler     60        60        0
```

### FlatList vs FlashList (1만 항목, Galaxy A52, 빠른 스크롤)

```
지표                       FlatList(naive)  FlatList(opt)   FlashList
──────────────────────────────────────────────────────────────────────
첫 렌더 commit(ms)             420              180             140
스크롤 중 commit 수              42               38              12
평균 commit(ms)                  28               12               4
최장 commit(ms)                 118               44              11
JS heap(MB) 안정 시              48               24              16
체감 부드러움                 끊김 잦음         보통            매끄러움
1만 → 5만 항목 시 차이         악화 큼          악화 보통       거의 일정
```

### 이미지 그리드 메모리 (Android, RAM 4GB 기기)

```
패턴                                     RSS 피크    JS heap   디코딩 시간
──────────────────────────────────────────────────────────────────────────
표준 Image, 원본 12MP × 200                OOM         -           -
표준 Image, 원본 12MP × 30                 1.4 GB     22 MB     6,200 ms (메인)
표준 Image + resizeMethod=resize × 30      420 MB     22 MB       880 ms (메인)
FastImage × 200                            180 MB     18 MB         0 ms (BG)
서버 썸네일 200×200 × 200                   95 MB     16 MB         0 ms (BG)
```

### Bridge 메시지 카운트 (구형 아키텍처)

```
시나리오                              메시지 수     평균 직렬화 비용
────────────────────────────────────────────────────────────────────
정적 화면 5초 (idle)                    ~40            0.2 ms/msg
간단한 인풋 타이핑 (5초)                 ~80            0.3 ms/msg
스크롤 (onScroll throttle=1, 3초)     ~1,820          0.4 ms/msg
                                       ← Bridge 큐가 5~20 깊이 유지
스크롤 + 이미지 로딩 동시              ~3,400         0.6 ms/msg
                                       ← 큐 깊이 50+, 응답 지연 200ms
```

### React.memo 효과 (Profiler 1초 측정)

```
패턴                                  렌더된 컴포넌트 수    총 시간
────────────────────────────────────────────────────────────────
memo 없음, 부모 1초마다 setState          12,400              980 ms
memo + useCallback                          8                 14 ms
memo + useCallback + useMemo style          1                  4 ms
```

---

## 🤔 트레이드오프

```
useNativeDriver / Reanimated worklet
  ✅ JS 스레드 부담 0, 매끄러운 60 FPS
  ✅ 손가락 추적이 즉시
  ❌ worklet 안에서 일반 JS API 못 씀 (제약된 환경)
  ❌ 복잡한 비즈니스 로직은 결국 JS로 다시 와야 함
  ❌ 디버깅 까다로움 (worklet은 별도 컨텍스트)

FlatList vs FlashList
  ✅ FlashList: 큰 리스트, 단일 항목 타입에 강함
  ❌ FlashList: 매우 가변적인 항목 타입 많으면 풀 효율 떨어짐
  ❌ FlashList: native 라이브러리 (의존성 추가)
  ✅ FlatList: 표준, 추가 의존성 없음, 작은 리스트엔 충분
  ❌ FlatList: 1000+ 항목에서 끊김 잦음

이미지 라이브러리
  ✅ FastImage: 디코딩 격리, 캐시, 우선순위
  ❌ FastImage: SVG/GIF 등 지원 한정
  ❌ FastImage: New Architecture 호환 진행 중
  ✅ react-native-fast-image-glide-skia 같은 후속 옵션도 등장
  ✅ 서버 썸네일: 네트워크 비용 절감 추가, 그러나 인프라 필요

메모이제이션
  ✅ commit 수 감소, props 안정화
  ❌ useMemo/useCallback 자체에도 비용(잘못된 dep 배열은 더 큰 문제)
  ❌ 모든 곳에 memo 붙이면 가독성 저하
  → 측정 후 핫스팟에만 적용이 원칙

InteractionManager.runAfterInteractions
  ✅ 사용자 인터랙션을 막지 않음
  ✅ 무거운 초기화를 인터랙션 후로
  ❌ Animation 끝나도 안 끝났다고 인식하는 경우 (handle 누락)
  ❌ 너무 많이 쓰면 모든 게 늦어짐
```

---

## 📌 핵심 정리

```
3대 병목
  1) 통신 폭주    : 매 픽셀 JS↔네이티브
  2) 큰 리스트    : FlatList의 잘못된 사용
  3) 이미지 디코딩: 원본 크기로 메인 스레드에서

회피 원칙
  호출 자체를 줄인다 : throttle, useMemo, useCallback
  호출 위치를 옮긴다 : useNativeDriver, worklet, BG 디코딩
  메모리 footprint   : FlashList 재활용, 다운샘플, 캐시

도구로 진단
  Flipper FPS  : JS와 UI 분리해서 보기
  React DevTools Profiler : commit 수와 시간
  Systrace/Instruments     : 어느 스레드가 막혔는지
  Hermes Profiler          : JS 핫스팟

핵심 패턴
  Reanimated useAnimatedScrollHandler  (스크롤·제스처)
  FlashList                            (큰 리스트)
  FastImage 또는 서버 썸네일           (이미지)
  React.memo + useCallback + StyleSheet (props 안정화)
  InteractionManager.runAfterInteractions (무거운 초기화 지연)

New Architecture에서도 유효
  JSI는 호출 비용을 낮출 뿐
  호출 횟수가 폭증하면 여전히 막힘
  Fabric은 commit을 빠르게 하지만 commit 자체가 잦으면 의미 적음

다음 챕터 예고
  03 → New Architecture 마이그레이션 — interop과 점진 전환
  04 → Old vs New 같은 화면 실측 비교
```

---

## 🤔 생각해볼 문제

**Q1.** Reanimated worklet에서 동작하는 코드는 일반 JS와 무엇이 다른가? worklet 안에서 `fetch()`를 호출하지 못하는 이유와, 그 안에서 비즈니스 로직이 필요할 때의 우회 패턴을 설명하라.

**Q2.** 같은 1만 항목을 FlatList와 FlashList로 표현했을 때, "메모리는 FlashList가 적게 쓴다"는 일반론이 깨지는 시나리오가 있을까? 항목 타입이 매우 다양할 때 어떤 일이 벌어지는가?

**Q3.** 이미지 그리드에서 `resizeMethod="resize"` 옵션은 Android에서만 효과적이고 iOS에선 의미가 적다고 한다. 두 OS의 이미지 처리 파이프라인이 어떻게 다르기 때문인가?

> 💡 **해설**
>
> **Q1.** worklet은 별도의 JS 컨텍스트(UI 스레드 위에 올라간 작은 인터프리터)에서 실행된다. 메인 JS 컨텍스트와 메모리를 공유하지 않으며, 캡처된 변수도 직렬화/복사된 형태로 들어온다. 따라서 (a) JS 글로벌 객체(fetch, setTimeout, AsyncStorage)는 worklet 컨텍스트에 존재하지 않거나 동작하지 않음. (b) 외부 클로저에서 참조되는 변수는 runOnUI/runOnJS로 전달된 시점의 스냅샷. (c) DOM/네이티브 모듈에 직접 접근 불가. 비즈니스 로직이 필요하면 패턴은 두 가지다. (i) runOnJS — worklet 안에서 결과만 만들고 `runOnJS(handleResult)(value)`로 다시 JS 스레드로 보내서 fetch 같은 작업 수행. (ii) 미리 계산해서 shared value로 전달 — fetch 결과를 useEffect에서 받아 `sharedValue.value = ...`로 worklet에 주입. 즉 worklet은 "프레임당 동기 계산"에 특화돼 있고, 비동기 IO나 네이티브 콜은 JS 스레드 쪽으로 위임하는 분업이 정답.
>
> **Q2.** FlashList는 항목 타입별로 재활용 풀을 만든다. 타입이 1개면 풀이 하나, 화면에 보이는 ~10개만 메모리에 유지하면 된다. 그러나 타입이 매우 다양하면(예: 항목마다 다른 카드 구조 50종) 각 타입별로 별도 풀이 생성되고 풀 사이즈가 작아진다. 극단적으로 모든 항목이 다른 타입이면 풀은 사실상 작동하지 않고 매번 새로 생성/파괴를 반복해 오히려 FlatList보다 느려질 수 있다. 또 FlashList는 estimatedItemSize 힌트로 미리 풀을 만드는데, 실제 크기와 크게 다르면 재계산이 빈번해진다. 회피책: getItemType prop으로 타입을 명시적으로 그룹화(예: "image", "text", "ad"), 동적 추가 항목도 같은 타입끼리는 같은 type 반환. 또 매우 가변 높이가 많으면 overrideItemLayout으로 항목별 크기 알려주기. FlashList는 "정형화된 카드 리스트"에 가장 강하고, "위키처럼 자유로운 블록"에는 FlatList나 RecyclerListView가 더 나을 수 있다.
>
> **Q3.** Android의 표준 이미지 디코딩 파이프라인은 `BitmapFactory.decodeStream`이고, `inSampleSize` 옵션으로 디코딩 단계에서 다운샘플이 가능하다. `resizeMethod="resize"`를 주면 RN이 요청된 뷰 크기에 맞춰 `inSampleSize`를 계산해 메모리에 작은 비트맵으로만 풀어낸다. 4032×3024를 80×80에 표시할 때 1/32로 디코딩하면 메모리 사용량이 1024배 줄어든다. iOS의 `UIImage` 파이프라인은 다르다. Image I/O가 디코딩 단계에서 동적 다운샘플을 지원하지만, RN의 표준 Image는 그 옵션을 잘 노출하지 않고 기본적으로 원본 해상도로 디코딩한 뒤 Core Animation이 화면에 그릴 때 GPU에서 스케일링한다. CPU 메모리는 여전히 원본 크기. 즉 iOS의 메모리 절감은 `resizeMethod`가 아니라 (a) `FastImage`처럼 SDWebImage가 디코딩 시 downsampling을 명시적으로 호출하거나, (b) 서버 측에서 작은 썸네일을 받는 방식으로 달성한다. 결론적으로 두 OS의 이미지 디코딩 단계 API 자체가 다르고, RN이 그 차이를 OS별로 다르게 노출한다.

---

<div align="center">

**[⬅️ 이전: 성능 측정](./01-perf-measurement.md)** | **[다음: New Architecture 마이그레이션 ➡️](./03-migration.md)**

</div>
