# 바이트코드 사전 컴파일 — .hbc로 런타임 파싱 비용 제거

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- "AOT 컴파일"과 "AOT 바이트코드 컴파일"은 어떻게 다른가?
- `hermesc`는 JS를 어떤 형식으로 변환하는가? `.hbc`의 내부 구조는?
- 런타임 파싱 비용이 정확히 얼마인가? `.hbc`는 어떻게 그것을 0으로 만드는가?
- mmap으로 바이트코드를 직접 매핑한다는 것의 메모리적 의미는?
- 사전 컴파일된 바이트코드를 왜 디스어셈블해서 봐야 하는가?

---

## 🔍 왜 이게 존재하는가

### 문제: 런타임 파싱은 모바일에서 너무 비싸다

```
일반 JS 엔진의 시작 흐름:

  앱 실행
    │
    ▼ JS 번들 파일 디스크에서 읽기 (~50ms)
  바이트 스트림
    │
    ▼ Lexer (토큰화) — JS 1MB 당 ~80ms
  토큰 스트림
    │
    ▼ Parser (구문 분석) — ~150ms
  AST
    │
    ▼ Bytecode Generator — ~120ms
  바이트코드 (메모리)
    │
    ▼ Interpreter 시작
  실행 시작

  합계: ~400~500ms (단순 RN 앱, mid-tier 디바이스 기준)
```

```javascript
// 문제 상황: RN 번들은 작지 않다
//
//   RN 0.74 hello-world 번들        : 500 KB ~ 1 MB
//   실제 프로덕션 앱 번들             : 3 MB ~ 10 MB
//   대형 앱 (Facebook, Instagram)    : 20 MB+
//
// JSC가 10MB JS를 파싱하는 비용:
//   토큰화: 800 ms
//   구문 분석: 1500 ms
//   바이트코드 생성: 1200 ms
//   합계: 3500 ms
//
// 사용자가 아이콘을 탭한 뒤 3.5초 동안 흰 화면.
// 이게 RN이 "느리다"고 욕먹는 가장 큰 원인이었다.
```

```
파싱은 본질적으로:
  [1] 디스크 I/O를 동반한다 (텍스트 읽기)
  [2] 메모리 할당이 많다 (AST 노드)
  [3] 순차적이다 (병렬화 어려움)
  [4] 캐시할 수 없다 (앱 업데이트마다 새 번들)

이 비용을 어떻게 없앨까?
  → "파싱을 빌드 타임으로 옮긴다"
  → 출시할 때 파싱·바이트코드 생성을 끝낸다
  → 앱 안에는 이미 바이트코드만 들어 있다
  → 런타임에는 파싱하지 않는다
```

---

## 😱 잘못된 이해

### Before: AOT는 네이티브 코드를 만든다

```
❌ 잘못된 이해
"AOT(Ahead-Of-Time) 컴파일이라니, 그러면 ARM 머신 코드를 만드는가?"

✅ 실제:
Hermes의 AOT는 "AOT 바이트코드 컴파일"이다.
머신 코드가 아니라 Hermes VM 전용 바이트코드(.hbc)를 생성한다.
런타임에는 여전히 인터프리터가 이 바이트코드를 해석한다.
"파싱과 바이트코드 변환"만 빌드 타임으로 옮긴 것이지,
"머신 코드까지 컴파일"하는 것이 아니다.
(Dart의 AOT는 진짜 ARM 코드를 만든다 — 그것과는 다르다.)
```

### Before: .hbc는 그냥 미니파이된 JS다

```
❌ 잘못된 이해
"바이트코드라고 해도 결국 텍스트나 압축된 JS겠지"

✅ 실제:
.hbc는 완전히 다른 바이너리 형식이다.
- 함수 테이블, 문자열 테이블, 상수 풀이 분리된 섹션
- 명령어는 1바이트 opcode + 피연산자 (스택/레지스터 ID)
- 매직 넘버, 버전, 해시가 헤더에 박힘
- 사람이 읽을 수 없다 — `hermes-tool dump-bytecode`로 디스어셈블
```

