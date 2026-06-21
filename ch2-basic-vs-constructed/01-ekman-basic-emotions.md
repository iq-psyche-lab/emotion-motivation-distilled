# 🧠 에크만의 기본 감정: 얼굴은 진화가 쓴 언어인가

*폴 에크만은 감정이 문화를 초월하는 생물학적 범주라고 주장했다 — 분노·혐오·공포·기쁨·슬픔·놀람(그리고 나중에 경멸)이라는 여섯 혹은 일곱 가지 기본 감정은 종-특이적 회로에서 발화하여 보편적 표정으로 출력된다는 것이다.*

## 🎯 핵심 질문

인간의 얼굴 표정은 생물학적으로 고정된 감정 신호인가, 아니면 문화가 조각한 관습적 기호인가?

**에크만의 답: 핵심 감정 표정은 진화적으로 프로그래밍된 보편 신호이며, 자극이 특정 감정 프로그램을 촉발하면 그 프로그램이 표정·자율신경·행동 경향을 일괄 조율한다.**

이 주장은 단순히 "사람들은 비슷하게 웃는다"는 관찰이 아니다. 그것은 하향식(top-down) 인과 구조를 함축한다: 감정 범주($\text{공포}$)가 먼저 존재하고, 그것이 전용 신경 회로를 활성화하며, 표정은 그 출력이다. 이 구조가 맞다면 감정은 뇌에서 국소화 가능한 실재(locatable entity)다.

## 🌍 어디서 마주치나

- **법정 심리학**: 증인 혹은 피의자의 미세 표정(microexpression)을 훈련된 분석가가 판독해 기만 여부를 추정하는 FACS(Facial Action Coding System) 기반 실무.
- **HCI/감정 AI**: 카메라로 사용자의 얼굴 근육 움직임을 추적해 분노·슬픔·피로를 자동 분류하는 감정 인식 소프트웨어.
- **임상 면접**: 우울증 환자의 눌린 표정(flat affect)이나 조증의 과장된 표정을 진단 단서로 읽는 임상 관행.
- **문화 간 팀 교육**: 다국적 기업이 "표정은 전 세계 공통"이라는 전제 아래 갈등 탐지 훈련을 설계하는 장면.

→ 증거의 강점과 한계를 보려면 [`02-evidence-for-basic.md`](./02-evidence-for-basic.md) 참조.
→ 이 모델의 신경과학적 가정이 어떻게 흔들리는지는 [`04-neural-failure-of-basic.md`](./04-neural-failure-of-basic.md) 참조.

## 🔍 직관의 함정

1. **"표정이 비슷하면 감정도 같다"**: 표정의 유사성이 내적 상태의 동일성을 보증하지 않는다. 동일한 근육 움직임(Duchenne smile)이 기쁨과 안도, 사회적 의례에서 동시에 나타날 수 있다. 에크만의 이론은 표정-감정 대응이 1:1임을 가정하지만, 그 가정 자체가 검증 대상이다.

2. **"보편성은 문화 학습을 배제한다"**: 전 세계 사람들이 비슷하게 공포 표정을 인식한다는 사실이 그 표정이 타고난 것임을 직접 증명하지는 않는다. 공통 신체 구조(눈·코·입의 배치)와 공유된 진화적 위협 환경이 *학습을 통해* 수렴한 결과일 수도 있다. 선천성과 보편성은 구별해야 한다.

3. **"기본 감정은 6가지로 확정됐다"**: 에크만 자신이 목록을 여러 차례 수정했다 — 경멸을 추가했고, 당혹감·흥미·만족을 후보로 거론했다. "기본"의 기준(진화적 기능, 신경적 전용성, 표정 보편성, 자율신경 서명)이 연구마다 달리 적용되어 목록이 유동적이다.

## ⚙️ 알고리즘 분석

**분석 1 (자극-평가-출력 캐스케이드)**

에크만 모델의 인과 구조는 다음 연쇄로 표현된다:

$$
S \;\xrightarrow{\text{자동 평가}}\; E_k \;\xrightarrow{\text{감정 프로그램 발화}}\; \{F_k,\, A_k,\, B_k\}
$$

