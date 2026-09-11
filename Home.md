# Assistant Emily

<p align="center">
  <strong>옵시디언 마크다운 지능형 무손실 교열 · 맥락 인식 전문 번역 AI 페어 어시스턴트 플러그인</strong><br>
  Intelligent Markdown Proofreading & Translation Specialized AI Pair-Assistant for Obsidian
</p>

<p align="center">
  <a href="https://github.com/sparklings/emily/releases"><img src="https://img.shields.io/badge/version-1.0.13-blue.svg?style=flat-square" alt="Version"></a>
  <a href="https://obsidian.md"><img src="https://img.shields.io/badge/Obsidian-v1.7.2+-purple.svg?style=flat-square" alt="Obsidian"></a>
  <a href="https://github.com/sparklings/emily/blob/main/LICENSE"><img src="https://img.shields.io/badge/license-MIT-green.svg?style=flat-square" alt="License"></a>
  <a href="Detailed-Features"><img src="https://img.shields.io/badge/TypeScript-Strict%20Mode-blue.svg?style=flat-square" alt="TypeScript"></a>
  <a href="Security-and-Privacy"><img src="https://img.shields.io/badge/Privacy-100%25%20Local%2FDirect-success.svg?style=flat-square" alt="Privacy"></a>
  <a href="Installation-and-Setup"><img src="https://img.shields.io/badge/Platform-Desktop%20Only-orange.svg?style=flat-square" alt="Desktop Only"></a>
</p>

---

## 🌟 개요 (Overview)

**Assistant Emily**는 옵시디언(Obsidian) 환경에서 학술 연구, 기술 문서 작성, 지식 정리 및 번역 작업을 수행하는 사용자를 위해 설계된 **데스크톱 전용 지능형 AI 페어 어시스턴트 플러그인**입니다.

기존의 일반적인 AI 도구들은 마크다운 문서를 처리할 때 YAML 프론트매터, 옵시디언 위키링크(`[[노트명]]`), 태그(`#tag`), 수식(`$...$`), 콜아웃 블록(`> [!note]`) 등을 훼손하거나 변형시키는 고질적인 문제를 안고 있습니다. Assistant Emily는 이러한 문제를 극복하기 위해 **독자적인 문법 마스킹 파이프라인(Syntax Masking Pipeline)**을 기반으로 개발되었습니다.

### 💎 핵심 가치 (Core Values)

* **100% 무손실 서식 보존 (Lossless Preservation)**: 원본 문서의 고유한 메타데이터와 옵시디언 문법을 완벽히 보호한 상태에서 정밀한 교열과 번역을 수행합니다.
* **학술 및 전문 문서 최적화 (Academic & Technical Optimization)**:
  * 대용량 문서를 헤딩 및 문단 기준으로 1,600자 안전 분할하는 **스마트 청킹(Smart Chunking)**
  * 원문 문단 아래에 번역 문단을 배치하는 **1:1 문단 대조 병렬 번역(Bilingual Alignment)**
  * 프로그래밍 코드 블록 내부의 로직은 보존하고 주석만 번역하는 **코드 주석 전용 번역**
* **로컬 AI & 프라이버시 존중 (Privacy-First & Hybrid AI)**:
  * 공식 OpenAI API뿐만 아니라 `FreeLLMAPI`, 로컬 Ollama, LM Studio, vLLM, OpenRouter, Groq 등 모든 OpenAI 호환 엔드포인트를 폭넓게 지원합니다.
  * 중계 서버나 외부 분석기 없는 100% 직접 통신을 보장합니다.

---

## 🔄 작동 아키텍처 (Processing Pipeline)

```mermaid
flowchart LR
    A[옵시디언 활성 노트] --> B[문법 마스킹 파이프라인<br>위키링크 / 수식 / 태그 UUID 보호]
    B --> C[듀얼 AI 프로바이더 엔드포인트<br>OpenAI / Ollama / LM Studio 등]
    C --> D[언마스킹 & 시퀀스 정렬 엔진<br>Needleman-Wunsch 1:1 매칭]
    D --> E[대화형 Diff 검토 모달<br>체크박스 선택 적용 & 위치 점프]
    E --> F[옵시디언 보관함 안전 반영]
```

---

## 📖 위키 가이드 목차 (Wiki Navigation)

| 가이드 문서 | 주요 내용 |
| :--- | :--- |
| **[🚀 상세 기능 (Detailed Features)](Detailed-Features)** | 무손실 교열, 3대 번역 모드, 타이포그래피 정규화, 대화형 Diff, 듀얼 프로바이더, 실시간 취소 |
| **[⚙️ 설치 및 설정 (Installation & Setup)](Installation-and-Setup)** | GitHub 릴리즈 수동 설치, BRAT 간편 설치, 데스크톱 요구사항 |
| **[🤖 AI 프로바이더 가이드 (AI Providers Guide)](AI-Providers-Guide)** | 탭 UI 설정, 동시 헬스체크, 무중단 자동 Failover, 짝/홀수 청크 분산 처리, 백엔드별 레시피 |
| **[💡 FAQ 및 트러블슈팅 (FAQ & Troubleshooting)](Troubleshooting-and-FAQ)** | 연결 테스트 실패 점검, Ollama 설정법, 단축키 활용, 대용량 번역 팁 |
| **[🔒 보안 및 프라이버시 (Security & Privacy)](Security-and-Privacy)** | 네트워크 직접 통신 고지, 볼트 접근 범위 제한, 제로 텔레메트리, 완전 무료/광고 배제 정책 |
| **[💖 크레딧 및 라이선스 (Credits & License)](Credits-and-License)** | Obsidian, FreeLLMAPI, Pi Agent 등 오픈소스 커뮤니티 크레딧 및 MIT 라이선스 |

---

## ⚡ 빠른 시작 (Quick Start)

1. [설치 가이드](Installation-and-Setup)를 참고하여 플러그인을 활성화합니다.
2. **설정 > Assistant Emily**에서 사용할 AI 프로바이더(`API Base URL`, `API Key`, `Model Name`)를 입력하고 **`연결 테스트`**를 수행합니다.
3. 옵시디언 리본 아이콘(반짝이 모양 ✨) 또는 커맨드 팔레트(`Ctrl+P` / `Cmd+P` > `Assistant Emily`)를 통해 사이드바 패널을 엽니다.
4. 교열할 노트를 열고 **`무손실 마크다운 교열`** 또는 **`맥락 인식 번역`** 버튼을 클릭하여 실행합니다.
5. 결과 검토 모달에서 변경 사항을 확인한 후 **`문서에 적용`**을 클릭하면 안전하게 반영됩니다.
