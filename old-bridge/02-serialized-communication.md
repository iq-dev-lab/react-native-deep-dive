# 직렬화 통신 — 모든 호출이 JSON을 거친다

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- `NativeModules.CameraRoll.getPhotos(opts)` 한 줄이 실행될 때 메모리에서 정확히 무엇이 만들어지는가?
- 왜 RN의 Bridge는 "포인터를 넘기는" 대신 "값을 복사한 JSON"을 넘기는가?
- 직렬화의 비용은 페이로드 크기와 어떤 함수 관계인가 (선형? 제곱?)
- 같은 옵션 객체를 100번 호출하면 JSON.stringify가 100번 일어나는가?
- 콜백·Promise는 어떻게 JSON으로 표현 가능한 형태가 되는가?

---

## 🔍 왜 이게 존재하는가

### 문제: 두 세계는 같은 메모리 주소를 공유하지 않는다 (논리적으로)

```js
// JS 측에서 가진 객체
const opts = { first: 20, after: 'cursor-xyz', assetType: 'Photos' };
// JS 엔진의 힙에 저장된 JSObject — 모양: { first: SMI, after: JSString, ... }
```

```objc
// 네이티브 측에서 받고 싶은 형태
- (void)getPhotos:(NSDictionary *)options {
    NSNumber *first = options[@"first"];
    NSString *after = options[@"after"];
    // ...
}
// Foundation 타입의 NSDictionary
```

```
값 전달의 후보군:
  [A] 같은 메모리 포인터를 넘긴다
      → JS 엔진 힙의 JSObject 포인터를 ObjC에 그대로 줄 수 없다
      - JS 엔진은 GC가 언제 객체를 옮길지 모름
      - ObjC는 JSObject의 내부 레이아웃을 모름
      - 스레드 안전성 부재 (JS 스레드와 메인 스레드는 별개)

  [B] 공유 메모리 영역에 복사한다
      → 가능은 하지만 두 엔진의 타입 시스템(JS Number vs NSNumber)을 어떻게 매핑할지가 문제

  [C] 텍스트(JSON)로 직렬화해 보낸다 ★ 구형 Bridge 선택
      - 타입 시스템 차이를 표준 ECMA-404로 흡수
      - 양쪽이 같은 표준 파서를 보유
      - 스레드 안전(불변 문자열)
      - 디버깅 용이 (사람이 읽을 수 있음)
      ❌ 모든 호출에 인코딩·디코딩 비용

  [D] C++ HostObject로 직접 호출 (JSI)
      → New Architecture가 선택한 길. 이 문서는 [C]의 비용을 보여준다.
```

구형 Bridge는 단순함과 이식성을 우선해 [C]를 골랐다. JSON은 모든 언어가 다룰 수 있고, 두 세계의 타입 차이를 흡수하며, 디버깅이 명료하다. 그 대가는 모든 호출에 붙는 직렬화·역직렬화 비용이다.

---

## 😱 잘못된 이해

### Before: "Bridge는 어떤 JS 값이든 받는다"

```js
// ❌ 잘못된 이해
NativeModules.MyModule.process(myReactComponent);
NativeModules.MyModule.process(() => 42);
NativeModules.MyModule.process(new Map([[1, 2]]));

// ✅ 실제:
// Bridge가 받을 수 있는 타입은 JSON으로 표현 가능한 것뿐:
//   null, boolean, number, string, array, object(plain)
// 받을 수 없는 것:
//   function (콜백은 ID로 치환), Map/Set, Date(객체로 직렬화됨), undefined,
//   순환 참조, BigInt, Symbol, 클래스 인스턴스의 메서드
// 위 1~3번째 호출은 모두 망가지거나 데이터가 사라진다.
```

### Before: "큰 객체도 한 번에 넘기면 빠르다"

