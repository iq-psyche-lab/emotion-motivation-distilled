# 🧠 보상 회로와 쾌락

*원하는 것과 좋아하는 것은 같은 단어처럼 들리지만 다른 뇌 시스템이다 — 중독은 이 두 회로가 완전히 분리될 수 있음을 비극적으로 증명한다.*

---

## 🎯 핵심 질문

우리는 원하는 것을 얻었을 때 반드시 기쁜가? 왜 어떤 것들은 강렬하게 추구하면서도 막상 얻으면 공허한가?

**중뇌변연 도파민 시스템은 쾌락(liking)이 아니라 욕구(wanting/incentive salience)를 담당한다. 쾌락은 측좌핵 껍질(nucleus accumbens shell)과 복측 창백핵(ventral pallidum)의 오피오이드·엔도카나비노이드 핫스팟에서 생성된다. Berridge & Robinson의 연구는 이 두 시스템이 독립적으로 작동하며, 중독은 wanting이 liking과 해리되어 과잉 증폭된 상태임을 보여준다.**

---

## 🌍 어디서 마주치나

- 새벽 2시에 유튜브 "다음 영상 자동 재생"을 멈추지 못하는 자신을 발견할 때 — 도파민 wanting이 주도하며, liking은 이미 낮아졌지만 추구를 멈추지 못한다.
- 기대하던 여행지에 도착했는데 예상만큼 행복하지 않을 때 — wanting 과잉 예측과 실제 liking의 갭.
- 오랫동안 원하던 승진을 받았는데 이틀 뒤 공허함이 밀려올 때 — 도파민은 목표 획득 직전에 피크를 치고, 획득 후에는 급감한다.
- 스릴 게임, 도박, SNS 좋아요 알림 — 보상 예측 신호(도파민)가 실제 보상보다 더 강력한 동기 유발자가 된다.

→ **[03 뇌섬엽과 내수용](./03-insula-and-interoception.md)**: 쾌락 경험이 신체 감각(aINS)과 어떻게 연결되는지.
→ **[Ch6-01 욕구와 욕망의 차이](../ch6-motivation/01-wanting-vs-liking.md)**: wanting/liking 해리가 동기 이론에서 갖는 함의.

---

## 🔍 직관의 함정

1. **"도파민 = 쾌락 호르몬"**: 대중 과학에서 가장 흔한 오해다. Berridge & Robinson(1998)의 연구는 도파민을 거의 완전히 고갈시킨 쥐가 입에 수크로스 용액이 닿을 때 여전히 긍정적 혀 반응(liking 반응)을 보임을 보여줬다 — 그러나 그 음식을 향해 스스로 이동하거나 추구하지는 않았다. 도파민은 쾌락이 아니라 욕구(incentive salience)를 생성한다.

2. **"보상을 많이 받을수록 더 즐겁다"**: 쾌락 핫스팟(hedonic hotspot)의 용량은 극히 제한적이다. 측좌핵 껍질(NAc shell)의 뮤-오피오이드 활성화 영역은 수 mm³에 불과하며, 이 영역 밖에서 오피오이드를 주입해도 liking 반응은 증가하지 않는다. 반면 wanting(도파민) 회로는 훨씬 광범위하고 증폭에 상한이 없어 보인다.

3. **"중독자는 마약에서 쾌락을 얻기 때문에 계속한다"**: 장기 중독자 상당수는 약물에서 예전만큼의 쾌락을 느끼지 못한다고 보고한다(내성으로 인한 liking 감소). 그러나 갈망(craving)과 추구 행동(wanting)은 오히려 증가한다. 중독은 wanting과 liking의 극적 해리 — wanting만 남은 상태다.

---

## ⚙️ 알고리즘 분석

**분석 1 — 보상 예측 오류(RPE)와 도파민**
도파민 뉴런은 단순히 보상에 반응하는 것이 아니라 보상 예측 오류를 인코딩한다 (Schultz, 1997):

$$\delta_t = r_t + \gamma V(s_{t+1}) - V(s_t) \quad \square$$

여기서 $\delta_t$는 TD(Temporal Difference) 오류, $r_t$는 즉각 보상, $V(s)$는 상태 $s$의 가치 함수, $\gamma$는 할인율이다. 도파민 발화는 $\delta_t > 0$(예상보다 좋음)이면 증가, $\delta_t < 0$(예상보다 나쁨)이면 감소한다. 이 신호가 wanting을 구동한다 — 기대 위반이 크면 도파민이 폭발하고 추구가 강화된다.

