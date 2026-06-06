# Bridge 구조 — JS와 네이티브 사이의 비동기 메시지 큐

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- "Bridge"는 단일 객체인가, 아니면 여러 컴포넌트의 모음인가?
- iOS의 `RCTBridge`와 Android의 `CatalystInstance`는 정확히 무엇이 다른가?
- `MessageQueue`가 JS 측에 존재하는 이유는 무엇인가?
- 네이티브 모듈은 어떻게 JS에서 `NativeModules.X.method()`로 보이는가?
- 메시지가 양방향으로 흐를 때 누가 큐를 비우는가(drain)?

---

## 🔍 왜 이게 존재하는가

### 문제: JS 엔진은 네이티브 뷰를 모른다, 네이티브는 JS를 모른다

```js
// 문제 상황 1: JS 측에서 본 네이티브 뷰
import { View } from 'react-native';

function App() {
  return <View style={{ width: 100, height: 100 }} />;
}
// 이 <View>는 결국 iOS에서 UIView, Android에서 android.view.ViewGroup이 되어야 한다.
// 그런데 JS 엔진(JSC/Hermes)은 UIView가 무엇인지 모른다.
// JS 엔진은 ECMAScript 표준만 안다. Objective-C 객체, Java 객체는 그 바깥이다.
```

```objc
// 문제 상황 2: 네이티브 측에서 본 JS 함수
@interface RCTCameraRoll : NSObject
- (void)getPhotos:(NSDictionary *)options;
@end
// 이 메서드를 JS에서 호출하려면, JS 콜스택에서 Objective-C 메서드를 직접 부를 수 있어야 한다.
// 그러나 JS 엔진은 Obj-C 런타임의 셀렉터 디스패치를 알지 못한다.
// 반대 방향도 마찬가지: 네이티브가 JS 함수를 호출하려면 JS 엔진 컨텍스트가 필요하다.
```

```
두 세계의 단절:
  JS 세계        네이티브 세계
  ────────      ────────────
  JS 엔진       Objective-C / Swift / Java / Kotlin
  Number/String UIView / android.View
  function      Selector / method
  Promise       NSOperation / Handler

  이 둘은 서로의 타입과 호출 규약을 알지 못한다.
  → "두 세계 사이를 잇는 공통 프로토콜"이 필요하다
  → 그 프로토콜의 첫 번째 구현이 "Bridge"
```

구형 Bridge의 설계 결정은 단순했다. 모든 호출을 **메시지(method_id, args_json)** 로 환원하고, 그 메시지를 **큐**에 쌓아 다른 쪽에서 꺼내 처리한다. 이렇게 하면 두 세계는 "메시지의 포맷"만 합의하면 된다.

---

## 😱 잘못된 이해

### Before: Bridge = 단일 객체

```js
// ❌ 잘못된 이해
// "Bridge라는 클래스 하나가 JS와 네이티브를 연결한다"
// "JS에서 호출하면 Bridge가 받아서 네이티브에 전달한다"

// ✅ 실제:
// Bridge는 여러 컴포넌트의 합성어다.
//   [1] RCTBridge (iOS) / CatalystInstance (Android) — 컨테이너
//   [2] MessageQueue — JS 측 큐 (JavaScript 코드)
//   [3] NativeModulesProxy — JS 측 프록시 객체
//   [4] JavaScriptCore (JSExecutor) — JS 엔진 어댑터
//   [5] RCTModuleData — 네이티브 모듈 메타데이터
// "Bridge"라고 부르는 것은 이 묶음의 별명에 가깝다.
```

### Before: 네이티브 호출은 직접 함수 호출

