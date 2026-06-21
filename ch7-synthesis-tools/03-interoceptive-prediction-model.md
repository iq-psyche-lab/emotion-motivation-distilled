# 🧠 내수용감각 예측처리 모델

*뇌는 심장 박동을 듣는 것이 아니라, 예측하고 틀렸을 때 비로소 느낀다.*

## 🎯 핵심 질문

우리는 공포영화를 볼 때 심장이 빠르게 뛴다는 것을 안다. 그런데 심장이 빠르게 뛰기 때문에 공포를 느끼는가, 아니면 공포를 느끼기 때문에 심장이 빠르게 뛰는가? James-Lange 이후의 현대적 질문은 더 날카롭다: **뇌는 신체 신호를 얼마나 정확하게 감지하고 있으며, 그 '정확성'이 감정 강도를 결정하는가?**

**핵심 논지: 뇌는 내수용감각(interoceptive signal, 예: 심박수)을 수동적으로 수신하는 것이 아니라 능동적으로 예측한다. 감정의 강도는 예측 오차 $\varepsilon = \text{실제} - \text{예측}$에 정밀도 가중치 $\pi$를 곱한 값에 비례하며, 동일한 신체 변화라도 뇌가 부여하는 정밀도에 따라 압도적 공황 또는 배경 잡음이 된다.**

## 🌍 어디서 마주치나

- 공황 장애 환자는 평범한 심박수 변동을 재앙적 신호로 해석한다. 내수용 예측의 정밀도($\pi$)가 과잉 조정된 상태 — 작은 오차가 거대한 경보로 증폭된다.
- 명상 숙련자는 심박을 감지하면서도 각성이 낮은 상태를 유지한다. 예측 오차는 비슷하지만, 정밀도 가중치를 하향 조정함으로써 신호를 중립적으로 처리한다.
- 운동 중 심박이 올라가도 위협감을 느끼지 않는다. 예측이 선제적으로 업데이트되어 오차가 최소화되기 때문이다.
- 약물로 심박수가 인위적으로 높아진 참가자들은 맥락에 따라 불안 또는 흥분을 보고한다(Valins, 1966; Schachter & Singer, 1962) — 내수용 신호가 범주적 감정으로 해석되는 과정이 맥락 의존적임을 보여준다.

→ **02** 「체성표지」: 체성표지의 각성 성분이 바로 내수용 예측 오차로 이해된다.  
→ **04** 「감정 조절」: 재평가는 예측 모델을, 억제는 표현 출력을 수정하는 서로 다른 메커니즘이다.

## 🔍 직관의 함정

1. **"뇌는 신체를 직접 느낀다"** — 신체는 뇌에 노이즈로 가득 찬 신호를 보낸다. 뇌가 경험하는 것은 원시 신호가 아니라 베이즈 추론의 결과물 — 예측과 오차의 가중 평균이다. '느낌'은 수신이 아니라 추론이다.

2. **"각성이 클수록 더 강한 감정이 된다"** — 각성 자체가 아니라 *예상하지 못한* 각성이 강한 감정 신호를 만든다. 마라톤 선수가 심박 180bpm을 경험해도 감정적 강도는 낮다 — 예측과 일치하기 때문이다. 공황 환자의 심박 100bpm이 압도적 공포가 되는 것은 예측과의 불일치 때문이다.

3. **"내수용감각 정확도가 높을수록 감정 지능이 높다"** — 내수용감각 정확도(interoceptive accuracy, IAcc)와 감정 처리 능력의 관계는 비선형적이다. 정확도가 과잉 높으면 과도한 신체 신호에 주의가 집중되어 오히려 감정 조절이 어려워질 수 있다(공황 장애, 신체화 장애의 특징).

## ⚙️ 알고리즘 분석

**분석 1: 예측 부호화 프레임워크** $\square$

내수용 예측처리를 계층적 예측 부호화로 기술한다. 뇌의 예측 신호 $\hat{x}_t$와 실제 내수용 신호 $x_t$ 사이의 예측 오차는:

$$\varepsilon_t = x_t - \hat{x}_t$$