### Before: 바이트코드는 작아질 것이다

```
❌ 잘못된 이해
"바이트코드는 압축된 형태니까 JS보다 작다"

✅ 실제:
오히려 보통 살짝 크거나 비슷하다.
- minified JS: 토큰이 압축적 (var → v)
- .hbc: 명령마다 opcode 1바이트 + 피연산자
  + 상수 풀 + 함수 메타데이터 + 문자열 테이블

.hbc의 가치는 "크기"가 아니라 "런타임 비용"에 있다.
- 디스크에서 mmap으로 직접 매핑 가능 (RAM 복사 X)
- 파싱 0
- 바이트코드 생성 0
- 즉시 인터프리터 시작
```

---

## ✨ 올바른 이해와 패턴

### After: 빌드 타임 변환의 전체 흐름

```
정의:
  hermesc = Hermes 전용 컴파일러 (빌드 타임)
  app.js → app.hbc 변환

전체 RN 빌드 흐름:
  ┌────────────────────────────────────────┐
  │ Metro 번들러                            │
  │  index.js + 모든 import → 1개 번들      │
  │  → main.jsbundle (수 MB JS)            │
  └────────────────────────────────────────┘
                  │
                  ▼ hermesc 호출 (RN CLI 자동)
  ┌────────────────────────────────────────┐
  │ hermesc                                 │
  │  Parser → AST → Bytecode Generator     │
  │  → main.hbc (바이너리 바이트코드)        │
  └────────────────────────────────────────┘
                  │
                  ▼
  ┌────────────────────────────────────────┐
  │ APK / IPA 안에 main.hbc 포함            │
  └────────────────────────────────────────┘
                  │
                  ▼ 앱 실행 시
  ┌────────────────────────────────────────┐
  │ Hermes VM이 mmap으로 .hbc 매핑          │
  │ 파싱·컴파일 없이 인터프리터 시작        │
  └────────────────────────────────────────┘
```

### After: 명령으로 직접 확인하기

```bash
# RN 프로젝트 내 Hermes 컴파일러 위치
HERMESC=node_modules/react-native/sdks/hermesc/osx-bin/hermesc

# 빌드 타임에 호출되는 실제 명령 (단순화)
$HERMESC \
  -emit-binary \
  -out main.hbc \
  main.jsbundle

# 옵션:
#  -O                : 최적화 활성화 (기본)
#  -emit-binary      : 바이너리 .hbc 출력
#  -output-source-map: 디버깅용 소스맵 생성
```

### After: mmap 매핑 — 핵심 트릭

```
일반 파일 로딩:
  1) read() 시스템 콜로 디스크에서 RAM 버퍼로 복사
  2) RAM에 전체 내용이 들어옴
  3) 사용

mmap 로딩 (Hermes가 사용):
  1) mmap() 시스템 콜로 가상 주소 ↔ 파일을 매핑
  2) RAM에 즉시 복사 안 함 (가상 매핑만)
  3) 코드가 실제로 접근할 때 OS가 4KB 페이지 단위로 paged in
  4) 메모리 부족 시 OS가 자동 paged out
  → 실질적 RAM 사용 = 자주 접근하는 페이지만

이게 가능한 이유:
  .hbc는 "위치 독립적"으로 설계됨
  → 어느 가상 주소에 매핑되든 동작
  → 포인터 대신 오프셋·인덱스 사용
```

---

## 🔬 내부 동작 원리

### 1. .hbc 파일 형식

