# 🧠 핵심 정동 공간 시각화

*감정은 미리 조각된 조각상이 아니라, 원재료에서 빚어지는 공예품이다 — 그리고 그 원재료는 단 두 차원으로 기술될 수 있다.*

## 🎯 핵심 질문

감정은 몇 개이며, 어떻게 배열되는가? 우리는 "기쁨", "분노", "슬픔" 같은 명칭이 마치 자연의 절개선처럼 존재한다고 느끼지만, 뇌가 실제로 계산하는 것은 불연속적 범주인가, 아니면 연속적 차원 공간의 한 점인가?

**핵심 논지: 감정 경험의 가장 경제적인 표상은 '핵심 정동(core affect)'이라 불리는 2차원 연속 공간 — 가(valence, 쾌-불쾌 축)과 각성(arousal, 고-저 에너지 축) — 이며, 범주 명칭은 이 공간에 문화·맥락이 씌운 레이블에 불과하다.**

## 🌍 어디서 마주치나

- 면접 전 심장이 빠르게 뛴다. 그것이 설렘인가 불안인가는 상황 해석에 달려 있다. 동일한 생리 신호가 두 범주에 모두 속할 수 있다.
- 장례식장에서 오래된 친구를 만나 어색하게 웃는다. 슬픔과 따뜻함이 동시에 존재하는 이 상태는 어느 범주에도 깔끔하게 들어맞지 않는다.
- 운동 직후의 피로는 불쾌하면서도 활기차다 — 낮은 가치, 높은 각성. 평온한 명상은 쾌적하면서도 에너지가 낮다 — 높은 가치, 낮은 각성.
- 임상 우울증은 낮은 가치와 낮은 각성이 만성화된 상태로 기술된다. 조증 삽화는 높은 각성과 가변적 가치의 영역에서 진동한다.

→ **02** 「체성표지」: 가치(valence)가 의사결정에서 어떻게 신체 신호로 구현되는지 살펴본다.  
→ **03** 「내수용 예측」: 각성(arousal)이 예측 오차의 함수로 어떻게 생성되는지 추적한다.

## 🔍 직관의 함정

1. **"감정은 6가지 기본 표정으로 나뉜다"** — Ekman의 보편 감정론은 수십 년간 교과서를 지배했지만, 메타분석(Lindquist et al., 2011; Barrett, 2017)은 뇌 손상·문화 간 연구에서 엄격한 불연속 범주 지지 증거가 매우 제한적임을 보인다. '공포' 신경 회로를 제거해도 공포 경험이 완전히 소멸되지 않는다.

2. **"각성이 높으면 감정이 강하고, 낮으면 약하다"** — 각성은 강도를 결정하지 않는다. 평온한 행복(높은 가치, 낮은 각성)은 강도 면에서 충분히 선명한 경험이다. 각성은 감정 공간의 한 축일 뿐, 전체 강도를 포괄하지 않는다.

3. **"차원 모델은 감정의 질감(qualia)을 설명한다"** — 이것이 이 장 전체의 핵심 긴장이다. 차원 모델은 감정의 위치를 기술하지만, 분노가 '이렇게' 느껴지는 것과 슬픔이 '저렇게' 느껴지는 것의 현상학적 차이를 산출하지는 못한다. 지도는 영토가 아니다.

## ⚙️ 알고리즘 분석

**분석 1: Russell 원형 모델의 수학적 구조** $\square$

핵심 정동 공간을 $\mathcal{A} = \mathbb{R}^2$로 정의하자. 임의의 감정 상태 $e$는 다음과 같이 표현된다:

$$e = (v, a) \quad v \in [-1, +1], \quad a \in [-1, +1]$$

여기서 $v$는 가치(valence), $a$는 각성(arousal)이다. 두 축은 서로 직교하며, 감정 범주는 이 공간의 특정 영역에 대한 확률 분포로 기술된다:

$$P(\text{label} = k \mid e) = \text{softmax}\bigl(\mathbf{w}_k \cdot [v, a] + b_k\bigr)$$

즉, 범주 레이블은 연속 공간에 대한 선형(또는 비선형) 구획화다.

**분석 2: 범주 모델과 차원 모델의 예측 차이** $\square$

범주 모델은 감정 간 경계를 불연속 클리프(cliff)로 예측한다 — 자극 강도가 미묘하게 달라질 때 지각된 감정이 갑자기 범주를 전환해야 한다. 차원 모델은 연속적 이동을 예측한다:

