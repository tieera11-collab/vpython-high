# 벡터의 세계로 — 위치 벡터와 3D 공간 탐험

---

## 🎯 이 장에서 배우는 것

- [ ] 위치 벡터(pos)를 '원점에서 객체까지의 화살표'로 설명할 수 있다
- [ ] 두 벡터의 덧셈·뺄셈을 코드로 구현하고 3D 시각화로 확인할 수 있다
- [ ] 벡터 연산으로 객체 간 거리와 상대적 위치를 계산할 수 있다

---

## 📚 핵심 개념

### 개념 1: 위치 벡터 — "원점에서 쏘는 화살표"

**비유로 시작** 🗺️

"보물 지도를 펼쳤다고 상상해보세요. 지도 위 ✕ 표시(원점)에서 보물까지 화살표를 그리면, 그 화살표가 바로 **위치 벡터**입니다. 화살표는 **방향**과 **거리** 두 가지 정보를 동시에 담고 있어요."

**정확한 정의**

위치 벡터(position vector)는 **원점 (0, 0, 0)에서 객체가 있는 좌표까지의 화살표**입니다. GlowScript에서는 `vector(x, y, z)` 또는 줄여서 `vec(x, y, z)`로 표현합니다.

**예시로 확인**

- `vec(3, 0, 0)` → 원점에서 오른쪽으로 3만큼 간 위치
- `vec(0, 2, 0)` → 원점에서 위로 2만큼 간 위치
- `vec(3, 2, 0)` → 오른쪽 3, 위로 2만큼 간 위치

```mermaid
graph LR
    O["원점 (0,0,0)"] -->|"vec(3,0,0)"| A["오른쪽 위치"]
    O -->|"vec(0,2,0)"| B["위쪽 위치"]
    O -->|"vec(3,2,0)"| C["대각선 위치"]
```

> 💡 **GlowScript 좌표계**: x축은 오른쪽, y축은 위쪽, z축은 화면 바깥(나를 향하는 방향)입니다.

---

### 개념 2: 벡터 덧셈과 뺄셈 — "화살표를 이어 붙이고, 차이를 구하고"

**비유로 시작** 🚶

"집에서 편의점까지 걸어간 뒤, 편의점에서 학교까지 걸어갔다면? 두 이동을 이어 붙이면 **집→학교** 경로가 됩니다. 이것이 **벡터 덧셈**이에요!"

**정확한 정의**

- **덧셈**: `vec(1,2,0) + vec(3,1,0)` = `vec(4,3,0)` → 각 성분끼리 더하기
- **뺄셈**: `B - A` = **A에서 B로 향하는 화살표** → "상대 위치 벡터"

**이것이 핵심!** 🔑

두 객체 A, B가 있을 때 `B.pos - A.pos`는 **A에서 B를 바라보는 방향과 거리**를 동시에 알려줍니다. 이 아이디어는 앞으로 충돌 감지, 중력 시뮬레이션 등에서 계속 쓰입니다.

---

## 🔨 따라하기

