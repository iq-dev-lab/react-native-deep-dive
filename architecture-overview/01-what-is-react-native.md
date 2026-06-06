# React Native란 — 웹뷰가 아닌 진짜 네이티브 뷰를 JS로 제어

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- "RN은 JS로 만드는 모바일 앱"이라는 설명이 왜 절반만 맞는가?
- `<View>` 한 줄이 화면에 나타나기까지 메모리상에서 무엇이 만들어지는가?
- RN과 Cordova/Ionic 같은 웹뷰 기반 프레임워크의 본질적인 차이는?
- RN과 Flutter는 둘 다 "크로스 플랫폼"이지만 어떤 지점에서 정반대인가?
- "JS가 네이티브 뷰를 제어한다"는 말의 정확한 의미는?

---

## 🔍 왜 이게 존재하는가

### 문제: 같은 앱을 iOS·Android 두 번 만드는 비용

```
2015년 이전 모바일 앱 개발의 본질적 문제:

  같은 화면을 두 번 그려야 한다
    iOS   : Swift/Objective-C + UIKit (UIView, UIViewController)
    Android : Java/Kotlin + android.view (View, Activity)

  결과:
    - 비즈니스 로직 중복
    - 디자인 변경 시 양쪽 동기화 비용
    - 두 팀(또는 양쪽 다 아는 한 명) 필요
    - 양쪽이 어긋나는 순간 사용자 경험이 갈라짐
```

```javascript
// 단일 코드베이스를 노린 첫 번째 답: 웹뷰 기반 (Cordova / PhoneGap)
// 모바일 앱 = "전체 화면 웹뷰 + 약간의 네이티브 API 다리"

document.getElementById('button').addEventListener('click', () => {
  // 이건 HTML 버튼이다 — DOM 위의 div
  // 화면 픽셀은 WebKit/Blink가 그린다
  // iOS의 UIButton도 아니고 Android의 Button도 아니다
});

// 문제:
//   - 스크롤 관성, 키보드 처리, 폰트 렌더링이 OS와 미묘하게 다르다
//   - JS↔네이티브 API 통신이 일반화되어 있지 않다
//   - 사용자가 "이거 네이티브 앱 아니지?"를 1초 만에 알아챈다
```

```
2015년 RN의 발상 전환:
  웹뷰를 버리고, JS는 "진짜 네이티브 뷰의 제어자"가 된다

  [기존 웹뷰 모델]
    HTML/CSS → 브라우저 엔진이 픽셀을 그림
    네이티브 뷰는 사용되지 않음

  [RN 모델]
    JSX → React 트리 → "네이티브 뷰를 만들라"는 명령
    화면 픽셀은 UIView/android.View가 그림
    JS는 트리의 형태와 속성만 결정

  핵심 결과:
    - UIScrollView의 관성 스크롤 그대로
    - 시스템 키보드 그대로
    - 접근성, 다크모드, 다이내믹 폰트 모두 OS 기본
    - 사용자 입장에서 "100% 네이티브 앱"
```

---

## 😱 잘못된 이해

### Before: RN은 웹뷰 기반이다

```javascript
// ❌ 잘못된 이해
// "RN은 결국 WebView를 띄우고 그 안에서 JS와 HTML이 돈다"
// "Cordova/Ionic의 더 빠른 버전이다"

// ✅ 실제:
// RN 앱의 어디에도 WebView가 기본으로 들어가지 않는다.
// <View> 컴포넌트는 HTML의 <div>가 아니다.
//   iOS    → RCTView (UIView의 서브클래스)
//   Android → ReactViewGroup (android.view.ViewGroup의 서브클래스)
// JS가 만드는 것은 "DOM 트리"가 아니라 "어떤 네이티브 뷰가
// 어떤 속성으로 어디에 위치하라"는 선언적 명세다.
```

### Before: JS가 화면을 그린다

```javascript
// ❌ 잘못된 이해
function App() {
  return <View style={{ backgroundColor: 'red' }} />;
}
// "이 코드가 JS 안에서 빨간 사각형 픽셀을 그려서 표시한다"

// ✅ 실제:
// JS 스레드의 역할은 "React 트리 평가" 까지다.
// 이 결과는 ShadowNode(또는 Fabric의 C++ ShadowNode)로 옮겨지고,
// 레이아웃(Yoga)을 거쳐 메인 스레드에서 진짜 UIView/android.View가
// 생성·업데이트된다. 픽셀 자체는 OS의 Core Animation/SurfaceFlinger가 그린다.
```