```js
// ❌ 잘못된 이해
NativeModules.CameraRoll.getPhotos(opts);
// "이 줄은 곧바로 Objective-C 메서드를 부른다"

// ✅ 실제:
// 이 줄이 실행되는 순간:
//   1) NativeModulesProxy의 get 트랩이 동작
//   2) getPhotos는 함수가 아니라 (moduleId, methodId) 페어로 등록되어 있음
//   3) 호출하면 [moduleId, methodId, [opts]]가 직렬화되어 MessageQueue에 push
//   4) JS 코드는 즉시 반환 (Promise를 받고 끝)
//   5) 네이티브 측에서 큐를 비울 때(나중에) 실제 Obj-C 메서드가 호출됨
// 즉, "호출"이 아니라 "메시지 전송"이다.
```

### Before: 양방향이지만 대칭적

```js
// ❌ 잘못된 이해
// "JS→네이티브와 네이티브→JS는 같은 메커니즘으로 동작한다"

// ✅ 실제:
// 두 방향은 비대칭이다.
//   JS → 네이티브: 큐(MessageQueue)에 쌓고, 일정 주기/조건에 flush
//   네이티브 → JS: JSExecutor가 JS 컨텍스트로 진입해 callFunctionOnModule 직접 실행
// JS→네이티브가 비동기인 반면, 네이티브→JS는 JS 엔진을 점유한 채 동기 진입이 가능하다.
// 다만 RN은 양방향 모두 큐로 일관화하는 정책을 채택해 응답성을 확보했다.
```

---

## ✨ 올바른 이해와 패턴

### After: Bridge = "메시지 큐 + 양측 프록시"의 묶음

```
Bridge의 본질적 정의:
  Bridge(구형) = "JSON 직렬화된 메시지를 양방향으로 운반하는 비동기 통신 채널과,
                   그 위에서 동작하는 모듈 레지스트리·프록시의 묶음"

  핵심 구성:
  [1] 한 줄의 메시지: [moduleId, methodId, [args], callbackId?]
  [2] 메시지를 쌓는 큐: MessageQueue (JS) / pendingCalls (Native)
  [3] 큐를 비우는 트리거: 5ms 타이머 + 명시적 flush
  [4] 모듈 식별을 위한 레지스트리: ModuleRegistry
  [5] JS 측 프록시: NativeModulesProxy (모듈을 객체처럼 보이게 함)
```

### After: 컴포넌트 책임 분리

```
┌──────────────────────────────────────────────────────┐
│                    JS 스레드                          │
│                                                       │
│   React 컴포넌트                                       │
│        │                                              │
│        ▼                                              │
│   NativeModules.X.method(args)                       │
│        │                                              │
│        ▼                                              │
│   NativeModulesProxy (get 트랩)                       │
│        │                                              │
│        ▼                                              │
│   MessageQueue.enqueueNativeCall(mId, fId, args)     │
│        │                                              │
│        ▼                                              │
│   _queue: [[moduleIds], [methodIds], [args], callId] │
└──────────────────────────────────────────────────────┘
                       │ (flushedQueue: 5ms마다)
                       ▼
┌──────────────────────────────────────────────────────┐
│                   네이티브 측                          │
│                                                       │
│   RCTBridge / CatalystInstance                        │
│        │                                              │
│        ▼                                              │
│   RCTModuleData / JavaModuleWrapper                   │
│        │                                              │
│        ▼                                              │
│   실제 Obj-C 셀렉터 / Java 리플렉션 호출                │
└──────────────────────────────────────────────────────┘
```

```js
// 올바른 사용 — 이 한 줄이 무엇을 하는지 정확히 안다
import { NativeModules } from 'react-native';
const { CameraRoll } = NativeModules;

const result = await CameraRoll.getPhotos({ first: 20 });
// 내부:
//   [1] MessageQueue가 [moduleId=12, methodId=0, [opts], callId=42]를 큐에 push
//   [2] Promise를 반환하고 JS는 다음 라인으로 진행
//   [3] 다음 큐 flush 시점에 네이티브가 이 메시지를 수신
//   [4] PHAsset 조회 후 결과를 [callId=42, result]로 JS에 콜백
//   [5] JS 측 MessageQueue가 callId로 resolve를 찾아 호출
```

---

## 🔬 내부 동작 원리 — Bridge가 메모리에서 무엇인가

