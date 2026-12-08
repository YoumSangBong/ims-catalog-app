# CLAUDE.md — 경영시스템 문서 플랫폼 (JoyDocs / ims-catalog-app)

> 새 Claude 세션은 이 파일을 먼저 읽고, 이어서 `docs/HANDOFF.md`를 읽은 뒤 작업을 시작합니다.
> 최종 갱신: 2026-12-08

## 1. 이 프로젝트는 무엇인가

ISO 9001(품질, q) / 14001(환경, e) / 45001(안전보건, hs) 인증용 **경영시스템 문서(매뉴얼·절차서·양식·지침서)를
고객사 업종에 맞춰 자동 생성·보관·발행**하는 플랫폼입니다.

- 고객이 회사명 + 규격 조합 + 업종(IAF 코드)을 고르면 → 업종 프로필 + 규격 해설(RAG) + 샘플 문서를 바탕으로
  LLM이 프로세스맵 → 업무절차 → 책임과 권한 → 목적/적용범위/용어를 만들고 → 한글(HWPX) 문서로 출력합니다.
- 브랜드(가칭): JoyDocs / 아이소독스(ISODocs). 운영자용 **허브 앱**(`app.py`, 8501)과 고객용 **브랜치 앱**(`branch_app.py`, 8502).
- 개발자: 풀스택 부트캠프 수료, 현업 경험 없음 → **설명은 쉽게, 단계별로, 한국어로.**

## 2. 기술 스택

| 영역 | 사용 | 비고 |
|---|---|---|
| 앱 | Python + Streamlit (Python 3.14, venv) | AppSheet는 유연성 부족으로 포기 |
| DB | Google Cloud SQL PostgreSQL `ims-doc-instance` (asia-northeast3, DB `ims_docs`) | DBeaver로 관리, 접속은 Cloud SQL Auth Proxy(127.0.0.1:5432) |
| 파일 | GCS 버킷 (`.env`의 `GCS_BUCKET_NAME`), 서비스계정 `ims-doc-storage-sa` | 경로 규칙 `scripts/storage_paths.py` |
| RAG | **pgvector (Cloud SQL)** ← Dify 지식베이스에서 이전 중 | 임베딩 Vertex `gemini-embedding-001` 768차원 (미실행) |
| 워크플로우 | Dify (시작+코드 노드는 Streamlit이 이미 대체) | pgvector 검색 + LLM 호출 완성 후 Dify 은퇴 예정 |
| 출력 | 한글(HWPX) 우선 — `pyhwpx`, 한글SDK(Windows 전용) / Documint(PDF, 양식 디자인) | Word(docxtpl)는 나중 |
| 코드 관리 | VS Code + GitHub `YoumSangBong/ims-catalog-app` + Claude | 노트북 2대(메인/서브) 번갈아 사용 |

## 3. 절대 규칙 (어기면 안 됨)

1. **비밀정보 금지** — `.env`, `secrets/gcs-key.json`, DB 비밀번호, Documint/Dify API 키를 코드·문서·커밋·채팅에 쓰지 않는다.
2. **KS 저작권** — 규격 원문(문장·표·그림)을 DB·RAG·문서에 넣지 않는다. RAG 원천은 **자체 작성 조항별 해설 .md**뿐. (`docs/notes/ks-저작권.md`)
3. **ISO 9001:2026 / 14001:2026 미반영** — 해설·청크·iso_revision 어디에도 넣지 않는다. 나중에 "신판 일괄 처리"로 별도 세트를 만든다.
4. **해설 작성 규칙** — `GCS_pgvector/해설초안양식/01_작성규칙_가이드.md` + Claude 스킬 `iso-commentary-pgvector`를 따른다.
   적재는 `status=reviewed` 이고 `⚠ 확인:` 표시가 0개인 파일만.
5. **std_code 7종** — `q, e, hs, qe, qhs, ehs, qehs`. 지원규격 ISO 9000·10013은 7종 모두에 적용.
   머리말·개요·1~3절은 모든 규격에 필수.
6. **기존 코드·데이터 수정은 요청받았을 때만.** 마이그레이션 스크립트는 번호순(`scripts/NN_*.py`), 멱등(재실행 안전)하게.
7. **확인 안 된 내용은 "추정"이라고 표시**한다. 결정이 바뀌면 `docs/DECISIONS.md`에 새 항목을 쓰고 옛 항목은 지우지 말고 `[대체됨]` 표시.

## 4. 어디에 무엇이 있나

| 무엇 | 위치 |
|---|---|
| 앱 코드 (정본) | GitHub `YoumSangBong/ims-catalog-app` (로컬 예: `C:\class2605\projects\ims-catalog-app` — 추정) |
| 앱 화면 | `app.py`(허브: 기준정보/템플릿/신청접수/고객·발행/문서관리/양식실적/사용자), `branch_app.py`(고객) |
| DB 스키마 | `schema/dify_platform_schema.sql` + `scripts/05~15_migrate_*.py` |
| 허브/브랜치 설계 | `docs/hub_branch_design.md` |
| 규격 해설 v2.2 (RAG 원천) | 구글드라이브 `ISO/Biz model/GCS_pgvector/` — `해설_v2.2/`(228 md), `pgvector/`(jsonl·insert.sql·Dify txt), `해설초안양식/`, `tools/`, `README.md` |
| 옛 Dify 청킹 자료 | `ISO/Biz model/Dify_knowledge/` (규격서_청킹_가이드.md, 규격 전체 txt — 원문 포함, 비공개 참고용) |
| 개발 이력 문서 (hwpx) | `ISO/Biz model/streamlit/` — `App_1제작(단계별)_초기`, `App_2제작_보완및1-3순위 claude순서`, `App_3 4순위`, `공통_0총괄표(…).txt` |
| 샘플 문서 패키지 | `ISO/Biz model/streamlit/샘플통합본`, `샘플개별본` (9개 패키지) |
| 노트북 운용 메모 | `ISO/Biz model/앱_기본정보.hwpx` → 요약 `docs/notes/노트북-동기화.md` |
| 로드맵·결정·인계 | `docs/ROADMAP.md`, `docs/DECISIONS.md`, `docs/HANDOFF.md`, `docs/BACKLOG.md`, `docs/notes/` |

> 주의: `ISO/Biz model/streamlit/ims-catalog-app`은 2026-08 무렵의 **옛 사본**입니다. 정본은 GitHub.

## 5. 세션 시작 / 종료 (자세히: `docs/README.md`)

**시작:** ① GitHub Pull + 구글드라이브 동기화 확인 → ② Claude에게 `CLAUDE.md`와 `docs/HANDOFF.md`를 읽게 함 →
③ 오늘 할 일 1~3개를 HANDOFF의 "다음 할 일"에서 고름.

**종료:** ① Claude에게 "HANDOFF 갱신해줘" → `docs/HANDOFF.md` 덮어쓰기, 새 결정은 `DECISIONS.md`에 추가,
떠오른 아이디어는 `BACKLOG.md` → ② Commit → Sync Changes → ③ claude.ai 프로젝트 지식에 바뀐 파일 다시 올리기.