### Before: RN과 Flutter는 비슷한 접근이다

```dart
// ❌ 잘못된 이해
// "둘 다 단일 코드베이스로 iOS/Android를 만든다 → 본질적으로 같다"

// ✅ 실제:
//   Flutter: Skia 엔진이 모든 픽셀을 "직접" 그린다.
//            UIView/android.View를 거의 사용하지 않는다.
//            iOS의 텍스트 선택, 스크롤 관성도 Flutter가 다시 구현.
//   RN     : OS의 네이티브 뷰를 그대로 사용.
//            UIScrollView, UITextField가 그대로 들어간다.
//
// 두 접근의 결과:
//   Flutter: 100% 동일한 픽셀 (디자인 일관성), OS 업데이트와 분리
//   RN     : 100% 네이티브 동작 (관성·접근성·시스템 통합), OS와 진화 동기
```

---

## ✨ 올바른 이해와 패턴

### After: RN = "JS로 작성한 네이티브 뷰 명세"

```
정의:
  React Native = JS 스레드에서 평가된 React 트리를
                 진짜 네이티브 뷰 트리(UIView/android.View)로
                 마운트하는 시스템

  세 가지 책임이 분리되어 있다:
    [1] JS 스레드   — React 트리, 비즈니스 로직, 이벤트 핸들러
    [2] Shadow 스레드 — 레이아웃 계산 (Yoga, C++)
    [3] Main 스레드 — 네이티브 뷰 생성/업데이트, 픽셀 그리기

  JS는 "무엇을 보일지" 만 결정한다.
  "어떻게 픽셀이 되는가" 는 네이티브 측이 담당한다.
```

```javascript
// JSX 한 줄의 실체
import { View, Text } from 'react-native';

function HelloCard() {
  return (
    <View style={{ padding: 16, backgroundColor: '#fff' }}>
      <Text style={{ fontSize: 18 }}>안녕</Text>
    </View>
  );
}

// 이 컴포넌트가 마운트될 때 일어나는 일 (개념):
//
// [JS 스레드]
//   React가 Fiber 트리를 만들고 reconciler가 mount 의도를 알린다
//        ↓
//   createView(reactTag=1, viewName='RCTView', props={...})
//   createView(reactTag=2, viewName='RCTText', props={...})
//   manageChildren(parentTag=1, addChild=[2])
//        ↓
// [Shadow 스레드] — ShadowNode 트리에 반영, Yoga 레이아웃 계산
//        ↓
// [Main 스레드] — 실제 UIView/android.View 인스턴스 생성 & addSubview
```

### After: 네이티브 뷰가 "실제로" 만들어진다

```objc
// iOS에서 <View>가 만들어내는 실제 객체 (개념)
// react-native 코어의 RCTViewManager 흐름

@interface RCTViewManager : NSObject
- (UIView *)view {
  return [[RCTView alloc] init]; // ← UIView를 상속한 진짜 네이티브 뷰
}
@end

// Xcode의 View Hierarchy Debugger를 띄우면:
//   UIWindow
//     UIView (RCTRootView)
//       RCTView
//         RCTView
//           RCTTextView
//           ...
// 즉 RN 앱의 뷰 계층은 순도 100% UIView 트리다.
```

```kotlin
// Android에서 <View>가 만들어내는 실제 객체 (개념)
// react-native 코어의 ReactViewManager

class ReactViewManager : ViewGroupManager<ReactViewGroup>() {
  override fun createViewInstance(context: ThemedReactContext): ReactViewGroup {
    return ReactViewGroup(context) // ← ViewGroup을 상속한 진짜 네이티브 뷰
  }
}

// Android Studio의 Layout Inspector를 띄우면:
//   DecorView
//     LinearLayout
//       ReactRootView (FrameLayout 서브클래스)
//         ReactViewGroup
//           ReactTextView
// 즉 RN 앱의 뷰 계층은 순도 100% android.view 트리다.
```

---

## 🔬 내부 동작 원리 — JSX 한 줄이 네이티브 뷰가 되기까지

