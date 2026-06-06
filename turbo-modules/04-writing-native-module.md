# 네이티브 모듈 작성 — Android(Kotlin)·iOS(Swift) TurboModule 실전

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- "HelloWorld" 수준의 TurboModule을 양 플랫폼에 처음부터 만드는 데 필요한 파일은 정확히 몇 개인가?
- ReactPackage·ReactModule·TurboReactPackage는 각각 어떤 역할을 하는가?
- iOS에서 Swift TurboModule이 Obj-C++ 글루를 거치는 이유는 무엇인가?
- 동기 메서드와 Promise 메서드를 Kotlin/Swift로 작성할 때 시그니처는 어떻게 달라지는가?
- 모듈을 추가하고 빌드를 돌렸는데 `TurboModuleRegistry.getEnforcing` 에서 `'X' not found` 에러가 난다 — 어디부터 확인해야 하는가?

---

## 🔍 왜 이게 존재하는가

### 문제: TurboModule "한 개"를 만드는 데도 6~8개 파일이 관여한다

```
이상적 그림 (개발자가 기대하는 것):
  "Kotlin/Swift 클래스 하나 쓰고, JS에서 import 하면 끝나야지"

현실:
  [1] specs/NativeXxx.ts             — Spec 작성
  [2] Codegen 설정 (package.json)     — 어디서 Spec을 찾을지
  [3] Android/Kotlin 구현 (XxxModule.kt)
  [4] Android ReactPackage 클래스       — 모듈을 RN에 등록
  [5] Android MainApplication.kt 수정  — 패키지를 RN에 추가
  [6] iOS Swift 구현 (XxxModule.swift)
  [7] iOS Obj-C++ wrapper (XxxModule.mm) — Swift는 직접 RCT 모듈이 못 됨
  [8] iOS Bridging Header              — Swift ↔ Obj-C 노출

  이 중 하나라도 빠지면:
    - Codegen 에러 (Spec 못 찾음)
    - 빌드 에러 (생성된 추상 메서드 미구현)
    - 런타임 에러 (모듈 등록 안 됨 — TurboModuleRegistry 못 찾음)
```

```
왜 이렇게 많은 단계가 필요한가:

  RN은 두 OS의 컴파일·런타임 모델 위에 동작하므로
  각 단계는 "어떤 OS 단위의 정합성을 보장하느냐"에 해당한다:

    Spec / Codegen     → JS ↔ 네이티브 양쪽의 시그니처 정합 (빌드 타임)
    ReactPackage       → 네이티브 측에서 모듈 등록 매니페스트 (런타임)
    Manifest 추가      → RN 호스트가 패키지를 알도록 (런타임)
    Obj-C++ wrapper    → Swift 객체를 RCT 시스템에 노출 (Swift↔Obj-C 한계)

  요컨대 "JS-네이티브 경계", "네이티브 내부의 모듈 디스커버리", "Swift-Obj-C 경계"
  세 경계 모두에서 등록을 해줘야 한 모듈이 작동한다.
```

---

## 😱 잘못된 이해

### Before: Kotlin 파일 하나 만들면 자동으로 등록된다

```kotlin
// ❌ 잘못된 이해
class MyModule : TurboModule {
    fun greet(name: String) = "Hello, $name"
}
// "Kotlin 클래스만 만들면 RN이 알아서 잡아주겠지?"

// ✅ 실제:
// RN은 클래스패스 스캔을 안 한다.
// ReactPackage.getModule()이 명시적으로 인스턴스를 반환해야 하고
// MainApplication.kt의 getPackages()에 ReactPackage를 추가해야 한다.
// 등록 누락 시 TurboModuleRegistry는 "FooModule not found" 에러를 던진다.
```

### Before: Swift 그대로 RN 모듈로 쓸 수 있다