### 1. iOS — RCTBridge

```objc
// RCTBridge.h (단순화)
@interface RCTBridge : NSObject
@property (nonatomic, strong) id<RCTJavaScriptExecutor> jsExecutor;
@property (nonatomic, strong) NSDictionary<NSString *, RCTModuleData *> *modulesByName;
@property (nonatomic, strong) NSArray<RCTModuleData *> *moduleDataByID;

- (void)enqueueJSCall:(NSString *)module
               method:(NSString *)method
                 args:(NSArray *)args
           completion:(dispatch_block_t)completion;
@end
```

```
RCTBridge의 역할:
  - JSExecutor(JSC/Hermes 어댑터)를 보유
  - 등록된 RCTModuleData 목록을 보유 (moduleId가 인덱스)
  - JS→네이티브 호출을 처리할 큐(_pendingCalls) 관리
  - 네이티브→JS 호출을 enqueueJSCall로 실행

RCTModuleData가 들고 있는 것:
  - 모듈 인스턴스 (ex: RCTCameraRoll *)
  - 모듈이 노출한 메서드 목록 (RCT_EXPORT_METHOD 매크로로 등록)
  - 메서드별 RCTMethodInfo: 시그니처, 인자 타입, 셀렉터
```

### 2. Android — CatalystInstance

```kotlin
// CatalystInstanceImpl.java (단순화)
class CatalystInstanceImpl {
    private val mHybridData: HybridData  // JNI 핸들
    private val mJavaRegistry: NativeModuleRegistry
    private val mJSCallsTracker: PendingJSCalls

    fun callFunction(module: String, method: String, args: NativeArray)
    fun invokeCallback(callbackID: Int, args: NativeArray)
    external fun jniCallJSFunction(module: String, method: String, args: NativeArray)
}
```

```
CatalystInstance의 역할:
  - HybridData를 통해 C++ 측 ReactInstance와 연결
  - NativeModuleRegistry로 자바 모듈 메타데이터 보유
  - JSCallsTracker로 진행 중인 비동기 호출 추적
  - JNI 경계를 넘어 JS 엔진에 진입

흐름:
  Java 측 NativeModule → JNI → C++ ReactInstance → JSI/JSExecutor → JS 엔진
  반대로 JS → JSI 콜백 → C++ → JNI → Java 메서드 호출
```

### 3. JS 측 — MessageQueue와 NativeModulesProxy

```js
// MessageQueue.js (단순화)
class MessageQueue {
  constructor() {
    this._queue = [[], [], [], 0]; // [moduleIds, methodIds, params, callId]
    this._callableModules = {};
    this._callbacks = [];
  }

  enqueueNativeCall(moduleID, methodID, params, onFail, onSucc) {
    if (onFail || onSucc) {
      params.push(this._callbacks.length);
      this._callbacks.push(onFail, onSucc);
    }
    this._queue[0].push(moduleID);
    this._queue[1].push(methodID);
    this._queue[2].push(params);

    // 5ms마다 또는 즉시 flush 조건이면 네이티브 호출
    if (이전_flush로부터_5ms_경과) {
      global.nativeFlushQueueImmediate(this._queue);
      this._queue = [[], [], [], this._queue[3] + 1];
    }
  }

  callFunctionReturnFlushedQueue(module, method, args) {
    this.__callFunction(module, method, args);
    return this.flushedQueue(); // 네이티브가 부른 후 큐를 비워서 함께 돌려준다
  }
}
```

```js
// NativeModulesProxy의 동작 핵심
const NativeModules = new Proxy({}, {
  get(target, moduleName) {
    const config = global.__fbBatchedBridgeConfig.remoteModuleConfig.find(
      c => c[0] === moduleName
    );
    // config = [name, constants, methodNames, promiseMethodIds, syncMethodIds]
    const methods = {};
    config[2].forEach((methodName, methodId) => {
      methods[methodName] = (...args) =>
        MessageQueue.enqueueNativeCall(moduleId, methodId, args);
    });
    return methods;
  }
});
```

