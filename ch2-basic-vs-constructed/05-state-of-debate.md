# 🧠 두 이론의 현황: 어느 쪽도 통째로 이기지 않았다

*에크만과 배럿의 논쟁은 감정의 본성에 관한 두 가지 근본적으로 다른 직관 — 감정은 발견되는가, 구성되는가 — 의 충돌이다. 현재의 증거는 어느 한쪽의 완전한 승리를 허용하지 않으며, 가장 정직한 결론은 두 이론이 서로 다른 현상 수준에서 각각 타당하다는 것이다.*

## 🎯 핵심 질문

기본 감정 이론과 구성된 감정 이론, 두 이론은 현재 어떤 증거에 의해 지지되고 어떤 증거에 의해 반박되는가? 그리고 이 논쟁이 교착 상태에 빠진 이유는 무엇인가?

**핵심 답변: 에크만 이론은 빠른 위협 반응, 보편 표정의 평균적 유사성, 선천맹인 표정에서 지지를 받는다. Barrett 이론은 신경영상의 다대다 대응, 감정 어휘의 문화 의존성, 감정 입자도의 개인차에서 지지를 받는다. 통합의 가능성은 예측처리 틀에서 열려 있지만, 통합 이론도 아직 충분히 검증되지 않았다.**

## 🌍 어디서 마주치나

- **심리학 교과서 개정 논쟁**: 입문 교재가 "6가지 기본 감정"을 제시할 것인지, "구성된 감정"을 제시할 것인지, 혹은 둘 다를 제시할 것인지는 현재도 합의가 없는 편집 결정이다.
- **감정 AI 규제 논의**: EU의 AI 법안에서 "감정 인식 AI"를 규제하려는 시도가 기본 감정 이론을 암묵적으로 전제한다 — 이 전제가 틀렸다면 규제 설계 자체가 재검토를 요한다.
- **임상심리 훈련**: 정서 중심 치료(EFT)와 DBT는 감정 명명과 정교화를 치료 도구로 쓴다 — Barrett 이론과 정렬된 접근. 반면 공포 소거(fear extinction) 기반 노출 치료는 기본 감정 회로를 가정한다.
- **비교문화 협상 교육**: 다국적 환경에서 표정 해독 훈련이 에크만 기반으로 진행되지만, Barrett의 문화 의존성 주장은 이 훈련의 일반화 가능성에 경고를 보낸다.

→ 에크만 이론의 증거 기반은 [`01-ekman-basic-emotions.md`](./01-ekman-basic-emotions.md)와 [`02-evidence-for-basic.md`](./02-evidence-for-basic.md) 참조.
→ Barrett 이론과 신경 증거는 [`03-barrett-constructed.md`](./03-barrett-constructed.md)와 [`04-neural-failure-of-basic.md`](./04-neural-failure-of-basic.md) 참조.

## 🔍 직관의 함정

1. **"더 많은 증거를 가진 쪽이 이긴다"**: 두 이론이 설명하려는 현상의 *수준*이 다르다. 에크만은 표정의 형태적 보편성을 설명하고, Barrett는 신경 구현과 개념 의존성을 설명한다. 두 수준이 원리적으로 양립 가능하다면, 증거의 양이 아니라 각 수준에서의 설명력이 판단 기준이다.

2. **"통합 이론이 등장하면 논쟁이 끝난다"**: 예측처리 틀이 두 이론을 통합할 수 있다는 희망이 있지만, 통합 이론 자체가 새로운 검증 요구를 생성한다. "통합"은 논쟁의 해소가 아니라 더 정밀한 질문으로의 이행이다.

3. **"이 논쟁은 순전히 경험적이며 철학과 무관하다"**: 두 이론의 핵심 불일치 중 일부는 개념적(conceptual) 차이다 — "감정"이 무엇을 지시하는가, "범주"가 실재하는가, "자연종"의 기준은 무엇인가. 이것들은 경험 데이터만으로 해소되지 않는 메타이론적 물음이다.

