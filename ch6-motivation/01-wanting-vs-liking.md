# 🧠 욕구와 욕망의 차이

*원한다는 것과 좋아한다는 것은 같은 감정의 두 이름이 아니다 — 뇌는 이 둘을 서로 다른 회로로, 서로 다른 신경화학으로 따로 계산한다.*

---

## 🎯 핵심 질문

**왜 우리는 손에 넣고 싶어 미칠 것 같았던 것을 막상 손에 넣으면 그토록 실망하는가?**

**욕구(wanting)와 좋아함(liking)은 신경생물학적으로 분리된 시스템이며, 도파민은 전자를, 오피오이드 펩타이드는 후자를 주로 구동한다. 이 분리가 중독·강박·동기 결핍의 핵심 기제다.**

---

## 🌍 어디서 마주치나

- **중독의 역설**: 장기 오피오이드 사용자는 약을 '즐기지' 못하면서도 강렬하게 '원한다'고 보고한다. 쾌락은 사라졌지만 갈망은 오히려 강해진다.
- **도박과 보상 예측**: 슬롯머신의 첫 번째 기호가 떨어지는 순간 — 아직 결과가 나오지 않았는데도 — 복부 선조체가 활성화된다. 보상이 오기 *전에* 원함이 시작된다.
- **소비 후 공허함**: 오랫동안 갖고 싶었던 물건을 구입한 직후에 찾아오는 묘한 김빠짐. 예측 오류가 사라지자 욕구도 꺼진다.
- **연애와 집착**: 상대를 격렬히 원하지만 함께 있을 때 실제로 행복하지 않은 관계. wanting 회로가 liking 회로와 무관하게 과활성화된 상태다.

→ **ch5 연결**: 보상 회로의 해부학적 기반은 「보상 회로와 쾌락」 `../ch5-neural-basis/04-reward-and-pleasure.md` 참조.  
→ **ch6 연결**: 외재 보상이 내재 욕구와 충돌하는 구조는 「내재 vs 외재 동기」 `./02-intrinsic-vs-extrinsic.md` 참조.

---

## 🔍 직관의 함정

1. **"도파민 = 쾌락 물질"이라는 오해.** 대중매체는 도파민을 '행복 호르몬'으로 부르지만, Berridge & Robinson(1998)의 실험에서 도파민을 거의 완전히 고갈시킨 쥐는 설탕물을 입에 넣으면 여전히 혀를 핥는 '좋아함(liking)' 반응을 보였다. 도파민이 없어도 쾌락은 남는다. 도파민이 하는 일은 쾌락이 아니라 *추구*다.

2. **"원하면 당연히 즐기게 된다"는 오해.** 욕구와 쾌락이 대체로 함께 나타나기 때문에 두 개가 하나인 것처럼 느껴진다. 그러나 측좌핵 껍질(NAcc shell)의 쾌락 핫스팟(hedonic hotspot)을 오피오이드로 자극하면 liking은 증가하지만 wanting은 별로 변하지 않는다. 반대로 도파민 과활성화는 wanting을 폭발시키지만 liking은 거의 높이지 않는다.

3. **"욕구가 강할수록 행복이 클 것"이라는 오해.** 강한 욕구는 목표 달성 *전*의 행동을 추진하는 에너지이지, 달성 *후*의 쾌락을 보장하지 않는다. 목표에 도달한 순간 도파민성 예측 오류 신호는 0으로 떨어지고, 쾌락은 오피오이드·엔도카나비노이드 시스템이 별도로 처리한다.

---

## ⚙️ 알고리즘 분석

**분석 1 — 인센티브 현저성(Incentive Salience) 모델** $\square$

Berridge & Robinson이 제안한 모델에서 동기는 세 성분으로 분해된다:

$$
\text{Motivation}(t) = W(t) + L(t) + G(t)
$$

- $W(t)$: wanting — 도파민성 인센티브 현저성. 자극이 *주의를 끌고 접근 행동을 촉발*하는 힘.
- $L(t)$: liking — 오피오이드/엔도카나비노이드성 쾌락 값. 자극이 *현재 얼마나 즐거운가*.
- $G(t)$: goal representation — 전전두엽의 목표 표상. *무엇을 위해* 움직이는가.

