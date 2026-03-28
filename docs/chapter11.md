# 프로젝트 구현 — 코드 통합과 디버깅

**Part 4 | 4주차 — 팀 프로젝트 기획 + 고도화 + 발표**

---

## 🎯 이 장에서 배우는 것

- [ ] AI가 생성한 여러 코드 조각을 하나의 프로젝트로 **통합**할 수 있다
- [ ] 통합 과정에서 발생하는 **변수명 충돌·좌표 오류**를 체계적으로 디버깅할 수 있다
- [ ] **테스트 → 수정 → 재테스트** 반복 과정을 경험하고, 발표 시연 시나리오를 확정할 수 있다

---

## 📚 핵심 개념

### 개념 1: 코드 통합 (Code Integration)

**비유로 시작** 🧩

> "코드 통합은 마치 **퍼즐 조각 맞추기**와 같아요. 팀원 A가 만든 '태양' 코드, 팀원 B가 만든 '행성 공전' 코드, 팀원 C가 만든 '충돌 효과' 코드를 하나의 GlowScript 파일에 합쳐야 합니다. 각 조각이 멋져도, 합칠 때 변수 이름이 겹치거나 좌표가 어긋나면 전체가 망가져요."

**정확한 정의**

코드 통합이란, 독립적으로 작성·테스트된 코드 모듈들을 **하나의 실행 가능한 프로그램**으로 합치는 과정입니다.

**예시로 확인 — 충돌이 발생하는 상황**

팀원 A의 코드에 `ball = sphere(pos=vector(0,0,0))`, 팀원 B의 코드에도 `ball = sphere(pos=vector(5,0,0))`이 있다면? 두 코드를 그냥 붙이면 **`ball`이 덮어씌워져서** A의 공이 사라집니다! 이런 문제를 찾아 고치는 것이 통합의 핵심입니다.

```mermaid
flowchart LR
    A["팀원 A 코드\n(태양 생성)"] --> D["통합 파일\n(하나의 GlowScript)"]
    B["팀원 B 코드\n(행성 공전)"] --> D
    C["팀원 C 코드\n(충돌 효과)"] --> D
    D --> E{"실행 테스트"}
    E -- "오류 발생" --> F["디버깅"]
    F --> D
    E -- "정상 작동" --> G["완성! 🎉"]
```

### 개념 2: 체계적 디버깅 (Systematic Debugging)

**비유로 시작** 🔍

> "디버깅은 마치 **의사의 진찰**과 같아요. 환자가 '배가 아파요'라고 하면, 의사는 어디가 아픈지, 언제부터 아팠는지, 뭘 먹었는지 **순서대로** 확인하죠. 코드도 마찬가지입니다. 에러 메시지를 읽고, 어디서 문제가 생겼는지 범위를 좁히고, 한 가지씩 고치세요."

**정확한 정의**

체계적 디버깅이란, 오류를 **재현 → 위치 파악 → 원인 분석 → 수정 → 재테스트** 순서로 해결하는 과정입니다.

**디버깅 3단계 요약**

- **1단계 — 에러 메시지 읽기**: 콘솔에 뜨는 빨간 글씨를 무시하지 마세요! `NameError`, `AttributeError` 등이 원인을 알려줍니다
- **2단계 — print 찍어보기**: 의심되는 변수 값을 `print()`로 출력해서 예상과 다른 값을 찾으세요
- **3단계 — AI에게 물어보기**: 에러 메시지를 복사해서 "이 에러가 왜 발생하는지 설명해줘"라고 요청하세요

---

## 🔨 따라하기 — 두 코드 조각을 통합하고 디버깅하기

아래 실습에서는 **팀원 A가 만든 태양 코드**와 **팀원 B가 만든 행성 코드**를 합치는 상황을 재현합니다.

### Step 1: 팀원 A의 코드 확인 (태양 생성)

```python
GlowScript 3.2 VPython

# 팀원 A: 태양 만들기
ball = sphere(pos=vector(0,0,0), radius=2, color=color.yellow, emissive=True)
light = local_light(pos=vector(0,0,0), color=color.yellow)
```

**실행 결과**: 화면 중앙에 노랗게 빛나는 태양이 나타납니다.

### Step 2: 팀원 B의 코드 확인 (행성 공전)

```python
GlowScript 3.2 VPython

# 팀원 B: 행성 공전
ball = sphere(pos=vector(5,0,0), radius=0.5, color=color.cyan)
v = vector(0,0,3)  # 행성 속도
dt = 0.01

while True:
    rate(100)
    # 원점을 향한 중력 방향 계산
    r = ball.pos
    direction = -norm(r)
    force = 50 / mag(r)**2
    a = force * direction
    v = v + a * dt
    ball.pos = ball.pos + v * dt
```