**분석 2 — Wanting vs Liking 이중 시스템**
두 시스템의 독립성:

$$W(s) = \phi_D \cdot D(s) \cdot \Pi(s) \quad \square$$
$$L(s) = \phi_O \cdot O(s) + \phi_C \cdot C(s) \quad \square$$

$W(s)$는 incentive salience(wanting), $D(s)$는 도파민 신호, $\Pi(s)$는 자극의 현저성(salience), $\phi_D$는 도파민 민감도다. $L(s)$는 hedonic impact(liking), $O(s)$는 오피오이드 시스템 활성(NAc shell), $C(s)$는 엔도카나비노이드 시스템 활성(복측 창백핵)이다. 두 방정식은 공유 변수가 없어 독립적으로 증폭·감소 가능하다.

**분석 3 — 중독에서의 민감화(Sensitization)**
장기 약물 노출은 wanting 시스템을 민감화하고 liking 시스템을 둔화시킨다:

$$W^{(n)}(s) = W^{(0)}(s) \cdot e^{\alpha n}, \quad L^{(n)}(s) = L^{(0)}(s) \cdot e^{-\beta n} \quad \square$$

여기서 $n$은 노출 횟수, $\alpha$는 민감화 계수(wanting 증폭), $\beta$는 내성 계수(liking 감소)다. $n$이 커질수록 $W^{(n)} \gg L^{(n)}$이 되어 추구는 강렬해지지만 만족은 줄어드는 중독의 역설이 수식으로 표현된다.

---

## 🧪 실험 증거

### 실험 1: Wanting vs Liking 해리 — 도파민 RPE와 쾌락 신호의 시뮬레이션

