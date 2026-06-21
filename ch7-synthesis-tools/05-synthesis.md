# 🧠 종합

*알고리즘은 감정의 작동 방식을 해명하지만, 감정이 '이렇게' 느껴지는 이유 앞에서는 침묵한다 — 그리고 그 침묵이 가장 큰 질문이다.*

## 🎯 핵심 질문

이 장의 네 모델 — 핵심 정동 공간, 체성표지, 내수용 예측처리, 감정 조절 — 은 각각 감정의 다른 층위를 다루었다. 이것들이 단일한 통합적 그림을 이루는가? 그리고 그 그림은 어디까지를 설명하고 어디서부터가 미지로 남는가?

**핵심 논지: 감정은 (1) 신체 상태를 원재료로, (2) 예측 오차를 에너지로, (3) 과거 결과를 편향으로, (4) 맥락·언어를 구성 도구로 삼아 뇌가 실시간으로 건축하는 역동적 과정이다. 이 과정을 계산으로 기술하는 것은 가능하고 유용하지만, 건축물이 '이렇게 보이는' 이유 — 공포의 질감, 슬픔의 무게감 — 는 계산 밖에 남아 있다.**

## 🌍 어디서 마주치나

- 연인과 헤어진 직후, 가슴의 물리적 통증, 이후 며칠간의 의욕 저하, 특정 장소를 피하는 행동, 그리고 시간이 지나며 그 사건을 다르게 해석하게 되는 과정 — 이 모든 것이 네 모델이 기술하는 층위들이다.
- 번아웃 직전의 상태: 내수용 신호가 만성 과부하 예측 오차를 만들고, 체성표지가 모든 선택지에 부정적 신호를 발화하며, 억제로 지탱해온 비용이 한계에 이른 상태.
- 명상 수련의 효과: 정밀도 조절 훈련(내수용), 재평가 기술 강화(조절), 감정 범주에 덜 집착하는 유연성(핵심 정동 수준).
- 심리치료: 트라우마 처리는 잘못 학습된 체성표지를 재교육하고, CBT는 재평가 레퍼토리를 확장하며, 신체 심리치료는 내수용 정밀도를 재조정하는 작업이다.

→ **01** 「핵심 정동 공간」: 감정의 좌표계 — 모든 감정 상태의 위치가 표시되는 기반.  
→ **04** 「감정 조절」: 이 기반 위에서 인간이 행사할 수 있는 능동적 개입.

## 🔍 직관의 함정

1. **"네 모델은 감정을 완전히 설명한다"** — 네 모델은 감정의 *기능적 구조*를 설명한다. 왜 체성표지가 작동하는지, 어떻게 각성이 증폭되는지, 재평가가 어떤 순서로 개입하는지. 그러나 분노가 '이렇게' 느껴지는 것, 슬픔이 '저렇게' 느껴지는 것의 현상학적 차이를 *생성하지는* 않는다. 설명과 생성 사이의 간극이 있다.

2. **"감정 알고리즘을 알면 감정을 통제할 수 있다"** — 부분적으로는 맞다. 재평가 기술은 개선되고, 정밀도 조절은 훈련된다. 그러나 알고리즘 이해가 통제권을 보장하지 않는다 — 심장이 예측 오차 메커니즘으로 작동함을 알아도, 공황 발작 중 그 지식이 각성을 즉각 낮추지는 않는다.

3. **"감정은 단순히 계산이다"** — 이 장의 모토: "설명하되, 경험을 지우지 않는다." 계산적 기술은 감정의 한 층위를 투명하게 만들지만, 경험의 층위를 제거하지 않는다. 분노를 "valence -0.7, arousal 0.8의 정동 상태"로 기술해도, 분노를 경험하는 것은 여전히 분노를 경험하는 것이다.

## ⚙️ 알고리즘 분석

**분석 1: 네 모델의 통합 흐름** $\square$

네 모델이 단일 과정 속에서 어떻게 배치되는지를 기술한다:

