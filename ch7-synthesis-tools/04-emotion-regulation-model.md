# 🧠 감정 조절 모델

*감정을 억누르는 것과 다시 바라보는 것은 같은 목적지로 가는 다른 경로가 아니다 — 하나는 지하철, 하나는 열기구다.*

## 🎯 핵심 질문

강렬한 부정적 감정 앞에서 인간이 할 수 있는 일은 무엇인가? 그리고 그 선택의 단기적·장기적 비용은 어떻게 다른가? Gross(1998, 2015)의 과정 모델(process model of emotion regulation)은 감정이 생성되는 시간적 순서에 따라 조절 전략을 배치하고, 각 전략이 언제 개입하느냐가 그 효과와 비용을 결정한다고 주장한다.

**핵심 논지: 인지적 재평가(cognitive reappraisal)는 감정 생성 초기 — 상황 해석 단계 — 에 개입하여 느껴지는 강도와 생리 반응을 함께 낮추고 인지 비용이 낮다. 억제(expressive suppression)는 감정이 이미 생성된 후 표현을 차단하므로, 내면 각성은 유지·때로 증폭되고 인지 자원을 지속적으로 소모한다.**

## 🌍 어디서 마주치나

- 상사에게 비판을 들을 때 "이건 내 성장을 위한 피드백이다"라고 생각하는 순간, 분노가 다소 가라앉는다. 이것이 재평가다 — 상황 해석이 달라지면 감정 반응 자체가 달라진다.
- 장례식에서 울고 싶지만 참는다. 표정은 통제되지만 심박과 근육 긴장은 오히려 높아진다. 이것이 억제 — 출력은 차단됐지만 내부 각성은 지속된다.
- 의사는 환자의 고통스러운 이야기를 들으면서 "임상적 관점으로 바라본다." 이 전문화된 재평가가 없으면 공감 피로(empathy fatigue)가 누적된다.
- 소셜 미디어에서 분노 유발 콘텐츠를 보다가 화가 나면 스크롤을 내리며 "신경 쓰지 말자"고 다짐한다. 성공률은 낮다 — 재평가 없이 주의를 분산시키는 전략은 억제와 유사한 비용을 낳는다.

→ **02** 「체성표지」: 재평가는 체성표지의 valence 해석을 변경하여 이후 의사결정 편향을 재구성한다.  
→ **03** 「내수용 예측」: 재평가는 내수용 예측 모델을 수정하고, 억제는 표현 출력을 차단하지만 오차 신호 자체는 유지한다.

## 🔍 직관의 함정

1. **"감정을 참는 것이 성숙하다"** — 억제는 단기적으로 사회적 기능을 유지시키지만, 내면 각성의 지속과 인지 비용 누적으로 장기적으로 심리적 웰빙을 손상시킨다(Butler et al., 2003). 성숙은 억제가 아니라 재평가 능력에 더 가깝다.

2. **"재평가는 감정을 부정하는 것이다"** — 재평가는 상황의 의미를 바꾸는 것이지 감정을 없애는 것이 아니다. "이 실패에서 무엇을 배울 수 있는가"는 슬픔을 부정하는 것이 아니라 다른 측면을 찾아 병렬 처리하는 것이다.

3. **"억제는 효과가 없다"** — 단기적으로 억제는 표현 수준에서는 효과적이다. 사회적 상황에서 즉각적인 표현을 막는 데 필요하다. 문제는 지속적·습관적 억제가 내면 각성을 누적시키고 대인 관계에서의 진정성을 낮춘다는 데 있다(Gross & John, 2003).

## ⚙️ 알고리즘 분석

**분석 1: Gross 과정 모델의 시간적 배치** $\square$

감정 생성 과정을 다음 순서로 기술한다:

$$\text{상황 선택} \to \text{상황 수정} \to \text{주의 배치} \to \text{인지 변화} \to \text{반응 조절}$$

재평가는 **인지 변화** 단계에서 개입한다 — 상황 표상(situation representation)을 수정하여 하류의 감정 반응 자체를 변화시킨다. 억제는 **반응 조절** 단계에서 개입 — 반응이 이미 생성된 후 표현 출력을 차단한다.

**분석 2: 재평가의 하향 수정 모델** $\square$

