# VELA v5.1 — 접전을 다시 비교하는 탐색

[연구 전체 흐름](../README.ko.md) · [VELA v5](../vela-v5/report-ko.md)

## 1. 배경

- VELA v5는 판단마다 플래너 노드 8,000개의 예산으로 탐색합니다. 예산을 512,000노드까지 늘려도 점수의 우위는 확인되지 않았습니다.
- 반면 v5가 접전으로 본 결정에는 개선할 몫이 남아 있었습니다. 1·2위의 탐색 값 차이가 1.5점 미만인 결정에서 매번 실제 기대 점수가 더 높은 쪽을 고르면 판당 약 0.65점을 더 얻는 것으로 [추정됐습니다](../topics/value-and-planning.md#v5-결정의-개선-여지).
- v5.1은 가치 모델을 그대로 두고 탐색만 바꿨습니다. 차이가 뚜렷한 결정은 일찍 끝내고, 접전에서는 두 행동을 각각 열세 수까지 두어 보고 고릅니다. 고르는 행동을 바꾸지 않는 계산 최적화 두 가지도 넣었습니다.

같은 게임 70,000판에서 v5보다 보정 평균이 **+0.46점**, CI [+0.37, +0.55] 높습니다. 판단당 평균 시간은 네이티브(브라우저를 거치지 않고 PC에서 바로 실행하는 C++ 프로그램) 기준 8.8 ms에서 3.3 ms로, Chrome 기준 11.3 ms에서 5.8 ms로 줄었습니다.

## 2. 한 번의 판단

1. 2-step expectimax로 모든 행동의 $`Q_2`$를 구합니다.
2. 1위와 2위의 차이가 충분히 크면 여기서 끝냅니다(3절).
3. 그렇지 않으면 v5와 같은 규칙으로 최대 8,000노드까지 탐색합니다. 분기를 하나씩 한 단계 더 깊게 계산하고, 상위 두 행동의 간극이 1.5점 이하이면 최대 $`Q_6`$까지 확장합니다.
4. 탐색이 끝난 뒤에도 1위와 2위의 차이가 0.5점 미만이면 두 행동을 다시 비교합니다(4절).

1위와 2위는 효과가 다른 행동끼리 따집니다. 같은 카드가 두 장이면 하나로 봅니다. 2번과 4번이 v5.1에서 새로 들어간 단계입니다. 실제 대국에서는 판단의 약 51%가 2번에서 끝나고, 약 3.4%가 4번까지 갑니다(판당 약 5.5회).

## 3. 판단 시간을 줄인 방법

### 차이가 큰 판단은 일찍 종료

2-step 값에서 1위가 효과가 다른 2위보다 5점 이상 높으면 더 깊은 탐색을 생략합니다. 남은 주사위가 5개 이하이거나, 더블 보너스 굴림이거나, 손패가 다섯 장이면 생략하지 않습니다.

5점은 경험으로 정한 기준이라, 생략하지 않았을 때와 항상 같은 행동을 보장하지는 않습니다. 같은 난수로 둔 5,000판 가운데 4판에서만 경로가 달랐고, 보정 점수 차이는 +0.007점, CI [−0.005, +0.018]이었습니다.

### 카드 뽑기의 기댓값을 한 번에 계산

카드를 얻는 분기에서는 덱에 남은 카드마다 잔차의 손패·덱 벡터를 구해 평균합니다. 이 벡터는 은닉값 48개에 행렬을 곱하고 상수를 더해 만듭니다. v5는 카드마다 행렬을 곱한 뒤 평균했고, v5.1은 은닉값을 먼저 평균한 뒤 행렬을 한 번만 곱합니다.

```math
\frac1n\sum_{i=1}^{n}\left(C\,x_i+d\right)=C\left(\frac1n\sum_{i=1}^{n}x_i\right)+d
```

두 식은 수학적으로 같고 부동소수점의 끝자리만 달라집니다. 5,000판의 806,683개 판단과 따로 모은 상태 84,333개에서 고른 행동이 모두 같았습니다. 네이티브의 판단당 평균 시간은 이 최적화만 적용하면 v5의 0.70배, 앞의 조기 종료까지 더하면 0.39배입니다.

### 덱 벡터의 부분표

잔차의 은닉값 가운데 덱이 정하는 부분은 덱에 남은 카드와 장수만으로 결정됩니다. 카드 30장을 다섯 장씩 여섯 묶음으로 나누고, 덱 장수(0–30)와 묶음의 남은 카드 조합(32가지)마다 은닉값의 합을 미리 계산해 둡니다. 판단할 때는 벡터 여섯 개만 더합니다.

표는 1.14 MB이고 모델을 불러올 때 만듭니다. 판단당 평균 시간은 네이티브에서 5.53 ms에서 3.27 ms로 줄었습니다. 표를 넣기 전후의 구현으로 같은 4,000판을 두면 점수와 궤적이 모두 같았습니다.

## 4. 접전의 재비교

### 두 행동을 같은 난수로 두어 보기

1위 $`a`$와 2위 $`b`$를 각각 둔 뒤, 이후를 1-step 정책으로 이어 갑니다. 비교하는 행동까지 합해 열세 수입니다. 두 쪽이 같은 주사위와 카드 순서를 쓰므로 공통된 운은 차이에서 상쇄됩니다.

- **경로 수:** 72경로를 한 묶음으로 삼아 난수가 다른 네 묶음, 모두 288경로를 둡니다.
- **난수 배치:** 첫 여섯 번의 주사위는 36경로마다 가능한 결과 36가지가 한 번씩 나오게 하고, 처음 뽑는 카드도 남은 덱에 고르게 나눕니다.
- **재현성:** 난수는 상태에서 계산합니다. 같은 상태에서는 언제나 같은 결과가 나옵니다.
- **예산:** 이 계산은 8,000노드의 예산과 별도입니다. 경로마다 취소를 확인합니다.

### 운을 덜어 낸 값

경로의 최종 위치를 그대로 비교하면 주사위 운의 영향이 큽니다. 그래서 각 수마다 상태의 1-step 값에서 그 상태의 가치를 뺀 값을 모읍니다. 가치 모델이 정확하면 이 값은 0이고, 0에서 벗어난 만큼이 가치 모델이 놓친 부분입니다. $`k`$번째 수에서 $`b`$ 쪽과 $`a`$ 쪽의 차이를 72경로로 평균한 것을 $`\delta_k`$라고 두면, 묶음 하나의 신호는 다음과 같습니다.

```math
u=-g+w_0(-g)+w_1(\Delta_1+g)+w_2(\Delta_2+g)+\sum_{j} v_j\sum_{k\in B_j}\delta_k
```

- $`g`$는 탐색이 끝났을 때 1위와 2위의 차이, $`\Delta_1,\Delta_2`$는 $`b`$에서 $`a`$를 뺀 1-step 값과 2-step 값의 차이입니다.
- $`B_j`$는 3번째 수 / 4번째 / 5–6번째 / 7–9번째 / 10–13번째 수의 다섯 구간입니다. 두 번째 수의 차이는 $`\Delta_2`$에 이미 들어 있습니다.
- $`w=(0.0090,\,-0.0166,\,0.0736)`$, $`v=(0.0923,\,0.3261,\,0.4006,\,0.2998,\,0.1623)`$입니다.

### 판정

네 묶음의 평균 $`\bar u`$로 다음 값을 계산해 0보다 크면 2위를 고릅니다.

```math
z=-0.0451+1.2763\,g+0.1522\,\Delta_2+1.9562\,\bar u
```

2위로 바꾸면 그 행동의 표시 값을 1위의 값에 $`z`$를 더한 값으로 올립니다. 순위와 표시 값이 어긋나지 않게 하기 위한 조정입니다. 실제 대국에서는 판당 약 1.3회 바뀝니다.

### 계수의 학습

- **신호의 계수 $`w,v`$:** v5가 둔 327판에서 차이가 0.65점 미만인 상태 2,323개로 맞췄습니다. 정답은 다른 난수로 두 행동을 두고 이후를 2-step 정책으로 열다섯 수까지 이어 얻은 차이입니다.
- **판정의 계수:** 새로 둔 1,000판의 접전 5,445곳에서 $`g`$, $`\Delta_2`$, $`\bar u`$의 계수와 상수를 ridge 회귀로 맞췄습니다. 정답은 두 행동을 같은 난수로 두고 이후를 2-step 정책으로 이어 얻은 점수 차이입니다.

두 학습에 쓴 판은 5절의 평가에 쓰지 않았습니다.

## 5. 평가 결과

### v5와의 비교

서로 겹치지 않는 시드 집합 다섯 개에서 v5와 v5.1을 같은 주사위·카드 순서로 끝까지 두어 [짝지은](../topics/evaluation.md#대응-평가와-신뢰구간) 결과입니다. 점수는 v5의 가치로 만든 martingale 제어변량으로 보정한 평균입니다.

<table>
<thead>
<tr><th nowrap align="right">게임 수</th><th nowrap align="right">v5</th><th nowrap align="right">v5.1</th><th nowrap align="right">차이</th><th nowrap>95% CI</th></tr>
</thead>
<tbody>
<tr><td nowrap align="right">20,000</td><td nowrap align="right">1880.55</td><td nowrap align="right">1881.02</td><td nowrap align="right">+0.468</td><td nowrap>[+0.295, +0.641]</td></tr>
<tr><td nowrap align="right">5,000</td><td nowrap align="right">1880.44</td><td nowrap align="right">1881.09</td><td nowrap align="right">+0.655</td><td nowrap>[+0.311, +0.998]</td></tr>
<tr><td nowrap align="right">20,000</td><td nowrap align="right">1880.53</td><td nowrap align="right">1881.06</td><td nowrap align="right">+0.530</td><td nowrap>[+0.354, +0.706]</td></tr>
<tr><td nowrap align="right">5,000</td><td nowrap align="right">1881.12</td><td nowrap align="right">1881.38</td><td nowrap align="right">+0.255</td><td nowrap>[−0.097, +0.606]</td></tr>
<tr><td nowrap align="right">20,000</td><td nowrap align="right">1880.64</td><td nowrap align="right">1881.02</td><td nowrap align="right">+0.382</td><td nowrap>[+0.208, +0.556]</td></tr>
<tr><td nowrap align="right"><b>70,000</b></td><td nowrap align="right">—</td><td nowrap align="right">—</td><td nowrap align="right"><b>+0.459</b></td><td nowrap><b>[+0.366, +0.552]</b></td></tr>
</tbody>
</table>

- 마지막 행은 다섯 표본을 정밀도(분산의 역수)로 가중해 묶은 값입니다. 다섯 표본의 차이가 서로 어긋난다는 근거는 없습니다(이질성 Q 3.93, 자유도 4).
- 이 비교는 덱 부분표를 넣기 전의 구현으로 했습니다. 부분표를 넣은 구현과는 같은 4,000판에서 점수와 궤적이 모두 같았습니다.
- **실제 점수의 분포:** 보정하지 않은 점수의 표준편차는 두 정책 모두 약 201입니다. 뒤 네 표본의 50,000판을 20판씩 묶어 묶음의 최고 점수를 비교하면 v5.1 − v5는 +0.8점, CI [−3.6, +5.1]입니다. 평균의 우위가 최고 기록의 우위로 이어지는지는 확인되지 않았습니다.

### 대표 평균

v5.1의 대표 평균은 70,000판에서 얻은 **1881.02점**, CI [1880.92, 1881.12]입니다. 위 표의 뒤 네 표본 50,000판과, 덱 부분표까지 넣은 구현으로 새 시드에서 둔 20,000판을 합친 값입니다. 새 20,000판만의 평균은 1880.88점, CI [1880.69, 1881.07]입니다. 표의 첫 표본은 288경로를 채택하는 비교에 썼으므로 뺐습니다.

예상 최종 점수 예측기의 시작 상태 값도 이 평균에 맞췄습니다. v5 보고서의 1880.67점은 다른 시드에서 얻은 값이라, 두 정책의 차이는 위의 짝 비교로 읽어야 합니다.

## 6. 판단 시간

기준 상태 10,000개를 단일 스레드로 계산한 시간입니다. 환경마다 두 버전을 같은 조건에서 번갈아 쟀습니다. 접전은 4절의 재비교까지 가는 상태입니다.

<table>
<thead>
<tr><th nowrap>환경</th><th nowrap>버전</th><th nowrap align="right">평균</th><th nowrap align="right">P50</th><th nowrap align="right">P95</th><th nowrap align="right">P99</th><th nowrap align="right">최대</th><th nowrap align="right">접전 평균</th></tr>
</thead>
<tbody>
<tr><td nowrap rowspan="2">네이티브</td><td nowrap>v5</td><td nowrap align="right">8.8 ms</td><td nowrap align="right">4.5 ms</td><td nowrap align="right">32 ms</td><td nowrap align="right">44 ms</td><td nowrap align="right">76 ms</td><td nowrap align="right">18 ms</td></tr>
<tr><td nowrap>v5.1</td><td nowrap align="right">3.3 ms</td><td nowrap align="right">0.2 ms</td><td nowrap align="right">15 ms</td><td nowrap align="right">40 ms</td><td nowrap align="right">66 ms</td><td nowrap align="right">31 ms</td></tr>
<tr><td nowrap rowspan="2">WASM (Node)</td><td nowrap>v5</td><td nowrap align="right">9.7 ms</td><td nowrap align="right">5.5 ms</td><td nowrap align="right">32 ms</td><td nowrap align="right">43 ms</td><td nowrap align="right">72 ms</td><td nowrap align="right">21 ms</td></tr>
<tr><td nowrap>v5.1</td><td nowrap align="right">4.9 ms</td><td nowrap align="right">0.4 ms</td><td nowrap align="right">22 ms</td><td nowrap align="right">57 ms</td><td nowrap align="right">106 ms</td><td nowrap align="right">46 ms</td></tr>
<tr><td nowrap rowspan="2">Chrome</td><td nowrap>v5</td><td nowrap align="right">11.3 ms</td><td nowrap align="right">6.4 ms</td><td nowrap align="right">38 ms</td><td nowrap align="right">52 ms</td><td nowrap align="right">111 ms</td><td nowrap align="right">24 ms</td></tr>
<tr><td nowrap>v5.1</td><td nowrap align="right">5.8 ms</td><td nowrap align="right">0.4 ms</td><td nowrap align="right">26 ms</td><td nowrap align="right">66 ms</td><td nowrap align="right">134 ms</td><td nowrap align="right">53 ms</td></tr>
</tbody>
</table>

- 평균과 P95는 모든 환경에서 줄었습니다. 접전에서는 재비교가 더해져 판단이 길어지고, 브라우저의 P99는 52 ms에서 66 ms로 늘었습니다.
- 측정하는 동안 다른 작업이 CPU를 약 20% 쓰고 있었습니다. v5 보고서의 시간과는 측정 조건이 다릅니다.
- WASM heap은 v5와 같은 888,078,336 bytes(847 MiB)입니다.

## 7. 예상 최종 점수 예측기

예측기의 트리와 보정표는 v5의 것을 다시 학습하지 않고 씁니다. 시작 상태의 예측만 5절의 대표 평균에 맞췄습니다.

v5의 예측기가 v5.1에도 맞는지는 v5를 평가할 때 쓴 상태 100개(남은 주사위 100…1)에서 확인했습니다. 상태마다 v5.1로 128회 끝까지 이어 둔 결과의 보정 평균을 참값으로 썼습니다.

<table>
<thead>
<tr><th nowrap>지표</th><th nowrap align="right">v5</th><th nowrap align="right">v5.1</th></tr>
</thead>
<tbody>
<tr><td nowrap>MAE</td><td nowrap align="right">1.35점, 95% CI [1.13, 1.58]</td><td nowrap align="right">1.36점, 95% CI [1.15, 1.57]</td></tr>
<tr><td nowrap>RMSE</td><td nowrap align="right">1.77</td><td nowrap align="right">1.73</td></tr>
<tr><td nowrap>편향</td><td nowrap align="right">−0.05</td><td nowrap align="right">−0.11</td></tr>
</tbody>
</table>

같은 상태에서 짝지은 MAE의 차이는 +0.005점, CI [−0.19, +0.20]입니다.

## 8. 모델 파일

v5.1은 v5와 같은 모델 파일 `vela-v5.bin.gz`를 씁니다. 바뀐 것은 실행 파일(WASM 242,942 bytes)뿐이므로, 브라우저에 v5 모델을 저장해 두었다면 모델을 다시 내려받지 않습니다.

## 9. 검토했으나 채택하지 않은 방식

판 단위 비교는 모두 새 시드 20,000판의 짝 비교이고, 예외는 따로 적었습니다.

- **경로 24수:** 72경로 한 묶음에서 13수 − 24수가 −0.01, CI [−0.08, +0.05]. 짧은 쪽의 판단이 빨라 13수를 채택
- **72경로 한 묶음:** 288경로 네 묶음(13수) − 72경로 한 묶음(24수)이 +0.20, CI [+0.05, +0.35]
- **576경로:** 288경로 대비 +0.00, CI [−0.07, +0.08] (50,000판)
- **576경로와 다시 학습한 판정 계수:** 원래 계수의 576경로 대비 +0.04, CI [−0.05, +0.13]
- **작은 덱에서 후보를 줄여 더 깊이 보기와 카드 사용 추적:** v5 대비 +0.07, CI [−0.10, +0.23] (5,000판)
- **LYRA v2의 행동 값을 판정에 추가:** 72경로 한 묶음 대비 +0.03, CI [−0.08, +0.14]. 모델 두 개를 함께 실행해야 함
- **재비교 범위를 차이 1.0점까지 확대:** 선택이 갈린 상태에서만 잰 추정으로 판당 +0.07, CI [+0.04, +0.10]. P99가 90 ms에서 112 ms로 늘어남(4스레드 동시 실행). 판 단위로는 비교하지 않음

## 10. 한계

- **개선의 크기:** 접전에 남은 몫으로 추정한 0.65점 가운데 일부입니다. 0.65점은 차이가 1.5점 미만인 결정 전체에 대한 추정이고, v5.1은 0.5점 미만만 다시 비교합니다.
- **공통 오차:** 탐색과 재비교가 모두 v5의 가치를 씁니다. 가치 모델이 두 행동을 똑같이 잘못 보는 오류는 드러나지 않습니다.
- **네이티브와 WASM의 일치:** WASM으로 둔 1,000판 가운데 999판이 같은 연산 설정의 네이티브와 같았습니다. 다른 한 판은 두 행동의 값 차이가 0.0002점보다 작은 판단에서 갈렸고, v5도 그 상태에서 두 환경의 선택이 다릅니다. 곱셈과 덧셈을 한 번에 반올림하는 명령(FMA)을 쓰는 네이티브 빌드와는 998판이 같았습니다. 5절의 평가는 네이티브로 했습니다.
- **측정 환경:** 판단 시간은 PC 한 대에서 쟀습니다. 모바일 기기에서는 재지 않았습니다.

## 11. 포함 자료

- `src/policies/vela/native/v5/policy.hpp`: 조기 종료, 덱 부분표, 접전 재비교를 포함한 탐색. 판정 계수도 이 파일에 있습니다.
- 빌드 방법은 [실행 소스 안내](../../src/policies/vela/native/README.md)에 있습니다.
- 가치 모델의 학습과 변환은 [VELA v5 보고서](../vela-v5/report-ko.md#10-포함-자료)와 [재현 가이드](../reproduction/README.ko.md#vela-v5--덱-조건부-잔차와-고정-예산-탐색)를 따릅니다.
- 판정 계수를 학습한 자료와 코드는 포함하지 않습니다.
