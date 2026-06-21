# 🧠 Barrett의 구성된 감정: 뇌는 감정을 발견하지 않고 만든다

*Lisa Feldman Barrett의 구성된 감정 이론은 감정이 뇌 안에 선탑재된 프로그램의 출력이 아니라, 신체 각성·맥락·감정 개념이 실시간으로 합성되어 구성(construct)되는 사건이라고 주장한다 — 감정은 발견되는 것이 아니라 만들어지는 것이다.*

## 🎯 핵심 질문

감정은 뇌가 세계에서 "발견"하는 실재인가, 아니면 뇌가 신체 신호와 맥락과 개념으로 능동적으로 "구성"하는 사건인가?

**Barrett의 답: 감정은 구성된다. 원재료는 핵심 정동(core affect — valence와 arousal의 연속적 차원)이며, 감정 개념(emotion concept)이 그 원재료를 특정 감정 범주로 세분화한다. 개념 없이는 세밀한 감정 구분도 없다.**

이것은 "감정은 가짜다"는 주장이 아니다. 구성된 것도 실재한다 — 언어, 화폐, 법률처럼. 그러나 그 실재는 뇌 회로에 새겨진 자연종(natural kind)이 아니라, 맥락-의존적으로 조립되는 사건이다.

## 🌍 어디서 마주치나

- **임상 심리치료**: "지금 무엇을 느끼시나요?"라는 질문에 환자가 답하지 못할 때 — 이것이 감정 입자도(emotional granularity) 부족이며, DBT·정서 중심 치료가 감정 명명 능력을 훈련하는 이유다.
- **감정 조절 연구**: 재평가(reappraisal) 전략이 효과적인 이유를 Barrett 이론으로 설명할 수 있다 — 맥락 재해석이 동일한 신체 각성을 다른 감정으로 재구성한다.
- **다국어 감정 어휘 연구**: 한국어의 "한(恨)", 포르투갈어의 "사우다지(saudade)", 독일어의 "샤덴프로이데(Schadenfreude)"가 영어에 대응어가 없다는 사실 — 이것이 Barrett에게는 감정 범주의 문화 의존성 증거다.
- **AI 감정 인식 비판**: "감정 AI"가 표정에서 감정을 읽을 수 있다는 주장에 대한 과학적 반박 — Barrett 이론은 표정-감정 1:1 대응이 없다고 예측한다.

→ 에크만 이론과의 대비를 위해 [`01-ekman-basic-emotions.md`](./01-ekman-basic-emotions.md) 참조.
→ Barrett 이론을 지지하는 신경영상 증거는 [`04-neural-failure-of-basic.md`](./04-neural-failure-of-basic.md) 참조.

## 🔍 직관의 함정

1. **"구성됐다면 덜 실재한다"**: 구성(construction)을 "인위적" 또는 "비실재적"과 혼동하는 것은 오류다. 언어는 구성됐지만 실재하며 강력하다. 감정도 마찬가지다 — 구성 과정이 감정의 실재성을 부정하지 않는다. Barrett이 말하는 것은 감정의 *기제*에 관한 것이지 감정의 *존재* 부정이 아니다.

2. **"핵심 정동은 진짜 감정이 아니다"**: valence(좋음-나쁨)와 arousal(높음-낮음)의 두 차원은 에크만의 6가지 범주보다 단순해 보인다. 그러나 단순함이 기초성을 의미한다 — 핵심 정동은 감정의 "빈곤한" 버전이 아니라 모든 감정 경험의 공통 기반이다. RGB가 색의 전부가 아니듯, 핵심 정동은 감정 경험의 원재료다.

3. **"감정 개념이 감정을 만든다면 감정은 사회적 허구다"**: 이것은 Barrett의 주장을 과장한다. 그녀는 신체 각성(autonomic arousal)이 실재한다고 인정한다. 개념은 그 각성을 *해석하는* 틀이지, 각성 자체를 만드는 것이 아니다. "허구"와 "구성"은 다르다.

## ⚙️ 알고리즘 분석

**분석 1 (구성된 감정의 인과 구조)**

에크만의 하향식 구조 $E_k \to F_k$와 달리, Barrett의 구조는 상향식(bottom-up)이다:

$$
(\underbrace{B}_{\text{신체 각성}} + \underbrace{C}_{\text{맥락}}) \;\xrightarrow{\text{개념적 행위}}\; \underbrace{E}_{\text{감정 경험}}
$$

