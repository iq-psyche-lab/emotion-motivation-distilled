# 🧠 기본 감정의 신경 증거 실패: 편도체는 공포가 아니다

*"편도체 = 공포, 섬엽 = 혐오"라는 locationist 지도는 직관적으로 매력적이다 — 그러나 2012년 Lindquist 등의 대규모 메타분석은 이 지도가 신경영상 데이터를 심각하게 왜곡한다는 것을 보여줬다.*

## 🎯 핵심 질문

각 기본 감정 범주는 전용 뇌 영역을 갖는가? 즉, "편도체를 보면 공포를 알 수 있고, 섬엽을 보면 혐오를 알 수 있는가?"

**핵심 답변: 아니다. Lindquist et al.(2012, *Behavioral and Brain Sciences*)의 메타분석은 어떤 뇌 영역도 하나의 감정 범주에 전용되지 않으며, 어떤 감정 범주도 단일 뇌 영역에 의존하지 않음을 보여줬다 — 이는 기본 감정의 locationist 가설의 실패이며, Barrett의 분산 표상 예측과 일치한다.**

이 결과는 감정의 신경과학적 이해를 초기화하는 것이 아니라, 올바른 분석 단위를 다시 설정하도록 요구한다.

## 🌍 어디서 마주치나

- **임상 신경과학 교과서**: "편도체 손상 → 공포 소멸"이라는 단순화된 설명이 여전히 통용되지만, 이는 Urbach-Wiethe 증후군 사례에 의해 복잡해진다.
- **감정 AI/뉴로마케팅**: fMRI로 소비자의 감정 상태를 "읽는다"는 주장이 상업적으로 유통되지만, 이 주장의 신경과학적 전제가 흔들린다.
- **정신의학 진단 논쟁**: 불안 장애가 "편도체 과활성화"로 요약될 때, 편도체의 다기능성이 진단 특이성에 의문을 제기한다.
- **교육적 미신**: "우뇌 감정·좌뇌 논리"나 "변연계 = 감정 뇌"라는 단순화가 대중 심리학에서 반복 재생산된다.

→ 이 결과가 지지하는 이론 틀은 [`03-barrett-constructed.md`](./03-barrett-constructed.md) 참조.
→ 두 이론이 이 결과를 어떻게 해석하는지는 [`05-state-of-debate.md`](./05-state-of-debate.md) 참조.

## 🔍 직관의 함정

1. **"편도체가 공포에 반응하면 편도체 = 공포다"**: 편도체가 공포 자극에 반응한다는 것과 편도체가 공포에 *전용*됐다는 것은 다르다. 온도 조절 장치(thermostat)가 추울 때 작동한다고 해서 온도 조절 장치가 "추위 기관"이 아닌 것과 같다. 편도체는 공포 외에 보상, 새로움, 사회적 현저성, 주의 포착에도 반응한다.

2. **"단일 연구에서 편도체-공포 대응이 발견됐으면 충분하다"**: 단일 연구의 양성 결과는 출판 편향(publication bias)에 취약하다 — "편도체가 공포에 반응했다"는 논문은 출판되고, "편도체가 반응하지 않았다"는 논문은 서랍에 남는다. 메타분석이 필요한 이유다.

3. **"편도체 손상 환자 SM은 공포가 없다, 따라서 편도체 = 공포다"**: SM(Urbach-Wiethe 증후군, 양측 편도체 석회화)는 공포 얼굴 인식 손상을 보이지만, 흡입 CO₂에 의한 공황 반응은 보존됐다(Feinstein et al. 2013). 공포의 일부 측면은 편도체 없이도 가능하다 — 따라서 편도체는 공포의 *필요* 기관이 아니다.

## ⚙️ 알고리즘 분석

**분석 1 (Locationist 가설의 형식화)**

기본 감정의 locationist 가설은 감정 범주 $E_k$와 뇌 영역 집합 $R_k$ 사이의 전용(dedicated) 대응을 주장한다:

$$
\forall k \ne l: R_k \cap R_l = \emptyset \quad (\text{영역 독립성})
$$

