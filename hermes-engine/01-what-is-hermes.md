# Hermes란 — JIT를 포기한 모바일 최적화 JS 엔진

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- Meta는 V8/JSC를 두고 왜 새 JS 엔진을 만들었는가?
- "JIT가 없다"는 것이 왜 모바일에서는 단점이 아닌 장점이 되는가?
- Hermes가 우선한 세 가지 지표(시작 시간·메모리·앱 크기)는 어떻게 달성되었는가?
- JSC·V8과 비교해 Hermes는 무엇을 포기했고 무엇을 얻었는가?
- RN 앱의 TTI(Time To Interactive)는 엔진 선택만으로 얼마나 달라지는가?

---

## 🔍 왜 이게 존재하는가

### 문제: 데스크톱용으로 설계된 JS 엔진을 모바일에 끼워 넣었다

```
2018년 Meta의 상황:
  RN 앱이 사용하는 엔진 — 안드로이드에서는 JSC(JavaScriptCore)
  iOS에서는 OS 제공 JSC
  V8은 안드로이드 RN에서 실험적으로 시도됨

  공통 문제:
  [1] 시작 시간이 길다
       앱을 켜면 JS 번들을 디스크에서 읽고
       파서가 토큰화·AST 생성·바이트코드 컴파일을 모두 런타임에 수행
       크롬에서는 페이지 로딩 1초면 충분하지만,
       모바일 앱 첫 화면이 뜨기까지 2~3초씩 걸린다

  [2] 메모리가 크다
       V8은 JIT 코드 캐시·인라인 캐시·hidden class 메타데이터를 가진다
       모바일은 RAM이 2~4GB, 백그라운드 진입 시 OS가 앱을 죽인다
       힙 100MB → 살아남기 어렵다

  [3] APK/IPA 크기가 크다
       V8 자체가 10MB 이상
       JSC도 수 MB
       앱 다운로드 포기율과 직결됨
```

```javascript
// 문제 상황: 같은 JS 코드, 같은 디바이스, 엔진만 다르게
// 측정 결과 (Android RN 앱, mid-tier 디바이스, 2019년 Meta 발표)
//
//   JSC:    TTI 2730ms, 메모리 185MB, APK 41MB
//   V8:     TTI 2400ms, 메모리 220MB, APK 50MB+
//   Hermes: TTI 1750ms, 메모리 136MB, APK 41MB(-)
//
// 데스크톱 JS 엔진은 "정상상태 처리량(peak throughput)" 최적화에 집중
// 모바일은 "한 번 실행되고 화면이 뜨면 됨" — 다른 곳에 비용을 써야 했다
```

```
데스크톱 JS 엔진의 가정:
  - 같은 코드가 수십·수백만 번 반복 실행됨 (브라우저 탭 수십 분 유지)
  - JIT 컴파일 비용은 장기적으로 회수됨
  - RAM은 GB 단위로 풍족함

모바일 RN 앱의 현실:
  - 앱 세션이 평균 1~3분 (짧다)
  - 같은 함수가 수십 번 정도만 실행됨
  - JIT 컴파일이 회수되기 전에 앱이 백그라운드로 감
  - "정상상태 처리량"보다 "차가운 시작 속도"가 사용자 경험을 결정

결론: 모바일에 특화된 엔진이 필요했다
       Hermes는 이 차이를 인정한 첫 RN 엔진
```

---

## 😱 잘못된 이해

### Before: Hermes는 V8보다 빠르다

```javascript
// ❌ 잘못된 이해
// "Hermes로 바꾸면 JS 코드가 더 빨라진다"

// ✅ 실제:
// 정상상태에서 Hermes는 V8보다 명백히 느리다.
// V8 TurboFan은 핫 코드를 네이티브 머신 코드로 컴파일한다.
// Hermes는 인터프리터만 가지므로 같은 루프를 100배 돌리면 V8이 압도한다.
// Hermes의 빠름은 "처음 화면이 뜨기까지의 시간"에 한정된다.
// 그 이후 처리량은 의도적으로 포기한 영역이다.
```

### Before: JIT가 없으면 후진 엔진이다

```javascript
// ❌ 잘못된 이해
// "JIT도 없는 엔진이 어떻게 모던 JS 엔진인가"

// ✅ 실제:
// JIT를 포기한 것은 무능이 아니라 의도된 트레이드오프다.
// JIT가 가져오는 것: 정상상태 처리량
// JIT가 가져가는 것:
//   - 런타임 메모리 (JIT 코드 캐시 + 인라인 캐시)
//   - 시작 비용 (워밍업 동안 인터프리터)
//   - 바이너리 크기 (JIT 컴파일러 자체가 큼)
//   - 보안 표면적 (실행 가능 메모리, W^X 위반)
//   - iOS App Store 정책 (JIT 금지)
// 모바일은 위의 비용들이 처리량보다 비싸다.
```