여기서 개념적 행위(conceptual act)는 핵심 정동 상태를 문화적으로 학습된 감정 범주에 귀속시키는 과정이다. 이 과정은 의식적일 수도 자동적일 수도 있지만, 항상 감정 개념 없이는 완성되지 않는다. $\square$

**분석 2 (핵심 정동의 2차원 공간)**

핵심 정동은 Russell(1980)의 순환 모델(circumplex model)을 따르는 2차원 공간으로 표현된다:

$$
\text{핵심 정동} = (v, a) \in [-1,1] \times [-1,1]
$$

여기서 $v$는 valence(쾌-불쾌), $a$는 arousal(각성-이완). 특정 감정 범주는 이 공간의 *영역*으로 표현된다:

$$
E_k = \{(v,a) : f_k(v,a) > \theta\}
$$

단, 영역 $E_k$의 경계는 개인·문화·맥락에 따라 달라진다. 이것이 에크만의 고정된 범주와의 핵심 차이다. $\square$

**분석 3 (감정 입자도의 측정)**

감정 입자도(emotional granularity, EG)는 개인이 자신의 감정 경험을 얼마나 세밀하게 구별하는지를 나타낸다. 일기 연구(experience sampling)에서 $N$회 측정의 감정 평정을 $\{e_{i,t}\}$라 하면:

$$
\text{EG}_i = 1 - r_{\text{avg}} = 1 - \frac{2}{K(K-1)} \sum_{j<k} r(e_{ij}, e_{ik})
$$

여기서 $r(e_{ij}, e_{ik})$는 개인 $i$의 감정 $j$와 $k$ 평정 간 상관이다. $\text{EG}$가 높을수록 감정을 세밀하게 구별하며, 심리적 건강·감정 조절 능력과 정적 상관이 있다(Barrett et al. 2001; Kashdan et al. 2015). $\square$

**분석 4 (예측처리와 구성된 감정의 수렴)**

Barrett(2017)은 구성된 감정 이론을 Clark(2016)의 예측처리(predictive processing) 틀과 연결한다. 뇌는 감각 입력을 수동적으로 처리하지 않고, 감각이 도달하기 전에 예측을 생성한다:

$$
\text{감정} = \underbrace{P(\text{감정 범주} \mid \text{맥락})}_{\text{사전 예측}} \cdot \underbrace{P(\text{신체 신호} \mid \text{감정 범주})}_{\text{우도}}
$$

이 베이지안 구조에서 "감정 개념"은 강력한 사전 분포(prior)로 작동하며, 신체 신호는 그 예측의 오류 수정(prediction error)에 불과하다. $\square$

## 🧪 실험 증거

### 실험 1: 핵심 정동 2차원 공간 시각화 및 감정 범주 구성 시뮬레이션