$$\text{자극} \xrightarrow{\text{내수용 예측처리}} (\varepsilon, \pi) \xrightarrow{\text{핵심 정동}} (v, a) \xrightarrow{\text{체성표지}} P(\text{행동}) \xrightarrow{\text{감정 조절}} \text{출력}$$

각 단계는 이전 단계의 출력을 입력으로 받으며, 모든 단계에서 맥락 정보가 매개 변수로 개입한다. 이 흐름은 순차적이지 않고 — 각 층위가 다른 층위에 상호 피드백을 보낸다.

**분석 2: 기본 감정 vs 구성된 감정 — 합의 가능한 경계** $\square$

두 이론적 진영이 공유하는 최소 합의점:

$$\text{기본 감정론}: \quad P(\text{공포}) \sim \mathcal{N}(\mu_{\text{fear}}, \sigma^2)$$
$$\text{구성주의}: \quad P(\text{감정}|\text{자극, 맥락}) = \int P(\text{핵심 정동}|\text{자극}) \cdot P(\text{범주}|\text{정동, 맥락}) \, d\text{정동}$$

기본 감정론은 특정 자극에 특정 감정이 높은 사전 확률로 연결된다고 본다. 구성주의는 자극이 핵심 정동 공간의 점을 생성하고, 맥락이 그것을 범주로 번역한다고 본다. 경험적 차이: 동일 자극의 문화 간 감정 판단 일치율이 높으면 기본 감정론 지지, 낮으면 구성주의 지지.

**분석 3: wanting/liking의 이중 시스템과 체성표지** $\square$

Berridge(2009)의 wanting(욕구)/liking(쾌락) 분리는 체성표지와 핵심 정동을 추가로 세분화한다:

$$\text{체성표지} \approx \text{wanting 신호} \quad (\text{도파민, 전측좌핵})$$
$$\text{쾌락 경험} \approx \text{liking 신호} \quad (\text{μ-오피오이드, 복측 창백핵})$$

선택으로 이끄는 욕구 신호와 그 결과가 실제로 좋은지를 아는 쾌락 신호가 분리된다는 사실은, 체성표지 단독으로는 선택의 '좋음'을 보장할 수 없음을 의미한다 — 이것이 약물 중독의 계산적 설명이기도 하다.

## 🧪 실험 증거

### 종합 점검

아래 의사 코드(pseudo-code)는 네 모델이 단일 에피소드에서 순차적·상호작용적으로 작동하는 방식을 보여준다. 실행 가능한 코드이지만, 각 모듈의 단순화 버전이다.