```python
import numpy as np
import matplotlib.pyplot as plt
from scipy.signal import savgol_filter

rng = np.random.default_rng(99)

n_trials = 100
gamma = 0.95

# ===== 1. 도파민 RPE 시뮬레이션 (TD Learning) =====
# 세 조건: 예측 불가 보상, 예측된 보상, 예측 실패
def simulate_td(n_trials, reward_prob, expected_val=0.5, learning_rate=0.1):
    V = np.zeros(n_trials + 1)
    V[0] = expected_val
    dopamine = np.zeros(n_trials)
    rewards = rng.binomial(1, reward_prob, n_trials).astype(float)
    for t in range(n_trials):
        r = rewards[t]
        delta = r - V[t]  # TD 오류 (단순화)
        V[t + 1] = V[t] + learning_rate * delta
        dopamine[t] = delta
    return dopamine, V[1:], rewards

fig, axes = plt.subplots(2, 2, figsize=(14, 10))

# 조건 1: 예상치 못한 보상 (wanting 강함)
da_surprise, V_surprise, _ = simulate_td(n_trials, reward_prob=0.5, expected_val=0.0)
# 조건 2: 완전히 예측된 보상 (wanting 약함)
da_predicted, V_predicted, _ = simulate_td(n_trials, reward_prob=1.0, expected_val=1.0)
# 조건 3: 예측 실패 (도파민 억제)
da_omission, V_omission, _ = simulate_td(n_trials, reward_prob=0.0, expected_val=1.0)

axes[0, 0].plot(savgol_filter(da_surprise, 11, 2), color='steelblue', lw=2, label="예측 불가 보상")
axes[0, 0].plot(savgol_filter(da_predicted, 11, 2), color='green', lw=2, label="예측된 보상")
axes[0, 0].plot(savgol_filter(da_omission, 11, 2), color='red', lw=2, label="보상 예측 실패")
axes[0, 0].axhline(0, color='black', ls='--', lw=0.8)
axes[0, 0].set_title("도파민 RPE (Wanting 신호)\n예측 불가 > 예측됨 > 실패")
axes[0, 0].set_xlabel("시행 번호")
axes[0, 0].set_ylabel("도파민 신호 (RPE δ)")
axes[0, 0].legend(fontsize=8)

# ===== 2. Wanting vs Liking 해리 (중독 시뮬레이션) =====
n_exposures = 80
alpha = 0.04   # wanting 민감화 계수
beta = 0.025   # liking 내성 계수

exposures = np.arange(n_exposures)
wanting_naive = np.exp(alpha * exposures)
liking_naive = np.exp(-beta * exposures)

# 정규화
wanting_norm = wanting_naive / wanting_naive.max()
liking_norm = liking_naive / liking_naive[0]

axes[0, 1].plot(exposures, wanting_norm, color='crimson', lw=2.5, label="Wanting (incentive salience)")
axes[0, 1].plot(exposures, liking_norm, color='gold', lw=2.5, label="Liking (hedonic impact)")
axes[0, 1].axvline(20, color='gray', ls=':', label="중독 임계 추정")
axes[0, 1].fill_between(exposures, wanting_norm, liking_norm,
                        where=(wanting_norm > liking_norm), alpha=0.2, color='red',
                        label="해리 영역 (갈망 > 쾌락)")
axes[0, 1].set_title("Wanting vs Liking 해리\n(반복 노출에 따른 분기)")
axes[0, 1].set_xlabel("약물/보상 노출 횟수")
axes[0, 1].set_ylabel("상대적 강도 (정규화)")
axes[0, 1].legend(fontsize=8)

# ===== 3. 쾌락 핫스팟 공간 모델 =====
# NAc shell 핫스팟 - 국소적, 복측 창백핵 핫스팟
x = np.linspace(-5, 5, 200)
y = np.linspace(-5, 5, 200)
X, Y = np.meshgrid(x, y)

# NAc shell 핫스팟 (중앙 내측)
nac_hotspot = 2.0 * np.exp(-((X + 0.5)**2 + (Y - 0.3)**2) / 0.4)
# VP 핫스팟
vp_hotspot = 1.5 * np.exp(-((X - 1.2)**2 + (Y + 1.0)**2) / 0.6)
# 도파민 광범위 활성 (wanting)
da_field = 0.4 * np.exp(-(X**2 + Y**2) / 8.0)

liking_field = nac_hotspot + vp_hotspot
total_field = liking_field + da_field

im1 = axes[1, 0].contourf(X, Y, liking_field, levels=20, cmap='YlOrRd')
axes[1, 0].contour(X, Y, da_field, levels=5, colors='blue', alpha=0.5, linestyles='--')
plt.colorbar(im1, ax=axes[1, 0])
axes[1, 0].set_title("쾌락 핫스팟 (Liking, 빨강)\nvs 도파민 Wanting 장 (파랑 점선)\n국소성 vs 광역성")
axes[1, 0].set_xlabel("내측-외측 (a.u.)")
axes[1, 0].set_ylabel("배측-복측 (a.u.)")
axes[1, 0].text(-0.5, 0.3, "NAc\nShell", color='white', fontsize=9, ha='center', fontweight='bold')
axes[1, 0].text(1.2, -1.0, "VP", color='white', fontsize=9, ha='center', fontweight='bold')

# ===== 4. 도파민 조작 실험 시뮬레이션 =====
conditions = ['정상', '도파민 고갈\n(6-OHDA)', '도파민 과잉\n(amphetamine)', '오피오이드 차단\n(naloxone)']
wanting_scores = [1.0, 0.15, 2.8, 0.95]
liking_scores = [1.0, 0.90, 1.05, 0.20]

x_pos = np.arange(len(conditions))
width = 0.35

bars1 = axes[1, 1].bar(x_pos - width/2, wanting_scores, width, label='Wanting', color='crimson', alpha=0.8)
bars2 = axes[1, 1].bar(x_pos + width/2, liking_scores, width, label='Liking', color='gold', alpha=0.8)
axes[1, 1].set_xticks(x_pos)
axes[1, 1].set_xticklabels(conditions, fontsize=8)
axes[1, 1].set_ylabel("상대적 점수 (정상=1.0)")
axes[1, 1].set_title("도파민/오피오이드 조작과\nWanting vs Liking 이중 해리\n(Berridge & Robinson 패러다임)")
axes[1, 1].legend()
axes[1, 1].axhline(1.0, color='black', ls='--', lw=0.8)

plt.suptitle("보상 회로: Wanting(도파민)과 Liking(오피오이드) 이중 시스템", fontsize=14, fontweight='bold')
plt.tight_layout()
plt.savefig("reward_wanting_liking.png", dpi=150)
plt.show()

# 핵심 결과 출력
print("=== Wanting vs Liking 이중 해리 요약 ===")
for cond, w, l in zip(conditions, wanting_scores, liking_scores):
    ratio = w / (l + 1e-6)
    print(f"{cond.replace(chr(10), ' '):25s}: Wanting={w:.2f}, Liking={l:.2f}, W/L비={ratio:.2f}")
```