$$
P(\text{activation} \mid E_k) \gg P(\text{activation} \mid E_l \ne E_k) \quad (\text{선택성})
$$

Lindquist et al.(2012)는 이 두 조건이 동시에 만족되지 않음을 보였다. $\square$

**분석 2 (메타분석의 통계적 구조)**

Lindquist et al.(2012)는 neuroimaging의 ALE(Activation Likelihood Estimation) 메타분석을 사용했다. $N$개 연구에서 감정 $E_k$와 관련된 활성화 좌표들을 수집하여, 공간적 수렴(spatial convergence)을 추정한다:

$$
\text{ALE}_{E_k}(x) = 1 - \prod_{i=1}^{N} \left(1 - P(\text{activation at } x \mid \text{study}_i, E_k)\right)
$$

만약 locationist 가설이 맞다면, $\text{ALE}_{E_k}$의 피크는 영역 $R_k$에 집중돼야 한다. 메타분석 결과: 피크가 여러 영역에 분산되고, 서로 다른 감정의 ALE 맵 간 중첩이 크다. $\square$

**분석 3 (역추론 문제)**

뇌 영상에서 감정을 역추론(reverse inference)하는 구조를 베이즈로 표현하면:

$$
P(E_k \mid \text{amygdala activation}) = \frac{P(\text{amygdala} \mid E_k) \cdot P(E_k)}{P(\text{amygdala})}
$$

문제: $P(\text{amygdala} \mid E_k)$가 높더라도, 분모 $P(\text{amygdala})$가 크면(편도체가 많은 과정에 관여하면) 역추론의 정밀도가 낮다. Poldrack(2006)은 이 역추론 오류가 신경영상 연구에서 만연함을 경고했다. $\square$

**분석 4 (분산 표상 예측: 기능적 연결망 모델)**

Barrett의 이론에서 감정은 뇌 전역에 분산된 기능적 연결망(functional network)의 일시적 패턴으로 구현된다:

$$
\text{감정} = \phi\left(\sum_{r \in \mathcal{N}} w_r \cdot a_r(t)\right)
$$

여기서 $\mathcal{N}$은 다중 영역의 연결망, $a_r(t)$는 영역 $r$의 시간 $t$에서의 활성화, $w_r$는 가중치다. 동일 영역이 다른 감정에서 다른 $w_r$ 패턴으로 참여할 수 있으며, 이것이 분산성(degeneracy)이다. $\square$

## 🧪 실험 증거

### 실험 1: Locationist vs. Constructionist 분류 정확도 비교 시뮬레이션