**실행 결과**: 파란 행성이 원점 주위를 공전합니다. 하지만 태양이 없어요!

### Step 3: 그냥 합치면? — 충돌 발생! 💥

두 코드를 단순히 이어 붙이면 문제가 생깁니다.

```python
GlowScript 3.2 VPython

# ❌ 문제 코드: 그냥 합친 버전
ball = sphere(pos=vector(0,0,0), radius=2, color=color.yellow, emissive=True)  # 태양
light = local_light(pos=vector(0,0,0), color=color.yellow)

ball = sphere(pos=vector(5,0,0), radius=0.5, color=color.cyan)  # 행성 — ball을 덮어씀!
v = vector(0,0,3)
dt = 0.01

while True:
    rate(100)
    r = ball.pos
    direction = -norm(r)
    force = 50 / mag(r)**2
    a = force * direction
    v = v + a * dt
    ball.pos = ball.pos + v * dt
```

**실행 결과**: 태양은 화면에 보이지만 **움직이는 건 행성뿐**입니다. 태양의 변수 `ball`이 행성으로 덮어씌워졌기 때문이에요! 태양을 제어하고 싶어도 이제 접근할 방법이 없습니다.

### Step 4: 디버깅 — 변수명 충돌 해결 ✅

핵심은 **각 객체에 고유한 변수명**을 부여하는 것입니다.

```python
GlowScript 3.2 VPython

# ✅ 수정 코드: 변수명을 구분!
sun = sphere(pos=vector(0,0,0), radius=2, color=color.yellow, emissive=True)  # sun으로 변경
light = local_light(pos=vector(0,0,0), color=color.yellow)

planet = sphere(pos=vector(5,0,0), radius=0.5, color=color.cyan,
                make_trail=True, trail_color=color.white)  # planet으로 변경, 궤적 추가
v = vector(0,0,3)  # 행성의 속도
dt = 0.01

while True:
    rate(100)
    r = planet.pos - sun.pos  # sun 기준 상대 위치 (확장성 UP)
    direction = -norm(r)
    force = 50 / mag(r)**2
    a = force * direction
    v = v + a * dt
    planet.pos = planet.pos + v * dt
```

**실행 결과**: 빛나는 태양 주위를 파란 행성이 하얀 궤적을 그리며 공전합니다! 🌍☀️

### Step 5: 기능 추가 — 팀원 C의 코드 통합 (두 번째 행성)

```python
GlowScript 3.2 VPython

# ✅ 최종 통합: 태양 + 행성1 + 행성2
sun = sphere(pos=vector(0,0,0), radius=2, color=color.yellow, emissive=True)
light = local_light(pos=vector(0,0,0), color=color.yellow)

# 행성 1 (파란색, 가까운 궤도)
planet1 = sphere(pos=vector(5,0,0), radius=0.5, color=color.cyan,
                 make_trail=True, trail_color=color.white)
v1 = vector(0,0,3)

# 행성 2 (빨간색, 먼 궤도) — 팀원 C가 추가
planet2 = sphere(pos=vector(8,0,0), radius=0.7, color=color.red,
                 make_trail=True, trail_color=color.orange)
v2 = vector(0,0,2)  # 더 먼 궤도이므로 속도를 낮게

dt = 0.01

while True:
    rate(100)
    # 행성 1 업데이트
    r1 = planet1.pos - sun.pos
    a1 = -norm(r1) * 50 / mag(r1)**2
    v1 = v1 + a1 * dt
    planet1.pos = planet1.pos + v1 * dt
    
    # 행성 2 업데이트
    r2 = planet2.pos - sun.pos
    a2 = -norm(r2) * 50 / mag(r2)**2
    v2 = v2 + a2 * dt
    planet2.pos = planet2.pos + v2 * dt
```

**실행 결과**: 태양 주위를 두 행성이 서로 다른 궤도와 속도로 공전합니다! 각각 하얀색과 주황색 궤적이 아름답게 그려집니다.

> 💡 **AI 활용 팁**: "행성 3개를 리스트(list)로 관리해서 코드 중복을 줄여줘"라고 AI에게 요청하면, `for`문으로 깔끔하게 리팩토링된 코드를 받을 수 있어요!

---

## 📝 전체 코드