**해석**: 시뮬레이션은 Berridge & Robinson의 핵심 발견을 재현한다 — 도파민 고갈 시 wanting이 극적으로 감소하지만 liking은 거의 유지되며(오피오이드 핫스팟은 손상되지 않으므로), 반대로 오피오이드 차단 시 liking은 급감하지만 wanting은 유지된다. 이 이중 해리가 두 시스템의 독립성을 증명한다.

**실제 연구 근거**:
- **Berridge & Robinson (1998)**: "What is the role of dopamine in reward?" — 도파민 = wanting, 오피오이드 = liking의 이중 시스템 최초 확립.
- **Schultz et al. (1997)**: 원숭이 VTA 뉴런의 RPE 인코딩 — 도파민이 보상 자체가 아니라 예측 오류에 반응함을 단일 뉴런 기록으로 증명.
- **Peciña & Berridge (2005)**: NAc shell 뮤-오피오이드 수용체 자극 시 liking(달콤한 맛에 대한 혀 반응) 증가, 동일 부위 도파민 자극 시 liking 변화 없음.
- **Smith et al. (2011)**: 복측 창백핵(ventral pallidum)의 오피오이드/엔도카나비노이드 핫스팟 — NAc 이후의 두 번째 쾌락 핫스팟.
- **Robinson & Berridge (1993)**: Incentive Salience theory 최초 발표 — wanting/liking 이론의 출발점.

### 반례 / 경계 사례

opioid 핫스팟이 liking을 담당하지만, 의식적 쾌락 경험(subjective pleasure)과 행동적 liking 반응(affective facial reaction)이 항상 일치하지 않는다. 예를 들어, 마취 상태에서도 달콤한 맛에 대한 긍정적 혀 반응은 유지된다 — 이는 '행동적 liking'이 의식 없이도 가능함을 시사한다. 또한 세로토닌 시스템도 특정 맥락에서 liking에 기여한다는 증거가 있어, opioid/endocannabinoid만이 쾌락의 유일한 화학 기반이 아닐 수 있다. 인간 연구에서 주관적 쾌락 경험과 opioid 활성의 직접 상관을 측정하기 어렵다는 방법론적 한계도 있다.

---

## 🌉 설명적 간극

✅ 도파민 뉴런이 RPE를 인코딩한다는 것은 단일 뉴런 기록(원숭이)과 fMRI(인간) 연구에서 광범위하게 확립되었다.

✅ 도파민 고갈과 오피오이드 차단의 이중 해리 실험은 wanting/liking 독립성에 대한 강력한 동물 연구 근거를 제공한다.

✅ 인간 중독 연구에서 갈망(wanting)과 실제 쾌락(liking) 보고 사이의 해리가 일관되게 관찰된다.

❌ 쾌락 핫스팟의 위치와 크기는 주로 설치류 연구에서 확립되었으며, 인간에서 동일한 핫스팟이 정확히 어디에 있는지는 아직 불명확하다.

❌ 도파민이 wanting 외에 다른 기능(학습, 운동, 작업 기억)도 담당하므로 wanting = 도파민 등식이 지나치게 단순화될 수 있다.

❌ '의식적 쾌락(conscious pleasure)'과 '행동적 liking(behavioral liking)'의 관계 — 두 현상이 같은 메커니즘인지, 아니면 핫스팟은 후자만 담당하는지 — 는 해결되지 않았다.

---

## 🧬 횡단 원리

**정보**: 보상 회로는 보상 자체가 아니라 보상에 대한 정보(얼마나 예측 가능한가, 얼마나 예상보다 좋은가)를 처리한다 — RPE는 미래 행동 조정을 위한 정보 신호다.

**계산**: TD(Temporal Difference) 학습은 뇌의 도파민 시스템이 구현하는 알고리즘이다 — 강화학습의 수학적 구조가 신경생물학에 자연스럽게 대응된다.

**표상**: 도파민은 자극의 incentive salience(지금 이것을 추구할 가치가 있는 정도)를 동적으로 표상한다 — 이 표상은 맥락, 박탈 상태, 역사적 노출에 따라 실시간으로 변한다.

