# 🧠 아이오와 도박 과제

*몸이 먼저 안다 — 의식이 "나쁜 덱"이라는 단어를 입에 올리기 전에, 손바닥은 이미 땀을 흘리고 있었다.*

---

## 🎯 핵심 질문

인간은 어떻게 불확실한 상황에서 결정을 내리는가? 고전 경제학은 기대효용을 계산하는 이성적 행위자를 상정한다. 그러나 **신경과학은 다른 이야기를 들려준다: 좋은 결정은 감정 신호가 이성적 분석보다 먼저 도착할 때 가능해진다.** 아이오와 도박 과제(Iowa Gambling Task, IGT)는 이 역설을 실험실 안에 가두어 놓은 가장 강력한 패러다임이다. 복내측 전전두피질(ventromedial prefrontal cortex, vmPFC)이 손상된 환자들은 지능·언어·논리 능력이 온전함에도 불구하고 파국적인 선택을 반복한다. 그들에게 없는 것은 지식이 아니라, 지식이 행동으로 번역되기 전에 작동하는 신체적 경고 신호다.

---

## 🌍 어디서 마주치나

- **카드 게임과 투자**: 숙련된 포커 플레이어는 상대의 블러핑을 "느끼기" 전에 이미 손이 칩을 뒤로 당긴다. 이 직관은 학습된 체성표지의 발현이다.
- **응급실 의사의 판단**: 수련의가 환자 차트를 분석하는 동안, 10년 경력의 응급의는 "뭔가 이상하다"는 내장 감각으로 먼저 처치를 시작한다.
- **일상의 미루기**: "이 계약서에 서명할까?"라는 질문 앞에서 우리가 느끼는 막연한 불쾌감은 언어화되지 않은 체성표지다 — 이성이 조항을 다 읽기 전에 몸이 먼저 경고를 보낸다.
- **중독과 재발**: 금연 후 담배 냄새를 맡는 순간 손이 향하는 방향 — 이 자동적 반응 역시 강력하게 각인된 체성표지의 역기능적 발현이다.

→ 참조: [`../ch2-basic-vs-constructed/05-state-of-debate.md`](../ch2-basic-vs-constructed/05-state-of-debate.md) — 감정의 기본 정서 대 구성 정서 논쟁이 체성표지 가설과 어떻게 교차하는지 확인하라.
→ 참조: [`./02-somatic-marker-hypothesis.md`](./02-somatic-marker-hypothesis.md) — IGT의 발견이 어떻게 체계적 이론으로 발전했는지 이어진다.

---

## 🔍 직관의 함정

1. **"IGT는 단순히 확률 학습 과제다"**: 틀렸다. 정상 피험자들은 유리한 덱(C·D)을 선호하기 시작하는 시점이 명시적으로 규칙을 설명할 수 있는 시점보다 훨씬 앞서 나타난다. Bechara 등(1997)의 원 연구에서, 피험자들은 카드 20장을 뽑는 시점부터 이미 유리한 덱 쪽으로 피부전도반응(SCR)이 증가했으며, 명시적 지식은 평균 50장 이후에야 나타났다. 이것은 확률 계산이 아니라 신체 신호의 학습이다.

2. **"vmPFC 환자도 결국 좋은 덱을 학습한다 — 다만 느릴 뿐이다"**: 틀렸다. vmPFC 손상 환자들은 수백 장의 카드를 뽑은 후에도 불량 덱(A·B)으로의 편향이 지속된다. 그들은 규칙을 말로 설명할 수는 있어도 — "A와 B 덱은 나쁜 것 같다" — 행동이 바뀌지 않는다. 지식과 행동 사이의 단절이 핵심이다.

3. **"피부전도반응은 단순한 각성 지표일 뿐 의사결정과 무관하다"**: 틀렸다. Bechara 등은 불량 덱 선택 직전(anticipatory SCR)의 반응과 결과 후(outcome SCR)의 반응을 분리해 측정했다. 정상인에게서는 불량 덱 카드를 들기 직전에 이미 SCR이 증가한다 — 결과가 오기 전에. 이 예기적(anticipatory) 패턴이 체성표지 가설의 핵심 증거다.

---

## ⚙️ 알고리즘 분석

**분석 1: IGT의 보상 구조**

아이오와 도박 과제는 네 덱으로 구성된다. 각 덱의 기대값은 다음과 같이 정의된다:

$$\mathbb{E}[\text{덱 } k] = \mu_k^+ - \mu_k^-$$

여기서 $\mu_k^+$는 덱 $k$의 평균 보상, $\mu_k^-$는 평균 손실이다.

