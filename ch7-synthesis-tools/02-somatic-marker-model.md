# 🧠 체성표지 의사결정 모델

*몸은 이미 알고 있다 — 전두엽이 계산을 끝내기 전에, 내장이 먼저 경고를 보낸다.*

## 🎯 핵심 질문

인간은 왜 복잡한 불확실 상황에서 비교적 빠르고 적응적인 결정을 내리는가? 순수 이성적 계산(기댓값 최대화)으로는 이 속도와 적응성이 불가능하다. Damasio(1994)의 체성표지 가설(Somatic Marker Hypothesis, SMH)은 다음을 주장한다:

**핵심 논지: 과거 결과와 연합된 신체 신호(체성표지, somatic marker)가 선택지를 사전 필터링함으로써, 의식적 추론의 탐색 공간을 축소하고 유리한 선택을 편향시킨다. 이 신호가 없을 때 — 복내측 전전두피질(vmPFC) 손상 시 — 학습은 실패하고 결정은 표류한다.**

## 🌍 어디서 마주치나

- 처음 보는 투자 제안서를 읽다가 "뭔가 이상하다"는 느낌이 든다. 아직 논리를 다 읽지 않았는데 몸이 먼저 신호한다 — 이것이 체성표지의 전형적 작동이다.
- 카지노 도박꾼이 "이 테이블이 오늘 안 좋다"는 직관을 따른다. 통계적으로 무근거하지만, 과거 손실 경험이 생리 각성으로 부호화되어 행동을 제약한다.
- 협상 자리에서 상대방의 특정 제스처를 보자마자 경계심이 솟구친다. 이전 비슷한 상황에서의 부정적 결과가 신체 반응으로 저장되어 있다.
- vmPFC 손상 환자 Elliot는 지능·언어·기억이 정상이었지만 직업·인간관계에서 연속 실패를 겪었다. 체성표지 없이 무한한 옵션을 동등하게 평가했기 때문이다.

→ **01** 「핵심 정동 공간」: 체성표지의 valence 신호는 정동 공간의 좌표로 표현된다.  
→ **03** 「내수용 예측」: 체성표지의 생리적 기반이 예측 오차 신호임을 보게 된다.

## 🔍 직관의 함정

1. **"직관은 이성의 반대다"** — SMH는 직관을 이성과 대립시키지 않는다. 체성표지는 과거 학습의 요약본이며, 이성적 추론이 더 빠르게 작동하도록 돕는 전처리기다. 감정과 이성은 분리된 시스템이 아니라 협력하는 층위다.

2. **"체성표지가 강할수록 더 좋은 결정을 한다"** — 체성표지는 학습된 편향이므로, 학습 환경이 결정 환경과 달라지면 오히려 방해가 된다. 과거 특정 패턴에 과잉 학습된 표지는 새로운 환경에서 비적응적이다(예: 트라우마 후 과잉 경계).

3. **"Iowa Gambling Task는 직관의 우월성을 증명한다"** — IGT는 체성표지의 *존재*를 지지하지, 무의식적 직관이 항상 의식적 추론을 이긴다는 주장을 지지하지 않는다. 정상 피험자도 명시적 학습이 가능하고, 맥락 설명을 들으면 더 빨리 학습한다.

## ⚙️ 알고리즘 분석

**분석 1: Iowa Gambling Task의 기댓값 구조** $\square$

4개 덱의 기댓값(expected value, EV)은 다음과 같다:

$$\text{EV}(\text{A}) = \text{EV}(\text{B}) = -\$25/\text{trial}, \quad \text{EV}(\text{C}) = \text{EV}(\text{D}) = +\$25/\text{trial}$$

덱 A와 B는 간헐적으로 큰 보상을 주지만 더 큰 손실을 동반한다(고위험-부정적 EV). 덱 C와 D는 작은 보상과 작은 손실로 장기적으로 이득이다(저위험-긍정적 EV).

**분석 2: 체성표지 업데이트 규칙** $\square$

각 덱 $d$에 대한 체성표지 강도 $SM_d$는 결과 $r_t$ (보상 또는 손실)에 따라 지수 이동 평균으로 업데이트된다:

$$SM_d^{(t+1)} = (1-\alpha) \cdot SM_d^{(t)} + \alpha \cdot r_t$$

여기서 $\alpha \in (0,1)$은 학습률이다. 체성표지 강도 파라미터 $\beta$는 선택 확률에서 소프트맥스 온도를 제어한다:

$$P(\text{choose } d) = \frac{\exp(\beta \cdot SM_d)}{\sum_{d'} \exp(\beta \cdot SM_{d'})}$$

