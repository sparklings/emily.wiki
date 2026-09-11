# 💡 FAQ 및 트러블슈팅 (FAQ & Troubleshooting)

Assistant Emily를 사용하면서 자주 마주칠 수 있는 질문과 문제 해결 방법입니다.

---

## ❓ 자주 묻는 질문 (FAQ)

### Q1. "연결 테스트" 클릭 시 오류가 발생합니다.
* **원인 1: API 엔드포인트 URL 끝에 `/v1` 누락**
  * OpenAI 호환 규격 서버들은 대부분 URL 끝에 `/v1` 경로가 필요합니다.
  * ❌ `https://api.openai.com`
  * ⭕ `https://api.openai.com/v1`
* **원인 2: API 키 만료 또는 크레딧 부족**
  * 서비스 제공자(OpenAI, OpenRouter 등)의 대시보드에서 잔여 크레딧이 남아 있는지, API Key가 유효한지 확인하십시오.
* **원인 3: 모델 이름 불일치**
  * 해당 제공자 계정에서 사용 권한이 부여된 모델 명칭인지 확인하십시오. (예: `gpt-4o`, `auto`)

### Q2. 로컬 Ollama를 연동하려는데 연결되지 않습니다.
* **확인 1**: 터미널에서 `ollama run llama3` 등을 실행하여 Ollama 서비스가 정상 구동 중인지 확인합니다.
* **확인 2**: 웹 브라우저에서 `http://localhost:11434`에 접속했을 때 "Ollama is running" 문구가 뜨는지 확인합니다.
* **확인 3**: Assistant Emily 설정에서 Base URL을 `http://localhost:11434/v1`로 지정했는지 확인합니다.
* **확인 4**: 크로스 오리진(CORS) 차단이 발생하는 경우 환경변수를 설정합니다:
  * **Windows (PowerShell)**: `[Environment]::SetEnvironmentVariable("OLLAMA_ORIGINS", "*", "User")`
  * **macOS/Linux**: `launchctl setenv OLLAMA_ORIGINS "*"` 또는 systemd 서비스 설정에 `Environment="OLLAMA_ORIGINS=*"` 추가 후 Ollama 재시작.

### Q3. 마크다운 내부 링크(`[[Note]]`)나 LaTeX 수식이 번역 후 깨지지 않나요?
* 안심하셔도 좋습니다. Assistant Emily는 **문법 마스킹 파이프라인(Syntax Masking Pipeline)**을 내장하고 있습니다.
* LLM에게 문장을 전달하기 전에 위키링크, LaTeX 수식(`$...$`), 태그, 콜아웃 헤더, 코드 블록을 고유 UUID 토큰으로 치환하여 마스킹하고, 번역 및 교열이 완료된 후 원형 그대로 복원하므로 서식이 전혀 훼손되지 않습니다.

### Q4. 긴 학술 논문이나 기술 문서를 번역할 때 응답이 잘리지 않나요?
* Assistant Emily는 **1,600자 안전 스마트 청킹(Smart Chunking)** 알고리즘을 사용합니다.
* 문서의 H1~H3 헤딩과 단락 경계를 자동으로 인식하여 안전한 크기로 쪼개어 번역한 뒤 하나로 완벽하게 결합합니다.
* 프로바이더 1과 2가 모두 등록되어 있다면 **`대용량 문서 청크 분산 처리`** 옵션을 활성화하여 번역 소요 시간을 절반으로 단축할 수 있습니다.

### Q5. 이전 작업 결과를 다시 볼 수 있나요? 이때 추가 토큰이 소모되나요?
* 사이드바 하단의 **세션 이력 카드(Session History)**를 클릭하면 과거 작업 내용을 언제든지 다시 열 수 있습니다.
* 이 작업은 로컬 캐시 메모리에 보관된 세션 데이터를 기반으로 하므로, **추가 LLM API 호출이나 토큰 소모가 일체 발생하지 않는 완전한 제로 토큰(Zero-Token)** 동작입니다.

---

## ⌨️ 편리한 단축키 안내

* **`Ctrl + Enter` (macOS: `Cmd + Enter`)**:
  * 사이드바 프롬프트 입력창에서 즉시 실행
  * Diff 대조 검토 모달에서 즉시 **`문서에 적용`** 실행
* **`ArrowLeft` / `ArrowRight` (좌우 방향키)**:
  * 설정 탭 내에서 프로바이더 1 ↔ 프로바이더 2 탭 즉시 전환
* **`Esc`**:
  * 작업 검토 창 닫기 (실수로 닫히는 것을 방지하는 흔들림 보호 애니메이션 내장)
