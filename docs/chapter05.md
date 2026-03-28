# 벽에서 튕겨라! — 조건문과 충돌 시뮬레이션

## 🎯 이 장에서 배우는 것

- [ ] if 조건문으로 벽 경계를 감지하고, 공이 벽에서 튕기도록 만들 수 있다
- [ ] 속도 벡터의 성분을 반전시키는 것이 왜 "반사"가 되는지 설명할 수 있다
- [ ] 상·하·좌·우 4면 벽에 대한 경계 조건을 체계적으로 작성할 수 있다

---

## 📚 핵심 개념

### 개념 1: 경계 감지 — "벽에 닿았는지 어떻게 알까?"

**비유로 시작**: 축구장에서 공이 사이드라인을 넘으면 아웃이죠? 심판은 "공의 위치가 라인 바깥인가?"를 판단합니다. 컴퓨터도 똑같이, 공의 좌표가 벽 위치를 넘었는지 **숫자로 비교**합니다.

**정확한 정의**: 경계 감지란 객체의 현재 위치를 벽의 좌표와 비교하여, 벽을 넘어갔는지 판단하는 `if` 조건문입니다.

**예시로 확인**: 오른쪽 벽이 x = 5 위치에 있고, 공의 x 좌표가 5.1이 되었다면?

```python
if ball.pos.x > 5:    # 공이 오른쪽 벽을 넘었다!
    # 반사 처리를 해야 한다
```

### 개념 2: 속도 반전 — "방향만 바꾸면 튕긴다!"

**비유로 시작**: 탁구공이 벽에 부딪히면 **오던 방향의 반대로** 튕겨나갑니다. 오른쪽으로 가다가 벽에 부딪히면? 왼쪽으로 돌아오죠. 이것은 속도의 **부호를 뒤집는 것**과 같습니다.

**정확한 정의**: 벽에 수직인 방향의 속도 성분에 -1을 곱하면 반사가 구현됩니다. 오른쪽/왼쪽 벽은 x 성분을, 위/아래 벽은 y 성분을 반전시킵니다.

**예시로 확인**:

```mermaid
graph LR
    A["속도 = vector(3, 2, 0)<br/>→ 오른쪽 위로 이동 중"] -->|오른쪽 벽 충돌!| B["속도 = vector(-3, 2, 0)<br/>→ 왼쪽 위로 반사됨"]
    style A fill:#4CAF50,color:#fff
    style B fill:#FF5722,color:#fff
```

x 성분만 **부호가 반전**되고, y 성분은 그대로입니다. 이것이 물리에서 말하는 **입사각 = 반사각** 원리입니다! 🏓

---

## 🔨 따라하기

### Step 1: 상자와 공 만들기

먼저 공이 튕길 공간(상자)과 공을 만듭니다. GlowScript에서 아래 코드를 실행해보세요.

```python
GlowScript 3.2 VPython

# 🏠 공이 튕길 상자 (바닥과 4면 벽)
box_size = 10  # 상자 한 변의 절반 길이

# 바닥
box(pos=vector(0, -box_size, 0), size=vector(2*box_size, 0.2, 2*box_size),
    color=color.white, opacity=0.3)
# 왼쪽 벽
box(pos=vector(-box_size, 0, 0), size=vector(0.2, 2*box_size, 2*box_size),
    color=color.cyan, opacity=0.2)
# 오른쪽 벽
box(pos=vector(box_size, 0, 0), size=vector(0.2, 2*box_size, 2*box_size),
    color=color.cyan, opacity=0.2)
# 위쪽 벽
box(pos=vector(0, box_size, 0), size=vector(2*box_size, 0.2, 2*box_size),
    color=color.yellow, opacity=0.2)

# 🟠 공 생성
ball = sphere(pos=vector(0, 0, 0), radius=0.5, color=color.orange,
              make_trail=True)  # make_trail: 궤적을 남김
vel = vector(7, 5, 0)  # 초기 속도: 오른쪽 위 방향
```

**실행 결과**: 반투명한 벽 4개로 둘러싸인 공간 안에 주황색 공이 놓여 있습니다. 아직 공은 움직이지 않아요!

### Step 2: 공을 움직이기 (애니메이션 루프)

4장에서 배운 `while` 반복문으로 공에 속도를 적용합니다.

```python
dt = 0.01  # 시간 간격

while True:
    rate(100)  # 초당 100번 반복 (부드러운 애니메이션)
    ball.pos = ball.pos + vel * dt  # 위치 = 위치 + 속도 × 시간
```

**실행 결과**: 공이 오른쪽 위로 날아가더니... 벽을 뚫고 사라집니다! 😱 아직 벽 충돌 처리가 없기 때문이에요.

### Step 3: 오른쪽·왼쪽 벽 충돌 추가

`while` 루프 안에 `if` 조건문을 추가합니다.

```python
dt = 0.01

while True:
    rate(100)
    ball.pos = ball.pos + vel * dt

    # 🧱 오른쪽 벽 충돌: 공의 x좌표가 벽을 넘으면
    if ball.pos.x > box_size:
        vel.x = -vel.x  # x 속도 반전!

    # 🧱 왼쪽 벽 충돌
    if ball.pos.x < -box_size:
        vel.x = -vel.x  # x 속도 반전!
```

**실행 결과**: 공이 좌우 벽에서 튕깁니다! 하지만 위아래로는 아직 뚫고 나가네요.

### Step 4: 위쪽·아래쪽 벽 충돌 추가

같은 패턴으로 y 방향 조건도 추가합니다.

```python
    # 🧱 위쪽 벽 충돌
    if ball.pos.y > box_size:
        vel.y = -vel.y  # y 속도 반전!

    # 🧱 아래쪽 벽 충돌
    if ball.pos.y < -box_size:
        vel.y = -vel.y  # y 속도 반전!
```

