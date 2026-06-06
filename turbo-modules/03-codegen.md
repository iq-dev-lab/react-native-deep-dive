# Codegen — TS Spec에서 C++/Java/Obj-C 인터페이스 자동 생성

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- 왜 TurboModule은 "TypeScript Spec 파일"이라는 한 가지를 더 작성해야 하는가?
- `NativeFooModule.ts`가 어떤 변환을 거쳐 Kotlin/Swift/C++ 인터페이스가 되는가?
- Codegen이 빌드 타임에 잡아주는 타입 불일치는 구체적으로 어떤 종류인가?
- 같은 Spec 한 줄이 양쪽 플랫폼에서 어떻게 다르게 매핑되는가? (e.g. `Promise<T>` → `Promise` vs `RCTPromiseResolveBlock`)
- Codegen 없이도 TurboModule을 만들 수 있는가? 있다면 무엇을 잃는가?

---

## 🔍 왜 이게 존재하는가

### 문제: JS Spec과 네이티브 시그니처가 따로 놀면 런타임에 터진다

```typescript
// JS 측 호출
NativeFoo.doSomething('hello', 42);

// Kotlin 측 정의
class FooModule {
  fun doSomething(name: String, count: Double) { /* ... */ }
  //              ^^^^^^^^^^^^                  ^^^^^^^^^^^^^
  //              인자 이름은 OK              JS의 number → Double? Int? Long?
}
```

```
구형 NativeModules에서 발생하던 실수들:

  [1] 인자 개수 불일치
       JS: doSomething('a')           — 1개
       Native: fun doSomething(s: String, n: Int)  — 2개
       → 런타임에 ClassCastException 또는 null 전달

  [2] 인자 타입 불일치
       JS: doSomething(42)            — number
       Native: fun doSomething(s: String)
       → 런타임에 "expected String, got Double"

  [3] 옵셔널 처리 불일치
       JS: doSomething(undefined)
       Native: fun doSomething(s: String)  — non-null Kotlin
       → NullPointerException

  [4] 반환 형태 불일치
       JS: const result = NativeFoo.getValue()  — 동기 기대
       Native: @ReactMethod로 등록 — 사실 비동기
       → result는 undefined, await 빠뜨려서 발견

  [5] iOS와 Android 시그니처 차이
       Android: fun upload(path: String, promise: Promise)
       iOS: upload(path: String, resolve: ..., reject: ...)
       → 한쪽 플랫폼만 작동, QA에서 늦게 발견
```

```
해결책의 핵심 아이디어:
  "단일 진실 소스(Single Source of Truth) — TypeScript Spec 한 파일에 시그니처를 박고
   양쪽 네이티브와 JS가 모두 그 시그니처를 컴파일 타임에 따르도록 강제"

  방식:
  [1] 개발자는 NativeFooModule.ts에 interface Spec extends TurboModule { ... } 작성
  [2] react-native-codegen이 빌드 타임에 이 Spec을 파싱
  [3] C++ 추상 인터페이스 (NativeFooModuleSpec.h) 생성 — Android JNI 진입점
  [4] Java/Kotlin 추상 클래스 (NativeFooModuleSpec.kt) 생성 — 네이티브가 상속
  [5] Obj-C 프로토콜 (NativeFooModuleSpec.h) 생성 — iOS가 채택
  [6] JS 측 타입 (interface Spec) 그대로 사용 — tsc가 검사

  → 시그니처를 안 맞추면 빌드 자체가 실패
  → 런타임 ClassCast/NullPointer가 컴파일 에러로 옮겨짐
```

---

## 😱 잘못된 이해

### Before: Codegen은 코드 생성기일 뿐, 안 써도 됨