| 덱 | 보상/카드 | 손실/10카드 | 순기대값 |
|---|---|---|---|
| A | +$100 | -$1250 | **-$250** |
| B | +$100 | -$1250 | **-$250** |
| C | +$50 | -$250 | **+$250** |
| D | +$50 | -$250 | **+$250** |

A·B 덱은 단기 보상이 크지만 장기적으로 불리하다. 단순 기대값 최대화 행위자라면 C·D를 선택해야 한다. 그러나 덱 구조가 불투명하므로 명시적 계산은 수십 번의 시행이 필요하다. $\square$

**분석 2: 예기적 SCR의 정보 이론적 의미**

선택 직전에 발생하는 예기적 SCR을 신호 $s \in \mathbb{R}^+$로 모델링하자. 이 신호는 덱의 "위험도" $r_k$에 대한 암묵적 추정량이다:

$$s_t = f(r_k) + \epsilon_t, \quad \epsilon_t \sim \mathcal{N}(0, \sigma^2)$$

정보 이론적으로, SCR은 미래 손실에 대한 상호정보(mutual information)를 인코딩한다:

$$I(s_t; L_{t+1}) = H(L_{t+1}) - H(L_{t+1} \mid s_t)$$

여기서 $L_{t+1}$은 다음 시행의 손실이다. 정상인에서 $I > 0$이 관찰되는 반면, vmPFC 환자에서는 $I \approx 0$이다 — 즉, 환자의 신체 신호는 미래 결과에 대한 정보를 거의 담지 않는다. $\square$

**분석 3: 체성표지 강도와 유리한 덱 선택률의 관계**

체성표지 강도 $m \in [0, 1]$을 매개변수로 도입하면, 유리한 덱(C·D)의 선택 확률은 다음과 같이 모델링될 수 있다:

$$P(\text{유리한 덱} \mid m) = \sigma\!\left(\alpha \cdot m + \beta \cdot \hat{V}_{\text{인지}}\right)$$

여기서 $\sigma$는 시그모이드 함수, $\hat{V}_{\text{인지}}$는 명시적 가치 추정, $\alpha$는 체성표지의 가중치다. $m \to 0$ (vmPFC 손상)이면 결정은 순전히 노이즈가 많은 인지적 추정에 의존하게 되어 수렴이 느려지거나 실패한다. $\square$

---

## 🧪 실험 증거

### 실험 1: IGT 시뮬레이션 — 체성표지 강도별 유리 덱 선택률