여기서 $S$는 자극, $E_k$는 $k$번째 기본 감정 범주, $F_k$는 표정(facial expression), $A_k$는 자율신경 패턴(autonomic pattern), $B_k$는 행동 경향(action tendency)이다. 평가는 의식 이전에 일어나므로(Tomkins 1962; Ekman 1992) 하향식이 아니라 *자동적 하향식*이다. $\square$

**분석 2 (표정의 FACS 인코딩)**

각 기본 감정은 Action Unit(AU)의 조합으로 특정된다. 예를 들어 공포:

$$
\text{공포} = \text{AU1}+\text{AU2}+\text{AU4}+\text{AU5}+\text{AU7}+\text{AU20}+\text{AU26}
$$

이 조합의 안정성이 보편성 주장의 경험적 핵심이다. 만약 문화권마다 다른 AU 조합이 "공포"로 인식된다면, 또는 동일 AU 조합이 다른 감정으로 해석된다면, 이론은 반증 압박을 받는다. $\square$

**분석 3 (Fore 족 실험의 구조)**

에크만과 프리슨(1969)은 서구 미디어에 노출되지 않은 파푸아뉴기니 Fore 족에게 이야기("당신의 아이가 죽었습니다. 당신은 ___합니다")를 들려주고, 서구인의 표정 사진 중 어느 것이 그 상황에 맞는지 고르게 했다. 비율 $p(\text{correct})$가 우연 수준 $\frac{1}{n}$을 크게 상회했다는 결과가 핵심이다:

$$
p_{\text{Fore}} \gg \frac{1}{n_{\text{choices}}}
$$

다만 이 설계는 강제선택(forced-choice)이라 반응 편향을 통제하기 어렵다는 방법론적 비판이 뒤따른다(Russell 1994). $\square$

**분석 4 (감정 프로그램의 모듈성 가정)**

에크만이 함축하는 것은 *기능적 모듈성*이다: 각 기본 감정은 독립적으로 진화한 서브루틴이고, 입력(자극 유형)이 다르면 서브루틴이 달라진다. 이를 수식화하면:

$$
\nexists\; k \ne l \;\text{s.t.}\; \text{Module}_k = \text{Module}_l
$$

이 가정이 신경영상 데이터에서 지지받는지는 제4장 [`04-neural-failure-of-basic.md`](./04-neural-failure-of-basic.md)의 핵심 문제다. $\square$

## 🧪 실험 증거

### 실험 1: 강제선택 인식 실험 시뮬레이션

다음 코드는 Ekman & Friesen(1969) 류 실험의 혼동 행렬(confusion matrix)을 시뮬레이션한다. 기본 감정 이론이 맞다면 대각선(정확 인식률)이 높아야 한다.

```python
import numpy as np
import matplotlib.pyplot as plt
from scipy.stats import chi2_contingency

rng = np.random.default_rng(42)

emotions = ["분노", "혐오", "공포", "기쁨", "슬픔", "놀람"]
n = 6

# 기본 감정 이론 예측: 높은 대각선 정확도
# 실제 연구에서 보고된 대략적 정확률을 반영
diagonal_accuracy = np.array([0.74, 0.82, 0.76, 0.97, 0.73, 0.68])

def make_confusion(diag_acc, n_trials=100):
    matrix = np.zeros((n, n))
    for i, acc in enumerate(diag_acc):
        correct = int(n_trials * acc)
        matrix[i, i] = correct
        wrong = n_trials - correct
        others = [j for j in range(n) if j != i]
        # 오답을 인접 감정에 더 많이 배분 (현실적 오류 패턴)
        weights = np.ones(n - 1)
        weights[(i - 1) % (n - 1)] = 2.0  # 인접 감정에 2배 가중
        weights = weights / weights.sum()
        errors = rng.multinomial(wrong, weights)
        for k, j in enumerate(others):
            matrix[i, j] = errors[k]
    return matrix

confusion = make_confusion(diagonal_accuracy)

fig, axes = plt.subplots(1, 2, figsize=(14, 5))

# 혼동 행렬 시각화
im = axes[0].imshow(confusion, cmap="Blues")
axes[0].set_xticks(range(n))
axes[0].set_yticks(range(n))
axes[0].set_xticklabels(emotions, fontsize=9)
axes[0].set_yticklabels(emotions, fontsize=9)
axes[0].set_xlabel("선택된 표정")
axes[0].set_ylabel("제시된 감정")
axes[0].set_title("기본 감정 인식 혼동 행렬\n(Ekman & Friesen 1969 시뮬레이션)")
plt.colorbar(im, ax=axes[0])
for i in range(n):
    for j in range(n):
        axes[0].text(j, i, f"{confusion[i,j]:.0f}",
                     ha="center", va="center", fontsize=8,
                     color="white" if confusion[i,j] > 60 else "black")

# 감정별 정확률 바 차트
acc = confusion.diagonal() / confusion.sum(axis=1) * 100
axes[1].bar(emotions, acc, color="steelblue", edgecolor="white")
axes[1].axhline(100/n, color="red", linestyle="--", label=f"우연 수준 ({100/n:.1f}%)")
axes[1].set_ylim(0, 100)
axes[1].set_ylabel("정확 인식률 (%)")
axes[1].set_title("감정별 인식 정확률")
axes[1].legend()

plt.tight_layout()
plt.savefig("ekman_confusion_matrix.png", dpi=150, bbox_inches="tight")
plt.show()
print(f"평균 정확률: {acc.mean():.1f}%  (우연 수준: {100/n:.1f}%)")

# 카이제곱 검정: 대각선이 우연보다 유의미하게 높은가?
chi2, p, dof, _ = chi2_contingency(confusion)
print(f"χ²({dof}) = {chi2:.2f}, p = {p:.4e}")
```