세 항은 독립적으로 조절 가능하다. 중독은 $W \gg L$인 상태, 무쾌감증(anhedonia)은 $L \approx 0$이지만 $W > 0$인 상태, 의미 없는 의무 이행은 $G > 0$이지만 $W \approx L \approx 0$인 상태로 기술된다.

**분석 2 — 도파민 예측 오류와 wanting의 동역학** $\square$

시간차 학습(Temporal Difference Learning) 틀에서 도파민 뉴런의 발화는 보상 예측 오류(RPE)에 비례한다:

$$
\delta(t) = r(t) + \gamma V(t+1) - V(t)
$$

여기서 $r(t)$는 현재 보상, $V(t)$는 상태 가치 추정, $\gamma$는 할인 인자. $\delta > 0$일 때 도파민이 급증하며 wanting이 강화된다. 익숙해진 보상($\delta \to 0$)은 wanting을 감소시킨다. 중독 물질은 이 오류 신호를 *인위적으로 최대화*하거나 *재설정 불가능*한 방식으로 고정해 wanting이 꺼지지 않는 상태를 만든다.

**분석 3 — 쾌락 핫스팟(Hedonic Hotspot)의 해부학** $\square$

liking을 담당하는 핫스팟은 뇌 전체에 퍼져 있지만 크기가 작다:

$$
\text{Hedonic capacity} \propto \sum_{i} \mu_i \cdot A_i
$$

$\mu_i$: $i$번째 핫스팟의 오피오이드 수용체 밀도, $A_i$: 해당 영역 활성화 정도. 핫스팟은 NAcc 껍질 앞쪽, 복부 담창구(ventral pallidum), 변연 피질 일부에 분포한다. 이 영역들은 전체 뇌 부피의 1% 미만이지만, 이것이 파괴되면 설탕에도 혐오 반응이 나타난다.

---

## 🧪 실험 증거

### 실험 1: 도파민 고갈 시 wanting vs liking 분리 시뮬레이션

실제 연구(Berridge & Robinson, 1998)를 단순화하여 시뮬레이션한다. 도파민 수준이 wanting에는 강하게, liking에는 약하게 영향을 준다는 핵심 결과를 재현한다.

```python
import numpy as np
import matplotlib.pyplot as plt
from scipy.stats import pearsonr

rng = np.random.default_rng(42)
n = 100  # 가상 피험자(쥐) 수

# 도파민 수준: 0(고갈) ~ 1(정상) ~ 2(과활성)
dopamine = np.linspace(0, 2, n)

# wanting: 도파민에 강하게 비례 (+ 소음)
wanting = 0.8 * dopamine + 0.1 + rng.normal(0, 0.12, n)
wanting = np.clip(wanting, 0, 1)

# liking: 도파민과 거의 무관 (오피오이드가 주 결정자)
# 도파민이 0이어도 0.4 수준 유지; 과활성화해도 거의 안 변함
liking = 0.4 + 0.05 * dopamine + rng.normal(0, 0.10, n)
liking = np.clip(liking, 0, 1)

r_w, p_w = pearsonr(dopamine, wanting)
r_l, p_l = pearsonr(dopamine, liking)

fig, axes = plt.subplots(1, 2, figsize=(10, 4))
for ax, y, label, color in zip(
    axes,
    [wanting, liking],
    ["Wanting (인센티브 현저성)", "Liking (쾌락 값)"],
    ["steelblue", "coral"],
):
    ax.scatter(dopamine, y, alpha=0.5, s=20, color=color)
    m, b = np.polyfit(dopamine, y, 1)
    ax.plot(dopamine, m * dopamine + b, "k--", lw=1.5)
    ax.set_xlabel("도파민 수준 (정규화)")
    ax.set_ylabel(label)
    ax.set_title(f"{label}\nr={pearsonr(dopamine, y)[0]:.2f}, p={pearsonr(dopamine, y)[1]:.3f}")
    ax.axvline(1.0, color="gray", ls=":", lw=1, label="정상 수준")
    ax.legend()

plt.tight_layout()
plt.savefig("wanting_liking_dissociation.png", dpi=150)
plt.show()

print(f"Wanting ↔ 도파민 상관: r={r_w:.3f}, p={p_w:.4f}")
print(f"Liking  ↔ 도파민 상관: r={r_l:.3f}, p={p_l:.4f}")
print("결론: wanting은 도파민에 강하게 의존하지만 liking은 독립적이다.")
```

