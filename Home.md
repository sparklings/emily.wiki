# Welcome to the Assistant Emily Wiki

**Assistant Emily** 는 데스크톱 옵시디언(Obsidian) 환경에 완벽하게 최적화된 엔터프라이즈급 AI 번역, 교열 및 지능형 페어 어시스턴트 플러그인입니다.

**FreeLLMAPI** 를 1순위 핵심 AI 프록시로 채택하여 전 세계 34개 이상의 무료 LLM(월 74억 토큰)을 제로 비용으로 누릴 수 있도록 설계되었으며, 오프라인 환경을 위한 로컬 Ollama 및 표준 OpenAI 호환 엔드포인트도 유연하게 지원합니다. 또한 Obsidian 고유 마크다운(OFM)의 위키링크(`[[Note]]`), 수식, 임베드, 콜아웃, 코드 블록을 100% 무손실로 안전하게 보존합니다.

---

## 📖 공식 사용자 매뉴얼 (User Manuals)

단계별로 바로 읽고 따라 할 수 있는 7부작 실전 사용자 가이드입니다.

1. **[[01-Quick-Start|제1편: 3분 빠른 시작 & 플러그인 설치 가이드]]**  
   *BRAT 및 수동 설치 방법, 사이드바 뷰 활성화, 최초 FreeLLMAPI 연결 및 번역 테스트.*
2. **[[02-AI-Providers-Setup|제2편: FreeLLMAPI 연동 및 AI 프로바이더·기기별 프로필 설정 매뉴얼]]**  
   *FreeLLMAPI(1순위 핵심 프록시), Ollama(오프라인 대안), OpenAI 호환 엔드포인트 연동 및 기기별 독립 프로필 격리.*
3. **[[03-Translation-and-Hotkeys|제3편: 스마트 마크다운 번역 & 단축키 실전 활용 매뉴얼]]**  
   *선택 영역 즉시 번역, 원문 하단 삽입(Ctrl+Shift+C), 문서 전체 스트리밍 번역 및 사이드바 실시간 동기화.*
4. **[[04-Proofreading-and-Diff-Review|제4편: 전문 AI 마크다운 교열 및 실시간 대조 검토 모달 활용 매뉴얼]]**  
   *맞춤법·문법·문맥 교열, 2단 나란히(Side-by-Side) 대조 검토 모달, 비파괴 안전 적용 및 핫키.*
5. **[[05-Video-Clipping-and-Transcripts|제5편: 유튜브 자막 및 웹 클리핑 노트 무손실 정제 매뉴얼]]**  
   *유튜브 STT 타임스탬프 문맥 결합(TOCTIME), 웹 스크랩 노이즈 제거, 5,000자 초과 스마트 청킹.*
6. **[[06-Syntax-Masking-and-Safety|제6편: 옵시디언 고유 문법(OFM) 무손실 마스킹 및 서식 보호 원리]]**  
   *OFM 토큰 보호 알고리즘, LLM 오염 방지 마스킹 파이프라인 및 자율 복구(Self-healing) 원리.*
7. **[[07-Troubleshooting|제7편: 장애 진단 및 문제 해결 가이드 (Troubleshooting & FAQ)]]**  
   *네트워크 오류(CORS/401/429), 단축키 미작동, 기기 간 설정 동기화 충돌 자가 진단 및 해결책.*

---

## 🔬 심층 기술 가이드 (Technical Guides)

* **[[FreeLLMAPI-Technical-Guide|FreeLLMAPI 아키텍처 및 연동 기술 가이드]]**  
  *34개 무료 프로바이더, 635개 엔드포인트의 통합 연동 분석 및 고가용성 장애 극복 설계.*
* **[[Markdown-Syntax-Masking-Pipeline-Technical-Guide|OFM 무손실 문법 마스킹 파이프라인 엔지니어링 가이드]]**  
  *정규식 기반 UUID 토큰 치환, 토큰 텍사노미, LLM 자율 복구 정규화 엔진의 내부 아키텍처.*

---

## 🔗 저장소 및 커뮤니티

* **[GitHub Repository](https://github.com/sparklings/emily)**
* **[Release Notes](https://github.com/sparklings/emily/releases)**
* **[Issue Tracker](https://github.com/sparklings/emily/issues)**