## ⚙️ 알고리즘 분석

**분석 1 (두 이론의 설명 영역 형식화)**

에크만($E$)과 Barrett($B$)의 설명 영역을 현상 집합으로 표현하면:

$$
\Omega_E = \{\text{보편 표정 인식},\, \text{선천맹인 표정},\, \text{빠른 위협 반응},\, \text{영아 표현}\}
$$

$$
\Omega_B = \{\text{신경 다대다 대응},\, \text{감정 어휘 문화 의존성},\, \text{EG 개인차},\, \text{잘못된 귀인}\}
$$

현재 데이터는 $\Omega_E \cap \Omega_B \ne \emptyset$이 아님을 보여준다 — 두 집합의 설명 영역이 겹치지 않으며, 각 이론이 상대방의 핵심 영역을 완전히 설명하지 못한다. 이것이 교착 상태의 구조다. $\square$

**분석 2 (예측처리 틀에서의 통합 가능성)**

Clark(2016)과 Barrett(2017)을 따라, 예측처리 프레임워크에서 두 이론을 통합하면:

$$
P(\text{감정} \mid \text{감각}) = \frac{P(\text{감각} \mid \text{감정}) \cdot P(\text{감정})}{P(\text{감각})}
$$

여기서 $P(\text{감정})$은 사전 분포(prior) — 이것이 에크만의 "기본 감정 편향"에 해당하고, $P(\text{감각} \mid \text{감정})$는 우도(likelihood) — 문화적 맥락과 개념이 여기서 작동한다. 에크만적 선천성은 prior의 형태를 결정하고, Barrett적 구성은 posterior를 맥락과 개념으로 업데이트한다. $\square$

**분석 3 (현상 수준별 증거 강도 매트릭스)**

두 이론의 지지 증거를 현상 수준별로 정렬하면:

| 현상 수준 | 에크만 지지 | Barrett 지지 |
|-----------|------------|-------------|
| 표정 형태 | ★★★★☆ | ★★☆☆☆ |
| 신경 기제 | ★★☆☆☆ | ★★★★☆ |
| 발달·선천성 | ★★★☆☆ | ★★★☆☆ |
| 문화 의존성 | ★★☆☆☆ | ★★★★☆ |
| 개인차 | ★★☆☆☆ | ★★★★☆ |
| 임상 응용 | ★★★☆☆ | ★★★☆☆ |

이 매트릭스 자체가 연구자마다 다르게 채워진다 — 수치가 아니라 *구조*가 중요하다: 두 이론이 서로 다른 수준에서 강점을 가진다는 것. $\square$

**분석 4 (기본 정동 + 개념의 계층 구조)**

현재 가장 많은 지지를 받는 잠정적 통합 구조는:

$$
\text{핵심 정동}(\text{valence}, \text{arousal}) \;\overset{\text{개념}}{\longrightarrow}\; \text{감정 범주} \;\overset{\text{문화}}{\longrightarrow}\; \text{표현·인식}
$$

에크만의 선천성 주장은 핵심 정동 수준에서 수용 가능하고, Barrett의 구성 주장은 핵심 정동 → 감정 범주 전환에서 수용 가능하다. 그러나 이 계층 구조가 실제로 신경적으로 구현되는 방식은 여전히 열린 문제다. $\square$

## 🧪 실험 증거

### 실험 1: 두 이론의 설명력 비교 — 현상 수준별 시뮬레이션