**실행 결과**: 🎉 공이 상하좌우 모든 벽에서 완벽하게 튕기며, 궤적이 예쁜 지그재그 패턴을 그립니다!

### Step 5: 🐛 디버깅 도전 — 버그를 찾아라!

아래는 **AI가 생성했지만 버그가 있는 코드**입니다. 실행하면 공이 이상하게 움직여요. 어디가 잘못되었을까요?

```python
# ⚠️ 버그가 있는 코드! 찾아서 고쳐보세요
if ball.pos.x > box_size:
    vel.x = -vel.x
if ball.pos.x < box_size:     # 🤔 여기가 이상한데...
    vel.x = -vel.x
if ball.pos.y > box_size:
    vel.y = -vel.y
if ball.pos.y < -box_size:
    vel.y = -vel.x             # 🤔 여기도 수상해...
```

**힌트**: 두 가지 버그가 숨어 있습니다!
- **버그 1**: 왼쪽 벽 조건에서 부등호 앞 **마이너스(-)가 빠졌습니다** → `< -box_size`가 맞습니다
- **버그 2**: 아래쪽 벽에서 `vel.x`를 반전하고 있어요 → `vel.y`를 반전해야 합니다

> 💡 **Vibe Coding 팁**: AI에게 "이 충돌 코드에서 버그를 찾아줘"라고 요청해보세요. AI도 자기가 만든 코드의 버그를 찾을 수 있답니다!

---

## 📝 전체 코드

```python
GlowScript 3.2 VPython

# === 환경 설정 ===
box_size = 10

# 벽 생성 (반투명)
box(pos=vector(0, -box_size, 0), size=vector(2*box_size, 0.2, 2*box_size),
    color=color.white, opacity=0.3)
box(pos=vector(0, box_size, 0), size=vector(2*box_size, 0.2, 2*box_size),
    color=color.yellow, opacity=0.2)
box(pos=vector(-box_size, 0, 0), size=vector(0.2, 2*box_size, 2*box_size),
    color=color.cyan, opacity=0.2)
box(pos=vector(box_size, 0, 0), size=vector(0.2, 2*box_size, 2*box_size),
    color=color.cyan, opacity=0.2)

# === 공 생성 ===
ball = sphere(pos=vector(0, 0, 0), radius=0.5, color=color.orange,
              make_trail=True)
vel = vector(7, 5, 0)  # 초기 속도

# === 애니메이션 루프 ===
dt = 0.01

while True:
    rate(100)
    ball.pos = ball.pos + vel * dt  # 위치 업데이트

    # 좌우 벽 충돌 (x 성분 반전)
    if ball.pos.x > box_size:
        vel.x = -vel.x
    if ball.pos.x < -box_size:
        vel.x = -vel.x

    # 상하 벽 충돌 (y 성분 반전)
    if ball.pos.y > box_size:
        vel.y = -vel.y
    if ball.pos.y < -box_size:
        vel.y = -vel.y
```

---

## ⚠️ 주의할 점

- **반전할 성분을 헷갈리지 마세요!** 좌우 벽은 `vel.x`, 상하 벽은 `vel.y`를 반전합니다. 벽의 방향과 **수직인** 속도 성분을 바꾸는 거예요.
- **`box_size`와 조건의 부호를 확인하세요.** 왼쪽·아래쪽 벽은 **음수 좌표**에 있으므로 `< -box_size`로 비교해야 합니다.

---

## ✅ 점검하기

**1. 공이 오른쪽 벽에 부딪혔을 때, `vel = vector(7, 5, 0)`은 어떻게 변할까요?**

<details><summary>정답 확인</summary>

`vector(-7, 5, 0)`이 됩니다. x 성분만 부호가 반전되고, y 성분은 그대로 유지됩니다.

</details>

**2. 만약 4개의 if문에서 모두 `vel.x = -vel.x`라고 썼다면 어떤 현상이 일어날까요?**

<details><summary>정답 확인</summary>

상하 벽에 부딪혀도 x 방향이 바뀌므로, 공이 위아래 벽을 뚫고 나가거나 좌우로만 튕기는 이상한 움직임이 됩니다. 상하 벽에서는 반드시 `vel.y`를 반전해야 합니다.

</details>

**3. 공의 속도를 2배로 빠르게 하고 싶다면, AI에게 뭐라고 요청하면 될까요?**

<details><summary>정답 확인</summary>

"초기 속도 `vel`의 x, y 값을 각각 2배로 늘려줘" 또는 "vel = vector(14, 10, 0)으로 바꿔줘"라고 요청하면 됩니다.

</details>

---

## 🔗 다음 장 미리보기

다음 장에서는 **`for` 반복문**을 사용해서 공을 1개가 아닌 **여러 개** 만들고, 각각 다른 속도로 동시에 튕기는 시뮬레이션을 만듭니다. 리스트에 공들을 담아 관리하는 방법도 배울 거예요! 🎱🎱🎱

---

## 🚀 Mini Challenge

**도전 과제**: 앞뒤 벽(z 방향)도 추가해서 **6면 상자** 안에서 공이 튕기도록 만들어보세요!

- 앞벽: `ball.pos.z > box_size` → `vel.z = -vel.z`
- 뒷벽: `ball.pos.z < -box_size` → `vel.z = -vel.z`
- 초기 속도도 `vector(7, 5, 3)`처럼 z 성분을 추가해야 합니다

> 💡 AI에게 "z 방향 벽 2개를 추가하고, 초기 속도에 z 성분도 넣어줘"라고 요청해보세요!