```python
import numpy as np
import matplotlib.pyplot as plt
# 순수 numpy 구현: LDA 분류기 + 수동 stratified k-fold (외부 의존성 없음)

rng = np.random.default_rng(2024)

# Constructionist 공유 활성화 패턴 (시각화에서도 참조하므로 모듈 스코프에 정의)
shared_activation = np.array([0.8, 0.6, 0.7, 0.5, 0.3, 0.6])

emotions = ["공포", "분노", "기쁨", "슬픔", "혐오", "놀람"]
n_per_emotion = 80
n_emotions = len(emotions)

# ===== Locationist 가설 시뮬레이션 =====
# 각 감정이 전용 영역에서만 활성화된다면 분류가 쉬워야 함
# 뇌 영역: 편도체, 전방섬엽, 전대상피질, VMPFC, 해마, 전두엽
regions = ["편도체", "전방섬엽", "전대상피질", "VMPFC", "해마", "전두엽"]
n_regions = len(regions)

def simulate_locationist(noise_level=0.3):
    """각 감정이 전용 영역에서 강하게 활성화 (locationist 예측)"""
    X = np.zeros((n_per_emotion * n_emotions, n_regions))
    y = []
    for i, emotion in enumerate(emotions):
        base = np.zeros(n_regions)
        base[i % n_regions] = 1.5  # 전용 영역 강한 활성화
        noise = rng.normal(0, noise_level, (n_per_emotion, n_regions))
        X[i*n_per_emotion:(i+1)*n_per_emotion] = base + noise
        y.extend([i] * n_per_emotion)
    return X, np.array(y)

def simulate_constructionist(noise_level=0.5):
    """각 감정이 여러 영역에 분산 활성화, 영역 간 중첩 큼 (constructionist 예측)"""
    # Lindquist et al. 2012의 중첩 패턴을 반영
    shared_activation = np.array([0.8, 0.6, 0.7, 0.5, 0.3, 0.6])  # 모든 감정 공유
    emotion_bias = {  # 감정별 미세한 편향 (전용성 낮음)
        0: [0.3, 0.1, 0.1, 0.0, 0.0, 0.1],   # 공포: 편도체 약간 더 강함
        1: [0.2, 0.0, 0.3, 0.0, 0.0, 0.2],   # 분노
        2: [0.0, 0.0, 0.1, 0.4, 0.0, 0.1],   # 기쁨
        3: [0.1, 0.1, 0.2, 0.1, 0.3, 0.0],   # 슬픔
        4: [0.0, 0.4, 0.1, 0.0, 0.0, 0.1],   # 혐오: 섬엽 약간 더 강함
        5: [0.2, 0.1, 0.1, 0.0, 0.1, 0.1],   # 놀람
    }
    X = np.zeros((n_per_emotion * n_emotions, n_regions))
    y = []
    for i in range(n_emotions):
        base = shared_activation + np.array(emotion_bias[i])
        noise = rng.normal(0, noise_level, (n_per_emotion, n_regions))
        X[i*n_per_emotion:(i+1)*n_per_emotion] = base + noise
        y.extend([i] * n_per_emotion)
    return X, np.array(y)

# ===== 순수 numpy LDA + 수동 stratified 5-fold 교차검증 =====
def _standardize(tr, te):
    mu, sd = tr.mean(0), tr.std(0) + 1e-9
    return (tr - mu) / sd, (te - mu) / sd

def _lda_fit_predict(Xtr, ytr, Xte):
    classes = np.unique(ytr)
    p = Xtr.shape[1]
    means, Sw = {}, np.zeros((p, p))
    for c in classes:
        Xc = Xtr[ytr == c]
        mc = Xc.mean(0); means[c] = mc
        Sw += (Xc - mc).T @ (Xc - mc)
    Sw = Sw / (len(ytr) - len(classes)) + np.eye(p) * 1e-6  # 풀링된 공분산
    Swinv = np.linalg.pinv(Sw)
    priors = {c: np.mean(ytr == c) for c in classes}
    preds = []
    for x in Xte:                       # 선형 판별 점수 최대 클래스
        best, bc = -np.inf, classes[0]
        for c in classes:
            mc = means[c]
            s = x @ Swinv @ mc - 0.5 * mc @ Swinv @ mc + np.log(priors[c])
            if s > best: best, bc = s, c
        preds.append(bc)
    return np.array(preds)

def _stratified_folds(y, k=5, seed=42):
    r = np.random.default_rng(seed)
    folds = [[] for _ in range(k)]
    for c in np.unique(y):
        idx = np.where(y == c)[0]; r.shuffle(idx)
        for j, i in enumerate(idx): folds[j % k].append(i)
    return [np.array(f) for f in folds]

def cv_accuracy(X, y, k=5, chance=False):
    folds = _stratified_folds(y, k)
    scores = []
    for j in range(k):
        te = folds[j]
        tr = np.concatenate([folds[m] for m in range(k) if m != j])
        if chance:                      # 최빈 클래스 예측 (우연 기준선)
            vals, counts = np.unique(y[tr], return_counts=True)
            pred = np.full(len(te), vals[np.argmax(counts)])
        else:
            Xtr, Xte = _standardize(X[tr], X[te])
            pred = _lda_fit_predict(Xtr, y[tr], Xte)
        scores.append(np.mean(pred == y[te]))
    return np.array(scores)

X_loc, y_loc = simulate_locationist()
X_con, y_con = simulate_constructionist()

scores_loc = cv_accuracy(X_loc, y_loc)
scores_con = cv_accuracy(X_con, y_con)
scores_chance = cv_accuracy(X_con, y_con, chance=True)

# 시각화
fig, axes = plt.subplots(1, 3, figsize=(16, 5))
fig.suptitle("Locationist vs. Constructionist 신경 데이터 시뮬레이션\n"
             "(Lindquist et al. 2012 패턴 반영)", fontsize=12, fontweight="bold")

# 1. 분류 정확도 비교
ax1 = axes[0]
groups = ["Locationist\n(전용 영역 가정)", "Constructionist\n(분산 표상 가정)", "우연 수준"]
means = [scores_loc.mean(), scores_con.mean(), scores_chance.mean()]
stds = [scores_loc.std(), scores_con.std(), scores_chance.std()]
colors_bar = ["steelblue", "coral", "gray"]
bars = ax1.bar(groups, means, yerr=stds, capsize=6,
               color=colors_bar, edgecolor="black", alpha=0.85)
ax1.axhline(1/n_emotions, color="red", linestyle="--", alpha=0.6,
            label=f"우연 수준 ({1/n_emotions:.2f})")
ax1.set_ylabel("5-fold CV 분류 정확도")
ax1.set_title("감정 분류 정확도\n(뇌 영역 활성화 패턴 기반)")
ax1.set_ylim(0, 1)
for bar, mean in zip(bars, means):
    ax1.text(bar.get_x() + bar.get_width()/2, mean + 0.03,
             f"{mean:.3f}", ha="center", fontsize=10)
ax1.legend()

# 2. Constructionist 활성화 패턴: 영역 간 중첩 시각화
ax2 = axes[1]
overlap_matrix = np.zeros((n_emotions, n_regions))
for i in range(n_emotions):
    X_e = X_con[i*n_per_emotion:(i+1)*n_per_emotion]
    overlap_matrix[i] = X_e.mean(axis=0)

im = ax2.imshow(overlap_matrix, cmap="RdYlBu_r", aspect="auto")
ax2.set_xticks(range(n_regions))
ax2.set_xticklabels(regions, rotation=30, ha="right", fontsize=8)
ax2.set_yticks(range(n_emotions))
ax2.set_yticklabels(emotions, fontsize=9)
ax2.set_title("Constructionist 모델의 뇌 영역 활성화\n(중첩이 크고 전용성이 낮음)")
plt.colorbar(im, ax=ax2, label="평균 활성화")

# 3. 편도체 활성화의 다기능성 (공포 외 감정에서도 활성화)
ax3 = axes[2]
amygdala_idx = 0
amygdala_by_emotion = []
for i in range(n_emotions):
    X_e = X_con[i*n_per_emotion:(i+1)*n_per_emotion, amygdala_idx]
    amygdala_by_emotion.append(X_e)

bp = ax3.boxplot(amygdala_by_emotion, labels=emotions, patch_artist=True,
                 medianprops={"color": "black", "linewidth": 2})
colors_box = ["purple", "red", "gold", "steelblue", "green", "orange"]
for patch, color in zip(bp["boxes"], colors_box):
    patch.set_facecolor(color)
    patch.set_alpha(0.7)
ax3.set_title("편도체 활성화 수준 (감정 범주별)\n모든 감정에서 활성화 → 전용성 없음")
ax3.set_ylabel("편도체 활성화 강도")
ax3.axhline(shared_activation[0], color="red", linestyle="--",
            alpha=0.5, label="공유 기저 수준")
ax3.legend()

plt.tight_layout()
plt.savefig("neural_failure_basic_emotions.png", dpi=150, bbox_inches="tight")
plt.show()

print("=== 분류 정확도 요약 ===")
print(f"Locationist:      {scores_loc.mean():.3f} ± {scores_loc.std():.3f}")
print(f"Constructionist:  {scores_con.mean():.3f} ± {scores_con.std():.3f}")
print(f"우연 수준:         {scores_chance.mean():.3f} ± {scores_chance.std():.3f}")
print(f"\n핵심: Constructionist 데이터에서도 우연보다 높은 분류 가능 —")
print(f"완전한 무정형이 아닌 '약한 경향'이 존재함을 보여줌")
```