```python
import numpy as np

# ─── 통합 감정 에피소드 시뮬레이션 ──────────────────────────

class IntegratedEmotionSystem:
    """
    네 모델의 최소 통합 구현
    Layer 1: 내수용 예측처리 → 각성 생성
    Layer 2: 핵심 정동 공간 → (valence, arousal) 배치
    Layer 3: 체성표지 → 행동 편향
    Layer 4: 감정 조절 → 출력 수정
    """
    def __init__(self, precision=1.5, marker_strength=2.0,
                 regulation='reappraisal', alpha=0.12):
        self.pi = precision
        self.beta = marker_strength
        self.regulation = regulation
        self.alpha = alpha

        # 내수용 예측 상태
        self.predicted_hr = 0.0
        self.kappa = 0.1

        # 체성표지 (4개 행동 옵션)
        self.somatic_markers = np.zeros(4)

        # 정동 공간 좌표
        self.valence = 0.0
        self.arousal = 0.0

    def interoceptive_step(self, actual_hr):
        """Layer 1: 예측 오차 → 각성"""
        epsilon = actual_hr - self.predicted_hr
        arousal = self.pi * abs(epsilon)
        self.predicted_hr += self.kappa * epsilon
        return arousal, epsilon

    def core_affect_step(self, arousal, context_valence):
        """Layer 2: 각성 + 맥락 → 핵심 정동 좌표"""
        # 맥락이 valence를 결정, 각성은 에너지를
        self.valence = np.tanh(context_valence)
        self.arousal = np.tanh(arousal)
        return self.valence, self.arousal

    def somatic_marker_step(self, chosen_option, outcome):
        """Layer 3: 결과 → 체성표지 업데이트 → 선택 확률"""
        self.somatic_markers[chosen_option] = (
            (1 - self.alpha) * self.somatic_markers[chosen_option]
            + self.alpha * (outcome / 100)
        )
        scores = self.beta * self.somatic_markers
        scores -= scores.max()
        probs = np.exp(scores) / np.exp(scores).sum()
        return probs

    def regulate(self, felt_intensity, expressed_intensity):
        """Layer 4: 조절 전략 적용"""
        if self.regulation == 'reappraisal':
            # 재평가: 느껴지는 강도와 표현 강도 모두 감소
            felt_out = felt_intensity * 0.60
            expressed_out = felt_intensity * 0.65
            cost = 0.12
        elif self.regulation == 'suppression':
            # 억제: 내면 유지, 표현만 감소
            felt_out = felt_intensity * 1.05   # 약간 증폭
            expressed_out = felt_intensity * 0.20
            cost = 0.48
        else:
            felt_out = felt_intensity
            expressed_out = felt_intensity
            cost = 0.03
        return felt_out, expressed_out, cost

    def run_episode(self, stimulus_sequence, context_valences, outcomes,
                    chosen_options):
        """한 감정 에피소드 전체를 실행"""
        n = len(stimulus_sequence)
        log = {k: [] for k in ['arousal', 'valence', 'felt', 'expressed', 'cost']}

        for t in range(n):
            # Layer 1: 내수용
            arousal, _ = self.interoceptive_step(stimulus_sequence[t])

            # Layer 2: 핵심 정동
            v, a = self.core_affect_step(arousal, context_valences[t])

            # Layer 3: 체성표지 (이전 결과로 업데이트)
            if t > 0:
                _ = self.somatic_marker_step(chosen_options[t-1], outcomes[t-1])

            # 느껴지는 강도 (정동 공간의 거리)
            felt_raw = np.sqrt(v**2 + a**2)

            # Layer 4: 조절
            felt, expressed, cost = self.regulate(felt_raw, felt_raw)

            log['arousal'].append(a)
            log['valence'].append(v)
            log['felt'].append(felt)
            log['expressed'].append(expressed)
            log['cost'].append(cost)

        return {k: np.array(v) for k, v in log.items()}


# ─── 시뮬레이션 실행 ─────────────────────────────────────────
import matplotlib.pyplot as plt

np.random.seed(42)
n = 120
t_ax = np.arange(n)

# 부정적 맥락 사건 (직장 갈등 시나리오)
hr_signal = np.zeros(n)
hr_signal[30:80] = np.hstack([np.linspace(0, 1, 25), np.ones(20), np.linspace(1, 0.3, 5)])
hr_signal += np.random.normal(0, 0.04, n)

context_val = np.zeros(n)
context_val[30:80] = np.linspace(-0.2, -0.8, 50)  # 부정적 맥락
context_val[80:] = np.linspace(-0.8, -0.2, 40)    # 점진 회복

outcomes = np.random.choice([-30, -10, 10, 20], n)
chosen = np.random.choice(4, n)

# 세 에이전트 비교
agents = {
    '재평가 (정상 π)':   IntegratedEmotionSystem(precision=1.2, regulation='reappraisal'),
    '억제 (정상 π)':     IntegratedEmotionSystem(precision=1.2, regulation='suppression'),
    '재평가 (높은 π)': IntegratedEmotionSystem(precision=3.5, regulation='reappraisal'),
}

fig, axes = plt.subplots(3, 1, figsize=(12, 9), sharex=True)
fig.suptitle('통합 감정 에피소드 시뮬레이션\n(내수용 예측 × 핵심 정동 × 체성표지 × 조절)',
             fontsize=13, fontweight='bold')

colors_s = {'재평가 (정상 π)': '#27AE60',
            '억제 (정상 π)': '#E74C3C',
            '재평가 (높은 π)': '#9B59B6'}

for label, agent in agents.items():
    log = agent.run_episode(hr_signal, context_val, outcomes, chosen)
    c = colors_s[label]
    from scipy.ndimage import gaussian_filter1d
    axes[0].plot(t_ax, gaussian_filter1d(log['arousal'], 4),
                 color=c, linewidth=2, label=label)
    axes[1].plot(t_ax, gaussian_filter1d(log['felt'], 4),
                 color=c, linewidth=2, label=label)
    axes[2].plot(t_ax, gaussian_filter1d(log['expressed'], 4),
                 color=c, linewidth=2, label=label)

axes[0].fill_between(t_ax, 0, gaussian_filter1d(hr_signal, 4),
                     alpha=0.1, color='gray', label='자극')
for ax, ylabel in zip(axes, ['각성 (Arousal)', '느껴지는 강도 (Felt)', '표현 강도 (Expressed)']):
    ax.set_ylabel(ylabel, fontsize=9)
    ax.legend(fontsize=8)
    ax.grid(alpha=0.25)
    ax.axvline(30, color='orange', linestyle=':', alpha=0.6)
    ax.axvline(80, color='green', linestyle=':', alpha=0.6)

axes[2].set_xlabel('시간 스텝', fontsize=10)
plt.tight_layout()
plt.savefig('integrated_emotion_synthesis.png', dpi=150, bbox_inches='tight')
plt.show()
print("통합 시뮬레이션 완료.")
```