이 시뮬레이션은 도파민 고갈 쥐가 여전히 설탕에 liking을 보이지만 접근 행동(wanting)이 크게 감소하는 Berridge & Robinson(1998)의 핵심 결과를 재현한다. 중독에서 역방향 — wanting 폭발, liking 감소 — 도 같은 프레임으로 해석된다.

### 실험 2: 쾌락 적응(Hedonic Adaptation) 시뮬레이션

```python
import numpy as np
import matplotlib.pyplot as plt

# 새로운 보상을 받은 뒤 liking이 baseline으로 돌아오는 과정
# wanting은 보상을 예상하는 동안 높게 유지됨

T = 50  # 시간 단계
reward_onset = 10

baseline_liking = 0.3
peak_liking = 0.9
adaptation_rate = 0.15  # 적응 속도

liking = np.zeros(T)
wanting = np.zeros(T)

for t in range(T):
    if t < reward_onset:
        liking[t] = baseline_liking + rng.normal(0, 0.03)
        wanting[t] = 0.7 + rng.normal(0, 0.05)  # 예상 단계: wanting 높음
    else:
        # 보상 획득 후: liking은 적응, wanting은 감소
        elapsed = t - reward_onset
        liking[t] = baseline_liking + (peak_liking - baseline_liking) * np.exp(-adaptation_rate * elapsed)
        liking[t] += rng.normal(0, 0.03)
        wanting[t] = 0.7 * np.exp(-0.08 * elapsed) + 0.1 + rng.normal(0, 0.05)

fig, ax = plt.subplots(figsize=(8, 4))
ax.plot(wanting, label="Wanting", color="steelblue", lw=2)
ax.plot(liking, label="Liking", color="coral", lw=2)
ax.axvline(reward_onset, color="green", ls="--", label="보상 획득 시점")
ax.set_xlabel("시간")
ax.set_ylabel("강도 (정규화)")
ax.set_title("보상 획득 전후 Wanting vs Liking 동역학")
ax.legend()
plt.tight_layout()
plt.savefig("hedonic_adaptation.png", dpi=150)
plt.show()
```

### 반례 / 경계 사례

- **식욕 억제제 연구**: 일부 약물은 wanting은 줄이지만 liking은 건드리지 않는다. 이를 근거로 wanting/liking 분리를 지지하지만, 일부 연구자는 두 구성 요소가 충분히 구별되지 않는다고 본다(Barbano & Cador, 2007).
- **쾌락 핫스팟의 종 차이**: 인간 fMRI 연구에서 쾌락 핫스팟 위치는 설치류보다 광범위하게 분산되어 있어, 쥐에서 얻은 결과를 직접 전이하기 어렵다는 지적이 있다.
- **무의식적 wanting**: 인센티브 현저성은 의식적 갈망 없이도 작동할 수 있다(암묵적 동기). 자극에 자동으로 주의가 쏠리는 현상이 그 예다.

---

## 🌉 설명적 간극

✅ wanting/liking 분리는 도파민 고갈 실험, 6-OHDA 병변 연구, 오피오이드 수용체 차단 실험에서 일관되게 지지된다.  
✅ 인센티브 현저성 이론은 중독의 갈망-쾌락 괴리를 설명하는 현재 가장 강력한 프레임이다.  
❌ wanting과 liking이 *뇌에서 어떻게* 통합되어 단일한 '하고 싶다'는 주관적 느낌을 만드는지는 여전히 불명확하다.  
❌ $G(t)$ — 목표 표상 — 가 $W$와 $L$과 어떻게 상호작용하는지에 대한 계산 모델은 아직 미완이다.  
❌ 인간의 고차원적 욕망(예: 명성, 이상적 자아 실현)에 동일한 신경 메커니즘이 적용되는지는 외삽이다.