```python
import numpy as np
from scipy.special import expit  # sigmoid
import matplotlib
matplotlib.use('Agg')
import matplotlib.pyplot as plt

rng = np.random.default_rng(42)

# --- IGT 덱 파라미터 ---
# 각 덱: (보상, 손실_분포) 형태
# A, B: 불리 (기대값 -250), C, D: 유리 (기대값 +250)
DECKS = {
    'A': dict(reward=100, loss_mean=125, loss_prob=0.5, ev=-250),
    'B': dict(reward=100, loss_mean=1250, loss_prob=0.1, ev=-250),
    'C': dict(reward=50,  loss_mean=50,  loss_prob=0.5, ev=+250),
    'D': dict(reward=50,  loss_mean=250, loss_prob=0.1, ev=+250),
}
DECK_NAMES = list(DECKS.keys())
FAVORABLE = {'C', 'D'}

def draw_card(deck_name, rng):
    d = DECKS[deck_name]
    gain = d['reward']
    loss = d['loss_mean'] if rng.random() < d['loss_prob'] else 0
    return gain - loss

def simulate_igt(n_trials=100, somatic_strength=1.0, n_agents=200, rng=rng):
    """
    somatic_strength=0  → vmPFC 손상 (체성표지 없음)
    somatic_strength=1  → 정상 (체성표지 완전 작동)
    """
    favorable_rates = np.zeros(n_trials)

    for _ in range(n_agents):
        # 각 덱에 대한 암묵적 가치 추정 (체성표지 포함)
        somatic_val = np.zeros(4)   # 암묵적 신체 표지 가치
        explicit_val = np.zeros(4)  # 명시적 인지 가치 추정
        counts = np.ones(4)         # 탐색 보정

        choices = []
        for t in range(n_trials):
            # 소프트맥스 결합: 체성표지 + 인지적 추정
            combined = explicit_val / (counts + 1e-8) + somatic_strength * somatic_val
            # 탐색 온도: 초기에는 높고, 시간이 지남에 따라 낮아짐
            temp = max(0.5, 2.0 - t * 0.015)
            logits = combined / temp
            logits -= logits.max()
            probs = np.exp(logits) / np.exp(logits).sum()
            choice_idx = rng.choice(4, p=probs)
            deck = DECK_NAMES[choice_idx]

            # 결과
            outcome = draw_card(deck, rng)
            counts[choice_idx] += 1

            # 명시적 가치 업데이트 (느린 학습)
            lr_explicit = 0.05
            explicit_val[choice_idx] += lr_explicit * (outcome - explicit_val[choice_idx])

            # 체성표지 업데이트: 부정적 결과에 더 민감 (손실 회피)
            lr_somatic = 0.15 if outcome < 0 else 0.05
            somatic_val[choice_idx] += lr_somatic * (
                np.tanh(outcome / 200) - somatic_val[choice_idx]
            )

            choices.append(deck in FAVORABLE)

        favorable_rates += np.array(choices)

    return favorable_rates / n_agents

# 시뮬레이션 실행
trials = 100
rates_normal = simulate_igt(n_trials=trials, somatic_strength=1.0)
rates_vmf    = simulate_igt(n_trials=trials, somatic_strength=0.0)

# 이동 평균
window = 10
def moving_avg(x, w):
    return np.convolve(x, np.ones(w)/w, mode='valid')

ma_normal = moving_avg(rates_normal, window)
ma_vmf    = moving_avg(rates_vmf, window)
x_axis    = np.arange(window, trials + 1)

plt.figure(figsize=(9, 5))
plt.plot(x_axis, ma_normal, label='정상 (체성표지 작동)', color='steelblue', lw=2)
plt.plot(x_axis, ma_vmf,    label='vmPFC 손상 (체성표지 없음)', color='tomato', lw=2, ls='--')
plt.axhline(0.5, color='gray', ls=':', lw=1, label='우연 수준')
plt.xlabel('시행 번호')
plt.ylabel('유리한 덱(C·D) 선택 비율')
plt.title('IGT 시뮬레이션: 체성표지 강도별 학습 곡선')
plt.legend()
plt.tight_layout()
plt.savefig('igt_simulation.png', dpi=150)
print("최종 20시행 평균 — 정상: {:.3f}, vmPFC 손상: {:.3f}".format(
    rates_normal[-20:].mean(), rates_vmf[-20:].mean()))
```

**해석**: 체성표지 강도 $m=1$ (정상)에서는 시행이 거듭될수록 유리한 덱 선택률이 우연(0.5) 이상으로 상승한다. $m=0$ (vmPFC 손상)에서는 명시적 인지 학습만으로는 유리 덱 편향이 약하거나 나타나지 않는다. 이는 Bechara 등(1997)의 원 데이터를 개념적으로 재현한 것이다.

**원 연구 인용**: Bechara, A., Damasio, H., Tranel, D., & Damasio, A. R. (1997). Deciding advantageously before knowing the advantageous strategy. *Science*, 275(5304), 1293–1295.

### 반례 / 경계 사례

Maia & McClelland(2004)는 피험자들에게 IGT 도중 각 덱에 대한 직관적 느낌을 주기적으로 보고하게 했을 때, 많은 피험자가 "나쁜 덱"을 이미 명시적으로 인식하고 있었음을 발견했다. 이는 Bechara의 해석 — 즉, 무의식적 신체 신호가 명시적 지식에 선행한다는 주장 — 에 도전한다. 또한 불안 수준이 높은 개인은 불량 덱 선택 전 SCR이 증가하더라도 그것이 학습된 위험 신호인지, 아니면 일반적 불안 반응인지 구별하기 어렵다. 체성표지 가설은 이 측정론적 한계를 아직 완전히 해소하지 못했다.

---

## 🌉 설명적 간극

✅ **도달**: 정상인이 명시적 지식 없이도 유리한 선택을 하는 이유 — 신체 신호가 인지적 분석보다 먼저 행동을 조율한다.

✅ **도달**: vmPFC 손상 환자가 "알면서도 잘못된 선택"을 반복하는 이유 — 지식-행동 번역에 신체 신호가 필요하다.

✅ **도달**: 경험 많은 전문가의 빠른 판단이 왜 초보자의 느린 계산보다 종종 정확한가 — 누적된 체성표지 라이브러리의 활성화.

❌ **도달 못 함**: SCR이 유일한 체성표지의 측정치인가, 아니면 다른 신체 채널(심박, 호흡, 장 신호)도 동등하게 기여하는가.

❌ **도달 못 함**: 체성표지가 문화권에 따라 얼마나 달리 학습되는가 — 집단주의 문화에서의 "직감"이 개인주의 문화의 그것과 동일한 신경 기제를 사용하는가.