이 시뮬레이션은 Lindquist et al.(2012, *BBS*) 및 Wager et al.(2015)의 패턴-정보 접근법(pattern-information approach) 연구를 참고해 구성했다.

### 반례 / 경계 사례

- **SM 사례의 재해석**: Urbach-Wiethe 증후군으로 편도체가 손상된 환자 SM은 공포 표정 인식에 결함을 보이지만, CO₂ 흡입으로 유발된 공황 경험은 정상이다(Feinstein et al. 2013). 이는 편도체가 공포의 *전부*가 아니며, 내수용 감각 경로가 편도체 없이도 공포를 매개할 수 있음을 보여준다.

- **패턴 기반 분류의 부분적 성공**: Wager et al.(2015, *PLOS Biology*)은 fMRI 데이터에서 뇌 전체 패턴(multivariate pattern)으로 감정 범주를 분류할 수 있음을 보였다 — 단일 영역이 아닌 분산 패턴이 감정 정보를 담는다. 이는 locationist의 실패이되, 신경 표상이 완전히 무정형이 아님을 시사한다.

- **편도체의 일관된 공포 응답**: 개별 뉴런 기록(single-unit recording) 연구에서 편도체 뉴런이 위협 자극에 선택적으로 반응하는 사례들이 있다. 편도체의 *일부* 기능은 위협 관련 처리에 편향돼 있다 — locationist의 완전한 실패보다 "약한 버전"을 지지한다.