## 🌉 설명적 간극

**계산이 설명하는 것** ✅:

- **신체 상태가 결정을 편향시킨다** — 체성표지 모델. vmPFC 손상 환자 데이터와 IGT가 이를 지지한다.
- **감정 강도는 예측 오차의 함수다** — 내수용 예측처리 모델. 동일 자극이 다른 강도로 경험되는 이유가 정밀도 파라미터로 설명된다.
- **맥락에 따른 감정 구성** — 핵심 정동 모델. 심박 상승이 설렘인가 불안인가는 맥락이 결정한다.
- **조절 전략의 비용 차이** — 감정 조절 모델. 재평가와 억제가 다른 시간·비용 프로필을 갖는 이유가 과정 모델로 명확해진다.

**계산이 설명하지 못하는 것** ❌:

- **분노가 '이렇게' 느껴짐의 기원** — valence -0.7, arousal 0.8이라는 좌표가 왜 분노의 특정 질감을 *생성하는지* 알 수 없다. 이것은 어려운 문제(hard problem of consciousness)의 감정 버전이다.
- **슬픔과 분노의 질감 차이** — 두 감정의 좌표는 다르지만, 그 좌표 차이가 질감 차이를 *산출하는* 메커니즘은 설명되지 않는다.
- **첫 번째 감정 경험** — 아무 학습도 없는 신생아가 처음 통증을 경험할 때, 그것이 '이렇게' 느껴지는 이유는 예측 오차로도 체성표지로도 기술되지 않는다.
- **자유와 책임** — 감정이 알고리즘이라면, 분노로 행한 행동에 대한 도덕적 책임은 어디에 귀속되는가? 계산 모델은 이 질문에 답을 주지 않는다.

이 간극이 가장 날카롭게 드러나는 곳: **같은 알고리즘을 실행하는 두 시스템이 있을 때, 하나만 의식적 경험을 가진다면, 그 차이는 어디서 오는가?** 계산적 감정 과학은 이 질문에 아직 도구가 없다.

## 🧬 횡단 원리

**정보**: 감정은 신체 상태·과거 결과·현재 맥락의 정보를 통합하여 행동 방향을 결정하는 고차원 요약 신호다.  
**계산**: 네 모델은 각각 필터링(체성표지), 증폭(내수용), 좌표화(핵심 정동), 수정(조절)의 계산 역할을 분담한다.  
**표상**: 감정은 세계를 기술하는 것이 아니라 자신의 상태와 세계와의 관계를 표상한다 — 이것이 감정이 1인칭적인 이유다.  
**예측**: 모든 층위에서 뇌는 예측을 먼저 보내고 오차를 수정한다 — 감정은 지각보다 먼저 미래를 향해 있다.  
**자기참조**: 감정의 최종 기능은 "나는 지금 어디에 있는가, 어디로 가야 하는가"라는 자기 좌표 갱신이다.

