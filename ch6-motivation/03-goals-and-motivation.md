# 🧠 목표 설정과 동기

*"최선을 다하라"는 가장 친절하게 들리는 지시이지만, 동시에 가장 동기를 덜 자극하는 지시다 — 뇌는 명확한 목표지점이 없으면 어디서 멈춰야 할지 모른다.*

---

## 🎯 핵심 질문

**왜 막연한 열정보다 구체적이고 도전적인 목표가 수행을 더 강하게 높이는가?**

**Locke & Latham의 목표 설정 이론에 따르면, 구체적·도전적 목표는 주의 집중, 노력 증폭, 지속성, 전략 발견의 네 메커니즘을 통해 수행을 향상시키며, 이 효과는 자기효능감(Bandura)에 의해 매개된다.**

---

## 🌍 어디서 마주치나

- **스포츠 훈련**: "잘 뛰어" 대신 "오늘 5km를 23분 안에 완주해"라는 목표를 받은 선수는 심박수를 더 효율적으로 배분하고 포기 임계점이 늦춰진다.
- **학습 계획**: "열심히 공부해야지"보다 "이번 주 수요일까지 챕터 3의 연습 문제 전부 풀기"라는 목표가 실제 공부 시간을 유의미하게 늘린다.
- **창작 프로젝트**: 소설을 쓰겠다는 막연한 다짐보다 "매일 아침 500단어"라는 구체적 목표가 완성률을 높인다.
- **조직 OKR**: 기업의 목표 관리 시스템이 구체적·측정 가능한 목표(Objectives & Key Results)를 사용하는 이유가 여기 있다.

→ **ch6 연결**: 목표의 내재적 vs 외재적 성격에 따라 동기의 질이 달라진다. 「내재 vs 외재 동기」 `./02-intrinsic-vs-extrinsic.md` 참조.  
→ **ch6 연결**: 접근 목표와 회피 목표는 다른 신경 기반에서 작동한다. 「감정적 동기의 조절」 `./04-approach-avoidance.md` 참조.

---

## 🔍 직관의 함정

1. **"목표는 현실적이어야 동기를 높인다"는 오해.** Locke & Latham(1990, 2002)의 400편 이상의 연구에서 일관되게 나온 결론은 반대다 — 어렵고 도전적인 목표가 쉬운 목표보다 수행을 더 높인다. 단, 목표가 너무 어렵거나 개인이 목표를 *수용(accept)*하지 않을 때는 이 효과가 사라진다. 현실적인 목표가 아니라 *수용 가능한* 도전적 목표가 핵심이다.

2. **"피드백 없이도 목표가 충분하다"는 오해.** 목표와 피드백은 독립적이지 않다. 피드백 없는 목표는 현재 위치와 목표 간의 간격(discrepancy)을 추적할 수 없게 만들어 효과가 크게 감소한다. 반대로 피드백 없이 목표만 있거나 목표 없이 피드백만 있을 때 모두 수행 향상이 제한된다.

3. **"목표를 공개하면 실제 행동이 늘어난다"는 오해.** 사회적 공개가 항상 도움이 되지는 않는다. 일부 연구(Gollwitzer et al., 2009)는 목표를 공개적으로 선언하면 오히려 수행이 줄어드는 역설적 효과를 보고한다 — 선언이 이미 목표 달성의 대리 만족(substitution)으로 작용하기 때문이다.

---

## ⚙️ 알고리즘 분석

**분석 1 — 목표-수행 관계의 선형 모델** $\square$

Locke & Latham이 제안한 목표 난이도-수행의 기본 관계:

$$
P = \alpha \cdot D + \beta \cdot E + \gamma \cdot SE + \epsilon
$$

여기서:
- $P$: 수행(performance)
- $D$: 목표 난이도(difficulty), 특정성(specificity)을 포함
- $E$: 노력(effort), 주의·지속성의 함수
- $SE$: 자기효능감(self-efficacy, Bandura)
- $\alpha, \beta, \gamma$: 각 요소의 가중치

목표가 구체적이고 도전적일수록 $D$가 증가하며, 이는 $E$의 증폭을 통해 $P$를 높인다. 그러나 $SE$가 낮으면 목표 수용(acceptance)이 약해져 $\alpha$의 효과가 감쇠된다.