## 🌉 설명적 간극

✅ 도달: 감정 범주와 뇌 영역의 1:1 대응이 존재하지 않음 — "편도체 = 공포" 지도의 실패.
✅ 도달: 편도체 손상 후에도 공포 경험이 잔존하는 이유 — 다중 경로의 존재.
✅ 도달: 뇌 영상으로 역추론(reverse inference)의 정밀도가 왜 낮은지.
✅ 도달: 출판 편향이 locationist 지지처럼 보이는 신경영상 문헌을 어떻게 만들었는지.

❌ 도달 못 함: 감정 처리에서 편도체가 *어떤* 기능을 하는지에 대한 대안적 설명의 세부.
❌ 도달 못 함: 분산 표상이 어떻게 특정 감정 경험의 현상적 질(phenomenal quality)을 산출하는지.
❌ 도달 못 함: 왜 편도체 손상 환자들이 *일부* 공포 관련 기능에서 일관된 결함을 보이는지의 완전한 설명.
❌ 도달 못 함: 뇌 전체 패턴이 감정 분류에 *부분적으로* 성공한다는 사실과 완전한 constructionist 모델의 조화.

## 🧬 횡단 원리

**정보**: 감정 정보는 단일 영역이 아닌 분산 표상에 인코딩된다. 정보 이론의 관점에서, 단일 영역보다 분산 패턴이 더 많은 정보 용량(capacity)과 내결함성(fault-tolerance)을 가진다.

**계산**: 편도체가 "공포 계산기"가 아니라면, 그것은 무엇을 계산하는가? 현재 최선의 답은 "현저성 감지(salience detection)" 또는 "예측 오류 신호(prediction error signal)" — 둘 다 특정 감정 범주에 전용되지 않는 일반 기능이다.

**표상**: 감정의 분산 신경 표상은 다퇴적성(degeneracy)을 함의한다 — 동일한 감정이 다른 신경 패턴으로 실현될 수 있고, 동일 신경 패턴이 다른 감정과 연관될 수 있다. 이것은 뇌의 가소성과 일치한다.

**예측처리**: 편도체를 예측처리 틀로 보면: 위협 예측(threat prediction)을 위한 일반 기제이며, "공포"라는 감정 범주는 그 예측이 맥락·개념과 결합될 때 구성된다. 이 해석은 locationist와 constructionist를 부분적으로 통합한다.

**자기참조**: "나는 지금 공포를 느낀다"는 자기귀속이 편도체 활성화와 1:1 대응하지 않는다는 신경 증거는, 자기보고(self-report)와 신경 측정 간의 설명적 간극을 심화시킨다. 어느 쪽이 "진짜" 감정인가라는 물음 자체가 재검토를 요구한다.

## 🪞 1인칭

