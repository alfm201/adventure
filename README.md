# 라테일 어드벤처 도우미 | AI 주사위·카드 전략 추천

**한국어** · [English](docs/i18n/README.en.md) · [日本語](docs/i18n/README.ja.md) · [简体中文](docs/i18n/README.zh-CN.md) · [繁體中文](docs/i18n/README.zh-TW.md)

어드벤처 게임에서 주사위와 카드의 다음 선택을 추천하는 웹앱입니다. 연결한 게임 화면을 읽는 **어시스트**, 상태를 직접 입력하는 **수동**, 누른 주사위·카드의 결과를 처리하는 **자동** 모드를 지원합니다. 실제 게임은 사용자가 직접 조작합니다.

어시스트의 **음성 안내**는 한국어·영어·일본어·중국어와 여성·남성 목소리를 지원합니다. 선택한 음성을 용량 확인 후 받을 수 있으며, 브라우저 저장·삭제를 지원합니다. 안내 음성은 Gemini 3.8 Flash TTS로 미리 생성한 AI 음성입니다.

[AI 플레이 전략 분석 보고서 (PDF)](docs/reports/Adventure_AI_Play_Strategy_Analysis_ko.pdf): "왜 AI가 이 수를 추천했는가"를 실제 플레이 기록의 사후 분석으로 답하고, 그 추천이 얼마나 믿을 만한지를 수치로 확인한 분석 보고서입니다.

## 모델 선택

- **LYRA · v2:** CPU 또는 GPU에서 신경망과 1-step 탐색으로 행동을 평가합니다. 실행 장치를 자동으로 두면 GPU를 먼저 쓰고, 쓸 수 없으면 CPU로 전환합니다.
- **VELA · v5.1:** CPU로 다음 상황을 전개해 행동을 평가하고, 접전에서는 더 깊이 탐색합니다. v5의 가치 모델을 그대로 쓰면서 탐색을 개선한 버전입니다.
- **X36 · G3:** CPU 또는 GPU로 여러 번 시뮬레이션해 선택을 비교합니다.

<table>
<thead>
<tr><th nowrap>모델</th><th nowrap align="right">평균 기록</th><th nowrap>집계 방식</th></tr>
</thead>
<tbody>
<tr><td nowrap><b>LYRA · v2</b></td><td nowrap align="right">약 1,880.1점</td><td nowrap>보정 평균</td></tr>
<tr><td nowrap><b>LYRA · v2</b> 깊은 탐색</td><td nowrap align="right">약 1,881.0점</td><td nowrap>보정 평균</td></tr>
<tr><td nowrap><b>VELA · v5.1</b></td><td nowrap align="right">약 1,881.0점</td><td nowrap>보정 평균</td></tr>
<tr><td nowrap><b>X36 · G3</b></td><td nowrap align="right">약 1,860.0점</td><td nowrap>실제 평균</td></tr>
</tbody>
</table>

- **평균 기록:** 서로 다른 평가에서 얻은 참고값입니다. 보정 평균은 마팅게일 제어변량(Martingale CV)으로 주사위와 카드의 운에 따른 오차를 줄인 추정값입니다.
- **깊은 탐색:** LYRA에서 고를 수 있으며, 판단마다 수 초 이상 걸릴 수 있습니다. 나머지 기록은 기본 설정 기준입니다.
- **첫 실행:** 모델 파일은 VELA 약 **70MB**, LYRA 약 **68MB**입니다. 웹사이트에서 브라우저 저장에 동의하면 다음 접속부터 저장된 모델을 씁니다.
- **권장 메모리 여유:** VELA 약 1.5GB, LYRA(CPU) 약 1GB, LYRA(GPU) RAM 약 2GB와 VRAM 약 500MB. LYRA는 사용량 '보통' 기준이며, 깊은 탐색이나 '높음'에서는 더 필요할 수 있습니다.
- **예상 최종 점수:** 선택한 모델의 추천을 끝까지 따를 때의 예측입니다.
- **추천 없이 사용:** 모델 선택을 취소하면 됩니다.

## 내 PC에서 실행

**Node.js 22 이상**이 있으면 별도 패키지 설치나 빌드 없이 실행할 수 있습니다.