$\beta = 0$이면 무작위 선택(vmPFC 병변 시뮬레이션), $\beta$가 크면 표지에 강하게 편향된 선택이다.

**분석 3: 정상 학습 곡선의 위상** $\square$

정상 피험자는 평균 15-25회 시행 후 불리한 덱(A, B) 선택 시 피부 전도 반응(SCR) 상승이 나타나며, 약 50회 시행 후 C/D 덱 선호가 행동으로 표현된다. 이 **체성-행동 지연**(somatic-behavioral lag)은 표지가 먼저 학습되고 명시적 행동으로 표현되기까지 시간이 걸림을 보여준다:

$$t_{\text{SCR}} \approx 15\text{회} \ll t_{\text{행동}} \approx 50\text{회}$$

## 🧪 실험 증거

### 실험 1: Iowa Gambling Task 시뮬레이션

다음 코드는 IGT의 4덱 구조를 구현하고, 체성표지 강도(marker_strength β)에 따라 정상 vs vmPFC 병변 조건의 학습 곡선을 비교한다.

```python
import numpy as np
import matplotlib.pyplot as plt
from scipy.ndimage import uniform_filter1d

np.random.seed(2024)

# ─── 덱 구조 정의 ───────────────────────────────────────────
# (reward, loss_prob, loss_amount) — 100회 기준 EV
DECKS = {
    'A': {'reward': 100, 'loss_prob': 0.50, 'loss_amount': 250},  # EV = -25
    'B': {'reward': 100, 'loss_prob': 0.10, 'loss_amount': 1250}, # EV = -25
    'C': {'reward':  50, 'loss_prob': 0.50, 'loss_amount':  25},  # EV = +25
    'D': {'reward':  50, 'loss_prob': 0.10, 'loss_amount': 250},  # EV = +25
}

def play_trial(deck_name):
    """한 시행의 결과 반환"""
    d = DECKS[deck_name]
    gain = d['reward']
    loss = d['loss_amount'] if np.random.rand() < d['loss_prob'] else 0
    return gain - loss

def simulate_igt(n_trials=100, marker_strength=2.0, alpha=0.15, n_agents=50):
    """
    marker_strength(β): 0 → vmPFC 병변, 양수 → 정상 범위
    alpha: 학습률
    n_agents: 몬테카를로 평균을 위한 에이전트 수
    """
    deck_names = ['A', 'B', 'C', 'D']
    all_good_rates = []  # 유리 덱(C/D) 선택 비율

    for _ in range(n_agents):
        sm = {d: 0.0 for d in deck_names}       # 체성표지 초기화
        good_choices = []

        for t in range(n_trials):
            # 소프트맥스 선택
            scores = np.array([marker_strength * sm[d] for d in deck_names])
            scores -= scores.max()                # 수치 안정성
            probs = np.exp(scores)
            probs /= probs.sum()
            chosen = deck_names[np.random.choice(4, p=probs)]

            # 결과 수령 및 체성표지 업데이트
            outcome = play_trial(chosen)
            sm[chosen] = (1 - alpha) * sm[chosen] + alpha * (outcome / 100)

            # 유리 덱(C 또는 D) 선택 여부 기록
            good_choices.append(1 if chosen in ['C', 'D'] else 0)

        all_good_rates.append(good_choices)

    return np.array(all_good_rates)


# ─── 조건별 시뮬레이션 ───────────────────────────────────────
conditions = {
    'vmPFC 병변 (β=0)':    simulate_igt(marker_strength=0.0,  n_agents=100),
    '약한 표지 (β=0.5)':  simulate_igt(marker_strength=0.5,  n_agents=100),
    '정상 (β=2.0)':        simulate_igt(marker_strength=2.0,  n_agents=100),
    '강한 표지 (β=4.0)':  simulate_igt(marker_strength=4.0,  n_agents=100),
}

# ─── 시각화 ─────────────────────────────────────────────────
fig, axes = plt.subplots(2, 2, figsize=(13, 9))
fig.suptitle('Iowa Gambling Task 시뮬레이션\n체성표지 강도(β)에 따른 학습 곡선',
             fontsize=13, fontweight='bold')

colors = ['#E74C3C', '#E67E22', '#27AE60', '#2980B9']
window = 15  # 이동 평균 창

for ax, (label, data), color in zip(axes.flat, conditions.items(), colors):
    mean_curve = data.mean(axis=0)
    sem_curve = data.std(axis=0) / np.sqrt(len(data))
    smoothed = uniform_filter1d(mean_curve, window)

    trials = np.arange(1, 101)
    ax.plot(trials, smoothed, color=color, linewidth=2.5, label=label)
    ax.fill_between(trials,
                    uniform_filter1d(mean_curve - sem_curve, window),
                    uniform_filter1d(mean_curve + sem_curve, window),
                    alpha=0.2, color=color)
    ax.axhline(0.5, color='gray', linestyle='--', linewidth=1, label='무작위 기준선 (50%)')
    ax.set_ylim(0, 1)
    ax.set_xlabel('시행 횟수', fontsize=9)
    ax.set_ylabel('유리한 덱(C/D) 선택 비율', fontsize=9)
    ax.set_title(label, fontsize=11, color=color)
    ax.legend(fontsize=8)
    ax.grid(alpha=0.3)

    # 처음 50회 vs 후반 50회 비교
    early = data[:, :50].mean()
    late = data[:, 50:].mean()
    ax.text(5, 0.88, f'전반: {early:.2f}', fontsize=8, color=color)
    ax.text(55, 0.88, f'후반: {late:.2f}', fontsize=8, color=color)

plt.tight_layout()
plt.savefig('igt_simulation.png', dpi=150, bbox_inches='tight')
plt.show()
```