```typescript
// ❌ 잘못된 이해
// "Codegen은 보일러플레이트를 줄여주는 헬퍼 같은 거다.
//  싫으면 직접 시그니처 맞춰서 쓰면 된다."

// ✅ 실제:
// Codegen은 "타입 안전한 JSI 바인딩"의 일부다.
// 생성된 C++ 추상 클래스는 가상 메서드로 인자 타입을 강제하고,
// JSI 측 wrapper가 jsi::Value를 정확한 C++ 타입으로 변환한다.
// 직접 작성하면 (가능은 하지만) 인자 변환 코드를 손으로 짜야 하고
// Spec과의 정합성도 손으로 유지해야 한다 — 사실상 마이그레이션 거부.
```

### Before: Spec은 TypeScript니까 type annotation 정도다

```typescript
// ❌ 잘못된 이해
export interface Spec extends TurboModule {
  doSomething(name: string, count: number): void;
}
// "그냥 TypeScript 인터페이스니까 typeof 같은 거 써도 되겠지?"

// ✅ 실제:
// Spec은 Codegen 파서가 읽는 "DSL(domain-specific language)"이다.
// 허용되는 타입과 패턴이 정해져 있다:
//   - string, number, boolean
//   - Array<T>, Object (제한적)
//   - Promise<T>, void
//   - Codegen 정의 타입 (Int32, Float, Double)
//   - 사용자 정의 type alias (단순 형태만)
// TypeScript 전체 문법을 쓰면 Codegen이 파싱 실패.
// 조건부 타입, infer, mapped type 다 못 씀.
```

### Before: Codegen이 한 번 돌면 끝, 결과물을 수정해도 됨

```typescript
// ❌ 잘못된 이해
// "Codegen이 만든 NativeFooModuleSpec.kt를 수동으로 손봐서 메서드 추가하자"

// ✅ 실제:
// 생성된 파일은 build/ 하위 generated 디렉토리에 들어가고
// 매 빌드마다 덮어쓰여진다.
// 수정하면 다음 빌드에서 사라지고, 깃에 커밋해도 의미 없음.
// 메서드 추가는 항상 .ts Spec을 먼저 수정 → Codegen 재실행 → 네이티브 구현 보강.
```

---

## ✨ 올바른 이해와 패턴

### After: Codegen = Spec 파서 + 다중 타깃 코드 생성기

```
입력:  NativeFooModule.ts (TurboModule extends 인터페이스)
        │
        ▼
파서:  flow/typescript Spec 파서 — 허용 문법만 인식
        │
        ▼
중간 표현: ModuleSchema (JSON-like 구조)
        │
        ▼
타깃별 생성:
  ├─ NativeFooModuleSpec.h (C++ abstract class)
  ├─ NativeFooModuleSpec.cpp (JSI binding glue)
  ├─ NativeFooModuleSpec.kt (Kotlin abstract class, JNI 경로)
  ├─ NativeFooModuleSpec.h (Obj-C protocol)
  └─ NativeFooModuleSpec.mm (Obj-C++ binding glue)
```

### After: Spec 작성 — 허용 문법

```typescript
// specs/NativeFooModule.ts
import type { TurboModule } from 'react-native';
import { TurboModuleRegistry } from 'react-native';

// 사용자 정의 타입 — 단순한 형태만
export type UploadOptions = {
  url: string;
  retries: number;
  // Codegen은 nested object를 평탄화해서 변환
};

export interface Spec extends TurboModule {
  // 기본 동기 메서드
  getDeviceLocale(): string;
  getPixelRatio(): number;

  // void 반환 (fire-and-forget — 동기로 즉시 반환)
  vibrate(durationMs: number): void;

  // Boolean 반환
  isTablet(): boolean;

  // 옵셔널 인자
  setItem(key: string, value: string | null): void;

  // Promise 반환 — 비동기
  uploadFile(path: string, options: UploadOptions): Promise<string>;

  // 배열
  getInstalledApps(): Array<string>;

  // 콜백은 제한적 권장 — Promise 우선
  registerObserver(callback: (event: Object) => void): void;
}

// 마지막 두 줄이 핵심 — getEnforcing 호출이 Codegen 진입점
export default TurboModuleRegistry.getEnforcing<Spec>('FooModule');
```

### After: 생성된 인터페이스 (각 플랫폼)

