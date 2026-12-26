# Adventure 연구 계보

[English](README.md) | 한국어

Adventure의 행동 추천은 세 계열로 발전했습니다. 지금은 VELA와 LYRA를 함께 연구합니다.

- **X36:** 빠른 규칙으로 끝까지 여러 번 두어 보고 행동을 비교합니다.
- **VELA:** 미리 계산한 가치표를 조회하고, 주사위와 카드의 결과를 확률로 평균해 비교합니다.
- **LYRA:** 가치표 대신 학습한 신경망을 씁니다. VELA v4.2를 학습의 첫 교사이자 평가 기준으로 삼았습니다.

## 문서 안내

- [가치 표현과 탐색](topics/value-and-planning.md): X36과 VELA가 행동을 고르는 방식
- [학습 기반 연구](topics/learning.md): 초기 신경망 연구와 LYRA의 학습 경로
- [계열별 한계와 남은 문제](topics/limits.md): 더 나아가지 못한 지점과 근거
- [환경과 계산량](topics/environment.md): 게임의 수식 모형, 상태 공간, Oracle 실험
- [실제 규칙의 정확한 값](topics/exact-solutions.md): 끝까지 푼 상태의 정확한 값과 계산 비용
- [평가와 공통 기준](topics/evaluation.md): 점수를 읽는 법과 용어
- [출처와 확인 범위](topics/sources.md): 근거 자료 목록
- [재현 가이드](reproduction/README.ko.md): 모델 생성·학습·변환 명령

## 한눈에 보는 흐름

실선은 계열 안의 전개와 교사 관계를, 점선은 접근의 전환과 관련 연구를 나타냅니다. 점수는 평가 조건이 서로 다른 대표값을 반올림한 것입니다.

```mermaid
flowchart TD
    subgraph X["X36 계열 · 빠른 기반 정책과 시뮬레이션"]
        X0["초기 휴리스틱(Fast) → X36 → G2 → G3<br/>직접 정책 약 1724 → 1776 → 1779 → 1792점"]
        X1["G3 + 후보별 후속 플레이 시뮬레이션<br/>R100K 평가 약 1860점"]
        X0 --> X1
    end
    subgraph V["VELA 계열 · 가치표와 기대값 탐색"]
        V1["v1 → v2 · 손패 투영과 잔여 덱 보완<br/>약 1857 → 1864점"]
        V2["v3 → v4 · 다섯 장 손패와 실행 구조<br/>약 1874 → 1875점"]
        V3["v4.1 → v4.2 · 압축과 장기 지평<br/>약 1877 → 1878점 · 보고서 평가"]
        V4["v4.3 · 판단 시점 탐색 강도<br/>약 1878 → 1879점"]
        V5["v5 · 덱 조건부 잔차와 새 실행 엔진<br/>약 1879 → 1881점"]
        V51["v5.1 · 조기 종료와 접전 재비교<br/>v5 대비 +0.46점"]
        V1 --> V2 --> V3 --> V4 --> V5 --> V51
    end
    subgraph L["LYRA 계열 · 신경망 가치와 기대값 탐색"]
        L0["Hinge 교사 → Actor → 초기 가치망 V₀"]
        L1["가치 반복 → V₂₀ / π₂₀<br/>LYRA v1 · 보정 연구 평가 약 1879점"]
        L3["V₀부터 고정 처방 40회 반복 → M₄₀<br/>LYRA v2 · 보정 연구 평가 약 1880점"]
        L2["후속 연구<br/>반복 자기 개선과 일반화"]
        L0 --> L1
        L0 --> L3 --> L2
    end
    X1 -. "판단 방식 전환" .-> V1
    X0 -.-> N["이전 학습 정책 분기<br/>증류·행동 보정·직접 보상 학습"]
    V3 -->|"VELA v4.2를 교사로 활용"| L0
    V2 -.-> E["별도 분기 · 정확 계산과 행동 보증"]
    V3 -.-> S["별도 분기 · 선택적 추가 탐색"]
    L1 -.-> S
```

## X36: 빠른 규칙과 시뮬레이션

X36은 보드·카드·손패를 가중 평가해 행동을 고르는 빠른 정책입니다. G2에서 종반 처리를, G3에서 미래 카드의 가치를 더했습니다. 서비스에서는 가능한 첫 행동마다 이 정책으로 끝까지 여러 번 둔 결과를 비교해 추천합니다. 정책을 그대로 따라 두면 약 1792점, 시뮬레이션 추천을 따르면 약 1860점입니다.

