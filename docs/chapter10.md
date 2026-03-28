# 프로젝트 설계 — 팀 기획과 설계 수준 프롬프트

## 🎯 이 장에서 배우는 것

- [ ] 기존 프로젝트에 기능을 추가하는 **고도화 기획서**를 작성할 수 있다
- [ ] AI에게 복합 시스템 설계를 요청하는 **설계 수준 프롬프트**를 작성할 수 있다
- [ ] AI의 설계 응답을 **비판적으로 검증**하고 구현 가능성을 판단할 수 있다

---

## 📚 핵심 개념

### 개념 1: 고도화 기획서

1. **비유로 시작**: 고도화 기획서는 마치 **리모델링 설계도**와 같아요. 이미 지어진 집(기존 프로젝트)에 방을 추가하고, 벽지를 바꾸고, 스마트홈 시스템을 넣는 계획을 문서로 정리하는 거예요. 무작정 벽을 부수면 안 되니까요! 🏠

2. **정확한 정의**: 고도화 기획서란, 기존 프로젝트의 현재 상태를 파악하고 **추가할 기능**, **개선할 부분**, **역할 분담**을 구체적으로 정리한 문서입니다.

3. **예시로 확인**: 9차시에서 만든 충돌 시뮬레이션을 떠올려보세요. 현재는 공이 부딪히면 튕기기만 합니다. 여기에 이런 기능을 추가할 수 있어요:
   - **점수 시스템**: 충돌할 때마다 점수 증가
   - **난이도 증가**: 시간이 지날수록 공의 속도가 빨라짐
   - **시각 효과**: 충돌 시 공 색상이 변함

### 개념 2: 설계 수준 프롬프트

1. **비유로 시작**: 지금까지의 프롬프트가 "이 부품 하나 만들어줘"였다면, 설계 수준 프롬프트는 **"이 건물 전체 설계도를 그려줘"** 와 같아요. 건축가에게 의뢰할 때 "예쁜 집 지어줘"라고만 하면 안 되죠? 층수, 방 개수, 예산, 스타일을 구체적으로 알려줘야 합니다. 🏗️

2. **정확한 정의**: 설계 수준 프롬프트란, 프로젝트의 **전체 구조**(어떤 기능들이 있고, 서로 어떻게 연결되며, 어떤 순서로 실행되는지)를 AI에게 요청하는 프롬프트입니다.

3. **나쁜 프롬프트 vs 설계 수준 프롬프트**:

   - ❌ 나쁜 예: *"재미있는 게임 만들어줘"*
   - ✅ 설계 수준: *"GlowScript VPython으로 3D 충돌 게임을 설계해줘. 필요한 기능: (1) 키보드로 플레이어 공을 조작, (2) 장애물과 충돌 판정, (3) 충돌 시 점수 증가, (4) 30초마다 장애물 속도 20% 증가. 게임 루프의 전체 구조를 함수 단위로 나눠서 설명해줘."*

```mermaid
flowchart LR
    A["❌ 단순 프롬프트<br/>한 줄 요청"] --> B["코드 한 덩어리<br/>구조 파악 어려움"]
    C["✅ 설계 수준 프롬프트<br/>기능·조건·구조 명시"] --> D["함수별 설계도<br/>역할 분담 가능"]
```

---

## 🔨 따라하기

> 지금부터 팀 프로젝트 고도화를 위한 **기획 → 프롬프트 작성 → 검증** 과정을 실습합니다.

### Step 1: 고도화 대상 선정하기

이전 차시에서 만든 프로젝트 중 하나를 골라 고도화 대상으로 선정하세요.

**기획서 템플릿** (노트에 정리하세요):

- **프로젝트명**: (예: 3D 충돌 볼 게임)
- **현재 상태**: (예: 공 2개가 벽에서 튕기며 충돌 판정됨)
- **추가 기능 1**: (예: 점수 시스템 — 충돌 시 +10점)
- **추가 기능 2**: (예: 난이도 증가 — 15초마다 속도 1.5배)
- **추가 기능 3**: (예: 시각 효과 — 충돌 시 색상 변화)

### Step 2: 설계 수준 프롬프트 작성하기