### 실험 2: 체성-행동 지연 및 피부 전도 시뮬레이션

```python
import numpy as np
import matplotlib.pyplot as plt

np.random.seed(42)
n_trials = 100
alpha = 0.15

# 정상 에이전트 한 명을 추적하여 체성표지와 행동을 분리 관찰
sm = {'A': 0.0, 'B': 0.0, 'C': 0.0, 'D': 0.0}
marker_strength = 2.5
deck_names = ['A', 'B', 'C', 'D']

sm_A_history = []
sm_CD_history = []
choice_good = []
scr_signal = []  # 피부 전도 반응 프록시

for t in range(n_trials):
    scores = np.array([marker_strength * sm[d] for d in deck_names])
    scores -= scores.max()
    probs = np.exp(scores)
    probs /= probs.sum()
    chosen = deck_names[np.random.choice(4, p=probs)]

    outcome = 0
    for d_name in DECKS:
        if d_name == chosen:
            d = DECKS[d_name]
            gain = d['reward']
            loss = d['loss_amount'] if np.random.rand() < d['loss_prob'] else 0
            outcome = gain - loss

    sm[chosen] = (1 - alpha) * sm[chosen] + alpha * (outcome / 100)

    # 피부 전도 반응: 손실 후 각성 (시그모이드 감쇠)
    scr = max(0, -outcome / 300) * np.random.uniform(0.8, 1.2)
    scr_signal.append(scr)
    sm_A_history.append((sm['A'] + sm['B']) / 2)  # 불리 덱 평균
    sm_CD_history.append((sm['C'] + sm['D']) / 2)  # 유리 덱 평균
    choice_good.append(1 if chosen in ['C', 'D'] else 0)

from scipy.ndimage import uniform_filter1d

fig, (ax1, ax2, ax3) = plt.subplots(3, 1, figsize=(11, 8), sharex=True)
fig.suptitle('체성표지와 행동의 시간적 해리\n(체성 신호가 행동보다 먼저 학습됨)',
             fontsize=12, fontweight='bold')

trials = np.arange(1, n_trials + 1)

ax1.plot(trials, uniform_filter1d(scr_signal, 10), color='#E74C3C', label='SCR (피부 전도 — 체성 신호 프록시)')
ax1.set_ylabel('SCR 강도', fontsize=9)
ax1.legend(fontsize=9)
ax1.grid(alpha=0.3)

ax2.plot(trials, uniform_filter1d(sm_A_history, 10), 'r--', label='불리 덱(A/B) 체성표지')
ax2.plot(trials, uniform_filter1d(sm_CD_history, 10), 'g-', label='유리 덱(C/D) 체성표지')
ax2.axhline(0, color='gray', linestyle=':', linewidth=0.8)
ax2.set_ylabel('체성표지 강도', fontsize=9)
ax2.legend(fontsize=9)
ax2.grid(alpha=0.3)

ax3.plot(trials, uniform_filter1d(choice_good, 20), 'b-', linewidth=2,
         label='유리 덱 선택 비율 (이동평균)')
ax3.axhline(0.5, color='gray', linestyle='--', linewidth=0.8, label='기회 수준')
ax3.set_ylabel('유리 덱 선택 비율', fontsize=9)
ax3.set_xlabel('시행 횟수', fontsize=9)
ax3.legend(fontsize=9)
ax3.grid(alpha=0.3)

# 두 학습 시점 마커
ax2.axvline(20, color='orange', linestyle=':', alpha=0.7, label='체성 분리 시점')
ax3.axvline(45, color='purple', linestyle=':', alpha=0.7, label='행동 전환 시점')
ax2.legend(fontsize=8)
ax3.legend(fontsize=8)

plt.tight_layout()
plt.savefig('somatic_behavior_lag.png', dpi=150, bbox_inches='tight')
plt.show()
```