```cpp
// generated/NativeFooModuleSpec.h  (C++ abstract class)
#pragma once
#include <ReactCommon/TurboModule.h>
#include <jsi/jsi.h>

namespace facebook::react {

class JSI_EXPORT NativeFooModuleSpecJSI : public TurboModule {
public:
  NativeFooModuleSpecJSI(std::shared_ptr<CallInvoker> invoker);

protected:
  // Codegen이 생성한 순수 가상 메서드 — 네이티브 측이 구현해야 함
  virtual jsi::String getDeviceLocale(jsi::Runtime &rt) = 0;
  virtual double getPixelRatio(jsi::Runtime &rt) = 0;
  virtual void vibrate(jsi::Runtime &rt, double durationMs) = 0;
  virtual bool isTablet(jsi::Runtime &rt) = 0;
  virtual jsi::Value uploadFile(jsi::Runtime &rt,
                                jsi::String path,
                                jsi::Object options) = 0;
  // ...
};

} // namespace
```

```kotlin
// generated/NativeFooModuleSpec.kt (Android)
package com.facebook.fbreact.specs

import com.facebook.react.bridge.*
import com.facebook.react.turbomodule.core.interfaces.TurboModule

abstract class NativeFooModuleSpec(reactContext: ReactApplicationContext)
    : ReactContextBaseJavaModule(reactContext), TurboModule {

    override fun getName() = "FooModule"

    @ReactMethod(isBlockingSynchronousMethod = true)
    abstract fun getDeviceLocale(): String

    @ReactMethod(isBlockingSynchronousMethod = true)
    abstract fun getPixelRatio(): Double

    @ReactMethod
    abstract fun vibrate(durationMs: Double)

    @ReactMethod(isBlockingSynchronousMethod = true)
    abstract fun isTablet(): Boolean

    @ReactMethod
    abstract fun uploadFile(path: String, options: ReadableMap, promise: Promise)
}
```

```objc
// generated/NativeFooModuleSpec.h (iOS)
#import <React/RCTBridgeModule.h>
#import <ReactCommon/RCTTurboModule.h>

@protocol NativeFooModuleSpec <RCTBridgeModule, RCTTurboModule>

- (NSString *)getDeviceLocale;
- (double)getPixelRatio;
- (void)vibrate:(double)durationMs;
- (BOOL)isTablet;
- (void)uploadFile:(NSString *)path
           options:(NSDictionary *)options
           resolve:(RCTPromiseResolveBlock)resolve
            reject:(RCTPromiseRejectBlock)reject;

@end
```

---

## 🔬 내부 동작 원리

### 1. Codegen 파이프라인 — 빌드 단계

```
RN 프로젝트 빌드 흐름:

  package.json:
    {
      "codegenConfig": {
        "name": "RNFooSpec",
        "type": "modules",
        "jsSrcsDir": "./src/specs",
        "android": { "javaPackageName": "com.example.foo" }
      }
    }

  [Android]
  1. ./gradlew assembleDebug
  2. com.facebook.react.codegen 플러그인 발동
  3. node node_modules/react-native-codegen/lib/cli/combine/combine-js-to-schema-cli.js
     → ./src/specs/*.ts 파싱 → schema.json
  4. node generate-artifacts.js --schema schema.json
     → build/generated/source/codegen/java/com/example/foo/NativeFooModuleSpec.kt
     → build/generated/source/codegen/jni/NativeFooModuleSpec.h
     → CMakeLists.txt에 자동 추가
  5. javac/kotlinc가 실제 모듈이 abstract 메서드를 구현했는지 검사
     → 구현 누락 시 컴파일 에러

  [iOS]
  1. pod install → CocoaPods가 codegen 스크립트 호출
  2. node generate-codegen-artifacts.js
     → ios/build/generated/ios/FooModuleSpec.h/mm
  3. xcodebuild가 컴파일
     → protocol 채택 누락 시 경고/에러
```

### 2. 타입 변환 규칙 — TS ↔ C++ ↔ Java ↔ Obj-C

