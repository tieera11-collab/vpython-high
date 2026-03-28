# 프로젝트 발표 — 시연, 동료 피드백, 회고

**Part 4**: 4주차 — 팀 프로젝트 기획 + 고도화 + 발표 | ⏱️ 50분

---

## 🎯 이 장에서 배우는 것

- [ ] 팀 프로젝트의 핵심 기능과 프롬프트 전략을 5분 이내로 발표·시연할 수 있다
- [ ] 동료 피드백과 회고를 통해 4주간의 프롬프트 리터러시 성장을 인식할 수 있다

---

## 📚 핵심 개념

### 개념 1: 프로젝트 시연과 프롬프트 전략 발표

1. **비유로 시작**: "발표는 마치 요리 경연 대회의 최종 시식과 같아요. 완성된 요리(시뮬레이션)를 보여주는 것도 중요하지만, **어떤 레시피(프롬프트)로 만들었는지** 설명하는 것이 핵심이에요."

2. **정확한 정의**: 프로젝트 시연이란 완성된 VPython 시뮬레이션을 실행하며 핵심 기능을 보여주는 것이고, **프롬프트 전략 발표**란 AI에게 어떤 순서와 방식으로 요청했는지 그 과정을 공유하는 것입니다.

3. **예시로 확인**: "중력 시뮬레이션을 만들어주세요"라는 한 줄 프롬프트와, "질량이 다른 두 행성이 만유인력으로 상호작용하며 타원 궤도를 그리는 시뮬레이션을 만들어주세요. `dt=0.001`로 설정하고, 궤적을 `make_trail`로 표시해주세요"라는 구체적 프롬프트는 **결과물의 완성도가 완전히 달라집니다**.

### 개념 2: 동료 피드백과 학습 회고

1. **비유로 시작**: "동료 피드백은 마치 거울과 같아요. 내가 보지 못한 나의 강점과 개선점을 다른 사람의 시선으로 발견할 수 있죠."

2. **정확한 정의**: 동료 피드백이란 다른 팀의 발표를 **'프롬프트→결과물'의 관점**에서 관찰하고 건설적 의견을 제공하는 활동입니다. 학습 회고란 4주간의 성장 과정을 되돌아보며 배운 점을 정리하는 것입니다.

3. **예시로 확인**: "저 팀은 충돌 효과가 정말 사실적인데, AI에게 `운동량 보존 법칙을 적용한 탄성 충돌`이라고 물리 용어를 정확히 넣었기 때문이군요!" — 이것이 프롬프트 관점의 피드백입니다.

---

## 🔨 따라하기: 발표 준비부터 회고까지

### Step 1: 발표 평가 기준 확인하기

발표 전, 평가 기준을 코드처럼 구조화해서 이해합시다.

```python
# GlowScript 3.2 VPython
# 발표 평가 기준을 시각적으로 표현하는 대시보드

scene = canvas(title="🏆 프로젝트 발표 평가 기준", width=600, height=400)

# 평가 항목 4가지를 3D 막대로 표현
categories = ["창의성", "물리개념", "프롬프트전략", "완성도"]
colors = [color.cyan, color.yellow, color.magenta, color.green]
max_score = 25  # 각 항목 25점, 총 100점

for i in range(4):
    # 평가 항목별 막대 생성
    bar = box(pos=vector(-3 + i*2, 0, 0),
              size=vector(1, max_score/5, 1),  # 높이가 배점을 나타냄
              color=colors[i])
    # 항목 이름 라벨
    label(pos=vector(-3 + i*2, -1.5, 0),
          text=categories[i] + "\n(25점)",
          height=12, box=False, color=colors[i])

label(pos=vector(0, 4, 0),
      text="각 항목 25점 × 4 = 총 100점",
      height=16, box=False, color=color.white)
```

**실행 결과**:
```
4개의 컬러 막대가 나란히 서 있고, 각각 "창의성(25점)", "물리개념(25점)",
"프롬프트전략(25점)", "완성도(25점)" 라벨이 표시됩니다.
```

