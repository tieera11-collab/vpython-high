# 스네이크 게임 업그레이드 — 3D 입체감과 기능 확장

## 🎯 이 장에서 배우는 것

- [ ] Y축 높이를 활용하여 뱀 몸통에 3D 입체감을 부여할 수 있다
- [ ] 점수 시스템과 게임 오버 조건을 추가하여 완성도 높은 게임을 만들 수 있다
- [ ] AI에게 기능 확장을 요청하는 프롬프트를 작성할 수 있다

---

## 📚 핵심 개념

### 개념 1: Y축으로 만드는 3D 입체감

**비유로 시작**: 지금까지 우리 뱀은 바닥에 딱 붙은 종이 스티커 같았어요 🧻 이제 바닥 위로 **솟아오르는 블록**으로 바꿔봅시다. 마치 레고 블록이 바닥판 위에 세워져 있는 것처럼요!

**정확한 정의**: VPython의 3D 공간에서 X-Z 평면은 바닥, **Y축은 높이**입니다. `box`의 `size`에서 Y값을 키우면 블록이 위로 솟아오르고, `pos`의 Y값을 조정하면 공중에 떠 있는 효과를 줄 수 있습니다.

**예시로 확인**:
- `size=vector(1, 0.1, 1)` → 납작한 타일 (기존)
- `size=vector(0.9, 0.5, 0.9)` → 도톰한 블록 (업그레이드!) 🧊
- `pos=vector(x, 0.25, z)` → 블록 절반 높이만큼 Y를 올려야 바닥에 딱 맞게 놓입니다

### 개념 2: label을 활용한 실시간 점수 표시

**비유로 시작**: 게임 화면 상단에 떠 있는 점수판, 마치 농구장 전광판처럼 실시간으로 업데이트되는 텍스트를 `label` 객체로 만들 수 있어요 🏀

**정확한 정의**: `label`은 3D 장면 위에 2D 텍스트를 띄우는 VPython 객체입니다. `pixel_pos=True`로 설정하면 화면 픽셀 좌표 기준으로 고정 위치에 표시됩니다.

```python
score_label = label(pos=vector(0, 8, 0), text='점수: 0', height=16, color=color.white)
score_label.text = '점수: 5'   # 이렇게 텍스트만 바꾸면 실시간 업데이트!
```

---

## 🔨 따라하기

### Step 1: 입체감 있는 바닥과 뱀 만들기

기존 코드에서 바닥과 뱀 몸통의 Y값을 수정합니다.

```python
GlowScript 3.2 VPython

# 🎨 장면 설정
scene.background = color.gray(0.2)
scene.center = vector(5, 0, 5)
scene.range = 8

# 바닥판 — 약간 아래로 내려서 블록과 분리
ground = box(pos=vector(5, -0.05, 5), size=vector(11, 0.1, 11), color=vector(0.15, 0.3, 0.15))

# 격자선 (바닥 위에 살짝 띄움)
for i in range(11):
    curve(pos=[vector(i, 0.01, 0), vector(i, 0.01, 10)], color=vector(0.2, 0.4, 0.2))
    curve(pos=[vector(0, 0.01, i), vector(10, 0.01, i)], color=vector(0.2, 0.4, 0.2))

# 🐍 뱀 초기 위치 — Y=0.25로 블록이 바닥 위에 서 있게!
snake = []
for i in range(3):
    segment = box(
        pos=vector(5 - i, 0.25, 5),   # Y축 높이 부여
        size=vector(0.9, 0.5, 0.9),    # 도톰한 블록!
        color=color.green
    )
    snake.append(segment)
```

**실행 결과**: 어두운 바닥 위에 초록색 블록 3개가 입체적으로 솟아 있는 뱀이 보입니다 🐍

### Step 2: 먹이를 sphere로, 점수 label 추가

```python
# 🍎 먹이 — 구(sphere)로 시각적 구분 강화
from random import randint
food = sphere(
    pos=vector(randint(0,9), 0.3, randint(0,9)),  # Y=0.3으로 바닥 위에
    radius=0.4,
    color=color.red,
    emissive=True  # 자체 발광! ✨
)

# 📊 점수판
score = 0
score_label = label(
    pos=vector(5, 7, 5),
    text='🍎 점수: 0',
    height=20,
    color=color.white,
    box=False
)
```

**실행 결과**: 빨갛게 빛나는 구 형태의 먹이와, 화면 상단에 점수 텍스트가 표시됩니다.

### Step 3: 이동 로직 + 먹이 충돌 + 점수 업데이트