### 반례 / 경계 사례

IGT 결과는 처음 보고 이후 재현에서 효과 크기 변동이 크다. 특히 수학적으로 훈련된 참가자들은 명시적 전략만으로 vmPFC 손상 없이도 우수한 성능을 보인다(Maia & McClelland, 2004). 이는 체성표지가 유일한 메커니즘이 아님을 시사한다. 또한 자폐 스펙트럼 장애에서 체성표지 신호는 약할 수 있지만, 규칙 기반 명시적 학습으로 IGT를 정상적으로 수행하는 사례가 보고된다.

## 🌉 설명적 간극

✅ 체성표지 가설이 설명하는 것:
- vmPFC 손상 환자의 일상적 의사결정 실패 (지능이 정상임에도)
- IGT에서 유리한 덱 학습이 명시적 지식 이전에 SCR로 나타나는 현상
- 감정이 제거된 의사결정(무감동 상태)에서의 실용적 손상
- 불확실한 상황에서 빠른 경험적 판단의 가능성

❌ 체성표지 가설이 설명하지 못하는 것:
- 체성표지가 정확히 어떤 신경 회로를 통해 전두엽에 전달되는지의 세부 메커니즘
- 왜 동일한 손실 경험이 어떤 사람에게는 강한 회피 표지를, 어떤 사람에게는 약한 표지를 만드는지
- 도박 중독: 학습된 표지가 오히려 잘못된 방향(손실 경험이 흥분 신호로 부호화)으로 작동하는 역설
- 첫 번째 경험 — 전혀 유사 상황이 없을 때 어떻게 초기 선택을 편향시키는가

## 🧬 횡단 원리

**정보**: 체성표지는 과거 결과를 신체 상태로 압축한 정보 요약이다 — 긴 이력을 단일 생리 신호로 인코딩한다.  
**계산**: 표지 기반 선택은 전체 선택지 평가가 아닌 사전 필터링 계산으로, 탐색 공간 복잡도를 $O(n)$에서 $O(k)$ $(k \ll n)$로 낮춘다.  
**표상**: 체성표지는 명제적 지식이 아닌 신체 상태로 표상된 감정 기억이다.  
**예측**: 친숙한 선택지를 볼 때 뇌는 이전 결과를 예측하며, 이 예측이 표지를 활성화한다.  
**자기참조**: 체성표지는 "내가 이 선택을 할 때 어떤 느낌이었는가"라는 자기 역사의 체현이다.

## 🪞 1인칭

인생에서 중요한 결정을 앞두고 "왠지 이건 아닌 것 같다"는 느낌이 들었던 순간을 기억하는가? 숫자를 다 세어봐도 나쁘지 않은데, 몸이 저항한다. SMH는 그 저항이 환상이 아님을 말한다 — 그것은 과거 유사한 상황들에서 학습된 결과의 축약본이다. 몸은 긴 통계를 기억하고 있었다.

그러나 그 느낌이 항상 옳지는 않다. 내가 거부했던 기회 중에 사실은 좋은 것도 있었다. 과거 패턴과 달랐던 상황, 혹은 편향된 샘플로 학습된 표지가 새로운 환경에서 잘못 발화한 것이었다. 체성표지는 몸의 역사이지, 미래의 진실이 아니다 — 그 차이를 인식할 때 우리는 직관과 이성을 진정으로 협력시킬 수 있다.

## 📐 예측·반증

1. vmPFC 온전한 피험자는 IGT에서 명시적 지식 이전에 불리한 덱에 대한 SCR 상승이 나타나야 한다. *반증*: SCR 상승이 명시적 지식과 동시에 또는 이후에만 나타나면 체성-행동 시간 선행 주장 기각.

2. vmPFC 손상 환자는 IGT 성능이 저조하지만, 규칙을 명시적으로 알려주면 성능이 회복되어야 한다. *반증*: 규칙을 알려줘도 성능 개선이 없다면, 손상이 체성표지가 아닌 다른 인지 기능에 있을 가능성.