신경과학 수업에서 처음 "편도체 = 공포" 도식을 배웠을 때, 그 단순함이 너무나 만족스러웠다. 뇌를 기능별 구역으로 나눠 지도를 그린다는 것 — 그것은 복잡한 내면을 해부학적 지형으로 번역하는 작업처럼 느껴졌다. 그러나 메타분석 결과를 공부하면서, 그 만족감 자체가 인지적 단순화의 산물임을 알게 됐다. 뇌는 기능별로 깔끔하게 구획된 구조가 아니다 — 그것은 재사용 가능한 회로들이 맥락에 따라 다르게 결합되는 동적 시스템이다.

동시에, "편도체 = 공포"가 왜 그렇게 오래 지속됐는지도 이해할 수 있다. 편도체 손상 동물이 위협 반응을 잃는다는 동물 연구(LeDoux 1996)는 인상적인 증거다. 문제는 설치류 공포 반응의 신경 기제를 인간의 공포 *경험*으로 직접 외삽했다는 것이다. 공포 *반응*과 공포 *경험*은 다른 물음이며, 신경 기제의 종간 일반화는 생각보다 훨씬 까다롭다.

## 📐 예측·반증

1. **예측**: 편도체가 손상된 환자는 공포 관련 모든 과제에서 동일한 방향의 결함을 보인다.
   *반증*: 일부 공포 과제(CO₂ 공황)에서 정상 반응을 보이고 다른 과제(공포 표정 인식)에서만 결함을 보이는 해리 패턴이 발견된다 — 이미 Feinstein et al.(2013)에서 확인됨.

2. **예측**: 동일 뇌 영역이 서로 다른 감정 범주에서 유의미하게 높은 빈도로 활성화된다.
   *반증*: 대규모 ALE 메타분석에서 각 감정 범주의 피크 활성화 좌표가 겹치지 않는 고유 영역에 집중된다 — 이미 Lindquist et al.(2012)에서 지지되지 않음.

3. **예측**: 뇌 전체 다변량 패턴(multivariate pattern)이 단일 영역보다 감정 범주 분류 정확도가 유의미하게 높다.
   *반증*: 단일 영역(편도체) 활성화만으로 다변량 분류와 동일한 정확도로 감정 범주를 분류할 수 있다.

4. **예측**: 편도체 활성화는 공포 자극 외에도 보상, 새로움, 사회적 현저성 자극에서 유의미하게 나타난다.
   *반증*: 메타분석에서 편도체 활성화가 오직 부정 정서 자극에서만 신뢰롭게 나타나고, 보상 자극에서는 유의미하지 않다.

## 🤔 다음 질문

신경 증거의 실패가 기본 감정 이론 전체의 실패를 의미하는가? 아니면 신경 구현 방식에 대한 주장만 실패했고, 행동·표정 수준의 주장은 여전히 유효한가? 두 이론이 각각 어떤 현상 수준에서 지지를 받는지, 그리고 통합의 가능성이 있는지를 살펴야 한다.

→ [`05-state-of-debate.md`](./05-state-of-debate.md) — 「두 이론의 현황」

---

> 🧩 **Principle** — 기본 감정의 locationist 가설 — "편도체 = 공포, 섬엽 = 혐오" — 은 Lindquist et al.(2012)의 대규모 fMRI 메타분석에서 지지받지 못했다. 어떤 뇌 영역도 단일 감정 범주에 전용되지 않으며, 어떤 감정 범주도 단일 뇌 영역에 의존하지 않는다.

> 🌉 **Boundary** — 이 결과는 locationist의 실패를 보여주지만, 편도체가 위협 관련 처리에 *편향*돼 있다는 약한 주장이나, 분산 뇌 패턴이 감정을 부분적으로 분류할 수 있다는 사실까지 부정하지는 않는다. 완전한 locationist도, 완전한 무정형도 아닌 중간 지점이 현재의 데이터 위치다.

> 🪞 **Experience** — "뇌 지도로 감정을 읽는다"는 매력적인 약속은 신경영상 데이터의 실제 해상도를 과장한다. 편도체가 반짝인다고 해서 당신이 공포를 느끼고 있다고 확정할 수 없다 — 역추론의 한계는 경험의 신경 번역이 우리가 원하는 것보다 훨씬 복잡하다는 것이다.