각성 반응(felt arousal) $A_t$는 정밀도 가중 오차에 비례한다:

$$A_t = \pi_t \cdot |\varepsilon_t|$$

여기서 $\pi_t$는 현재 컨텍스트에서 뇌가 내수용 신호에 부여하는 정밀도(precision) — 신호 대 노이즈 비율의 추정치다.

**분석 2: 베이즈 업데이트 규칙** $\square$

예측은 오차를 통해 업데이트된다:

$$\hat{x}_{t+1} = \hat{x}_t + \kappa \cdot \varepsilon_t$$

여기서 $\kappa \in (0,1)$은 학습률(precision-weighted step size). 정밀도가 높을수록($\pi$ 크면) $\kappa$도 크게 설정되어 예측이 빠르게 갱신된다. 장기적으로 $\hat{x}_t \to x_t$이 되어 예측 오차가 줄어들고 각성이 감소한다.

**분석 3: 정밀도 조절과 감정 증폭** $\square$

정밀도 $\pi_t$는 맥락(위협 상황, 내부 상태, 과거 경험)에 따라 동적으로 조정된다:

$$\pi_t = \pi_0 \cdot \exp(\gamma \cdot C_t)$$

여기서 $C_t$는 위협 맥락 지수, $\gamma$는 맥락 민감도다. 공황 장애는 $\gamma$가 과도하게 크거나 $\pi_0$가 만성적으로 높은 상태로 모형화할 수 있다:

$$A_t^{\text{공황}} = \pi_t^{\text{high}} \cdot |\varepsilon_t| \gg A_t^{\text{정상}} = \pi_t^{\text{normal}} \cdot |\varepsilon_t|$$

동일한 $\varepsilon_t$에서 공황 장애 환자가 더 강한 각성을 경험하는 이유가 수식으로 명확해진다.

## 🧪 실험 증거

### 실험 1: 내수용 예측처리 시뮬레이션

아래 코드는 심박수 예측·오차·각성의 시간적 동역학을 시뮬레이션하고, 정밀도 파라미터 변화가 감정 강도를 어떻게 증폭시키는지 보여준다.

