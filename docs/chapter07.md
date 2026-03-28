# 스네이크 게임 해부 — 알고리즘 구조 분석

## 🎯 이 장에서 배우는 것

- [ ] 스네이크 게임의 핵심 알고리즘(이동, 성장, 충돌 판정)을 순서도로 설명할 수 있다
- [ ] 리스트(list)를 활용한 뱀 몸통 관리 방식(앞에 추가, 뒤에서 제거)의 원리를 이해할 수 있다
- [ ] AI에게 "이 코드의 이동 로직을 설명해줘"와 같은 구조적 프롬프트를 작성할 수 있다

---

## 📚 핵심 개념

### 개념 1: 리스트로 뱀 몸통 관리하기

**비유로 시작** 🚂

> "뱀의 이동은 마치 **놀이공원 기차**와 같아요. 맨 앞에 새 칸을 연결하고, 맨 뒤 칸을 분리하면 — 기차 전체가 앞으로 한 칸 이동한 것처럼 보이죠!"

**정확한 정의**

스네이크 게임에서 뱀은 **리스트(list)**로 표현됩니다. 리스트의 각 요소는 뱀 몸통 한 칸(3D에서는 box 또는 sphere 객체)입니다.

- **이동**: 진행 방향에 새 머리를 `insert(0, ...)` → 꼬리를 `pop()`으로 제거
- **성장**: 먹이를 먹으면 `pop()`을 **건너뛰어** 길이가 1 증가

**예시로 확인**

```
이동 전: [머리, 몸1, 몸2, 꼬리]
이동 후: [새머리, 머리, 몸1, 몸2]  ← 꼬리 제거됨

먹이 획득 시: [새머리, 머리, 몸1, 몸2, 꼬리]  ← 꼬리 유지!
```

```mermaid
flowchart LR
    A["insert(0, 새머리)"] --> B["리스트 길이 +1"]
    B --> C{먹이 먹었나?}
    C -- No --> D["pop()으로 꼬리 제거"]
    C -- Yes --> E["꼬리 유지 → 뱀 성장!"]
```

---

### 개념 2: 게임 루프와 충돌 판정

**비유로 시작** 🔄

> "게임 루프는 마치 **초고속 만화 넘기기**와 같아요. 매 프레임마다 '이동 → 충돌 확인 → 화면 갱신'을 반복하면 부드러운 움직임이 만들어집니다."

**정확한 정의**

스네이크 게임의 메인 루프는 매 프레임마다 다음 3단계를 실행합니다.

- **① 이동**: 현재 방향(`direction`)에 따라 새 머리 위치 계산
- **② 충돌 판정**: 벽 또는 자기 몸과 부딪혔는지 확인
- **③ 먹이 판정**: 머리와 먹이의 거리가 충분히 가까운지 확인

```mermaid
flowchart TD
    A["⏱️ 게임 루프 시작"] --> B["① 새 머리 위치 계산"]
    B --> C["② 벽/자기몸 충돌?"]
    C -- Yes --> D["💀 게임 오버"]
    C -- No --> E["③ 먹이와 거리 확인"]
    E -- 가까움 --> F["🍎 먹이 획득 + 성장"]
    E -- 멀음 --> G["꼬리 제거 (일반 이동)"]
    F --> H["화면 갱신"]
    G --> H
    H --> A
```

---

## 🔨 따라하기: 스네이크 게임 코드 블록별 분석

> 💡 지금은 코드를 **직접 작성하지 않고**, 완성된 코드를 **읽고 분석**하는 시간입니다. 다음 차시에서 직접 만듭니다!

### Step 1: 게임판과 초기 설정 읽기

```python
# GlowScript 3.2 VPython
from vpython import *

# 게임판 설정
scene.width = 600
scene.height = 600
scene.center = vector(5, 0, 5)       # 카메라가 바라보는 중심점
scene.range = 7                       # 화면에 보이는 범위

grid_size = 1                         # 한 칸의 크기
board_size = 10                       # 10x10 게임판

# 바닥 그리기
ground = box(pos=vector(5, -0.5, 5),
             size=vector(board_size, 0.1, board_size),
             color=color.gray(0.3))
```

**핵심 포인트**: 스네이크 게임은 **X-Z 평면**에서 진행됩니다. Y축은 높이이므로, 뱀은 `x`와 `z` 값만 변하며 이동합니다. 위에서 내려다보는 시점을 상상하세요! 🗺️

---

### Step 2: 뱀 초기화 — 리스트의 탄생

