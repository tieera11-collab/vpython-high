# 내가 조종한다! — 키보드 제어와 속도 벡터 심화

## 🎯 이 장에서 배우는 것

- [ ] 키보드 입력(`keysdown()`)을 감지하여 3D 공의 이동 방향을 실시간으로 제어할 수 있다
- [ ] 키보드 제어 + 경계 감지를 결합한 인터랙티브 시뮬레이션을 완성할 수 있다

---

## 📚 핵심 개념

### 개념 1: 키보드 이벤트 감지 (`keysdown()`)

**비유로 시작** 🎮

> "게임 컨트롤러를 생각해보세요. 버튼을 **누르고 있는 동안** 캐릭터가 움직이고, **떼면** 멈추죠. `keysdown()`은 바로 '지금 이 순간 눌려 있는 키 목록'을 알려주는 함수예요."

**정확한 정의**

`keysdown()`은 GlowScript에서 **현재 눌려 있는 키들의 리스트**를 반환하는 함수입니다. `while True` 루프 안에서 매 프레임마다 호출하면, 키를 누르고 있는 동안 지속적으로 반응하는 제어가 가능합니다.

**예시로 확인**

- 아무 키도 안 누르면 → `keysdown()`은 빈 리스트 `[]` 반환
- 오른쪽 화살표를 누르고 있으면 → `['right']`이 포함된 리스트 반환
- 오른쪽 + 위쪽 동시에 누르면 → `['right', 'up']` 반환


### 개념 2: 키 입력으로 속도 벡터 방향 전환

**비유로 시작** 🧭

> "자동차 핸들을 꺾으면 진행 방향이 바뀌듯, 키보드 입력은 **속도 벡터의 방향**을 바꾸는 역할을 합니다. 오른쪽 키를 누르면 속도의 x 성분이 +가 되고, 왼쪽 키를 누르면 -가 되는 거죠."

**정확한 정의**

속도 벡터 `vel = vector(vx, vy, 0)`에서 키 입력에 따라 성분을 변경합니다.

- `'right'` → vx를 +값으로
- `'left'` → vx를 -값으로
- `'up'` → vy를 +값으로
- `'down'` → vy를 -값으로
- 해당 키를 안 누르면 → 그 성분을 0으로

> ⚡ **좌표계 주의!** GlowScript 기본 화면에서 화살표 키 위/아래는 **y축**(상하)에 대응합니다. 3D 바닥 위를 걸어다니는 시뮬레이션이라면 z축을 써야 하지만, 이번 실습은 **정면에서 보는 x-y 평면** 이동입니다.

---

## 🔨 따라하기

### Step 1: 무대와 공 만들기

먼저 공이 움직일 공간과 경계 벽을 만듭니다.

```python
GlowScript 3.2 VPython

# 장면 설정
scene.range = 10

# 바닥과 벽 (경계 시각화)
boundary = 8  # 경계 범위: -8 ~ +8

# 상하좌우 벽 그리기
wall_bottom = box(pos=vector(0, -boundary, 0), size=vector(boundary*2, 0.3, 0.5), color=color.white)
wall_top    = box(pos=vector(0,  boundary, 0), size=vector(boundary*2, 0.3, 0.5), color=color.white)
wall_left   = box(pos=vector(-boundary, 0, 0), size=vector(0.3, boundary*2, 0.5), color=color.white)
wall_right  = box(pos=vector( boundary, 0, 0), size=vector(0.3, boundary*2, 0.5), color=color.white)

# 조종할 공
ball = sphere(pos=vector(0, 0, 0), radius=0.5, color=color.cyan, make_trail=True)
```

**실행 결과**: 화면 중앙에 하늘색 공이 있고, 흰색 벽 4개가 사각형 경계를 만듭니다.


### Step 2: 키보드 입력으로 속도 결정하기