### 4. 큐 flush의 트리거

```
JS → 네이티브 큐가 비워지는(flush) 시점:
  [1] 5ms 타이머 (배치 윈도우)
  [2] 네이티브가 JS를 호출한 직후 (callFunctionReturnFlushedQueue가 큐를 함께 반환)
  [3] flushedQueueImmediate가 명시적으로 호출될 때 (긴급 메시지)

네이티브 → JS 큐가 비워지는 시점:
  [1] JS 엔진 컨텍스트로 점프할 수 있을 때 (즉시 가능)
  [2] 다만 RN은 일관성을 위해 동일한 5ms 배치 모델을 따른다
```

---

## 💻 실험으로 확인하기

### 실험 1: 큐의 실체 들여다보기

```js
// __DEV__ 모드에서 MessageQueue의 spy를 켜면 모든 메시지를 볼 수 있다
import { MessageQueue as MQ } from 'react-native/Libraries/BatchedBridge/MessageQueue';

MQ.spy(true);
// 또는 spy(info => console.log(info));

// 임의 NativeModule 호출
NativeModules.StatusBarManager.getHeight((h) => console.log(h));

// 콘솔 출력 예:
// { type: 0, module: 'StatusBarManager', method: 'getHeight', args: [callbackId] }
// type 0 = JS→Native, 1 = Native→JS
```

### 실험 2: 등록된 모듈 목록 확인

```js
// 글로벌에 노출되는 BatchedBridge 설정 보기
console.log(JSON.stringify(global.__fbBatchedBridgeConfig, null, 2));
// 출력 예 (일부):
// remoteModuleConfig: [
//   ["StatusBarManager", { HEIGHT: 44 }, ["getHeight", "setStyle", ...]],
//   ["CameraRoll", null, ["getPhotos", "saveToCameraRoll"]],
//   ...
// ]
// 인덱스가 곧 moduleId, 메서드 배열의 인덱스가 methodId
```

### 실험 3: iOS에서 RCTBridge에 직접 진입

```objc
// AppDelegate.m
- (BOOL)application:(UIApplication *)application
    didFinishLaunchingWithOptions:(NSDictionary *)launchOptions
{
  RCTBridge *bridge = [[RCTBridge alloc] initWithDelegate:self launchOptions:nil];
  // 자체 통계 로깅
  for (RCTModuleData *moduleData in bridge.moduleDataByID) {
    NSLog(@"module[%lu]: %@", moduleData.moduleID, moduleData.name);
  }
  return YES;
}
// 출력 예:
// module[0]: RCTEventEmitter
// module[1]: RCTUIManager
// module[2]: RCTTiming
// module[3]: RCTNativeAnimatedModule
// ...
```

### 실험 4: Android에서 CatalystInstance 탐색

```kotlin
// MainActivity.kt
override fun onResume() {
    super.onResume()
    val reactInstance = reactInstanceManager.currentReactContext?.catalystInstance
    reactInstance?.nativeModules?.forEach { module ->
        Log.d("RN", "module: ${module.name}")
    }
}
// 출력 예:
// module: UIManagerModule
// module: TimingModule
// module: NetworkingModule
// ...
```

---

## 📊 측정

