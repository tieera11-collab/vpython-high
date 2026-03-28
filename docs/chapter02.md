# 3D 객체 자유자재로 — 위치, 크기, 색상 제어

## 🎯 이 장에서 배우는 것

- [ ] `pos`, `size`, `color` 속성을 변경하여 3D 객체의 외형과 배치를 자유롭게 조절할 수 있다
- [ ] `vector(x, y, z)` 표기법을 사용하여 3차원 공간에서 객체의 위치를 지정할 수 있다
- [ ] 여러 객체를 조합하여 간단한 3D 장면을 구성할 수 있다

---

## 📚 핵심 개념

### 개념 1: vector(x, y, z) — 3D 공간의 주소

**비유로 시작** 🏠

"vector는 마치 **3D 세계의 주소**와 같아요."

현실에서 친구 집을 찾으려면 "동쪽으로 3블록, 북쪽으로 2블록"이라고 말하죠? 3D 공간에서는 여기에 **높이**가 추가됩니다. `vector(3, 2, 0)`은 "오른쪽으로 3, 위로 2, 앞뒤는 그대로"라는 뜻이에요.

**정확한 정의**

`vector(x, y, z)`는 3차원 공간에서 한 점의 위치를 나타내는 표현입니다.

- **x**: 오른쪽(+) / 왼쪽(-)
- **y**: 위(+) / 아래(-)
- **z**: 화면 앞쪽(+) / 뒤쪽(-)

```mermaid
graph LR
    A["vector(x, y, z)"] --> B["x: 좌우 ↔️"]
    A --> C["y: 상하 ↕️"]
    A --> D["z: 앞뒤 ↗️"]
```

**예시로 확인**

- `vector(0, 0, 0)` → 화면 정중앙 (원점)
- `vector(3, 0, 0)` → 원점에서 오른쪽으로 3만큼
- `vector(0, 5, 0)` → 원점에서 위로 5만큼
- `vector(-2, 1, 4)` → 왼쪽 2, 위 1, 앞쪽 4

---

### 개념 2: pos, size, color — 객체의 3대 속성

**비유로 시작** 🎨

"3D 객체를 꾸미는 건 마치 **택배 상자에 라벨 붙이기**와 같아요. 어디에 놓을지(pos), 얼마나 큰지(size), 무슨 색인지(color)만 정하면 끝!"

**정확한 정의**

- **`pos`** = position(위치). 객체가 놓일 좌표. `vector`로 지정
- **`size`** = 객체의 크기. `vector(가로, 세로, 깊이)`로 지정
- **`color`** = 객체의 색상. `color.red`, `color.green` 등 사용

**예시로 확인**

```python
# 원점에 빨간 공 하나
sphere(pos=vector(0, 0, 0), radius=1, color=color.red)

# 오른쪽에 파란 상자 하나
box(pos=vector(3, 0, 0), size=vector(2, 1, 1), color=color.blue)
```

> 💡 `sphere`는 `radius`(반지름)로 크기를 정하고, `box`는 `size`로 가로·세로·깊이를 정합니다.

---

## 🔨 따라하기

### Step 1: 공 하나 띄우기