```python
# 방향 설정
direction = vector(1, 0, 0)  # Y는 항상 0 (바닥 위 이동)

def keydown(evt):
    global direction
    key = evt.key
    if key == 'right' and direction != vector(-1,0,0):
        direction = vector(1, 0, 0)
    elif key == 'left' and direction != vector(1,0,0):
        direction = vector(-1, 0, 0)
    elif key == 'up' and direction != vector(0,0,1):
        direction = vector(0, 0, -1)
    elif key == 'down' and direction != vector(0,0,-1):
        direction = vector(0, 0, 1)

scene.bind('keydown', keydown)

game_over = False

while not game_over:
    rate(5)  # 초당 5번 업데이트

    # 새 머리 위치 계산
    new_pos = snake[0].pos + direction
    new_pos.y = 0.25  # Y축 높이 유지!

    # 🧱 벽 충돌 체크
    if new_pos.x < 0 or new_pos.x > 9 or new_pos.z < 0 or new_pos.z > 9:
        game_over = True
        break

    # 🍎 먹이 먹기 판정
    ate_food = (new_pos.x == food.pos.x and new_pos.z == food.pos.z)

    if ate_food:
        score += 1
        score_label.text = '🍎 점수: ' + str(score)
        # 먹이 재배치
        food.pos = vector(randint(0,9), 0.3, randint(0,9))
    else:
        # 꼬리 제거 (안 먹었을 때만)
        tail = snake.pop()
        tail.visible = False
        del tail

    # 새 머리 추가
    new_head = box(
        pos=new_pos,
        size=vector(0.9, 0.5, 0.9),
        color=color.green
    )
    snake.insert(0, new_head)
```

### Step 4: 자기 몸통 충돌 → 게임 오버

Step 3의 `while` 루프 안, 벽 충돌 체크 바로 아래에 추가합니다.

```python
    # 💀 자기 몸통 충돌 체크
    for segment in snake[1:]:           # 머리(0번) 제외하고 검사
        if new_pos.x == segment.pos.x and new_pos.z == segment.pos.z:
            game_over = True
            break

    if game_over:
        break
```

그리고 `while` 루프가 끝난 뒤 게임 오버 메시지를 표시합니다.

```python
# 💀 게임 오버 표시
score_label.text = '💀 Game Over! 최종 점수: ' + str(score)
score_label.color = color.red
```

### Step 5: 🤖 AI에게 난이도 증가 기능 요청하기

게임이 완성되었으니, 이제 AI에게 확장 기능을 요청해봅시다!

**프롬프트 예시**:
> "위 GlowScript 스네이크 게임 코드에서, 먹이를 먹을 때마다 `rate` 값을 0.5씩 증가시켜서 점점 빨라지게 해줘. 그리고 뱀 몸통 색상도 머리 쪽은 진한 초록, 꼬리 쪽은 연한 초록으로 그라데이션 효과를 넣어줘."

> 💡 **Vibe Coding 팁**: AI에게 요청할 때는 **"무엇을(기능)"** + **"어떻게(구체적 수치)"** + **"어디에(어떤 코드 부분)"** 를 명확히 적어주세요!

AI가 생성한 코드를 받으면, 아래 순서로 검증하세요:

1. `rate` 값이 실제로 증가하는지 `print`로 확인
2. 색상이 의도대로 바뀌는지 눈으로 확인
3. 너무 빨라져서 플레이 불가능하지 않은지 `max` 값 설정 확인

---

## 📝 전체 코드

