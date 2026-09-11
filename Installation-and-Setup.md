# ⚙️ 설치 및 환경 설정 (Installation & Setup)

Assistant Emily 플러그인의 설치 방법과 초기 환경 설정에 대한 단계별 가이드입니다.

---

## 📋 시스템 요구사항 (System Requirements)

* **옵시디언 버전**: Obsidian **v1.7.2 이상**
* **지원 플랫폼**: **데스크톱 전용 (Desktop Only)** - Windows, macOS, Linux
  * *참고*: 고급 비동기 파일 스트리밍, Diff 뷰어 렌더링 및 모달 인터랙션을 위해 모바일 환경은 지원하지 않으며 데스크톱 환경에 완벽히 최적화되어 있습니다.

---

## 📦 플러그인 설치 방법

다음 두 가지 방법 중 선호하는 방식을 선택하여 설치할 수 있습니다.

### 1. 깃허브 릴리즈 수동 설치 (권장)

가장 확실하고 안정적인 설치 방식입니다.

1. [Assistant Emily GitHub Releases](https://github.com/sparklings/emily/releases) 페이지로 이동합니다.
2. 최신 버전 릴리즈의 Assets 목록에서 다음 **3개 파일**을 다운로드합니다:
   * **`main.js`**
   * **`manifest.json`**
   * **`styles.css`**
3. 사용 중인 옵시디언 보관함(Vault) 디렉터리로 이동하여 아래 경로에 폴더를 생성하고 다운로드한 파일들을 배치합니다:
   ```text
   <내 옵시디언 보관함 폴더>/
   └── .obsidian/
       └── plugins/
           └── assistant-emily/
               ├── main.js
               ├── manifest.json
               └── styles.css
   ```
   *(※ `.obsidian` 폴더는 숨김 폴더이므로 파일 탐색기에서 숨김 파일 표시 설정을 켜야 할 수 있습니다.)*
4. 옵시디언을 실행한 뒤, **설정(Settings) > 커뮤니티 플러그인(Community plugins)**으로 이동합니다.
5. **설치된 플러그인(Installed plugins)** 우측의 **`새로고침(Reload)`** 아이콘을 클릭합니다.
6. 목록에 나타난 **Assistant Emily** 항목의 토글을 켜서 플러그인을 활성화합니다.

---

### 2. BRAT(Beta Reviewers Auto-update Tester)을 통한 설치

옵시디언의 인기 베타 테스터 플러그인인 BRAT을 사용하면 새 버전 업데이트를 자동으로 수신할 수 있습니다.

1. 옵시디언 커뮤니티 플러그인 브라우저에서 **BRAT** 플러그인을 검색하여 설치하고 활성화합니다.
2. **설정 > BRAT** 설정 메뉴로 이동합니다.
3. **`Add Beta plugin`** 버튼을 클릭합니다.
4. 입력창에 다음 저장소 주소를 입력하고 추가합니다:
   ```text
   sparklings/emily
   ```
5. BRAT이 최신 릴리즈 파일을 자동으로 다운로드하여 설치를 완료하면, 커뮤니티 플러그인 목록에서 Assistant Emily를 활성화합니다.

---

## 🛠️ 초기 실행 및 연결 설정

1. **설정 창 열기**: 옵시디언 좌측 하단의 톱니바퀴 아이콘(설정)을 클릭한 뒤, 좌측 메뉴 하단의 **Assistant Emily** 탭을 선택합니다.
2. **AI 프로바이더 정보 입력**:
   * **API 기본 URL (API Base URL)**: 사용할 LLM의 엔드포인트를 입력합니다. (예: `https://api.openai.com/v1`, `http://localhost:11434/v1` 등)
   * **API 키 (API Key)**: 해당 서비스의 API 인증 키를 입력합니다. (로컬 Ollama/LM Studio 사용 시 임의의 텍스트 입력 가능)
   * **모델 이름 (Model Name)**: 사용할 모델 명칭을 입력합니다. (예: `gpt-4o`, `llama3`, `auto` 등)
3. **연결 테스트 실행**: **`연결 테스트`** 버튼을 눌러 정상적인 한국어 인사말 응답이 도착하는지 확인합니다.
4. **사이드바 열기**:
   * 좌측 리본 바에서 반짝이 아이콘(✨)을 클릭하거나,
   * 커맨드 팔레트(`Ctrl+P` 또는 `Cmd+P`)를 열고 **`Assistant Emily: 사이드바 열기`**를 검색하여 실행합니다.