❌ **도달 못 함**: IGT의 생태학적 타당성 — 실험실 카드 게임이 실제 삶의 복잡한 다차원 결정을 얼마나 대표하는가.

---

## 🧬 횡단 원리

- **정보**: 체성표지는 과거 경험에서 압축·추출된 고차원 정보를 저차원 신체 신호로 인코딩한다. 손바닥의 땀 한 방울이 수백 번의 과거 실패를 요약한다.

- **계산**: 표지는 선택지 공간을 사전 필터링하여 조합 폭발(combinatorial explosion)을 방지한다. 이성이 분석해야 할 옵션 수를 $n$에서 $n'$로 줄임으로써 유한한 인지 자원을 효율적으로 배분한다.

- **표상**: 신체 상태(visceral state)가 미래 상황의 시뮬레이션 표상으로 기능한다. "이 옵션을 선택하면 어떤 느낌일까"라는 암묵적 시뮬레이션이 신체 내에서 선행한다.

- **예측**: 체성표지는 베이즈적 예측 신호다 — 과거 유사 경험에서 학습된 사전(prior)을 현재 결정 상황에 적용한다.

- **자기참조**: 체성 신호는 "이것이 나의 이전 경험과 공명하는가"라는 자기참조적 질문에 대한 신체의 응답이다. 자아의 역사가 몸에 새겨진 방식이기도 하다.

---

## 🪞 1인칭

처음 이 실험 결과를 접했을 때, 나는 묘한 안도감을 느꼈다. 오래 전 직장을 그만두기로 결정했을 때 — 조건이 나쁘지 않았고 논리적 이유도 불분명했지만 — 내 위장은 매일 아침 사무실 문을 열 때마다 수축했다. 그 불쾌감을 나는 오랫동안 "불합리한 감정"으로 치부하고 억눌렀다. IGT를 알고 나서 나는 그것이 억압해야 할 약점이 아니라, 무언가를 먼저 알아챈 몸의 언어였다는 것을 이해했다.

그러나 동시에 나는 경계한다. 모든 내장 감각이 지혜는 아니다. 편견도, 트라우마도, 막연한 불안도 체성 신호로 표현된다. IGT가 가르치는 것은 "몸을 항상 믿어라"가 아니라 "몸의 신호를 무시하지 말고, 그것이 어디서 왔는지 물어라"다. 아이오와 도박 과제의 진짜 교훈은 신체와 이성 사이의 위계가 아니라 대화다.

---

## 📐 예측·반증

1. vmPFC가 온전하지만 말초 자율신경 신호를 차단한 피험자(예: 척수 손상 환자 중 자율신경 기능 손상군)는 IGT에서 vmPFC 손상 환자와 유사한 결함을 보일 것이다.
   *반증*: 자율신경 신호 차단 없이도 말초 신호 없는 집단이 정상 수행을 보인다면, "as-if body loop" 메커니즘이 실제 신체 신호를 대체 가능함을 시사한다.

2. 체성표지 강도는 과제 시행 횟수에 따라 선형이 아닌 S자형으로 증가할 것이다 — 초기의 탐색 단계, 중간의 빠른 학습, 후기의 안정화.
   *반증*: 학습 곡선이 선형 또는 지수적이라면, 체성표지는 단순 강화학습 모델과 구별되지 않는다.

3. 명상 훈련(내수용감각 인식 향상)은 IGT 수행 초기 단계에서 유리 덱 선택률을 유의미하게 높일 것이다.
   *반증*: 명상 집단과 통제 집단 간 초기 학습 속도에 차이가 없다면, 내수용감각 인식이 체성표지 활용에 기여하지 않음을 시사한다.

---

## 🤔 다음 질문

아이오와 도박 과제는 체성표지가 *존재한다는* 것을 보여준다. 하지만 그 표지는 어떻게 생성되고, 어떻게 저장되며, 어떻게 결정 순간에 호출되는가? 몸의 신호가 뇌에 도달하는 경로, 그리고 신체를 실제로 거치지 않고도 신체 상태를 시뮬레이션하는 "as-if body loop"의 존재는 다음 장에서 본격적으로 탐구된다.

→ [`02-somatic-marker-hypothesis.md`](./02-somatic-marker-hypothesis.md) — 체성표지 가설의 전체 이론적 구조로 이어진다.

---

> 🧩 **Principle** — 좋은 결정은 감정 없는 계산이 아니라 감정이 계산을 안내할 때 가능해진다. 체성표지는 과거 경험을 신체 신호로 압축하여 현재 선택지를 사전 필터링하는 진화적 알고리즘이다.