### 1. 전체 그림

```
┌────────────────────────────────────────────────────────────────┐
│                       JS 스레드                                │
│                                                                │
│   <View><Text>안녕</Text></View>     (소스 코드)               │
│             │                                                  │
│             ▼ React 평가                                       │
│   Fiber 트리 (HostComponent: 'RCTView', 'RCTText')             │
│             │                                                  │
│             ▼ Renderer가 mount 의도 발행                       │
│   UIManager.createView(tag=1, viewName='RCTView', props)       │
│   UIManager.createView(tag=2, viewName='RCTText', props)       │
│   UIManager.manageChildren(tag=1, add=[2])                     │
└─────────────┬──────────────────────────────────────────────────┘
              │ Bridge(구) or JSI(신)
              ▼
┌────────────────────────────────────────────────────────────────┐
│                     Shadow 스레드                              │
│                                                                │
│   ShadowNode 트리 구성                                         │
│             │                                                  │
│             ▼ Yoga                                             │
│   Flexbox 레이아웃 계산 → x, y, width, height                  │
└─────────────┬──────────────────────────────────────────────────┘
              │
              ▼
┌────────────────────────────────────────────────────────────────┐
│                  Main(UI) 스레드                               │
│                                                                │
│   RCTView/ReactViewGroup 인스턴스 생성                         │
│   addSubview / addView                                         │
│   frame/setLayoutParams 적용                                   │
│             │                                                  │
│             ▼                                                  │
│   Core Animation / SurfaceFlinger 가 픽셀로 합성               │
└────────────────────────────────────────────────────────────────┘
```

### 2. HostComponent와 ViewManager의 짝

```cpp
// React Native 코어는 "JS 이름 ↔ 네이티브 클래스" 의 매핑 테이블을 갖는다.
// 이 등록 정보가 없으면 JS의 <View>는 그냥 실패한다.

// iOS
RCT_EXPORT_MODULE() // RCTViewManager 등록
// → 이름 'RCTView' 가 RCTViewManager.view() 로 연결됨

// Android
@ReactModule(name = ReactViewManager.REACT_CLASS) // "RCTView"
// → 이름 'RCTView' 가 ReactViewManager.createViewInstance() 로 연결됨

// JS 측에서는 HostComponent로 보이는 객체가 이 등록과 짝을 이룬다
const View = requireNativeComponent('RCTView');
```

### 3. "JS가 제어한다"는 말의 정확한 의미

```javascript
// JS는 직접 픽셀을 그리지 못한다. JS가 할 수 있는 것은 두 가지뿐:
//
// [1] 트리의 구조(어떤 자식이 들어가는지)를 바꾸는 명령
//     → UIManager.manageChildren()
//
// [2] 개별 뷰의 속성(색·크기·텍스트 등)을 바꾸는 명령
//     → UIManager.updateView()
//
// 이 명령들이 경계(Bridge 또는 JSI)를 넘어 네이티브 측에 도달하면,
// 네이티브 ViewManager가 그에 맞춰 실제 뷰를 조작한다.

// 결과적으로 JS는 "뷰 트리의 선언적 명세자"고,
// 네이티브는 "그 명세를 실행하는 자"다.
```

---

## 💻 실험으로 확인하기

### 실험 1: 진짜 UIView가 만들어지는지 확인

```bash
# iOS 앱 실행 후 Xcode에서:
#   Debug → View Debugging → Capture View Hierarchy
#
# 또는 시뮬레이터에서 lldb로:
#   (lldb) po [[UIApplication sharedApplication].keyWindow recursiveDescription]
#
# 출력 예 (RN 앱):
#   <UIWindow: 0x...>
#     <RCTRootView: 0x...>
#       <RCTRootContentView: 0x...>
#         <RCTView: 0x...>
#           <RCTTextView: 0x...>
#
# 모두 UIView의 서브클래스. WebView는 없다.
```

### 실험 2: Android의 ViewGroup 계층 확인

```bash
# Android Studio → Layout Inspector → 실행 중인 앱 선택
#
# 또는 adb로:
#   adb shell dumpsys activity top
#
# 출력 예:
#   DecorView
#     LinearLayout
#       FrameLayout
#         ReactRootView (extends FrameLayout)
#           ReactViewGroup (extends ViewGroup)
#             ReactTextView (extends AppCompatTextView)
#
# 모두 android.view의 정통 후손. WebView는 없다.
```

