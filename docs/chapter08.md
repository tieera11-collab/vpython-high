# 스네이크 게임 조립 — 골격 코드 채우기 실습

**Part 3**: 3주차 — 스네이크 게임 알고리즘 분석 + 제작 | ⏱️ 50분

---

## 🎯 이 장에서 배우는 것

- [ ] 골격 코드의 빈칸에 **경계 감지·키보드 제어·이동 로직**을 직접 채워 게임을 완성할 수 있다
- [ ] AI에게 특정 함수의 역할을 질문하고, **코드 실행으로 응답을 검증**할 수 있다

---

## 📚 핵심 개념

### 개념 1: 골격 코드(Skeleton Code)

1. **비유로 시작**: "골격 코드는 마치 **레고 조립 설명서에서 빈칸이 뚫린 상태**와 같아요. 전체 구조는 갖추어져 있지만, 핵심 부품 몇 개를 직접 끼워 넣어야 작동합니다."

2. **정확한 정의**: 프로그램의 전체 뼈대(변수 선언, 함수 구조, 게임 루프)는 완성되어 있고, **핵심 로직만 `___` 빈칸**으로 비워둔 코드입니다. 학습자는 빈칸의 맥락(앞뒤 코드, 주석)을 읽고 알맞은 코드를 채웁니다.

3. **예시로 확인**: 아래처럼 `# TODO` 주석과 `___`이 보이면, 그 자리에 들어갈 코드를 직접 작성하는 것이 우리의 미션입니다!

```python
# TODO: 뱀이 오른쪽 벽에 닿았는지 검사
if head.pos.x > ___:
    game_over = True
```

### 개념 2: 조립식 개발 (빈칸 → 실행 → 검증)

1. **비유로 시작**: "자동차를 조립할 때 엔진·바퀴·핸들을 한꺼번에 끼우면 어디서 문제가 생겼는지 알 수 없어요. **한 부품씩 끼우고 시동을 걸어보는 것**이 조립식 개발입니다."

2. **정확한 정의**: 빈칸을 **하나 채울 때마다 실행**하여 정상 동작을 확인하는 방식입니다. 버그가 발생하면 방금 채운 부분만 점검하면 되니 디버깅이 쉽습니다.

3. **흐름 한눈에 보기**:

```mermaid
flowchart LR
    A["빈칸 1개 채우기"] --> B["코드 실행"]
    B --> C{"정상 동작?"}
    C -- 예 --> D["다음 빈칸으로"]
    C -- 아니오 --> E["방금 채운 부분 수정"]
    E --> B
```

---

## 🔨 따라하기

> 아래 실습은 **GlowScript**(glowscript.org)에서 바로 실행할 수 있습니다.

### Step 1: 골격 코드 복사하고 실행해 보기

아래 코드를 GlowScript에 그대로 붙여넣고 실행하세요. `___` 부분 때문에 **에러가 나는 것이 정상**입니다! 전체 구조를 눈으로 훑어보는 것이 목표입니다.

```python
GlowScript 3.2 VPython

# ── 게임 설정 ──
scene.title = "🐍 스네이크 게임"
scene.width = 600
scene.height = 600
scene.range = 10          # 화면에 보이는 좌표 범위: -10 ~ +10

boundary = 10             # 벽 경계값
seg_size = 1              # 뱀 한 칸 크기

# 벽 그리기 (위, 아래, 왼쪽, 오른쪽)
wall_thickness = 0.3
curve(pos=[vec(-10,10,0), vec(10,10,0)], radius=wall_thickness, color=color.white)
curve(pos=[vec(-10,-10,0), vec(10,-10,0)], radius=wall_thickness, color=color.white)
curve(pos=[vec(-10,-10,0), vec(-10,10,0)], radius=wall_thickness, color=color.white)
curve(pos=[vec(10,-10,0), vec(10,10,0)], radius=wall_thickness, color=color.white)

# ── 뱀 초기화 ──
snake = [box(pos=vec(0,0,0), size=vec(seg_size,seg_size,0.5), color=color.green)]
direction = vec(1, 0, 0)  # 처음엔 오른쪽으로 이동
game_over = False

# ── 먹이 생성 함수 ──
from random import randint
def make_food():
    x = randint(-boundary+1, boundary-1)
    y = randint(-boundary+1, boundary-1)
    return box(pos=vec(x, y, 0), size=vec(seg_size,seg_size,0.5), color=color.red)

food = make_food()

# ── 키보드 입력 처리 함수 ──
def on_key(evt):
    global direction
    key = evt.key
    # TODO 1: 방향키에 따라 direction 벡터를 변경하세요
    # 'up'    → vec(0, 1, 0)
    # 'down'  → vec(0,-1, 0)
    # 'left'  → vec(-1,0, 0)
    # 'right' → vec( 1,0, 0)
    # 단, 현재 진행 반대 방향은 무시해야 합니다!
    if key == 'up' and direction != vec(0,-1,0):
        direction = ___
    elif key == 'down' and direction != vec(0,1,0):
        direction = ___
    elif key == 'left' and direction != vec(1,0,0):
        direction = ___
    elif key == 'right' and direction != vec(-1,0,0):
        direction = ___

scene.bind('keydown', on_key)

# ── 게임 루프 ──
while not game_over:
    rate(8)  # 초당 8프레임 (속도 조절)

    # 1) 새 머리 위치 계산
    head = snake[0]
    # TODO 2: 현재 머리 위치 + direction을 더해 새 위치를 계산하세요
    new_pos = ___

    # 2) 경계 감지
    # TODO 3: new_pos가 벽 바깥이면 game_over = True
    if abs(new_pos.x) >= ___ or abs(new_pos.y) >= ___:
        game_over = True
        break

    # 3) 자기 몸통 충돌 감지
    for seg in snake:
        if new_pos == seg.pos:
            game_over = True
            break
    if game_over:
        break

    # 4) 새 머리 추가
    new_head = box(pos=new_pos, size=vec(seg_size,seg_size,0.5), color=color.green)
    snake.insert(0, new_head)

    # 5) 먹이 판정
    if new_pos == food.pos:
        food.visible = False
        del food
        food = make_food()  # 새 먹이 생성 (꼬리 안 지움 → 길어짐)
    else:
        # TODO 4: 꼬리를 제거하여 길이를 유지하세요
        tail = snake.pop()
        tail.visible = ___
        del tail

# ── 게임 오버 메시지 ──
scene.title = "💀 Game Over! 점수: " + str(len(snake)-1)
```