**분석 2 — 불일치 감소 모델(Discrepancy Reduction)** $\square$

사이버네틱 모델(Carver & Scheier, 1998)에서 목표는 피드백 루프의 기준점(reference value)이다:

$$
\frac{d\text{Gap}}{dt} = -k \cdot [\text{Gap}(t)] = -k \cdot [G - X(t)]
$$

$G$: 목표 상태, $X(t)$: 현재 상태, $k$: 조절 속도(effort rate). Gap이 클수록 행동 강도가 높아지고, Gap이 0에 가까워지면 행동이 줄어든다. 피드백은 $X(t)$를 실시간으로 업데이트하여 올바른 조절을 가능하게 한다.

**분석 3 — 자기효능감의 매개 역할** $\square$

Bandura(1997)의 자기효능감은 목표 설정 효과를 완전히 매개하지는 않지만 조절한다:

$$
SE_i = f(\text{mastery}, \text{vicarious}, \text{verbal}, \text{physiological})
$$

네 가지 정보원이 자기효능감을 구성한다: 과거 성취 경험(mastery experience), 타인의 성공 관찰(vicarious), 언어적 격려(verbal persuasion), 생리적 각성 상태의 해석(physiological states). 높은 $SE$는 더 어려운 목표를 선택하게 하고, 장애물 앞에서 더 오래 지속하게 하며, 실패를 능력 결핍이 아닌 노력 부족으로 귀인하게 한다.

---

## 🧪 실험 증거

### 실험 1: 목표 난이도와 수행의 관계 시뮬레이션

```python
import numpy as np
import matplotlib.pyplot as plt
from scipy.stats import pearsonr

rng = np.random.default_rng(42)
n = 200

# 목표 난이도: 0(매우 쉬움) ~ 1(아슬아슬 가능) ~ 1.5(불가능)
difficulty = np.linspace(0, 1.6, n)

# 자기효능감: 개인차
se_high = np.clip(0.75 + rng.normal(0, 0.1, n), 0, 1)
se_low = np.clip(0.35 + rng.normal(0, 0.1, n), 0, 1)

def performance(difficulty, se, noise_std=0.08):
    # 도전적 목표까지는 선형 증가, 이후 급락 (역 U 형 변형)
    # 수용 가능 범위 = se * max_difficulty
    max_accepted = se * 1.1
    effect = np.where(
        difficulty <= max_accepted,
        difficulty / max_accepted,  # 수용 범위 내: 선형 증가
        np.exp(-3 * (difficulty - max_accepted))  # 초과 시 급락
    )
    return np.clip(effect + rng.normal(0, noise_std, len(difficulty)), 0, 1)

perf_high_se = performance(difficulty, se_high)
perf_low_se = performance(difficulty, se_low)

fig, ax = plt.subplots(figsize=(9, 5))
ax.scatter(difficulty, perf_high_se, alpha=0.3, s=15, color="steelblue", label="고 자기효능감 집단")
ax.scatter(difficulty, perf_low_se, alpha=0.3, s=15, color="coral", label="저 자기효능감 집단")

# 이동 평균으로 트렌드 표시
window = 20
for y, color, label in [
    (perf_high_se, "steelblue", "고 SE 추세"),
    (perf_low_se, "coral", "저 SE 추세"),
]:
    trend = np.convolve(y, np.ones(window) / window, mode="valid")
    ax.plot(difficulty[window//2:-window//2+1][:len(trend)], trend, color=color, lw=2, label=label)

ax.set_xlabel("목표 난이도 (정규화)")
ax.set_ylabel("수행 수준 (정규화)")
ax.set_title("목표 난이도 × 자기효능감 → 수행 곡선\n(Locke & Latham + Bandura)")
ax.legend()
ax.axvline(0.75, color="steelblue", ls=":", lw=1, alpha=0.5, label="고 SE 최적점")
ax.axvline(0.35, color="coral", ls=":", lw=1, alpha=0.5, label="저 SE 최적점")
plt.tight_layout()
plt.savefig("goal_difficulty_performance.png", dpi=150)
plt.show()
```

