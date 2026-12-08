# HANDOFF — 지금 어디까지 왔나

> 매 세션 끝에 **덮어쓰기**합니다. 최종 갱신: 2026-12-08 (세션: 연속성 문서 체계 도입)

## 현재 위치 (한눈에)

- **앱(4순위)**: 허브/브랜치 앱, 신청 접수, 문서관리, 조직 R&R/RACI, 회원 SSO 준비, JoyDocs 디자인까지 완료. 최신 커밋 `a2621f5` (2026-12-08, `scripts/db.py` 1줄 수정).
- **지식(2단계)**: 조항별 해설 v2.2 완성(초안). 5개 규격 222 파일 + 개정 전 6 파일, 1,502 청크. 로컬 PG+pgvector 적재 테스트 OK. **Cloud SQL 적재·임베딩은 아직.**
- **4순위 C단계**(샘플 9개 패키지 DB 적재, 통합본 6개 분리)는 **진행 중** (2026-12-08 사용자 확인).
- **RAG 방향**: Dify 지식 → pgvector로 이전 결정. Streamlit이 Dify 시작+코드 노드는 이미 대체. 남은 것 = **pgvector 검색 함수 + LLM 호출**(5순위).

## 다음 할 일 (순서대로)

1. **KSQ9001 해설의 ⚠ 파일 검토** → `status: reviewed`로 변경 (`⚠ 확인:` 0개 확인)
2. `tools/build_outputs.py`로 9001 산출물 다시 생성
3. Cloud SQL에 `해설초안양식/commentary_schema.sql` 실행 → `pgvector/KSQ9001_2015_insert.sql` 적재 (DBeaver 또는 psql, Proxy 켠 상태)
4. `gcloud auth application-default login` 후 `python tools/embed_chunks.py --limit 5`로 시험 임베딩 → 전체
5. Streamlit에 **pgvector 검색 함수** 추가 (조건: `valid AND status='reviewed' AND embedding IS NOT NULL`, std_code 필터)
6. **Claude API**(Sonnet 5.5, `claude-sonnet-5-5`) 호출 연결 → 5순위 체인 첫 단계(프로세스맵) 시험. 키는 `.env`의 `ANTHROPIC_API_KEY`(이름 추정)
7. 나머지 규격(14001/45001/9000/10013) 검토·적재 → Dify 은퇴

## 열린 질문 (사용자 확인 필요)

(해결됨 2026-12-08: 5순위 LLM = Claude / 4순위 C = 진행 중 / 로컬 경로 `C:\class2605\projects\ims-catalog-app` 확인)


- [ ] 한글SDK 라이선스가 서버 자동화용인지 (데모=개인용이면 서버 사용 불가) / Windows 서버 필요 여부
- [ ] 표준협회 라이선스 문의 메일 발송 주소
- [ ] 저장소 루트의 `app_old*.py`, `branch_app_old*.py` 정리 여부

## 주의

- `streamlit/공통_0총괄표(…).txt`와 `App_1제작(단계별)_초기.hwpx`에 API 키·비밀번호 힌트가 평문으로 있습니다. 이 파일들은 GitHub·claude.ai 지식에 올리지 마세요.
- `ISO/Biz model/streamlit/ims-catalog-app`은 옛 사본(2026-08). 정본은 GitHub.