```python
GlowScript 3.2 VPython
from random import randint

# === 장면 설정 ===
scene.background = color.gray(0.2)
scene.center = vector(5, 0, 5)
scene.range = 8

# === 바닥 ===
ground = box(pos=vector(5,-0.05,5), size=vector(11,0.1,11), color=vector(0.15,0.3,0.15))
for i in range(11):
    curve(pos=[vector(i,0.01,0), vector(i,0.01,10)], color=vector(0.2,0.4,0.2))
    curve(pos=[vector(0,0.01,i), vector(10,0.01,i)], color=vector(0.2,0.4,0.2))

# === 뱀 초기화 (입체 블록) ===
snake = []
for i in range(3):
    seg = box(pos=vector(5-i, 0.25, 5), size=vector(0.9,0.5,0.9), color=color.green)
    snake.append(seg)

# === 먹이 (발광 구체) ===
food = sphere(pos=vector(randint(0,9), 0.3, randint(0,9)), radius=0.4, color=color.red, emissive=True)

# === 점수 ===
score = 0
score_label = label(pos=vector(5,7,5), text='🍎 점수: 0', height=20, color=color.white, box=False)

# === 방향 키 입력 ===
direction = vector(1, 0, 0)

def keydown(evt):
    global direction
    k = evt.key
    if k == 'right' and direction != vector(-1,0,0): direction = vector(1,0,0)
    elif k == 'left' and direction != vector(1,0,0): direction = vector(-1,0,0)
    elif k == 'up' and direction != vector(0,0,1): direction = vector(0,0,-1)
    elif k == 'down' and direction != vector(0,0,-1): direction = vector(0,0,1)

scene.bind('keydown', keydown)

# === 게임 루프 ===
game_over = False
speed = 5  # 초기 속도

while not game_over:
    rate(speed)
    new_pos = snake[0].pos + direction
    new_pos.y = 0.25

    # 벽 충돌
    if new_pos.x < 0 or new_pos.x > 9 or new_pos.z < 0 or new_pos.z > 9:
        game_over = True
        break

    # 자기 몸통 충돌
    for seg in snake[1:]:
        if new_pos.x == seg.pos.x and new_pos.z == seg.pos.z:
            game_over = True
            break
    if game_over:
        break

    # 먹이 판정
    ate = (new_pos.x == food.pos.x and new_pos.z == food.pos.z)
    if ate:
        score += 1
        score_label.text = '🍎 점수: ' + str(score)
        food.pos = vector(randint(0,9), 0.3, randint(0,9))
        speed = min(speed + 0.5, 12)  # 점점 빨라짐 (최대 12)
    else:
        tail = snake.pop()
        tail.visible = False
        del tail

    new_head = box(pos=new_pos, size=vector(0.9,0.5,0.9), color=color.green)
    snake.insert(0, new_head)

# === 게임 오버 ===
score_label.text = '💀 Game Over! 최종 점수: ' + str(score)
score_label.color = color.red
```

---

## ⚠️ 주의할 점

**1. Y좌표를 잊지 마세요!**
뱀은 X-Z 평면에서 이동하지만, `pos.y`와 `size.y`를 설정해야 바닥 위에 입체적으로 보입니다. `new_pos.y = 0.25`를 빠뜨리면 뱀이 바닥 속으로 파고들어요 😱

**2. 먹이가 뱀 몸통 위에 생성될 수 있어요!**
`randint`로 위치를 정할 때 뱀 몸통과 겹치는지 확인하는 로직이 없습니다. 이것도 AI에게 요청해볼 좋은 과제입니다! → *"먹이가 뱀 몸통과 겹치지 않는 위치에 생성되도록 수정해줘"*

---

## ✅ 점검하기

**1. Y축 높이를 0.25로 설정하는 이유는 무엇인가요?**
<details><summary>정답 확인</summary>
box의 size.y가 0.5이므로, 중심점을 절반 높이인 0.25에 놓아야 블록 바닥면이 바닥(Y=0)에 딱 맞닿기 때문입니다.
</details>

**2. 자기 몸통 충돌 검사에서 `snake[1:]`로 검사하는 이유는?**
<details><summary>정답 확인</summary>
snake[0]은 현재 머리이므로, 머리 자신과 비교하면 항상 충돌로 판정됩니다. 1번 인덱스부터 검사해야 실제 몸통과의 충돌만 감지합니다.
</details>

**3. `speed = min(speed + 0.5, 12)`에서 `min`의 역할은?**
<details><summary>정답 확인</summary>
속도가 무한히 빨라지는 것을 방지합니다. speed가 12를 넘지 않도록 상한선을 설정하여 플레이 가능한 난이도를 유지합니다.
</details>

---

## 🎮 Mini Challenge

**뱀 머리에 눈을 달아보세요! 👀** AI에게 이렇게 요청해보세요:

> "뱀의 머리(snake[0]) 위에 작은 흰색 sphere 2개를 눈처럼 붙여주고, 뱀이 이동할 때마다 눈도 함께 이동하도록 코드를 수정해줘. 눈의 위치는 이동 방향에 따라 앞쪽에 오도록 해줘."

AI의 코드가 잘 작동하는지 **직접 방향키를 눌러 눈이 따라오는지** 확인해보세요!

---

## 🔗 다음 장 미리보기

**10차시: 팀 프로젝트 기획** — 지금까지 만든 스네이크 게임을 팀별로 창의적으로 확장합니다. 멀티플레이어, 아이템 시스템, 스테이지 변화 등 어떤 방향으로 고도화할지 브레인스토밍하고 역할을 분담합니다. 여러분의 아이디어가 곧 게임이 됩니다! 🚀