**평가 기준 상세** 👇
- **창의성** — 주제 선정과 표현 방식의 독창성
- **물리 개념 활용도** — 물리 법칙이 정확하게 구현되었는가
- **프롬프트 전략** — AI에게 어떤 방식으로 요청했고, 어떻게 개선했는가
- **완성도** — 시뮬레이션이 오류 없이 잘 동작하는가

### Step 2: 발표 타이머 만들기 (5분 = 3분 시연 + 2분 설명)

```python
# GlowScript 3.2 VPython
# 팀 발표용 5분 타이머

scene = canvas(title="⏱️ 발표 타이머", width=500, height=300, background=vector(0.1,0.1,0.2))

# 타이머 표시
timer_label = label(pos=vector(0, 1, 0), text="5:00",
                    height=40, box=False, color=color.white)
phase_label = label(pos=vector(0, -1, 0), text="🎮 시연 시간 (3분)",
                    height=20, box=False, color=color.cyan)
status_label = label(pos=vector(0, -2.5, 0), text="▶ 시작하려면 기다리세요",
                     height=14, box=False, color=color.gray(0.6))

total_seconds = 300  # 5분 = 300초
demo_time = 180      # 시연 3분 = 180초

for t in range(total_seconds, -1, -1):
    rate(1)  # 1초에 1번 업데이트
    minutes = t // 60
    seconds = t % 60
    timer_label.text = str(minutes) + ":" + str(seconds).zfill(2)

    if t > demo_time:  # 시연 구간
        phase_label.text = "🎮 시연 시간"
        phase_label.color = color.cyan
    elif t > 0:        # 프롬프트 전략 설명 구간
        phase_label.text = "💡 프롬프트 전략 설명"
        phase_label.color = color.yellow
    else:              # 종료
        phase_label.text = "⏰ 발표 종료!"
        phase_label.color = color.red
        timer_label.color = color.red
```

**실행 결과**:
```
5:00부터 카운트다운이 시작됩니다.
3분이 남으면 "💡 프롬프트 전략 설명"으로 전환되고,
0:00이 되면 "⏰ 발표 종료!"가 표시됩니다.
```

> 🤖 **AI 활용 팁**: "타이머에 경고음 대신 배경색이 빨간색으로 바뀌는 효과를 추가해줘"라고 AI에게 요청해보세요!

### Step 3: 동료 피드백 시트 작성하기

발표를 들으며 아래 구조로 피드백을 작성합니다. 코드로 피드백 템플릿을 만들어봅시다.

```python
# GlowScript 3.2 VPython
# 동료 피드백 시각화 — 팀별 점수를 실시간으로 입력한다고 가정

scene = canvas(title="📝 동료 피드백 대시보드", width=600, height=400)

# 예시: A팀에 대한 피드백 점수 (각 25점 만점)
team_name = "A팀: 태양계 시뮬레이션"
scores = {
    "창의성": 22,
    "물리개념": 24,
    "프롬프트전략": 20,
    "완성도": 23
}

# 점수를 3D 막대그래프로 표현
categories = list(scores.keys())
values = list(scores.values())
bar_colors = [color.cyan, color.yellow, color.magenta, color.green]

for i in range(4):
    height = values[i] / 5  # 스케일 조정
    bar = box(pos=vector(-3 + i*2, height/2, 0),
              size=vector(1.2, height, 1),
              color=bar_colors[i])
    # 점수 라벨
    label(pos=vector(-3 + i*2, height + 0.5, 0),
          text=str(values[i]) + "점",
          height=14, box=False, color=bar_colors[i])
    label(pos=vector(-3 + i*2, -1, 0),
          text=categories[i],
          height=11, box=False, color=color.white)

total = sum(values)
label(pos=vector(0, 6.5, 0),
      text=team_name + " | 총점: " + str(total) + "/100",
      height=16, box=False, color=color.white)
```

**실행 결과**:
```
"A팀: 태양계 시뮬레이션 | 총점: 89/100"이 상단에 표시되고,
4개의 막대가 각 항목별 점수 높이만큼 올라가 있습니다.
```

**피드백 작성 가이드** 🔍
- **관찰**: "저 팀의 행성 궤도가 타원형으로 자연스러웠다"
- **프롬프트 분석**: "만유인력 공식을 프롬프트에 명시한 것이 핵심이었을 것"
- **제안**: "행성 크기를 질량에 비례하게 하면 더 직관적일 것"