```js
// ❌ 잘못된 이해
const photos = await CameraRoll.getPhotos({ first: 10000 });
// "한 번에 가져오는 게 통신 횟수가 적어서 빠르다"

// ✅ 실제:
// 페이로드 크기가 직렬화·역직렬화 시간을 결정한다.
// JSON.stringify는 객체 크기에 대해 거의 O(n).
// 1MB의 응답을 받으면:
//   네이티브 → JSON 인코딩 : ~5~20ms
//   JS 측 JSON.parse        : ~5~30ms
//   거기에 메인 스레드 점유까지
// 한 번에 1MB보다, 100KB×10번이 사용자 응답성에는 더 나을 수 있다.
```

### Before: "Promise는 마법처럼 전달된다"

```js
// ❌ 잘못된 이해
const result = await NativeModules.FileSystem.readFile('/path');
// "await가 네이티브의 Promise를 받아준다"

// ✅ 실제:
// 네이티브에는 JS Promise가 없다.
// 실제로 일어나는 일:
//   [1] JS가 호출 시 콜백 두 개(resolve, reject)를 _callbacks 배열에 push
//   [2] 그 인덱스를 callbackId로 직렬화에 포함 → 네이티브 전달
//   [3] 네이티브는 RCTPromiseResolveBlock / RCTPromiseRejectBlock을 받음
//   [4] 작업 완료 후 [callbackId, value]를 큐로 다시 JS에 전달
//   [5] JS 측 MessageQueue가 _callbacks[callbackId]를 꺼내 호출 → Promise resolve
// Promise는 양측에서 별개로 구성된 두 개의 객체이고, 그 사이를 잇는 것은 정수 ID다.
```

---

## ✨ 올바른 이해와 패턴

### After: 한 줄의 호출은 5단계 변환을 거친다

```
NativeModules.CameraRoll.getPhotos({ first: 20, assetType: 'Photos' })

[1] JS 측 변환
    NativeModulesProxy가 (moduleId=12, methodId=0)으로 환원
    args = [{ first: 20, assetType: 'Photos' }]

[2] 콜백 등록 (있으면)
    Promise라면 resolve/reject가 MessageQueue._callbacks에 push
    args에 callbackId 추가 → [{...}, callbackId=42]

[3] 큐에 push
    _queue[0].push(12)         // moduleIds
    _queue[1].push(0)          // methodIds
    _queue[2].push([{...}, 42]) // params

[4] 직렬화 (flush 시점)
    nativeFlushQueueImmediate(_queue)
    네이티브로 넘어가는 형태:
      "[[12], [0], [[{\"first\":20,\"assetType\":\"Photos\"}, 42]], 0]"
    또는 JSI 같은 직접 전달 경로에서는 NativeArray 객체로 변환

[5] 네이티브 측 역직렬화 + 메서드 디스패치
    moduleData = bridge.moduleDataByID[12]
    method = moduleData.methods[0]   // getPhotos
    [method invokeWithBridge:bridge args:@[{...}, 42]];
    → 내부에서 @{ @"first": @20, @"assetType": @"Photos" }로 변환
    → RCTConvert NSDictionary로 타입 변환
    → 최종 - (void)getPhotos:(NSDictionary*)opts ... 호출
```

### After: JSON으로 표현 불가능한 값은 ID로 치환

```js
// 직렬화 가능 매핑 표
// JS 값         →  큐의 표현      → 네이티브의 표현
// null         →  null          → nil / null
// true/false   →  true/false    → BOOL / boolean
// number       →  number        → NSNumber / double
// string       →  string        → NSString / String
// array        →  array         → NSArray / WritableArray
// plain object →  object        → NSDictionary / WritableMap
// function     →  callbackId    → RCTResponseSenderBlock / Callback
// Promise      →  promiseId 쌍   → RCTPromiseResolveBlock + RejectBlock
// Date         →  number(epoch) → NSNumber(시간) — 손실됨
// Map/Set      →  ⚠️ stringify가 빈 객체로 변환 — 데이터 손실
// undefined    →  ⚠️ stringify가 키 제거 — 의도 손실
```

```js
// 올바른 사용 — 페이로드를 의식적으로 작게 유지
const photos = await CameraRoll.getPhotos({
  first: 20,                            // 작은 페이지 단위
  // includeBase64: true,               // 1MB 이미지 5개를 base64로? → 5MB 직렬화
  assetType: 'Photos',                   // 필요한 것만
});
```

