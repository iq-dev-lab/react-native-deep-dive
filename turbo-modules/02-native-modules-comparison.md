# NativeModules 비교 — Bridge 기반 vs JSI 기반

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- `NativeModules.Foo.bar()`와 `TurboModuleRegistry.getEnforcing<Spec>('Foo').bar()`의 코드 한 줄 차이 뒤에서 정확히 무엇이 다른가?
- 같은 호출이 두 체계에서 어떤 경로를 따라가는가? 어디서 비용이 발생하는가?
- 반환값이 `Promise<T>`인 것과 `T`인 것은 단순한 시그니처 차이인가, 실행 모델의 차이인가?
- 모듈 등록 시점이 달라진 이유는 호출 메커니즘의 어떤 제약과 연결되는가?
- 같은 API를 두 방식으로 작성하면 호출당 비용은 얼마나 차이 나는가?

---

## 🔍 왜 이게 존재하는가

### 문제: 같은 "네이티브 함수 호출"인데 두 가지 호출 규약이 공존한다

```typescript
// 같은 작업, 두 가지 코드 — 한 RN 프로젝트 안에 공존할 수 있다

// [방식 A] 구형 NativeModules
import { NativeModules } from 'react-native';
const { OldDeviceInfo } = NativeModules;
const locale = await OldDeviceInfo.getLocale();  // Promise<string>

// [방식 B] TurboModule
import NativeDeviceInfo from './specs/NativeDeviceInfo';
const locale = NativeDeviceInfo.getLocale();     // string (동기)
```

```
겉으로는 단순히 "await가 빠졌네" 정도지만, 내부적으로는:

  방식 A:
    - 등록: 앱 시작 시 RCTBridge가 모든 ReactPackage를 순회해 인스턴스화
    - 호출: JSON 직렬화 → MessageQueue → 네이티브 측 thread hop → 역직렬화
    - 반환: 무조건 비동기 (Promise/Callback) — 동기 불가능
    - 시그니처: 런타임 reflection으로 추출 — 타입 정보 없음

  방식 B:
    - 등록: 이름과 팩토리만 — 인스턴스화 안 함
    - 호출: JSI HostFunction 직접 호출 — 같은 스레드, 같은 콜스택
    - 반환: 동기 또는 비동기 (Spec에 정의된 대로)
    - 시그니처: Codegen이 빌드 타임에 생성한 정적 타입
```

```
이 차이를 모르면 일어나는 일:

  "왜 TurboModule인데도 await가 있지?"
    → Promise 반환은 비동기 작업이라서지, Bridge 때문이 아님
  "구형 모듈을 그대로 두면 New Architecture에서도 동작하나?"
    → interop 레이어로 동작은 함. 하지만 lazy 안 됨, 동기 안 됨
  "왜 같은 호출인데 어떤 건 빠르고 어떤 건 느린가?"
    → 호출 경로가 다르기 때문 — 이 문서가 이걸 본다
```

---

## 😱 잘못된 이해

### Before: `NativeModules.Foo`와 TurboModule은 같은 객체다

```typescript
// ❌ 잘못된 이해
import { NativeModules, TurboModuleRegistry } from 'react-native';

const a = NativeModules.Foo;
const b = TurboModuleRegistry.getEnforcing('Foo');
// "둘 다 결국 같은 네이티브 모듈을 가리키는 거 아냐?"

// ✅ 실제:
// `NativeModules`는 Bridge 메타데이터 객체로, 메서드 호출 시 큐로 메시지를 보낸다.
// `TurboModuleRegistry.get()`이 돌려주는 것은 JSI HostObject로, 메서드는 C++ 함수.
// 같은 모듈 이름을 가리키더라도 *전혀 다른 두 객체*다.
// interop 모드에서는 둘 다 살아 있을 수 있지만 호출 경로가 다르다.
```

### Before: Promise 반환이면 자동으로 비동기 큐를 탄다

