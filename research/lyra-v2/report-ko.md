# LYRA v2 — M₄₀ 가치망과 1-step 정책

[연구 전체 흐름](../README.ko.md) · [재현 가이드](../reproduction/README.ko.md#lyra-v2--m₄₀-신경망-가치-모델) · [학습 기반 연구](../topics/learning.md#lyra-v2-같은-처방의-독립-가치-반복)

## 1. 결론

- LYRA v2는 **M₄₀ 가치망**(15.4M 파라미터, d 384, 8층, 헤드 8)과 LYRA v1과 같은 **1-step expectimax** 정책입니다. 정책은 모든 합법 효과 클래스를 정확한 전이로 펼쳐 비교하고, 동률이면 작은 효과 클래스를 우선하며, 실제 비복원 덱을 씁니다. 서비스에서는 FP32로 실행합니다.
- 새 시드 10K쌍의 봉인 평가에서 LYRA v1(π₂₀)보다 **+1.00점**(다중 보정 구간 [0.53, 1.46]) 높았습니다. 배포 정밀도(FP32)로 다른 새 시드 10K쌍을 다시 평가한 결과도 **+1.08점**(SE 0.19)으로 같았습니다.
- 대표 평균은 **약 1880점**입니다. 같은 FP32 평가에서 π₂₀은 1879.0점이었습니다. 두 값 모두 제어변량으로 운을 보정한 값이며, 원점수 표본 평균과 구분해야 합니다.
- 1-step 추론 비용은 π₂₀의 약 2.3배입니다.

## 2. 학습 경로

v1과 달리 V₂₀을 이어 학습하지 않았습니다. 더 큰 가치망을 **V₀부터 하나의 고정 처방으로 40회** 반복 학습했습니다. 이 처방은 규모 비교 연구(SCALE-VI)에서 5.5M·15.4M 모델에 똑같이 적용한 것입니다.

- **공통 자료:** LYRA v1 경로의 V₀ 학습 자료(교사 게임에서 부모 800,000개, 자식 8개, Hinge 1-step backup 정답)와 X2 Actor를 그대로 씁니다
- **V₀:** 새 384/8/8 가치망. batch 2048, lr 1e-3, 2 epoch, seed 1, FP16 혼합정밀도
- **V₁–V₄₀:** 직전 가치망의 1-step 정책으로 2,000게임 self-play(seed `mix(1800000000 + 1000000*k + i)`, k = 0…39). 부모 150,000개, 행동당 자식 4개, V₀ 정답 혼합 없음, 정답 backup만 X2 Actor 상위 2개 합법 행동 사용. 직전 가중치에서 lr 3e-4로 2 epoch

<!-- -->

- self-play와 정답 생성의 가치망 계산은 FP16(출력층 FP32)입니다. 결정 일치율은 FP32 대비 99.85%였습니다.
- 가치망 학습은 AdamW, wd 0.01, warmup·cosine, gradient clip 1.0이고, 매 단계 마지막 가중치를 씁니다.
- **Actor 가지치기는 정답 생성에만 적용합니다.** self-play와 서비스 정책은 모든 합법 행동을 평가합니다.
- 반복 수는 사전 규칙으로 정했습니다. V₂₀까지는 규모 비교의 사전 등록 범위였습니다. 이후 개발 평가가 최고 체크포인트보다 두 번 연속 1 SE 이상 낮으면 멈추고, 아니면 V₄₀까지 간다는 규칙으로 연장했습니다. 정지 조건에는 한 번도 걸리지 않았습니다.

## 3. 평가

**개발 평가** (개발 시드 3,600쌍, 제어변량 보정 평균. 같은 시드에서 π₂₀은 1878.6)

<table>
<thead>
<tr><th nowrap>반복</th><th nowrap align="right">V₈</th><th nowrap align="right">V₁₂</th><th nowrap align="right">V₁₆</th><th nowrap align="right">V₂₀</th><th nowrap align="right">V₂₄</th><th nowrap align="right">V₂₈</th><th nowrap align="right">V₃₂</th><th nowrap align="right">V₃₆</th><th nowrap align="right">V₄₀</th></tr>
</thead>
<tbody>
<tr><td nowrap>M</td><td nowrap align="right">1879.1</td><td nowrap align="right">1879.2</td><td nowrap align="right">1878.9</td><td nowrap align="right">1879.8</td><td nowrap align="right">1879.7</td><td nowrap align="right">1879.8</td><td nowrap align="right">1879.8</td><td nowrap align="right">1879.9</td><td nowrap align="right">1880.3</td></tr>
</tbody>
</table>

**봉인 평가** (새 시드 10K쌍, 2개 비교의 다중 보정 구간, 평가 대상 망을 운 측정기로 쓰는 추정기)

<table>
<thead>
<tr><th nowrap>비교</th><th nowrap align="right">보정 대응 차이</th><th nowrap>동시 CI</th></tr>
</thead>
<tbody>
<tr><td nowrap>M₄₀ − π₂₀</td><td nowrap align="right"><b>+1.00점</b></td><td nowrap>[0.53, 1.46]</td></tr>
<tr><td nowrap>M₄₀ − M₂₀</td><td nowrap align="right">+0.35점</td><td nowrap>[−0.04, 0.74]</td></tr>
</tbody>
</table>

**배포 정밀도 확인** (FP32, 다른 새 시드 10K쌍, 양쪽 모두 FP32): M₄₀ − π₂₀ = **+1.08점**(SE 0.19)입니다.

- 개발 시드에서 잰 π₂₀ 대비 차이는 봉인 평가보다 0.5–0.7점 높았습니다. 비슷한 체크포인트들이 같은 개발 게임의 운을 함께 받기 때문으로 봅니다. π₂₀ 대비 수준은 봉인 평가로 읽습니다.
- 반복 연장(V₂₀ → V₄₀)이 M₂₀보다 낫다는 것은 확인되지 않았습니다.

## 4. 예상 최종 점수 예측기

화면의 예상 최종 점수는 가치망과 별도로 학습한 예측기로 계산합니다. 처방은 LYRA v1 예측기와 같습니다. 특징 50개, 남은 주사위별 보정표, 트리 300개를 쓰고, 입력 Q는 M₄₀ FP32 1-step 최선 행동의 값입니다.

- **라벨:** M₄₀ 자신을 운 측정기로 쓴 제어변량 라벨입니다. 각 결정 이후의 운 $`\delta_k = V(S_{k+1}) - Q(S_k, a_k)`$를 최종 점수에서 뺍니다. 데이터는 FP32 확인 평가 10,000판(결정 166.8만 개)이고, 게임 단위로 학습 8 : 검증 1 : 시험 1로 나눴습니다.
- **초기 상태:** v1과 같은 방식으로, 시작 상태 예측을 학습·검증 9,000판의 시작 상태 라벨 평균(1879.85 ± 0.14)에 맞췄습니다. 시험 1,000판의 라벨 평균은 1879.83 ± 0.42였습니다.
- **정확도:** 시험 게임에서 남은 주사위 100…1마다 상태를 하나씩 골라 상태마다 128회 이어 플레이한 평균을 참값으로 썼습니다.

<table>
<thead>
<tr><th nowrap>지표</th><th nowrap align="right">값</th></tr>
</thead>
<tbody>
<tr><td nowrap>기준 상태 100개 MAE</td><td nowrap align="right"><b>1.09점</b>, 95% [0.93, 1.25]</td></tr>
<tr><td nowrap>RMSE / 참값 잡음 보정 RMSE</td><td nowrap align="right">1.36 / 1.02</td></tr>
<tr><td nowrap>편향</td><td nowrap align="right">−0.18</td></tr>
</tbody>
</table>

참값 자체의 SE가 RMS 0.91점이라 MAE의 상당 부분은 참값의 잡음입니다. v1 예측기의 MAE 3.02점과는 정책과 라벨 방식이 달라 직접 비교하지 않습니다. [출처 L6](../topics/sources.md#lyra-연구와-후속-방향)

## 5. 한계

- **학습 실행:** "M₄₀이 π₂₀보다 높다"는 이 모델에 대한 결론입니다. 15.4M이 5.5M보다 높다는 결과는 학습 시드를 바꿔도 재현됐습니다. 61M은 8회 반복 시점에는 15.4M과 구분되지 않았고, 20회 반복 시점에는 15.4M의 20회 반복보다 +0.85점 높았지만, 40회 반복까지 이은 61M은 M₄₀과 구분되지 않았습니다(+0.25점, CI [−0.11, 0.62], 학습 실행 1회). [학습 기반 연구](../topics/learning.md#lyra-v2-같은-처방의-독립-가치-반복)
- **이득의 크기:** 평균 기준 +1점 수준이고, 판당 점수의 표준편차는 약 200점입니다. 최고 기록을 좌우하는 상위 분위수(상위 1%, 0.1%)는 평가 잡음 범위에서 π₂₀과 같았습니다.
- **반복 횟수:** 같은 처방으로 반복 수만 늘려서는 거의 더 오르지 않았습니다. 40회 이후 20회를 더 이은 M₆₀은 M₄₀보다 +0.21점, CI \[−0.02, 0.43](새 시드 1만 쌍)이었고, 개선 폭에 비해 모델 교체 비용이 커 배포를 보류했습니다.

## 6. 자료

- 원본 체크포인트 SHA-256: `a1423ac38c60ee5a59d48b212880e402ede9f048d5920e26217395049d902f00`
- 출처는 외부 보관 연구 `deck_actor_20261011`의 `runs/svi_M/v40/model.pt`, `SCALE_VI_PLAN.md`, `results/svi/`, `results/score_m40/`입니다. [출처 L4–L6](../topics/sources.md#lyra-연구와-후속-방향)
- 학습과 변환 명령은 [재현 가이드](../reproduction/README.ko.md#lyra-v2--m₄₀-신경망-가치-모델)에 있습니다.
