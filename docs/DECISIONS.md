# DECISIONS — 결정 기록

> 규칙: 새 결정은 **맨 아래가 아니라 날짜순으로** 추가. 바뀐 결정은 지우지 말고 제목 앞에 `[대체됨 → YYYY-MM-DD]`를 붙입니다.
> 날짜가 정확하지 않은 것은 `(추정)`.

## 2026-07 무렵 (추정) — 앱 운용 대전제
- 워크플로우 Dify, 코딩 VS Code/GitHub/Claude, DB Cloud SQL PostgreSQL + DBeaver.
- 양식 자동화 디자인 Documint, 출력은 한글SDK. Word는 한글 완성 후.

## [대체됨 → 2026-08] AppSheet로 운영 앱 제작
- 대체: 양식 컬럼 DB화 유연성 부족 → **Streamlit**으로 변경.

## [대체됨 → 2026-08] HWP 출력은 인라인AI
- 대체: API 미오픈 → **한글SDK**. (Documint는 PDF 전용)

## 2026-08 — 8개 요구사항 + 1~6순위 로드맵 확정
- `ROADMAP.md` 상단 참고.

## 2026-08 — 통합규격 처리
- 통합규격(qe, qhs, ehs, qehs)별 테이블을 만들지 않는다. `application.std_code_normalized`(예 "qehs") + `active_stds`(["q","e","hs"]) 저장,
  `doc_type`은 소속 개별 규격만 등록 → 교집합으로 문서 목록 산출.

## 2026-08-17/18 — DB 스키마 5영역
- 기준정보 / 신청 건 / 조직도 / 절차서 생성 결과 / 문서 보관. 기존 v0.2 process_step 계열 유지.

## 2026-08 — Dify 역할 분할
- 카드 선택(프로필·조직도) UI는 Dify로 불가 → Streamlit. 통합본/개별본/내용본 보관 로직도 Streamlit 쪽.

## 2026-08 — 문서번호 규칙 (총괄표)
- 같은 조항 코드가 이미 쓰이면 문서번호 뒤 `(일련번호)`.
- HS 전용 절차서 `HS-N`, E와 HS 공통 절차서 `EHS-N`.

## 2026-09-13 — 문서관리 화면 6차 재설계
- GCS 6분류(통합본/매뉴얼·절차서/내용본/양식/지침서/지침서 내용본), 경로 `{std_code}/{project_no}/{category}/{doc_type_code}_rev{n}.{fmt}`.

## 2026-09-18 — 규격 개정판 지원 구조
- 새 개정판은 대문자 코드(Q, E). 개정은 기존 프로젝트 수정이 아니라 **새 프로젝트 등록**(`superseded_application_id`로 연결).
- 2026년판 규격 지식(RAG) 추가는 보류.

## 2026-10-27 — 허브/브랜치 체제
- 허브 앱(운영자) / 브랜치 앱(고객). 고객 3유형 simple / branch / local_branch. 발행 + 다운로드 키(sha256).
- `revision_no`를 낙관적 잠금 토큰으로 사용. 상세 `docs/hub_branch_design.md`.

## 2026-10-29 — 신청 접수: "입력은 고객, 생성은 운영자"

## 2026-12-08 — RAG를 Dify 지식에서 pgvector(Cloud SQL)로 이전
- 청크 텍스트 + 메타데이터 + 벡터를 한 테이블에. 임베딩 Vertex `gemini-embedding-001` 768차원, 사용자 PC에서 gcloud ADC로 실행.

## [대체됨 → 2026-12-08] 원본 규격 txt를 GCS에 두고 재청킹
- 대체: 아래 KS 저작권 결정.

## 2026-12-08 — RAG 원천 = 자체 조항별 해설 (원문 금지)
- KS 원문은 열람 전용·상업 이용 불가 → 원문 문장·표·그림 넣지 않음.
- 해설 템플릿 A(요구규격 7섹션) / B(지원규격 6) / C(도입부 6). 규칙 `01_작성규칙_가이드.md`, 스킬 `iso-commentary-pgvector`.
- 구매한 원문은 GCS에 비공개 참고용으로만 둘 수 있음. 표준협회 라이선스 문의 메일 초안 작성(주소 미확보).

## 2026-12-08 — 해설 범위·코드
- std_code 7종 `q,e,hs,qe,qhs,ehs,qehs`. 지원규격 ISO 9000/10013은 7종 전부 적용.
- 머리말·개요·1~3절은 모든 규격 필수.
- 개정 전후 추적: `iso_revision` 레지스트리, 개정 전 파일은 `history/`(valid=false).

## 2026-12-08 — ISO 9001:2026 / 14001:2026 미반영
- 해설·청크·레지스트리·머리말 어디에도 넣지 않음. 나중에 신판 pgvector 세트 일괄 생성 + 플랫폼 문서 개정 프로세스로 처리.
- (참고: 앱의 standard 테이블 Q/E 구조는 그대로 둠 — 데이터만 미반영)

## 2026-12-08 — 다음 진행 순서
- 9001 ⚠ 파일 검토 → Cloud SQL 적재 → 임베딩 → 검색 함수 → LLM 호출(5순위) → Dify 은퇴 → 6순위 Documint/한글SDK.

## 2026-12-08 — 세션 연속성 문서 체계 도입
- `CLAUDE.md` + `docs/{HANDOFF,ROADMAP,DECISIONS,BACKLOG}.md` + `docs/notes/`. 세션 시작·종료 루틴은 `docs/README.md`.