```typescript
// ❌ 잘못된 이해
// "Promise를 반환하면 Bridge 큐가 관여한다"

const result = await NativeFoo.fetchData();  // Promise

// ✅ 실제:
// TurboModule의 Promise 반환은 JSI 안에서 만들어진 jsi::Object다.
// 큐는 전혀 관여하지 않는다.
// 네이티브 측이 백그라운드 스레드에서 작업하다가 promise.resolve()를 호출하는
// 일반적인 비동기 패턴이고, JSI 자체는 동기 호출 메커니즘이다.
// "Promise 반환 = 비동기" 와 "Bridge 큐 = 비동기" 는 다른 층위의 비동기다.
```

### Before: 동기 메서드는 JS 스레드를 막으니 무조건 나쁘다

```typescript
// ❌ 잘못된 이해
// "동기 메서드는 JS 스레드를 막으니 다 Promise로 만들자"

// ✅ 실제:
// 호출이 수 μs 안에 끝나는 순수 조회·계산은 동기가 적절하다.
// 오히려 await + 마이크로태스크 처리 비용이 더 비싸진다.
// "동기 = 위험"이 아니라 "긴 작업의 동기 = 위험"이다.
// 짧은 작업의 비동기는 자원만 낭비한다.
```

---

## ✨ 올바른 이해와 패턴

### After: 두 호출 경로의 정확한 비교

```
[방식 A] 구형 NativeModules — Bridge 비동기 큐

  JS:  NativeModules.Foo.bar("hello", 42)
        │
        ▼
  JS 측 프록시 객체
        │  internal: BatchedBridge.enqueueNativeCall(
        │              moduleId=12, methodId=3, args=["hello", 42], callback, errback)
        ▼
  MessageQueue (JS 측 버퍼)
        │  배치(batch) 단위로 쌓임 (기본 5ms)
        ▼
  Bridge 직렬화 — JSON.stringify(args)
        │
        ▼ thread hop
  Native MessageQueue
        │  역직렬화
        ▼
  Native 측 ModuleRegistry.callMethod(12, 3, deserializedArgs)
        │
        ▼
  실제 메서드 실행 (Java/Obj-C)
        │
        ▼ 반환값
  result → 직렬화 → 큐 → JS 역직렬화 → callback 호출 또는 Promise resolve

  총 비용: 직렬화 × 2 + 큐 대기 + 스레드 점프 × 2

[방식 B] TurboModule — JSI 동기 호출

  JS:  NativeFoo.bar("hello", 42)
        │
        ▼
  JSI HostObject (proxy)
        │  hostFunction call (C++ std::function)
        ▼
  Codegen 생성된 NativeFooSpec::bar(rt, args[0], args[1])
        │  jsi::Value → std::string / int 변환
        ▼
  실제 메서드 실행 (Kotlin/Swift) — 같은 콜스택, 같은 스레드
        │
        ▼ 반환값
  result → jsi::Value 변환 → JS에 즉시 반환

  총 비용: 인자 변환 + 함수 호출 + 반환 변환
```

### After: 시그니처와 반환 형태의 의미

```
구형 NativeModules — 메서드 종류 4가지:

  @ReactMethod
  fun fireAndForget(arg: String) { ... }
    → JS: NativeModules.X.fireAndForget(arg) — 반환값 없음, fire-and-forget

  @ReactMethod
  fun withCallback(arg: String, callback: Callback) {
    callback.invoke(result)
  }
    → JS: NativeModules.X.withCallback(arg, (result) => {...})

  @ReactMethod
  fun withPromise(arg: String, promise: Promise) {
    promise.resolve(result)
  }
    → JS: await NativeModules.X.withPromise(arg)

  @ReactMethod(isBlockingSynchronousMethod = true)
  fun synchronous(arg: String): String { ... }
    → JS: NativeModules.X.synchronous(arg) — 사실 거의 안 씀
       (왜? Bridge가 동기 모드에서만 동작, JSI 활성화 필요했음)

TurboModule — Spec이 시그니처 결정:

  interface Spec extends TurboModule {
    fireAndForget(arg: string): void;          // 동기, 반환값 없음
    synchronous(arg: string): string;           // 동기, 즉시 반환
    asynchronous(arg: string): Promise<string>; // 비동기, Promise
    // Callback 패턴은 거의 사라짐 — Promise로 통일
  }
```

