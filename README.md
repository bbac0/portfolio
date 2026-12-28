# 임지은 포트폴리오

문제에 맞는 방법을 고르고, 숫자로 검증하는 AI 개발자 입니다.

📄 [포트폴리오 PDF 보기](portfolio.pdf)

## 논문

- **A Multimodal LLM Framework with Retrieval-Augmented Guideline Context for Web UI/UX Inspection: An Evaluation on Synthetic Testbeds**
  Applied Sciences (MDPI, SCIE) 2026, 16(23), 11951 · **제1저자** · [DOI 10.3390/app162311951](https://doi.org/10.3390/app162311951)
- **YOLOv8과 SAM을 결합한 단일 이미지 기반 음식 칼로리 추정 방법**
  KSC 2026 포스터 발표 · **제1저자**
- **YOLOv8과 SAM 점 프롬프트를 이용한 다중 조각 음식의 면적 추정 및 칼로리 산출**
  투고 예정

## 프로젝트

### LinkUp · 웹 UI/UX 가이드라인 자동 검수
멀티모달 LLM이 화면과 HTML을 함께 보고, 정부 UI/UX 가이드라인을 RAG로 검색해 결함과 근거 조항을 보고합니다.
- 200페이지 테스트베드에서 **MCC 0.87**, 의미 기반 채점과 사람 판정 일치도 **κ 0.978**
- 규칙 기반 도구(axe-core)가 기본 설정에서 놓친 모바일 레이아웃 결함 탐지
- 실험으로 RAG의 한계가 **검색 단계**에 있을 가능성을 확인
- Python · FastAPI · Playwright · LangChain · ChromaDB · Gemini · [코드](https://github.com/bbac0/web-uiux-inspection-rag)

### 음식 칼로리 추정 · YOLOv8 + SAM + RAG 코칭
사진 한 장으로 음식 칼로리를 추정하고, 식전·식후를 비교해 섭취량을 계산한 뒤 가이드라인 기반으로 코칭합니다.
- 흩어진 음식에서 SAM 박스 프롬프트가 실패하는 문제를 찾고 **격자 점 프롬프트 + 필터링**으로 개선
- 면적 오차 **49.1% → 3.5%**, IoU **0.433 → 0.943**
- PyTorch · YOLOv8 · SAM · OpenCV · FastAPI · LangChain · Gemini (코드 비공개)

### 소셜 캘린더 앱 · Flutter + Supabase
친구와 공동 목표를 공유하고 인증 사진에 반응하는 캘린더 앱의 인증 보안과 DB 로직을 맡았습니다.
- Supabase RLS로 사용자별 데이터 접근 제어
- Flutter · Supabase · PostgreSQL

## 자격증

정보처리기사 · 토익 스피킹 IM2

## Contact

- Email: reb1132@naver.com
- GitHub: [bbac0](https://github.com/bbac0)