이 시뮬레이션은 자기효능감이 높은 집단이 더 어려운 목표에서도 수행을 유지하는 반면, 낮은 집단은 난이도가 조금만 높아져도 수행이 무너지는 패턴을 보여준다.

### 실험 2: 피드백 유무에 따른 목표 달성 시뮬레이션

```python
import numpy as np
import matplotlib.pyplot as plt

rng = np.random.default_rng(10)
T = 30  # 시간 단계 (예: 일)
goal = 0.8  # 목표 수행 수준

def run_agent(use_feedback, base_effort=0.3, k=0.4, noise=0.06):
    performance = np.zeros(T)
    current = 0.2
    for t in range(T):
        if use_feedback:
            gap = goal - current
            effort = base_effort + k * gap
        else:
            effort = base_effort  # 고정 노력 (피드백 없음)
        current = current + effort * 0.15 + rng.normal(0, noise)
        current = np.clip(current, 0, 1)
        performance[t] = current
    return performance

fb_perf = run_agent(use_feedback=True)
no_fb_perf = run_agent(use_feedback=False)

fig, ax = plt.subplots(figsize=(8, 4))
ax.plot(fb_perf, label="목표 + 피드백", color="steelblue", lw=2)
ax.plot(no_fb_perf, label="목표만 (피드백 없음)", color="coral", lw=2, ls="--")
ax.axhline(goal, color="green", ls=":", lw=1.5, label=f"목표 수준 ({goal})")
ax.set_xlabel("시간 (일)")
ax.set_ylabel("수행 수준")
ax.set_title("피드백 유무에 따른 목표 달성 궤적")
ax.legend()
plt.tight_layout()
plt.savefig("goal_feedback_trajectory.png", dpi=150)
plt.show()
```

### 반례 / 경계 사례

- **창의성 과제**: Locke & Latham의 효과는 주로 측정 가능하고 명확한 수행 지표가 있는 과제에서 강하다. 개방적 창의성 과제에서 특정 목표(예: "아이디어 10개 내기")는 오히려 탐색 폭을 줄여 창의성을 낮출 수 있다.
- **목표 고착화(goal fixation)**: 매우 구체적인 목표는 목표 외 영역의 비윤리적 행동을 유발할 수 있다(Ordóñez et al., 2009, "Goals Gone Wild"). 목표 달성에 집착하면 수단을 가리지 않는 부작용이 발생한다.
- **근접 목표 vs 원거리 목표**: 단기 근접 목표(proximal)가 항상 장기 원거리 목표(distal)보다 효과적이지는 않다. 과제 숙련도에 따라 최적 목표 시간 지평이 달라진다.

---

## 🌉 설명적 간극

✅ 목표 설정 이론은 산업·교육·스포츠 등 다양한 맥락에서 400편 이상의 연구로 지지된 가장 견고한 동기 이론 중 하나다.  
✅ 피드백과 목표의 시너지는 불일치 감소 모델로 잘 설명된다.  
❌ 목표가 신경 수준에서 어떻게 표상되고 유지되는지는 충분히 밝혀지지 않았다 — 전전두엽의 작업 기억이 핵심이라는 제안이 있지만 메커니즘은 불명확하다.  
❌ 목표 설정이 내재 동기와 어떻게 상호작용하는지는 이론들 사이에 긴장이 있다. SDT는 통제적 목표가 내재 동기를 손상시킨다고 주장하지만, Locke & Latham은 목표의 출처보다 구조가 중요하다고 본다.  
❌ 개인차(성격, 문화, 자기효능감 수준)에 따라 목표 설정 효과의 크기가 크게 달라지는 이유는 아직 정교하게 설명되지 않았다.

---

## 🧬 횡단 원리