$$\Delta e = \alpha \Delta s \quad (\alpha > 0, \; s = \text{자극 강도})$$

경험적으로, 감정 보고는 대부분 연속적 이동을 따른다 (Russell, 1980; Posner et al., 2005). 범주 경계 효과는 있지만 약하고, 언어적 맥락에 민감하다.

**분석 3: 차원 회전과 개인차** $\square$

일부 연구자는 두 축이 45도 회전된 형태 — 긍정적 정동(Positive Affect, PA)과 부정적 정동(Negative Affect, NA) — 로 더 잘 포착된다고 주장한다 (Watson & Tellegen, 1985):

$$\text{PA} = \frac{v + a}{\sqrt{2}}, \quad \text{NA} = \frac{-v + a}{\sqrt{2}}$$

이 회전은 측정 구조에 따라 더 안정적인 개인차를 설명할 수 있으나, 원형 구조 자체를 부정하지는 않는다.

## 🧪 실험 증거

### 실험 1: Russell 원형 시각화 및 범주 vs 차원 비교

아래 코드는 Russell(1980)의 좌표계를 기반으로 8개 감정을 배치하고, 범주 모델(각 감정이 독립 섬)과 차원 모델(연속 공간의 점)을 대조하여 시각화한다.

```python
import numpy as np
import matplotlib.pyplot as plt
import matplotlib.patches as mpatches
from matplotlib.colors import LinearSegmentedColormap

# Russell(1980) circumplex 좌표 (valence, arousal) — 표준화된 근사값
emotions = {
    '기쁨':    ( 0.85,  0.60),
    '흥분':    ( 0.60,  0.85),
    '분노':    (-0.65,  0.80),
    '공포':    (-0.60,  0.75),
    '슬픔':    (-0.80, -0.55),
    '혐오':    (-0.75, -0.30),
    '평온':    ( 0.70, -0.60),
    '지루함':  (-0.30, -0.75),
    '놀람':    ( 0.10,  0.80),
}

fig, axes = plt.subplots(1, 2, figsize=(14, 6))
fig.suptitle('핵심 정동 공간: 범주 모델 vs 차원 모델', fontsize=14, fontweight='bold')

colors = ['#E74C3C','#E67E22','#F39C12','#27AE60','#2980B9','#8E44AD','#16A085','#7F8C8D','#2C3E50']

# --- 패널 1: 범주 모델 (각 감정이 독립 영역) ---
ax1 = axes[0]
ax1.set_facecolor('#F8F9FA')
ax1.set_title('범주 모델\n(각 감정 = 불연속 섬)', fontsize=12)

for (name, (v, a)), color in zip(emotions.items(), colors):
    circle = plt.Circle((v, a), 0.13, color=color, alpha=0.35, zorder=2)
    ax1.add_patch(circle)
    ax1.scatter(v, a, s=80, color=color, zorder=3, edgecolors='white', linewidths=1.5)
    ax1.annotate(name, (v, a), textcoords='offset points',
                 xytext=(8, 4), fontsize=9, color='#2C3E50')

ax1.axhline(0, color='gray', linewidth=0.7, linestyle='--')
ax1.axvline(0, color='gray', linewidth=0.7, linestyle='--')
ax1.set_xlim(-1.2, 1.2)
ax1.set_ylim(-1.2, 1.2)
ax1.set_xlabel('가치 (Valence) →', fontsize=10)
ax1.set_ylabel('각성 (Arousal) →', fontsize=10)
ax1.text(-1.15, 1.1, '높은 각성', fontsize=8, color='gray')
ax1.text(-1.15,-1.15, '낮은 각성', fontsize=8, color='gray')
ax1.text( 0.5, -1.15, '쾌적', fontsize=8, color='gray')
ax1.text(-1.15,-1.15, '불쾌', fontsize=8, color='gray', ha='right')

# 범주 경계 강조 (임의의 보로노이 느낌 구획)
theta = np.linspace(0, 2 * np.pi, 360)
ax1.plot(np.cos(theta), np.sin(theta), 'k--', linewidth=0.8, alpha=0.3)

# --- 패널 2: 차원 모델 (연속 그라디언트 공간) ---
ax2 = axes[1]
ax2.set_title('차원 모델\n(연속 그라디언트 공간)', fontsize=12)

# 배경 그라디언트: valence × arousal → 색상 매핑
x = np.linspace(-1, 1, 200)
y = np.linspace(-1, 1, 200)
X, Y = np.meshgrid(x, y)
# 색 공간: valence -> 적-청, arousal -> 명도
Z_hue = (X + 1) / 2          # 0(불쾌) ~ 1(쾌)
Z_brightness = (Y + 1) / 2   # 0(낮음) ~ 1(높음)
RGB = np.zeros((*X.shape, 3))
RGB[:, :, 0] = 1 - Z_hue          # R: 불쾌일수록 높음
RGB[:, :, 1] = Z_hue * 0.7        # G
RGB[:, :, 2] = Z_hue * 0.5 + 0.2  # B
RGB[:, :, :] *= (0.4 + 0.6 * Z_brightness[:, :, np.newaxis])
RGB = np.clip(RGB, 0, 1)

ax2.imshow(RGB, extent=[-1, 1, -1, 1], origin='lower', aspect='auto', alpha=0.6)

for (name, (v, a)), color in zip(emotions.items(), colors):
    ax2.scatter(v, a, s=100, color=color, zorder=5, edgecolors='white', linewidths=1.5)
    ax2.annotate(name, (v, a), textcoords='offset points',
                 xytext=(8, 4), fontsize=9, color='white',
                 fontweight='bold',
                 bbox=dict(boxstyle='round,pad=0.2', facecolor=color, alpha=0.6))

ax2.axhline(0, color='white', linewidth=0.7, linestyle='--', alpha=0.7)
ax2.axvline(0, color='white', linewidth=0.7, linestyle='--', alpha=0.7)
ax2.set_xlim(-1.1, 1.1)
ax2.set_ylim(-1.1, 1.1)
ax2.set_xlabel('가치 (Valence) →', fontsize=10)
ax2.set_ylabel('각성 (Arousal) →', fontsize=10)
ax2.set_facecolor('#1a1a2e')

# Watson & Tellegen 회전축 표시
angle = np.pi / 4
ax2.annotate('', xy=(np.cos(angle)*0.9, np.sin(angle)*0.9),
             xytext=(0, 0), arrowprops=dict(arrowstyle='->', color='yellow', lw=1.5))
ax2.text(0.55, 0.75, 'PA', color='yellow', fontsize=9, fontweight='bold')
ax2.annotate('', xy=(-np.cos(angle)*0.9, np.sin(angle)*0.9),
             xytext=(0, 0), arrowprops=dict(arrowstyle='->', color='orange', lw=1.5))
ax2.text(-0.85, 0.6, 'NA', color='orange', fontsize=9, fontweight='bold')

plt.tight_layout()
plt.savefig('core_affect_space.png', dpi=150, bbox_inches='tight')
plt.show()
print("시각화 완료: core_affect_space.png")
```