### Step 4: 4주 성장 과정 회고하기

```mermaid
graph LR
    W1["🗓️ 1주차<br/>일상 언어 프롬프트<br/>'공 떨어지는 거 만들어줘'"]
    W2["🗓️ 2주차<br/>구조화 프롬프트<br/>'중력가속도 9.8 적용한<br/>자유낙하 시뮬레이션'"]
    W3["🗓️ 3주차<br/>반복 개선 프롬프트<br/>'공기저항 추가하고<br/>그래프도 함께 표시'"]
    W4["🗓️ 4주차<br/>설계 수준 프롬프트<br/>'질량·초기속도·각도를<br/>매개변수로 받는<br/>포물선 운동 시뮬레이션'"]

    W1 -->|개념 학습| W2
    W2 -->|응용 실습| W3
    W3 -->|팀 프로젝트| W4

    style W1 fill:#ff6b6b,color:#fff
    style W2 fill:#ffa502,color:#fff
    style W3 fill:#2ed573,color:#fff
    style W4 fill:#1e90ff,color:#fff
```

### Step 5: 나의 프롬프트 리터러시 성장 일지 작성

```python
# GlowScript 3.2 VPython
# 4주 성장을 시각적으로 표현하는 성장 그래프

scene = canvas(title="📈 나의 프롬프트 리터러시 성장 곡선",
               width=600, height=400, background=vector(0.05,0.05,0.15))

# 4주간의 성장 점수 (자기 평가, 각 10점 만점)
weeks = [1, 2, 3, 4]
my_growth = [3, 5, 7, 9]  # 👈 자신의 점수로 바꿔보세요!

# 축 그리기
arrow(pos=vector(0, 0, 0), axis=vector(5, 0, 0), color=color.white, shaftwidth=0.05)
arrow(pos=vector(0, 0, 0), axis=vector(0, 5, 0), color=color.white, shaftwidth=0.05)
label(pos=vector(5.3, 0, 0), text="주차", height=12, box=False, color=color.white)
label(pos=vector(0, 5.3, 0), text="실력", height=12, box=False, color=color.white)

# 성장 곡선 그리기
prev_pos = None
growth_colors = [color.red, color.orange, color.green, color.cyan]

for i in range(4):
    x = weeks[i]
    y = my_growth[i] * 0.5  # 스케일 조정
    pt = sphere(pos=vector(x, y, 0), radius=0.15, color=growth_colors[i])
    label(pos=vector(x, y + 0.5, 0),
          text=str(weeks[i]) + "주차: " + str(my_growth[i]) + "점",
          height=11, box=False, color=growth_colors[i])
    if prev_pos:
        curve(pos=[prev_pos, vector(x, y, 0)], color=color.white)
    prev_pos = vector(x, y, 0)

label(pos=vector(2.5, -0.8, 0),
      text="🎉 일상 언어 → 설계 수준 프롬프트로 성장!",
      height=13, box=False, color=color.yellow)
```

**실행 결과**:
```
X축(주차)과 Y축(실력)이 있는 그래프에
4개의 점이 우상향 곡선으로 연결되어 있습니다.
각 점에는 "1주차: 3점", "2주차: 5점" 등의 라벨이 표시됩니다.
```

> 🤖 **AI 활용 팁**: "성장 곡선에 각 주차별로 내가 만든 프로젝트 이름을 라벨로 추가해줘"라고 AI에게 요청하면 더 의미 있는 회고 자료가 됩니다!

---

## 📝 전체 코드