직접 정책을 더 개선해도 추천이 좋아지는지는 확인되지 않았고, 신경망을 시뮬레이션 안에서 반복 호출하는 비용은 너무 컸습니다. VELA는 시뮬레이션을 반복하는 대신 미리 계산한 가치와 확률 기대값으로 판단합니다. [자세히](topics/value-and-planning.md#x36-계열의-두-층)

## VELA: 가치표와 기대값 탐색

### v1–v3: 손패와 덱을 더 충실하게

- **[v1](vela-v1/report-ko.md):** 네 장 이하 손패의 가치를 풀어 실제 손패의 가치를 근사했습니다.
- **[v2](vela-v2/report-ko.md):** 덱에 남은 카드의 장기 영향을 더했습니다.
- **[v3](vela-v3/report-ko.md):** 다섯 장까지의 손패 조합을 모두 직접 조회했습니다.

### v4–v4.2: 큰 가치표를 실행 가능한 크기로

- **[v4](vela-v4/report-ko.md):** 저장한 일부 지평의 가치에 시간 보정을 더해 전체 표 없이 실행했습니다.
- **[v4.1](vela-v4.1/report-ko.md):** 지평 48의 전체 표를 공유 구조로 압축했습니다. 원본 대비 비열등성 기준은 충족하지 못했습니다.
- **[v4.2](vela-v4.2/report-ko.md):** 지평 100의 전체 표를 행동 선택에 맞춘 Hinge 학습으로 압축했습니다. 이후 버전도 모두 이 가치표를 씁니다.

### v4.3–v5.1: 더 깊은 탐색과 실제 덱

- **[v4.3](vela-v4.3/report-ko.md):** 가치표는 그대로 두고, 상위 행동이 접전일 때 최대 6-step까지 탐색합니다.
- **[v5](vela-v5/report-ko.md):** 실제 남은 덱을 보는 작은 잔차를 가치표에 더했습니다. 실행 엔진도 다시 구현해 판단당 평균 시간이 v4.3 최고 단계의 415 ms에서 8 ms로 줄었습니다.
- **[v5.1](vela-v5.1/report-ko.md):** v5의 모델을 그대로 쓰고 탐색만 바꿨습니다. 차이가 큰 결정은 일찍 끝내고, 접전은 두 행동을 288경로씩 두어 다시 비교합니다. 판단당 평균 시간은 8.8 ms에서 3.3 ms로 줄었습니다.

판단 시간은 브라우저를 거치지 않고 PC에서 바로 실행하는 C++ 프로그램(네이티브)으로 잰 평균입니다. v5의 8 ms와 8.8 ms는 서로 다른 때 잰 값입니다.

탐색 예산이나 잔차의 학습 자료를 더 늘리는 방법은 이득이 거의 없었습니다. [가치 표현과 탐색](topics/value-and-planning.md#vela의-가치-표현)에서 자세히 설명합니다.

## LYRA: 학습한 가치망

LYRA의 목표는 모델이 둔 게임으로 다음 모델을 학습하는 반복 자기 개선입니다. 처음에는 VELA v4.2를 모방한 정책에 PPO를 적용했지만 점수가 오르지 않았습니다. 이후 신경망이 다음 상태의 가치를 추정하고 실제 덱의 전이로 평균하는 방식으로 바꿔 개선을 얻었습니다. [학습 경로](topics/learning.md)

- **[v1](lyra-v1/report-ko.md):** 5.5M 가치망 V₂₀과 1-step 정책 π₂₀입니다.
- **[v2](lyra-v2/report-ko.md):** 같은 정책에 15.4M 가치망 M₄₀을 씁니다. 처음부터 같은 처방으로 40회 반복 학습했습니다.

v2 이후 반복을 60회까지 늘린 모델은 M₄₀보다 약 0.2점 높았지만, 폭이 작아 M₄₀을 유지했습니다. 더 큰 모델(61M)과 새 학습 처방에서는 M₄₀보다 높다는 결과를 확인하지 못했습니다. 판단할 때 탐색을 더하면 약 +1.1점을 얻지만, 이 이득을 학습으로 옮기지 못했습니다. [근거와 남은 질문](topics/limits.md#lyra)

## 평가 결과

평가마다 시드·게임 수·보정 방법이 다르므로 개선량은 평균끼리 빼지 말고 '차이' 열로 읽어야 합니다. 보정 평균은 운에 따른 오차를 줄인 추정값입니다. [평가 기준](topics/evaluation.md)

<table>
<thead>
<tr><th nowrap>정책</th><th nowrap align="right">평균</th><th nowrap>집계</th><th nowrap align="right">게임 수</th><th nowrap>비교 대상</th><th nowrap align="right">차이</th><th nowrap>95% CI</th></tr>
</thead>
<tbody>
<tr><td nowrap>X36 · G3 직접 정책</td><td nowrap align="right">1791.76</td><td nowrap>원점수</td><td nowrap align="right">10M</td><td nowrap>—</td><td nowrap align="right">—</td><td nowrap>—</td></tr>
<tr><td nowrap>X36 · R100K 시뮬레이션</td><td nowrap align="right">1860.11</td><td nowrap>원점수</td><td nowrap align="right">512</td><td nowrap>—</td><td nowrap align="right">—</td><td nowrap>—</td></tr>
<tr><td nowrap>VELA v1</td><td nowrap align="right">1857.11</td><td nowrap>원점수</td><td nowrap align="right">100K</td><td nowrap>—</td><td nowrap align="right">—</td><td nowrap>—</td></tr>
<tr><td nowrap>VELA v2</td><td nowrap align="right">1863.96</td><td nowrap>원점수</td><td nowrap align="right">100K</td><td nowrap>v1</td><td nowrap align="right">+6.20</td><td nowrap>[4.85, 7.55]</td></tr>
<tr><td nowrap>VELA v3</td><td nowrap align="right">1873.63</td><td nowrap>원점수</td><td nowrap align="right">100K</td><td nowrap>v2</td><td nowrap align="right">+9.80</td><td nowrap>[8.28, 11.32]</td></tr>
<tr><td nowrap>VELA v4</td><td nowrap align="right">1874.83</td><td nowrap>원점수</td><td nowrap align="right">50K</td><td nowrap>v3</td><td nowrap align="right">+1.21</td><td nowrap>[−0.96, 3.38]</td></tr>
<tr><td nowrap>VELA v4.1</td><td nowrap align="right">1876.51</td><td nowrap>원점수</td><td nowrap align="right">90K</td><td nowrap>원본 FULL48</td><td nowrap align="right">−1.57</td><td nowrap>[−2.92, −0.23]</td></tr>
<tr><td nowrap>VELA v4.2</td><td nowrap align="right">1878.14</td><td nowrap>원점수</td><td nowrap align="right">100K</td><td nowrap>원본 FULL100</td><td nowrap align="right">+0.10</td><td nowrap>[−1.05, 1.24]</td></tr>
<tr><td nowrap>VELA v4.3 최고</td><td nowrap align="right">1879.83</td><td nowrap>보정</td><td nowrap align="right">20K</td><td nowrap>v4.2</td><td nowrap align="right">+2.65</td><td nowrap>[2.26, 3.04]</td></tr>
<tr><td nowrap>VELA v5</td><td nowrap align="right">1880.55</td><td nowrap>보정</td><td nowrap align="right">20K</td><td nowrap>v4.3 최고</td><td nowrap align="right">+0.71</td><td nowrap>[0.30, 1.13]</td></tr>
<tr><td nowrap>VELA v5.1</td><td nowrap align="right">1881.02</td><td nowrap>보정</td><td nowrap align="right">70K</td><td nowrap>v5</td><td nowrap align="right">+0.46</td><td nowrap>[0.37, 0.55]</td></tr>
<tr><td nowrap>LYRA v1</td><td nowrap align="right">약 1879</td><td nowrap>보정</td><td nowrap align="right">10K × 2</td><td nowrap>VELA v4.2</td><td nowrap align="right">+1.49 / +1.30</td><td nowrap>—</td></tr>
<tr><td nowrap>LYRA v2</td><td nowrap align="right">약 1880</td><td nowrap>보정</td><td nowrap align="right">10K</td><td nowrap>LYRA v1</td><td nowrap align="right">+1.00</td><td nowrap>[0.53, 1.46]</td></tr>
</tbody>
</table>

- **X36 시뮬레이션:** 보관된 512판의 결과로, 평균의 95% CI는 [1842.29, 1877.94]입니다.
- **VELA v4:** v3과 서로 다른 시드에서 비교했습니다. 우위는 확인되지 않았습니다.
- **VELA v5.1:** 평균과 v5와의 차이는 각각 70K판에서 쟀고, 시드 집합은 일부만 겹칩니다.
- **LYRA v1·v2:** v1은 서로 다른 두 시드 집합의 결과입니다. v2의 구간은 여러 비교를 함께 보정한 동시 CI입니다.

## 이름의 유래

그리스 신화 속 아르고 원정대의 황금양털 원정에서 따왔습니다. 출항, 여정, 성취로 이어지는 연구의 방향을 담았습니다.

- **VELA(돛자리):** 옛 아르고호자리의 돛입니다. 더 나은 판단 방법을 찾아 나서는 출항을 뜻합니다.
- **LYRA(거문고자리):** 음악으로 항해를 도운 원정대원 오르페우스의 리라입니다. 경험으로 판단을 다듬어 가는 여정과 조화를 뜻합니다.
- **ARIES(양자리):** 황금양털을 지닌 숫양으로, 성취를 뜻합니다. 전역 최적성이 수학적으로 증명됐거나 최적해와의 오차가 매우 작음을 입증한 모델을 위해 남겨 둔 이름입니다.