```python
GlowScript 3.2 VPython

# === 프로젝트: 태양계 시뮬레이션 (통합 버전) ===

# 1. 태양 생성
sun = sphere(pos=vector(0,0,0), radius=2, color=color.yellow, emissive=True)
light = local_light(pos=vector(0,0,0), color=color.yellow)

# 2. 행성 1 — 파란색, 가까운 궤도
planet1 = sphere(pos=vector(5,0,0), radius=0.5, color=color.cyan,
                 make_trail=True, trail_color=color.white)
v1 = vector(0,0,3)

# 3. 행성 2 — 빨간색, 먼 궤도
planet2 = sphere(pos=vector(8,0,0), radius=0.7, color=color.red,
                 make_trail=True, trail_color=color.orange)
v2 = vector(0,0,2)

dt = 0.01

# 4. 시뮬레이션 루프
while True:
    rate(100)
    
    # 행성 1 물리 계산
    r1 = planet1.pos - sun.pos
    a1 = -norm(r1) * 50 / mag(r1)**2
    v1 = v1 + a1 * dt
    planet1.pos = planet1.pos + v1 * dt
    
    # 행성 2 물리 계산
    r2 = planet2.pos - sun.pos
    a2 = -norm(r2) * 50 / mag(r2)**2
    v2 = v2 + a2 * dt
    planet2.pos = planet2.pos + v2 * dt
```

---

## ⚠️ 주의할 점

**1. 변수명 충돌은 통합의 최대 적!** 🚨

코드를 합치기 전에 각 팀원의 코드에서 사용한 변수명을 모아 확인하세요. `ball`, `obj`, `v` 같은 흔한 이름이 겹치기 쉽습니다. 규칙을 정하세요 — 예: `planet1_v`, `planet2_v` 또는 `v1`, `v2`.

**2. `GlowScript 3.2 VPython`은 파일 맨 위에 딱 한 번만!**

팀원 코드를 복사·붙여넣기할 때, 이 선언이 여러 번 들어가면 오류가 납니다. 합칠 때 반드시 중복 선언을 삭제하세요.

---

## ✅ 점검하기

**1. 두 팀원이 모두 `ball`이라는 변수명으로 sphere를 만들었습니다. 코드를 합쳤을 때 어떤 문제가 생길까요?**

<details><summary>정답 확인</summary>
나중에 선언된 <code>ball</code>이 앞의 것을 덮어씌워서, 첫 번째 객체를 더 이상 제어할 수 없게 됩니다. 해결법: 각 객체에 <code>sun</code>, <code>planet</code> 등 고유한 이름을 부여합니다.
</details>

**2. 코드를 합쳤더니 `NameError: 'planet1' is not defined`라는 에러가 떴습니다. 디버깅 순서를 3단계로 말해보세요.**

<details><summary>정답 확인</summary>
① 에러 메시지 읽기 — <code>planet1</code>이 정의되지 않았다는 뜻<br>
② 코드에서 <code>planet1</code>을 생성하는 줄이 있는지 확인 — 오타(<code>plannet1</code> 등)가 없는지 체크<br>
③ 생성하는 줄이 사용하는 줄보다 위에 있는지 순서 확인 — 순서가 뒤바뀌면 에러 발생
</details>

**3. AI에게 "행성의 공전 속도를 2배로 만들어줘"라고 요청하려면 어떤 정보를 함께 알려줘야 할까요?**

<details><summary>정답 확인</summary>
현재 코드에서 속도를 담당하는 변수가 무엇인지(<code>v1 = vector(0,0,3)</code>), 어떤 행성을 바꿀 것인지(<code>planet1</code>), 그리고 현재 속도값을 알려줘야 AI가 정확하게 수정할 수 있습니다.
</details>

---

## 🔗 다음 장 미리보기

다음 **12차시(최종 발표와 회고)**에서는 완성된 프로젝트를 팀별로 **발표**합니다. 시연 순서를 정하고, "왜 이렇게 만들었는지" 설계 의도를 설명하는 방법을 연습합니다. 그리고 4주간의 여정을 돌아보며 **내가 성장한 점**을 정리해봅니다. 마지막 시간인 만큼, 자신감을 갖고 준비해보세요! 🎤✨

---

## 🏆 작은 도전 과제 (Mini Challenge)

> **"달을 추가하라!"** 🌙
>
> 위 전체 코드에서 `planet1` 주위를 도는 **달(moon)**을 하나 추가해보세요.
>
> 힌트: 달의 중력 중심은 `sun.pos`가 아니라 `planet1.pos`입니다!
>
> AI에게 이렇게 요청해보세요: *"planet1 주위를 공전하는 작은 회색 달을 추가해줘. 궤도 반지름은 1, 속도는 적절히 설정해줘."*
>
> 통합할 때 변수명을 `moon`으로 지정하는 것, 잊지 마세요! 😉