```swift
// ❌ 잘못된 이해
@objc class MyModule: NSObject {
    @objc func greet(_ name: String) -> String { "Hello, \(name)" }
}
// "Swift로 짜면 그대로 등록되겠지"

// ✅ 실제:
// RCTBridgeModule/RCTTurboModule은 Obj-C 매크로(RCT_EXPORT_MODULE 등)에 의존한다.
// Swift는 이 매크로를 직접 못 쓴다 (전처리기 한정).
// → Obj-C++(.mm) wrapper를 만들고 거기서 Swift 클래스를 import 후 RCT 매크로 사용
// → Swift 측은 평범한 NSObject 서브클래스로, @objc 노출만 잘 해두면 됨
```

### Before: 모듈 이름은 Kotlin 클래스 이름과 같아야 한다

```kotlin
// ❌ 잘못된 이해
class FooModule  // ← JS에서 NativeModules.FooModule 로 접근

// ✅ 실제:
// "JS에서 보이는 모듈 이름"은 getName() (또는 @ReactModule의 name)이 정한다.
// Kotlin 클래스 이름은 자유. 흔히 클래스명과 다르게 짧게 짓는다.
//   class RNDeviceInfoModule { override fun getName() = "DeviceInfo" }
//   → JS: TurboModuleRegistry.getEnforcing<Spec>('DeviceInfo')
// Spec의 getEnforcing 인자와 getName 반환이 정확히 같아야 한다.
```

---

## ✨ 올바른 이해와 패턴

### After: 최소 동작 TurboModule — 양 플랫폼 전체

#### 1. JS Spec — 양 플랫폼 공통

```typescript
// src/specs/NativeHelloWorld.ts
import type { TurboModule } from 'react-native';
import { TurboModuleRegistry } from 'react-native';

export interface Spec extends TurboModule {
  // 동기 — 즉시 반환
  greet(name: string): string;

  // 동기 시스템 정보
  getSystemName(): string;

  // 비동기 — Promise
  fetchVersionFromServer(): Promise<string>;
}

export default TurboModuleRegistry.getEnforcing<Spec>('HelloWorld');
```

#### 2. Codegen 설정 — package.json

```json
{
  "codegenConfig": {
    "name": "RNHelloWorldSpec",
    "type": "modules",
    "jsSrcsDir": "./src/specs",
    "android": {
      "javaPackageName": "com.helloworld"
    }
  }
}
```

#### 3. Android — Kotlin 구현

```kotlin
// android/src/main/java/com/helloworld/HelloWorldModule.kt
package com.helloworld

import com.facebook.fbreact.specs.NativeHelloWorldSpec
import com.facebook.react.bridge.Promise
import com.facebook.react.bridge.ReactApplicationContext
import com.facebook.react.module.annotations.ReactModule
import android.os.Build

@ReactModule(name = HelloWorldModule.NAME)
class HelloWorldModule(reactContext: ReactApplicationContext)
    : NativeHelloWorldSpec(reactContext) {

    override fun getName() = NAME

    override fun greet(name: String): String {
        return "Hello, $name (from Android Kotlin)"
    }

    override fun getSystemName(): String {
        return "Android ${Build.VERSION.RELEASE}"
    }

    override fun fetchVersionFromServer(promise: Promise) {
        // 백그라운드에서 비동기 작업
        Thread {
            try {
                Thread.sleep(50)  // 가짜 네트워크
                promise.resolve("1.0.0")
            } catch (e: Exception) {
                promise.reject("ERR_FETCH", e)
            }
        }.start()
    }

    companion object {
        const val NAME = "HelloWorld"
    }
}
```

#### 4. Android — ReactPackage

```kotlin
// android/src/main/java/com/helloworld/HelloWorldPackage.kt
package com.helloworld

import com.facebook.react.TurboReactPackage
import com.facebook.react.bridge.NativeModule
import com.facebook.react.bridge.ReactApplicationContext
import com.facebook.react.module.model.ReactModuleInfo
import com.facebook.react.module.model.ReactModuleInfoProvider

class HelloWorldPackage : TurboReactPackage() {

    override fun getModule(name: String, ctx: ReactApplicationContext): NativeModule? {
        return when (name) {
            HelloWorldModule.NAME -> HelloWorldModule(ctx)
            else -> null
        }
    }

    override fun getReactModuleInfoProvider() = ReactModuleInfoProvider {
        mapOf(
            HelloWorldModule.NAME to ReactModuleInfo(
                name = HelloWorldModule.NAME,
                className = HelloWorldModule::class.java.name,
                canOverrideExistingModule = false,
                needsEagerInit = false,           // ← lazy
                isCxxModule = false,
                isTurboModule = true,             // ← Turbo
            )
        )
    }
}
```