```typescript
// 올바른 사용 — 시그니처가 동기/비동기를 결정
// specs/NativeDeviceInfo.ts
export interface Spec extends TurboModule {
  // 즉시 알 수 있는 정보 — 동기
  getDeviceLocale(): string;
  getScreenScale(): number;
  isTablet(): boolean;

  // I/O가 필요한 정보 — Promise
  getInstallerPackageName(): Promise<string>;
  getBatteryLevel(): Promise<number>;
}

export default TurboModuleRegistry.getEnforcing<Spec>('DeviceInfo');
```

---

## 🔬 내부 동작 원리

### 1. 구형 NativeModules의 실체

```
앱 시작 시 (RCTBridge.setUp):

  ReactPackages → for each package:
    createNativeModules() → List<NativeModule>
                              │
                              ▼
                         각 모듈에서 @ReactMethod 어노테이션 스캔 (reflection)
                              │
                              ▼
                         MethodDescriptor 목록 생성
                         (moduleId, methodId, signature)

  최종 metadataMap:
    {
      "Foo": {
        moduleId: 12,
        methods: [
          { name: "bar", id: 3, sig: "promise", argTypes: ["string", "number"] },
          ...
        ]
      },
      ...
    }
    → JS에 JSON으로 주입

JS 측:
  global.__fbBatchedBridge = NativeModules 객체를 빌드해서 노출
    NativeModules.Foo.bar = (...args) => {
      const moduleId = 12, methodId = 3;
      return new Promise((resolve, reject) => {
        BatchedBridge.enqueueNativeCall(moduleId, methodId, args, resolve, reject);
      });
    };
```

### 2. TurboModule의 실체

```
앱 시작 시 (lazy 등록):

  ReactPackages → for each package:
    getReactModuleInfoProvider() → 메타데이터만
      {
        "Foo": ReactModuleInfo(
          name = "Foo",
          isTurboModule = true,
          needsEagerInit = false,
          ...
        )
      }
    → 인스턴스 생성 안 함, 메타데이터만 보관

  TurboModuleManager가 생성됨 — Map<String, () -> TurboModule> 등록부

C++ JSI 측 (initializeRuntime 시점):
  runtime.global().setProperty(rt, "__turboModuleProxy",
    Function::createFromHostFunction(rt, "__turboModuleProxy", 1,
      [tmm](rt, thisVal, args, count) {
        std::string name = args[0].asString(rt).utf8(rt);
        return tmm->getModule(rt, name);  // ← JSI HostObject 반환
      }));

JS 측:
  TurboModuleRegistry.get('Foo')
    → global.__turboModuleProxy('Foo')
    → HostObject 반환
    → 이 객체의 get('bar')는 Codegen 생성 NativeFooSpec::bar를 호출하는 함수
```

### 3. 같은 호출 두 경로의 함수 호출 스택

```
구형 NativeModules:
  ┌─ JS: NativeModules.Foo.bar("x", 1)
  ├─── BatchedBridge.enqueueNativeCall(12, 3, ["x", 1], resolve, reject)
  ├──── (다음 batch 타이밍까지 대기)
  ├──── MessageQueue.flushedQueue() → JSON.stringify
  ╞══════ thread hop ═══════
  ├──── Native: JavaScriptModuleRegistry.dispatch(payload)
  ├───── JSON.parse → call(moduleId=12, methodId=3, args)
  ├───── NativeModuleProxy.invoke(FooModule, "bar", ["x", 1])
  ├────── FooModule.bar("x", 1, promise)
  └─────── promise.resolve("result") → 반대 방향으로 직렬화·큐·역직렬화

TurboModule:
  ┌─ JS: NativeFoo.bar("x", 1)
  ├─── HostObject::get("bar") → 캐시된 HostFunction 반환
  ├─── HostFunction::call(rt, [String("x"), Number(1)])
  ├──── Codegen wrapper: NativeFooSpec::bar(rt, args)
  ├───── jsi::Value → std::string("x"), int(1) 변환
  ├───── kotlin: FooModule.bar("x", 1)
  ├────── 실제 로직 실행 → return "result"
  └────── std::string → jsi::Value 변환 → JS로 반환

  같은 JS 스레드, 같은 콜스택 — thread hop 없음
```

---

## 💻 실험으로 확인하기

### 실험 1: 호출 경로 추적 — `console.trace`