```python
import numpy as np
import matplotlib.pyplot as plt
from scipy.signal import savgol_filter

np.random.seed(2024)

# ─── 파라미터 설정 ─────────────────────────────────────────
n_steps = 300       # 시뮬레이션 스텝 (각 스텝 = 약 1초)
dt = 1.0

# 심박수 시나리오: 평온 → 위협 사건 → 회복
def generate_hr_signal(n_steps):
    """실제 심박수 신호 생성 (bpm 단위, 정규화됨)"""
    hr = np.zeros(n_steps)
    # 기준선 (~70bpm, 정규화 0)
    hr[:100] = np.random.normal(0, 0.05, 100)
    # 위협 사건 (100~150: 급격 상승)
    rise = np.linspace(0, 1.0, 50)
    hr[100:150] = rise + np.random.normal(0, 0.05, 50)
    hr[150:200] = 1.0 + np.random.normal(0, 0.05, 50)  # 유지
    # 회복 (200~300)
    fall = np.linspace(1.0, 0, 100)
    hr[200:300] = fall + np.random.normal(0, 0.05, 100)
    return hr

actual_hr = generate_hr_signal(n_steps)

def simulate_interoceptive_model(actual_hr, precision, kappa_base=0.1, context_gamma=2.0):
    """
    precision: 기본 정밀도 (공황=high, 정상=medium, 명상=low)
    kappa_base: 기본 학습률
    context_gamma: 위협 맥락 민감도
    """
    n = len(actual_hr)
    predicted_hr = np.zeros(n)
    pred_error = np.zeros(n)
    felt_arousal = np.zeros(n)
    precision_t = np.zeros(n)

    # 위협 맥락 지수 (사건 발생 시 급증)
    context = np.zeros(n)
    context[95:160] = np.hstack([np.linspace(0, 1, 65)])
    end2 = min(220, n)
    context[160:end2] = np.linspace(1, 0, end2 - 160)

    predicted_hr[0] = 0.0  # 초기 예측: 기준선

    for t in range(1, n):
        # 정밀도: 맥락에 따라 동적 조정
        pi_t = precision * np.exp(context_gamma * context[t] * precision)
        precision_t[t] = pi_t

        # 예측 오차
        eps = actual_hr[t] - predicted_hr[t-1]
        pred_error[t] = eps

        # 느껴지는 각성
        felt_arousal[t] = pi_t * abs(eps)

        # 예측 업데이트 (정밀도 가중 학습률)
        kappa = kappa_base * pi_t / (1 + pi_t)
        predicted_hr[t] = predicted_hr[t-1] + kappa * eps

    return predicted_hr, pred_error, felt_arousal, precision_t


# ─── 세 조건 시뮬레이션 ──────────────────────────────────────
conditions = {
    '명상 숙련자\n(π=0.3)':  {'precision': 0.3,  'color': '#27AE60', 'ls': '-'},
    '정상\n(π=1.0)':         {'precision': 1.0,  'color': '#2980B9', 'ls': '-'},
    '공황 장애\n(π=3.0)':   {'precision': 3.0,  'color': '#E74C3C', 'ls': '-'},
}

results = {}
for label, params in conditions.items():
    pred, err, arousal, prec = simulate_interoceptive_model(
        actual_hr, params['precision']
    )
    results[label] = {'pred': pred, 'err': err, 'arousal': arousal, 'prec': prec}

# ─── 시각화 ─────────────────────────────────────────────────
fig, axes = plt.subplots(4, 1, figsize=(12, 12), sharex=True)
fig.suptitle('내수용감각 예측처리 모델\n동일 심박 변화, 다른 감정 강도', 
             fontsize=13, fontweight='bold')

t_axis = np.arange(n_steps)

# 1. 실제 심박수
ax0 = axes[0]
ax0.plot(t_axis, actual_hr, 'k-', linewidth=2, label='실제 심박 변화 (정규화)')
ax0.axvspan(100, 200, alpha=0.1, color='red', label='위협 사건 구간')
ax0.set_ylabel('심박 (정규화)', fontsize=9)
ax0.legend(fontsize=8)
ax0.grid(alpha=0.3)
ax0.set_title('① 자극: 위협 사건 전·중·후 심박수 변화', fontsize=10)

# 2. 예측 신호 비교
ax1 = axes[1]
for label, params in conditions.items():
    color = params['color']
    ax1.plot(t_axis, results[label]['pred'],
             color=color, linewidth=1.5, linestyle='--',
             label=f'예측 ({label.split(chr(10))[0]})')
ax1.plot(t_axis, actual_hr, 'k:', linewidth=1, alpha=0.5, label='실제')
ax1.set_ylabel('예측 심박', fontsize=9)
ax1.legend(fontsize=7, ncol=2)
ax1.grid(alpha=0.3)
ax1.set_title('② 뇌의 예측 신호 (π가 클수록 빠르게 갱신)', fontsize=10)

# 3. 예측 오차
ax2 = axes[2]
for label, params in conditions.items():
    color = params['color']
    smooth_err = savgol_filter(np.abs(results[label]['err']), 11, 3)
    ax2.plot(t_axis, smooth_err, color=color, linewidth=1.5,
             label=f'|ε| ({label.split(chr(10))[0]})')
ax2.set_ylabel('예측 오차 |ε|', fontsize=9)
ax2.legend(fontsize=8)
ax2.grid(alpha=0.3)
ax2.set_title('③ 예측 오차 크기 (빠른 갱신 = 오차 빨리 감소)', fontsize=10)

# 4. 느껴지는 각성 (핵심!)
ax3 = axes[3]
for label, params in conditions.items():
    color = params['color']
    smooth_arousal = savgol_filter(results[label]['arousal'], 15, 3)
    smooth_arousal = np.clip(smooth_arousal, 0, None)
    ax3.plot(t_axis, smooth_arousal, color=color, linewidth=2.5,
             label=label.replace('\n', ' '))
    ax3.fill_between(t_axis, 0, smooth_arousal, alpha=0.1, color=color)
ax3.set_ylabel('느껴지는 각성\n(π × |ε|)', fontsize=9)
ax3.set_xlabel('시간 (초)', fontsize=9)
ax3.legend(fontsize=8)
ax3.grid(alpha=0.3)
ax3.set_title('④ 감정적 각성 강도: 동일 자극에서 극적으로 다른 반응', fontsize=10)

plt.tight_layout()
plt.savefig('interoceptive_prediction_model.png', dpi=150, bbox_inches='tight')
plt.show()

# 정량 요약
print("\n=== 위협 사건 구간(100-200초) 평균 각성 ===")
for label in conditions:
    mean_arousal = results[label]['arousal'][100:200].mean()
    print(f"  {label.replace(chr(10),' ')}: {mean_arousal:.4f}")
```