### 실험 3: HostComponent 등록 확인

```javascript
// JS에서 등록된 네이티브 컴포넌트 이름을 들여다본다
import { UIManager } from 'react-native';

console.log(Object.keys(UIManager));
// 출력 예:
//   ['RCTView', 'RCTText', 'RCTImageView', 'RCTScrollView',
//    'RCTTextInput', 'RCTSwitch', 'RCTSafeAreaView', ...]
//
// 각 이름은 네이티브 측 ViewManager와 1:1 대응
```

---

## 📊 측정

```
WebView 기반 (Cordova/Ionic) vs RN 의 차이 — iPhone 13, 동일 화면

  60fps 스크롤 유지율 (긴 리스트):
    Cordova   : 30~50fps (큰 리스트에서 30 이하로 내려가는 구간 빈번)
    Ionic     : 40~55fps
    RN (Old)  : 55~60fps (Bridge 통신이 많으면 dropped frame 발생)
    RN (New)  : 58~60fps (FlatList/FlashList 기준)
    네이티브  : 60fps (UIScrollView 직접 사용)

  앱 시작 시간 (cold start, 첫 화면 표시까지):
    Cordova   : 1500~2500ms (WebView 초기화 + JS 파싱)
    RN (JSC)  : 1000~1800ms (JS 파싱 비용)
    RN (Hermes): 400~900ms (사전 바이트코드)
    네이티브  : 200~500ms

  사용자가 "네이티브가 아닌 것 같다" 라고 느끼는 비율 (블라인드 테스트):
    Cordova   : 60~80%
    RN        : 5~15%
    네이티브  : 0~5%

핵심: RN이 네이티브와 거의 같은 인지 품질을 내는 이유는
      "JS가 그리지 않고, 네이티브 뷰가 그리기 때문" 이다.
```

---

## 🤔 트레이드오프

```
RN 채택:
  ✅ 진짜 네이티브 뷰 → OS 기본 동작/접근성/스크롤 그대로
  ✅ 단일 JS 코드베이스로 iOS/Android 동시 출시
  ✅ React 생태계(상태 관리·라우팅·테스트) 그대로 활용
  ✅ OTA(코드푸시) 가능 — 네이티브 빌드 없이 JS만 교체
  ❌ JS↔네이티브 경계가 모든 동작에 끼어든다 (통신=비용)
  ❌ 정밀 픽셀 디자인이나 커스텀 셰이더는 네이티브 뷰의 한계에 종속
  ❌ 네이티브 SDK 신기능은 모듈 작성이 필요
  ❌ 두 OS의 뷰 동작 차이를 결국 만나게 됨

언제 RN을 쓰지 말아야 하나:
  3D/그래픽 위주(게임, 고도화된 비주얼) — Flutter/Unity/네이티브가 적합
  플랫폼 특화 깊은 통합(위젯, 시스템 확장) — 네이티브가 적합
  단일 플랫폼만 타겟이고 팀이 네이티브에 익숙함 — 굳이 경계를 둘 이유 없음

언제 RN이 최선인가:
  콘텐츠 중심 앱(이커머스, SNS, 미디어, B2B 도구)
  React 웹 개발자가 다수인 조직
  빠른 반복과 동시 출시가 중요한 신규 사업
  대부분의 화면이 표준 컴포넌트(목록·폼·디테일)로 구성되는 앱
```

---

## 📌 핵심 정리

```
RN은 웹뷰가 아니다
  - 화면을 그리는 것은 UIView/android.View
  - JS는 "그 뷰 트리의 모양과 속성"을 선언할 뿐
  - JSX의 <View>는 DOM의 <div>가 아니라 RCTView/ReactViewGroup

세 가지 책임이 분리되어 있다
  - JS 스레드   : React 트리 평가, 이벤트 핸들러
  - Shadow 스레드: 레이아웃 계산 (Yoga)
  - Main 스레드 : 진짜 네이티브 뷰 마운트, 픽셀 합성

"JS가 제어한다"의 정확한 의미
  - JS가 만드는 것은 "픽셀"이 아니라 "뷰 구조의 명령"
  - createView / updateView / manageChildren 같은 의도를 발행
  - 이 의도가 경계(Bridge/JSI)를 넘어 네이티브에서 실행

RN vs Flutter
  - RN     : 네이티브 뷰를 "제어" → OS 동작 그대로
  - Flutter: 자체 엔진이 모든 픽셀을 "직접 그림" → 디자인 일관성

다음 챕터 예고
  02 → 어떤 스레드가 무엇을 소유하고 무엇을 못 하는가
  03 → "두 세계"라는 개념과 경계 비용의 본질
  04 → JSX 한 줄이 네이티브 뷰가 되는 풀 파이프라인
  05 → Bridge에서 JSI로의 전환 미리보기
```