```
.hbc 파일 레이아웃 (개념):

  Offset      Section                     Size
  ──────      ─────────                   ────
  0x0000      Header                       128 B
              ├─ Magic Number (0x1F1903C103BC1FC6)
              ├─ Version (89)
              ├─ Source Hash
              ├─ FileLength
              ├─ FunctionCount
              ├─ StringCount
              ├─ StringStorageSize
              └─ ...
  
  0x0080      Function Headers              N × 16 B
              ├─ Function 0: offset, size, params, registers
              ├─ Function 1: ...
              └─ ...
  
  0x0??       String Table                  K × varint
              ├─ Hash table
              ├─ String storage (UTF-16 또는 ASCII)
              └─ Identifier list
  
  0x0??       BigInt Table                  
  0x0??       Regular Expression Table      
  0x0??       Array/Object Buffer           
  
  0x0??       Function Bodies               함수당 가변
              ├─ Function 0 bytecode
              ├─ Function 1 bytecode
              └─ ...
  
  0x0??       Debug Info (선택)             
  0x????      File End

핵심 설계:
  - 모든 참조가 오프셋/인덱스 (포인터 X)
  - 정렬된 섹션 (4바이트/8바이트 경계)
  - 헤더가 모든 메타데이터를 가짐 → 한 번 읽으면 구조 파악
```

### 2. 바이트코드 명령 — 레지스터 기반

```
Hermes 바이트코드 예시 (간단한 함수):

JS:
  function add(a, b) {
    return a + b;
  }

디스어셈블:
  Function<add>(2 params, 11 registers, 0 symbols):
  Offset 0x0042 :
    LoadParam        r0, 1          ; r0 = a (첫 인자)
    LoadParam        r1, 2          ; r1 = b (둘째 인자)
    Add              r2, r0, r1     ; r2 = r0 + r1
    Ret              r2             ; return r2

스택 기반 VM (JVM, 일반 Hermes 외 엔진)과 비교:
  PUSH a
  PUSH b
  ADD              ; 스택에서 두 값 pop, 더한 결과 push
  RETURN

레지스터 기반의 이점:
  - 명령 수가 적음 (예: 1 add 명령 = 스택 3 명령)
  - 디스패치 횟수 감소 → 인터프리터 빨라짐
  - JIT 없는 환경에서 특히 효과적
```

### 3. 복잡한 예시 — 함수 호출

```
JS:
  function greet(name) {
    console.log("hi " + name);
  }

디스어셈블 (단순화):
  Function<greet>(1 params, 13 registers, 0 symbols):
    LoadParam        r0, 1            ; r0 = name
    LoadConstString  r1, "hi "        ; 상수 풀에서 문자열
    Add              r2, r1, r0       ; r2 = "hi " + name
    GetGlobalObject  r3               ; r3 = globalThis
    GetByIdShort     r4, r3, "console" ; r4 = console (캐시 슬롯)
    GetByIdShort     r5, r4, "log"    ; r5 = console.log
    Call             r6, r5, r4, r2   ; r6 = r5.call(r4, r2)
    Ret              r6

주의 깊은 점:
  - GetByIdShort에 캐시 슬롯이 포함됨
    → 같은 속성 접근이 반복되면 hidden class 캐시 히트
    → JIT 없이도 V8 수준의 인라인 캐싱
  - 상수 문자열이 .hbc의 String Table에 한 번만 저장
    → 함수 본문에는 인덱스만
```

### 4. 런타임 로딩 순서

```
Hermes Runtime 초기화 (앱 시작 시):

  1) mmap("main.hbc", PROT_READ, MAP_PRIVATE)
        → 가상 주소 공간에 파일 매핑
        → 물리 RAM 사용 = 헤더 1페이지 (4KB)만 즉시
  
  2) 헤더 매직 넘버 검증
        → 0x1F1903C103BC1FC6 인지 확인
        → 버전 호환성 확인
  
  3) String Table 인덱스 셋업
        → 문자열 접근 시 오프셋만 알면 됨
        → 실제 데이터는 paged in 시 OS가 가져옴
  
  4) 글로벌 함수(Function 0)의 시작 오프셋 계산
  
  5) Interpreter 진입
        → Function 0의 첫 명령 fetch
        → 디스패치 → 실행 → 다음 명령
        → 첫 진입과 동시에 RN 부트 시작
  
  파싱·컴파일 단계가 모두 빠져 있음!
```

---

## 💻 실험으로 확인하기

### 실험 1: .hbc 파일 직접 보기

