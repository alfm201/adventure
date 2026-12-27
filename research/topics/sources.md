# 출처와 확인 범위

[연구 전체 흐름](../README.ko.md) · [Research overview](../README.md)

계보와 성능 수치는 저장소의 재현 코드·보고서와 외부 보관 연구 기록을 바탕으로 정리했습니다. 보관 보고서의 결과를 대조했으며, 원시 실험을 모두 재실행한 검증은 아닙니다. 아래 목록은 각 설명에 사용한 자료와 확인 범위를 보여줍니다.

## 저장소에서 바로 읽을 자료

- [VELA v1 보고서](../vela-v1/report-ko.md): 초기 규칙·가치표·2-step 기준선
- [VELA v2 보고서](../vela-v2/report-ko.md): 덱 잔차와 대응 평가
- [VELA v3 보고서](../vela-v3/report-ko.md): 다섯 장 직접 가치와 1-step 전환
- [VELA v4 보고서](../vela-v4/report-ko.md): H24 체크포인트·시간 보정·별도 정확 계산 연구
- [VELA v4.1 보고서](../vela-v4.1/report-ko.md): FULL48 압축·비열등성 판정과 한계
- [VELA v4.2 보고서](../vela-v4.2/report-ko.md): FULL100·Hinge·고정 평가와 모델 식별
- [VELA v4.3 보고서](../vela-v4.3/report-ko.md): v4.2 가치표 위의 판단 시점 탐색 강도, 20K쌍 평가, 채택하지 않은 변형
- [VELA v5 보고서](../vela-v5/report-ko.md): 덱 조건부 잔차의 가치 함수와 학습, 새 실행 엔진, 20K쌍 평가, 잔차를 싣는 두 가지 방식
- [VELA v5.1 보고서](../vela-v5.1/report-ko.md): 조기 종료와 접전 재비교, 잔차 계산의 가속, 70K쌍 평가, 채택하지 않은 변형
- [LYRA v1 보고서](../lyra-v1/report-ko.md): Hinge에서 V₂₀까지의 학습 경로
- [LYRA v2 보고서](../lyra-v2/report-ko.md): V₀부터 고정 처방으로 반복한 M₄₀, 봉인·FP32 평가, 예측기
- [전체 재현 가이드](../reproduction/README.ko.md): 생성·학습·변환 명령

서비스 선택창의 반올림 점수는 [모델 표시 설정](../../src/content/models.js)에 있습니다. 성능 비교에는 각 연구 보고서의 평가 조건과 결과를 사용합니다.

## X36 과거 자료

다음은 외부 보관 보고서입니다. 주요 결과와 비교 조건은 [가치·탐색](value-and-planning.md), [학습](learning.md)에 요약했습니다. 원시 데이터와 체크포인트 전체는 이 저장소에 포함돼 있지 않습니다.

- **X1:** Historical Continuation → R100K Transfer Audit의 `POLICY_LINEAGE.md`, `BENCHMARK_PROVENANCE.md`, `FINAL_REPORT.md`
  - 반영한 내용: 복원된 정책의 이름·공통 10M 직접 평가·별도 root 512판의 조건
- **X2:** Continuation vs rollout policy offline census
  - 반영한 내용: 직접 선택과 root 선택의 차이. 불일치율과 최종 점수 개선량의 구분
- **X3:** G3 지식 감사의 정책 계보·정정 기록, G4 Research Lab v3.4 보고서, Adventure G4 연구 결론
  - 반영한 내용: G3.1의 버전별 직접 정책 성과와 불확실한 root 전이
- **X4:** 초기 Neural/MCTS·QStar 설계, Previous Research Warnings
  - 반영한 내용: 학습 경로와 교사·환경·오프라인 지표의 한계
- **X5:** Structured Remaining-Value·CAA 보고서, RIPD-G1 Standalone Model Comparison, Targeted Current-G3 Sparse Correction
  - 반영한 내용: 실제 점수 개선 사례와 G3에 맞춘 학습 타깃
- **X6:** Full-Q State Coverage, FQ1 Coverage·U8K Gap, DPI AWR·Iterative AWR 최종 보고서
  - 반영한 내용: 상태 일반화·희소 행동 오차·반복 개선의 정체