### Before: Hermes가 RN을 위해 JS 표준을 줄였다

```javascript
// ❌ 잘못된 이해
// "Hermes는 일부 JS 기능을 지원 안 한다 → 표준을 무시한다"

// ✅ 실제:
// Hermes는 ES2015+ 대부분을 지원한다.
// 초기에는 Proxy, with, eval 일부 제약이 있었지만 현재는 대부분 해결됨.
// 의도적으로 빼는 것은 "정적 분석을 깨뜨려 시작 비용을 늘리는" 기능들.
// 예: 동적 eval은 바이트코드 사전 컴파일을 무력화한다.
// 표준을 줄인 것이 아니라, AOT 친화적 부분집합을 우선시한 것.
```

---

## ✨ 올바른 이해와 패턴

### After: Hermes는 "시작·메모리 우선" 엔진

```
설계 목표 (Meta 공식):
  [1] 앱 시작 시간 단축 (TTI)
       → 빌드 타임에 바이트코드 사전 생성 (.hbc)
       → 런타임 파싱/컴파일 비용 = 0

  [2] 메모리 사용량 축소
       → JIT 코드 캐시 없음
       → 인라인 캐시·hidden class 단순화
       → 모바일 전용 generational GC

  [3] 바이너리(엔진) 크기 축소
       → JIT 컴파일러 미포함
       → 표준 라이브러리 정밀 큐레이션

  의도적으로 양보:
  [×] 정상상태 처리량 (V8 대비 2~5배 느림)
  [×] 마이크로벤치 점수 (Octane, Speedometer)
```

### After: 엔진 선택은 비즈니스 트레이드오프

```javascript
// 올바른 사고
//
// Q1: 우리 앱은 "차가운 시작이 잦은가, 긴 세션인가?"
//   - 차가운 시작 잦음(피드 앱·메신저)  → Hermes 압도적
//   - 긴 세션 + CPU 무거움(게임·계산)   → V8/JSC가 나을 수 있음
//
// Q2: 디바이스 타겟이 저사양인가, 고사양인가?
//   - 저사양(인도·동남아 대중)         → Hermes (메모리 절약)
//   - 고사양(북미·유럽)                → 차이 작아짐
//
// Q3: APK/IPA 크기에 민감한가?
//   - 매우 민감(글로벌 신흥시장)        → Hermes
//   - 둔감                              → 무관
//
// 결론: 대부분의 모바일 케이스에서 Hermes가 정답
//      그래서 RN 0.70부터 기본 엔진이 됨
```

### After: Hermes는 RN과 진화를 같이한다

```
Hermes ↔ RN 통합 흐름:

  app.js
    │
    ▼
  hermesc (빌드 타임 바이트코드 컴파일러)
    │
    ▼
  app.hbc (사전 컴파일된 바이트코드)
    │
    ▼ APK/IPA에 포함
  앱 설치
    │
    ▼ 앱 실행
  Hermes VM이 .hbc를 mmap으로 로드
    │
    ▼ 파싱·컴파일 없음
  바로 인터프리터 실행
    │
    ▼
  JSI를 통해 네이티브 모듈/Fabric 호출
```

---

## 🔬 내부 동작 원리

### 1. Hermes의 아키텍처 — 무엇이 빠지고 무엇이 남았는가

```
V8 (참고용 구조):
  ┌─────────────────────────────────────────────────┐
  │ JS 소스                                         │
  │   ↓ Parser (런타임)                             │
  │ AST                                             │
  │   ↓ Ignition Compiler                           │
  │ 바이트코드                                       │
  │   ↓ Ignition Interpreter (인터프리터)            │
  │   ↓ Sparkplug (baseline JIT)                    │
  │   ↓ TurboFan (optimizing JIT)                   │
  │ 머신 코드 (x86/arm)                              │
  └─────────────────────────────────────────────────┘
  + Inline Caches, Hidden Classes, Deoptimization 등 다층 캐시

Hermes (의도적으로 깎인 구조):
  ┌─────────────────────────────────────────────────┐
  │ JS 소스                                         │
  │   ↓ Parser (빌드 타임 — hermesc)                 │
  │ AST                                             │
  │   ↓ Compiler (빌드 타임)                        │
  │ 바이트코드 (.hbc) ← 앱 번들에 포함               │
  │   ↓ Interpreter (런타임)                        │
  │ 실행                                             │
  └─────────────────────────────────────────────────┘
  + (JIT 없음) + (생성기·코드캐시 없음)
```