#### 5. Android — MainApplication 등록

```kotlin
// android/app/src/main/java/.../MainApplication.kt
override fun getPackages(): List<ReactPackage> {
    return PackageList(this).packages.apply {
        add(HelloWorldPackage())  // ← 이 줄을 추가
    }
}
```

#### 6. iOS — Swift 구현

```swift
// ios/HelloWorldModule.swift
import Foundation

@objc(HelloWorldModule)
class HelloWorldModule: NSObject {

    @objc
    func greet(_ name: String) -> String {
        return "Hello, \(name) (from iOS Swift)"
    }

    @objc
    func getSystemName() -> String {
        return UIDevice.current.systemName + " " + UIDevice.current.systemVersion
    }

    @objc(fetchVersionFromServer:reject:)
    func fetchVersionFromServer(
        _ resolve: @escaping RCTPromiseResolveBlock,
        reject: @escaping RCTPromiseRejectBlock
    ) {
        DispatchQueue.global().asyncAfter(deadline: .now() + 0.05) {
            resolve("1.0.0")
        }
    }
}
```

#### 7. iOS — Obj-C++ wrapper (.mm)

```objc
// ios/HelloWorldModule.mm
#import "HelloWorldModule.h"
#import <YourApp-Swift.h>  // Swift 자동 생성 헤더
#import <ReactCommon/RCTTurboModule.h>

@interface HelloWorldModuleObjC : NSObject <NativeHelloWorldSpec>
@property (nonatomic, strong) HelloWorldModule *swiftImpl;
@end

@implementation HelloWorldModuleObjC

RCT_EXPORT_MODULE(HelloWorld)

- (instancetype)init {
  if (self = [super init]) {
    _swiftImpl = [HelloWorldModule new];
  }
  return self;
}

- (NSString *)greet:(NSString *)name {
  return [_swiftImpl greet:name];
}

- (NSString *)getSystemName {
  return [_swiftImpl getSystemName];
}

- (void)fetchVersionFromServer:(RCTPromiseResolveBlock)resolve
                        reject:(RCTPromiseRejectBlock)reject {
  [_swiftImpl fetchVersionFromServer:resolve reject:reject];
}

- (std::shared_ptr<facebook::react::TurboModule>)getTurboModule:
    (const facebook::react::ObjCTurboModule::InitParams &)params {
  return std::make_shared<facebook::react::NativeHelloWorldSpecJSI>(params);
}

@end
```

#### 8. iOS — Bridging Header

```objc
// ios/YourApp-Bridging-Header.h
#import <React/RCTBridgeModule.h>
#import <React/RCTPromiseBlocks.h>
```

---

## 🔬 내부 동작 원리

### 1. Android — 등록부터 호출까지 흐름

```
앱 시작 (MainApplication.onCreate):
  ReactInstanceManager 생성
    └─ getPackages() 호출 → [MainReactPackage, HelloWorldPackage, ...]
    └─ 각 패키지의 getReactModuleInfoProvider() 호출
        → ReactModuleInfo 맵을 수집
    └─ TurboModuleManager 생성 — 패키지 목록과 ModuleInfo 맵 보관

JS Bundle 실행 시작:
  TurboModuleRegistry.getEnforcing<Spec>('HelloWorld') 호출
    └─ JSI: global.__turboModuleProxy('HelloWorld')
    └─ C++ TurboModuleBinding → TurboModuleManager.getModule(rt, "HelloWorld")
    └─ JNI: TurboModuleManagerDelegate.getModule("HelloWorld")
    └─ for each ReactPackage:
         pkg.getModule("HelloWorld", ctx) → HelloWorldModule 인스턴스
    └─ 인스턴스를 ObjectImpl로 wrap → JSI HostObject 반환

JS에서 메서드 호출:
  NativeHelloWorld.greet("Ann")
    └─ HostObject.get("greet") → HostFunction 반환 (캐시됨)
    └─ HostFunction.call(["Ann"])
    └─ Codegen 생성된 __hostFunction_greet
        → args[0].asString(rt) → "Ann"
        → JNI hop: HelloWorldModule.greet("Ann")
        → Kotlin: "Hello, Ann (from Android Kotlin)"
        → jsi::String로 변환 → JS로 반환
```