이 시뮬레이션은 Ekman(1969, 1987), Ekman et al.(1987, *Science*) 및 Matsumoto(2001)의 보고를 참조하여 구성했다. 기쁨의 인식률(~97%)이 가장 높고, 놀람과 슬픔이 상대적으로 낮은 패턴은 원 연구와 부합한다.

### 반례 / 경계 사례

- **Russell(1994)**: 강제선택 방식 대신 자유 명명(free labeling) 과제를 사용하면 문화 간 일치율이 극적으로 떨어진다. 인식의 "보편성"은 방법론 아티팩트일 수 있다.
- **Gendron et al.(2014)**: 나미비아의 히마바(Himba) 족은 서구인이 명확히 구별하는 공포·놀람 표정을 단일 범주로 묶는다. 보편성의 해상도(granularity)에 의문을 제기한다.
- **미세표정 탐지 정확도**: FACS 훈련을 받은 전문가도 기만 탐지 정확률이 우연 수준(~54%)에 근접하며, 법정 심리학 응용의 타당성에 의문이 제기된다(Bond & DePaulo 2006).

## 🌉 설명적 간극

✅ 도달: 평균적 조건에서 표정 인식의 문화 간 유사성 설명.
✅ 도달: 얼굴 근육 움직임의 기능적 패턴을 정밀하게 기술하는 FACS 체계.
✅ 도달: 자동적·전의식적 감정 반응의 진화적 합리성 제시.
✅ 도달: 임상·법정·HCI 분야에서 작동 가능한 분류 틀 제공.

❌ 도달 못 함: 왜 동일한 표정이 맥락에 따라 다른 감정으로 경험되는지.
❌ 도달 못 함: 감정의 주관적 질(qualia) — "이 공포가 *어떤 느낌*인지"의 설명.
❌ 도달 못 함: 감정 어휘가 없는 문화에서 감정 범주가 어떻게 구성되는지.
❌ 도달 못 함: 같은 신경 기질이 여러 감정 범주에 동시 기여한다는 메타분석 결과의 설명.

## 🧬 횡단 원리

**정보**: 표정은 감정 상태에 관한 신호(signal)다. 에크만 모델은 신호와 상태 간 고정된 코드(code)를 가정한다 — 채널 잡음이나 맥락 의존적 디코딩을 최소화.

**계산**: 감정 프로그램은 자극 유형을 평가하고 출력 패키지를 선택하는 *분류기(classifier)*처럼 작동한다. 에크만의 모델은 이 분류기가 하드코딩됐다고 본다.

**표상**: 기본 감정은 개념적 표상 이전에 존재하는 서브-개인적(sub-personal) 표상으로 이해될 수 있다 — 언어나 문화적 범주가 없어도 작동하는 표상.