```python
# 뱀 몸통을 담는 리스트
snake_bodies = []            # 3D 객체(box)를 담는 리스트
snake_positions = []         # 각 칸의 위치(vector)를 담는 리스트

# 초기 뱀: 3칸짜리
for i in range(3):
    pos = vector(5 - i, 0, 5)   # x=5,4,3 / z=5 → 오른쪽을 향함
    b = box(pos=pos, size=vector(0.9, 0.9, 0.9), color=color.green)
    snake_bodies.append(b)
    snake_positions.append(pos)

direction = vector(1, 0, 0)  # 초기 방향: +x (오른쪽)
```

**핵심 포인트**: `snake_bodies`와 `snake_positions` 두 개의 리스트가 **쌍**으로 움직입니다. `snake_positions[0]`이 항상 머리의 위치입니다.

---

### Step 3: 키보드 입력 처리

```python
def keydown(evt):
    global direction
    key = evt.key
    if key == 'right' and direction != vector(-1,0,0):
        direction = vector(1, 0, 0)    # +x 방향
    elif key == 'left' and direction != vector(1,0,0):
        direction = vector(-1, 0, 0)   # -x 방향
    elif key == 'up' and direction != vector(0,0,1):
        direction = vector(0, 0, -1)   # -z 방향 (화면 위쪽)
    elif key == 'down' and direction != vector(0,0,-1):
        direction = vector(0, 0, 1)    # +z 방향 (화면 아래쪽)

scene.bind('keydown', keydown)
```

**핵심 포인트**: `direction != vector(-1,0,0)` 조건은 **역주행 방지**입니다. 오른쪽으로 가는데 갑자기 왼쪽 키를 누르면 자기 몸에 바로 부딪히니까요! 🚫

> 🤖 **AI 활용 팁**: "이 키보드 입력 코드에서 대각선 이동도 가능하게 하려면 어떻게 수정해야 해?" 라고 AI에게 물어보세요.

---

### Step 4: 이동 + 먹이 + 충돌 — 게임 루프의 핵심

```python
import random

# 먹이 생성 함수
def place_food():
    fx = random.randint(0, board_size - 1)
    fz = random.randint(0, board_size - 1)
    return vector(fx, 0, fz)

food_pos = place_food()
food = sphere(pos=food_pos, radius=0.4, color=color.red)

game_over = False

while not game_over:
    rate(5)  # 초당 5프레임 → 뱀의 속도 조절

    # ① 새 머리 위치 계산
    new_head = snake_positions[0] + direction

    # ② 벽 충돌 판정
    if (new_head.x < 0 or new_head.x >= board_size or
        new_head.z < 0 or new_head.z >= board_size):
        game_over = True
        break

    # ② 자기 몸 충돌 판정
    if new_head in snake_positions:
        game_over = True
        break

    # ③ 먹이 판정
    ate_food = (new_head == food_pos)

    # 새 머리 추가 (리스트 맨 앞에!)
    new_box = box(pos=new_head, size=vector(0.9,0.9,0.9), color=color.green)
    snake_bodies.insert(0, new_box)
    snake_positions.insert(0, new_head)

    if ate_food:
        # 먹이를 먹었으면 꼬리를 제거하지 않음 → 성장!
        food_pos = place_food()
        food.pos = food_pos
    else:
        # 일반 이동: 꼬리 제거
        tail = snake_bodies.pop()     # 마지막 box 객체 꺼내기
        tail.visible = False          # 화면에서 숨기기
        snake_positions.pop()         # 위치 정보도 제거

# 게임 오버 메시지
scene.append_to_caption("\n💀 Game Over!")
```

**실행 결과**: 초록색 상자들이 이어진 뱀이 X-Z 평면 위를 미끄러지듯 이동합니다. 빨간 구(먹이)를 먹으면 뱀이 한 칸 길어지고, 벽이나 자기 몸에 부딪히면 멈춥니다.

---

### Step 5: AI 설명과 실제 코드 비교하기 (비판적 검증)

> 🤖 AI에게 이렇게 물어보세요:
> **"스네이크 게임에서 뱀이 이동할 때 실행 순서를 단계별로 설명해줘"**

AI가 보통 이렇게 답합니다:
1. 방향키 입력 확인 → 2. 새 머리 추가 → 3. 충돌 판정 → 4. 꼬리 제거

하지만 **실제 코드**의 순서를 다시 보세요:
1. 새 머리 위치 **계산** → 2. 충돌 판정 → 3. 새 머리 **추가** → 4. 꼬리 제거

**차이가 보이나요?** 실제 코드에서는 충돌 판정을 **먼저** 하고, 통과한 경우에만 머리를 추가합니다. AI 설명에서 순서가 뒤바뀌어 있다면, 그건 부정확한 설명입니다! 항상 **코드가 진실**입니다. ✅

---

## 📝 전체 코드

