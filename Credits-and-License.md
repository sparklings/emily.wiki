# 💖 오픈소스 프로젝트 크레딧 및 감사의 글 (Acknowledgements & Open Source Credits)

Assistant Emily는 전 세계 수많은 개발자와 오픈소스 커뮤니티의 탁월한 연구, 도구, 헌신적인 기여 덕분에 완성될 수 있었습니다. 본 프로젝트에 직간접적으로 영감과 힘이 되어준 소중한 프로젝트들에 깊은 감사를 전합니다.

---

## 🏛️ 주요 오픈소스 프로젝트 크레딧

### 1. Obsidian Team & Obsidian API
* **공식 웹사이트**: [obsidian.md](https://obsidian.md)
* **GitHub Repository**: [obsidianmd/obsidian-api](https://github.com/obsidianmd/obsidian-api)
* 개인의 지식 관리와 제2의 뇌(Second Brain) 생태계를 혁신적으로 발전시켜 온 Obsidian 개발팀에 무한한 감사를 표합니다.
* 웹 표준 기술과 강력한 플러그인 아키텍처(`WorkspaceLeaf`, `MarkdownView`, `requestUrl`, 세밀한 CSS 디자인 토큰) 덕분에 옵시디언 데스크톱 환경과 네이티브 수준으로 밀착되는 고품질 AI 페어 어시스턴트를 구현할 수 있었습니다.

### 2. FreeLLMAPI & 오픈 모델 생태계
* **GitHub Repository**: [tashfeenahmed/freellmapi](https://github.com/tashfeenahmed/freellmapi)
* 누구나 자유롭고 부담 없이 인공지능의 혜택을 누릴 수 있도록 길을 열어준 FreeLLMAPI 및 OpenAI 호환 오픈 API 생태계의 모든 기여자분들께 깊이 감사드립니다.
* 복잡하고 폐쇄적인 독점 벤더 의존성을 탈피하여, 표준 인터페이스를 통해 다양한 로컬 모델과 프록시 백엔드를 유연하게 통합할 수 있는 튼튼한 발판이 되었습니다.

### 3. Pi Agent Architecture & Research
* **GitHub Repository**: [earendil-works/pi](https://github.com/earendil-works/pi)
* Assistant Emily의 코드베이스는 외부 대형 에이전트 라이브러리 대신, 옵시디언 샌드박스 환경에 최적화된 **독립형 맞춤 클라이언트(`LLMProxyClient`)와 전용 파이프라인 엔진**으로 직접 구현되었습니다.
* 외부 거대 SDK를 직접 번들링하지 않고 가볍고 민첩한 커스텀 엔진을 구현하는 과정에서, 에이전트 상태 관리, 컨텍스트 주입, 프롬프트 엔지니어링 및 도구 연계 워크플로우를 설계하는 데 있어 **Pi Agent (pi agent sdk)** 프로젝트가 제시한 선구적인 에이전트 아키텍처와 연구 아이디어로부터 커다란 기술적 영감과 통찰을 얻었습니다.

### 4. 핵심 도구 및 라이브러리
* **[TypeScript](https://www.typescriptlang.org/)** ([microsoft/TypeScript](https://github.com/microsoft/TypeScript)): 복잡한 비동기 문서 처리 및 마크다운 AST 파이프라인을 엄격하고 결함 없이 유지해 준 개발 언어.
* **[esbuild](https://esbuild.github.io/)** ([evanw/esbuild](https://github.com/evanw/esbuild)): 초고속 번들링과 트리 셰이킹으로 배포 번들 용량을 극대화해 준 고성능 빌더.
* **[builtin-modules](https://github.com/sindresorhus/builtin-modules)**: Node.js 런타임 내장 모듈 의존성을 옵시디언 데스크톱 환경과 안전하게 조화시킬 수 있도록 기여.

---

## 📄 라이선스 (License)

Assistant Emily는 **MIT 라이선스**에 따라 배포되는 자유 소프트웨어입니다. 누구나 자유롭게 사용, 연구, 수정 및 재배포할 수 있습니다.

```text
MIT License

Copyright (c) 2026 SUNGWON PARK (https://github.com/sparklings)

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

---

## 🤝 기여 및 커뮤니티 (Contributing)

* **버그 제보 및 기능 제안**: [GitHub Issues](https://github.com/sparklings/emily/issues)를 통해 의견을 남겨주시면 지속적으로 개선해 나가겠습니다.
* **풀 리퀘스트 (PR)**: 새로운 기능 제안이나 버그 수정 PR 기여를 언제나 환영합니다.