### 실험 2: 정밀도 파라미터 스윕 — 감정 강도 비선형성

```python
import numpy as np
import matplotlib.pyplot as plt

np.random.seed(42)

# 정밀도 범위 탐색
precisions = np.linspace(0.1, 5.0, 50)
n_steps = 200

# 위협 사건 포함 자극
actual = np.zeros(n_steps)
actual[70:130] = np.hstack([np.linspace(0, 1, 20), np.ones(20)*1, np.linspace(1, 0, 20)])
actual += np.random.normal(0, 0.03, n_steps)

peak_arousals = []
recovery_times = []

for prec in precisions:
    _, err, arousal, _ = simulate_interoceptive_model(actual, precision=prec)
    peak_arousals.append(arousal[60:140].max())

    # 회복 시간: 피크 이후 각성이 피크의 10%로 내려가는 시점
    peak_t = np.argmax(arousal[60:140]) + 60
    post_peak = arousal[peak_t:]
    threshold = arousal[peak_t] * 0.1
    rec_indices = np.where(post_peak < threshold)[0]
    rec_time = rec_indices[0] if len(rec_indices) > 0 else n_steps - peak_t
    recovery_times.append(rec_time)

fig, (ax1, ax2) = plt.subplots(1, 2, figsize=(11, 5))
fig.suptitle('정밀도(π)와 감정 반응 비선형성', fontsize=12, fontweight='bold')

ax1.plot(precisions, peak_arousals, 'b-o', markersize=4, linewidth=2)
ax1.set_xlabel('정밀도 π', fontsize=10)
ax1.set_ylabel('피크 각성 강도', fontsize=10)
ax1.set_title('π → 감정 강도 (초선형 증가)', fontsize=10)
ax1.axvline(1.0, color='green', linestyle='--', alpha=0.7, label='정상 범위')
ax1.axvline(3.0, color='red', linestyle='--', alpha=0.7, label='공황 수준')
ax1.legend(fontsize=9)
ax1.grid(alpha=0.3)

ax2.plot(precisions, recovery_times, 'r-s', markersize=4, linewidth=2)
ax2.set_xlabel('정밀도 π', fontsize=10)
ax2.set_ylabel('회복 시간 (스텝)', fontsize=10)
ax2.set_title('π → 회복 지연 (높은 π = 느린 회복)', fontsize=10)
ax2.axvline(1.0, color='green', linestyle='--', alpha=0.7, label='정상 범위')
ax2.axvline(3.0, color='red', linestyle='--', alpha=0.7, label='공황 수준')
ax2.legend(fontsize=9)
ax2.grid(alpha=0.3)

plt.tight_layout()
plt.savefig('precision_sweep.png', dpi=150, bbox_inches='tight')
plt.show()
```

### 반례 / 경계 사례

내수용감각 연구의 가장 큰 반례는 **척수 손상 환자**다. 높은 수준의 척수 손상으로 신체 내수용 신호가 차단된 환자들도 감정을 경험한다 — 위협적 상황에서의 분노, 슬픔, 즐거움. Hohwy(2013)는 이를 "몸 없는 감정"으로 기술하며 뇌 내부 모델만으로도 감정이 가능함을 시사한다. 이는 순수 말초 이론(James-Lange)에 대한 강력한 반례이며, 예측 부호화 프레임워크를 지지한다 — 뇌는 실제 신체 신호 없이도 내부 예측 모델을 작동시킬 수 있기 때문이다.