---

## 🔬 내부 동작 원리 — 직렬화가 메모리에서 무엇인가

### 1. JS 측 — JSON.stringify가 호출되는 시점

```js
// MessageQueue.js (단순화)
flushedQueue() {
  this.__guard(() => {
    this.__callImmediates();
  });
  const queue = this._queue;
  this._queue = [[], [], [], this._queue[3] + 1];
  return queue.length ? queue : null;
}

// 핵심: 큐 자체는 JS 객체 그대로 반환된다.
// JSON.stringify는 다음 두 경계 중 하나에서 일어난다:
//   [A] JSI 이전: nativeFlushQueueImmediate가 C++로 넘기며 직렬화
//   [B] iOS의 일부 경로: WebKit JSContext에서 자동 변환 (사실상 직렬화)
//   [C] 일부 모듈은 큰 객체를 받을 때 명시적 JSON.stringify를 강제
```

```
직렬화 비용을 좌우하는 것:
  [1] 객체 깊이 — 재귀 호출 비용
  [2] 키 개수 — 순회 + 따옴표 인코딩
  [3] 문자열 길이 — UTF-8 인코딩 비용
  [4] 숫자 정밀도 — double을 문자열로 변환 (느림)
  [5] 배열 길이 — 매 원소마다 분기
```

### 2. 네이티브 측 — 역직렬화의 비용

```objc
// RCTCxxBridge.mm (단순화)
- (void)_handleRequestNumber:(NSUInteger)i
                    moduleID:(NSUInteger)moduleID
                    methodID:(NSUInteger)methodID
                      params:(NSArray *)params
{
  RCTModuleData *moduleData = _moduleDataByID[moduleID];
  id<RCTBridgeMethod> method = moduleData.methods[methodID];

  @try {
    [method invokeWithBridge:self module:moduleData.instance arguments:params];
  } @catch (NSException *exception) {
    // ...
  }
}
```

```objc
// RCTModuleMethod.mm — args 변환의 진실
- (id)invokeWithBridge:(RCTBridge *)bridge
                module:(id)module
             arguments:(NSArray *)arguments {
  // arguments는 이미 NSArray로 변환된 상태
  // 각 인자를 RCTConvert로 다시 변환
  for (NSUInteger i = 0; i < numberOfArguments; i++) {
    id arg = arguments[i];
    switch (argType) {
      case _C_INT:    [argBlocks[i](bridge, [arg integerValue])]; break;
      case _C_ID:     [argBlocks[i](bridge, arg)]; break;
      // RCTConvert UIColor / UIImage / etc.
    }
  }
  [invocation invokeWithTarget:module];
}
```

### 3. Android 측 — Java 리플렉션의 추가 비용

```java
// JavaMethodWrapper.java (단순화)
public void invoke(JSInstance jsInstance, ReadableArray parameters) {
    Object[] arguments = new Object[mArgumentExtractors.length];
    for (int i = 0; i < mArgumentExtractors.length; i++) {
        arguments[i] = mArgumentExtractors[i].extractArgument(
            jsInstance, parameters, i);
        // ReadableArray.getDouble(i), getString(i), getMap(i) ...
    }
    mMethod.invoke(mModuleHolder.getModule(), arguments);
    // 리플렉션 호출 → 각 호출에 5~20μs 추가
}
```

### 4. 전체 메시지의 라이프사이클