```python
import numpy as np
import matplotlib.pyplot as plt
from matplotlib.patches import Ellipse
from scipy.stats import gaussian_kde

rng = np.random.default_rng(42)

# 핵심 정동 2차원 공간 시뮬레이션
# 각 감정 범주를 valence-arousal 공간의 분포로 표현
emotion_distributions = {
    "공포": {"mean": [-0.7, 0.75], "cov": [[0.04, 0.02], [0.02, 0.05]], "color": "purple", "n": 120},
    "분노": {"mean": [-0.6, 0.65], "cov": [[0.05, -0.01], [-0.01, 0.04]], "color": "red", "n": 120},
    "기쁨": {"mean": [0.75, 0.45], "cov": [[0.06, 0.01], [0.01, 0.05]], "color": "gold", "n": 120},
    "슬픔": {"mean": [-0.65, -0.55], "cov": [[0.05, 0.01], [0.01, 0.04]], "color": "steelblue", "n": 120},
    "혐오": {"mean": [-0.55, 0.20], "cov": [[0.04, 0.0], [0.0, 0.06]], "color": "green", "n": 120},
    "놀람": {"mean": [0.10, 0.80], "cov": [[0.08, 0.0], [0.0, 0.04]], "color": "orange", "n": 120},
}

fig, axes = plt.subplots(1, 2, figsize=(16, 7))
fig.suptitle("Barrett의 구성된 감정 이론: 핵심 정동 공간과 감정 입자도",
             fontsize=13, fontweight="bold")

# 1. 핵심 정동 공간에서의 감정 범주 분포
ax1 = axes[0]
all_points = {}
for emotion, params in emotion_distributions.items():
    points = rng.multivariate_normal(params["mean"], params["cov"], params["n"])
    points = np.clip(points, -1, 1)
    all_points[emotion] = points
    ax1.scatter(points[:, 0], points[:, 1],
                alpha=0.35, color=params["color"], s=20, label=emotion)
    # 중심점 표시
    ax1.scatter(*params["mean"], color=params["color"],
                s=200, marker="*", zorder=5, edgecolors="black", linewidth=0.5)

# 축 설정
ax1.axhline(0, color="gray", linewidth=0.8, linestyle="--")
ax1.axvline(0, color="gray", linewidth=0.8, linestyle="--")
ax1.set_xlabel("Valence (불쾌 ← → 쾌)", fontsize=10)
ax1.set_ylabel("Arousal (이완 ← → 각성)", fontsize=10)
ax1.set_title("핵심 정동 공간의 감정 범주 분포\n(중첩이 클수록 구분이 어려움)", fontsize=10)
ax1.set_xlim(-1.1, 1.1)
ax1.set_ylim(-1.1, 1.1)
ax1.legend(fontsize=9, loc="lower right")
ax1.text(-1.05, 1.05, "높은 각성\n불쾌", fontsize=8, color="gray")
ax1.text(0.6, 1.05, "높은 각성\n쾌", fontsize=8, color="gray")
ax1.text(-1.05, -1.05, "낮은 각성\n불쾌", fontsize=8, color="gray")
ax1.text(0.6, -1.05, "낮은 각성\n쾌", fontsize=8, color="gray")

# 2. 감정 입자도 시뮬레이션 (고 EG vs 저 EG 비교)
ax2 = axes[1]
# 고 EG 개인: 감정을 세밀하게 구별 (분산이 작고 중첩이 적음)
# 저 EG 개인: 구별이 조잡함 (분산이 크고 중첩이 많음)

emotions_subset = ["공포", "분노", "슬픔", "기쁨"]
colors = ["purple", "red", "steelblue", "gold"]

for eg_type, noise_scale, alpha, marker, label_prefix in [
    ("고 EG", 0.08, 0.7, "o", "고입자도"),
    ("저 EG", 0.35, 0.3, "s", "저입자도")
]:
    for emotion, color in zip(emotions_subset, colors):
        params = emotion_distributions[emotion]
        noise = rng.multivariate_normal([0, 0],
                                         [[noise_scale, 0], [0, noise_scale]], 50)
        pts = np.array(params["mean"]) + noise
        pts = np.clip(pts, -1, 1)
        ax2.scatter(pts[:, 0], pts[:, 1],
                    alpha=alpha, color=color, s=30,
                    marker=marker)

# 범례 수동 작성
from matplotlib.lines import Line2D
legend_elements = [
    Line2D([0], [0], marker="o", color="w", markerfacecolor="gray",
           markersize=10, label="고 입자도 (감정 개념 풍부)"),
    Line2D([0], [0], marker="s", color="w", markerfacecolor="gray",
           markersize=10, label="저 입자도 (감정 개념 빈약)"),
] + [
    Line2D([0], [0], marker="o", color="w", markerfacecolor=c,
           markersize=8, label=e)
    for e, c in zip(emotions_subset, colors)
]
ax2.axhline(0, color="gray", linewidth=0.8, linestyle="--")
ax2.axvline(0, color="gray", linewidth=0.8, linestyle="--")
ax2.set_xlabel("Valence (불쾌 ← → 쾌)", fontsize=10)
ax2.set_ylabel("Arousal (이완 ← → 각성)", fontsize=10)
ax2.set_title("감정 입자도(EG): 고 vs 저 비교\n(점이 퍼질수록 감정 구별 부정확)", fontsize=10)
ax2.set_xlim(-1.1, 1.1)
ax2.set_ylim(-1.1, 1.1)
ax2.legend(handles=legend_elements, fontsize=8, loc="lower right")

plt.tight_layout()
plt.savefig("barrett_constructed_emotion.png", dpi=150, bbox_inches="tight")
plt.show()

# 감정 입자도 수치 계산 시뮬레이션
print("=== 감정 입자도(EG) 시뮬레이션 ===")
for label, noise in [("고 EG 개인", 0.08), ("저 EG 개인", 0.35)]:
    ratings = {}
    for emotion, params in emotion_distributions.items():
        n_days = 30
        noise_pts = rng.multivariate_normal([0, 0],
                                             [[noise, 0], [0, noise]], n_days)
        ratings[emotion] = np.array(params["mean"]) + noise_pts
    # 감정 간 상관 계산
    keys = list(ratings.keys())
    corrs = []
    for i in range(len(keys)):
        for j in range(i+1, len(keys)):
            v1 = ratings[keys[i]][:, 0]
            v2 = ratings[keys[j]][:, 0]
            corrs.append(np.corrcoef(v1, v2)[0, 1])
    eg = 1 - np.mean(corrs)
    print(f"{label}: 평균 감정 간 상관 = {np.mean(corrs):.3f}, "
          f"EG 지수 = {eg:.3f}")
```