## 🌉 설명적 간극

✅ 내수용 예측처리 모델이 설명하는 것:
- 동일한 생리적 각성이 다른 강도의 감정으로 경험되는 현상
- 공황 장애의 '재앙화': 작은 심박 변동이 압도적 공포가 되는 메커니즘
- 명상이 감정 반응성을 낮추는 원리: 정밀도 조절 학습
- 예기적 불안: 아직 발생하지 않은 내수용 신호에 대한 예측 오차

❌ 내수용 예측처리 모델이 설명하지 못하는 것:
- 왜 예측 오차가 '두려움으로 느껴지는가' — 오차가 공포의 질감을 생성하는 메커니즘
- 다른 감각 채널(시각, 청각)이 동일 각성 신호를 어떻게 다른 감정 범주로 해석시키는지
- 정밀도 파라미터 자체가 어떻게 결정되고 장기적으로 변화하는지의 학습 규칙
- 사회적 맥락이 내수용 해석에 영향을 주는 톱다운 경로

## 🧬 횡단 원리

**정보**: 내수용 신호는 저대역 노이즈 채널이다. 뇌는 고대역 예측 모델로 이 채널의 정보를 증폭한다.  
**계산**: 감정 강도 = 정밀도 × 예측 오차 — 이 단순 곱셈이 개인차, 장애, 맥락 효과를 통합 설명한다.  
**표상**: 느껴지는 각성은 세계 표상이 아니라 자기 신체에 대한 예측 표상의 잔차다.  
**예측**: 뇌는 신체를 수동적으로 읽는 게 아니라 신체의 다음 상태를 능동적으로 예측한다.  
**자기참조**: 내수용 예측 모델은 '나의 신체'에 대한 가장 기본적인 자기 모델이다 — 자아의 생리적 토대.

## 🪞 1인칭

발표를 앞두고 위장이 조여드는 느낌. 그것을 "긴장"이라 명명하면 이미 해석이 시작된 것이다. 순수한 내수용 신호는 다만 압박과 가속이었을 뿐이다. 뇌는 그 신호가 예상보다 강함을 감지하고 — 예측 오차 — 그것에 "무언가 중요한 일이 벌어지고 있다"는 가중치를 부여했다. 내가 경험한 긴장은 실제로는 예측과의 불일치였다.

이 관점이 처음에는 나의 경험을 축소하는 것처럼 느껴질 수 있다. "당신의 두려움은 그냥 예측 오차다"라는 말은 차갑다. 그러나 반대로 생각하면 해방적이기도 하다: 오차의 크기는 정밀도 조절로 바꿀 수 있다. 명상, 점진적 노출, 인지 재평가 — 이 모든 것이 $\pi$를 조정하는 실천이다. 두려움은 고정된 사실이 아니라 조정 가능한 파라미터다.

## 📐 예측·반증

1. 심박이 빠를 것으로 예상된 참가자(운동 전)는 동일한 심박 상승에 대해 낮은 감정 강도를 보고해야 한다. *반증*: 예측 여부와 무관하게 감정 강도가 동일하다면 예측 오차 이론 약화.

2. 내수용감각 정확도가 높은 개인은 낮은 개인보다 정밀도 조절 범위가 넓어야 하며, 맥락에 따른 감정 강도 변동이 더 커야 한다. *반증*: 정확도와 맥락 민감성 간 상관이 없다면 정확도-정밀도 연결 의심.

3. 베이즈 예측 업데이트를 방해하는 처치(예: 인지 부하)는 자극 이후 각성 회복을 지연시켜야 한다. *반증*: 인지 부하가 각성 회복에 영향을 주지 않으면 예측 부호화 기제 의심.

4. 공황 장애 치료(노출 치료)는 행동적 변화 없이도 내수용 정밀도 파라미터(SCR 반응성으로 측정)를 감소시켜야 한다. *반증*: 치료 후 행동이 개선되었는데 정밀도 지표가 불변이면 치료 메커니즘이 정밀도 조절이 아님.

## 🤔 다음 질문