```python
import numpy as np
import matplotlib.pyplot as plt
from matplotlib.patches import FancyBboxPatch
import matplotlib.patches as mpatches

rng = np.random.default_rng(42)

# 두 이론의 현상 수준별 설명력 (문헌 기반 추정)
phenomena = [
    "보편 표정\n인식률",
    "선천맹인\n표정",
    "신경 1:1\n대응",
    "감정 어휘\n문화 의존성",
    "감정 입자도\n개인차",
    "잘못된\n각성 귀인",
    "빠른 위협\n반응",
    "영아\n자발 표정",
]

# 에크만 이론의 설명력 (0~1, 높을수록 잘 설명)
ekman_power = np.array([0.82, 0.75, 0.55, 0.30, 0.25, 0.35, 0.80, 0.70])
# Barrett 이론의 설명력
barrett_power = np.array([0.45, 0.55, 0.80, 0.85, 0.88, 0.82, 0.60, 0.55])
# 예측처리 통합의 설명력 (잠정적 추정)
integrated_power = np.array([0.75, 0.72, 0.78, 0.80, 0.82, 0.80, 0.80, 0.73])

n = len(phenomena)
x = np.arange(n)
width = 0.25

fig, axes = plt.subplots(2, 2, figsize=(16, 12))
fig.suptitle("기본 감정 vs. 구성된 감정: 두 이론의 현황\n"
             "(Psyche L2 — Ch.2 종합)", fontsize=13, fontweight="bold")

# 1. 설명력 비교 막대 그래프
ax1 = axes[0, 0]
bars1 = ax1.bar(x - width, ekman_power, width, label="에크만(기본 감정)",
                color="steelblue", alpha=0.85, edgecolor="white")
bars2 = ax1.bar(x, barrett_power, width, label="Barrett(구성된 감정)",
                color="coral", alpha=0.85, edgecolor="white")
bars3 = ax1.bar(x + width, integrated_power, width, label="예측처리 통합(잠정)",
                color="mediumseagreen", alpha=0.85, edgecolor="white")
ax1.set_xticks(x)
ax1.set_xticklabels(phenomena, fontsize=7.5, rotation=20, ha="right")
ax1.set_ylabel("이론적 설명력 (추정값)")
ax1.set_title("현상 수준별 두 이론의 설명력 비교")
ax1.set_ylim(0, 1)
ax1.axhline(0.5, color="black", linestyle=":", alpha=0.4, label="중간 기준")
ax1.legend(fontsize=9)

# 2. 레이더 차트 (두 이론의 강점 영역)
ax2 = axes[0, 1]
categories = ["표정\n형태", "신경\n기제", "발달·\n선천성", "문화\n의존성", "개인차", "임상\n응용"]
N = len(categories)
angles = np.linspace(0, 2 * np.pi, N, endpoint=False).tolist()
angles += angles[:1]

ekman_radar = [0.82, 0.45, 0.72, 0.30, 0.28, 0.62]
barrett_radar = [0.45, 0.82, 0.55, 0.87, 0.88, 0.70]
ekman_radar += ekman_radar[:1]
barrett_radar += barrett_radar[:1]

ax2 = fig.add_subplot(2, 2, 2, polar=True)
ax2.plot(angles, ekman_radar, "o-", linewidth=2, color="steelblue",
         label="에크만", alpha=0.85)
ax2.fill(angles, ekman_radar, color="steelblue", alpha=0.20)
ax2.plot(angles, barrett_radar, "s-", linewidth=2, color="coral",
         label="Barrett", alpha=0.85)
ax2.fill(angles, barrett_radar, color="coral", alpha=0.20)
ax2.set_xticks(angles[:-1])
ax2.set_xticklabels(categories, size=9)
ax2.set_ylim(0, 1)
ax2.set_title("두 이론의 설명 강점 영역\n(레이더 차트)", size=10, pad=15)
ax2.legend(loc="upper right", bbox_to_anchor=(1.3, 1.1), fontsize=9)

# 3. 현상 수준에 따른 이론 우세 분포
ax3 = axes[1, 0]
diff = ekman_power - barrett_power
colors_diff = ["steelblue" if d > 0 else "coral" for d in diff]
bars = ax3.barh(phenomena, diff, color=colors_diff, alpha=0.85, edgecolor="white")
ax3.axvline(0, color="black", linewidth=1.5)
ax3.set_xlabel("에크만 우세 ← 0 → Barrett 우세")
ax3.set_title("현상별 이론 우세 방향\n(양수 = 에크만, 음수 = Barrett)")
ax3.set_xlim(-0.7, 0.7)
for bar, val in zip(bars, diff):
    label = f"+{val:.2f}" if val > 0 else f"{val:.2f}"
    ax3.text(val + (0.02 if val > 0 else -0.02), bar.get_y() + bar.get_height()/2,
             label, va="center", ha="left" if val > 0 else "right", fontsize=8)

# 4. 통합 이론의 계층 구조 다이어그램
ax4 = axes[1, 1]
ax4.set_xlim(0, 10)
ax4.set_ylim(0, 8)
ax4.axis("off")
ax4.set_title("잠정적 통합 구조\n(예측처리 틀)", fontsize=10)

# 상자들
boxes = [
    (1, 6, 3.5, 1.2, "선천적 핵심 정동\n(valence, arousal)", "lightblue"),
    (1, 4, 3.5, 1.2, "감정 개념\n(문화·경험 학습)", "lightyellow"),
    (1, 2, 3.5, 1.2, "감정 표현·인식\n(맥락 의존)", "lightgreen"),
    (5.5, 6, 3.5, 1.2, "에크만 설명 강점\n보편 표정·빠른 반응", "lightsteelblue"),
    (5.5, 4, 3.5, 1.2, "Barrett 설명 강점\n어휘·EG·신경 분산", "lightsalmon"),
    (5.5, 2, 3.5, 1.2, "공동 영역\n임상·발달", "lightgray"),
]
for (x0, y0, w, h, text, color) in boxes:
    ax4.add_patch(FancyBboxPatch((x0, y0), w, h,
                                  boxstyle="round,pad=0.1",
                                  facecolor=color, edgecolor="gray", linewidth=1.2))
    ax4.text(x0 + w/2, y0 + h/2, text, ha="center", va="center",
             fontsize=8, wrap=True)

# 화살표
for y_start, y_end in [(6.6, 5.2), (5.2, 3.6)]:
    ax4.annotate("", xy=(2.75, y_end + 1.0), xytext=(2.75, y_start),
                 arrowprops=dict(arrowstyle="->", color="gray", lw=1.5))

ax4.text(2.75, 5.0, "개념화", ha="center", va="center",
         fontsize=7, color="dimgray")
ax4.text(2.75, 3.2, "표현/조절", ha="center", va="center",
         fontsize=7, color="dimgray")

plt.tight_layout()
plt.savefig("state_of_debate.png", dpi=150, bbox_inches="tight")
plt.show()

# 요약 수치
print("=== 두 이론 설명력 요약 ===")
print(f"에크만 평균 설명력: {ekman_power.mean():.3f}")
print(f"Barrett 평균 설명력: {barrett_power.mean():.3f}")
print(f"통합(예측처리) 평균: {integrated_power.mean():.3f}")
print(f"\n에크만 우세 현상 수: {(ekman_power > barrett_power).sum()}/{n}")
print(f"Barrett 우세 현상 수: {(barrett_power > ekman_power).sum()}/{n}")
print(f"결론: 어느 쪽도 모든 현상을 독점 설명하지 않는다")
```