1. 프로젝트를 내려받아 압축을 풉니다.
2. 사용할 모델의 파일을 아래 **GitHub Releases**에서 내려받아, **압축을 풀지 말고** 다음 경로에 넣으세요. X36 · G3만 사용한다면 이 단계는 건너뛰어도 됩니다.
   - **[VELA v5.1](https://github.com/alfm201/adventure/releases/tag/vela-v5):** `vela-v5.bin.gz` → `public/models/vela-v5/vela-v5.bin.gz`
   - **[LYRA v2](https://github.com/alfm201/adventure/releases/tag/lyra-v2):** `lyra-v2.bin.gz` → `public/models/lyra-v2/lyra-v2.bin.gz`
3. 프로젝트 폴더에서 터미널을 열고 다음을 실행합니다.

   ```sh
   node scripts/serve.mjs
   ```

4. 브라우저에서 **[http://127.0.0.1:4173/](http://127.0.0.1:4173/)**을 엽니다. `PORT` 환경 변수로 포트를 지정할 수도 있습니다.

`npm start`로도 실행할 수 있습니다. 사용하는 동안 터미널을 켜 두고, 종료할 때는 `Ctrl+C`를 누르세요. `index.html`을 직접 더블클릭하는 `file://` 방식은 지원하지 않습니다.

## 모델 다운로드·활용

자체 VELA·LYRA 모델은 다른 서비스에서도 자유롭게 활용할 수 있습니다. 패키지에 포함된 외부 구성 요소의 이용·재배포 조건은 [라이선스 안내](LICENSING.md)를 확인하세요.

모델 파일은 [GitHub Releases](https://github.com/alfm201/adventure/releases)와 Cloudflare에서 받을 수 있습니다. Cloudflare에서는 아래 주소로 `GET` 요청을 보내세요.

- **VELA v5.1:** [/models/vela-v5/vela-v5.bin.gz](https://adventure.alfm201.workers.dev/models/vela-v5/vela-v5.bin.gz)
- **LYRA v2:** [/models/lyra-v2/lyra-v2.bin.gz](https://adventure.alfm201.workers.dev/models/lyra-v2/lyra-v2.bin.gz)

LYRA 패키지 안의 `LICENSES.txt`에는 외부 런타임의 라이선스 고지가 들어 있습니다. 패키지를 재배포할 때도 이 파일을 유지해 주세요.

단일 서비스에서 하루 수천 건 이상의 모델 다운로드 요청이 발생하는 경우, 모델 파일을 자체 호스팅으로 제공해 주시면 감사하겠습니다.

## 사용 도움말

화면의 **도움말**에서 조작법과 단축키를 확인할 수 있습니다. 문제가 발생하면 도움말 하단의 **진단 정보 저장 → 파일 저장**으로 받은 파일과 발생 상황을 함께 전달해 주세요. 진단 파일은 자동 전송되지 않습니다.

페이지 이미지는 브라우저에 자동 캐시되며, 업데이트할 때 바뀐 이미지만 다시 받습니다. 이미지를 수정할 때는 [이미지 캐시 안내](src/content/IMAGE_CACHE.md)를 참고하세요.

## 모델 연구·빌드

- **[연구 개요](research/README.ko.md):** X36 → VELA → LYRA의 흐름과 평가 결과
- **[환경과 계산량](research/topics/environment.md):** 게임의 수식 모형(유한 자원 MDP), 상태 공간, 탐색 분기, Oracle 실험
- **[재현 가이드](research/reproduction/README.ko.md):** 모델 생성·학습·변환 절차
- **버전별 보고서:** VELA [v5.1](research/vela-v5.1/report-ko.md) · [v5](research/vela-v5/report-ko.md) · [v4.3](research/vela-v4.3/report-ko.md) · [v4.2](research/vela-v4.2/report-ko.md), LYRA [v2](research/lyra-v2/report-ko.md) · [v1](research/lyra-v1/report-ko.md)
- **[빌드 안내](src/policies/vela/native/README.md):** VELA 실행 파일(WASM) 빌드

## 라이선스

이 저장소의 코드와 문서는 [0BSD](LICENSE)로 제공되며, 명시된 제3자 구성 요소와 별도 라이선스·저작권 고지가 있는 부분은 해당 조건을 따릅니다. 자체 AI 모델과 직접 제작한 이미지 `81.png`·`82.png`도 출처 표기나 별도 허가 없이 상업적 사용·수정·재배포할 수 있습니다. Gemini 합성 음성에는 작성자가 보유한 권리 범위의 별도 이용 허가가 적용됩니다.

그 외 게임 이미지와 화면에서 추출한 인식 템플릿은 위 허가에서 제외됩니다. 외부 라이브러리는 각각의 라이선스와 고지를 유지해야 합니다. 자세한 적용 범위와 음성·모델 패키지의 조건은 [라이선스 안내](LICENSING.md)를 확인하세요.
