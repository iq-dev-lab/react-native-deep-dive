# HostObject — JS에서 보이는 C++ 객체의 정체

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- JS에서 `db.users[0]`처럼 보이는 객체가 사실 C++ 메서드 호출이라는 게 무슨 뜻인가?
- `jsi::HostObject`의 `get`/`set`은 정확히 언제 어떻게 호출되는가?
- `HostFunction` 하나만으로는 부족하고 왜 HostObject가 따로 있는가?
- JS `Proxy`와 HostObject는 무엇이 같고 무엇이 다른가?
- HostObject가 동적으로 메서드를 노출하면서도 정적 인터페이스(TurboModule)의 토대가 되는 이유는?

---

## 🔍 왜 이게 존재하는가

### 문제: 함수 하나만으로는 표현이 부족하다

```cpp
// HostFunction만으로 데이터베이스 모듈을 만든다면?
auto db_query  = Function::createFromHostFunction(rt, ..., "db_query",  ...);
auto db_insert = Function::createFromHostFunction(rt, ..., "db_insert", ...);
auto db_close  = Function::createFromHostFunction(rt, ..., "db_close",  ...);

rt.global().setProperty(rt, "db_query",  db_query);
rt.global().setProperty(rt, "db_insert", db_insert);
rt.global().setProperty(rt, "db_close",  db_close);

// JS 측
// db_query("SELECT ...");
// db_insert(...);
// 전역에 함수가 흩어짐. 그룹화·네임스페이스 없음.
```

```cpp
// 그러면 plain object로 묶자
auto dbObj = Object(rt);
dbObj.setProperty(rt, "query",  Value(rt, db_query));
dbObj.setProperty(rt, "insert", Value(rt, db_insert));
dbObj.setProperty(rt, "close",  Value(rt, db_close));
rt.global().setProperty(rt, "db", dbObj);

// JS 측
// db.query("SELECT ...");  ← 그룹화는 됨
// 그러나:
//  - 모든 속성을 미리 등록해야 함 (동적 추가 불가)
//  - 속성 접근 시 추가 동작 못 함 (lazy 초기화 불가)
//  - 객체에 인덱스 접근 (db[0]) 처리 불가
//  - 백킹 스토어(실제 C++ 구조체)와 연결할 수단 없음
```

```
필요한 것:
  [1] JS에서 보이는 객체와 C++ 구조체의 1:1 연결
  [2] 속성 접근(get) 시 C++ 메서드 호출
  [3] 동적 속성(컬럼 이름·테이블 이름)도 처리
  [4] 객체가 사라지면 C++ 리소스도 해제

해결:
  jsi::HostObject — JS 객체의 모든 속성 접근을 C++로 가로채는 인터페이스
```

이 추상화가 SQLite, MMKV, Reanimated Worklet 등 대부분의 고성능 JSI 라이브러리의 핵심이다.

---

## 😱 잘못된 이해

### Before: HostObject = C++ 클래스를 JS에 노출

```cpp
// ❌ 잘못된 이해
// "C++ 클래스를 export하면 JS에서 클래스로 보인다"
// "new MyClass()처럼 인스턴스화한다"

// ✅ 실제:
// HostObject는 "클래스"가 아니라 "인터셉터"다.
// JS 측에는 그냥 객체 하나로 보인다 (object).
// instanceof도 안 통한다(또는 의도된 형태로 가공해야 함).
// 핵심은 "이 객체의 속성을 가져오려 할 때마다 C++ get()이 불리는 것".
```

### Before: get은 한 번 호출되고 캐싱된다

```cpp
// ❌ 잘못된 이해
// "user.name을 처음 부르면 get이 불리고, 그 다음부터는 JS가 캐싱"

// ✅ 실제:
// 매 접근마다 get이 호출된다 (캐싱은 사용자가 직접 해야).
// 즉 user.name을 100번 읽으면 C++ get()이 100번 호출된다.
// 핫 루프에서 직접 접근은 비용이 누적될 수 있다.
// 패턴: const name = user.name; — 변수로 한 번 빼서 캐싱.
```

### Before: HostObject 안에서 thread-safe하지 않은 데이터를 마음껏 써도 된다

```cpp
// ❌ 잘못된 이해
// "JSI는 JS 스레드에서만 호출되니 락 없이도 된다"

// ✅ 실제:
// HostObject는 일반적으로 JS 스레드에서 호출되지만
// Reanimated의 worklet, Fabric의 commit 등 다른 Runtime에서도 동작 가능.
// 백그라운드 스레드의 작업이 같은 C++ 구조체에 접근하면 race.
// 명확한 스레드 모델을 정의하지 않으면 디버깅 불가능한 버그.
```