```
구형 Bridge 컴포넌트의 메모리·시작 비용 (iPhone 12, RN 0.68, JSC)

  RCTBridge 객체:
    인스턴스 자체  : ~2 KB
    JSExecutor    : ~50 KB (JSC 컨텍스트 헤더)
    moduleDataByID: 등록 모듈 1개당 ~3 KB

  앱 시작 시 모듈 로드:
    구형 Bridge   : 모든 모듈을 즉시 인스턴스화 → 평균 250~400ms (모듈 30개)
                    UIManager, Timing, Networking, ImageLoader, ...
    이 비용은 "TurboModules의 지연 로딩"이 해결하려는 정확한 문제

  MessageQueue (JS 측):
    _queue 한 줄 ~ 200 bytes (배열 4개 + 정수 + 콜백 슬롯)
    1초간 60회 enqueue 시 ~12 KB의 단명 가비지

  메시지 1건의 통신 비용 (간단한 호출 기준):
    JS 측 enqueue       : 5~15 μs
    flush 직렬화        : 50~200 μs (페이로드 크기 비례)
    JNI/Obj-C 진입      : 30~100 μs
    역직렬화            : 페이로드 비례
    실제 네이티브 실행   : 모듈마다
    콜백 reverse 흐름   : 같은 비용 다시

기준 비교 (JSI 동기 호출):
  JSI 호출 1건         : 1~3 μs
  Bridge는 평균 100배 정도 무겁다 (페이로드 무관 가공비)
```

---

## 🤔 트레이드오프

```
구형 Bridge 설계의 장단점:

✅ 장점
  - 단순한 정의(메시지+큐)로 양쪽이 서로의 ABI를 몰라도 됨
  - 비동기 큐라 두 스레드가 서로 블로킹하지 않음
  - 모듈 추가가 쉬움 (메서드를 등록만 하면 자동 노출)
  - JS 엔진 교체에 비교적 자유 (메시지 포맷만 유지)

❌ 단점
  - 모든 호출이 JSON 직렬화 비용 (큰 객체에서 폭발)
  - 동기 반환값 불가 (모든 호출이 Promise/콜백)
  - 5ms 배치 지연이 응답성에 누적됨
  - 네이티브 측 동기 측정 결과를 JS가 받을 방법이 없음
  - 앱 시작 시 모든 모듈을 미리 로드 → 콜드스타트 증가

언제 Bridge가 충분했나:
  - 호출이 가끔, 페이로드가 작고, UI와 무관한 작업 (분석, 백그라운드 작업)
  - 비동기 그 자체가 자연스러운 작업 (네트워크, 파일 I/O)

언제 Bridge가 부족한가:
  - 60fps 이상 빈도의 통신 (스크롤, 제스처)
  - 큰 바이너리 (이미지·오디오 버퍼)
  - 동기 측정이 필요한 레이아웃 동작
  → 이 부족이 JSI·Fabric·TurboModules의 설계 동기
```

---

## 📌 핵심 정리

```
Bridge는 단일 객체가 아니다
  RCTBridge / CatalystInstance        — 네이티브 측 컨테이너
  MessageQueue                        — JS 측 큐 (JS로 작성됨)
  NativeModulesProxy                  — 모듈을 객체처럼 보이게 함
  RCTModuleData / JavaModuleWrapper   — 모듈 메타데이터
  JSExecutor                          — JS 엔진 어댑터

메시지의 정체
  [moduleId, methodId, [args], callbackId?]
  → 모듈명·메서드명 대신 정수 인덱스를 쓰는 이유: 직렬화 비용 절감

양방향이지만 비대칭
  JS → 네이티브: 큐에 쌓고 5ms마다 flush (지연 존재)
  네이티브 → JS: JSExecutor를 통해 즉시 진입 가능
                 (다만 응답성 일관성을 위해 큐 모델을 따름)

flush 트리거
  [1] 5ms 타이머
  [2] 네이티브가 JS를 호출할 때 callFunctionReturnFlushedQueue로 동봉
  [3] flushedQueueImmediate (긴급)

이 구조가 의미하는 것
  "두 세계를 잇는" 것은 무엇이든 메시지 포맷과 큐의 양식을 따른다
  네이티브 모듈, UI 명령(createView/updateView), 이벤트(onTouch)
  모두 동일한 큐를 통해 흐른다
  → 따라서 모든 동작이 "직렬화 → 큐 → 역직렬화"의 비용을 공유한다

다음 챕터 예고
  02 → 직렬화의 구체적 흐름과 NativeModules 호출 예시
  03 → 이 구조가 만드는 한계 (직렬화 비용·비동기 강제·배치 지연)
  04 → 3스레드 사이에서 메시지가 어떻게 흐르는가
```