### 반례 / 경계 사례

- **통합 이론의 새 예측 실패**: Lindquist & Barrett(2012)의 구성주의적 예측처리 모델은 맥락이 신체 각성의 해석을 결정한다고 예측하지만, 맥락 조작에도 특정 자극(뱀·거미)에 대한 공포 반응이 맥락-독립적으로 나타나는 사례들이 이 예측에 도전한다.

- **문화 간 일부 표정 인식의 높은 일치율**: 기쁨 표정의 97% 인식률은 순수 구성주의로 설명하기 어렵다. Barrett는 기쁨이 높은 positive valence + high arousal의 핵심 정동이기 때문에 개념 없이도 인식 가능하다고 응답하지만, 이는 사후(post-hoc) 설명으로 비판받는다.

- **다문화 연구의 재현성 위기**: Marsh et al.(2003) 및 Elfenbein & Ambady(2002)의 메타분석은 "내집단 우세(in-group advantage)" — 같은 문화권의 표정이 더 잘 인식된다 — 를 보고했다. 이것은 에크만의 완전한 보편성과 배럿의 완전한 문화 의존성 사이 어딘가를 가리킨다.

## 🌉 설명적 간극

✅ 도달 (에크만): 표정의 형태적 보편성, 선천적 위협 반응, 선천맹인 표정.
✅ 도달 (Barrett): 감정 어휘의 문화 의존성, 신경 다대다 대응, 감정 입자도 개인차, 잘못된 귀인.
✅ 도달 (통합): 핵심 정동의 선천성 + 개념적 구성의 문화 의존성을 동시 수용 가능한 틀.