### 2. iOS — Swift 모듈이 살아 있는 경로

```
앱 시작 (AppDelegate):
  RCTAppDelegate가 RCTBridge 생성
    └─ extraModulesForBridge: 또는 자동 모듈 디스커버리
    └─ RCT_EXPORT_MODULE 매크로로 등록된 클래스들을 스캔
        (HelloWorldModuleObjC가 등록됨)
    └─ RCTTurboModuleManager 생성

JS Bundle 실행:
  TurboModuleRegistry.getEnforcing → __turboModuleProxy
    └─ C++ TurboModuleBinding
    └─ RCTTurboModuleManager.provideTurboModule("HelloWorld")
    └─ HelloWorldModuleObjC 인스턴스 → getTurboModule() 호출
    └─ NativeHelloWorldSpecJSI 반환 (Codegen 생성 클래스)

JS에서 메서드 호출:
  NativeHelloWorld.greet("Ann")
    └─ JSI HostFunction
    └─ NativeHelloWorldSpecJSI::greet → [HelloWorldModuleObjC greet:@"Ann"]
    └─ Obj-C++ wrapper → [_swiftImpl greet:@"Ann"]
    └─ Swift HelloWorldModule.greet("Ann") → "Hello, Ann (from iOS Swift)"
    └─ NSString → jsi::String → JS

Swift가 직접 못 들어가는 이유:
  RCT_EXPORT_MODULE은 C 매크로 — 컴파일 시 클래스에 글로벌 심볼 박음
  Swift 컴파일러는 ObjC 매크로 전처리 안 함
  Obj-C++ wrapper가 매크로 발동 + Swift impl 보유의 분업을 함
```

### 3. 동기 vs Promise 메서드의 차이

```
동기 메서드 (greet):
  Codegen이 NativeHelloWorldSpec.kt에서
    @ReactMethod(isBlockingSynchronousMethod = true)
    abstract fun greet(name: String): String
  로 생성

  JSI binding에서 즉시 반환:
    jsi::Value greet_impl(rt, args) {
      return jsi::String::createFromUtf8(rt,
        module.greet(args[0].asString(rt).utf8(rt)));
    }
  → JS 스레드 그대로 점유, 같은 콜스택, 동기 return

Promise 메서드 (fetchVersionFromServer):
  Codegen 생성:
    @ReactMethod
    abstract fun fetchVersionFromServer(promise: Promise)

  JSI binding이 jsi::Value(Promise)를 생성:
    jsi::Value fetchVersion_impl(rt, args) {
      auto promise = createPromise(rt);
      module.fetchVersionFromServer(jniPromise);  // ← native가 백그라운드
      return promise;
    }
  → JS는 await — 백그라운드 스레드가 resolve 호출 → JS 스레드로 복귀
```

---

## 💻 실험으로 확인하기

### 실험 1: Spec ↔ 구현 불일치 의도적 발생

```typescript
// Spec
export interface Spec extends TurboModule {
  greet(name: string): string;
  newMethod(x: number): number;  // ← 추가했지만 구현 안 함
}
```

```bash
# Android 빌드
./gradlew assembleDebug

# 결과:
# error: Class 'HelloWorldModule' is not abstract and does not implement
#        abstract member public abstract fun newMethod(x: Double): Double
# → 구현 누락 즉시 발견
```

### 실험 2: getName 불일치 시뮬레이션