---

## 🤔 생각해볼 문제

**Q1.** `MessageQueue`가 네이티브가 아니라 JS로 작성된 이유는 무엇인가? 네이티브로 작성했다면 어떤 점이 달라졌을까?

**Q2.** 네이티브 → JS 호출은 즉시 가능한데도 RN이 큐 기반 배치 모델을 따르는 이유는 무엇인가? 만약 매번 즉시 JS 엔진으로 진입했다면 어떤 문제가 생겼을까?

**Q3.** `NativeModulesProxy`가 모듈명·메서드명을 문자열로 들고 있지 않고 `moduleId`·`methodId` 정수로 환원하는 것이 통신 비용에 어떤 영향을 주는가? 디버깅 측면에서는 어떤 손해가 있는가?

> 💡 **해설**
>
> **Q1.** MessageQueue가 JS인 이유는 두 가지다. 첫째, JS 엔진 안에서 일어나는 일(NativeModulesProxy의 get 트랩, 콜백 등록·해소, 비동기 Promise 생성)이 JS 측 자료구조와 강하게 결합되어 있다. 큐를 네이티브에 두면 JS→네이티브 경계를 한 번 더 넘어야 하므로 단순 enqueue 비용이 폭증한다. 둘째, RN은 메시지 포맷의 유연한 변경(예: __DEV__의 spy 함수, 호출 추적, 큐 압축)을 JS 레벨에서 쉽게 패치할 수 있어야 했다. JS로 두면 핫리로딩으로 통신 로직을 수정할 수 있고, JS 측 spec(__fbBatchedBridgeConfig)을 동적으로 갱신할 수 있다. 만약 네이티브로 작성했다면 작은 정책 변경에도 앱 재빌드가 필요했을 것이다.
>
> **Q2.** 네이티브가 JS 엔진으로 진입하려면 JS 엔진의 락(JSC의 경우 JSContextRef 잠금)을 잡아야 한다. 만약 매 이벤트(스크롤, 터치, 타이머)마다 즉시 JS로 진입하면, JS 엔진이 React 렌더링 중일 때 그 컨텍스트로 끼어들어가야 하고, 그러면 락 대기·재진입 처리·다중 호출 순서 보장이 매우 복잡해진다. 또한 호출 빈도가 높으면 JS 진입 자체의 오버헤드(스택 보존, 컨텍스트 스위칭)가 비대해진다. 큐를 두면 [1] 여러 이벤트를 묶어 한 번에 처리(throughput 향상), [2] JS 엔진 점유 시점을 RN이 통제, [3] 순서 보장이 자연스러워진다. 대가는 응답 지연(최대 5ms)이지만, 60fps(16.7ms) 안에서 충분히 처리될 수 있는 트레이드오프였다.
>
> **Q3.** 정수 ID로 환원하는 이유는 직렬화 페이로드 크기다. 문자열 "UIManager"·"createView"는 합쳐 약 20바이트지만, 정수 두 개는 8바이트로 끝난다. 60fps의 1000회 호출 시 차이는 약 12KB/sec이며, 더 중요한 것은 JSON 인코딩·파싱 비용 자체가 정수일 때 훨씬 작다는 점이다. 단점은 디버깅이다. Flipper나 spy 로그에서 "module 12 method 3"이라는 메시지를 보면 무슨 호출인지 알 수 없고, `__fbBatchedBridgeConfig`를 참조해 인덱스를 이름으로 역매핑해야 한다. 그래서 RN은 __DEV__ 모드에서 spy가 자동으로 이름을 복구해 출력한다. 또 ID는 빌드 시점에 결정되므로 모듈을 추가·삭제하면 인덱스가 흔들려, 같은 JS 번들과 네이티브 바이너리의 ID가 어긋나면 미묘한 호출 오류가 생기는 위험도 있다.

---

<div align="center">

**[다음: 직렬화 통신 ➡️](./02-serialized-communication.md)**

</div>