❌ 도달 못 함 (양쪽 모두): 왜 일부 표정(기쁨)은 고도로 보편적이고 다른 표정(혐오-경멸)은 덜 보편적인지에 대한 단일 원리.
❌ 도달 못 함 (통합): 예측처리 통합 이론의 구체적 신경 구현 방식과 검증 가능한 예측.
❌ 도달 못 함 (양쪽 모두): 감정 경험의 현상적 질(qualia) — 공포가 "느껴지는 방식"이 어디서 오는가.
❌ 도달 못 함 (양쪽 모두): 개인 내 감정 경험의 맥락 의존성과 문화 간 유사성을 동시에 설명하는 정밀한 계산 모델.

## 🧬 횡단 원리

**정보**: 두 이론의 논쟁은 감정 신호의 *코드*가 고정됐는가(에크만) vs. 맥락 의존적인가(Barrett)의 물음으로 환원된다. 정보 이론의 관점에서: 고정 코드는 전송 효율이 높지만 맥락 변화에 취약하고, 유연 코드는 맥락 적응적이지만 학습 비용이 높다. 진화는 두 설계 모두를 선택압 조건에 따라 지지할 수 있다.

**계산**: 에크만의 감정 프로그램은 하드코딩된 분류기(hard-coded classifier)이고, Barrett의 구성은 베이지안 추론 과정(Bayesian inference process)이다. 두 계산 구조가 동일한 출력을 생성할 수 있는 조건을 분석하면, 이론들이 실제로 어디서 다른 예측을 하는지 명확해진다.

**표상**: 이 논쟁은 결국 감정 표상의 *단위*에 관한 것이다 — 불연속 범주(에크만)인가, 연속적 다차원 공간의 경로(Barrett)인가. 신경과학의 발전이 표상 단위를 더 정밀하게 측정할 수 있게 될수록 이 물음에 경험적 답변이 가능해질 것이다.

**예측처리**: 현재 가장 유망한 통합 틀이다. 기본 정동적 편향(prior)과 개념적 구성(posterior update)을 동일한 계산 프레임워크 안에 수용한다. 그러나 예측처리 틀 자체가 너무 유연해 무엇이든 설명할 위험이 있다 — 이른바 "너무 유연한 이론(overly flexible theory)"의 반증 가능성 문제.

**자기참조**: 두 이론 모두 자기귀속 문제를 충분히 다루지 않는다 — "나는 공포를 느낀다"는 판단이 감정 경험의 보고인지 구성인지, 그리고 이 판단이 경험 자체를 어떻게 변형하는지. 이것은 아직 열린 철학적·경험적 물음이다.

## 🪞 1인칭

나는 이 장을 쓰면서 줄곧 하나의 불편함을 안고 있었다 — "어느 쪽이 맞는가?"를 빨리 결론짓고 싶은 충동. 그 충동은 이해할 수 있다: 두 이론 모두 읽고 나면 각각의 설득력이 있고, 그 긴장감을 유지하는 것은 피곤하다. 그러나 그 피곤함이 조기 종결(premature closure)의 원인이다.