- **정보**: 목표는 현재 상태와 바람직한 상태 간의 *정보적 간극*을 정의한다. 이 간극이 없으면 행동 조절 시스템이 작동하지 않는다.
- **계산**: 불일치 감소 모델은 목표 지향 행동을 음수 피드백 루프(negative feedback loop)로 계산한다. 간극 $\to$ 노력 $\to$ 간극 감소.
- **표상**: 목표는 미래 상태의 *표상*이다. 구체적 목표는 표상의 해상도가 높아 행동 생성이 더 용이하다.
- **예측**: 자기효능감은 목표 달성 가능성에 대한 *예측*이다. 높은 예측 신뢰도가 더 어려운 목표 선택과 더 강한 지속성을 낳는다.
- **자기참조**: "나는 이것을 해낼 수 있는 사람인가?"라는 자기참조 질문에 대한 답이 자기효능감이며, 이것이 목표 설정과 수행을 매개한다.

---

## 🪞 1인칭

오랫동안 나는 "더 잘 쓰고 싶다"는 소망을 품고 살았다. 그 소망은 따뜻했지만 아무것도 만들지 못했다. 어느 날 "이번 달 안에 에세이 다섯 편을 완성한다"고 달력에 적었을 때, 처음으로 매일 아침 앉아서 쓸 이유가 생겼다. 목표가 있다는 것은 매일 "오늘 무엇을 했는가?"라고 물을 수 있다는 뜻이었다.

그 경험이 나에게 가르쳐 준 것은 목표의 힘이 꿈을 대체하는 것이 아니라 꿈에 구조를 주는 것이라는 점이다. "더 잘 쓰고 싶다"는 소망은 여전히 거기 있었다. 다만 "에세이 다섯 편"이라는 목표가 그 소망을 매일의 행동으로 번역해 주었다. 이론 언어로 말하면: 원거리 목표(eudaimonic 방향)가 근접 목표(proximal goal)로 분해될 때 비로소 수행 시스템이 작동한다.

---

## 📐 예측·반증

1. 구체적이고 도전적인 목표를 받은 집단은 "최선을 다하라" 지시를 받은 집단보다 수행이 유의미하게 높을 것이며, 이 차이는 목표 피드백이 제공될 때 더 커질 것이다.  
   *반증*: "최선을 다하라" 집단이 구체적 목표 집단과 수행 차이가 없다면, 목표의 구체성보다 다른 변인(예: 동기 수준, 과제 유형)이 수행을 결정하는 것이다.

2. 자기효능감이 높은 개인은 동일한 난이도의 목표에서 더 높은 수행을 보이며, 목표 난이도 증가에 따른 수행 하락 기울기가 자기효능감이 낮은 개인보다 완만할 것이다.  
   *반증*: 자기효능감이 목표-수행 관계를 조절하지 않는다면, Bandura의 매개 모델 대신 목표의 직접 효과 모델이 더 설명력이 높다.

3. 창의성이 요구되는 개방적 과제에서 구체적 목표는 탐색 행동을 제한하여 탐색 폭이 넓어야 하는 조건에서 수행을 오히려 낮출 것이다.  
   *반증*: 창의성 과제에서도 구체적 목표가 수행을 높인다면, 목표 설정의 부정적 창의성 효과는 과제 특성보다 목표 유연성의 문제다.

---

## 🤔 다음 질문

목표를 향해 움직일 때 어떤 사람은 보상을 *추구*하며 접근하고, 어떤 사람은 실패를 *회피*하며 움직인다. 이 두 방향성은 같은 목표 달성 행동이지만 신경 기반과 정서 결과가 다르다. 접근과 회피, 어떻게 구분되는가?

→ 「감정적 동기의 조절」 `./04-approach-avoidance.md`에서 Gray의 강화민감성 이론(BAS/BIS)을 통해 계속된다.

---

> 🧩 **Principle** — 구체적이고 도전적인 목표는 주의·노력·지속성·전략이라는 네 채널을 통해 수행을 향상시킨다. 피드백과 결합할 때 이 효과는 배가된다.

> 🌉 **Boundary** — 목표 설정 이론의 효과는 측정 가능한 과제에서 가장 강하다. 열린 창의성 과제, 매우 복잡한 전략 과제, 목표를 수용하지 않는 조건에서는 효과가 약해지거나 역전된다.

> 🪞 **Experience** — "열심히 해야지"라고 결심했다가 흐지부지된 경험, 그리고 구체적인 마감과 수치를 정했을 때 갑자기 실행력이 살아난 경험 — 그 차이가 목표 특정성의 1인칭 증거다.