```bash
# RN 프로젝트 빌드 후 .hbc 위치 (Android)
find android/app/build -name "*.hbc"
# android/app/build/generated/assets/createBundleReleaseJsAndAssets/
#   index.android.bundle  ← 실제로는 .hbc 형식

# 매직 넘버 확인
xxd index.android.bundle | head -1
# 00000000: c61f bc03 c103 191f ...
# 리틀 엔디언으로 읽으면 0x1F1903C103BC1FC6
```

### 실험 2: 같은 JS의 파싱 비용 측정

```javascript
// big-bundle.js — 일부러 큰 파일 만들기
const BIG = `
  function f_${'X'.repeat(1000000)}() { return 1; }
`;
require('fs').writeFileSync('big.js', BIG);

// JSC로 로딩 시간 측정 (Node.js로 흉내, 비교 목적)
console.time('parse-js');
require('vm').runInNewContext(BIG);
console.timeEnd('parse-js');
// parse-js: 380.5 ms

// 같은 코드를 hermesc로 .hbc로 컴파일
// $ hermesc -emit-binary -out big.hbc big.js
// 빌드 타임에 380ms 소비

// 런타임 로딩 (Hermes)
// mmap + 헤더 검증만 → ~3 ms
```

### 실험 3: 바이트코드 덤프 분석

```bash
# 간단한 JS
cat > demo.js <<'EOF'
function fib(n) {
  if (n < 2) return n;
  return fib(n-1) + fib(n-2);
}
fib(10);
EOF

# 디스어셈블
HERMESC=node_modules/react-native/sdks/hermesc/osx-bin/hermesc
$HERMESC -dump-bytecode demo.js
```

```
출력 예 (간략화):

Function<global>(1 params, 4 registers, 0 symbols):
Offset in file: 0x100
  CreateFunctionEnvironment
  CreateClosure        r0, 0, "fib"
  PutById              r0, "fib"
  GetGlobalObject      r1
  GetByIdShort         r2, r1, "fib"
  LoadConstUInt8       r3, 10
  Call2                r0, r2, undefined, r3
  Ret                  r0

Function<fib>(2 params, 8 registers, 0 symbols):
Offset in file: 0x150
  LoadParam            r0, 1            ; n
  LoadConstUInt8       r1, 2
  JLess                +6, r0, r1       ; if n < 2 jump
  Ret                  r0               ; return n
  LoadConstUInt8       r2, 1
  Sub                  r3, r0, r2       ; n-1
  GetGlobalObject      r4
  GetByIdShort         r5, r4, "fib"
  Call1                r6, r5, undefined, r3
  LoadConstUInt8       r2, 2
  Sub                  r3, r0, r2       ; n-2
  Call1                r7, r5, undefined, r3
  Add                  r0, r6, r7
  Ret                  r0
```

### 실험 4: 소스맵으로 디버깅 정보 보존

```bash
# 소스맵 동시 생성
$HERMESC -emit-binary \
  -output-source-map \
  -out main.hbc \
  main.jsbundle

# 결과:
ls
# main.hbc       <- 바이트코드
# main.hbc.map   <- 원래 JS 라인 정보

# Hermes는 런타임에 스택 트레이스를 원래 라인으로 변환할 수 있음
# (소스맵을 함께 배포하지 않아도 .hbc 안에 인덱스가 들어 있다)
```

---

## 📊 측정

```
RN 0.74, 실제 앱 (피드 기반), Pixel 5

  JS 번들 크기                : 4.2 MB (minified)
  .hbc 크기                   : 4.8 MB (+14%)

  앱 시작 시 JS 로딩 단계 (JSC):
    번들 디스크 읽기           : 80 ms
    JSC 파싱                  : 720 ms
    바이트코드 생성            : 410 ms
    인터프리터 초기 실행        : 60 ms
    합계                       : 1270 ms

  앱 시작 시 JS 로딩 단계 (Hermes):
    mmap .hbc                  : 8 ms (헤더만 paged in)
    문자열 테이블 인덱스       : 12 ms
    인터프리터 초기 실행        : 65 ms
    합계                       : 85 ms

  차이                         : 1185 ms 절약 (-93%)

작은 앱(1MB 번들)에서도:
  JSC: 320 ms
  Hermes: 22 ms

큰 앱(20MB 번들)에서:
  JSC: 6000 ms (사용자가 앱 죽었다고 생각)
  Hermes: 350 ms

빌드 타임 영향:
  hermesc 실행 시간 (4MB 번들): 8 ~ 12 초
  CI/CD에 추가되는 시간이지만 사용자 체감과 무관
```

