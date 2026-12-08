# Dify 지식베이스 vs pgvector

## 왜 옮기나 (2026-12-08)
- 앱 데이터(신청·조직·문서)가 이미 Cloud SQL PostgreSQL에 있음 → 규격 지식도 같은 DB에 두면 **SQL 한 번으로 필터+검색** 가능
  (예: std_code, 판(revision), 개정 전후, status=reviewed).
- Dify 지식베이스는 메타데이터 필터·개정 이력 관리가 제한적이고, 데이터가 Dify 안에 갇힘.
- Streamlit이 이미 Dify의 "시작 + 코드" 노드(규격 조합 7종, active_stds, 업종 프로필)를 대체함.

## 구조
```
해설 .md (정본) → build_outputs.py → chunks.jsonl / insert.sql / Dify용 txt
                                  → Cloud SQL 테이블(청크 텍스트+메타데이터+embedding vector(768))
                                  → embed_chunks.py (Vertex gemini-embedding-001)
Streamlit → 검색 함수 (코사인 유사도 + WHERE 필터) → Claude API(Sonnet 5.5) 프롬프트에 근거로 넣기
```

## pgvector 쉽게 말하면
- PostgreSQL에 "벡터(숫자 768개 묶음)" 컬럼을 추가해 주는 확장 기능.
- 질문도 같은 방식으로 벡터로 바꾼 뒤, **가장 가까운 벡터(=의미가 비슷한 청크)** 를 찾음. 연산자 `<=>` = 코사인 거리.

## 남은 일
- 검색 함수 + LLM 호출 → 그 뒤 Dify 은퇴. Dify용 txt 산출물은 이전 완료까지 비상용으로 유지.