```
[JS 스레드]                           [Bridge 스레드 / 네이티브 측]

CameraRoll.getPhotos({first:20})
   │
   ▼ NativeModulesProxy.get
methods[0]({first:20})
   │
   ▼ MessageQueue.enqueueNativeCall
_callbacks.push(resolve, reject)
_queue[2].push([{first:20}, 42])
   │
   ▼ (5ms 타이머 또는 native가 JS 부른 직후)
nativeFlushQueueImmediate(_queue)
                                       _processCalls (Bridge 스레드)
                                       │
                                       ▼ for each (mId, methId, args)
                                       moduleData = registry[mId]
                                       method = moduleData.methods[methId]
                                       │
                                       ▼ RCTConvert로 타입 변환
                                       [instance getPhotos:{...}
                                         resolve:^(NSArray* r){...}
                                          reject:^(NSError* e){...}];
                                       │
                                       ▼ PHAsset 조회 (네이티브 작업)
                                       │
                                       ▼ resolve 블록 호출
                                       [bridge enqueueJSCall:
                                         @"RCTDeviceEventEmitter"
                                         method:@"__invokeCallback"
                                         args:@[42, [photoArray]]];
                                       │
                                       ▼ 다음 flush
JS 측 callFunction __invokeCallback(42, [...])  ◄────────────────
   │
   ▼ MessageQueue._invokeCallback(42, [...])
resolve([photoArray])
   │
   ▼ Promise 체인
await가 풀림
```

---

## 💻 실험으로 확인하기

### 실험 1: 같은 호출을 페이로드 크기별로 측정

```js
import { NativeModules } from 'react-native';

const sizes = [1, 100, 10_000, 1_000_000];
for (const size of sizes) {
  const big = 'x'.repeat(size);
  const t0 = performance.now();
  for (let i = 0; i < 100; i++) {
    NativeModules.SomeEcho.echo(big); // 받은 그대로 돌려주는 NativeModule
  }
  await NativeModules.SomeEcho.flush(); // 큐가 비워질 때까지 대기
  const t1 = performance.now();
  console.log(`size=${size}: ${(t1 - t0).toFixed(1)}ms / 100calls`);
}
// 예시 출력:
// size=1:        ~25 ms
// size=100:      ~40 ms
// size=10000:    ~250 ms
// size=1000000:  ~14000 ms   ← O(n) 비용이 명확히 나타남
```

### 실험 2: JSON.stringify의 비용을 직접 측정

```js
const obj = {
  user: { id: 'abc', name: 'tester', tags: ['a','b','c'] },
  items: Array(1000).fill({ k: 'v', n: 42 }),
};

const t0 = performance.now();
for (let i = 0; i < 1000; i++) JSON.stringify(obj);
const t1 = performance.now();
console.log(`stringify x1000: ${(t1 - t0).toFixed(1)}ms`);
// 예: 약 80~120ms (Hermes/JSC)

// 이 비용이 Bridge 호출 1건당 누적됨
```

### 실험 3: Promise가 콜백 ID로 환원되는 것 확인

```js
// MessageQueue spy로 관찰
import MessageQueue from 'react-native/Libraries/BatchedBridge/MessageQueue';
MessageQueue.spy(true);

NativeModules.SomeModule.doAsync('payload');
// 로그:
// { type:0, module:'SomeModule', method:'doAsync',
//   args: ['payload', 7, 8] }   ← 7,8이 reject/resolve callbackId
// (잠시 후)
// { type:1, module:'BatchedBridge', method:'invokeCallbackAndReturnFlushedQueue',
//   args: [8, [/* 결과 */]] }
```

### 실험 4: 직렬화 불가능한 값의 손실 확인

```js
NativeModules.SomeEcho.echo({
  date: new Date(),
  fn: () => 42,
  map: new Map([[1, 2]]),
  set: new Set([1, 2, 3]),
  big: 9007199254740993n,
});
// 네이티브 측이 받는 것:
// {
//   "date": "2026-06-06T...",   ← 문자열로 변환됨 (의미는 살아있음)
//   "map": {},                   ← 빈 객체 (데이터 손실!)
//   "set": {},                   ← 빈 객체 (데이터 손실!)
//   // fn, big — JSON.stringify가 throw 또는 제거
// }
```

---

## 📊 측정