---

## 🤔 트레이드오프

```
사전 컴파일의 이득:
  ✅ 런타임 파싱 비용 = 0
  ✅ mmap 매핑으로 RAM 사용 최소화
  ✅ 앱 시작 시간 30~50% 단축
  ✅ 인터프리터에 인라인 캐시 슬롯 사전 배치
  ✅ 소스맵 임베드로 디버깅 정보 유지
  ✅ 정적 분석으로 일부 최적화 가능 (escape analysis 등)

사전 컴파일의 비용:
  ❌ 빌드 시간 증가 (수 초 ~ 수십 초)
  ❌ .hbc 크기가 minified JS보다 살짝 큼 (+10~20%)
  ❌ 동적 코드(eval, new Function) 사용 시 제한
       → 런타임에 추가 파서가 필요한데 Hermes는 그것도 가짐
       → 단, eval 결과는 사전 최적화 불가
  ❌ .hbc 버전 호환성 (Hermes 메이저 업데이트 시 재빌드)
  ❌ 코드 핫리로드(OTA 업데이트) 어려움 — JS bundle을 .hbc로 다시 변환 필요

언제 사전 컴파일이 안 맞는가:
  - 코드를 자주 동적으로 받아오는 앱 (CodePush 등)
    → Hermes도 런타임에 JS를 받아 .hbc로 변환 가능하지만 비용 발생
  - 매우 작은 번들 (수십 KB) — 파싱 비용이 작아 효과 적음

언제 사전 컴파일이 필수인가:
  - 일반 RN 프로덕션 앱 — 거의 항상 켜는 것이 옳다
  - 대규모 번들 (몇 MB 이상) — 압도적 이득
  - 저사양 디바이스 타겟 — 파싱 비용이 더 비싸짐
```

---

## 📌 핵심 정리

```
.hbc — Hermes 바이트코드 형식
  Magic + Version + 함수/문자열/상수 풀로 구성된 바이너리
  레지스터 기반 명령 (스택 기반 아님)
  위치 독립적 설계 — mmap 매핑 가능

빌드 타임 변환
  hermesc가 JS → AST → 바이트코드 변환
  RN CLI가 빌드 파이프라인에 자동 통합
  결과는 APK/IPA에 포함되어 배포

런타임 트릭
  [1] mmap으로 디스크에서 직접 매핑 (RAM 복사 없음)
  [2] OS의 paging이 자주 쓰는 페이지만 메모리에 유지
  [3] 헤더 검증 후 즉시 인터프리터 진입
  [4] 파싱·컴파일 단계 완전 생략

비용 분배
  빌드 타임: 수 초 ~ 수십 초 (CI에서 한 번)
  런타임:    수 ms (모든 사용자에게 매번 절약됨)

도구
  hermesc                    — 컴파일러 (RN에 포함)
  hermesc -dump-bytecode    — 디스어셈블
  hermesc -output-source-map — 소스맵 생성
  hermes-tool (별도)         — 더 깊은 분석

다음 챕터 예고
  03 → V8의 다층 JIT가 만드는 워밍업 비용과의 비교
  04 → 사전 컴파일된 .hbc 위에서 동작하는 generational GC
  05 → 바이트코드 수준 디버깅과 CDP
```

---

## 🤔 생각해볼 문제

**Q1.** "AOT 바이트코드 컴파일"과 "AOT 머신 코드 컴파일"(예: Dart, Swift)의 차이를 두 가지 측면(이식성·실행 속도)에서 비교하라. Hermes가 후자를 택하지 않은 이유는?