Lindquist & Barrett(2008), Barrett et al.(2001, *Journal of Personality and Social Psychology*), Kashdan et al.(2015, *Emotion*)의 감정 입자도 연구를 참조해 설계했다.

### 반례 / 경계 사례

- **빠른 자동 감정 반응**: 뱀이나 거미에 대한 공포 반응은 개념적 처리 이전에 편도체를 통해 발생한다(LeDoux 1996의 "저도로(low road)"). Barrett는 이것이 구성된 감정이 아니라 핵심 정동 반응(valence만 있는 반응)이라고 응답하지만, 이 구분의 경험적 경계가 불분명하다.

- **문화 간 일부 감정의 유사성**: "기쁨" 표현의 높은 문화 횡단 일치율(~97%)은 Barrett의 강한 개념 의존 주장에 반한다. Barrett의 응답: 기쁨은 높은 valence + 높은 arousal의 핵심 정동이 강하여 개념 없이도 인식 가능한 정도가 높다.

- **영아의 선택적 표현**: 신생아가 달콤한 맛에 일관되게 미소 짓는다면, 이때 감정 개념이 개입한다고 보기 어렵다. Barrett의 응답: 영아의 "미소"는 핵심 정동(긍정적 valence)의 표현이지 "기쁨"이라는 범주화된 감정이 아니다 — 그 미소를 "기쁨"이라 부르는 것은 관찰자의 개념 투사다.

## 🌉 설명적 간극

✅ 도달: 동일 신체 각성이 맥락에 따라 다른 감정으로 경험되는 현상(Schachter & Singer 1962).
✅ 도달: 감정 어휘의 문화 의존성 — 번역 불가능한 감정 단어의 존재.
✅ 도달: 감정 입자도의 개인차와 심리적 건강의 상관.
✅ 도달: 감정 범주와 뇌 영역의 1:1 대응 실패를 예측.
✅ 도달: 재평가·명명·마음챙김이 감정 조절에 효과적인 이유.

❌ 도달 못 함: 왜 영아와 선천맹인이 감정 개념 없이도 표정을 보이는가에 대한 완전한 설명.
❌ 도달 못 함: 핵심 정동(valence/arousal)이 어떻게 신경적으로 구현되는지의 상세 설명.
❌ 도달 못 함: 보편 표정 인식의 평균적 유사성 — 왜 개념이 없는(또는 매우 다른) 문화에서도 일부 일치가 있는가.
❌ 도달 못 함: 빠른 자동 감정 반응(< 200ms)에서 개념이 개입하는 메커니즘.

## 🧬 횡단 원리

**정보**: Barrett 모델에서 감정은 다중 정보 원천(신체 신호, 맥락 신호, 개념 지식)의 통합 출력이다. 감정의 "정보 내용"은 어느 한 원천으로 환원되지 않는다.

**계산**: 감정 구성은 베이지안 추론으로 형식화할 수 있다 — 신체 각성이 증거(evidence), 맥락이 조건화(conditioning), 감정 개념이 사전 분포(prior). 이 계산은 분산 표상(distributed representation)으로 구현된다.

**표상**: 감정은 신경 집합체의 일시적 패턴(transient pattern)으로 표상된다. 에크만 모델의 단일 위치 표상(localized representation)과 달리, Barrett의 감정은 뇌 전역에 분산된 상태 공간의 궤적이다.

**예측처리**: 이것이 Barrett 이론의 현대적 버전의 핵심이다 — 뇌는 감정을 "받지" 않고 "예측"한다. 신체 신호는 예측 오류(prediction error)이며, 이를 최소화하기 위해 기존 감정 개념(prior)을 갱신하거나 감각을 재해석한다.