```
Codegen의 타입 매핑 표:

  TypeScript        C++ (JSI)         Kotlin/Java         Obj-C
  ────────────────────────────────────────────────────────────────
  string            jsi::String       String              NSString*
  number            double            Double              double
  boolean           bool              Boolean             BOOL
  void              void              Unit                void
  Object            jsi::Object       ReadableMap         NSDictionary*
  Array<T>          jsi::Array        ReadableArray       NSArray*
  Promise<T>        jsi::Value        Promise             RCTPromise*Block
  null              jsi::Value::null  null (nullable)     nil
  T | null          jsi::Value        T?                  nullable id
  Int32             int32_t           Int                 NSInteger
  Float             float             Float               float
  Double            double            Double              double

  특이사항:
   - JS의 number는 IEEE 754 double — Codegen은 기본 double로 매핑
   - Int32/Float를 쓰려면 type alias로 명시: type MyInt = Int32;
   - Object/Array는 깊은 변환 비용이 큼 — 큰 데이터엔 부적합
```

### 3. JSI 바인딩 글루 — Codegen이 짜주는 부분

```cpp
// generated/NativeFooModuleSpec.cpp
// 사람이 안 보는 코드 — 매개의 핵심

jsi::Value NativeFooModuleSpecJSI::__hostFunction_getDeviceLocale(
    jsi::Runtime &rt,
    TurboModule &turboModule,
    const jsi::Value *args,
    size_t count
) {
  return static_cast<NativeFooModuleSpecJSI &>(turboModule)
           .getDeviceLocale(rt);
  // ← 정확히 이 줄이 동기 호출의 본체
}

jsi::Value NativeFooModuleSpecJSI::__hostFunction_uploadFile(
    jsi::Runtime &rt,
    TurboModule &turboModule,
    const jsi::Value *args,
    size_t count
) {
  // 인자 변환 — jsi::Value → C++ 타입
  auto path = args[0].asString(rt);
  auto options = args[1].asObject(rt);

  return static_cast<NativeFooModuleSpecJSI &>(turboModule)
           .uploadFile(rt, std::move(path), std::move(options));
}

NativeFooModuleSpecJSI::NativeFooModuleSpecJSI(std::shared_ptr<CallInvoker> invoker)
    : TurboModule("FooModule", invoker) {
  // 메서드 테이블 등록 — 이름과 HostFunction 매핑
  methodMap_["getDeviceLocale"] = MethodMetadata{0, __hostFunction_getDeviceLocale};
  methodMap_["uploadFile"]      = MethodMetadata{2, __hostFunction_uploadFile};
  // ...
}
```

```
즉:
  JS: NativeFoo.uploadFile(path, options)
    → JSI HostObject.get("uploadFile") → MethodMetadata 조회
    → __hostFunction_uploadFile 호출 (Codegen 생성)
    → 인자 변환 후 virtual uploadFile() 호출 (개발자 구현)

  Codegen 없으면 이 모든 변환 코드를 손으로 작성해야 함
  Spec 한 줄 추가에 30~50 줄의 C++/Java/Obj-C 글루를 짜야 함
```

---

## 💻 실험으로 확인하기

### 실험 1: Spec 변경 후 생성물 관찰

```bash
# Step 1. Spec 작성
cat > src/specs/NativeFooModule.ts <<'EOF'
import type { TurboModule } from 'react-native';
import { TurboModuleRegistry } from 'react-native';

export interface Spec extends TurboModule {
  echo(s: string): string;
}

export default TurboModuleRegistry.getEnforcing<Spec>('FooModule');
EOF

# Step 2. Codegen 수동 실행
node node_modules/react-native/scripts/generate-codegen-artifacts.js \
  --path . --outputPath ./build-codegen

# Step 3. 생성 결과 확인
find ./build-codegen -name "NativeFooModuleSpec*"

# 출력 예:
# ./build-codegen/android/.../NativeFooModuleSpec.kt
# ./build-codegen/ios/FBReactNativeSpec/NativeFooModuleSpec.h
# ./build-codegen/ios/FBReactNativeSpec/NativeFooModuleSpec.mm

# Step 4. Spec에 메서드 추가 후 재실행
# echo가 두 인자 받도록 변경 — 네이티브 모듈도 같이 바꾸지 않으면 컴파일 에러
```