**예측처리**: 자유 에너지 원리(Friston) 관점에서 에크만의 감정 프로그램은 선행 예측(prior)으로 재해석 가능하다 — 단 이 재해석은 배럿의 구성주의와 충돌하지 않는다는 점이 역설적이다.

**자기참조**: "나는 지금 두렵다"는 자기귀속적 판단은 에크만 모델에서 부차적이다. 공포 회로가 먼저 발화하고 자기인식은 나중에 따라온다.

## 🪞 1인칭

나는 처음 에크만의 사진 실험을 접했을 때 즉각적인 설득감을 느꼈다 — 파푸아뉴기니 원주민의 표정과 내 표정이 겹쳐 보이는 그 순간, "아, 감정은 정말로 보편적인 언어구나"라는 느낌이 들었다. 하지만 그 설득감 자체가 하나의 현상이었다. 나는 강제선택 사진을 보며 "이것은 공포"라고 고를 때, 내가 이미 알고 있는 감정 범주를 사진에 *투사*하고 있는 것은 아닌가 — 사진이 범주를 유발한 것이 아니라, 내 범주가 사진을 해석한 것은 아닌가?

그 의심은 에크만을 틀렸다고 확정하지는 않는다. 하지만 확정적 설득감과 실제 증거 사이의 간극을 자각하게 했다. 이론을 처음 들을 때의 "당연하지" 반응은 종종 검증의 출발점이 아니라 검증을 막는 장벽이다. 에크만의 이론은 그 장벽을 가장 정교하게 세운 이론 중 하나이기도 하고, 그 때문에 가장 치열하게 시험받은 이론이기도 하다.

## 📐 예측·반증

1. **예측**: 서구 문화권과 격리된 집단에서도 공포 표정을 공포 관련 시나리오와 연결시키는 비율이 우연 수준보다 유의미하게 높다.
   *반증*: 자유 명명 과제를 사용하고 강제선택 편향을 제거했을 때, 비서구 고립 집단의 인식률이 우연 수준($1/n$)과 유의미하게 다르지 않다.

2. **예측**: FACS 기반 AU 조합은 문화권마다 동일한 감정과 대응한다.
   *반증*: 동일 AU 조합이 서로 다른 감정으로 해석되는 문화권이 발견되거나, 각 문화권이 다른 AU 조합을 동일 감정으로 사용하는 사례가 체계적으로 보고된다.

3. **예측**: 선천적 시각 장애인은 사회적 학습 기회가 없음에도 기본 감정 표정을 생성한다.
   *반증*: 선천맹 운동선수의 표정이 문화권별로 유의미하게 다르거나, 시각 정상인과 체계적으로 다른 패턴을 보인다. (→ 이 증거는 [`02-evidence-for-basic.md`](./02-evidence-for-basic.md)에서 자세히 다룬다.)

4. **예측**: 뇌의 특정 영역(편도체, 전방 섬엽 등)이 특정 기본 감정과 일대일로 대응한다.
   *반증*: 메타분석에서 동일 뇌 영역이 여러 감정에서 활성화되고, 동일 감정이 여러 뇌 영역에 분산된다. (→ 자세한 반증은 [`04-neural-failure-of-basic.md`](./04-neural-failure-of-basic.md).)

## 🤔 다음 질문

에크만의 주장을 지지하는 세 기둥 — 문화 횡단 인식, 영아의 자발적 표정, 선천맹인의 표정 — 은 각각 얼마나 강한가? 각 기둥의 강점과 방법론적 균열을 살펴보면, 기본 감정 이론이 어디까지 서 있고 어디서 흔들리는지를 더 정밀하게 볼 수 있다.

→ [`02-evidence-for-basic.md`](./02-evidence-for-basic.md) — 「기본 감정 이론의 증거」

---

> 🧩 **Principle** — 에크만의 기본 감정 이론은 표정-감정의 고정된 코드를 가정한다: 자극이 특정 감정 프로그램을 활성화하면, 그 프로그램이 표정·자율신경·행동 경향을 일괄 조율한다.