3. 체성표지 강도는 개인차로 측정 가능하며(SCR 반응성 등), 실생활 의사결정 질(예: 금융 결정)과 양의 상관이어야 한다. *반증*: SCR 반응성과 실제 결정 질 간 상관이 없거나 음이면 표지와 행동의 연결 약화.

4. 강한 감정 중화(예: 베타 차단제 투여)는 IGT 성능을 저하시켜야 한다. *반증*: 약물로 자율신경계를 차단해도 IGT 성능이 유지되면 체성 경로 외의 신호가 충분함을 시사.

## 🤔 다음 질문

체성표지의 '각성' 성분 — 높아진 심박수, 피부 전도 — 은 어디서 오는가? 뇌가 신체 상태를 수동적으로 읽는 것인가, 아니면 능동적으로 예측하고 비교하는 것인가?

→ 「내수용감각 예측처리 모델」에서 뇌가 심장 박동을 예측하고 오차를 계산하는 방식이 어떻게 감정의 강도와 질을 구성하는지 추적한다.

---

> 🧩 **Principle** — 체성표지는 과거 결과를 신체 상태로 압축한 감정적 요약이며, 의사결정 시 탐색 공간을 사전 필터링함으로써 유한한 인지 자원으로 복잡한 선택을 가능하게 한다.

> 🌉 **Boundary** — 체성표지는 과거 학습 환경에 최적화되어 있다. 맥락이 바뀌면 표지는 오도할 수 있으며, 이것이 도박 중독·트라우마 편향의 메커니즘이기도 하다.

> 🪞 **Experience** — "왠지 이건 아닌 것 같다"는 느낌이 들 때, 당신의 몸은 과거 유사 상황들의 통계를 실시간 생리 신호로 돌려주고 있다.

## 📝 연습문제

**기초.** Iowa Gambling Task에서 덱 A와 덱 B의 EV는 동일하게 −$25인데, 왜 정상 피험자들이 두 덱을 다른 속도로 회피하는 경향이 있는가?

<details><summary>해설</summary>

덱 A는 높은 손실 빈도(50%)로 매 시행마다 작은 손실을 자주 경험시킨다. 덱 B는 낮은 빈도(10%)로 매우 큰 손실을 간헐적으로 경험시킨다. 체성표지 학습은 빈도에 민감하므로, 덱 A에 대한 회피 표지가 더 일찍, 더 강하게 형성된다. 덱 B는 큰 손실이지만 드물어 표지 형성이 느리다 — 이것이 도박 중독의 취약 지점이기도 하다(간헐 강화).

</details>

**심화.** 체성표지 강도 파라미터 β가 0에서 증가할 때 IGT 수행이 개선되다가 매우 높은 β에서 다시 저하될 수 있다. 이 역U자 관계를 수식과 개념으로 설명하라.

<details><summary>해설</summary>

β가 작을 때는 선택이 무작위에 가깝다. β가 적절할 때는 유리한 덱의 표지가 선택을 편향시켜 학습이 가속된다. β가 매우 클 때는 초기에 형성된 강한 편향이 후속 학습을 방해한다 — 소프트맥스 분포가 극단적이 되어 탐색(exploration)이 사라지고 착취(exploitation)만 남는다. 수식으로는 P(choose d) = softmax(β·SM)에서 β→∞이면 argmax가 되어 초기 우연한 표지를 영구 강화하는 winner-take-all 상태가 된다.

</details>

**논문 비평.** Maia & McClelland(2004)는 "정상 피험자도 IGT에서 명시적 지식을 일찍 획득하며, SCR 선행이 무의식적 지식을 증명하지 않는다"고 주장한다. 이 비판의 핵심 방법론적 약점과 Damasio 측의 가능한 반론을 서술하라.

<details><summary>해설</summary>

Maia & McClelland의 비판은 사후 인터뷰에서 참가자들이 덱 선호 이유를 말할 수 있다는 것을 근거로 "명시적 지식이 먼저 있었다"고 주장한다. 방법론적 약점: 사후 인터뷰는 소급 합리화를 구별하지 못하며, 행동 시점의 명시적 지식이 아닌 사후 재구성일 수 있다. Damasio 측 반론: SCR은 행동 전에 나타나고, SCR이 없는 vmPFC 환자는 명시적으로 설명할 수 있어도 행동이 바뀌지 않는다는 이중 해리(double dissociation)가 체성표지 독립성을 지지한다.

</details>

---

<div align="center">

[◀ 이전: 핵심 정동 공간 시각화](./01-core-affect-space.md) · [📚 README](../README.md) · [다음: 내수용감각 예측처리 모델 ▶](./03-interoceptive-prediction-model.md)

</div>