```
직렬화 비용의 정량 (iPhone 12, RN 0.68, JSC)

페이로드 크기별 1회 왕복 시간 (JS → Native → JS):
  16 bytes (작은 객체)        : ~0.3 ms
  1 KB                       : ~0.5 ms
  10 KB                      : ~1.5 ms
  100 KB                     : ~12 ms
  1 MB (이미지 base64 수준)    : ~120 ms   ← 60fps(16.7ms)를 7프레임 초과
  10 MB                      : ~1300 ms

비용의 내부 분해 (100KB 페이로드 기준, 12ms):
  JS측 JSON.stringify          : ~3.5 ms
  JNI/Obj-C 진입 + 메모리 복사   : ~1.0 ms
  네이티브측 JSON.parse 등가     : ~4.0 ms
  Java 리플렉션 / Obj-C 디스패치 : ~0.5 ms
  실제 모듈 작업                : (모듈별)
  콜백 페이로드 직렬화           : ~3.0 ms

호출 빈도의 영향 (16 bytes 페이로드):
  10 calls/sec : 무시할 수 있음
  60 calls/sec : ~1% JS thread 점유
  600 calls/sec: ~10% JS thread → 다른 작업 지연 시작
  6000 calls/sec: ~80% JS thread → 프레임 드롭 발생

JSI와의 비교:
  같은 16 bytes 호출:
    Bridge : ~0.3 ms = 300 μs
    JSI    : ~0.003 ms = 3 μs
  → 약 100배 차이. 빈도가 높을수록 차이 누적
```

---

## 🤔 트레이드오프

```
JSON 직렬화 채택의 장단점:

✅ 장점
  - 두 세계가 ABI를 공유하지 않아도 됨
  - JS 엔진 교체에 영향 없음 (JSC ↔ Hermes 전환이 쉬움)
  - 메시지가 사람이 읽을 수 있는 형태 (디버깅 쉬움)
  - Flipper 같은 외부 도구가 메시지를 그대로 캡처 가능
  - 스레드 안전 (불변 문자열)

❌ 단점
  - 모든 호출에 O(n) 인코딩·디코딩
  - 큰 바이너리(이미지·오디오)에 base64를 강제
  - 타입 정보 손실 (Date, Map, Set, BigInt, 클래스 인스턴스)
  - 메모리 압박: 페이로드의 1~2배가 직렬화 동안 임시 할당
  - 디버깅 가능하다는 장점이 100KB 이상에서는 무의미 (사람이 못 읽음)

언제 직렬화가 충분한가:
  - 호출 빈도 낮음 + 페이로드 작음
  - 결과를 비동기로 받아도 무관한 작업
  - 디버깅이 중요한 개발 시점

언제 직렬화가 병목인가:
  - 60fps 빈도의 작은 메시지 (제스처)
  - 100KB 이상의 큰 페이로드 (이미지)
  - 동기 응답이 필요한 측정 (레이아웃)
  → 이 부족이 JSI의 동기·직접 호출 설계 동기
```

---

## 📌 핵심 정리

```
모든 Bridge 호출은 변환의 연속이다
  JS 객체 → 큐 표현 → JSON 문자열(또는 NativeArray) → ObjC/Java 타입

직렬화 가능 타입 매핑
  스칼라: null/bool/number/string → 1:1
  컬렉션: array/object → 1:1 (단 plain object만)
  함수: callbackId 정수로 치환
  Promise: resolve/reject 콜백 두 개의 ID로 치환
  Date/Map/Set/BigInt/Symbol: 손실 또는 변형

비용은 페이로드 크기에 거의 O(n)
  100KB가 약 12ms → 60fps 한 프레임 예산을 거의 다 잡아먹음
  base64 인코딩된 이미지는 원본 크기의 약 1.33배

호출 1건당 가공비도 무시 못함
  300μs(Bridge) vs 3μs(JSI) — 약 100배
  빈도가 높은 시나리오에서 차이가 누적

직렬화의 진짜 비용은 "비동기 강제"
  값은 큐를 통해 가야 하므로 동기 반환 불가
  레이아웃 측정 결과를 즉시 받을 수 없음 (다음 챕터 주제)

다음 챕터 예고
  03 → 직렬화·비동기·배치 지연이 만드는 구체적 한계
  04 → 3스레드가 메시지를 차례로 전달하는 흐름
  05 → 스크롤·제스처·애니메이션이 끊기는 실제 시나리오
```

---

## 🤔 생각해볼 문제