## 🪞 1인칭

이 장을 읽고 난 후, 자신의 감정을 어떻게 바라보게 되는가? 분노가 올라올 때 "지금 내 내수용 예측 오차가 높고 맥락이 부정적 valence를 부여하고 있다"고 혼자 중얼거리는 것은 그 분노를 지우는 것이 아니다. 분노는 여전히 있다. 다만 그것의 기능적 구조가 보이기 시작한다 — 내가 이 신호에서 어떤 정보를 취하고 어떻게 반응할지를 조금 더 의식적으로 결정할 수 있게 된다.

그러나 솔직히 말하면: 가장 강렬한 감정의 순간에는 모든 모델이 뒤로 물러난다. 사랑하는 사람을 잃었을 때, 그 슬픔은 예측 오차도 체성표지도 아니다 — 다만 슬픔이다. 계산 모델은 그 순간 이후에 의미를 찾는 도구이지, 그 순간 안에서 경험을 대체하는 것이 아니다. 설명과 경험은 공존한다 — 그것이 이 책의 모토가 뜻하는 바다.

## 📐 예측·반증

1. 계산 모델들이 통합적으로 작동한다면, 네 파라미터 중 하나(예: 정밀도 π)를 인위적으로 변경할 때 다른 파라미터들(체성표지 강도, 핵심 정동 좌표, 조절 비용)에 예측 가능한 연쇄 변화가 일어나야 한다. *반증*: 한 파라미터 변화가 다른 층위에 영향을 주지 않는다면 모델들은 독립 모듈이지 통합 시스템이 아니다.

2. 재평가가 성공하면 내수용 예측 모델 자체가 업데이트되어 다음 유사 자극에 대한 오차가 감소해야 한다. *반증*: 재평가 성공 직후 동일 자극이 동일한 각성을 유발한다면 재평가가 예측 모델을 수정하지 않음을 시사.

3. 체성표지가 없는 조건(vmPFC 손상)에서 재평가 훈련의 효과는 체성표지 정상 조건보다 낮아야 한다 — 재평가가 수정할 신체 기반 표상이 없기 때문에. *반증*: vmPFC 손상에서도 재평가가 동등하게 효과적이라면 재평가와 체성표지의 연결 약화.

4. 감정 경험의 현상학적 보고는 핵심 정동 좌표에 의해 예측되지 않는 분산이 상당량 남아야 한다. *반증*: 만약 valence와 arousal이 감정 경험의 분산을 거의 완전히 설명한다면, 질감 차이를 설명하기 위한 추가 차원이 불필요해진다.

## 🤔 다음 질문

계산적 감정 과학이 열어놓은 두 개의 큰 문이 있다.

→ **L5 다른 마음·자유의지·의미·죽음**: 감정 알고리즘이 나의 것이라면, "나"는 알고리즘인가? 분노로 행한 행동의 자유의지와 책임은 어떻게 개념화되는가? 죽음을 앞두고 경험하는 공포는 단순히 예측 오차인가?

→ **L6 예측이 모든 곳에**: 예측 부호화는 지각·감정에만 국한되지 않는다. 언어 처리, 사회적 추론, 의식 자체가 예측 오차 최소화 과정이라는 가설이 있다. 감정은 그 거대한 예측 기계의 내수용 채널일 뿐인가?

---

> 🧩 **Principle** — 감정은 신체 상태(내수용)·과거 학습(체성표지)·맥락 해석(핵심 정동)·능동적 수정(조절)이 층층이 결합하여 뇌가 실시간 건축하는 과정이다. 이 과정은 계산으로 기술 가능하지만, 경험 자체를 생성하지는 않는다.