```python
# GlowScript 3.2 VPython
from vpython import *
import random

# === 게임판 설정 ===
scene.width = 600
scene.height = 600
scene.center = vector(5, 0, 5)
scene.range = 7

grid_size = 1
board_size = 10

ground = box(pos=vector(5, -0.5, 5),
             size=vector(board_size, 0.1, board_size),
             color=color.gray(0.3))

# === 뱀 초기화 ===
snake_bodies = []
snake_positions = []

for i in range(3):
    pos = vector(5 - i, 0, 5)
    b = box(pos=pos, size=vector(0.9, 0.9, 0.9), color=color.green)
    snake_bodies.append(b)
    snake_positions.append(pos)

direction = vector(1, 0, 0)

# === 키보드 입력 ===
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

# === 먹이 ===
def place_food():
    fx = random.randint(0, board_size - 1)
    fz = random.randint(0, board_size - 1)
    return vector(fx, 0, fz)

food_pos = place_food()
food = sphere(pos=food_pos, radius=0.4, color=color.red)

# === 게임 루프 ===
game_over = False

while not game_over:
    rate(5)
    new_head = snake_positions[0] + direction

    if (new_head.x < 0 or new_head.x >= board_size or
        new_head.z < 0 or new_head.z >= board_size):
        game_over = True
        break

    if new_head in snake_positions:
        game_over = True
        break

    ate_food = (new_head == food_pos)

    new_box = box(pos=new_head, size=vector(0.9,0.9,0.9), color=color.green)
    snake_bodies.insert(0, new_box)
    snake_positions.insert(0, new_head)

    if ate_food:
        food_pos = place_food()
        food.pos = food_pos
    else:
        tail = snake_bodies.pop()
        tail.visible = False
        snake_positions.pop()

scene.append_to_caption("\n💀 Game Over!")
```

---

## ⚠️ 주의할 점

1. **`rate(5)`의 숫자가 곧 게임 난이도입니다.** 숫자를 키우면 뱀이 빨라집니다. 처음에는 `rate(3)`으로 느리게 시작해보세요.

2. **먹이가 뱀 몸 위에 생성될 수 있습니다.** `place_food()`가 뱀의 현재 위치를 확인하지 않기 때문입니다. 다음 차시에서 이 문제를 AI에게 수정 요청하는 연습을 합니다!

---

## ✅ 점검하기

**1. 뱀이 한 칸 이동할 때 리스트에서 일어나는 두 가지 동작은?**

<details><summary>정답 확인</summary>

리스트 맨 앞에 새 머리를 `insert(0, ...)` 하고, 맨 뒤 꼬리를 `pop()`으로 제거합니다. 이 두 동작이 합쳐져 "이동"처럼 보입니다.

</details>

**2. 먹이를 먹었을 때와 안 먹었을 때, 코드에서 달라지는 부분은 정확히 어디인가요?**

<details><summary>정답 확인</summary>

`if ate_food:` 분기에서 꼬리 `pop()`을 **실행하지 않는 것**이 유일한 차이입니다. 머리 추가는 동일하게 실행되므로, 꼬리를 안 지우면 길이가 1 늘어납니다.

</details>

**3. AI에게 "충돌 판정 로직을 설명해줘"라고 물었더니 "머리를 먼저 추가한 후 충돌을 검사한다"고 답했습니다. 이 설명은 맞나요?**

<details><summary>정답 확인</summary>

❌ 틀렸습니다. 실제 코드에서는 `new_head` 위치를 **계산만** 한 후 충돌 판정을 먼저 하고, 통과해야만 새 머리 box를 생성합니다. AI 설명을 항상 코드와 대조해야 합니다.

</details>

---

## 🔗 다음 장 미리보기

다음 차시에서는 오늘 분석한 이 코드를 **빈칸 골격 → AI에게 채우기 요청 → 직접 완성**하는 순서로 스네이크 게임을 제작합니다. 아래와 같은 골격 코드에서 시작합니다:

```python
# 다음 차시 미리보기 — 빈칸 채우기 골격
while not game_over:
    rate(5)
    new_head = ______  # 🤔 여기에 뭐가 들어가야 할까?

    if ______:         # 벽 충돌 조건은?
        game_over = True
```

> 🏆 **Mini Challenge**: 오늘 배운 전체 코드를 GlowScript에서 실행한 뒤, `rate(5)`를 `rate(10)`으로 바꿔보세요. 그리고 AI에게 **"뱀의 머리 색깔만 노란색으로 바꾸려면 어떻게 해야 해?"** 라고 질문해보세요. AI의 답을 직접 적용해보는 것이 오늘의 도전 과제입니다! 🐍💛