[GlowScript 사이트](https://glowscript.org)에 접속해서 새 프로그램을 만드세요.

**코드:**

```python
GlowScript 3.2 VPython

# 화면 정중앙에 빨간 공 생성
sphere(pos=vector(0, 0, 0), radius=1, color=color.red)
```

**실행 결과:**

```
화면 한가운데에 빨간 공이 하나 떠 있습니다.
마우스 오른쪽 버튼을 누른 채 드래그하면 시점을 돌려볼 수 있어요!
```

---

### Step 2: 위치 바꿔보기

공의 `pos` 값을 바꿔서 공을 이동시켜 봅시다.

**코드:**

```python
GlowScript 3.2 VPython

# 공을 오른쪽 위로 이동
sphere(pos=vector(3, 2, 0), radius=1, color=color.red)
```

**실행 결과:**

```
공이 오른쪽으로 3, 위로 2만큼 이동한 위치에 나타납니다.
원점에서 떨어져 있는 게 확실히 보이죠?
```

> 🤖 **AI에게 물어보기**: "이 공을 왼쪽 아래로 옮기려면 코드를 어떻게 바꿔야 해?" 라고 AI에게 질문해 보세요. `vector(-3, -2, 0)` 같은 답을 줄 거예요!

---

### Step 3: 상자 추가하고 크기 조절하기

이번에는 `box`를 추가하고, `size`로 크기를 조절해 봅시다.

**코드:**

```python
GlowScript 3.2 VPython

# 빨간 공
sphere(pos=vector(0, 2, 0), radius=0.5, color=color.red)

# 초록색 상자 — 납작한 직사각형
box(pos=vector(0, 0, 0), size=vector(4, 0.5, 3), color=color.green)
```

**실행 결과:**

```
초록색 납작한 상자(탁자 느낌!) 위에 빨간 공이 떠 있는 장면이 보입니다.
size의 첫 번째 값(4)이 가로, 두 번째(0.5)가 세로, 세 번째(3)가 깊이입니다.
```

---

### Step 4: 색상 자유롭게 바꾸기

VPython은 기본 색상 외에 `vector(R, G, B)`로 원하는 색을 만들 수 있어요. 각 값은 **0~1** 사이입니다.

**코드:**

```python
GlowScript 3.2 VPython

# 주황색 공 (빨강 1 + 초록 0.5 + 파랑 0)
sphere(pos=vector(-2, 1, 0), radius=0.7, color=vector(1, 0.5, 0))

# 보라색 상자 (빨강 0.5 + 초록 0 + 파랑 1)
box(pos=vector(2, 1, 0), size=vector(1.5, 1.5, 1.5), color=vector(0.5, 0, 1))
```

**실행 결과:**

```
왼쪽에 주황색 공, 오른쪽에 보라색 상자가 나란히 보입니다.
```

> 🤖 **AI에게 물어보기**: "분홍색을 만들려면 RGB 값을 어떻게 설정해야 해?" 라고 물어보세요.

---

### Step 5: 미니 장면 만들기 — 탁자 위의 과일 🍎🍊

지금까지 배운 것을 모두 합쳐 하나의 장면을 만들어 봅시다!

**코드:**

```python
GlowScript 3.2 VPython

# === 탁자 상판 ===
box(pos=vector(0, 0, 0), size=vector(6, 0.3, 4), color=vector(0.6, 0.3, 0))

# === 탁자 다리 4개 ===
box(pos=vector(-2.5, -1.5, -1.5), size=vector(0.3, 3, 0.3), color=vector(0.6, 0.3, 0))
box(pos=vector(2.5, -1.5, -1.5), size=vector(0.3, 3, 0.3), color=vector(0.6, 0.3, 0))
box(pos=vector(-2.5, -1.5, 1.5), size=vector(0.3, 3, 0.3), color=vector(0.6, 0.3, 0))
box(pos=vector(2.5, -1.5, 1.5), size=vector(0.3, 3, 0.3), color=vector(0.6, 0.3, 0))

# === 사과 (빨간 공) ===
sphere(pos=vector(-1, 0.7, 0), radius=0.5, color=color.red)

# === 오렌지 (주황 공) ===
sphere(pos=vector(1, 0.7, 0), radius=0.5, color=vector(1, 0.5, 0))
```

**실행 결과:**

```
갈색 탁자 위에 빨간 사과와 주황색 오렌지가 놓여 있는 3D 장면이 완성됩니다!
마우스로 시점을 돌려보면 탁자 다리 4개도 확인할 수 있어요.
```

---

## 📝 전체 코드

```python
GlowScript 3.2 VPython

# ===== 탁자 위의 과일 장면 =====

# 탁자 상판 (갈색, 납작한 상자)
box(pos=vector(0, 0, 0), size=vector(6, 0.3, 4), color=vector(0.6, 0.3, 0))

# 탁자 다리 4개
box(pos=vector(-2.5, -1.5, -1.5), size=vector(0.3, 3, 0.3), color=vector(0.6, 0.3, 0))
box(pos=vector(2.5, -1.5, -1.5), size=vector(0.3, 3, 0.3), color=vector(0.6, 0.3, 0))
box(pos=vector(-2.5, -1.5, 1.5), size=vector(0.3, 3, 0.3), color=vector(0.6, 0.3, 0))
box(pos=vector(2.5, -1.5, 1.5), size=vector(0.3, 3, 0.3), color=vector(0.6, 0.3, 0))

# 사과 (빨간 공)
sphere(pos=vector(-1, 0.7, 0), radius=0.5, color=color.red)

# 오렌지 (주황 공)
sphere(pos=vector(1, 0.7, 0), radius=0.5, color=vector(1, 0.5, 0))

# 바나나 느낌 (노란 길쭉한 상자)
box(pos=vector(0, 0.4, 1), size=vector(1.5, 0.3, 0.3), color=color.yellow)
```

---

## ⚠️ 주의할 점

**1. y 값의 방향을 헷갈리지 마세요!**

VPython에서 **y가 양수이면 위**, **y가 음수이면 아래**입니다. 수학 좌표계와 동일하지만, 다른 3D 프로그램(Unity 등)과 z축 방향이 다를 수 있어요.

**2. size와 pos의 관계를 기억하세요!**

`pos`는 객체의 **정중앙** 좌표입니다. `box(pos=vector(0,0,0), size=vector(4,1,1))`이면, 상자의 중심이 원점이고 좌우로 2씩 뻗어나갑니다. 탁자 다리처럼 아래로 내려가야 할 때, pos의 y값을 **상판보다 낮게** 설정해야 합니다.

---

## ✅ 점검하기

**1.** `vector(0, -3, 0)`은 화면에서 어디를 가리키나요?

<details><summary>정답 확인</summary>

원점에서 **아래로 3**만큼 내려간 위치입니다. y가 음수이면 아래 방향이에요.

</details>

**2.** `box`의 `size=vector(2, 4, 1)`에서 가장 긴 방향은 어느 축인가요?

<details><summary>정답 확인</summary>

**y축** 방향이 가장 깁니다(4). 이 상자는 세로로 길쭉한 모양이에요. 가로(x)는 2, 깊이(z)는 1입니다.

</details>

**3.** 초록색을 `vector(R, G, B)` 형태로 쓰면 어떻게 되나요?

<details><summary>정답 확인</summary>

`vector(0, 1, 0)`입니다. G(초록) 값만 최대(1)이고 나머지는 0이에요. `color.green`과 동일합니다.

</details>

---

## 🏆 작은 도전 과제 (Mini Challenge)

> **"나만의 3D 방 꾸미기"**
>
> 탁자 위의 과일 코드를 수정해서, **탁자 위에 물건을 2개 이상 추가**해 보세요!
>
> 예시 아이디어: 파란 컵(`cylinder`), 노란 접시(납작한 `cylinder`), 초록 화분(`box` + `sphere`)
>
> 🤖 AI에게 이렇게 물어보세요: *"VPython에서 탁자 위 좌표 (2, 0.5, 0)에 파란색 원기둥을 추가하는 코드를 만들어줘"*

---

## 🔗 다음 장 미리보기

다음 장에서는 이 정적인 장면에 **움직임**을 더합니다! `while` 반복문과 `rate()` 함수를 사용해서 공이 굴러가고, 물체가 회전하는 **애니메이션**을 만들어 볼 거예요. 오늘 배운 `pos`를 매 순간 조금씩 바꾸면, 그것이 바로 **운동**이 됩니다! 🚀