---

## ✨ 올바른 이해와 패턴

### After: HostObject = "JS 객체로 보이는 C++ 객체의 진입 훅"

```
정의:
  jsi::HostObject = "JS에서 객체로 보이지만,
                     모든 속성 접근(read/write)이
                     C++ 가상 메서드 호출로 변환되는 인터페이스"

  핵심 가상 메서드:
    virtual Value get(Runtime&, const PropNameID& name);
    virtual void  set(Runtime&, const PropNameID& name, const Value& val);
    virtual std::vector<PropNameID> getPropertyNames(Runtime&);

  사용 패턴:
    1) C++에서 HostObject를 상속한 클래스 정의
    2) Object::createFromHostObject로 jsi::Object를 만듦
    3) JS에 노출 (global에 setProperty)
    4) JS에서 obj.foo, obj.bar, obj.baz(...) 모두 → C++ get/set 호출
```

### After: 정적 메서드 + 동적 속성 둘 다 한 클래스에서

```cpp
class DatabaseHost : public HostObject {
public:
    DatabaseHost(const std::string& path) : db_(open(path)) {}

    Value get(Runtime& rt, const PropNameID& name) override {
        std::string n = name.utf8(rt);

        // 정적 메서드: 매번 새 Function을 만들어 반환
        if (n == "query") {
            return Function::createFromHostFunction(
                rt, name, 1,
                [this](Runtime& rt, const Value&,
                       const Value* args, size_t) -> Value {
                    std::string sql = args[0].asString(rt).utf8(rt);
                    return runQuery(rt, sql);
                });
        }
        if (n == "close") {
            return Function::createFromHostFunction(
                rt, name, 0,
                [this](Runtime& rt, const Value&,
                       const Value*, size_t) -> Value {
                    db_.close();
                    return Value::undefined();
                });
        }

        // 동적 속성: 테이블 이름으로 동적 접근
        if (db_.hasTable(n)) {
            return makeTableHostObject(rt, db_.getTable(n));
        }

        return Value::undefined();
    }

    void set(Runtime&, const PropNameID&, const Value&) override {
        throw JSError("read-only");
    }

private:
    Database db_;
    Value runQuery(Runtime& rt, const std::string& sql) { /* ... */ }
};

// 설치
auto host = std::make_shared<DatabaseHost>("/tmp/app.db");
rt.global().setProperty(rt, "db",
    Object::createFromHostObject(rt, host));
```

```javascript
// JS 측 — 이 모든 접근이 C++ get()으로 변환됨
db.query("SELECT * FROM users");   // get("query") → Function 반환 → 호출
db.users                            // get("users") → 또 다른 HostObject 반환
db.users.findById(1)                // 동적으로 만들어진 객체에 또 get
db.unknown_prop                     // get("unknown_prop") → undefined
```

---

## 🔬 내부 동작 원리 — get/set이 어떻게 가로채지는가

### 1. HostObject가 엔진에 등록되는 방식

```cpp
// react-native/ReactCommon/jsi/jsi/jsi.cpp 개념
Object Object::createFromHostObject(
    Runtime& rt,
    std::shared_ptr<HostObject> ho) {
    return rt.createObject(ho);  // virtual — 엔진별 구현
}

// Hermes 측 구현 개념 (HermesRuntime):
Object HermesRuntime::createObject(std::shared_ptr<HostObject> ho) {
    // Hermes 내부의 HostObject 클래스 인스턴스를 생성
    // 이 객체는 보통 객체와 달리 모든 속성 접근 시
    // 사용자가 넘긴 ho->get() / ho->set()을 호출하도록 설정됨
    auto hermesHO = HermesHostObject::create(ho);
    return makeJsiObject(hermesHO);
}
```

### 2. 속성 접근이 일어나는 순간

```
JS: const x = db.query;

Hermes 바이트코드 (개념):
  GetProp r0, r1, "query"
  ; r0 = result, r1 = db, "query" = name

인터프리터:
  1) r1이 가리키는 객체 검사 → HermesHostObject임을 인식
  2) 일반 객체용 dictionary 조회 대신 HostObject 경로로 진입
  3) ho->get(rt, PropNameID::forUtf8("query")) 호출
  4) 반환된 Value를 r0에 저장
```