기획서를 바탕으로 AI에게 보낼 프롬프트를 작성합니다. 아래 예시를 참고하세요:

```
[프롬프트 예시]

GlowScript VPython으로 3D 충돌 게임을 설계해줘.

현재 코드 상태:
- 박스 안에서 공 2개가 움직이며 벽에서 반사됨
- 공끼리 충돌하면 속도가 반전됨

추가할 기능:
1. 화면 상단에 점수 표시 (충돌 1회당 +10점)
2. 15초마다 모든 공의 속도를 1.5배로 증가 (난이도 시스템)
3. 충돌 순간 공의 색상을 빨간색으로 0.5초간 변경

요청:
- 게임 루프의 전체 구조를 설명해줘
- 각 기능을 어떤 순서로 구현하면 좋을지 알려줘
- GlowScript에서 실행 가능한 코드로 작성해줘
```

### Step 3: AI 응답 분석 — 코드 구조 이해하기

위 프롬프트로 AI가 생성할 수 있는 코드의 핵심 구조를 살펴봅시다:

**코드**:
```python
GlowScript 3.2 VPython

# === 게임 설정 ===
scene.title = "3D 충돌 볼 게임"
boundary = 5            # 경기장 크기
score = 0               # 점수 변수
level_time = 15         # 난이도 증가 간격(초)
speed_multiplier = 1.0  # 현재 속도 배율

# 점수 표시 라벨
score_label = label(pos=vector(0, boundary+1, 0),
                    text="점수: 0", height=16,
                    color=color.white)

# 난이도 표시 라벨
level_label = label(pos=vector(0, boundary+2, 0),
                    text="속도 배율: 1.0x", height=12,
                    color=color.yellow)

# 경기장 바닥 (시각 참고용)
box(pos=vector(0,-boundary,0), size=vector(boundary*2, 0.1, boundary*2),
    color=color.green, opacity=0.3)

# === 공 생성 ===
balls = []
ball_velocities = []
ball_original_colors = []

ball_colors = [color.cyan, color.magenta, color.orange]
for i in range(3):
    b = sphere(pos=vector(i*2 - 2, 0, 0), radius=0.4,
               color=ball_colors[i], make_trail=True,
               trail_type="curve", retain=30)
    v = vector(2*(i+1), 3-i, 1+i)  # 각각 다른 초기 속도
    balls.append(b)
    ball_velocities.append(v)
    ball_original_colors.append(ball_colors[i])

# === 충돌 판정 함수 ===
def check_collision(b1, b2):
    dist = mag(b1.pos - b2.pos)         # 두 공 사이 거리
    return dist <= (b1.radius + b2.radius)  # 반지름 합보다 작으면 충돌

# === 벽 반사 함수 ===
def wall_bounce(ball, vel):
    for axis in ['x', 'y', 'z']:
        pos_val = getattr(ball.pos, axis)
        if abs(pos_val) >= boundary - ball.radius:
            setattr(vel, axis, -getattr(vel, axis))
    return vel

# === 게임 루프 ===
dt = 0.01
t = 0                    # 경과 시간
last_level_up = 0        # 마지막 난이도 증가 시각
flash_timers = [0, 0, 0] # 색상 복구 타이머

while True:
    rate(100)
    t += dt

    # 1) 난이도 증가 체크
    if t - last_level_up >= level_time:
        speed_multiplier *= 1.5
        last_level_up = t
        for v in ball_velocities:
            v.x *= 1.5
            v.y *= 1.5
            v.z *= 1.5
        level_label.text = "속도 배율: " + str(round(speed_multiplier,1)) + "x"

    # 2) 공 이동 & 벽 반사
    for i in range(len(balls)):
        ball_velocities[i] = wall_bounce(balls[i], ball_velocities[i])
        balls[i].pos += ball_velocities[i] * dt

    # 3) 충돌 판정 & 점수 & 색상 변화
    for i in range(len(balls)):
        for j in range(i+1, len(balls)):
            if check_collision(balls[i], balls[j]):
                # 속도 교환 (단순 모델)
                ball_velocities[i], ball_velocities[j] = ball_velocities[j], ball_velocities[i]
                # 점수 증가
                score += 10
                score_label.text = "점수: " + str(score)
                # 충돌 공 빨간색으로 변경
                balls[i].color = color.red
                balls[j].color = color.red
                flash_timers[i] = t
                flash_timers[j] = t

    # 4) 색상 복구 (0.5초 후)
    for i in range(len(balls)):
        if flash_timers[i] > 0 and t - flash_timers[i] > 0.5:
            balls[i].color = ball_original_colors[i]
            flash_timers[i] = 0
```