재평가를 내수용 예측 모델의 사전 분포 수정으로 기술할 수 있다:

$$\hat{x}^{\text{reappraise}} = \hat{x}^{\text{original}} + \delta_{\text{reap}}$$

여기서 $\delta_{\text{reap}}$는 새로운 해석이 예측 기준선을 이동시키는 양이다. 결과적으로 동일 자극에 대한 예측 오차가 줄고 각성이 감소한다:

$$A^{\text{reappraise}} = \pi \cdot |x - \hat{x}^{\text{reappraise}}| < \pi \cdot |x - \hat{x}^{\text{original}}|$$

**분석 3: 억제의 이중 부하 모델** $\square$

억제는 두 개의 병렬 과정을 요구한다: (1) 원래 감정 반응의 지속($A_t$ 유지), (2) 표현 차단을 위한 작업 기억 점유($WM_t$ 소모):

$$A_t^{\text{suppress}} \approx A_t^{\text{original}}, \quad WM_t^{\text{suppress}} = WM_t^{\text{original}} + C_{\text{suppress}}$$

인지 과제와 동시에 억제를 수행하면 두 과제 모두에서 성능이 저하되는 이중 과제 간섭(dual-task interference)이 발생한다 (Richards & Gross, 2000):

$$\text{Performance}_{\text{dual}} < \text{Performance}_{\text{single}} - \text{interference}$$

## 🧪 실험 증거

### 실험 1: 재평가 vs 억제 — 시간 프로필 비교 모델

아래 코드는 Gross(2015) 과정 모델을 계산 모델로 구현하여, 재평가·억제·무조절 세 조건의 느껴지는 감정 강도, 생리 반응, 인지 비용을 시간에 따라 비교한다.