**자기참조**: "나는 불안하다"는 자기귀속은 Barrett 이론에서 핵심적이다 — 개념적 자기귀속이 감정을 구성하는 과정의 일부다. 따라서 자기인식 능력이 다른 개인·문화에서 감정의 범주 구조도 달라질 수 있다.

## 🪞 1인칭

나는 에크만을 공부하고 나서 내 감정이 뭔가 확고한 것 같다는 느낌을 받았다 — 분노는 분노고, 슬픔은 슬픔이다. 그런데 Barrett의 이론을 읽으면서, 내가 "슬프다"고 명명하는 순간과 명명하기 전의 상태가 실제로 다르다는 것을 자각하기 시작했다. 아직 이름 붙이지 않은 그 가슴 답답함 — 그것은 무엇인가? 그것이 이미 슬픔인가, 아니면 내가 "슬픔"이라고 부르는 순간 슬픔이 되는가?

이 물음은 순전히 철학적이지 않다. 상담실에서 치료자가 "그게 불안인가요, 아니면 기대인가요?"라고 물을 때, 그 물음 자체가 경험을 변형할 수 있다. Barrett 이론이 맞다면, 언어는 감정을 표현하는 도구가 아니라 감정을 구성하는 재료다. 이것이 맞을수도 있고 틀릴 수도 있다 — 그러나 자신의 감정 명명 행위를 메타적으로 관찰하기 시작하면, 그 관찰 자체가 이미 구성의 일부임을 알게 된다.

## 📐 예측·반증

1. **예측**: 감정 어휘가 풍부한 사람일수록(고 EG) 감정 조절 능력이 높고 감정 관련 병리(불안·우울)가 낮다.
   *반증*: EG와 심리적 건강 지표 사이에 통제된 종단 연구에서 유의미한 상관이 없다.

2. **예측**: 감정 단어를 배울 때, 단어 이전에 경험하는 신체 각성이 그 단어 학습 후에 달리 범주화된다.
   *반증*: 새 감정 단어(예: "saudade")를 학습시켜도 학습 전과 동일한 신체 자극에 대한 감정 보고가 변하지 않는다.

3. **예측**: 두 개의 다른 신체 각성 원인(카페인 vs. 공포 자극)이 동일한 감정 보고를 생성할 수 있다(잘못된 귀인, misattribution).
   *반증*: 생리적 각성의 원인을 피험자가 정확히 알고 있을 때 잘못된 귀인이 일어나지 않으며, Schachter & Singer 패러다임이 맥락 조작에도 재현되지 않는다.

4. **예측**: 동일 뇌 영역이 여러 감정 범주에서 활성화되며, 동일 감정이 여러 뇌 영역을 동시 활성화한다.
   *반증*: 대규모 fMRI 메타분석에서 각 감정 범주와 일대일로 대응하는 전용 뇌 영역이 발견된다. (→ 이 반증이 실현되지 않았음을 보여주는 연구가 [`04-neural-failure-of-basic.md`](./04-neural-failure-of-basic.md)에 있다.)

## 🤔 다음 질문

Barrett의 구성 이론은 감정과 뇌 영역의 1:1 대응이 없다고 예측한다. 이 예측이 신경영상 데이터에서 실제로 지지됐는가? Lindquist et al.(2012)의 대규모 메타분석이 locationist(기본 감정) 가설에 내린 평결은 무엇인가?

→ [`04-neural-failure-of-basic.md`](./04-neural-failure-of-basic.md) — 「기본 감정의 신경 증거 실패」

---

> 🧩 **Principle** — Barrett의 구성된 감정 이론: 감정은 신체 각성(core affect)과 맥락과 감정 개념이 결합하여 실시간으로 구성되는 사건이다. 원재료는 valence-arousal 2차원의 핵심 정동이며, 감정 개념이 그것을 특정 범주로 세분화한다.

> 🌉 **Boundary** — 이 이론은 맥락 의존적 감정 경험, 감정 입자도의 개인차, 언어-문화적 감정 범주 다양성을 설명하지만, 빠른 자동 감정 반응에서 개념의 개입 메커니즘, 선천적 표정 표현, 핵심 정동 자체의 신경적 기반은 충분히 해명하지 못한다.