---

## 🤔 생각해볼 문제

**Q1.** "RN은 결국 JS로 돌아가니까 네이티브보다 느리다" 라는 주장이 어떤 의미에서는 맞고 어떤 의미에서는 틀린가? 어떤 측정값이 어떻게 갈리는지로 설명하라.

**Q2.** Flutter는 네이티브 뷰를 거의 쓰지 않고 자체 엔진으로 모든 픽셀을 그린다. RN과의 이 본질적 차이가 "iOS 17이 다이내믹 아일랜드를 추가했을 때" 어떻게 다르게 작용하는가?

**Q3.** RN 앱에서 `<View>`를 100,000개 렌더링하는 코드를 작성했다고 가정하자. 어디에서 가장 큰 비용이 발생할 가능성이 큰가? JS 스레드, Shadow 스레드, Main 스레드 중 무엇이 먼저 한계에 부딪히는가?

> 💡 **해설**
>
> **Q1.** "단일 뷰 1회 렌더링의 wall-clock 시간"은 RN이 네이티브와 큰 차이가 없거나 거의 같다. 네이티브 뷰 생성 자체는 동일하기 때문이다. 그러나 "JS↔네이티브 경계를 자주 넘는 동작"에서는 RN이 네이티브보다 느리다 — 예를 들어 매 프레임 JS에서 위치를 계산해 뷰에 넘기는 애니메이션은 구형 Bridge에서 50ms 단위 지연이 생긴다. 반면 New Architecture(JSI)에서는 동기 호출로 이 비용이 마이크로초 단위로 줄어든다. "느리다"는 주장은 ① 경계 통신이 많은 패턴에서 ② Old Architecture에서 ③ 매 프레임 갱신 같은 고빈도 동작에서만 성립한다.
>
> **Q2.** RN은 OS의 새로운 시스템 컴포넌트를 자동으로 흡수한다. iOS 17의 다이내믹 아일랜드용 API가 추가되면 RN 앱은 시스템 UIView 갱신 덕에 자연스럽게 따라간다. 다크모드·다이내믹 폰트·접근성 같은 OS 기본 동작도 마찬가지다. 반면 Flutter는 자체 엔진이 모든 픽셀을 그리므로 OS의 새 시스템 컴포넌트를 받으려면 엔진 또는 위젯 라이브러리가 그것을 다시 구현해야 한다. 즉 RN은 "OS와 함께 진화", Flutter는 "OS와 분리되어 진화"한다. 디자인 일관성을 우선하면 후자, 시스템 통합을 우선하면 전자가 적합하다.
>
> **Q3.** 가장 먼저 막히는 곳은 보통 두 군데다. ① JS 스레드 — Fiber 트리 구성과 reconciliation에 O(N) 시간이 들고, 10만 노드는 수백 ms ~ 수 초가 걸려 단일 프레임을 훌쩍 초과한다. ② 경계 통신 — 구형 Bridge에서는 createView 호출이 10만 번 JSON 직렬화되어 큐에 쌓이며 메인 스레드가 그것을 역직렬화하는 동안 UI가 멈춘다. Shadow 스레드의 Yoga는 의외로 견고하다(C++에서 빠른 계산). Main 스레드의 뷰 생성도 OS 자체는 잘 처리하지만, 트리 깊이가 깊으면 Overdraw로 GPU에 부담이 간다. 정답은 "JS 스레드 + 경계"가 먼저 무너진다는 것 — 그래서 FlatList/FlashList 같은 가상화가 필수다.

---

<div align="center">

**[다음: 스레드 모델 ➡️](./02-thread-model.md)**

</div>