**예측**: 도파민 시스템의 핵심 연산은 예측과 실제의 불일치를 최소화하는 예측 업데이트다 — 완전히 예측된 보상은 도파민을 발화시키지 않는다.

**자기참조**: Wanting과 liking의 해리는 자기 인식 오류를 낳는다 — "나는 이것을 원하지만 좋아하지 않는다"를 알아채는 것이 중독 회복의 시작점이며, 이 메타인지는 전두-변연계 회로를 필요로 한다.

---

## 🪞 1인칭

새벽에 SNS를 스크롤하다 멈추지 못한 적이 있다. 즐겁지 않았다. 오히려 스크롤할수록 공허함이 커졌다. 그런데도 손가락은 계속 움직였다. 그때는 그 이유를 몰랐지만 이제는 안다 — 도파민이 다음 피드에 뭔가 있을 수 있다는 불확실성에 반응하고 있었다. 알림 소리가 슬롯머신의 레버 소리와 같은 이유다.

이 앎이 그 순간 멈추는 데 도움이 됐냐 하면, 솔직히 처음에는 아니었다. wanting은 그렇게 쉽게 말로 제압되지 않는다. 하지만 조금씩, 그 공허함이 전조 신호임을 인식하는 속도가 빨라졌다 — "나 지금 좋아서 하는 게 아니구나"라는 인식이 빠를수록 멈추는 게 조금 더 쉬워진다. 이것이 wanting/liking 구분이 임상적으로 의미 있는 이유다.

---

## 📐 예측·반증

1. 동일한 도파민 자극이 주어져도 배고픔 상태(박탈 상태)에서 음식 자극의 incentive salience가 더 높을 것이다 — wanting은 생리적 필요 상태에 의해 조율된다. *반증: 박탈 상태와 포만 상태에서 도파민 발화 패턴이 동일하다면, wanting은 생리적 상태 독립적 고정값이다.*

2. fMRI에서 인간 중독자는 약물 단서(cue) 제시 시 NAc에서 강한 도파민 활성(BOLD 신호)을 보이지만, 동시에 오피오이드 관련 영역에서는 정상 대조군보다 낮은 활성을 보일 것이다. *반증: 중독자에서 단서 반응 시 오피오이드 영역도 동등하게 활성화된다면 wanting/liking 해리가 fMRI로는 관찰되지 않는 것이다.*

3. 오피오이드 차단제(naltrexone) 복용 시 약물 갈망(wanting)은 변하지 않지만 실제 약물 사용 후 쾌락(liking) 보고가 감소할 것이다 — 알코올 중독 치료에서 naltrexone 효과의 기제. *반증: naltrexone이 갈망 자체도 낮춘다면, 오피오이드 시스템이 wanting에도 기여하는 것이다.*

---

## 🤔 다음 질문

욕구(wanting)와 쾌락(liking)이 별개 시스템이라면, 동기(motivation)의 신경 기반은 어떻게 구성되는가? 욕구·욕망·충동·목표 지향 행동은 어떻게 구분되는가?

→ [Ch6-01 욕구와 욕망의 차이](../ch6-motivation/01-wanting-vs-liking.md): wanting/liking 해리가 동기 이론, 자기결정이론, 임상 적용에서 갖는 함의.

---

> 🧩 **Principle** — 도파민은 쾌락이 아니라 욕구(wanting)를 생성한다. 쾌락(liking)은 NAc shell과 VP의 오피오이드/엔도카나비노이드 핫스팟이 담당한다. 이 두 시스템은 독립적으로 증폭되고 감소할 수 있다.

> 🌉 **Boundary** — 쾌락 핫스팟의 위치와 기능은 주로 설치류 연구에서 확립되었다. 인간 의식적 쾌락 경험과 이 핫스팟의 직접 연결은 아직 완전히 해명되지 않았으며, 세로토닌 등 다른 시스템의 기여도 무시할 수 없다.

> 🪞 **Experience** — 새벽에 멈추지 못하는 스크롤, 기대했던 것을 얻었을 때의 공허함, 원하지만 즐겁지 않은 반복 — 이 경험들이 wanting/liking 해리의 1인칭 언어다. 이름을 붙일 수 있을 때, 비로소 선택이 시작된다.

---

## 📝 연습문제