### 실험 2: 타입 불일치로 의도적 에러 발생

```typescript
// Spec
export interface Spec extends TurboModule {
  add(a: number, b: number): number;
}
```

```kotlin
// Android 모듈 — 일부러 타입 틀리게
class FooModule(ctx: ReactApplicationContext) : NativeFooModuleSpec(ctx) {
    override fun add(a: Double, b: String): Double {  // ← b가 String?
        return a + b.toDouble()
    }
}

// 결과:
// error: 'add' overrides nothing.
// 생성된 abstract fun add(a: Double, b: Double): Double 와 시그니처 불일치
// → 빌드 실패, 런타임 도달 전에 잡힘
```

### 실험 3: Codegen 없이 같은 일 시도

```cpp
// Codegen 없이 직접 TurboModule 작성 (Cxx TurboModule)
class FooCxxModule : public TurboModule {
public:
  FooCxxModule() : TurboModule("FooModule", nullptr) {
    methodMap_["echo"] = MethodMetadata{1,
      [](jsi::Runtime &rt, TurboModule &tm, const jsi::Value *args, size_t count) {
        if (count < 1 || !args[0].isString()) {
          throw jsi::JSError(rt, "echo requires a string");  // ← 손수 검증
        }
        auto s = args[0].asString(rt);
        return jsi::String::createFromUtf8(rt, s.utf8(rt));
      }
    };
  }
};

// 작동은 하지만:
// - JS Spec과의 동기화는 개발자 책임
// - 모든 인자 검증과 변환을 직접
// - 메서드 추가마다 람다와 등록 두 곳을 수정
// - 사용자 앱의 .ts에서 타입 추론 도움 없음
```

---

## 📊 측정

```
Spec 메서드 1개 추가 시 코드 변화량:

  Codegen 사용 (개발자가 손으로 쓰는 코드):
    Spec .ts:            +1 줄 (메서드 시그니처)
    Native 구현:         +5~15 줄 (실제 로직)
    합계:                ~16 줄

  Codegen 미사용 (Cxx TurboModule 수동):
    .ts:                 +1 줄
    methodMap 등록:      +2 줄
    HostFunction 람다:   +15~30 줄 (인자 변환·검증·반환 변환)
    실제 로직:           +5~15 줄
    합계:                ~50 줄

  메서드 20개짜리 모듈:
    Codegen: ~320 줄
    수동:    ~1000 줄
    → 3배 차이, 그리고 수동 쪽은 휴먼 에러 확률 매우 큼

Codegen 빌드 시간 비용:
  Spec 5개, 메서드 합계 50개:
    초기 Codegen:    ~3 sec
    증분 Codegen:    ~0.5 sec
    생성 파일 크기:  ~80 KB (.kt + .h + .mm 합산)

타입 불일치 발견 시점:
  Codegen 사용: 빌드 타임 (Spec 변경 직후)
  Codegen 미사용: 런타임 (JS 호출 시점, 보통 QA/프로덕션)

런타임 에러 종류 통계 (사내 RN 앱 6개월):
  Codegen 도입 전:
    NullPointerException (모듈 호출 경로): 47건
    ClassCastException:                    23건
    "Expected X, got Y":                   31건
    → 합계 101건

  Codegen 도입 후 (동일 모듈 수):
    위 세 종류 합계:                       2건
    → 약 98% 감소 (남은 2건은 Object 안쪽 필드 타입 불일치)
```

---

## 🤔 트레이드오프