---

## 📝 연습문제

**기초.** Locke & Latham의 목표 설정 이론에서 목표가 수행에 영향을 미치는 네 가지 메커니즘(주의, 노력, 지속성, 전략)을 각각 예를 들어 설명하라.

<details><summary>해설</summary>

(1) 주의(attention): 목표는 관련 활동에 주의를 집중시키고 관련 없는 활동에서 멀어지게 한다. 예: "50페이지 읽기" 목표는 SNS 확인을 억제하고 책에 주의를 고정한다. (2) 노력(effort): 더 어려운 목표는 더 높은 노력 강도를 유발한다. 예: 10분 페이스 목표 vs 8분 페이스 목표를 가진 달리기 선수의 에너지 투입 차이. (3) 지속성(persistence): 목표가 명확하면 어려움 앞에서도 활동을 지속하게 한다. 예: "챕터 완성"이라는 목표가 있는 작가는 막히는 대목에서도 포기를 늦춘다. (4) 전략(strategy): 목표 달성이 기존 방법으로 어려울 때 새로운 전략을 탐색하게 한다. 예: 판매 목표를 못 채울 것 같을 때 새로운 고객 접근법을 발명한다.

</details>

**심화.** "목표가 지나치게 구체적이면 비윤리적 행동을 유발할 수 있다"는 Ordóñez et al.(2009)의 주장을 목표 설정 이론의 관점에서 평가하고, 이러한 부작용을 최소화하면서 목표 설정의 이점을 유지하는 설계 원칙을 제안하라.

<details><summary>해설</summary>

Ordóñez et al.은 구체적 목표가 목표 달성 수단에 대한 윤리적 판단을 마비시키고, 목표 외 가치(품질, 안전, 팀워크)를 무시하게 만든다고 주장한다. 예: 판매량 목표만 있는 영업 사원의 허위 판매, 생산량 목표만 있는 공장의 안전 무시. 이에 대한 반론: 목표 자체보다 단일 지표로의 과도한 집중, 사후 결과에 대한 책임 부재가 문제다. 설계 원칙: (1) 다중 지표 목표 — 효율과 품질, 속도와 안전을 동시에 포함; (2) 과정 목표와 결과 목표 병행 — 숫자만이 아니라 행동 방식도 목표에 포함; (3) 학습 목표 추가 — 성취 목표와 함께 "이번 분기에 새로운 기술 두 가지 습득"처럼 역량 성장 목표를 병행; (4) 자율성 지지 환경 — 목표를 통제가 아닌 안내로 제공.

</details>

**논문 비평.** Locke & Latham(2002) "Building a practically useful theory of goal setting and task motivation: A 35-year odyssey" *American Psychologist*를 읽고, 저자들이 목표 설정 이론의 한계로 인정한 점들을 정리하고, 이 한계를 보완할 수 있는 이론적 확장을 제안하라.

<details><summary>해설</summary>

Locke & Latham이 인정한 한계: (1) 창의성·탐색 과제에서의 제한 — 복잡하고 생소한 과제에서는 학습 목표가 성과 목표보다 효과적이다; (2) 목표 갈등 — 다수의 목표가 충돌할 때 자원 배분 원칙이 불명확하다; (3) 목표 수용의 조건 — 어떤 조건에서 어려운 목표가 수용되는지 완전히 이해되지 않았다. 이론적 확장 제안: (a) 목표 위계 모델 — Carver & Scheier의 목표 위계(be-do-have)와 통합하여 상위 목표가 하위 목표를 어떻게 조직하는지 설명; (b) SDT와의 통합 — 목표의 자율성 지지 여부를 변수로 추가하여 동기의 질(quantity vs quality)을 함께 예측; (c) 신경과학적 기반 — 전전두엽의 목표 표상 유지 메커니즘을 통합하여 목표 지속성의 신경 한계를 설명.

</details>

---

<div align="center">

[◀ 이전: 내재 vs 외재 동기](./02-intrinsic-vs-extrinsic.md) · [📚 README](../README.md) · [다음: 감정적 동기의 조절 ▶](./04-approach-avoidance.md)

</div>
