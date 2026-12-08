# 출력 도구: 한글SDK · Documint · docxtpl

| 도구 | 출력 | 쓰임 | 리스크 |
|---|---|---|---|
| 한글SDK (한컴) | HWP/HWPX | 최종 문서·양식 생성 | **Windows 전용**. 데모가 개인 PC용이면 서버 자동화 불가(라이선스 티어 확인 필요). Cloud Run(리눅스)과 별도로 Windows 서버 필요 |
| pyhwpx | HWPX | 현재 앱의 분리/병합(`hwp_split.py`, `hwp_merge.py`) | 한글 프로그램 설치 PC에서 동작 (추정) |
| Documint | **PDF만** | 양식 4패턴 템플릿 + 필드 배열 반복요소 | DOCX/HWP 불가 |
| docxtpl | DOCX | Word 확장 단계 | 한글 완성 후 |

- 양식 4패턴: `register_log`(대장), `single_report`(보고서), `checklist`, `nested_evaluation`.
- 아이디어: 패턴별 범용 템플릿 1개씩만 디자인 → `form_field` 배열만 넘겨 자동 렌더링.