> 아래 코드는 모두 [GlowScript](https://glowscript.org)에서 바로 실행할 수 있습니다. 새 프로그램을 만들고 복사-붙여넣기 하세요!

### Step 1: 위치 벡터를 화살표로 그리기

원점에서 두 위치까지 화살표(arrow)를 그려봅시다.

```python
GlowScript 3.2 VPython

# 원점 표시용 작은 구
origin_dot = sphere(pos=vec(0,0,0), radius=0.15, color=color.white)

# 벡터 A: 원점 → (3, 0, 0)
vecA = vec(3, 0, 0)
arrowA = arrow(pos=vec(0,0,0), axis=vecA, color=color.red, shaftwidth=0.1)
label(pos=vecA, text='A (3,0,0)', yoffset=20)

# 벡터 B: 원점 → (0, 2, 0)
vecB = vec(0, 2, 0)
arrowB = arrow(pos=vec(0,0,0), axis=vecB, color=color.cyan, shaftwidth=0.1)
label(pos=vecB, text='B (0,2,0)', yoffset=20)
```

**실행 결과**: 검은 3D 공간에 흰 점(원점)이 보이고, 빨간 화살표가 오른쪽으로, 파란 화살표가 위쪽으로 뻗어 있습니다. 마우스 오른쪽 버튼으로 드래그하면 3D 공간을 회전시킬 수 있어요! 🎮

---

### Step 2: 벡터 덧셈 시각화

A + B의 결과를 노란 화살표로 그려봅시다.

```python
# 벡터 합: A + B
vecSum = vecA + vecB               # vec(3,2,0) — 성분끼리 더하기!
arrowSum = arrow(pos=vec(0,0,0), axis=vecSum, color=color.yellow, shaftwidth=0.1)
label(pos=vecSum, text='A+B (3,2,0)', yoffset=20)
```

**실행 결과**: 노란 화살표가 빨간 화살표와 파란 화살표의 "대각선"을 그리며 `(3, 2, 0)` 위치를 가리킵니다. 이것이 바로 **평행사변형 법칙**이에요!

---

### Step 3: 벡터 뺄셈 — 상대 위치 구하기

이번에는 두 객체 사이의 관계를 구해봅시다.

```python
# 구 두 개 배치
sphereA = sphere(pos=vec(3, 0, 0), radius=0.3, color=color.red)
sphereB = sphere(pos=vec(0, 2, 0), radius=0.3, color=color.cyan)

# A에서 B로 향하는 벡터: B.pos - A.pos
vecAtoB = sphereB.pos - sphereA.pos   # vec(-3, 2, 0)
arrowAtoB = arrow(pos=sphereA.pos, axis=vecAtoB, color=color.green, shaftwidth=0.1)
label(pos=sphereA.pos + vecAtoB/2, text='B - A', yoffset=20)
```

**실행 결과**: 빨간 구에서 파란 구를 향해 초록 화살표가 뻗어 나갑니다. 이 화살표의 의미는 "빨간 구 입장에서 파란 구는 왼쪽으로 3, 위로 2만큼 떨어져 있다"는 것!

---

### Step 4: 거리 계산 — mag() 함수

벡터의 **크기(magnitude)**가 곧 두 점 사이의 **거리**입니다.

```python
# 두 구 사이 거리 계산
distance = mag(vecAtoB)   # sqrt((-3)**2 + 2**2 + 0**2) = sqrt(13)
print("A→B 벡터:", vecAtoB)
print("두 구 사이 거리:", distance)
```

**실행 결과**:
```
A→B 벡터: <-3, 2, 0>
두 구 사이 거리: 3.60555
```

> ✏️ **손계산 검증**: $\sqrt{(-3)^2 + 2^2 + 0^2} = \sqrt{9+4} = \sqrt{13} \approx 3.606$ — 코드 결과와 일치! AI가 틀리지 않았는지 이렇게 직접 확인하는 습관이 중요합니다.

---

### Step 5: 🤖 AI에게 수정 요청해보기 (Vibe Coding)

코드를 완전히 처음부터 작성할 필요는 없습니다. 위 코드를 AI에게 보여주고 이렇게 요청해보세요:

- *"sphereB의 위치를 `(2, 3, 1)`로 바꾸고, 거리도 다시 계산해줘"*
- *"화살표 색깔을 모두 주황색으로 바꿔줘"*
- *"세 번째 구 sphereC를 `(-1, 1, 2)`에 추가하고, A에서 C까지의 화살표도 그려줘"*

핵심은 **"내가 원하는 결과를 명확히 설명하는 것"**입니다. 코드를 외우는 것보다, 논리 구조를 이해하고 AI와 대화하는 능력이 더 중요해요! 💬

---

## 📝 전체 코드

아래 코드를 GlowScript에 복사하면 한 번에 실행됩니다.

```python
GlowScript 3.2 VPython

# === 1. 원점 표시 ===
origin_dot = sphere(pos=vec(0,0,0), radius=0.15, color=color.white)

# === 2. 위치 벡터 A, B ===
vecA = vec(3, 0, 0)
vecB = vec(0, 2, 0)

arrowA = arrow(pos=vec(0,0,0), axis=vecA, color=color.red, shaftwidth=0.1)
arrowB = arrow(pos=vec(0,0,0), axis=vecB, color=color.cyan, shaftwidth=0.1)
label(pos=vecA, text='A (3,0,0)', yoffset=20)
label(pos=vecB, text='B (0,2,0)', yoffset=20)

# === 3. 벡터 덧셈 ===
vecSum = vecA + vecB
arrowSum = arrow(pos=vec(0,0,0), axis=vecSum, color=color.yellow, shaftwidth=0.1)
label(pos=vecSum, text='A+B (3,2,0)', yoffset=20)

# === 4. 구 배치 + 벡터 뺄셈 ===
sphereA = sphere(pos=vecA, radius=0.3, color=color.red)
sphereB = sphere(pos=vecB, radius=0.3, color=color.cyan)

vecAtoB = sphereB.pos - sphereA.pos    # A에서 B로 향하는 벡터
arrowAtoB = arrow(pos=sphereA.pos, axis=vecAtoB, color=color.green, shaftwidth=0.1)
label(pos=sphereA.pos + vecAtoB/2, text='B-A', yoffset=20)

# === 5. 거리 계산 ===
distance = mag(vecAtoB)
print("A→B 벡터:", vecAtoB)
print("두 구 사이 거리:", distance)
```

---

## ⚠️ 주의할 점

1. **`vec`과 숫자를 혼동하지 마세요!** `pos=3`은 오류입니다. 반드시 `pos=vec(3,0,0)`처럼 세 성분 모두 적어야 합니다.
2. **뺄셈 순서가 중요합니다!** `B - A`는 "A→B 방향"이고, `A - B`는 정반대인 "B→A 방향"입니다. 화살표가 반대로 그려졌다면 순서를 확인하세요.

---

## ✅ 점검하기

**1.** `vec(1, 4, 0) + vec(2, -1, 3)`의 결과는?
<details><summary>정답 확인</summary>
<code>vec(3, 3, 3)</code> — 각 성분끼리 더합니다: (1+2, 4+(-1), 0+3)
</details>

**2.** 객체 A가 `vec(5, 0, 0)`, 객체 B가 `vec(2, 4, 0)`에 있을 때, A에서 B로 향하는 벡터와 거리는?
<details><summary>정답 확인</summary>
벡터: <code>B.pos - A.pos = vec(-3, 4, 0)</code><br>
거리: <code>mag(vec(-3,4,0)) = sqrt(9+16) = sqrt(25) = 5.0</code>
</details>

**3.** 다음 중 벡터가 아닌 것은? ① 속력 60km/h ② 원점에서 (3,2,0)까지의 화살표 ③ 북쪽으로 5m 이동
<details><summary>정답 확인</summary>
① 속력 60km/h — 크기만 있고 방향이 없으므로 <strong>스칼라</strong>입니다. ②와 ③은 방향이 있으므로 벡터!
</details>

---

## 🏆 Mini Challenge

**"삼각형 꼭짓점 잇기"** 🔺

세 점 P1 `(0,0,0)`, P2 `(4,0,0)`, P3 `(2,3,0)`을 구(sphere)로 표시하고, 세 변을 화살표(arrow)로 연결해보세요. 그리고 가장 긴 변의 길이를 `mag()`로 출력해보세요!

> 🤖 **AI 활용 팁**: "세 점을 잇는 삼각형을 GlowScript arrow로 그리는 코드를 작성해줘"라고 요청한 뒤, 각 변의 길이를 직접 손계산으로 검증해보세요.

---

## 🔗 다음 장 미리보기

이번 장에서 배운 **위치 벡터**는 "객체가 **어디에** 있는지"를 알려줬습니다. 다음 장에서는 **속도 벡터**가 등장합니다. 속도 벡터는 "객체가 **어디로, 얼마나 빠르게** 움직이는지"를 표현하죠.

핵심 공식 하나만 미리 살짝 보여드리면:

> **새 위치 = 현재 위치 + 속도 × 시간**
> `ball.pos = ball.pos + ball.velocity * dt`

위치 벡터에 속도 벡터를 계속 더하면? 공이 움직입니다! 🚀 다음 장에서 직접 공을 날려봅시다.