**Q1.** RN이 JSON 대신 MessagePack 같은 바이너리 직렬화를 택했다면 성능이 얼마나 좋아졌을까? 그럼에도 RN이 JSON을 고른 이유는 무엇이었을까?

**Q2.** 같은 객체를 100번 보내면 JSON.stringify가 100번 일어난다. 만약 객체가 불변이라는 보장이 있다면 어떤 최적화가 가능했을까? 왜 RN은 그 최적화를 하지 않았는가?

**Q3.** Promise를 콜백 두 개의 ID로 환원하는 방식은 정상 흐름에서는 잘 동작한다. 그러나 JS 측 Promise를 abort/cancel하려고 하면 어떤 문제가 생기는가? 네이티브 측 작업은 어떻게 되는가?

> 💡 **해설**
>
> **Q1.** MessagePack이나 CBOR 같은 바이너리 포맷은 JSON 대비 인코딩 속도 1.5~3배, 페이로드 크기 30~60% 감소가 일반적이다. 같은 100KB 페이로드 12ms가 4~6ms 정도로 줄어들 여지가 있었다. 그러나 RN이 JSON을 택한 이유는 세 가지다. 첫째, 2015년경 모든 JS 엔진이 JSON.stringify/parse를 C++ 네이티브로 매우 최적화한 상태였고, MessagePack을 JS로 구현하면 오히려 느려질 수 있었다. 둘째, 디버깅 시 메시지가 사람이 읽을 수 있어야 한다는 가치(Flipper, 콘솔 로그)가 컸다. 셋째, 양쪽 플랫폼이 표준 라이브러리로 JSON을 지원해 추가 의존성이 없었다. 즉 "이미 빠르고 표준이며 디버깅 가능"한 JSON이 합리적 디폴트였고, 진짜 해법은 직렬화 자체를 제거하는 JSI였다.
>
> **Q2.** 객체가 불변이라면 [1] 객체별 stringify 결과 캐싱(weak map), [2] 객체 ID를 도입해 두 번째 호출부터는 ID만 보내고 네이티브 측이 캐시 조회, [3] structural sharing으로 변경된 키만 patch 전송 같은 최적화가 가능하다. RN이 이를 하지 않은 이유는 [1] JS에서 객체 불변성 보장이 어려움(Object.freeze는 얕다), [2] 캐시 키(객체 identity) 추적이 GC와 충돌, [3] 네이티브 측 캐시의 일관성 관리가 복잡, [4] 무엇보다 RN은 "모든 JS 객체가 호출마다 새로 만들어진다"는 React 패턴을 따른다. 같은 식별자의 객체를 재사용한다고 가정하기 어렵다. 진짜 해결은 직렬화 자체를 제거하는 JSI이고, JSI는 객체 참조를 직접 들고 다닌다.
>
> **Q3.** Promise abort는 Bridge에 본질적 한계를 드러낸다. JS 측에서 Promise를 reject한다고 해서 큐에 이미 들어간 [moduleId, methodId, args, callbackId] 메시지를 회수할 방법이 없다. 네이티브 측은 그 작업(예: 사진 100장 로딩)을 끝까지 수행한 뒤 콜백을 부르려 한다. 그때 JS 측 `_callbacks[id]`가 이미 cleanup되었다면 무시되지만, 자원(메모리, 디스크 I/O)은 이미 소비된 뒤다. 더 나쁜 경우 콜백이 stale 상태에서 호출되면 사라진 컴포넌트가 setState를 호출해 경고가 발생한다. 해결책으로 RN은 [1] AbortSignal을 args에 포함해 네이티브 측이 주기적으로 폴링, [2] 모듈마다 cancel 메서드를 별도로 정의(별도 메시지로 cancel 보냄)하는 패턴을 권장한다. 둘 다 비동기·메시지 기반이라는 한계를 우회할 뿐 본질적 해결은 아니다. JSI에서는 동기 호출과 직접 객체 참조로 이 문제가 자연스럽게 해소된다.

---

<div align="center">

**[⬅️ 이전: Bridge 구조](./01-bridge-structure.md)** | **[다음: Bridge의 한계 ➡️](./03-bridge-limitations.md)**

</div>