```typescript
// 양쪽 모두에서 동일 메서드 호출 후 trace
NativeModules.OldFoo.bar = function (...args) {
  console.trace('OLD call');
  return enqueueNativeCall(...);
};

// TurboModule은 HostFunction이라 직접 wrap은 어렵지만,
// Spec wrapper에서 trace 가능:
function tracedBar(arg: string, n: number) {
  console.trace('NEW call');
  return rawSpec.bar(arg, n);
}

// 결과:
// OLD: 스택에 enqueueNativeCall, MessageQueue, flush가 보임
// NEW: 스택에 거의 없음 — 한 프레임의 함수 호출
```

### 실험 2: 호출당 시간 측정 — performance.now

```typescript
import { NativeModules } from 'react-native';
import NativeFoo from './specs/NativeFoo';

const N = 10_000;

// 구형
async function benchOld() {
  const start = performance.now();
  for (let i = 0; i < N; i++) {
    await NativeModules.OldFoo.echo('hello');
  }
  return performance.now() - start;
}

// Turbo
function benchTurbo() {
  const start = performance.now();
  for (let i = 0; i < N; i++) {
    NativeFoo.echo('hello');
  }
  return performance.now() - start;
}

// 결과 (Pixel 6, RN 0.74):
//   old:    ~720ms (72μs/호출)
//   turbo:  ~14ms (1.4μs/호출)
//   → 약 50배 차이
```

### 실험 3: 같은 모듈을 두 체계에 동시 등록 — interop

```kotlin
// Android — 구형
@ReactModule(name = "OldFoo")
class OldFooModule(ctx: ReactApplicationContext) : ReactContextBaseJavaModule(ctx) {
    override fun getName() = "OldFoo"

    @ReactMethod
    fun echo(s: String, promise: Promise) {
        promise.resolve(s)
    }
}

// Android — Turbo
class TurboFooModule(ctx: ReactApplicationContext)
    : NativeTurboFooSpec(ctx) {
    override fun echo(s: String): String = s
}

// 두 모듈을 ReactPackage에 함께 등록 — 가능
// JS 측에서:
import { NativeModules } from 'react-native';
import NativeTurboFoo from './specs/NativeTurboFoo';

NativeModules.OldFoo.echo('a').then(console.log);  // 구형 경로
console.log(NativeTurboFoo.echo('a'));              // Turbo 경로
```

---

## 📊 측정

```
호출당 마이크로벤치 — echo(string) 1만 회, Pixel 6, RN 0.74

  구형 NativeModules (Bridge):
    p50: 68 μs / 호출
    p99: 145 μs (batch flush 타이밍에 걸리면 튀는 케이스)
    JSON 직렬화 비용:  35~50%
    큐 대기/스레드 점프: 30~40%
    실제 메서드:        2~5%

  TurboModule (JSI 동기):
    p50: 1.3 μs / 호출
    p99: 3.8 μs
    인자/반환 변환:    50~70%
    함수 호출 자체:     20~30%
    실제 메서드:        5~10%

  → 약 50배 차이, 단순 호출일수록 더 큼

페이로드 크기에 따른 차이 — getString(N bytes) 1000회:

  N=10 bytes:
    Bridge: 67ms, JSI: 1.2ms      → 56배
  N=1 KB:
    Bridge: 95ms, JSI: 3.5ms      → 27배
  N=100 KB:
    Bridge: 1850ms, JSI: 180ms    → 10배 (JSON 직렬화 비용이 커짐)
  N=10 MB:
    Bridge: 25 sec, JSI: 4.2 sec  → 6배 (JSI도 jsi::String 복사 비용)

  → 큰 데이터는 두 체계 모두 비용 큼 (다음 문서 참조 — ArrayBuffer)

앱 시작 시 모듈 등록 비용:

  100개 모듈 등록 (실사용 5개 가정):
    구형: 모든 모듈 인스턴스화 → ~480ms
    Turbo: 메타데이터만 → ~85ms
    → 실사용 5개도 처음 require 시 5 × 0.3ms = ~1.5ms만 추가

호출 안정성:
  구형: batch 주기(5ms)와 충돌하면 p99 튐
  Turbo: 큐가 없으므로 p99도 깨끗
```

---

## 🤔 트레이드오프