```python
import numpy as np
import matplotlib.pyplot as plt
from scipy.ndimage import gaussian_filter1d

np.random.seed(2024)

n_steps = 200  # 시간 스텝 (0.5초 단위 → 총 100초)
t = np.arange(n_steps) * 0.5

# ─── 자극 생성 (감정 유발 사건) ───────────────────────────────
def make_stimulus(n_steps, onset=40, peak=70, offset=120):
    """감정 유발 자극: 사다리꼴 함수"""
    s = np.zeros(n_steps)
    rise_len = peak - onset
    fall_len = offset - peak
    for i in range(onset, peak):
        s[i] = (i - onset) / rise_len
    s[peak:offset] = 1.0
    for i in range(offset, min(n_steps, offset + fall_len)):
        s[i] = 1.0 - (i - offset) / fall_len
    return np.clip(s, 0, 1)

stimulus = make_stimulus(n_steps)

# ─── 세 조건 파라미터 ─────────────────────────────────────────
# 재평가: 개입 후 감정 반응 기준선을 하향 수정, 인지 비용 낮음
# 억제:   감정 반응 지속 (내면), 표현만 차단, 인지 비용 높음
# 무조절: 있는 그대로

def simulate_regulation(strategy, stimulus, noise_std=0.05):
    """
    strategy: 'none', 'reappraisal', 'suppression'
    returns: felt_emotion, physiology, expression, cognitive_cost
    """
    n = len(stimulus)
    felt = np.zeros(n)
    physio = np.zeros(n)
    expr = np.zeros(n)
    cost = np.zeros(n)

    regulation_onset = 50   # 조절 전략 시작 시점
    reap_delay = 8          # 재평가 효과 발현 지연 (인지 처리 시간)

    for t_i in range(1, n):
        s = stimulus[t_i]
        noise = np.random.normal(0, noise_std)

        if strategy == 'none':
            felt[t_i]   = 0.85 * s + noise
            physio[t_i] = 0.80 * s + noise * 0.5
            expr[t_i]   = 0.90 * s + noise
            cost[t_i]   = 0.05 * s  # 최소 비용

        elif strategy == 'reappraisal':
            # 재평가 효과: regulation_onset + delay 이후 선형 감소
            reap_t = t_i - (regulation_onset + reap_delay)
            reap_effect = np.clip(reap_t / 40, 0, 0.6) if t_i >= regulation_onset else 0
            felt[t_i]   = (0.85 - reap_effect) * s + noise
            physio[t_i] = (0.75 - reap_effect * 0.8) * s + noise * 0.5
            expr[t_i]   = (0.80 - reap_effect) * s + noise
            # 재평가 인지 비용: 초기에만 높고 습관화되면 낮아짐
            cost_peak = 0.35 if t_i == regulation_onset else 0
            cost[t_i]  = 0.12 * max(0, 1 - reap_t / 50) * (s > 0.1) + cost_peak

        elif strategy == 'suppression':
            # 억제: 표현만 낮추고, 내면 각성은 유지 또는 증가
            supp_active = t_i >= regulation_onset
            felt[t_i]   = 0.85 * s + (0.10 * s if supp_active else 0) + noise  # 약간 증가
            physio[t_i] = 0.90 * s + (0.08 * s if supp_active else 0) + noise * 0.5
            expr[t_i]   = 0.85 * s * (0.20 if supp_active else 1.0) + noise * 0.5
            # 억제 인지 비용: 지속적으로 높음
            cost[t_i]   = (0.55 * s if supp_active else 0.05 * s) + noise * 0.1

    return (np.clip(felt, 0, 1), np.clip(physio, 0, 1),
            np.clip(expr, 0, 1), np.clip(cost, 0, 1))


results = {
    '무조절': simulate_regulation('none', stimulus),
    '재평가': simulate_regulation('reappraisal', stimulus),
    '억제':   simulate_regulation('suppression', stimulus),
}

# ─── 시각화 ─────────────────────────────────────────────────
colors = {'무조절': '#7F8C8D', '재평가': '#27AE60', '억제': '#E74C3C'}
smooth = lambda arr: gaussian_filter1d(arr, sigma=3)

fig, axes = plt.subplots(5, 1, figsize=(12, 13), sharex=True)
fig.suptitle('감정 조절 전략 비교: 재평가 vs 억제\n(Gross 과정 모델 계산 시뮬레이션)',
             fontsize=13, fontweight='bold')

labels = ['느껴지는 감정 강도 (Felt Emotion)',
          '생리 반응 (Physiology)',
          '감정 표현 (Expression)',
          '인지 비용 (Cognitive Cost)',
          '자극 강도 (Stimulus)']

data_keys = [0, 1, 2, 3]  # felt, physio, expr, cost

regulation_onset = 50
for ax, key, ylabel in zip(axes[:4], data_keys, labels):
    for strat, (felt, physio, expr, cost) in results.items():
        arr = [felt, physio, expr, cost][key]
        ax.plot(t, smooth(arr), color=colors[strat], linewidth=2.5, label=strat)
        ax.fill_between(t, 0, smooth(arr), alpha=0.07, color=colors[strat])

    ax.axvline(regulation_onset * 0.5, color='navy', linestyle=':', linewidth=1.2,
               alpha=0.7, label='조절 시작')
    ax.set_ylabel(ylabel, fontsize=8)
    ax.legend(fontsize=8, ncol=4)
    ax.grid(alpha=0.25)
    ax.set_ylim(-0.05, 1.15)
# 자극 패널
axes[4].fill_between(t, 0, stimulus, alpha=0.4, color='orange', label='자극')
axes[4].plot(t, stimulus, 'orange', linewidth=2)
axes[4].axvline(regulation_onset * 0.5, color='navy', linestyle=':', linewidth=1.2,
                alpha=0.7, label='조절 시작')
axes[4].set_ylabel('자극 강도', fontsize=8)
axes[4].set_xlabel('시간 (초)', fontsize=10)
axes[4].legend(fontsize=8)
axes[4].grid(alpha=0.25)
axes[4].set_ylim(-0.05, 1.2)

plt.tight_layout()
plt.savefig('emotion_regulation_comparison.png', dpi=150, bbox_inches='tight')
plt.show()
```

### 실험 2: 인지 비용 누적 및 개인차 시뮬레이션