> 🪞 **Experience** — "나는 불안하다"라고 말하는 순간, 그 명명이 경험의 보고인지 아니면 경험의 구성인지 — 이 물음에 정직하게 머무르는 것이 Barrett 이론을 이해하는 시작점이다.

## 📝 연습문제

**기초.** Barrett의 "핵심 정동(core affect)"과 에크만의 "기본 감정(basic emotion)"의 차이를 세 가지 측면(차원성, 범주성, 선천성)에서 대조하라.

<details><summary>해설</summary>

차원성: 핵심 정동은 valence(쾌-불쾌)와 arousal(각성-이완)의 연속적 두 차원으로 표현된다. 기본 감정은 분리된 불연속 범주(공포, 분노 등 6-7가지)다. 범주성: 핵심 정동 자체는 범주가 없다 — 개념적 행위가 핵심 정동을 범주로 나눈다. 기본 감정은 이미 범주화된 상태로 존재한다고 가정된다. 선천성: 핵심 정동(valence/arousal 반응)은 진화적으로 선천적인 원재료로 인정되지만, 특정 감정 범주(공포, 분노 등)는 문화적 구성으로 본다. 기본 감정 이론은 6-7가지 범주 자체가 선천적이라고 주장한다.

</details>

**심화.** Schachter & Singer(1962)의 "에피네프린 실험"이 Barrett의 구성된 감정 이론에 어떤 증거를 제공하는지 설명하고, 이 실험의 방법론적 한계와 재현 문제를 논하라.

<details><summary>해설</summary>

Schachter & Singer 실험: 피험자에게 에피네프린(각성 유발)을 주사하고, 일부에게는 부작용을 정확히 고지했고(각성의 원인 앎), 다른 집단에게는 고지하지 않았다. 원인 모르는 각성 집단은 맥락(행복한 협력자 vs. 화난 협력자)에 따라 자신의 감정을 다르게 보고했다 — 동일한 신체 각성이 맥락에 따라 다른 감정으로 "구성"됐다. Barrett에 대한 지지: 신체 각성이 감정을 결정하지 않으며, 맥락과 귀인이 감정 범주화를 결정함을 보여준다. 방법론적 한계: (1) 표본 크기가 작고, (2) 에피네프린 효과가 자연적 각성과 동일한지 불분명하며, (3) 재현 시도에서 결과가 불안정했다(Marshall & Zimbardo 1979). 현재 이 실험은 "약한 지지"로 평가된다.

</details>

**논문 비평.** Barrett(2006)의 "Are Emotions Natural Kinds?"(*Perspectives on Psychological Science*)를 읽고, 그녀가 감정이 "자연종(natural kind)"이 아니라고 주장하는 논리를 재구성하라. 이 주장에 대한 에크만 진영의 가장 강한 반박은 무엇이며, 그 반박은 충분한가?

<details><summary>해설</summary>

Barrett의 논리 재구성: 자연종이 되려면 (a) 뇌에서 특정 위치에 국소화되고, (b) 일관된 생리적 서명을 가지며, (c) 문화-독립적으로 존재해야 한다. 그러나 fMRI 연구는 단일 감정 범주와 단일 뇌 영역의 대응을 보여주지 못하고, 자율신경 반응의 감정별 패턴이 일관되지 않으며, 감정 범주는 문화에 따라 다르다 — 따라서 감정은 자연종이 아니다. 에크만의 가장 강한 반박: 자연종의 기준이 지나치게 엄격하다. 생물 분류에서도 "개"라는 종은 유전적 다양성이 크지만 자연종으로 인정된다. 감정도 평균적 경향(central tendency)을 갖는 퍼지 범주(fuzzy category)로서 자연종일 수 있다. 평가: 에크만의 반박은 "자연종"의 정의를 완화시키는 전략이다. 그것이 유효하다면, Barrett도 "퍼지 자연종"을 부정하기 어렵다. 그러나 Barrett은 "개념 의존성"을 추가 반론으로 제시한다: 감정 범주는 인식적 관심(human interest)에 의존하며, 이는 진정한 자연종과 다르다.

</details>

---

<div align="center">

[◀ 이전: 기본 감정 이론의 증거](./02-evidence-for-basic.md) · [📚 README](../README.md) · [다음: 기본 감정의 신경 증거 실패 ▶](./04-neural-failure-of-basic.md)

</div>