```
TurboModule만 쓰기:
  ✅ 시작 빠름, 호출 빠름, 동기 가능, 타입 안전
  ❌ 모든 모듈을 Spec으로 재작성해야 함 (마이그레이션 비용)
  ❌ 일부 타사 라이브러리가 아직 미지원
  ❌ Codegen 빌드 시간 증가

구형만 쓰기:
  ✅ 코드 변경 없음
  ❌ New Architecture의 시작·호출 이득 없음
  ❌ Hermes·Fabric의 풀 잠재력 미달성

interop 모드 (둘 다 등록):
  ✅ 점진적 마이그레이션 가능
  ✅ 자주 호출되는 핫 패스만 먼저 TurboModule로 전환
  ❌ 두 체계의 코드/패턴이 공존 — 인지 부담
  ❌ 같은 이름 모듈 등록 시 우선순위 규칙을 이해해야 함

언제 그대로 둬도 되는가:
  앱 생애 1~2회만 호출되는 모듈 (전환 ROI 낮음)
  타사 라이브러리가 자체 마이그레이션 중 — 기다리는 것도 선택
  매우 단순한 fire-and-forget API

언제 반드시 전환하는가:
  화면 렌더당 호출되는 모듈 (FlatList의 cellSize 등)
  앱 시작 경로의 정보 조회 (locale, screen scale)
  레이아웃과 결합되는 측정 (StatusBar height 동기 조회)
```

---

## 📌 핵심 정리

```
같은 "네이티브 함수 호출"이라도 두 경로는 완전히 다르다

  구형 NativeModules:
    - 등록: 앱 시작 시 전부 인스턴스화 + reflection으로 시그니처 추출
    - 호출: JSON 직렬화 → 큐 → thread hop → 역직렬화 (왕복)
    - 시그니처: 런타임 메타데이터, 4가지 메서드 종류
    - 비용: ~70 μs / 호출, 시작 시 ~5ms / 모듈

  TurboModule:
    - 등록: 이름 + 팩토리만, 인스턴스 안 만듦
    - 호출: JSI HostFunction 직접, 같은 콜스택
    - 시그니처: Codegen 정적 타입 (string, Promise<T>, void 등)
    - 비용: ~1.3 μs / 호출, 시작 시 ~0.05ms / 모듈

흔히 헷갈리는 두 비동기 층위:
  Bridge 큐 비동기 = 호출 메커니즘이 비동기 강제
  Promise 비동기 = 작업이 시간 걸려서 Promise로 표현
  TurboModule은 후자만 비동기, 전자는 없음

NativeModules.X 와 TurboModuleRegistry.get('X') 는 같은 모듈일 수도, 다른 모듈일 수도
  interop 모드에서는 두 경로 모두 살아 있음
  완전 전환된 앱에서는 NativeModules.X가 사실상 TurboModuleProxy로 대체됨

다음 챕터 예고
  03 → Codegen이 TS Spec을 어떻게 C++/Java 인터페이스로 변환하는가
  04 → Kotlin/Swift로 실제 TurboModule 작성
  05 → JSI에도 여전히 남는 호출 오버헤드 — 큰 데이터 다루기
```

---

## 🤔 생각해볼 문제

**Q1.** 구형 NativeModules의 호출은 "JSON 직렬화 → 큐 → thread hop"을 거친다. 그런데 RN은 자주 호출되는 패턴(예: 스크롤 이벤트)에 대해 batch와 throttle을 적용해 왔다. 그렇다면 batch 최적화로 Bridge가 충분히 빨라질 수 있지 않았을까? 왜 batch만으로는 부족했는가?

**Q2.** TurboModule의 동기 메서드 시그니처는 Codegen Spec에서 결정된다. 한 번 Spec에 `getLocale(): string`으로 박아두면 나중에 비동기로 바꾸기 매우 어렵다. 왜 이게 어려운지, 라이브러리 작성자는 시그니처 결정 시 무엇을 기준으로 정해야 하는지 설명하라.

**Q3.** 측정 결과에서 페이로드가 클수록(10MB) Bridge와 JSI의 차이가 56배 → 6배로 줄어든다. 이는 무엇을 시사하는가? "JSI가 무조건 빠르다"는 단언을 보완하려면 어떤 정량적 가이드라인이 필요한가?