```python
speed = 5  # 이동 속력
dt = 0.02  # 시간 간격

while True:
    rate(50)  # 초당 50프레임
    
    keys = keysdown()  # 현재 눌린 키 목록
    
    # 속도 벡터를 매 프레임 새로 결정
    vel = vector(0, 0, 0)
    
    if 'right' in keys:
        vel.x = speed       # 오른쪽: x 양의 방향
    if 'left' in keys:
        vel.x = -speed      # 왼쪽: x 음의 방향
    if 'up' in keys:
        vel.y = speed       # 위: y 양의 방향
    if 'down' in keys:
        vel.y = -speed      # 아래: y 음의 방향
    
    ball.pos = ball.pos + vel * dt  # 위치 업데이트
```

**실행 결과**: 화살표 키를 누르면 공이 해당 방향으로 이동합니다. 대각선 이동도 가능합니다! (두 키 동시 입력)

> 💡 **왜 `if`를 `elif` 대신 쓸까요?** `elif`를 쓰면 하나의 키만 인식됩니다. `if`를 각각 쓰면 **오른쪽+위** 같은 대각선 이동이 가능해져요!


### Step 3: 경계 밖으로 못 나가게 막기

5차시에서 배운 경계 감지를 여기에 결합합니다.

```python
    # 경계 감지 — 벽 바깥으로 나가지 못하게 위치 제한
    limit = boundary - ball.radius
    
    if ball.pos.x > limit:
        ball.pos.x = limit
    if ball.pos.x < -limit:
        ball.pos.x = -limit
    if ball.pos.y > limit:
        ball.pos.y = limit
    if ball.pos.y < -limit:
        ball.pos.y = -limit
```

**실행 결과**: 공이 벽에 닿으면 더 이상 앞으로 가지 않고 멈춥니다. 벽을 뚫고 나갈 수 없어요!


### Step 4: 시각 피드백 추가 (이동 중 색 변화)

```python
    # 움직이면 노란색, 멈추면 하늘색
    if vel.mag > 0:          # vel.mag = 속도 벡터의 크기
        ball.color = color.yellow
    else:
        ball.color = color.cyan
```

**실행 결과**: 키를 누르는 동안 공이 노란색으로 변하고, 키를 떼면 다시 하늘색으로 돌아옵니다.

---

## 📝 전체 코드

```python
GlowScript 3.2 VPython

# === 장면 설정 ===
scene.range = 10
scene.title = "🎮 키보드로 공을 조종하세요! (화살표 키)"

boundary = 8

# 경계 벽
wall_bottom = box(pos=vector(0, -boundary, 0), size=vector(boundary*2, 0.3, 0.5), color=color.white)
wall_top    = box(pos=vector(0,  boundary, 0), size=vector(boundary*2, 0.3, 0.5), color=color.white)
wall_left   = box(pos=vector(-boundary, 0, 0), size=vector(0.3, boundary*2, 0.5), color=color.white)
wall_right  = box(pos=vector( boundary, 0, 0), size=vector(0.3, boundary*2, 0.5), color=color.white)

# 조종할 공
ball = sphere(pos=vector(0, 0, 0), radius=0.5, color=color.cyan, make_trail=True)
ball.trail_color = color.gray(0.5)

speed = 5   # 이동 속력
dt = 0.02   # 시간 간격

# === 메인 루프 ===
while True:
    rate(50)
    
    keys = keysdown()             # 현재 눌린 키 목록 가져오기
    vel = vector(0, 0, 0)        # 매 프레임 속도 초기화
    
    # 키 입력 → 속도 벡터 결정
    if 'right' in keys:
        vel.x = speed
    if 'left' in keys:
        vel.x = -speed
    if 'up' in keys:
        vel.y = speed
    if 'down' in keys:
        vel.y = -speed
    
    # 위치 업데이트
    ball.pos = ball.pos + vel * dt
    
    # 경계 감지 — 벽 밖으로 나가지 못하게
    limit = boundary - ball.radius
    if ball.pos.x > limit:
        ball.pos.x = limit
    if ball.pos.x < -limit:
        ball.pos.x = -limit
    if ball.pos.y > limit:
        ball.pos.y = limit
    if ball.pos.y < -limit:
        ball.pos.y = -limit
    
    # 이동 중 색 변화
    if vel.mag > 0:
        ball.color = color.yellow
    else:
        ball.color = color.cyan
```