**실행 결과**:
```
3D 공간에서 3개의 공(시안, 마젠타, 주황)이 날아다닙니다.
상단에 "점수: 0"과 "속도 배율: 1.0x"가 표시됩니다.
공끼리 부딪히면 빨간색으로 반짝이며 점수가 10씩 증가합니다.
15초가 지나면 모든 공의 속도가 1.5배로 빨라집니다!
```

### Step 4: 비판적 검증 — 구현 가능성 판단하기

AI가 만들어준 설계를 그대로 쓰면 안 됩니다! 🧐 다음 체크리스트로 검증하세요:

- **기능 체크**: 요청한 3가지 기능(점수, 난이도, 색상)이 모두 포함되었는가?
- **실행 가능성**: GlowScript에서 바로 실행되는가? (`import` 구문이 잘못 들어간 건 아닌가?)
- **난이도 적절성**: 현재 팀의 실력으로 이해하고 수정할 수 있는 수준인가?
- **시간 제약**: 남은 시간(2차시) 안에 완성할 수 있는 규모인가?

> 💡 **Vibe Coding 팁**: 코드가 너무 복잡하다면 AI에게 이렇게 요청해보세요 — *"이 코드에서 난이도 시스템을 빼고, 점수와 색상 변화만 남긴 간단한 버전으로 줄여줘"*

### Step 5: 팀 역할 분담 계획 세우기

팀원 3명이라면 이렇게 역할을 나눌 수 있어요:

```mermaid
flowchart TD
    A["🎨 프롬프트 설계자"] --> D["기능 기획 & AI 프롬프트 작성"]
    B["🔧 코드 통합자"] --> E["AI 응답 코드를 합치고 수정"]
    C["🔍 테스터"] --> F["실행 테스트 & 버그 발견 & 개선 제안"]
    D --> G["완성된 프로젝트 🎮"]
    E --> G
    F --> G
```

---

## 📝 전체 코드

```python
GlowScript 3.2 VPython

# === 3D 충돌 볼 게임 (고도화 버전) ===
# 기능: 점수 시스템 + 난이도 증가 + 충돌 시각 효과

scene.title = "3D 충돌 볼 게임"
boundary = 5
score = 0
level_time = 15
speed_multiplier = 1.0

score_label = label(pos=vector(0, boundary+1, 0),
                    text="점수: 0", height=16, color=color.white)
level_label = label(pos=vector(0, boundary+2, 0),
                    text="속도 배율: 1.0x", height=12, color=color.yellow)

box(pos=vector(0,-boundary,0), size=vector(boundary*2, 0.1, boundary*2),
    color=color.green, opacity=0.3)

balls = []
ball_velocities = []
ball_original_colors = []
ball_colors = [color.cyan, color.magenta, color.orange]

for i in range(3):
    b = sphere(pos=vector(i*2-2, 0, 0), radius=0.4,
               color=ball_colors[i], make_trail=True,
               trail_type="curve", retain=30)
    v = vector(2*(i+1), 3-i, 1+i)
    balls.append(b)
    ball_velocities.append(v)
    ball_original_colors.append(ball_colors[i])

def check_collision(b1, b2):
    return mag(b1.pos - b2.pos) <= (b1.radius + b2.radius)

def wall_bounce(ball, vel):
    for axis in ['x', 'y', 'z']:
        if abs(getattr(ball.pos, axis)) >= boundary - ball.radius:
            setattr(vel, axis, -getattr(vel, axis))
    return vel

dt = 0.01
t = 0
last_level_up = 0
flash_timers = [0, 0, 0]

while True:
    rate(100)
    t += dt

    if t - last_level_up >= level_time:
        speed_multiplier *= 1.5
        last_level_up = t
        for v in ball_velocities:
            v.x *= 1.5
            v.y *= 1.5
            v.z *= 1.5
        level_label.text = "속도 배율: " + str(round(speed_multiplier,1)) + "x"

    for i in range(len(balls)):
        ball_velocities[i] = wall_bounce(balls[i], ball_velocities[i])
        balls[i].pos += ball_velocities[i] * dt

    for i in range(len(balls)):
        for j in range(i+1, len(balls)):
            if check_collision(balls[i], balls[j]):
                ball_velocities[i], ball_velocities[j] = ball_velocities[j], ball_velocities[i]
                score += 10
                score_label.text = "점수: " + str(score)
                balls[i].color = color.red
                balls[j].color = color.red
                flash_timers[i] = t
                flash_timers[j] = t

    for i in range(len(balls)):
        if flash_timers[i] > 0 and t - flash_timers[i] > 0.5:
            balls[i].color = ball_original_colors[i]
            flash_timers[i] = 0
```