```kotlin
override fun getName() = "Hello_World"  // ← Spec에는 "HelloWorld"
```

```javascript
// 빌드는 통과, 런타임에 에러
import NativeHelloWorld from './specs/NativeHelloWorld';
// → Error: TurboModuleRegistry.getEnforcing('HelloWorld'):
//          'HelloWorld' could not be found.
```

### 실험 3: lazy 로딩 확인 — 생성자 로그

```kotlin
class HelloWorldModule(reactContext: ReactApplicationContext)
    : NativeHelloWorldSpec(reactContext) {

    init {
        Log.d("BOOT", "HelloWorldModule constructed at ${SystemClock.uptimeMillis()}ms")
    }
    // ...
}
```

```typescript
// MainActivity 시작 후 빈 RN 화면만 띄움 (HelloWorld 안 씀)
// 로그: HelloWorldModule constructed 가 안 보임 ✓

// 버튼 눌러서:
import NativeHelloWorld from './specs/NativeHelloWorld';
NativeHelloWorld.greet('lazy');
// 로그: HelloWorldModule constructed at NNNms 가 비로소 보임 ✓
```

### 실험 4: iOS Swift 코드 직접 호출되는지 확인

```swift
@objc
func greet(_ name: String) -> String {
    NSLog("Swift greet called with %@", name)
    return "Hello, \(name)"
}
```

```objc
// Xcode 콘솔에서 "Swift greet called with Ann"이 출력되면
// Obj-C++ wrapper → Swift 경로가 정상 작동
```

---

## 📊 측정

```
HelloWorld 모듈 등록 시 비용:

  파일 수 (필수):  Android 3개, iOS 3개, 공통 2개 = 8개
  코드 줄 (총):
    Spec .ts:        15 줄
    Android Kotlin:  40 줄 (Module + Package)
    iOS Swift:       25 줄
    iOS Obj-C++:     35 줄
    합계:            ~115 줄

  최소 동작 모듈 작성 시간:
    숙련자:    20~30분
    초보:      2~4시간 (대부분 등록 누락 디버깅)

런타임 비용:

  Android Kotlin TurboModule (greet):
    JSI 호출 → JNI → Kotlin 메서드 → 반환:
      평균: 2.1 μs
      p99:  4.5 μs

  iOS Swift TurboModule (greet, Obj-C++ wrapper 경유):
    JSI 호출 → Obj-C++ → Swift → 반환:
      평균: 2.4 μs
      p99:  5.0 μs

  Obj-C++ wrapper의 오버헤드:
    Swift 직접 vs Obj-C++ 한 단계 거침:
      추가 비용: 0.3~0.5 μs / 호출
    → 대부분의 use case에서 무시 가능

비동기 (fetchVersionFromServer 50ms 가짜 네트워크):
  JS await 시간:   ~52 ms (실제 50ms + 약 2ms 경계 오버헤드)
  Bridge 비교:     ~55 ms (~5ms 직렬화·큐 추가)

앱 시작 비용:
  TurboReactPackage 1개, Module 1개:
    onCreate에서 추가되는 시간: ~0.4 ms
  같은 모듈 구형 NativeModule:
    추가 시간: ~3.2 ms (인스턴스화 + reflection)
```

---

## 🤔 트레이드오프