> 🌉 **Boundary** — 이 이론은 표정의 평균적 문화 간 유사성은 설명하지만, 동일 표정이 맥락에 따라 다르게 해석되는 현상, 신경영상에서 감정 범주와 뇌 영역의 다대다 대응, 그리고 감정 어휘가 경험을 구성하는 방식은 설명하지 못한다.

> 🪞 **Experience** — 에크만의 표정 사진을 보는 순간의 즉각적 인식은 이론을 검증하는 증거가 아니다 — 그것은 이론이 설명하려는 현상 자체다. 설득감과 증거를 구별하는 것이 이 분야에서 가장 중요한 인식론적 훈련이다.

## 📝 연습문제

**기초.** 에크만의 FACS 체계에서 "공포" 표정을 구성하는 주요 Action Unit을 세 가지 이상 나열하고, 각 AU가 어떤 근육 움직임에 해당하는지 설명하라.

<details><summary>해설</summary>

공포 표정의 핵심 AU는 다음과 같다: AU1(내측 눈썹 올림, frontalis pars medialis), AU2(외측 눈썹 올림, frontalis pars lateralis), AU4(눈썹 내림·당김, corrugator/depressor supercilii), AU5(위 눈꺼풀 올림, levator palpebrae), AU7(눈꺼풀 긴장, orbicularis oculi), AU20(입술 옆으로 당김, risorius), AU26(턱 내림, masseter 이완). 공포의 진화적 기능에 비추면, AU5·AU7의 눈 확장은 시야 확보, AU20의 입술 당김은 발성 준비, AU26의 입 벌림은 빠른 산소 흡입과 연결된다.

</details>

**심화.** Russell(1994)의 "강제선택 편향" 비판을 구체적으로 설명하고, 이 비판을 통제하는 실험 설계를 하나 제안하라.

<details><summary>해설</summary>

Russell의 비판: 에크만의 실험은 피험자에게 정해진 감정 단어 목록 중 하나를 선택하게 강제한다. 이때 피험자가 사진의 감정을 정확히 인식하지 못하더라도, 제시된 선택지 중 "가장 그럴듯한" 것을 고르는 추측(guessing)으로 정답률이 상승한다. 특히 선택지가 적을수록(예: 6가지) 이 효과가 크다. 대안 설계: (1) 자유 명명(free naming) — 피험자가 아무 단어나 쓸 수 있게 한 뒤, 응답을 사후에 범주화. (2) 이야기-표정 매칭(story-photo matching)이되, 표정 목록을 훨씬 넓게(20개 이상) 제공. (3) 반응 신뢰도(rating) 방식으로 확신 수준을 기록해 추측 반응을 분리. 이 설계들은 Gendron et al.(2014)이 사용한 방법과 유사하며, 보편성의 범위를 좁혔다.

</details>

**논문 비평.** Ekman(1987)의 "Universals and cultural differences in facial expressions of emotion"(*Nebraska Symposium on Motivation*)을 읽고, 저자가 "보편성"을 조작적으로 어떻게 정의했는지 분석하라. 그 정의가 이론의 반증 가능성에 어떤 영향을 미치는지 비판하라.

<details><summary>해설</summary>

에크만(1987)은 보편성을 두 가지로 조작화했다: (a) 특정 표정에 대한 감정 귀속의 문화 간 일치율이 우연 이상, (b) 동일 정서 유발 자극에 대해 다른 문화권 피험자들이 유사한 표정을 생성. 비판: 첫째, (a)는 인식의 유사성만 측정하며 산출(production)의 보편성을 함의하지 않는다. 둘째, 에크만은 보편성에 예외를 "표시 규칙(display rules)"으로 흡수한다 — 표현이 억제되거나 과장되어도 그것은 이론의 반례가 아니라 문화적 조절의 증거가 된다. 이 흡수 장치는 이론을 경험적으로 반증하기 어렵게 만든다. 좋은 이론은 무엇이 발견되면 틀렸다고 인정할지를 선명히 해야 하는데, "표시 규칙"은 거의 모든 반례를 재흡수할 수 있는 면역 기제다.

</details>

---

<div align="center">

[◀ 이전: 감정 연구의 방법론](../ch1-what-is-emotion/05-methodology.md) · [📚 README](../README.md) · [다음: 기본 감정 이론의 증거 ▶](./02-evidence-for-basic.md)

</div>