### 2. 런타임 메모리 레이아웃

```
앱 실행 직후 Hermes의 메모리 구조:

  ┌────────────────────────────┐
  │ 코드 영역 (mmap 읽기 전용)  │ ← .hbc 파일을 그대로 매핑
  │  Function 1 bytecode       │   (RAM에 복사 안 함)
  │  Function 2 bytecode       │
  │  String Table              │
  │  Constant Pool             │
  └────────────────────────────┘
              │
              ▼ 실행
  ┌────────────────────────────┐
  │ 인터프리터 스택             │ ← 호출 시 register 할당
  │  Frame 1                   │
  │  Frame 2                   │
  └────────────────────────────┘
              │
              ▼ 객체 할당
  ┌────────────────────────────┐
  │ Hermes Heap (GC 대상)       │ ← young/old generation
  │  Objects, Arrays, Strings  │
  └────────────────────────────┘

핵심: 바이트코드 영역은 mmap 페이지 — 디스크에서 paged in
       → 메모리 압박 시 OS가 자동으로 paged out 가능
       → 실질 RAM 사용량 = 객체 힙만
```

### 3. JIT 없는 인터프리터의 핫 패스 최적화

```
JIT가 없다고 손 놓는 것이 아님. Hermes는 인터프리터 자체를 최적화:

  [1] 레지스터 기반 VM (스택 기반이 아님!)
       → 한 명령으로 여러 피연산자를 직접 지정
       → 디스패치 횟수 감소

  [2] 명령 디스패치 (computed goto)
       → switch보다 빠른 디스패치 (~30% 차이)
       → C++ 컴파일러가 분기 예측을 살림

  [3] 인라인 캐시 (작은 형태)
       → 속성 접근에 hidden class 캐시
       → V8보다 단순화된 1-슬롯 캐시

  [4] String table
       → 자주 쓰는 문자열은 .hbc 안의 ID 하나로 참조
       → 비교가 정수 비교로
```

---

## 💻 실험으로 확인하기

### 실험 1: Hermes 활성화 확인

```javascript
// App.tsx — Hermes가 켜져 있는지 런타임에 확인
import { Text, View } from 'react-native';

export default function App() {
  const isHermes = () => !!(global as any).HermesInternal;
  return (
    <View>
      <Text>Engine: {isHermes() ? 'Hermes' : 'JSC/V8'}</Text>
      <Text>Version: {(global as any).HermesInternal?.getRuntimeProperties?.()?.['OSS Release Version']}</Text>
    </View>
  );
}
// 출력 예:
//   Engine: Hermes
//   Version: 0.12.0
```

### 실험 2: 같은 코드를 JSC vs Hermes로 비교

```bash
# 1) Hermes 비활성화 빌드 (android/app/build.gradle)
#    hermesEnabled = false
./gradlew assembleRelease
mv app-release.apk app-jsc.apk

# 2) Hermes 활성화 빌드
#    hermesEnabled = true
./gradlew assembleRelease
mv app-release.apk app-hermes.apk

# 3) APK 크기 비교
ls -lh app-*.apk
# app-jsc.apk     45M
# app-hermes.apk  39M  ← -6MB

# 4) TTI 측정 (Android Studio Profiler 또는 adb 명령)
adb shell am start -W com.myapp/.MainActivity
# JSC:     ThisTime: 2730 ms
# Hermes:  ThisTime: 1750 ms
```

### 실험 3: hermesc로 직접 바이트코드 생성

```bash
# hermesc 설치 (RN 프로젝트 안에 포함되어 있음)
HERMESC=node_modules/react-native/sdks/hermesc/osx-bin/hermesc

# 간단한 JS 파일 컴파일
echo "const x = 1 + 2; console.log(x);" > test.js
$HERMESC -emit-binary -out test.hbc test.js
ls -l test.hbc
# 바이트코드 파일 생성됨

# 바이트코드 덤프
$HERMESC -dump-bytecode test.js
# 출력:
#   Function<global>(1 params, 10 registers, 0 symbols):
#     LoadConstUInt8     r0, 1
#     LoadConstUInt8     r1, 2
#     Add                r2, r0, r1
#     GetGlobalObject    r3
#     GetByIdShort       r4, r3, 1, "console"
#     ...
```

### 실험 4: Hermes 통계 출력