## 📝 연습문제

**기초.** ALE(Activation Likelihood Estimation) 메타분석이 단순 표결(vote counting) 방법보다 나은 이유를 두 가지 설명하라.

<details><summary>해설</summary>

(1) 표결 방법은 "몇 개 연구가 이 영역을 보고했는가"만 센다. 이는 표본 크기를 무시하고, n=10 연구와 n=200 연구에 동일한 가중치를 부여한다. ALE는 각 연구의 표본 크기와 통계적 확실성을 반영해 공간적 수렴 확률을 추정한다. (2) 표결 방법은 출판 편향(publication bias)에 더 취약하다 — 유의미한 결과만 출판되므로, 많이 보고된 영역이 실제로 신뢰롭게 관련된 것인지 판별하기 어렵다. ALE는 GingerALE 소프트웨어를 사용해 좌표의 공간적 수렴을 순열 검정(permutation test)으로 평가해 우연 수렴과 구별한다.

</details>

**심화.** Poldrack(2006)의 "역추론(reverse inference)" 문제를 설명하고, 감정 AI 기업이 "fMRI로 소비자의 감정을 읽는다"는 주장에 이 문제가 어떻게 적용되는지 논하라.

<details><summary>해설</summary>

역추론 문제: 전방 추론(forward inference)은 "이 과제(공포 유발)를 하면 편도체가 활성화된다"이다. 역추론은 반대 방향: "편도체가 활성화됐으니 이 사람은 공포를 느끼고 있다"이다. 이 역추론의 타당성은 P(편도체 | 공포) 외에 P(편도체 | 공포 아님)의 크기에 달려 있다. 편도체가 보상, 새로움, 사회적 현저성에서도 활성화된다면, P(편도체 | 공포 아님)이 높고 역추론의 특이도가 낮다. 감정 AI 적용: 기업이 "편도체 활성화 = 광고에 대한 공포/흥분 반응"이라고 해석한다면, 편도체의 다기능성을 무시하는 것이다. 이는 오진(false positive)을 낳을 수 있으며, 마케팅 결정을 잘못 이끌 수 있다. 현재 윤리적·과학적 이유로 이런 서비스의 신뢰성이 비판받는다(Stark & Hoey 2021).

</details>

**논문 비평.** Lindquist et al.(2012, *Behavioral and Brain Sciences*)의 메타분석 결과를 요약하고, commentaries에서 제기된 가장 강한 비판을 두 가지 선택해 평가하라. 저자들의 응답이 충분한가?

<details><summary>해설</summary>

주요 결과: 공포, 분노, 혐오, 슬픔, 기쁨 각각에 대한 ALE 분석 결과, 어떤 단일 영역도 특정 감정에만 전용되지 않았다. 편도체는 공포 외에도 분노·혐오에서 활성화됐고, 전방섬엽은 혐오 외에도 다른 감정에서 활성화됐다. Commentaries의 강한 비판 (1) Posner et al.(2012): ALE의 분석 단위가 뇌 영역 전체이므로, 영역 내 특정 하위 구조(예: 편도체 기저측핵 vs. 중심핵)의 선택성을 놓친다. 응답: 저자들은 이 비판을 인정하지만, fMRI 해상도 한계로 하위 구조 분석이 현재 불가능함을 지적한다. 평가: 비판이 타당하나, 현재 데이터로 해소 불가 — 해상도 향상 후 재검토 필요. (2) Vytal & Hamann(2010): 다른 메타분석은 감정별 선택적 영역을 발견했다는 반론. 응답: 방법론 차이(ALE vs. 표결)가 결과 차이를 설명하며, 자신들의 방법이 통계적으로 더 엄격하다고 주장. 평가: 방법론 논쟁이 해소되지 않았다 — 각 방법의 가정과 한계를 더 엄밀히 비교하는 후속 연구가 필요하다.

</details>

---

<div align="center">

[◀ 이전: Barrett의 구성된 감정](./03-barrett-constructed.md) · [📚 README](../README.md) · [다음: 두 이론의 현황 ▶](./05-state-of-debate.md)

</div>