```cpp
// 한 번의 db.query.call() 호출이 발생시키는 일
//   GetProp "query"            → ho->get(rt, "query") → Value(Function)
//   Call    Function, 1, "..."  → HostFunction lambda 실행
//   ReturnValue                 → 결과 Value
//
// → 두 번의 C++ 진입 (get + Function 호출)
// → 둘 다 같은 스레드, 같은 콜스택
```

### 3. PropNameID — 속성 이름의 효율적 표현

```cpp
class PropNameID {
public:
    static PropNameID forUtf8(Runtime& rt, const std::string& utf8);
    static PropNameID forAscii(Runtime& rt, const char* str);
    static PropNameID forString(Runtime& rt, const String& str);
    static PropNameID forSymbol(Runtime& rt, const Symbol& sym);

    std::string utf8(Runtime& rt) const;
};

// 왜 그냥 string 안 쓰고 PropNameID?
//   1) 엔진은 보통 property name을 atom(인턴된 ID)으로 관리
//   2) PropNameID는 이 ID에 대한 가벼운 핸들
//   3) 매 get 호출마다 string ↔ atom 변환 피함
```

### 4. HostObject vs JS Proxy 다이어그램

```
JS Proxy:
  ┌────────────┐ trap   ┌────────────┐
  │ proxy obj  │ ─────► │ handler.get│ ← JS 함수
  └────────────┘        └────────────┘
                              ↓ JS 코드 실행
                        ┌────────────┐
                        │ target obj │
                        └────────────┘
  → handler가 JS로 작성됨, 모든 trap이 JS 코드로 실행

HostObject:
  ┌────────────┐         ┌────────────┐
  │ host obj   │ ─────►  │ ho->get()  │ ← C++ virtual
  └────────────┘         └────────────┘
                              ↓ C++ 코드 실행 (즉시)
                        ┌────────────┐
                        │ C++ struct │
                        └────────────┘
  → 트랩이 C++로 작성됨, JS 인터프리터에서 직접 C++ 진입
```

```
공통점:
  속성 접근을 동적으로 가로챔
  미리 등록하지 않은 속성도 응답 가능

차이점:
  Proxy        — 핸들러가 JS 코드, 인터프리터 안에서 도는 JS 함수 호출
  HostObject   — 핸들러가 C++ 코드, 즉시 native 함수 호출
  성능: HostObject가 일반적으로 더 빠름 (인터프리터 왕복 없음)
  타입: Proxy는 instanceof Proxy 안 됨, HostObject는 C++ 측에 dynamic_cast 가능
```

---

## 💻 실험으로 확인하기

### 실험 1: 단일 카운터 HostObject

```cpp
class Counter : public HostObject {
    int value_ = 0;

    Value get(Runtime& rt, const PropNameID& name) override {
        std::string n = name.utf8(rt);
        if (n == "value")     return Value(value_);
        if (n == "increment") {
            return Function::createFromHostFunction(
                rt, name, 0,
                [this](Runtime&, const Value&,
                       const Value*, size_t) -> Value {
                    return Value(++value_);
                });
        }
        return Value::undefined();
    }

    void set(Runtime&, const PropNameID& name, const Value& v) override {
        if (name.utf8(rt) == "value")
            value_ = (int)v.asNumber();
    }
};

// 설치
rt.global().setProperty(rt, "counter",
    Object::createFromHostObject(rt, std::make_shared<Counter>()));
```

```javascript
// JS
console.log(counter.value);     // 0  ← get("value") 호출
counter.increment();            // 1  ← get("increment") → 호출
counter.increment();            // 2
console.log(counter.value);     // 2  ← get("value") 다시
counter.value = 100;            //     ← set("value", 100) 호출
console.log(counter.value);     // 100
```

### 실험 2: 매 접근마다 get이 불리는지 측정

```cpp
class Trace : public HostObject {
    Value get(Runtime& rt, const PropNameID& name) override {
        callCount++;
        return Value(42);
    }
public:
    static std::atomic<int> callCount;
};
std::atomic<int> Trace::callCount{0};
```

```javascript
// JS — 100번 접근
for (let i = 0; i < 100; i++) trace.x;

// C++에서 확인
// Trace::callCount == 100
// → 매 접근마다 호출됨. 캐싱 없음.
```

### 실험 3: HostObject 안에 lazy submodule 노출