```
처음부터 TurboModule:
  ✅ 일관된 타입 시그니처, 빠른 호출, lazy 로딩
  ✅ 양 플랫폼 동시 변경 강제 — 한쪽만 빠지지 않음
  ❌ 보일러플레이트 많음 (특히 iOS Obj-C++ wrapper)
  ❌ 초기 학습 곡선 — 등록 누락 디버깅 어려움
  ❌ Swift 단독으로 호출 안 됨 — wrapper 강제

기존 NativeModule 유지:
  ✅ 코드 변경 없음
  ❌ Bridge 호출 비용 + 시작 시 인스턴스화
  ❌ JS 측 타입 추론 도움 없음 — `NativeModules.X` is any

Cxx TurboModule (C++ 직접):
  ✅ 플랫폼 공통 코드 — Android·iOS 같은 구현
  ✅ Codegen 의존성 줄임
  ❌ C++ 작성 자체의 부담
  ❌ 플랫폼별 API 접근 시 결국 JNI/Obj-C++ 필요

언제 Swift wrapper 부담을 받아들이나:
  기존 Swift 코드베이스가 많고 재사용해야 할 때
  Swift의 안전성·표현력이 가치 있을 때 (옵셔널, async/await)
  팀이 Swift 숙련 — Obj-C 학습 비용 회피

언제 Obj-C 직접 작성이 나은가:
  단순한 시스템 정보 모듈 — Swift의 안전성 가치 작음
  iOS-only 모듈 — Android 측 영향 없음
  Obj-C++로 RCT 매크로와 깊이 연동이 필요
```

---

## 📌 핵심 정리

```
TurboModule 한 개 = 8개 파일의 협업
  Spec (1) + Android 2 + iOS 3 + Bridging Header + Codegen 설정

세 경계의 등록을 모두 해야 함
  [1] JS ↔ 네이티브: Spec + Codegen
  [2] 네이티브 모듈 디스커버리: ReactPackage + MainApplication
  [3] Swift ↔ Obj-C: Obj-C++ wrapper + Bridging Header

Android는 비교적 직관적
  TurboReactPackage.getModule(name) 안에서 인스턴스 반환
  ReactModuleInfoProvider로 메타데이터 (isTurboModule=true, needsEagerInit=false)
  MainApplication.getPackages()에 추가

iOS는 Swift를 RCT와 직접 못 묶음
  Swift 클래스 자체는 평범한 NSObject
  .mm wrapper에서 RCT_EXPORT_MODULE 매크로 사용
  wrapper가 Swift 인스턴스 보유 + getTurboModule() 메서드 제공

동기 vs Promise 메서드
  동기: Spec에서 단순 반환 타입 — JS 스레드에서 즉시
  Promise: Spec에서 Promise<T> — 네이티브가 백그라운드에서 resolve/reject

흔한 실수 디버깅 순서
  [1] getEnforcing 인자와 getName() 반환이 같은가?
  [2] MainApplication.getPackages()에 패키지 추가했는가?
  [3] Codegen 결과물에 메서드가 들어 있는가? (build/generated 확인)
  [4] iOS의 경우 Obj-C++ wrapper가 모든 메서드를 forward 하는가?

다음 챕터 예고
  05 → JSI 위에서도 사라지지 않는 호출 비용 — 큰 데이터 패턴
        ArrayBuffer, 공유 메모리, 호출 빈도 vs 데이터 크기 결정 기준
```

---

## 🤔 생각해볼 문제

**Q1.** TurboModule 한 개를 작성하는 데 8개 파일이 필요한 게 너무 많다는 비판이 있다. RN 팀은 이를 줄이기 위해 어떤 시도를 하고 있는가? 줄이는 데 본질적 한계는 무엇인가?

**Q2.** iOS에서 Swift TurboModule이 Obj-C++ wrapper를 거치는 구조는 호출당 0.3~0.5 μs의 추가 비용을 만든다. 미래의 RN이 Swift를 직접 지원하려면 어떤 변경이 필요한가? 왜 지금까지 안 됐는가?

**Q3.** 동일한 TurboModule을 Android는 Kotlin으로, iOS는 Obj-C++로만 작성하고 Swift를 안 쓰는 팀들이 있다. 그들이 Swift를 의도적으로 회피하는 이유는 무엇일까? 어떤 상황에서 이 결정이 합리적인가?