---

## ⚠️ 주의할 점

1. **AI 설계를 맹신하지 마세요!** AI가 제안한 구조가 항상 최적은 아닙니다. 특히 GlowScript에서 지원하지 않는 Python 문법(`import time`, `class` 등)을 AI가 섞어 넣는 경우가 많으니, 반드시 실행해서 확인하세요.

2. **한 번에 모든 기능을 넣지 마세요!** 기능 하나를 추가하고 → 실행해서 확인하고 → 다음 기능을 추가하는 **점진적 방식**이 안전합니다. 3가지를 한꺼번에 넣으면 에러가 발생했을 때 원인을 찾기 어렵습니다.

---

## ✅ 점검하기

**1. 설계 수준 프롬프트와 단순 프롬프트의 가장 큰 차이는 무엇인가요?**
<details><summary>정답 확인</summary>
단순 프롬프트는 "게임 만들어줘"처럼 막연한 요청이지만, 설계 수준 프롬프트는 **현재 상태, 추가할 기능 목록, 기술적 조건(GlowScript 환경), 원하는 출력 형태(함수 단위 설계)** 를 구체적으로 명시합니다.
</details>

**2. AI가 제안한 코드에 `import random`이 포함되어 있습니다. GlowScript에서 이 코드는 어떻게 되나요?**
<details><summary>정답 확인</summary>
GlowScript에서는 `import random`을 사용할 수 없어 **에러가 발생**합니다. 대신 GlowScript에 내장된 `random()` 함수를 직접 사용해야 합니다. AI에게 *"import 없이 GlowScript 내장 함수만 사용해줘"* 라고 추가 요청하면 됩니다.
</details>

**3. 팀 프로젝트에서 코드 통합자의 핵심 역할은 무엇인가요?**
<details><summary>정답 확인</summary>
프롬프트 설계자가 AI에게 받은 코드 조각들을 **하나의 프로그램으로 합치고**, 변수명 충돌이나 함수 순서 등을 조정하여 **전체 코드가 에러 없이 실행되도록** 만드는 역할입니다.
</details>

---

## 🔗 다음 장 미리보기

다음 11차시에서는 오늘 작성한 기획서를 바탕으로 **실제 코드를 구현하고 고도화**합니다. 팀원별로 분담한 기능을 각자 AI와 함께 개발하고, 하나로 합쳐서 동작하는 프로젝트를 완성해볼 거예요! 🚀

---

## 🎯 Mini Challenge

오늘 작성한 프롬프트를 **한 단계 더 구체적으로** 업그레이드해보세요!

> 예시: 기존 프롬프트에 이런 조건을 추가해봅시다 — *"공이 10번 충돌하면 'GAME OVER' 메시지를 표시하고 게임을 멈추는 종료 조건도 추가해줘. while 루프를 break하는 방식으로 구현해줘."*

이렇게 **종료 조건**까지 포함하면 진짜 게임다운 게임이 됩니다. AI에게 보내고 어떤 응답이 오는지 확인해보세요! 🎮