```javascript
// 디버그 빌드에서 GC·메모리 통계 확인
const stats = (global as any).HermesInternal?.getRuntimeProperties?.();
console.log(stats);
// 출력 예:
// {
//   "OSS Release Version": "0.12.0",
//   "Build": "Release",
//   "Bytecode Version": 89,
//   "GC": "hades"
// }

// GC 강제 실행 + 통계
(global as any).gc?.();
const heap = (global as any).HermesInternal?.getInstrumentedStats?.();
console.log(heap);
// { "js_heapSize": 8423424, "js_allocatedBytes": 6234112, ... }
```

---

## 📊 측정

```
RN 0.74, Pixel 6 (Android), 동일 앱 (간단 피드)

  JSC:
    APK 크기            : 45 MB
    앱 시작 시간 (cold) : 2730 ms
    TTI (첫 인터랙션)   : 3450 ms
    RAM (앱 시작 후)    : 185 MB
    JS 번들 파싱 시간    : 480 ms

  V8:
    APK 크기            : 53 MB (+8)
    앱 시작 시간 (cold) : 2400 ms
    TTI                 : 3100 ms
    RAM                 : 220 MB (+35)
    JS 번들 파싱 시간    : 410 ms
    [정상상태 처리량]    : Hermes 대비 2~5배

  Hermes:
    APK 크기            : 39 MB (-6 vs JSC)
    앱 시작 시간 (cold) : 1750 ms (-980)
    TTI                 : 2200 ms (-1250)
    RAM                 : 136 MB (-49)
    JS 번들 파싱 시간    : ~0 ms (.hbc 사용)

비교의 정체:
  Hermes는 "파싱 시간 480ms"를 통째로 0으로 만든다
  추가로 JIT 워밍업 시간 (수백 ms)도 없다
  → 차가운 시작에서 1초 이상 차이가 자연스럽게 발생

저사양 디바이스에서 격차가 더 벌어진다:
  Pixel 6 (고사양): JSC→Hermes TTI 36% 단축
  저사양 (인도 시장): JSC→Hermes TTI 50%+ 단축 (Meta 보고)
```

---

## 🤔 트레이드오프

```
Hermes 채택의 이득:
  ✅ 앱 시작 시간 30~50% 단축
  ✅ RAM 사용량 20~30% 감소 (저사양 디바이스 생존율 향상)
  ✅ APK/IPA 크기 5~10MB 감소
  ✅ iOS에서 JIT 정책 우회 (App Store JIT 금지 무관)
  ✅ 바이트코드 디버깅·프로파일링 도구 제공
  ✅ Chrome DevTools 직접 연결 가능

Hermes 채택의 비용:
  ❌ 정상상태 JS 처리량 V8 대비 2~5배 느림
  ❌ 무거운 계산(이미지 처리, 대규모 배열 변환)에 부적합
  ❌ 일부 JS 기능 호환성 이슈 (과거 Proxy, 동적 eval — 현재는 대부분 해결)
  ❌ 빌드 시간이 약간 늘어남 (.hbc 생성)
  ❌ 디버깅 시 바이트코드 레벨 이해 필요

언제 Hermes를 피해야 하나:
  - JS 측에서 무거운 계산이 지속되는 앱 (게임·실시간 비디오 처리)
  - WebView 호환성을 흉내내야 하는 임베디드 케이스
  - 매우 동적인 코드(Function/eval 의존)가 핵심인 앱

언제 Hermes가 최선인가:
  - 일반적 RN 앱 (UI 위주, 네이티브 모듈 호출 위주)
  - 저사양 디바이스 타겟 (글로벌 시장)
  - 차가운 시작이 잦은 앱 (피드·메신저·커머스)
```

---

## 📌 핵심 정리

```
Hermes의 정체
  Meta가 RN을 위해 만든 모바일 특화 JS 엔진
  설계 목표: 시작 시간↓, 메모리↓, 앱 크기↓
  의도적으로 양보한 것: 정상상태 처리량(JIT 부재)

세 가지 기둥
  [1] 바이트코드 사전 컴파일 (AOT)
       → 런타임 파싱 비용 = 0
  [2] JIT 없는 인터프리터
       → 메모리·코드 크기·시작 비용 절감
  [3] 모바일 GC (generational, mobile-aware)
       → 작은 힙에 최적화

엔진 비교 한눈에

  ┌─────────┬────────┬──────────┬────────┬─────────┐
  │         │  AOT?  │   JIT?   │ Heap   │ TTI     │
  ├─────────┼────────┼──────────┼────────┼─────────┤
  │ V8      │   ×    │ 3계층     │  큼   │  중간   │
  │ JSC     │   ×    │ 4계층     │ 중간  │  느림   │
  │ Hermes  │  .hbc  │   없음   │ 작음  │  빠름   │
  └─────────┴────────┴──────────┴────────┴─────────┘

기본값으로의 채택
  RN 0.70 (2022) 부터 Hermes 기본 활성화
  대부분의 모바일 RN 앱에서 정답

다음 챕터 예고
  02 → .hbc 바이트코드 형식과 mmap 로딩
  03 → V8의 JIT 계층 vs Hermes 인터프리터 비교
  04 → 모바일 제약에 맞춘 generational GC
  05 → CDP로 Chrome DevTools 직접 연결하기
```