**실행 결과**: 에러 메시지가 뜹니다. 괜찮아요! 이제 빈칸을 하나씩 채워봅시다. 🔧

---

### Step 2: TODO 1 — 키보드 방향 전환 채우기

지난 차시에서 배운 **키보드 제어**를 떠올려 보세요. 방향키를 누르면 `direction` 벡터가 바뀌어야 합니다.

```python
    if key == 'up' and direction != vec(0,-1,0):
        direction = vec(0, 1, 0)    # ↑ 위쪽
    elif key == 'down' and direction != vec(0,1,0):
        direction = vec(0, -1, 0)   # ↓ 아래쪽
    elif key == 'left' and direction != vec(1,0,0):
        direction = vec(-1, 0, 0)   # ← 왼쪽
    elif key == 'right' and direction != vec(-1,0,0):
        direction = vec(1, 0, 0)    # → 오른쪽
```

> 💡 **왜 반대 방향을 무시할까요?** 뱀이 오른쪽으로 가는데 갑자기 왼쪽을 누르면, 자기 몸에 바로 부딪히게 됩니다. 이걸 막는 조건이 `direction != vec(...)` 부분이에요!

채웠으면 **실행**해 보세요. 아직 TODO 2~4가 남았으니 에러가 납니다.

---

### Step 3: TODO 2 — 이동 로직 채우기

뱀의 새 머리 위치 = **현재 머리 위치 + 방향 벡터**입니다.

```python
    new_pos = head.pos + direction   # 벡터 덧셈!
```

2주차에 배운 벡터 개념이 여기서 빛을 발합니다 ✨ 머리가 `vec(3, 5, 0)`이고 `direction`이 `vec(1, 0, 0)`이면, 새 위치는 `vec(4, 5, 0)` — 오른쪽으로 한 칸 이동!

---

### Step 4: TODO 3 — 경계 감지 채우기

```python
    if abs(new_pos.x) >= boundary or abs(new_pos.y) >= boundary:
        game_over = True
        break
```

`boundary`는 맨 위에서 `10`으로 설정했죠. `abs()`로 절댓값을 쓰면 **상하좌우 네 벽을 한 줄로** 검사할 수 있습니다.

---

### Step 5: TODO 4 — 꼬리 제거 채우기

먹이를 먹지 않았을 때는 꼬리를 지워서 뱀 길이를 유지해야 합니다.

```python
        tail = snake.pop()     # 리스트 마지막 요소(꼬리) 꺼내기
        tail.visible = False   # 3D 화면에서 숨기기
        del tail
```

이제 **전체 코드를 실행**하면 — 🐍 스네이크 게임이 동작합니다!

---

## 📝 전체 코드