### 실험 2: 연속 이동 vs 범주 점프 시뮬레이션

```python
import numpy as np
import matplotlib.pyplot as plt

np.random.seed(42)
n_steps = 60
t = np.linspace(0, 1, n_steps)

# 자극 강도가 점진적으로 증가하는 시나리오
stimulus = np.linspace(-1, 1, n_steps)  # 불쾌 → 쾌적으로 이동

# 차원 모델: 연속 이동 (노이즈 포함)
dim_valence = stimulus + np.random.normal(0, 0.05, n_steps)

# 범주 모델: 역치 기반 불연속 점프 (3개 범주: 부정/중립/긍정)
cat_valence = np.where(stimulus < -0.33, -0.8,
              np.where(stimulus < 0.33, 0.0, 0.8)) + np.random.normal(0, 0.03, n_steps)

fig, (ax1, ax2) = plt.subplots(2, 1, figsize=(10, 6), sharex=True)
fig.suptitle('감정 전환: 연속 이동(차원) vs 불연속 점프(범주)', fontsize=13)

ax1.plot(t, dim_valence, 'b-o', markersize=3, label='차원 모델 (연속)')
ax1.axhline(0, color='gray', linestyle='--', linewidth=0.7)
ax1.set_ylabel('보고된 가치', fontsize=10)
ax1.legend(fontsize=9)
ax1.set_ylim(-1.3, 1.3)
ax1.fill_between(t, dim_valence, 0, alpha=0.15, color='blue')

ax2.step(t, cat_valence, 'r-', where='mid', label='범주 모델 (불연속)', linewidth=2)
ax2.axhline(0, color='gray', linestyle='--', linewidth=0.7)
ax2.set_ylabel('보고된 가치', fontsize=10)
ax2.set_xlabel('자극 강도 진행 (불쾌 → 쾌적)', fontsize=10)
ax2.legend(fontsize=9)
ax2.set_ylim(-1.3, 1.3)

# 범주 경계 표시
for ax in [ax2]:
    ax.axvline(t[20], color='orange', linestyle=':', linewidth=1.5, label='범주 경계')
    ax.axvline(t[40], color='orange', linestyle=':', linewidth=1.5)

plt.tight_layout()
plt.savefig('category_vs_dimension.png', dpi=150, bbox_inches='tight')
plt.show()

# 정량 비교
from scipy.stats import pearsonr
corr, _ = pearsonr(stimulus, dim_valence)
print(f"차원 모델 — 자극-반응 상관: r = {corr:.3f}")
# 범주 모델의 계단 함수는 순위 상관이 높지만 선형 상관은 낮음
from scipy.stats import spearmanr
rho, _ = spearmanr(stimulus, cat_valence)
print(f"범주 모델 — 자극-반응 스피어만 rho: {rho:.3f}")
```