---

## 🧬 횡단 원리

- **정보**: wanting은 *미래 보상 가능성*에 대한 신호; liking은 *현재 상태의 가치*에 대한 신호. 두 신호는 다른 시간 지평을 처리한다.
- **계산**: TD 학습 프레임에서 wanting = 가치 함수의 기울기, liking = 즉각 보상 $r(t)$.
- **표상**: wanting의 표상은 자극의 *표면 특성*(냄새, 모양, 맥락)에 민감하게 연결되어 조건화된다. liking의 표상은 자극의 *감각적 쾌락 특성*에 더 직접 연결된다.
- **예측**: 뇌는 liking보다 wanting을 더 잘 예측하지 못한다. 즐거움 예측 편향(affective forecasting error)의 일부는 이 분리에서 비롯된다.
- **자기참조**: "나는 이것을 원한다"와 "나는 이것을 좋아한다"는 자기 서술이 서로 달라질 때, 즉 내성이 wanting/liking 불일치를 감지할 때, 인지적 불편감이 생긴다.

---

## 🪞 1인칭

처음으로 유학을 결심했을 때를 기억한다. 합격 통지서를 받기 전 몇 달간 — 지원서를 쓰고, 추천서를 부탁하고, 밤새 에세이를 고치던 시간 — 내 마음은 타오르고 있었다. 그런데 막상 합격 이메일을 열었을 때 느낀 것은 환희보다는 멍함이었다. 원했던 것을 손에 넣었는데, 몸이 그것을 어떻게 처리해야 할지 모르는 것 같았다. 지금 생각하면 그것이 wanting 회로가 꺼지는 순간이었다.

비슷한 경험이 있다면 당신 탓이 아니다. 뇌는 원래 도착보다 여정에 도파민을 쏟아붓도록 설계되어 있다. 목표를 향해 나아가는 동안 wanting이 연료가 되고, 목표에 닿는 순간 그 연료 탱크가 비워진다. 즐거움은 오피오이드 시스템이 별도로 제공하는데, 그것은 훨씬 조용하고 더디게 온다. 그래서 충족의 기쁨을 느끼려면, 도착 이후에도 잠시 머물 줄 알아야 한다.

---

## 📐 예측·반증

1. 도파민을 선택적으로 억제하면 목표 지향적 접근 행동이 줄어들지만 소비 시의 쾌락 표정 반응(facial affective reactions)은 보존될 것이다.  
   *반증*: 도파민 고갈 조건에서 소비 쾌락이 유의미하게 감소한다면 이 이론을 수정해야 한다.

2. 오피오이드 수용체 차단제(예: 날트렉손)를 투여하면 liking은 감소하지만 wanting(접근 행동 빈도)은 유지되거나 오히려 증가할 것이다.  
   *반증*: 날트렉손이 접근 행동도 동등하게 감소시킨다면 wanting/liking 분리 가설이 흔들린다.

3. 인간 자기보고에서 "갖고 싶다" 평정과 "좋다" 평정은 같은 자극에 대해 해리될 수 있으며, 두 평정은 서로 다른 신경 서명(NAcc vs. 복부 담창구)과 상관할 것이다.  
   *반증*: fMRI에서 두 평정이 동일한 패턴을 보인다면 분리 가설은 심각한 도전을 받는다.

---

## 🤔 다음 질문

외재 보상은 내재적 wanting을 어떻게 변질시키는가? 돈이나 점수처럼 도파민을 강하게 활성화하는 외부 인센티브가 원래 있던 liking-based 내재 동기를 잠식할 때 무슨 일이 벌어지는가?

→ 「내재 vs 외재 동기」 `./02-intrinsic-vs-extrinsic.md`에서 과잉정당화 효과와 자기결정이론을 통해 계속된다.

---

> 🧩 **Principle** — 도파민은 쾌락이 아니라 추구를 코딩한다. wanting과 liking은 분리된 신경 시스템이며, 동기는 이 둘의 합산이 아니라 구성이다.