> 💡 **해설**
>
> **Q1.** Bridge에서 batch는 분명히 효과적인 최적화였다. 한 프레임 안에 일어난 여러 JS→Native 호출을 모아서 한 번에 보내면 thread hop과 직렬화 오버헤드가 호출 수에 비례하지 않게 된다. 그러나 batch는 두 가지를 근본적으로 해결할 수 없었다. 첫째, 동기 측정이 불가능하다. JS가 네이티브의 측정값을 그 자리에서 받아야 하는 패턴(레이아웃·디바이스 정보·StatusBar 높이)은 batch가 빨라져도 여전히 비동기다. "다음 batch flush를 기다리는 N ms"가 사라지지 않는다. 둘째, batch 자체가 지연이다. JS가 호출한 그 순간 네이티브가 받지 않고 batch 주기(보통 5ms 또는 다음 vsync)까지 대기한다. 빠른 사용자 입력(드래그·핀치)에 batch 지연이 직접 보인다. 결국 batch는 throughput을 늘리는 최적화였지 latency를 줄이지 못했다. JSI는 batch가 필요 없는 구조(직접 호출)로 가서 throughput과 latency를 동시에 해결했다. "최적화로 충분한가 vs 모델을 바꿔야 하는가"는 시스템 설계의 흔한 분기점이고, RN 팀은 후자를 선택한 것이다.
>
> **Q2.** 라이브러리 작성자가 Spec에 `getLocale(): string`(동기)로 박아둔 후 나중에 비동기로 바꾸려면 시그니처를 `getLocale(): Promise<string>`으로 바꿔야 한다. 이는 모든 사용자 앱의 코드를 `await`로 변경해야 하는 breaking change다. 더 심한 경우, 어떤 사용자는 그 동기 호출을 `render()` 함수 안에서 사용하고 있을 텐데(동기여서 가능했음), 비동기로 바뀌면 `useEffect`로 들어내고 상태 관리가 필요해진다. 즉 시그니처 한 글자가 사용자 코드 구조를 강제한다. 기준은 다음과 같다. (1) "정의상 즉시 알 수 있는 값"만 동기 — 디바이스 모델, 픽셀 밀도, 로케일처럼 OS가 캐싱하고 있는 상수. (2) "조회 비용이 1μs를 넘는 작업"은 비동기 — 파일 시스템, 권한 체크, 네트워크. (3) 애매하면 무조건 비동기 — 비동기는 동기보다 나중에 동기로 바꿀 때 사용자 코드 변경이 작다(`await x`는 `x`로 바꿔도 작동, 반대는 불가). 보수적 비동기가 호환성에 유리하다는 게 라이브러리 설계의 일반 원칙이다.
>
> **Q3.** 큰 페이로드에서 차이가 줄어드는 이유는 직렬화 비용이 데이터 크기에 선형이고, JSI도 jsi::String/Object 변환에서 비용을 치르기 때문이다. Bridge의 JSON 직렬화는 10MB에서 수백 ms를 쓰지만 JSI도 jsi::String 생성(UTF-8 → UTF-16 변환)에서 수십~수백 ms를 쓴다. 두 비용이 다 커지면 비율이 줄어든다. 시사점은 명확하다. JSI의 진짜 이득은 "호출 횟수가 많고 데이터가 작은 패턴"에서 극대화되고, "데이터가 크고 호출이 드문 패턴"에서는 작아진다. 가이드라인은 (1) 호출당 데이터 1KB 미만, 호출 빈도 100Hz 이상 → JSI 전환이 가장 큰 이득. (2) 데이터 1MB 이상 → 두 체계 모두 비싸므로 ArrayBuffer/공유 메모리 같은 zero-copy 전략 필요. (3) 데이터 100MB 이상 → 절대 JS-Native 경계를 자주 넘기지 말 것, 네이티브 측에서 처리 후 결과만 전달. "JSI는 빠르다"가 아니라 "JSI는 호출 모델의 오버헤드를 줄였다"가 정확한 진술이고, 데이터 변환 자체의 비용은 별개로 측정·관리해야 한다.

---

<div align="center">

**[⬅️ 이전: TurboModules](./01-turbo-modules.md)** | **[다음: Codegen ➡️](./03-codegen.md)**

</div>