---

## ⚠️ 주의할 점

**1. x-y 평면 vs x-z 평면 혼동 주의!** 🔍

AI에게 "공을 화살표 키로 움직여줘"라고 요청하면, `up` 키를 `vel.z = -speed`로 설정하는 코드를 줄 때가 있습니다. 이건 **바닥 위를 걷는 시점**(x-z 평면)일 때 맞는 코드예요. 우리 실습처럼 **정면에서 보는 화면**이면 `vel.y = speed`가 맞습니다. AI 코드를 받으면 **어떤 축을 바꾸는지** 꼭 확인하세요!

**2. `keysdown()` vs `scene.bind('keydown', ...)`**

`keysdown()`은 **지금 눌려 있는 키**를 체크하는 방식이고, `scene.bind`는 **키를 누르는 순간** 한 번 반응하는 방식입니다. 게임처럼 누르고 있는 동안 계속 이동하려면 `keysdown()`이 적합합니다.

---

## 🤖 AI에게 물어보기 (Vibe Coding)

코드의 동작 원리를 이해했다면, AI에게 수정을 요청해보세요!

- "공의 이동 속도를 2배로 빠르게 하려면?" → `speed = 10`으로 바꿔달라고 요청
- "WASD 키로도 조종할 수 있게 해줘" → `'w'`, `'a'`, `'s'`, `'d'` 조건 추가
- "경계에 닿으면 공이 빨간색으로 변하게 해줘" → 경계 감지 부분에 색상 변경 코드 추가

---

## ✅ 점검하기

**1. `keysdown()`이 반환하는 것은 무엇인가요?**
<details><summary>정답 확인</summary>현재 눌려 있는 키들의 **리스트**(list)를 반환합니다. 예: 오른쪽 화살표를 누르고 있으면 <code>['right']</code></details>

**2. 대각선 이동을 가능하게 하려면 `if`와 `elif` 중 무엇을 써야 하고, 왜 그런가요?**
<details><summary>정답 확인</summary><code>if</code>를 각각 써야 합니다. <code>elif</code>는 하나의 조건만 실행하므로 x와 y를 동시에 변경할 수 없어 대각선 이동이 불가능합니다.</details>

**3. `ball.pos.x = limit` 코드의 역할은 무엇인가요?**
<details><summary>정답 확인</summary>공이 경계를 넘어갔을 때, 위치를 경계 안쪽으로 강제로 되돌려서 벽 밖으로 나가지 못하게 합니다.</details>

---

## 🔗 다음 장 미리보기

2주차 동안 배운 **반복문, 조건문, 경계 감지, 키보드 제어** — 이 네 가지가 합쳐지면 무엇을 만들 수 있을까요? 바로 **🐍 스네이크 게임**입니다! 다음 장부터 시작되는 3주차에서는 이 모든 것을 조합해 실제 플레이 가능한 게임을 만들어 봅니다.

---

## 🏆 Mini Challenge

**"아이템 먹기 게임"을 만들어 보세요!**

경계 안에 작은 빨간 공(`sphere(radius=0.3, color=color.red)`)을 랜덤 위치에 하나 배치하고, 내 공이 아이템에 충분히 가까워지면(`mag(ball.pos - item.pos) < ...`) 아이템이 새로운 랜덤 위치로 이동하게 만들어 보세요. AI에게 *"랜덤 위치에 아이템을 생성하고, 공이 닿으면 아이템 위치를 바꾸는 코드를 추가해줘"*라고 요청해보는 것도 좋은 방법입니다! 🎯