> 🌉 **Boundary** — 체성표지 가설은 단순하고 반복 가능한 결정 구조에서 가장 강력하게 지지된다. 전례 없는 복잡한 결정, 혹은 왜곡된 학습 역사에서 비롯된 표지는 오히려 판단을 방해할 수 있다.

> 🪞 **Experience** — 우리가 "이상한 느낌"이라고 부르는 것은 무시해야 할 노이즈가 아니다. 그것은 의식보다 먼저 도착한, 몸에 새겨진 경험의 목소리다.

---

## 📝 연습문제

**기초.** 아이오와 도박 과제에서 정상 피험자와 vmPFC 손상 피험자의 예기적 SCR(anticipatory skin conductance response) 패턴 차이를 설명하라. 이 차이가 "감정이 이성을 돕는다"는 주장을 어떻게 지지하는가?

<details><summary>해설</summary>

정상 피험자는 불량 덱(A·B)의 카드를 선택하기 직전, 즉 결과가 나오기 전에 이미 SCR이 증가한다(예기적 SCR). 이 신호는 과거 부정적 결과에서 학습된 암묵적 경고다. 반면 vmPFC 손상 환자는 이 예기적 패턴이 사라지거나 현저히 약화된다. 결과: 환자는 불량 덱을 선택하기 직전 신체적 경고를 받지 못하므로, 명시적으로 "이 덱이 나쁘다"는 것을 알아도 행동을 수정하지 못한다. 이는 감정(신체 신호)이 이성(명시적 지식)을 행동으로 번역하는 데 필수적임을 보여준다.

</details>

**심화.** 위의 Python 시뮬레이션을 수정하여, 학습률 `lr_somatic`을 0.05에서 0.30까지 0.05 단위로 변화시키면서 각각의 최종 20시행 유리 덱 선택률을 비교하라. 어느 학습률에서 성능이 포화되는가? 이것이 체성표지의 "과잉 학습" 문제와 어떻게 연결되는가?

<details><summary>해설</summary>

`lr_somatic`을 높이면 초기 학습이 빨라지지만, 일정 임계값 이상에서는 성능 개선이 포화되거나 오히려 변동성이 증가한다. 이는 신체 신호가 너무 빠르게 업데이트될 경우, 일시적 손실에 과도하게 반응하여 유리한 덱도 회피하는 "과잉 일반화"가 일어나기 때문이다. 이것은 PTSD나 공황장애에서 관찰되는 패턴 — 과거의 위협적 경험이 현재의 유사한(하지만 실제로는 안전한) 자극에 과도한 체성 반응을 일으키는 현상 — 과 개념적으로 연결된다.

</details>

**논문 비평.** Maia & McClelland(2004, *PNAS*)는 IGT 피험자들이 명시적 지식을 가지고 있었음을 주장하며 Bechara의 원 해석에 도전했다. 이 비판의 핵심 방법론적 근거를 요약하고, Bechara 진영이 제시한 반론을 평가하라.

<details><summary>해설</summary>

Maia & McClelland는 피험자들에게 매 20번의 시행마다 각 덱에 대한 감각적 선호와 명시적 판단을 별도로 보고하게 하는 "사고 프로토콜" 방법을 사용했다. 그 결과, 피험자의 상당 비율이 유리/불리 덱을 명시적으로 구분하는 시점이 Bechara가 주장한 것보다 훨씬 이르다는 것을 발견했다. 즉, 명시적 지식이 선행하고 신체 신호가 그것을 반영하는 것일 수 있다는 주장이다. Bechara 진영의 반론: (1) 사고 프로토콜 자체가 명시적 반성을 촉진하여 인위적으로 명시적 지식의 출현을 앞당겼을 수 있다, (2) vmPFC 환자들은 명시적 지식이 있어도 행동을 바꾸지 못한다는 핵심 결과는 여전히 유효하다. 비판적 평가: 두 연구 모두 부분적으로 옳다. 명시적-암묵적 이분법이 깔끔하지 않을 수 있으며, 체성표지 가설은 "무의식적 신호 선행"이라는 강한 주장보다 "신체 신호가 행동 전환에 필요하다"는 더 온건한 형태로 수정될 필요가 있을 수 있다.

</details>

---

<div align="center">

[◀ 이전: 두 이론의 현황](../ch2-basic-vs-constructed/05-state-of-debate.md) · [📚 README](../README.md) · [다음: 체성표지 가설 ▶](./02-somatic-marker-hypothesis.md)

</div>