### 반례 / 경계 사례

차원 모델의 약점은 **혼합 감정(mixed emotions)**에서 드러난다. 그리움(nostalgia)은 높은 쾌/낮은 불쾌가 공존하는 상태로, 단순 2D 점으로 표현하면 정보가 손실된다. Larsen & McGraw(2014)는 동일한 사건에서 기쁨과 슬픔이 독립적으로 공존함을 보였다 — 이는 단일 valence 축으로 포착되지 않는다. 3차원 이상의 확장(예: motivational direction)을 요구하는 증거다.

## 🌉 설명적 간극

✅ 차원 모델이 설명하는 것:
- 감정 간 유사성·거리 패턴 (공포와 분노는 가깝고, 공포와 기쁨은 멀다)
- 동일 생리 신호가 다른 감정으로 해석되는 현상 (두근거림 → 설렘 vs 불안)
- 문화 간 감정 판단의 부분적 공유 가능성
- 약물·기분 장애의 연속적 변화 궤적

❌ 차원 모델이 설명하지 못하는 것:
- 분노가 '이렇게' 느껴지는 것과 공포가 '저렇게' 느껴지는 것의 질감 차이
- 왜 valence = -0.7, arousal = 0.8 이 분노로, 공포로, 혐오로 달리 경험되는지
- 특정 문화에만 존재하는 감정 개념 (예: 일본어 '木漏れ日'에 연결된 정동)
- 혼합 감정의 동시 공존

## 🧬 횡단 원리

**정보**: 감정은 2비트(valence × arousal 부호)로 최소 부호화되며, 세부 범주는 추가 맥락 비트가 필요하다.  
**계산**: 뇌는 고차원 감각 입력을 저차원 정동 공간으로 압축(dimensionality reduction)한다.  
**표상**: 핵심 정동은 의식에 직접 접근 가능한 표상 — "지금 어떤 느낌인가"에 대한 실시간 독출값.  
**예측**: 뇌는 다음 순간의 정동 상태를 예측하며, 예측 오차가 현재 감정의 질을 갱신한다.  
**자기참조**: 감정 공간의 좌표는 "지금 나의 상태"라는 자기 모델의 핵심 구성 요소다.

## 🪞 1인칭

시험 결과를 기다리는 순간, 그 마음이 불안인지 기대인지 구분하기 어려웠던 적이 있다. 심장이 빠르게 뛰고, 손이 차가워지고, 주의가 좁아지는 — 이 모든 것은 높은 각성의 신호였지만, 가치는 결과가 발표되기 전까지 정해지지 않았다. 차원 모델은 그 모호함을 데이터로 이해하게 해준다: 나는 고각성 상태에 있었고, 가치는 맥락이 결정했다.

그러나 이 설명이 그 순간의 조임을 지우지는 않는다. valence = −0.3, arousal = 0.8 이라는 좌표가 가슴 속의 그 당김감을 담지 않는다는 것을 나는 안다. 차원 모델은 지도이고, 나는 영토 안에 살고 있었다. 설명은 경험을 투명하게 만들지 않는다 — 다만 항법을 가능하게 한다.

## 📐 예측·반증

1. 동일한 생리적 각성(예: 아드레날린 주사)이라도 맥락에 따라 보고되는 감정 범주가 달라져야 한다. *반증*: 모든 참가자가 맥락과 무관하게 동일 범주를 보고하면 차원 모델 기각.

2. 언어 범주가 없는 감정 상태(예: 새로운 자극)를 valence·arousal 점수로 예측할 수 있어야 한다. *반증*: 새로운 자극의 정동 반응이 valence·arousal 공간에서 구조화되지 않으면 모델 수정 필요.