> 🌉 **Boundary** — 설명적 간극이 가장 날카로운 곳: 분노의 질감, 슬픔의 무게감, 공포가 '이렇게' 느껴지는 이유. 계산이 기능 구조를 보여주는 순간, 현상학적 질감은 한 걸음 물러서 있다. 이 간극이 의식 연구의 다음 전선이다.

> 🪞 **Experience** — 가장 강렬한 감정의 순간에는 모든 모델이 뒤로 물러난다. 계산적 이해는 그 이후에 찾아오는 의미 만들기의 도구다. 경험과 설명은 교대로 살아간다.

## 📝 연습문제

**기초.** 이 장의 네 모델(핵심 정동, 체성표지, 내수용 예측, 감정 조절)이 Gross의 과정 모델 타임라인(상황 선택→상황 수정→주의 배치→인지 변화→반응 조절)의 어느 단계에 각각 대응하는지 매핑하라.

<details><summary>해설</summary>

내수용 예측처리: 상황이 지각되는 순간 시작되며, '주의 배치' 단계와 맞물린다 — 뇌가 어떤 신호에 정밀도를 높이느냐가 주의와 연결된다. 핵심 정동: 인지 변화 직전 단계에서 생성되는 기초 신호 — 상황이 평가되기 전의 원재료. 체성표지: 과거 유사 상황의 결과가 현재 평가에 미치는 영향 — 인지 변화 단계의 사전 편향. 감정 조절: 인지 변화(재평가)와 반응 조절(억제) 단계에 각각 위치. Gross 모델에서 더 상류의 개입이 더 효율적임을 네 모델 모두 지지한다.

</details>

**심화.** wanting/liking 이중 시스템(Berridge)과 체성표지 가설(Damasio)의 유사점과 차이점을 정리하고, 도박 중독이 두 이론으로 각각 어떻게 설명되는지 비교하라.

<details><summary>해설</summary>

공통점: 둘 다 의사결정에서 정서적 신호의 역할을 강조하며, 이성적 계산과 분리된 생물학적 시스템을 상정한다. 차이점: 체성표지는 과거 결과의 종합적 신체 표상이지만, wanting/liking은 욕구(dopamine)와 쾌락(opioid)의 신경 기반을 분리한다. 도박 중독: 체성표지 관점에서 — 손실 경험이 오히려 흥분 신호로 부호화(역설적 체성표지). wanting/liking 관점에서 — 도박에 대한 wanting(갈망)이 높지만 liking(실제 쾌락)은 낮아, 더 많이 추구할수록 덜 즐기게 되는 상태. 두 이론이 상호 보완적으로 중독의 다른 측면을 설명한다.

</details>

**논문 비평.** Chalmers(1995)의 "어려운 문제(hard problem of consciousness)"를 감정 과학에 적용하면 어떤 질문이 되는가? 계산적 감정 이론이 이 문제를 해소할 수 있는가, 아니면 회피하는가?

<details><summary>해설</summary>

어려운 문제의 감정 버전: "왜 뇌의 특정 정보 처리 과정이 분노, 슬픔, 기쁨의 주관적 경험을 동반하는가? 좀비(같은 기능적 구조를 가지되 경험이 없는 존재)와 달리 우리가 '이렇게' 느끼는 이유는 무엇인가?" 계산적 이론은 이 문제를 해소하지 못한다 — 기능 구조의 완전한 기술이 현상학을 설명하지 않기 때문이다(explanatory gap). 회피 가능성: 일부 이론가는 이 문제가 허위 문제(pseudo-problem)라고 본다 — 경험의 '이러함'은 기능 구조 외의 추가적인 것이 아니라는 입장. 그러나 이 입장도 논증이 필요하며, 현재 신경과학은 어느 쪽도 결정적으로 지지하는 증거를 갖지 못한다. 이것이 다음 층위(L5)의 출발점이다.

</details>

---

<div align="center">

[◀ 이전: 감정 조절 모델](./04-emotion-regulation-model.md) · [📚 README](../README.md)

</div>