```python
GlowScript 3.2 VPython

# ── 게임 설정 ──
scene.title = "🐍 스네이크 게임"
scene.width = 600
scene.height = 600
scene.range = 10

boundary = 10
seg_size = 1

# 벽 그리기
wall_thickness = 0.3
curve(pos=[vec(-10,10,0), vec(10,10,0)], radius=wall_thickness, color=color.white)
curve(pos=[vec(-10,-10,0), vec(10,-10,0)], radius=wall_thickness, color=color.white)
curve(pos=[vec(-10,-10,0), vec(-10,10,0)], radius=wall_thickness, color=color.white)
curve(pos=[vec(10,-10,0), vec(10,10,0)], radius=wall_thickness, color=color.white)

# ── 뱀 초기화 ──
snake = [box(pos=vec(0,0,0), size=vec(seg_size,seg_size,0.5), color=color.green)]
direction = vec(1, 0, 0)
game_over = False

# ── 먹이 생성 ──
from random import randint
def make_food():
    x = randint(-boundary+1, boundary-1)
    y = randint(-boundary+1, boundary-1)
    return box(pos=vec(x, y, 0), size=vec(seg_size,seg_size,0.5), color=color.red)

food = make_food()

# ── 키보드 입력 처리 ──
def on_key(evt):
    global direction
    key = evt.key
    if key == 'up' and direction != vec(0,-1,0):
        direction = vec(0, 1, 0)       # ↑
    elif key == 'down' and direction != vec(0,1,0):
        direction = vec(0, -1, 0)      # ↓
    elif key == 'left' and direction != vec(1,0,0):
        direction = vec(-1, 0, 0)      # ←
    elif key == 'right' and direction != vec(-1,0,0):
        direction = vec(1, 0, 0)       # →

scene.bind('keydown', on_key)

# ── 게임 루프 ──
while not game_over:
    rate(8)

    head = snake[0]
    new_pos = head.pos + direction     # 새 머리 위치 계산

    # 경계 감지
    if abs(new_pos.x) >= boundary or abs(new_pos.y) >= boundary:
        game_over = True
        break

    # 자기 몸통 충돌
    for seg in snake:
        if new_pos == seg.pos:
            game_over = True
            break
    if game_over:
        break

    # 새 머리 추가
    new_head = box(pos=new_pos, size=vec(seg_size,seg_size,0.5), color=color.green)
    snake.insert(0, new_head)

    # 먹이 판정
    if new_pos == food.pos:
        food.visible = False
        del food
        food = make_food()             # 먹이 먹음 → 꼬리 유지 → 길어짐
    else:
        tail = snake.pop()             # 꼬리 제거 → 길이 유지
        tail.visible = False
        del tail

scene.title = "💀 Game Over! 점수: " + str(len(snake)-1)
```

---

## ⚠️ 주의할 점

**1. 빈칸은 반드시 한 개씩 채우고 실행하세요!** 네 군데를 한꺼번에 채우면, 에러가 났을 때 어디가 문제인지 찾기 어렵습니다. Step 2 → 실행 → Step 3 → 실행 순서를 지켜주세요.

**2. 먹이가 뱀 몸 위에 생길 수 있어요!** `make_food()` 함수는 랜덤 위치를 잡기 때문에 뱀 몸통과 겹칠 수 있습니다. 지금은 무시해도 괜찮지만, 다음 차시에서 개선해 볼 예정입니다.

---

## 🤖 AI 활용 Tip — Vibe Coding

빈칸을 채울 때 막히면, AI에게 이렇게 질문해 보세요:

> "스네이크 게임에서 `snake.insert(0, new_head)`가 하는 역할을 설명해줘. `append`와 뭐가 달라?"

AI의 답변을 읽고 나서, **직접 `insert`를 `append`로 바꿔 실행**해 보세요. 뱀이 어떻게 움직이는지 눈으로 확인하면 AI 답변이 맞는지 **검증**할 수 있습니다!

> 💡 "게임 속도를 2배로 빠르게 하려면 어디를 고쳐야 해?" 라고 AI에게 물어보세요. `rate(8)`을 `rate(16)`으로 바꾸라는 답변이 나올 거예요. 직접 바꿔서 확인!

---

## ✅ 점검하기

**1. `direction = vec(0, 1, 0)`은 뱀을 어느 방향으로 이동시킬까요?**

<details><summary>정답 확인</summary>

위쪽(↑)입니다. y값이 +1이므로 매 프레임마다 y좌표가 1씩 증가합니다.

</details>

**2. 먹이를 먹었을 때 `snake.pop()`을 하지 않는 이유는?**

<details><summary>정답 확인</summary>

꼬리를 제거하지 않으면 새 머리는 추가되면서 꼬리는 남으므로, 뱀의 길이가 1 늘어납니다. 이것이 "먹이를 먹으면 뱀이 길어진다"는 핵심 로직입니다!

</details>

**3. `abs(new_pos.x) >= boundary` 대신 `new_pos.x >= boundary`만 쓰면 어떤 문제가 생길까요?**

<details><summary>정답 확인</summary>

오른쪽 벽(`x = +10`)만 감지하고, 왼쪽 벽(`x = -10`)은 감지하지 못합니다. `abs()`로 절댓값을 쓰면 양쪽 벽을 한 번에 검사할 수 있습니다.

</details>

---

## 🏆 작은 도전 과제 (Mini Challenge)

뱀의 **머리 색깔만 노란색**으로 바꿔 보세요! 게임 루프에서 새 머리를 만들 때 `color=color.yellow`으로 하고, 이전 머리는 다시 `color.green`으로 되돌려야 합니다. AI에게 "뱀 머리만 다른 색으로 표시하려면 어떻게 해야 해?"라고 질문해서 힌트를 얻어보세요! 🎨

---

## 🔗 다음 장 미리보기

다음 차시에서는 완성된 스네이크 게임을 **개성 있게 꾸미고 기능을 확장**합니다. 점수 표시, 난이도 조절, 먹이가 뱀 몸에 겹치지 않는 로직 등을 AI와 함께 추가해 볼 거예요. 오늘 조립한 뼈대 위에 살을 붙이는 시간입니다! 🚀