3. 뇌 영상에서 valence 처리와 arousal 처리는 부분적으로 분리 가능해야 한다. *반증*: 두 차원이 동일한 신경 기질에서 불가분하게 얽혀 있다면 독립 축 가정 약화.

4. 문화 간 감정 판단 일치율은 valence 축에서 가장 높고, 세부 범주에서 낮아야 한다. *반증*: 세부 범주 판단이 valence보다 더 높은 문화 간 일치를 보이면 범주 모델 지지.

## 🤔 다음 질문

핵심 정동의 가치 좌표는 의사결정에서 어떻게 기능하는가? 신체가 특정 선택지에 대한 감정적 요약 신호 — 체성표지 — 를 어떻게 생성하고 전달하는지가 다음 문서의 주제다.

→ 「체성표지 의사결정 모델」에서 valence 신호가 Iowa Gambling Task의 유리한 덱 학습을 어떻게 가능하게 하는지 알아본다.

---

> 🧩 **Principle** — 감정 경험의 최소 기술 단위는 가치(valence)와 각성(arousal)의 연속적 조합이며, 범주 레이블은 이 공간에 언어와 맥락이 그어낸 구획이다.

> 🌉 **Boundary** — 차원 모델은 감정의 위치를 기술하지만 질감을 생성하지 않는다. 분노와 공포가 '다르게 느껴지는' 이유는 2D 좌표가 아닌 더 깊은 층에서 온다.

> 🪞 **Experience** — 모호한 각성 상태에서 "이것이 불안인가 설렘인가"를 물을 때, 당신은 차원 공간 위의 자신의 위치를 맥락으로 해석하고 있다.

## 📝 연습문제

**기초.** Russell 원형 모델에서 '혐오'와 '슬픔'의 주요 차이를 valence·arousal 좌표로 설명하라. 두 감정의 공통점과 차이점은 무엇인가?

<details><summary>해설</summary>

혐오(disgust)와 슬픔(sadness)은 모두 낮은 valence(부정적)에 위치하지만, 각성에서 다르다. 혐오는 중간-높은 각성(회피 충동 동반), 슬픔은 낮은 각성(위축, 에너지 감소)에 위치한다. 따라서 두 감정은 "불쾌하다"는 공통점을 가지지만, 신체의 에너지 수준과 행동 충동에서 구별된다. 이 차이는 차원 모델이 포착하는 핵심 정보다.

</details>

**심화.** Watson & Tellegen의 PA/NA 회전이 원형 모델과 어떻게 다르며, 어떤 맥락에서 각각이 더 유용한가?

<details><summary>해설</summary>

Russell의 원형 모델은 valence(수평)와 arousal(수직)을 독립 축으로 삼는다. Watson & Tellegen은 이를 45도 회전하여 Positive Affect(PA = 기쁨+흥분)와 Negative Affect(NA = 슬픔+불안)를 새 축으로 정의한다. PA/NA 구조는 기분 측정 도구(PANAS)와 개인차 연구에서 더 안정적인 요인 구조를 보이지만, 특정 감정의 위치를 기술하는 데는 valence-arousal이 더 직관적이다. 임상적 우울·불안 스크리닝에는 PA/NA가, 감정 유발 실험의 자극 분류에는 Russell 축이 더 적합하다.

</details>

**논문 비평.** Barrett(2017) 『How Emotions Are Made』의 핵심 주장을 정리하고, Ekman의 기본 감정론과의 가장 날카로운 이론적 갈등 지점을 하나 지목하라.

<details><summary>해설</summary>

Barrett는 감정이 진화적으로 고정된 회로에서 생성되는 것이 아니라, 뇌가 신체 상태·맥락·과거 경험을 통합하여 실시간으로 '구성(construct)'한다고 주장한다. 핵심 갈등 지점은 **편도체(amygdala)의 역할**이다. Ekman 계열 이론은 편도체를 공포 전용 모듈로 보지만, Barrett는 편도체가 두드러짐(salience) 일반을 처리하며 공포에 특정하지 않다는 메타분석 증거를 제시한다. 이 갈등은 "공포 뉴런을 제거하면 공포 경험이 사라지는가"라는 실험적 질문으로 직접 검증 가능하다.

</details>

---

<div align="center">

[◀ 이전: 의미 동기](../ch6-motivation/05-meaning-motivation.md) · [📚 README](../README.md) · [다음: 체성표지 의사결정 모델 ▶](./02-somatic-marker-model.md)

</div>