```python
# GlowScript 3.2 VPython
# 프로젝트 발표 종합 대시보드 — 타이머 + 평가 시각화

scene = canvas(title="🏆 프로젝트 발표 대시보드", width=700, height=500,
               background=vector(0.05, 0.05, 0.15))

# === 평가 기준 막대그래프 ===
categories = ["창의성", "물리개념", "프롬프트전략", "완성도"]
sample_scores = [22, 24, 20, 23]  # 👈 실제 점수로 수정하세요
bar_colors = [color.cyan, color.yellow, color.magenta, color.green]

for i in range(4):
    h = sample_scores[i] / 5
    bar = box(pos=vector(-4 + i*2.5, h/2, 0),
              size=vector(1.5, h, 1),
              color=bar_colors[i], opacity=0.8)
    label(pos=vector(-4 + i*2.5, h + 0.5, 0),
          text=categories[i] + "\n" + str(sample_scores[i]) + "점",
          height=12, box=False, color=bar_colors[i])

total = sum(sample_scores)
label(pos=vector(0, 7, 0),
      text="총점: " + str(total) + " / 100",
      height=20, box=False, color=color.white)

# === 4주 성장 마커 ===
milestones = ["일상언어", "구조화", "반복개선", "설계수준"]
for i in range(4):
    sphere(pos=vector(-4 + i*2.5, -2, 0), radius=0.2,
           color=bar_colors[i])
    label(pos=vector(-4 + i*2.5, -3, 0),
          text=str(i+1) + "주차\n" + milestones[i],
          height=10, box=False, color=color.gray(0.7))
```

---

## ⚠️ 주의할 점

1. **시연 시 코드 전체를 읽지 마세요** — 핵심 프롬프트 2~3개와 그 결과물만 보여주는 것이 효과적입니다. "AI에게 이렇게 요청했더니 이런 결과가 나왔습니다"가 가장 좋은 발표 구조입니다.

2. **피드백은 '프롬프트 관점'을 잊지 마세요** — "멋있다/별로다"가 아니라, "어떤 프롬프트 때문에 저 효과가 가능했을까?"를 분석하는 것이 이 수업의 핵심입니다.

---

## ✅ 점검하기

**1. 좋은 프로젝트 발표의 핵심 두 가지는 무엇인가요?**
<details><summary>정답 확인</summary>
① 완성된 시뮬레이션의 시연(동작하는 결과물 보여주기)과 ② 프롬프트 전략 설명(AI에게 어떻게 요청하고 개선했는지 과정 공유)입니다.
</details>

**2. 1주차의 "공 떨어지는 거 만들어줘"와 4주차의 설계 수준 프롬프트는 어떤 차이가 있나요?**
<details><summary>정답 확인</summary>
1주차는 막연한 일상 언어였지만, 4주차는 물리 법칙, 매개변수(질량·속도·각도), 시각화 옵션(trail, graph)까지 구체적으로 명시하는 설계 수준의 프롬프트로 발전합니다. 구체적일수록 AI의 결과물 품질이 높아집니다.
</details>

**3. 동료 피드백에서 가장 중요한 관점은?**
<details><summary>정답 확인</summary>
"프롬프트 → 결과물" 관점입니다. 단순히 결과가 좋다/나쁘다가 아니라, 어떤 프롬프트 전략이 좋은 결과물을 만들었는지, 어떻게 개선하면 더 나아질 수 있는지를 분석하는 것이 핵심입니다.
</details>

---

## 🔗 마무리 — 그리고 새로운 시작 🚀

축하합니다! 🎉 4주간의 여정을 모두 완주했습니다.

여러분은 이제 **일상 언어로 막연히 요청하던 1주차의 자신**이 아닙니다. 물리 법칙을 이해하고, 그것을 AI에게 **정확한 설계 언어로 전달**하여 3D 시뮬레이션을 만들어낼 수 있는 사람이 되었습니다.

이 능력은 VPython에만 국한되지 않습니다. **문제를 구조화하고, AI와 효과적으로 소통하는 프롬프트 리터러시**는 앞으로 어떤 프로그래밍 도구를 만나더라도 여러분의 가장 강력한 무기가 될 것입니다. 💪

---

### 🏆 Mini Challenge: 나만의 프롬프트 포트폴리오 만들기

4주간 AI에게 보냈던 프롬프트 중 **가장 잘 작동한 프롬프트 3개**를 골라, 각각에 대해 아래를 정리해보세요:

- **프롬프트 원문**: 실제로 AI에게 보낸 텍스트
- **결과**: 어떤 시뮬레이션이 나왔는지
- **성공 이유**: 왜 이 프롬프트가 잘 작동했는지 한 줄 분석

이것이 바로 여러분의 **첫 번째 AI 활용 포트폴리오**입니다! 🌟