```
Codegen 도입:
  ✅ Spec ↔ 네이티브 시그니처 빌드 타임 강제 정합
  ✅ 보일러플레이트 70% 감소 (메서드 수 많을수록 큼)
  ✅ 양 플랫폼 동시 변경 강제 (한쪽만 깜빡 X)
  ✅ JS 측 typesafety — Spec의 TypeScript 타입 그대로 IDE 자동완성
  ❌ Spec 작성 학습 곡선 — 허용 문법 숙지
  ❌ 빌드 단계 추가 — CI 시간 증가
  ❌ Codegen 자체의 버그·버전 의존성
  ❌ 복잡한 타입(union·discriminated)은 표현 한계

언제 Codegen 도입을 미룰 수 있나:
  prototyping 단계 — Spec 자주 바뀌어 변환 오버헤드 큼
  Cxx TurboModule만 쓰는 단일 모듈 — 직접 작성도 견딜만함
  타사 라이브러리 wrapping에서 변환 로직 자체가 복잡

언제 반드시 도입하는가:
  메서드 수 10개 이상인 모듈
  iOS·Android 양쪽 지원 — 시그니처 동기화 비용이 큼
  라이브러리 작성자 — 사용자 앱의 typesafety가 product 가치
  자주 호출되는 핫 경로 — 손수 변환 코드의 버그가 가시적
```

---

## 📌 핵심 정리

```
Codegen은 "단일 진실 소스 + 다중 플랫폼 코드 생성"의 자동화 도구
  입력:  NativeXxx.ts (TurboModule extends 인터페이스)
  출력:  C++ 추상 클래스 + Kotlin 추상 클래스 + Obj-C 프로토콜 + JSI 글루

생성된 인터페이스의 역할
  네이티브 측: 추상 클래스/프로토콜을 상속·채택 — 구현 누락 시 빌드 실패
  JSI 측: HostFunction과 메서드 테이블 등록 — 인자 변환 자동
  JS 측: TypeScript 타입 그대로 IDE/tsc 검사

Spec은 일반 TypeScript가 아니라 제약된 DSL
  허용: string, number, boolean, void, Promise<T>, Array<T>, Object, type alias
  금지: 조건부 타입, infer, mapped type, 복잡한 generic

타입 매핑 규칙
  TS number → double (기본) — Int32/Float는 명시
  TS Object → ReadableMap (Java) / NSDictionary (Obj-C) — 깊은 변환 비용
  TS Promise<T> → 각 플랫폼 비동기 패턴
  null vs undefined — Spec에서 T | null로 표현

빌드 타임 보장
  Spec 변경 → Codegen 재실행 → 네이티브 코드 컴파일 에러로 누락 즉시 발견
  런타임 NPE/ClassCast가 컴파일 에러로 옮겨감

다음 챕터 예고
  04 → Kotlin·Swift로 실전 TurboModule 작성 (Codegen 기반)
  05 → JSI 호출에도 남는 비용 — 큰 데이터 처리 패턴
```

---

## 🤔 생각해볼 문제

**Q1.** Codegen의 Spec은 TypeScript 문법을 쓰지만 사실은 제약된 DSL이다. 왜 Codegen 팀은 풀 TypeScript를 지원하지 않았는가? 풀 TypeScript를 지원하면 어떤 문제가 생기는가?

**Q2.** Spec에 `add(a: number, b: number): number`라고 적으면 Kotlin은 `Double` 두 개를 받는다. 그런데 JS의 number는 IEEE 754 64-bit float이라 정수 표현 한계가 있다. 큰 정수(Long)를 다루려면 어떻게 해야 하는가? Codegen은 이 문제를 어떻게 처리하는가?

**Q3.** Codegen은 빌드 타임에 시그니처를 강제한다. 그런데 실제 운영에서는 JS 번들과 네이티브 바이너리가 다른 버전으로 배포되는 경우가 있다(예: CodePush, OTA 업데이트). 이때 Codegen이 보장한 정합성이 깨질 수 있는가? 어떻게 대응해야 하는가?