뇌가 내수용 예측 오차를 줄이는 방법에는 두 가지가 있다: 예측 모델을 바꾸거나(재평가), 외부 표현을 억제하거나(억제). 이 두 전략은 얼마나 다른 비용과 효과를 가지는가?

→ 「감정 조절 모델」에서 재평가 vs 억제의 시간적 비용-효과 프로필을 계산 모델로 비교한다.

---

> 🧩 **Principle** — 감정의 강도는 신체 변화의 크기가 아니라 예측 오차에 정밀도를 곱한 값이다. 동일한 심장 박동이 공황 또는 평온이 될 수 있는 것은 $\pi$의 차이 때문이다.

> 🌉 **Boundary** — 이 모델은 감정 강도를 설명하지만 감정의 질 — 공포와 흥분이 '다르게 느껴지는' 이유 — 는 여전히 미결이다. 오차와 정밀도는 강도의 산술이지, 질감의 기원이 아니다.

> 🪞 **Experience** — 예상치 못한 심박 상승에 불안이 치솟을 때, 뇌는 틀린 예측을 수정하고 있다. 그 수정 과정의 중간 산물이 당신이 '두려움'이라고 부르는 것이다.

## 📝 연습문제

**기초.** 내수용 예측처리 모델에서 정밀도 π가 높을 때와 낮을 때 각각 어떤 임상적 상태에 해당하는가? 각각의 적응적·비적응적 측면을 서술하라.

<details><summary>해설</summary>

높은 π: 공황 장애, PTSD, 불안 장애 — 작은 신체 변화가 큰 감정 반응을 일으켜 과잉 경계 상태. 비적응적이나, 진화적으로는 실제 위협이 많은 환경에서 빠른 경보 시스템으로 기능했다. 낮은 π: 해리 장애, 일부 우울증 상태, 또는 명상 훈련 후 — 신체 신호를 거의 감지하지 못해 자기 상태 모니터링이 약화될 수 있다. 완전히 낮은 π는 신체 기반 의사결정(체성표지)도 약화시킨다.

</details>

**심화.** 동일한 위협 자극에 대해 공황 장애 환자가 정상인보다 더 오래 각성이 지속되는 이유를 예측 업데이트 속도 κ와 정밀도 π의 관계로 설명하라.

<details><summary>해설</summary>

κ = κ_base × π / (1 + π) 식에서 π가 매우 크면 κ→κ_base(포화)된다. 그러나 동시에 π가 크면 초기 오차 자체가 크게 증폭되어 예측이 실제에 수렴하는 데 더 많은 스텝이 필요하다. 또한 공황 장애에서는 각성이 높아지면 π가 더 높아지는 양성 피드백 루프(interoceptive hypervigilance)가 작동해 회복을 더욱 지연시킨다. 수식으로: A_t = π_t × |ε_t|이고 π_t가 A_t와 비례하면 자기 증폭(self-amplifying) 시스템이 된다.

</details>

**논문 비평.** Seth(2021)의 "controlled hallucination" 개념은 내수용 예측처리를 어떻게 확장하는가? 이 확장이 감정의 현상학적 설명에 어떤 새로운 문제를 제기하는가?

<details><summary>해설</summary>

Seth는 지각 자체가 예측 부호화의 산물 — "통제된 환각" — 이라고 주장하며, 감정 경험도 마찬가지로 내부 모델이 생성한 구성물이라고 확장한다. 이것은 감정의 실재성 문제를 제기한다: 구성된 감정 경험은 얼마나 신뢰할 수 있는 자기 정보인가? 새로운 문제: (1) 구성된 감정과 비구성된 감정을 어떻게 구별하는가? (2) 감정의 '정확성'이란 무엇인가 — 예측 모델의 적합도인가, 실제 신체 상태와의 일치도인가? (3) 환각적 감정(감정이 신체와 무관하게 구성되는 경우)이 가능한가?

</details>

---

<div align="center">

[◀ 이전: 체성표지 의사결정 모델](./02-somatic-marker-model.md) · [📚 README](../README.md) · [다음: 감정 조절 모델 ▶](./04-emotion-regulation-model.md)

</div>