```python
import numpy as np
import matplotlib.pyplot as plt

np.random.seed(42)

# 반복 자극 시나리오: 직장에서 반복적 스트레스 사건 (주 5일, 4주)
n_days = 20
daily_events = 3  # 하루 평균 스트레스 사건 수

def cumulative_cost(strategy, n_days=20, daily_events=3,
                    base_recovery=0.15, n_agents=200):
    """
    전략별 누적 인지 비용과 회복 시뮬레이션
    base_recovery: 하루 수면/휴식으로 회복되는 비용 비율
    """
    all_cumcosts = []
    for _ in range(n_agents):
        cum_cost = 0.0
        daily_costs = []
        for day in range(n_days):
            day_cost = 0.0
            for _ in range(daily_events):
                if strategy == 'reappraisal':
                    event_cost = np.random.uniform(0.08, 0.18)
                    # 재평가는 반복될수록 비용 감소 (습관화)
                    event_cost *= max(0.4, 1 - day * 0.03)
                elif strategy == 'suppression':
                    event_cost = np.random.uniform(0.30, 0.55)
                    # 억제는 반복될수록 비용 증가 (누적 소진)
                    event_cost *= min(2.0, 1 + day * 0.04)
                else:  # 무조절
                    event_cost = np.random.uniform(0.02, 0.06)
                day_cost += event_cost

            # 회복: 재평가 후 더 완전한 회복
            recovery = base_recovery if strategy == 'suppression' else base_recovery * 1.5
            cum_cost = max(0, cum_cost + day_cost - recovery * cum_cost)
            daily_costs.append(cum_cost)

        all_cumcosts.append(daily_costs)
    return np.array(all_cumcosts)


strats = ['none', 'reappraisal', 'suppression']
labels = {'none': '무조절', 'reappraisal': '재평가', 'suppression': '억제'}
colors_r = {'none': '#7F8C8D', 'reappraisal': '#27AE60', 'suppression': '#E74C3C'}

fig, (ax1, ax2) = plt.subplots(1, 2, figsize=(12, 5))
fig.suptitle('감정 조절 전략별 누적 인지 비용 (4주 반복 시나리오)', fontsize=12)

days = np.arange(1, n_days + 1)

for s in strats:
    data = cumulative_cost(s)
    mean = data.mean(axis=0)
    sem = data.std(axis=0) / np.sqrt(len(data))
    ax1.plot(days, mean, color=colors_r[s], linewidth=2.5, label=labels[s])
    ax1.fill_between(days, mean - sem, mean + sem, alpha=0.2, color=colors_r[s])

ax1.set_xlabel('날짜', fontsize=10)
ax1.set_ylabel('누적 인지 비용 (정규화)', fontsize=10)
ax1.set_title('누적 비용 궤적', fontsize=11)
ax1.legend(fontsize=10)
ax1.grid(alpha=0.3)

# 전략별 최종 상태 분포
for s in strats:
    data = cumulative_cost(s)
    final = data[:, -1]
    ax2.hist(final, bins=25, alpha=0.5, color=colors_r[s], label=f'{labels[s]} (μ={final.mean():.2f})')

ax2.set_xlabel('최종 누적 비용', fontsize=10)
ax2.set_ylabel('에이전트 수', fontsize=10)
ax2.set_title('4주 후 누적 비용 분포', fontsize=11)
ax2.legend(fontsize=9)
ax2.grid(alpha=0.3)

plt.tight_layout()
plt.savefig('regulation_cumulative_cost.png', dpi=150, bbox_inches='tight')
plt.show()

# 통계 요약
for s in strats:
    data = cumulative_cost(s)
    final = data[:, -1]
    print(f"{labels[s]:6s}: 최종 비용 평균={final.mean():.3f}, SD={final.std():.3f}")
```

### 반례 / 경계 사례

재평가가 항상 우월한 것은 아니다. **높은 강도의 급성 위협 상황**에서 재평가는 오히려 적응적 공포 반응을 방해할 수 있다 — 맹수 앞에서 "이건 기회야"라고 재평가하는 것은 생존에 불리하다. 또한 **반추(rumination)**는 재평가를 의도했지만 부정적 해석으로 수렴되는 실패한 재평가로 볼 수 있으며, 이는 우울증의 핵심 메커니즘이다. Aldao & Nolen-Hoeksema(2010)는 유연한 전략 선택(regulatory flexibility)이 단일 전략의 고집보다 더 중요한 예측 변수임을 보였다.

## 🌉 설명적 간극