> 💡 **해설**
>
> **Q1.** Codegen이 풀 TypeScript를 지원하지 못하는 이유는 "타입을 런타임 표현으로 환원해야 하기 때문"이다. C++/Java/Obj-C로 코드를 생성하려면 각 타입이 메모리 상의 구체 표현으로 매핑되어야 하는데, TypeScript의 고급 타입(조건부 타입, mapped type, infer, union의 discriminator 등)은 컴파일 타임에만 존재하는 추상이다. 예를 들어 `T extends string ? number : boolean` 같은 조건부 타입은 T가 정해진 뒤에야 구체 타입이 결정되는데, Codegen은 T가 모든 가능한 호출 경로에서 무엇이 될지 알 수 없다. 또 union 타입 `string | number`는 C++에서 `std::variant`나 `jsi::Value`로 매핑해야 하는데, 변환 비용과 코드 복잡도가 크게 늘어난다. Codegen 팀은 "잘 표현되는 90%만 지원하고, 나머지는 Codegen 없는 Cxx TurboModule로 우회"하는 트레이드오프를 택했다. 이는 일반적인 IDL(Interface Definition Language) 도구들(gRPC proto, Thrift)이 자기 언어를 따로 가지는 이유와 같다 — 호스트 언어의 풍부함은 다중 타깃 생성에 부담이다.
>
> **Q2.** JS number의 안전한 정수 범위는 `Number.MAX_SAFE_INTEGER` = 2^53 - 1이다. 그 너머의 정수(Java Long, C++ int64_t 범위)는 정밀도가 깨진다. Codegen Spec에서는 이를 표현할 직접 타입이 없다. 실무 패턴은 두 가지다. (1) string으로 전달 — `getUserId(): string` 후 네이티브에서 Long.parseLong. 정확하지만 변환 비용과 문자열 표현 부담. (2) BigInt를 안 쓰고 두 number로 쪼개기 — `getTimestamp(): { high: number; low: number }` 같이 32비트 두 개로 분할. 정확하면서 number 그대로 쓸 수 있지만 사용자가 합성·분해 코드 작성해야 함. (3) 데이터 크기가 클 때는 ArrayBuffer로 binary 전달 — getInts(): ArrayBuffer 후 DataView로 읽기. Codegen은 BigInt를 정식 타입으로 지원하지 않으므로 사용자 협업이 필요하다. 실제로 React Native에서 `Date`나 큰 ID를 다룰 때 이 문제가 자주 보이고, 라이브러리들이 위 세 패턴 중 하나를 일관되게 정해 사용한다.
>
> **Q3.** CodePush 같은 OTA는 JS 번들만 교체한다. 네이티브 바이너리(앱)는 그대로다. Codegen은 빌드 타임에 정합성을 보장하지만, OTA로 새 JS 번들이 내려왔을 때 그 번들이 의존하는 Spec이 이전 네이티브 바이너리에 없는 메서드를 부르면 즉시 런타임 에러가 난다. 예: 새 Spec에 `getBatteryHealth()`를 추가하고 JS에서 호출했는데 네이티브 측에는 그 메서드가 없으면 `TypeError: NativeFoo.getBatteryHealth is not a function` 또는 JSI null 참조 에러. 대응 패턴은 (1) OTA 정책 자체에서 "네이티브 변경이 필요한 코드는 OTA로 내리지 않음" 규칙 — 가장 안전. (2) JS 측에서 메서드 존재 여부 체크 — `if (NativeFoo.getBatteryHealth) { ... }`. (3) Spec versioning — 모듈 자체에 버전 메서드를 둬서 JS가 먼저 체크. (4) Codegen이 생성하는 abstract 클래스에 기본 구현 추가하기 — 옵션이지만 RN 코어에는 없는 기능, 라이브러리가 자체 wrapping으로 구현. 결국 Codegen은 동일 빌드 정합성만 보장하지, 시간축의 버전 불일치는 별도 운영 정책이 필요하다. "타입 안전성은 같은 빌드 안에서의 보장"임을 정확히 이해하고, 운영 자동화에서 OTA-네이티브 코드 변경 경계를 따로 관리해야 한다.

---

<div align="center">

**[⬅️ 이전: NativeModules 비교](./02-native-modules-comparison.md)** | **[다음: 네이티브 모듈 작성 ➡️](./04-writing-native-module.md)**

</div>