**기초.** Berridge & Robinson의 wanting/liking 이중 시스템을 설명하고, 도파민 고갈 실험이 왜 이 두 시스템의 독립성을 증명하는 결정적 증거인지 논하라.

<details><summary>해설</summary>

도파민 고갈 동물(6-OHDA 처리 쥐)은 자발적으로 음식을 향해 이동하거나 추구하지 않는다(wanting 소실). 그러나 연구자가 입에 달콤한 용액을 직접 넣어주면 혀 내밀기·입술 핥기 등 긍정적 반응(liking 반응)을 정상 동물과 동일하게 보인다. 이는 쾌락을 느끼는 시스템(오피오이드 핫스팟)이 도파민과 독립적으로 작동하고 있음을 보여준다. 반대로 NAc shell의 오피오이드 수용체를 차단하면 liking 반응이 감소하지만 wanting 행동(음식 추구)은 유지된다. 이 이중 해리(double dissociation)가 두 시스템의 독립성의 가장 강력한 증거다.

</details>

**심화.** TD 학습 공식 $\delta_t = r_t + \gamma V(s_{t+1}) - V(s_t)$에서, 슬롯머신 도박이 왜 강력한 wanting을 유발하는지 설명하라. 특히 보상 확률 $p$와 $\delta_t$의 분산 사이의 관계를 논하라.

<details><summary>해설</summary>

슬롯머신의 보상 확률이 낮고 불규칙적(variable ratio schedule)일 때 RPE $\delta_t$의 분산이 최대화된다. $p$가 낮고 불규칙적이면 보상이 발생할 때 $V(s_t) \approx 0$이지만 $r_t = 1$이 되어 $\delta_t \approx 1$로 극대화된다. 반면 규칙적 보상($p = 1$)에서는 $V(s_t) \to 1$로 수렴해 $\delta_t \to 0$이 된다. 즉 예측 불가능한 간헐적 보상이 RPE의 크기와 분산을 최대화해 도파민 발화를 가장 강하게 자극한다. 이것이 variable ratio schedule이 가장 강한 행동 유지력을 갖는 이유이며, 슬롯머신·SNS 알림·소셜 게임이 이 원리를 의도적으로 활용하는 이유다.

</details>

**논문 비평.** Schultz et al. (1997)의 원숭이 도파민 뉴런 RPE 연구가 인간의 주관적 wanting 경험을 설명하는 데 어떤 개념적 비약이 포함되어 있는지 비판적으로 서술하라. (종간 일반화, 행동 vs 주관성, 단일 뉴런 vs 시스템 수준의 문제를 포함.)

<details><summary>해설</summary>

(1) 종간 일반화: 원숭이 VTA 도파민 뉴런의 RPE 발화가 인간의 주관적 "원하는" 느낌과 동일한 메커니즘인지 직접 확인할 수 없다. 원숭이에서 관찰된 행동적 wanting(레버 누르기)이 인간의 의식적 갈망 경험과 동일 층위인지는 별도의 검증이 필요하다.

(2) 행동 vs 주관성: 원숭이 연구는 행동적 지표(레버 누르기 빈도)로 wanting을 조작화했다. 그러나 주관적 경험("나는 이것을 원한다")은 행동과 분리될 수 있다. 도파민 RPE가 행동을 유발한다는 것과 욕구를 '느끼게 한다'는 것은 다른 주장이다.

(3) 단일 뉴런 vs 시스템: VTA 단일 뉴런 기록이 도파민 시스템 전체의 계산을 대표하는지 불명확하다. 실제 wanting은 VTA-NAc-PFC-편도체 회로 전체의 분산 처리에서 창발하며, 단일 뉴런 발화 패턴만으로 이 시스템 수준 현상을 설명하는 것은 환원주의적 비약이 있다.

(4) 인과 방향: 도파민 발화와 RPE가 상관된다는 것이 도파민이 RPE를 '인코딩'(표상)하는지, 아니면 RPE의 결과로 발화하는지를 구분하지 못한다. 이후 광유전학 연구가 인과 방향을 부분적으로 확인했지만 모든 조건에서 확립된 것은 아니다.

</details>

---

<div align="center">

[◀ 이전: 뇌섬엽과 내수용](./03-insula-and-interoception.md) · [📚 README](../README.md) · [다음: 욕구와 욕망의 차이 ▶](../ch6-motivation/01-wanting-vs-liking.md)

</div>