에크만이 틀렸다는 것도, 배럿이 틀렸다는 것도 아직 증명되지 않았다. 더 정확하게: 에크만이 설명하려는 것과 배럿이 설명하려는 것이 부분적으로 다르다. 그 다름을 직시하면, 어느 한쪽의 완전한 승리를 요구하는 질문 자체가 잘못 설정됐음을 알게 된다. 감정 연구가 지금 필요로 하는 것은 "에크만 vs. 배럿" 프레임을 넘어, 어떤 현상 수준에서 어떤 종류의 설명이 필요한지를 묻는 보다 정밀한 물음이다.

## 📐 예측·반증

1. **예측**: 예측처리 통합 모델은 순수 에크만 모델과 순수 Barrett 모델보다 문화 간 감정 인식 데이터를 더 잘 적합시킨다(AIC/BIC 기준).
   *반증*: 통합 모델이 추가 자유도에도 불구하고 두 단순 모델보다 적합도가 유의미하게 개선되지 않거나, 오히려 과적합(overfitting) 지표를 악화시킨다.

2. **예측**: 감정 어휘가 풍부한 문화권일수록 감정 인식의 문화 내 일치율은 높지만 문화 간 일치율은 낮아진다.
   *반증*: 감정 어휘 풍부도와 문화 간 인식 일치율 사이에 유의미한 상관이 없다.

3. **예측**: 핵심 정동(valence/arousal)에 관한 신경 패턴은 문화 간 유사하지만, 특정 감정 범주에 관한 신경 패턴은 문화 간 더 큰 차이를 보인다.
   *반증*: 다국적 fMRI 연구에서 감정 범주 수준의 뇌 패턴이 핵심 정동 수준만큼 문화 간 유사한 것으로 나타난다.

4. **예측**: 감정 재평가(reappraisal) 훈련이 감정 입자도(EG)를 높이며, EG 증가가 감정 조절 능력 향상을 매개한다.
   *반증*: 재평가 훈련이 감정 보고의 변화를 일으키지만 EG 지수는 유의미하게 변하지 않거나, EG 변화가 감정 조절 개선을 매개하지 않는다.

## 🤔 다음 질문

이 논쟁이 신체와 감정의 관계를 어떻게 조명하는가? 두 이론 모두 신체 상태(somatic states)가 감정에서 어떤 역할을 하는지에 관한 입장이 있다. Damasio의 신체 표지 가설(somatic marker hypothesis)은 신체-감정 관계를 어떻게 공식화하는가?

→ [`../ch3-somatic-marker/01-iowa-gambling-task.md`](../ch3-somatic-marker/01-iowa-gambling-task.md) — 「아이오와 도박 과제」

---

> 🧩 **Principle** — 기본 감정 이론과 구성된 감정 이론은 서로 다른 현상 수준에서 각각 실질적 지지를 받는다: 에크만은 표정의 형태적 보편성과 빠른 위협 반응에서, Barrett는 신경 구현의 분산성과 감정 범주의 문화 의존성에서. 어느 쪽도 전체 현상을 단독으로 설명하지 못한다.

> 🌉 **Boundary** — 예측처리 통합 틀은 두 이론을 수용할 수 있는 유망한 구조를 제공하지만, 이 통합 자체의 구체적 신경 구현과 반증 가능한 예측이 아직 충분히 검증되지 않았다. 통합은 논쟁의 끝이 아니라 더 정밀한 물음의 시작이다.

> 🪞 **Experience** — "어느 쪽이 이기는가?"라는 물음에 조기 답을 주고 싶은 충동이 이 분야 학습의 가장 흔한 함정이다. 두 이론이 각각 무엇을 설명하고 무엇을 설명하지 못하는지를 동시에 유지하는 것 — 그 인지적 긴장을 버티는 능력이 이 논쟁을 이해하는 열쇠다.

## 📝 연습문제

**기초.** 에크만 이론과 Barrett 이론이 각각 "감정 인식 AI"의 설계에 어떤 다른 함의를 갖는지 비교하라. 어느 쪽을 전제했을 때 더 강한 주장을 할 수 있는가, 그리고 현재 증거 상황에서 어떤 제약이 따르는가?

<details><summary>해설</summary>

