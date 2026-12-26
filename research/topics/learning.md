# 학습 기반 연구

[연구 전체 흐름](../README.ko.md) · [Research overview](../README.md) · [재현 가이드](../reproduction/README.ko.md) · [계열별 한계와 남은 문제](limits.md)

학습으로 행동을 고르는 모델의 연구 경로와 성과를 정리합니다. 학습으로 점수를 더 올리지 못한 시도와 그 근거는 [계열별 한계와 남은 문제](limits.md#lyra)에서 다룹니다.

## 초기 학습 정책 연구

초기에는 작은 행동 가치망으로 유망한 후보를 찾고 시뮬레이션 예산을 나눴습니다. 오프라인 지표가 좋아져도 실제 플레이는 잘 나아지지 않아, 모델이 실제로 방문한 상태의 자료를 늘리고 행동 사이의 가치 차이를 학습하는 쪽으로 바꿨습니다. [출처 X4](sources.md#x36-과거-자료)

- **행동 차이 학습:** Structured-V/CAA(파라미터 72,578개)는 당시 X36보다 **+23.8점**, CI [14.5, 33.4] 높았습니다(독립 1,000판).
- **G3 기반 희소 보정:** G3의 선택을 일부 상태에서만 바꿔 1795.41점으로, G3(1789.24점)보다 +6.17점, CI [3.30, 8.99] 높았습니다(독립 5,000쌍). 바꾸는 범위를 넓히면 잘못된 보정이 늘었습니다. [출처 X5](sources.md#x36-과거-자료)
- **이후의 시도:** 자료와 모델의 확대, 반복 개선, 앙상블, 직접 보상 학습(DPI/AWR)은 독립 게임 평가에서 이득이 확인되지 않았습니다. 신경망을 시뮬레이션 안에서 쓰는 방식은 호출 비용이 너무 컸습니다. [출처 X6](sources.md#x36-과거-자료)

이 시기의 QStar `v20`, G4 실험, `adventure_v5_continuation`은 LYRA의 V₂₀이나 VELA의 버전과 관계없는 이름입니다.

## LYRA v1: 정책 모방에서 가치 반복으로

LYRA의 목표는 모델이 둔 게임으로 다음 모델을 학습하는 반복 자기 개선입니다. v1은 **VELA v4.2 Hinge 교사 → Actor → DAgger → 초기 가치망 V₀ → 반복 가치 갱신 → V₂₀ / π₂₀**의 순서로 만들었습니다. [LYRA v1 보고서](../lyra-v1/report-ko.md)

- **정책 모방과 PPO:** 교사의 행동을 모방한 정책은 Hinge보다 낮았고, 이어서 적용한 PPO도 점수를 올리지 못했습니다.
- **가치망과 1-step 기대값:** 행동을 복사하는 대신 다음 상태의 가치를 추정하고 실제 덱의 전이로 평균했습니다. 같은 상태의 행동들이 공유하는 가치 오차가 비교에서 상쇄되는 장점이 있습니다.
- **반복 가치 갱신:** 직전 모델이 둔 게임으로 정답을 다시 만들어 V₂₀까지 이어 갔습니다. 이 가치망의 1-step 정책 π₂₀은 두 평가에서 Hinge보다 **+1.49 / +1.30점** 높았습니다(각 10K쌍).

[출처 L1](sources.md#lyra-연구와-후속-방향)

## LYRA v2: 같은 처방의 독립 가치 반복

크기가 다른 가치망을 **V₀부터 같은 처방으로 각자 반복 학습**해 비교했습니다. 반복마다 자가 대국 2,000판에서 상태를 뽑고, 현재 모델의 1-step 기대값으로 정답을 다시 만듭니다. S·M·L은 5.5M·15.4M·61M 모델이고, 아래첨자는 반복 횟수입니다.

새 시드 10K쌍의 봉인 평가 결과입니다. 구간은 여러 비교를 함께 보정한 동시 CI입니다.

<table>
<thead>
<tr><th nowrap>비교</th><th nowrap align="right">보정 대응 차이</th><th nowrap>동시 CI</th></tr>
</thead>
<tbody>
<tr><td nowrap>M₂₀ − π₂₀</td><td nowrap align="right">+0.64점</td><td nowrap>[0.19, 1.08]</td></tr>
<tr><td nowrap>M₂₀ − S₂₀</td><td nowrap align="right">+0.46점</td><td nowrap>[0.02, 0.90]</td></tr>
<tr><td nowrap><b>M₄₀ − π₂₀</b></td><td nowrap align="right"><b>+1.00점</b></td><td nowrap>[0.53, 1.46]</td></tr>
<tr><td nowrap>M₄₀ − M₂₀</td><td nowrap align="right">+0.35점</td><td nowrap>[−0.04, 0.74]</td></tr>
</tbody>
</table>

M₄₀을 **LYRA v2**로 배포했습니다. 배포 정밀도(FP32)로 다른 새 시드 10K쌍을 평가해도 π₂₀보다 +1.08점(SE 0.19) 높았습니다. 1-step 추론 비용은 π₂₀의 약 2.3배입니다. [LYRA v2 보고서](../lyra-v2/report-ko.md)

### 규모와 반복 횟수

배포 모델보다 크거나 더 오래 반복한 모델을 이어서 비교했습니다.

<table>
<thead>
<tr><th nowrap>비교</th><th nowrap align="right">보정 대응 차이</th><th nowrap>95% CI</th><th nowrap>평가</th></tr>
</thead>
<tbody>
<tr><td nowrap>L₂₀ − M₂₀</td><td nowrap align="right">+0.85점</td><td nowrap>[0.48, 1.22]</td><td nowrap>새 시드 9,200쌍 (A)</td></tr>
<tr><td nowrap>L₂₀ − M₂₀</td><td nowrap align="right">−0.04점</td><td nowrap>[−0.64, 0.57]</td><td nowrap>개발 시드 3,600쌍</td></tr>
<tr><td nowrap>L₄₀ − L₂₀</td><td nowrap align="right">+0.68점</td><td nowrap>[0.32, 1.04]</td><td nowrap>새 시드 9,200쌍 (B)</td></tr>
<tr><td nowrap>L₂₀ − M₄₀</td><td nowrap align="right">−0.42점</td><td nowrap>[−0.81, −0.04]</td><td nowrap>새 시드 9,200쌍 (B)</td></tr>
<tr><td nowrap><b>L₄₀ − M₄₀</b></td><td nowrap align="right"><b>+0.25점</b></td><td nowrap>[−0.11, 0.62]</td><td nowrap>새 시드 9,200쌍 (B)</td></tr>
<tr><td nowrap><b>M₆₀ − M₄₀</b></td><td nowrap align="right"><b>+0.21점</b></td><td nowrap>[−0.02, 0.43]</td><td nowrap>새 시드 1만 쌍 (FP32)</td></tr>
</tbody>
</table>

- **초반 이후의 둔화:** 개발 평가에서 S와 M 모두 V₈ 무렵부터 개선이 크게 느려졌습니다. M₂₀에서 M₄₀까지의 추가 개선은 확인되지 않았습니다.
- **5.5M과 15.4M:** 학습 시드를 바꿔도 15.4M이 높았습니다(+0.88점, CI [0.25, 1.50]).
- **15.4M과 61M:** 8회 반복에서는 구분되지 않았고(+0.03점, 동시 CI [−0.67, +0.73]), 20회 반복의 우위는 시드 집합에 따라 달랐습니다. 차이는 주로 M₂₀의 점수에서 나왔습니다(π₂₀ 대비 A +0.15점, 개발 시드 +1.19점). 40회까지 이은 61M도 M₄₀과 구분되지 않았습니다. 61M은 학습을 한 번만 했습니다.
- **반복 연장:** M₆₀은 사전에 정한 기준(단측 95% 하한 > 0)을 하한 +0.015로 통과했지만, 개선 폭이 작아 채택하지 않았습니다.
- **폭 확장:** M₄₀의 폭을 출력이 변하지 않게 두 배로 넓혀 한 번 갱신한 망은 M₄₀과 구분되지 않았습니다(+0.02점, SE 0.16, 9,200쌍).

[출처 L4, L7, L10](sources.md#lyra-연구와-후속-방향)