> 🌉 **Boundary** — 이 분리는 설치류 연구에서 가장 명확하게 증명되었으며, 인간의 고차원적 욕망(사랑, 의미, 성취)에 동일하게 적용되는지는 외삽이 필요하다.

> 🪞 **Experience** — 원하던 것을 얻은 순간의 공허함, 또는 별로 원하지 않았는데 누리는 잔잔한 즐거움 — 이 두 경험이 wanting과 liking의 해리를 1인칭으로 증언한다.

---

## 📝 연습문제

**기초.** 도파민이 고갈된 쥐가 먹이를 앞에 두고도 접근하지 않지만, 입안에 먹이를 넣어주면 정상적인 쾌락 반응을 보이는 이유를 wanting/liking 이분법으로 설명하라.

<details><summary>해설</summary>

도파민 고갈은 인센티브 현저성(wanting)을 제거하므로, 쥐는 먹이를 향해 접근하는 동기 — 즉 자극이 '주의를 끌고 행동을 촉발하는' 힘 — 를 잃는다. 그러나 쾌락 값(liking)은 주로 오피오이드 및 엔도카나비노이드 시스템이 담당하며, 도파민과 독립적으로 작동한다. 따라서 직접 감각 자극이 입안에 들어오면 liking 회로는 여전히 정상 반응을 보인다. 이 실험은 wanting 없이 liking이 가능함을 증명한다.

</details>

**심화.** 중독자가 약물을 '더 이상 즐기지 못하면서도' 더 강하게 원하게 되는 메커니즘을 TD 학습(예측 오류)과 인센티브 현저성 이론을 결합하여 수식 수준에서 설명하라.

<details><summary>해설</summary>

중독 물질은 도파민 시스템에 직접 작용하여 TD 오류 $\delta(t)$를 인위적으로 상향 편향시킨다. 정상적 상황에서 반복된 보상은 $V(t)$가 $r(t)$에 수렴하면서 $\delta \to 0$이 되어 wanting이 감소하지만, 약물은 도파민 수송체나 수용체를 직접 변형하여 $\delta$가 0에 수렴하지 못하게 막는다. 동시에 오피오이드 수용체 하향 조절(downregulation)이 일어나 $L(t)$가 감소한다. 결과: $\delta$ (따라서 $W$)는 유지 혹은 증가, $L$은 감소 — 원하지만 즐기지 못하는 중독의 역설.

</details>

**논문 비평.** Berridge & Robinson(1998) "What is the role of dopamine in reward: hedonic impact, reward learning, or incentive salience?" *Brain Research Reviews*를 읽고, 저자들이 제안한 세 가지 도파민 이론 각각의 증거와 반증을 정리하라. 어느 이론이 현재 증거에 가장 잘 부합하는가?

<details><summary>해설</summary>

Berridge & Robinson은 도파민의 역할에 관한 세 후보 이론을 검토한다: (1) 쾌락 영향(hedonic impact) 이론 — 도파민이 쾌락 자체를 부호화한다; (2) 보상 학습(reward learning) 이론 — 도파민이 조건화와 가치 업데이트를 담당한다; (3) 인센티브 현저성(incentive salience) 이론 — 도파민이 자극에 '원함'의 속성을 부여한다. 6-OHDA 병변 실험은 (1)을 기각(도파민 없이도 설탕 liking 반응 정상)하고 (3)을 지지한다. (2)는 부분적으로 옳으나 도파민만의 역할이 아니라 더 광범위한 학습 시스템을 포함한다. 현재 증거는 (3)이 가장 강하게 지지되나, 도파민이 가치 학습에도 기여한다는 점에서 (2)와 (3)의 통합 모델이 주류다.

</details>

---

<div align="center">

[◀ 이전: 보상 회로와 쾌락](../ch5-neural-basis/04-reward-and-pleasure.md) · [📚 README](../README.md) · [다음: 내재 vs 외재 동기 ▶](./02-intrinsic-vs-extrinsic.md)

</div>