---

## 🤔 생각해볼 문제

**Q1.** "Hermes가 V8보다 빠르다"는 마케팅 문구가 절반만 맞다고 했다. 이 문구가 사실인 영역과 거짓인 영역을 구체적인 워크로드로 구분해 설명하라.

**Q2.** iOS는 App Store 정책상 JIT를 금지한다. 그렇다면 iOS의 JSC는 어떻게 동작하는가? Hermes는 같은 제약에서 어떤 우위를 가지는가?

**Q3.** RN 앱에서 "JS 측 무거운 계산"이 필요하다면 Hermes는 부적합하다고 했다. 그러나 단순히 V8/JSC로 바꾸는 것이 정답이 아닐 수도 있다. 어떤 대안이 더 RN의 철학에 맞는가?

> 💡 **해설**
>
> **Q1.** "빠르다"의 단위가 다르다. (1) 앱 시작·첫 화면까지의 wall-clock — Hermes 압도(차가운 시작 30~50% 단축). 이유는 파싱 비용 0과 JIT 워밍업 부재. (2) 동일 함수의 단발 호출 latency — 차이 작거나 Hermes가 약간 빠를 수도. JIT가 없어 deoptimization 같은 변동성이 없음. (3) 같은 함수를 수만 번 반복하는 hot loop — V8 압도. TurboFan이 만든 머신 코드가 인라인 캐시·escape analysis·loop unrolling을 다 적용한다. Hermes는 인터프리터 한 번 디스패치당 수십 ns가 고정 비용. 결론: "사용자가 체감하는 화면 응답성"에서 Hermes가 빠르고, "벤치마크 숫자"에서 V8이 빠르다. 둘 다 사실이지만 우리가 사용자에게 파는 것은 전자다.
>
> **Q2.** iOS JSC는 시스템 프레임워크로서 특별 권한(dynamic-codesigning entitlement)을 가져 JIT를 사용한다. 사용자 앱은 이 권한이 없어 JIT 메모리 영역을 만들 수 없다. WebKit 기반 WebView도 같은 시스템 권한을 받는다. 그러나 RN 앱이 임베드하는 JSC는 사용자 프로세스 내부이므로 — 흥미롭게도 iOS는 RN의 임베디드 JSC에 대해 인터프리터 모드만 허용한다. 즉 iOS에서 JSC는 사실상 인터프리터 모드로 동작하며, 이미 JIT를 못 쓰는 상태. 이 시점에서 Hermes는 "JIT 없는 인터프리터인데 더 작고 더 빠르게 설계된" 우위를 가진다. 같은 인터프리터 게임이라면 Hermes가 더 잘 한다. 또 Hermes는 .hbc 사전 컴파일이 추가로 가능. iOS에서 Hermes 채택이 특히 큰 이득인 이유.
>
> **Q3.** RN의 설계 철학은 "UI는 JS, 무거운 계산은 네이티브"다. 무거운 JS 계산이 필요하다면 그 자체가 설계 신호 — TurboModule이나 JSI HostObject로 옮길 후보다. 예: 이미지 처리, 암호화, 데이터 압축, ML 추론, JSON 대용량 파싱 등은 모두 네이티브 측 라이브러리(C++/Swift/Kotlin)가 더 빠르고 메모리 효율적이다. JSI 직접 호출이 가능해진 New Architecture에서는 경계 비용도 작아 부담이 적다. 따라서 "Hermes로는 부족하니 V8로 바꾸자"는 보통 잘못된 방향이며, "이 계산을 네이티브로 옮기자"가 RN스러운 답이다. Hermes가 처리량을 양보한 것은 "그 처리량이 정말 필요하다면 네이티브를 써야지 JS에서 할 일이 아니다"라는 메시지이기도 하다.

---

<div align="center">

**[다음: 바이트코드 사전 컴파일 ➡️](./02-bytecode-aot.md)**

</div>