에크만 전제 AI: 표정(FACS AU 조합)에서 감정 범주를 직접 분류할 수 있다고 주장한다. 학습 데이터로 다양한 문화권 표정을 수집하면 보편 분류기 훈련이 가능하다는 가정. 더 강한 주장 가능: "표정만으로 감정을 읽는다"는 단순 파이프라인. Barrett 전제 AI: 표정만이 아니라 맥락·신체·언어·이전 경험을 통합해야 감정을 추정할 수 있다. 훨씬 복잡한 다모달 시스템 필요. 현재 증거의 제약: Russell 등의 비판을 감안하면, 표정만으로 감정을 확정하는 AI는 맥락 의존성을 무시해 오진율이 높을 것이다. 현재 "감정 AI"가 법정·채용에 쓰이는 것에 대한 과학적 비판(APA, ACM)은 에크만 가설의 불완전성을 근거로 한다.

</details>

**심화.** "내집단 우세 효과(in-group advantage in emotion recognition)"는 에크만 이론과 Barrett 이론을 각각 어떻게 지지하거나 위협하는가? 이 효과의 크기(effect size)가 두 이론의 논쟁에서 어떤 의미를 갖는가?

<details><summary>해설</summary>

내집단 우세: Elfenbein & Ambady(2002)의 메타분석에서 사람들이 같은 문화권 표정을 다른 문화권 표정보다 ~10% 더 정확하게 인식한다는 결과. 에크만에 대한 의미: "보편적 인식"이 있다고 하더라도 문화에 따라 인식 정확도가 달라진다면, 완전한 보편성 주장은 약화된다. 그러나 에크만은 이를 "표시 규칙"의 문화별 차이로 흡수할 수 있다. Barrett에 대한 의미: 이 효과는 감정 개념이 문화마다 달리 세분화돼 있어 동일 문화권 내에서 인식이 더 쉽다는 Barrett의 예측과 일치한다. 효과 크기의 의미: ~10%의 차이는 "보편적 기반 + 문화적 조율"이라는 중간 위치를 시사한다. 순수 에크만이라면 0%, 순수 Barrett이라면 훨씬 큰 효과가 예측된다.

</details>

**논문 비평.** Barrett(2017) *How Emotions Are Made*(대중서) 또는 Ekman & Cordaro(2011) "What is meant by calling emotions basic"(*Emotion Review*)를 읽고, 각 저자가 상대방의 가장 강한 증거를 어떻게 다루는지 분석하라. 그 다루기 방식이 과학적으로 공정한가?

<details><summary>해설</summary>

Ekman & Cordaro(2011)에서 에크만은 배럿의 신경 분산 주장을 "감정 프로그램이 분산 네트워크로 구현될 수 있다"며 흡수하지만, 분산 구현이 전용 범주를 부정하지 않는다고 주장한다. 공정성 문제: 에크만이 "기본 감정"의 정의를 행동·신체·표정 수준으로 제한하고 신경 구현 주장은 유연하게 해석해, 신경 반증으로부터 이론을 보호한다. 이는 이론을 부분적으로 반증 불가로 만드는 이동(goalposts moving)이다. Barrett(*How Emotions Are Made*)은 에크만의 Fore 족 실험을 방법론적 문제(강제선택)로 비판하지만, 이 비판이 모든 문화 횡단 증거에 똑같이 적용되는지 충분히 검토하지 않는다. 결론적으로 양측 모두 상대방의 가장 강한 증거를 무력화하기 위해 이론의 범위를 유연하게 재정의하는 경향이 있다. 공정한 과학적 논쟁은 반증 가능한 예측의 선명한 제시를 요구하며, 양측 모두 이 기준에 완전히 부응하지 못한다.

</details>

---

<div align="center">

[◀ 이전: 기본 감정의 신경 증거 실패](./04-neural-failure-of-basic.md) · [📚 README](../README.md) · [다음: 아이오와 도박 과제 ▶](../ch3-somatic-marker/01-iowa-gambling-task.md)

</div>