✅ 감정 조절 모델이 설명하는 것:
- 재평가와 억제의 차별적 결과 (내면 각성, 인지 비용, 사회적 기능에서)
- 왜 심리치료가 재평가 기술 훈련에 집중하는지
- 억제 습관이 번아웃, 감정 소진으로 이어지는 메커니즘
- 동일한 사건에서 개인차가 나타나는 이유 (전략 선택의 차이)

❌ 감정 조절 모델이 설명하지 못하는 것:
- 왜 재평가 능력이 개인마다 다른지 — 유전적·발달적 원인
- 재평가를 의도해도 분노가 가라앉지 않는 경험의 메커니즘 (재평가 실패 조건)
- 문화적 억제 규범(감정 표현 제한)이 장기적으로 개인 웰빙에 미치는 영향의 불균일성
- 사회적 전염: 타인의 감정 조절 실패가 어떻게 자신의 조절 자원을 소모시키는지

## 🧬 횡단 원리

**정보**: 감정 조절은 감정 신호의 정보 가치를 보존하면서(재평가) 또는 억압하면서(억제) 행동을 조율하는 메타 처리다.  
**계산**: 재평가는 생성 모델을 수정하는 상향 개입이고, 억제는 출력 레이어를 차단하는 하향 개입이다. 두 전략의 계산 비용 구조가 근본적으로 다르다.  
**표상**: 재평가는 상황 표상을 재구성하고, 억제는 표현 표상만 수정한다 — 내면 상태 표상은 억제에서도 온전히 유지된다.  
**예측**: 성공적 재평가는 미래 유사 상황에 대한 예측을 업데이트하여 점점 적은 인지 자원으로 조절 가능하게 한다.  
**자기참조**: 조절 전략 선택은 "나는 이 감정을 어떻게 다루는 사람인가"라는 감정적 자기 개념의 표현이다.

## 🪞 1인칭

비판적인 피드백을 받았을 때 처음에는 방어적 분노가 솟구쳤다. 그 순간 "이것은 나를 공격하는 게 아니라 내 작업을 개선하려는 것이다"라고 재해석을 시도했다. 처음 몇 번은 효과가 없었다 — 머리로는 이해해도 감정은 따라오지 않았다. 그러나 반복하면서 그 재해석이 빨라졌고, 어느 순간 분노가 발화하기 전에 먼저 다른 방식으로 상황을 읽게 되었다.

반대로, 어떤 상황에서는 억제를 택했다 — 공개적인 자리에서 참았고, 나중에 혼자 있을 때 그 긴장이 두통으로 돌아왔다. 억제는 즉각적인 위기를 넘기는 데는 효과적이었지만, 그 비용은 분산되어 나타났다. Gross의 모델이 맞다면, 나는 두 가지를 모두 경험한 셈이다 — 재평가의 점진적 습득과 억제의 지연된 비용.

## 📐 예측·반증

1. 재평가 훈련을 받은 집단은 억제 훈련을 받은 집단보다 스트레스 유발 상황에서 동시 인지 과제 성능이 높아야 한다. *반증*: 두 집단의 인지 과제 성능이 동일하다면 억제의 이중 부하 모델 약화.

2. 억제는 재평가보다 사후 기억을 더 많이 손상시켜야 한다 — 억제 시 인지 자원 점유로 부호화 저하. *반증*: 두 조건의 기억 수행이 동일하거나 억제 조건이 더 낫다면 이중 과제 모델 재검토.

3. 재평가를 습관적으로 사용하는 개인은 시간이 지날수록 동일 강도의 재평가에 필요한 인지 자원이 감소해야 한다(습관화 곡선). *반증*: 10년 추적 연구에서 재평가 비용의 감소가 없다면 습관화 주장 기각.

4. 억제 후 즉시 제시된 자극에 대한 각성 반응이 재평가 후보다 더 높아야 한다(억제 후 반동). *반증*: 억제와 재평가 후 각성 반응이 동등하면 내면 각성 유지 주장 재검토.

## 🤔 다음 질문

체성표지, 내수용 예측, 감정 조절 — 이 세 메커니즘은 독립적인가, 아니면 단일 정서 시스템의 다른 층위인가? 그리고 이 모든 계산적 설명이 감정 경험의 '어떠함(what it's like)'을 정말로 설명하는가?