- **X7:** ULC·FQ1 U8K Feasibility 최종 보고서, V27 Batched Top-Up 진행·판정 기록
  - 반영한 내용: 정책 품질과 반복 추론 비용
- **X8:** Bounded Causal Compute–Quality Frontier, RPI·Clairvoyant Ceiling Probe 설계·결과
  - 반영한 내용: 제한된 추가 탐색·별도 점수 목표·미래정보 평가의 범위

초기 휴리스틱은 [보존 코드](../../old/v1/js/board.js)와 [함수 분리 이력](https://github.com/alfm201/adventure/commit/a399496430eb41d012692537dc0c1ac4cb13eed4)으로 확인했습니다. `chooseActionFast()`는 기존 `chooseAction()`을 분리하며 임계값도 조정한 구현입니다.

과거 보고서의 배포·실행 상태는 당시 기록이며, 나중에 정정된 결과는 정정된 값을 옮겼습니다.

## VELA

- **V1:** 저장소의 VELA 버전별 보고서·README
  - 반영한 내용: 모델별 전환과 대표 평가
- **V2:** 덱 DP·FULL 압축·TT·정확 계산 연구 기록, v4.2의 덱 정보 비교(2026-10-10)
  - 반영한 내용: 압축과 추가 탐색의 성과, 실제 덱 표현과 정확성의 한계, 탐색과 가치표의 덱 반영 범위에 따른 점수 차이
- **V3:** VELA 탐색 확장 연구 (2026-11-02)
  - 반영한 내용: v4.2 가치표 위 예산 확장의 20K쌍 확인, 가속 엔진의 메모리 제약
- **V4:** VELA v5 연구(2026-11-21)와 독립 확인 기록(2026-11-22)
  - 반영한 내용: 잔차의 구조와 학습 절차, 원 연구의 평가, 20K쌍 독립 확인, 판단 비용과 메모리
- **V5:** v5의 leaf 보정·두 번째 잔차·접전 결정 연구 (2026-11-23 ~ 12-15)
  - 반영한 내용: v5 접전 결정의 개선 몫과 큰 실수 감사, 카드 종류 단위 계획, 두 접전의 상호작용, leaf 보정과 두 번째 잔차의 결과
- **V6:** 시험용 신경망 가치와 best-first 탐색 연구 (2026-12-18). 봉인 비교와 탐색 방식 비교는 원 결과에서 다시 계산
  - 반영한 내용: 시험용 가치의 VELA v5 대비 봉인 평가, 같은 가치 위 탐색 방식 비교, VELA v5 가치에 붙인 best-first 탐색, 출력 정밀도의 영향
- **V7:** 접전 재비교와 v5.1 구현 확인 연구 (2026-12-21 ~ 12-26). 70K판 집계는 판별 원자료에서 다시 계산
  - 반영한 내용: 조기 종료와 접전 재비교의 규칙과 평가, 경로 수와 판정 계수의 변형, 덱 부분표, 판단 시간, 예측기 확인
- **V8:** 종반의 연속 변경 연구 (2026-12-20). 사례의 값은 유리수로 다시 계산
  - 반영한 내용: 이어지는 두 결정을 함께 바꿔야 얻는 이득의 사례와 조사 범위
- **V9:** 깊은 탐색 값을 쓰는 제어변량 연구 (2026-12-27)
  - 반영한 내용: v5.1의 보정 오차와 추가 시간, LYRA v2 게임에 적용한 결과

주요 결론은 [가치·탐색](value-and-planning.md), 공통 기준은 [평가 기준](evaluation.md)에 정리했습니다.

## LYRA 연구와 후속 방향

- **L1:** LYRA 연구 요약, `DESIGN.md`, `FINAL_REPORT_KO.md`
  - 반영한 내용: 반복 자기 개선이라는 목표, Actor에서 가치망으로의 전환, π₂₀ 성능
- **L2:** `SWA_PROTOCOL.md`, `Q20_PROTOCOL.md`, `SIGNAL_PROTOCOL.md`, `RES_PROTOCOL.md`
  - 반영한 내용: 증류 오차에 관한 초기 해석, 교사 신호·새 상태 일반화·결정 churn
- **L3:** `S2G_PROTOCOL.md`, `COST_PROTOCOL.md`, `DIST_PROTOCOL.md`
  - 반영한 내용: 추가 탐색의 이득과 비용, π₂₀ 배포 정책과의 차이
- **L4:** `SCALE_VI_PLAN.md`, `results/svi/`
  - 반영한 내용: 같은 처방으로 V₀부터 각자 반복한 규모 비교의 사전 선별·봉인 평가, M의 V₄₀ 연장과 연장 봉인 평가, 평가 대상 망을 운 측정기로 쓰는 추정기
- **L5:** `ENDGAME_PROTOCOL.md`, `scripts/endgame_policy_check.py`, `results/endgame_policy_{pi20,M20}.json`
  - 반영한 내용: 정확히 푼 종반 상태에서 π₂₀·M₂₀의 regret, 손패 수별 행동가치 상대 오차, 회수 가능 점수의 하한
- **L6:** `SCALE_VI_PLAN.md`의 FP32 확인 평가·예측기 절, `scripts/svi_eval.py`, `scripts/score_ref.py`, `scripts/score_predictor.py`, `results/score_m40/`
  - 반영한 내용: LYRA v2의 FP32 확인 평가, 예상 최종 점수 예측기의 라벨·초기 상태 보정·정확도
- **L7:** `SCALE_VI_PLAN.md`의 L군·L-EXT·L-EXT2·M-EXT60·S2·수평선 점검·SCV·완화 게임 사전 검사 절, `results/svi/`, `results/lext_verdict.json`, `results/lext2_verdict.json`, `results/mext60_verdict.json`, `results/relaxed_pretest_*.json`
  - 반영한 내용: 규모의 한계, 같은 처방 반복의 60회 연장, 행동 간 값 차이가 정체의 위치라는 근거
- **L8:** `SCALE_VI_PLAN.md`의 DLOOP·SRCH0–2·FIT·FOCUS 절, `scripts/s2f_m40_eval.py`, `scripts/srch2_eval.py`, `scripts/fit_test.py`, `scripts/focus_train.py`, `results/focus_dev.json`
  - 반영한 내용: M₄₀의 탐색 여지, 탐색 이득을 1-step 가치망으로 옮기는 시도와 그 한계
- **L9:** `SCALE_VI_PLAN.md`의 간섭 진단·ALLOC 절, `scripts/interf_obs.py`, `scripts/interf_insample.py`, `scripts/alloc_profile.py`
  - 반영한 내용: 고정 교사 재학습의 학습 상태·새 상태 간 효과 차이(일반화), 2-step 이득이 소수 결정에 몰리는 정도
- **L10:** `SCALE_VI_PLAN.md`의 FITX·GAME-DIV·GDIV-ACT·DEEP-LOOP 판정·WARM-WIDE1·TERRAIN1·TERRAIN-COLD·FUTURE-CARD1·GPS-T·PE-RETURN-SR 절, `scripts/fitx.py`, `scripts/gdiv_diag.py`, `scripts/deep_eval.py`, `scripts/ter_diag.py`, `scripts/tcold_verdict.py`, `scripts/fut_diag.py`, `scripts/gpscale.py`, `scripts/pe_ret.py`, `results/{fitx,gdiv_offline,gdiv_diag,deep_eval,ww1_games_M40base,ter1_offline,tcold,fut1_offline,gps_eval,peret_main}.json`
  - 반영한 내용: 학습량·독립 게임 수·학습률의 효과, 접전 결정 교정의 자료 곡선, 폭 확장 갱신, 지형 공유 표현과 미래 카드 예측 보조 과제, 2-step 정답 학습과 탐색 정책 최종 점수 학습의 결과
- **L11:** `SCALE_VI_PLAN.md`의 B15-FEAS·TREL·KAPPA-HEAD·PRESID-X 절, `scripts/trel.py`, `scripts/kappa_head.py`, `scripts/presid.py`, `results/{b15_feas,trel,kappa_head,presid}.json`
  - 반영한 내용: 교사와 M₄₀이 갈리는 결정의 값 차이, 교정 방향의 안정성, 학습한 상태와 새 게임 사이의 교정 차이

LYRA의 학습 단계는 [포함된 재현 코드](../reproduction/README.ko.md#lyra-v1--v₂₀-신경망-가치-모델)와 대조했습니다. 후속 연구는 인용한 기록이 보고한 범위까지만 설명합니다.

## 환경 연구

- **E1:** [환경·클래스 인코딩](../lyra-v1/training/kernel/native/core.hpp), [전이·카드 표](../lyra-v1/training/kernel/native/tables.hpp), [FULL100 생성기](../vela-v4.2/full100/solve-hands-full100.cpp)
  - 반영한 내용: 상태·종료·비복원 덱 규칙과 손패·덱 조합 수
- **E2:** 전체 상태 기호적 DP의 `PROOF.md`, `POTENTIAL_BOUND.json`, `INITIAL_STATE_SCOPE_CORRECTION_20261003.md`, `EXACT_RESEARCH_SUMMARY_20261003.md`, `DUAL_BOUND_20261010.md`, 카드 묶음 상한 연구의 `REPORT.md`
  - 반영한 내용: 1,078행동 종료 상한, 최적값 상한의 적용 범위, 도달 가능 상태와 필드 범위의 구분, 정확 계산 연구의 미해결 범위
- **E3:** Clairvoyant ceiling probe의 `README.md`, `RESULTS.md`, `limited_preview_probe.js`와 아래 결과 JSON
  - 반영한 내용: 행동별 미래 난수 공개 범위, 제한 미리보기·전체 미래 공개 점수와 해석
- **E4:** [VELA v1의 수학적 정의](../vela-v1/report-ko.md#3-문제의-수학적-정의), 일반굴리기 seed 연구의 `PROOF.md`, `DECK_DP.md`의 Bellman 잔차 분석
  - 반영한 내용: 최종 점수 목적함수, 합법 정책에서 시작하는 하한 반복, 고정 정책의 잔차 항등식
- **E5:** 환경 구조 측정의 `README.md`(보드 전수 계산, v4.2 1만 판 드로우·재충전, 잠재량 감소량 2×2,000판), 손패×덱 랭크 연구의 `REPORT_KO.md`와 엇갈린 순서 TT 판정 `PROTOCOL.md`
  - 반영한 내용: 잠재량의 행동별 감소량, 보드 동치·굴림 분기, 한 판의 평균 행동 수, 재충전 빈도, 손패×덱 정확 표현의 크기
- **E6:** 종반 정확 계산 연구(`l0_exact.cpp`, ENDGAME-1)의 상태별 결과, 정확 DP 최적화·근 행동 인증·FULL100 대 정확 DP 비교 연구의 `REPORT.md`와 결과 JSON, 병렬 정확 솔버(`xsolve.cpp`·`xsolve3.cpp`, 2026-11-07)의 상태별 결과, VELA v5 종반 진단 연구 세 건의 정확값(`exact-train`·`exact-probe`, `consecutive`, `value_trigger`)과 이를 memo 솔버로 다시 푼 결과(2026-12-27)
  - 반영한 내용: 정확값 카탈로그의 Q\*·V\*·a\*, 탐색량·메모리·시간, 풀리지 않은 범위
- **E7:** 정책별 정확값 카탈로그 채점(2026-12-27)의 상태별 선택과 집계
  - 반영한 내용: X36 G3의 시뮬레이션 추천과 직접 정책, VELA v4–v5.1, LYRA v1·v2의 종반 일치율과 regret

E3의 수치는 `limited_preview_1000ep_seed1000_h1_w4096.json`, `limited_preview_1000ep_seed1000_h2_h3_h4_w4096.json`, `limited_preview_1000ep_seed1000_h5_w4096.json`, `oracle_1000ep_seed1000_w64.json`의 집계와 대조했습니다. 이 결과 파일은 외부 보관 자료이며 저장소에는 포함하지 않습니다.

[환경과 계산량](environment.md)의 수치 근거는 위 코드·증명·저장된 실험 결과입니다.