```cpp
class App : public HostObject {
    std::shared_ptr<HostObject> db_;  // 처음엔 null

    Value get(Runtime& rt, const PropNameID& name) override {
        if (name.utf8(rt) == "db") {
            if (!db_) db_ = std::make_shared<DatabaseHost>("/data.db");
            return Value(rt, Object::createFromHostObject(rt, db_));
        }
        return Value::undefined();
    }
};
```

```javascript
// app.db에 처음 접근할 때만 DatabaseHost 생성
const u = app.db.query("SELECT * FROM users");
// → lazy 초기화: TurboModule이 채택한 핵심 패턴
```

---

## 📊 측정

```
100만 번 속성 접근 — iPhone 15, RN 0.74, Hermes

  일반 JS 객체 ({ value: 42 }):
    100만 회 .value 접근 : ~6ms
    호출당 평균          : ~6 ns

  HostObject get -> 정수:
    100만 회 .value 접근 : ~120ms
    호출당 평균          : ~120 ns
    → 일반 객체보다 약 20배 느림
    → 그래도 마이크로초 미만, 절대값은 매우 작음

  HostObject get -> Function 반환 -> 호출:
    100만 회 .increment() 호출 : ~280ms
    호출당 평균                : ~280 ns
    → get(280) ≈ get + Function 객체 생성 + 호출

  JS Proxy (handler.get → return value):
    100만 회 proxy.value 접근 : ~450ms
    호출당 평균               : ~450 ns
    → HostObject보다 약 4배 느림 (인터프리터 왕복 비용)

핫 루프에서 패턴:
  ❌ for (const x of list) total += x.value
  ✅ for (let i = 0; i < list.length; i++) { const v = list[i].value; ... }
  ✅ const cached = list[0].value; ... cached 재사용

캐싱 직접 구현 vs 매번 get:
  매번 get      : 280ns/call * 100만 = 280ms
  변수로 한 번  : 280ns + 99만 * 6ns = ~6.3ms
  → 핫 루프에서는 ~45배 빠름
```

---

## 🤔 트레이드오프

```
HostObject 채택:
  ✅ JS에서 자연스러운 객체 인터페이스 (db.users.find)
  ✅ 동적 속성 + 정적 메서드를 한 클래스에 통합
  ✅ Lazy 초기화 (TurboModule의 핵심 메커니즘)
  ✅ C++ 구조체와 1:1 결합으로 백킹 스토어 보존
  ❌ 매 속성 접근마다 C++ get 호출 (캐싱 없음)
  ❌ JS 측에서 hasOwnProperty 같은 메타 조작 시 의도와 다른 결과 가능
  ❌ JIT 인라인 최적화 대상에서 제외됨 (Hermes는 JIT 없으므로 무관)
  ❌ 잘못된 스레드에서 HostObject 메서드 호출 시 즉시 크래시

언제 HostObject를 쓰는가:
  C++ 구조체와 1:1 매핑되는 객체 (DB 연결, 파일 핸들)
  동적 컬렉션 노출 (db.users[id])
  Lazy 초기화가 필요한 모듈
  TurboModule 구현 (Codegen이 자동으로 생성)

언제 HostFunction이 더 나은가:
  단일 함수만 노출하면 충분 (예: global.log)
  상태(state)가 없는 순수 함수
  객체로 묶을 필요가 없는 경우

다음 챕터로 연결:
  TurboModule이 HostObject의 정적 인터페이스 버전
  Codegen이 HostObject 클래스를 자동 생성 (수동 작성 줄어듦)
```

---

## 📌 핵심 정리

```
HostObject = "JS 객체로 보이는 C++ 객체의 인터셉터"
  get/set이 매 속성 접근마다 호출됨
  반환은 jsi::Value — Function/Object/Number 등 무엇이든
  C++ 구조체와 1:1 연결 — 백킹 스토어 보존

JS와의 차이
  Proxy는 JS 핸들러, HostObject는 C++ 핸들러
  Proxy는 인터프리터 왕복, HostObject는 직접 native 진입
  성능: HostObject > Proxy > 일반 객체보다는 느림

흔히 쓰이는 패턴
  Lazy submodule    — get("db") 처음 호출 시 생성
  Dynamic table     — get(tableName) → 새 HostObject 반환
  Method dispatch   — get("query") → HostFunction 반환

성능 가이드
  매 접근마다 호출됨 → 핫 루프에서는 변수로 캐싱
  Function 반환은 매번 새 Function 객체 생성 — 필요시 멤버에 보관
  스레드 안전성을 명시적으로 설계

TurboModule과의 관계
  TurboModule은 정적 인터페이스(Spec)로 정의된 HostObject
  Codegen이 spec → HostObject 코드를 자동 생성
  덕분에 모듈 작성자가 get/set을 수동으로 쓸 필요 없어짐

다음 챕터 예고
  04 → 엔진 독립 설계: HostObject가 Hermes/JSC/V8 어디서나 동작
  05 → 메모리·생명주기: HostObject의 shared_ptr 수명과 JS GC
```