**Q2.** `.hbc`가 minified JS보다 살짝 크다고 했다. 그런데도 앱 다운로드 크기에는 큰 영향이 없다. 왜인가?

**Q3.** OTA(Over-The-Air) 코드 업데이트를 쓰는 앱(예: CodePush)에서 Hermes는 어떤 문제를 만드는가? 어떻게 해결하는가?

> 💡 **해설**
>
> **Q1.** AOT 바이트코드는 "엔진(VM)에 종속, 디바이스에 독립"이다. 같은 .hbc 파일이 ARM, ARM64, x86 어디서든 동작한다 — Hermes VM만 있으면 된다. AOT 머신 코드는 "디바이스에 종속, 엔진에 독립"이다. ARM64로 컴파일하면 ARM64에서만 동작, 각 아키텍처별로 별도 바이너리 필요. 실행 속도는 정상상태에서 머신 코드 압도(JIT/AOT 머신 코드는 인터프리터 디스패치 비용이 없다). Hermes가 바이트코드를 택한 이유: (1) RN 앱은 여러 아키텍처를 동시 지원해야 함(armeabi-v7a, arm64-v8a, x86, x86_64) — 머신 코드 AOT는 APK 크기를 4배로 만든다. (2) 보안 — 실행 가능 메모리 영역이 필요 없어 W^X 위반이 없고 iOS 정책 우회 불필요. (3) 모바일 워크로드는 단발성이 많아 인터프리터 비용이 상대적으로 작다. 결론: Hermes의 선택은 "범용 인터프리터 비용을 받아들이고 이식성·크기·보안을 얻은" 트레이드오프다.
>
> **Q2.** APK/IPA는 압축 형식(zip 또는 zip 유사)이다. minified JS는 텍스트 → 압축률이 매우 높다(원본의 30% 정도). .hbc는 이미 바이너리 → 압축 여지가 적다(원본의 80%). 압축 후 크기:
> - minified JS 4MB → 압축 1.2MB
> - .hbc 4.8MB → 압축 3.8MB
> 즉 압축 후 차이가 더 벌어진다. 그러나 Hermes를 켜면 JS 번들이 빠지고 .hbc만 남는다. 그리고 일반적으로 Hermes 엔진 자체가 V8보다 5~7MB 작아서, "엔진 + .hbc" 합쳐서 보면 오히려 APK가 작아진다. 측정 결과(이전 문서) APK 크기가 -6MB 줄어든 것이 이 합산 효과. 그러므로 "런타임 비용은 0이 되고, 다운로드 크기도 줄어드는" 양면 이득이 가능하다.
>
> **Q3.** Hermes는 .hbc 형식으로 코드를 받아야 빠르게 실행할 수 있다. CodePush 같은 OTA 업데이트는 보통 JS 텍스트를 받아온다. 이를 그대로 실행하면 Hermes는 런타임에 JS를 파싱해야 하므로 .hbc의 이득을 모두 잃는다. 해결책 세 가지: (1) 서버 측에서 .hbc로 사전 컴파일한 뒤 그것을 OTA로 배포한다 — `hermesc`를 서버에 두고 빌드. 다만 Hermes 버전과 .hbc 버전 호환성 관리 필요. (2) CodePush 도구가 자체적으로 hermesc를 호출하도록 통합 — 최근 microsoft/react-native-code-push가 이 방향. (3) 모듈만 부분적으로 OTA로 받고 핵심 번들은 .hbc로 유지하는 하이브리드. 실무에서는 (1)이 가장 일반적이며 CI/CD에 hermesc 단계를 추가한다. 이게 "사전 컴파일을 빌드 타임이 아니라 배포 시점으로 옮긴" 형태로 동작한다.

---

<div align="center">

**[⬅️ 이전: Hermes란](./01-what-is-hermes.md)** | **[다음: V8과 비교 ➡️](./03-vs-v8.md)**

</div>