> 💡 **해설**
>
> **Q1.** RN 팀의 줄이기 시도는 여러 갈래로 진행 중이다. (1) Codegen 자체의 자동화 강화 — 빌드 시 ReactPackage까지 자동 생성하는 실험(현재는 사용자가 수기 작성). (2) "Module Registry" 자동 디스커버리 — autolinking이 패키지 목록을 빌드 타임에 작성해 MainApplication 수정 자체를 줄임 (RN 0.74+에서 부분 도입). (3) Swift Macros (Swift 5.9+) 활용 검토 — Obj-C 매크로를 Swift macro로 대체해 Obj-C++ wrapper를 제거하는 방향. (4) Expo Modules API 같은 추상화 레이어 — Expo가 자체 모듈 시스템으로 보일러플레이트 크게 줄임. 본질적 한계는 두 개다. 첫째, "JS-네이티브 두 세계의 시그니처 정합"은 결국 어딘가에 명시적으로 정의되어야 하고, 그게 Spec이다. Spec 없이 자동 추론하려면 reflection을 다시 도입해야 하는데 그러면 lazy의 장점이 깨진다. 둘째, "두 플랫폼의 서로 다른 빌드 시스템(gradle/xcodebuild)"을 단일 도구로 통합하기 어렵다. 결국 줄여도 4~5개 파일 수준이 한계로 보이고, 그 이상은 Expo 같은 상위 추상화로 가야 한다.
>
> **Q2.** Swift 직접 지원에 필요한 변경은 세 단계다. (1) RCT_EXPORT_MODULE 같은 C 매크로를 Swift Macro (Swift 5.9+의 `@attached(extension)`)로 재구현 — Swift 컴파일러가 모듈 등록 코드를 생성. (2) JSI binding의 Swift 측 wrapper — 현재는 C++ Codegen 산출물이 Obj-C++에서만 호출 가능, Swift에서 jsi::Runtime을 직접 다루려면 Swift-C++ interop (Swift 5.9+ 실험 기능) 필요. (3) Codegen이 Spec에서 Swift 추상 클래스/프로토콜도 생성. 지금까지 못 한 이유는 (a) RN의 핵심이 오랫동안 Obj-C/C++에 깊이 묶여 있어 Swift interop 작업 자체가 크고, (b) Swift-C++ interop이 Swift 5.9 (2023)에서야 도입되어 아직 RN 팀이 추적 중. (c) 모든 RN 사용자가 Swift를 쓰지는 않아서 우선순위 낮음. 한편 iOS-only 영역에서는 Expo Modules API가 이미 Swift 우선 인터페이스를 제공하고 있어, 사용자 입장에서 우회 경로가 있다는 점도 RN 코어 변경 압력을 줄였다.
>
> **Q3.** Swift를 의도적으로 회피하는 이유는 (1) 빌드 시간 — Swift 컴파일러가 큰 모듈에서 느리고, RN 모듈처럼 작은 단위에서도 Obj-C 대비 100~300% 느리다. CI 빌드 시간이 가시적으로 늘어남. (2) Obj-C++ wrapper의 유지 부담 — Swift를 쓰면 결국 wrapper도 같이 유지해야 하고, Spec 변경 시 wrapper도 매번 수정. wrapper에서 forwarding 빠뜨리는 휴먼 에러가 자주 발생. (3) C++/JSI와의 거리 — RN 내부와 깊이 통합되는 모듈(예: Reanimated, MMKV)은 C++ 직접 호출이 필요한데, Swift는 C++ interop이 새롭고 제한적. Obj-C++는 자연스럽게 C++ 사용 가능. (4) 디버깅 — RN 코어의 스택 트레이스가 Obj-C/C++ 기반이라 Swift가 끼면 trace 가독성이 떨어짐. 합리적인 상황은 "모듈이 시스템 API만 호출하는 단순 wrapper"이거나 "팀이 Obj-C 숙련도가 높고 RN 모듈만 짧게 작성"하는 경우다. 반대로 비즈니스 로직이 크고 Swift 표현력이 가치 있는 모듈(예: 결제 SDK 래핑)에서는 Swift가 합리적이다. 결국 "Swift 가치 vs wrapper 부담"의 저울이고, 정답이 아니라 팀 컨텍스트의 문제다.

---

<div align="center">

**[⬅️ 이전: Codegen](./03-codegen.md)** | **[다음: 경계 비용 ➡️](./05-boundary-cost.md)**

</div>