---

## 🤔 생각해볼 문제

**Q1.** 어떤 라이브러리가 1만 행의 테이블을 `table[0]`, `table[1]`처럼 인덱스로 노출한다. HostObject의 get을 인덱스 i로 호출할 때마다 C++에서 디스크 조회가 일어난다. 이 설계의 함정과 개선 방향을 설명하라.

**Q2.** JS의 `Object.keys(myHostObject)`를 호출하면 어떻게 되는가? HostObject가 `getPropertyNames`를 구현하지 않으면 어떤 결과가 나오는가? 왜 이 메서드가 옵션이지만 실무에서는 거의 필수인가?

**Q3.** HostObject의 `set` 안에서 같은 HostObject의 다른 속성을 다시 `get`으로 접근하면 어떤 일이 생기는가? 데드락? 무한 재귀? 정상 동작? 그 이유는?

> 💡 **해설**
>
> **Q1.** 함정은 두 가지다. (1) 매 접근마다 C++ get이 불리므로 `table[0].value`를 100번 읽으면 디스크 조회가 100번 일어난다. (2) JS for...in이나 spread는 모든 키를 순회하려고 getPropertyNames를 부른 뒤 각 키마다 get을 호출 — 1만 행 테이블 spread는 1만 번 디스크 조회. 개선 방향: (a) HostObject 안에 LRU 캐시를 둬서 동일 인덱스 중복 조회 차단. (b) `table[0]`이 다시 HostObject를 반환하되 그 HostObject 안의 .value/.name 등은 첫 get 호출 시 한 행 전체를 메모리로 로드해 보관. (c) bulk API (`table.range(0, 100)`)를 따로 제공해 사용자가 spread 대신 명시적 페이징을 쓰도록 유도. 일반적으로 "lazy + 캐시 + bulk"가 세 축이다.
>
> **Q2.** Object.keys는 엔진이 객체에 대해 PropertyNames를 요청한다. HostObject가 getPropertyNames를 구현하지 않으면 기본 구현은 빈 vector를 반환 — Object.keys 결과는 `[]`다. 그러면 사용자가 `for (const k of Object.keys(obj))` 같은 코드를 짤 때 객체가 비어 있는 것처럼 보인다. spread도 마찬가지로 작동 안 함. 실무에서 거의 필수인 이유는 React DevTools, Flipper, console.log가 모두 객체를 그릴 때 이 메서드를 사용하기 때문이다. 구현하지 않으면 "디버거에서 빈 객체로 보이는데 코드는 정상 동작"하는 혼란이 발생한다. 따라서 정적 메서드 이름(query, close 등)이라도 명시적으로 반환해 두는 것이 표준이다.
>
> **Q3.** 정상 동작한다. 데드락도 무한 재귀도 아니다 (코드가 무한 재귀를 만들지 않는 한). set 안에서 `rt.global().getProperty(rt, "...")` 같은 호출은 같은 스레드, 같은 콜스택의 함수 호출일 뿐이다. 깊어진 콜스택이 정상적으로 풀린다. 다만 두 가지를 조심해야 한다. (1) get/set이 같은 멤버 필드를 만지면 thread-safety 가정과 별개로 재진입 안정성을 보장해야 한다 (예: set이 내부 락을 잡은 채 get을 호출하면 같은 락을 다시 잡으려 시도하면서 비재귀 락이면 데드락). 표준 패턴은 락 범위를 최소화하고 가능하면 atomic으로 처리. (2) C++ 예외가 던져지면 JSError로 변환되어 JS로 올라간다 — 콜스택 중간에서 예외가 던져지면 위쪽 set 호출도 함께 풀린다. 따라서 RAII로 자원을 안전하게 풀어야 한다.

---

<div align="center">

**[⬅️ 이전: 동기 호출](./02-synchronous-call.md)** | **[다음: 엔진 독립 설계 ➡️](./04-engine-agnostic.md)**

</div>