→ 「종합」에서 네 모델의 통합적 그림을 그리고, 계산이 설명하는 것과 설명하지 못하는 것의 경계를 가장 날카롭게 그어본다.

---

> 🧩 **Principle** — 재평가는 감정 생성 과정의 상류를 수정하여 느껴지는 강도와 생리 반응을 함께 낮추고, 억제는 하류 출력만을 차단하여 내면 각성을 유지시키면서 지속적 인지 자원을 소모한다.

> 🌉 **Boundary** — 어떤 전략도 모든 상황에서 최적이지 않다. 조절 유연성 — 맥락에 맞게 전략을 선택하고 전환하는 능력 — 이 단일 전략의 숙달보다 더 중요한 적응 지표다.

> 🪞 **Experience** — 비판적인 말을 들었을 때 "이것이 나를 향한 공격인가 아니면 나를 돕는 정보인가"를 재빨리 재해석할 수 있을 때, 당신은 감정 생성의 상류에서 개입하고 있다.

## 📝 연습문제

**기초.** Gross의 과정 모델에서 '주의 배치(attentional deployment)' 전략은 재평가와 억제 중 어느 쪽에 더 가까운가? 예시를 들어 설명하라.

<details><summary>해설</summary>

주의 배치는 감정 생성 과정의 상류 — 상황 해석 이전 — 에 개입하므로 재평가보다도 더 초기에 작동한다. 예: 공포 자극이 있는 방에서 다른 곳을 바라보는 것, 또는 스트레스 상황에서 '내가 통제할 수 있는 것'에 주의를 집중하는 것. 재평가는 이미 주의가 향한 상황의 의미를 바꾸는 것이고, 주의 배치는 애초에 어디를 볼 것인가를 결정한다. 인지 비용은 재평가보다 낮을 수 있지만, 회피적 주의 배치는 장기적으로 감정 처리를 방해할 수 있다.

</details>

**심화.** 억제가 사회적 상호작용에서 타인에게 미치는 영향을 Butler et al.(2003)의 결과를 바탕으로 설명하고, 이것이 조직 문화에서 "감정 노동(emotional labor)"의 비용과 어떻게 연결되는지 논하라.

<details><summary>해설</summary>

Butler et al.은 억제하는 사람과 대화하는 파트너가 더 높은 혈압을 보임을 발견했다 — 억제는 사회적 '전염'을 통해 타인의 생리 비용을 높인다. 이는 아마도 비언어 단서의 불일치(표정과 몸짓이 자연스럽지 않음)로 인한 것이다. 감정 노동 맥락: 서비스업 종사자들이 "표면 행위(surface acting, 억제와 유사)"를 요구받을 때 번아웃이 빠르게 누적된다. "심층 행위(deep acting, 재평가와 유사)"를 장려하는 조직 문화가 직원 웰빙에서 더 우수한 결과를 낸다.

</details>

**논문 비평.** Aldao & Nolen-Hoeksema(2010)의 "조절 유연성" 개념이 Gross의 이분법(재평가 vs 억제)을 어떻게 확장하는가? 이 확장이 임상 실제에서 갖는 의미를 서술하라.

<details><summary>해설</summary>

Gross의 이분법은 전략 자체의 효과성을 비교하지만, 유연성 관점은 어떤 전략도 맥락 없이는 평가할 수 없다고 본다. 유연성은 (1) 전략 레퍼토리의 폭, (2) 맥락 요구에 맞는 전략 선택, (3) 피드백에 따른 전략 전환 속도로 구성된다. 임상 의미: 우울·불안 환자에게 단순히 "재평가를 더 많이 하라"는 처방 대신, "어떤 상황에서 무엇을 선택하고 그것이 효과 없을 때 어떻게 전환하는가"를 훈련하는 것이 더 효과적이다. DBT(변증법적 행동치료)의 기술 훈련 모듈이 이 접근의 임상 구현이다.

</details>

---

<div align="center">

[◀ 이전: 내수용감각 예측처리 모델](./03-interoceptive-prediction-model.md) · [📚 README](../README.md) · [다음: 종합 ▶](./05-synthesis.md)

</div>
