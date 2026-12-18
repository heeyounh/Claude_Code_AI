# gpa — 작업 진행 로그

> gpa_se 분석 작업의 단계별 로그 (공개용, 최신 항목이 맨 위).
> 포함: 결과·수치·공개 데이터셋 ID·접근·상태. 비포함: 코드·알고리즘 세부·토큰/계정·내부경로.

## 2026-12-18 16:42 KST · linux-ws · gpa_se main @ b2f8ae4

- **한 일**: gpa_se(N-glycopeptide 검색) 분석환경 구성(venv + 의존성). 인덱스 빌드 → 검색 → FDR 파이프라인 end-to-end 스모크 검증 통과. CPTAC PDAC phospho(PDC000249) 대상 full-human 인덱스 빌드 진행 중.
- **접근**: phospho(친수성) 농축 분획에 공동 농축되는 glycopeptide를 N-glyco 검색으로 동정.
- **핵심 수치**: 스모크 — 200단백질 인덱스 927,956 records(62초); ms2 1개 검색 spectrum pairs 8,599, oxonium 통과 80.7%, PSM 5,202. full 빌드 21분 경과 · 메모리 207/503GB.
- **남은 문제**: 소규모 DB 스모크라 FDR 과대평가 → full DB에서 재평가 필요. full 빌드 메모리 모니터링(가드 450GB).
- **다음 할 일(ETA)**: full 인덱스 빌드 완료 대기 → PDC000249 ms2 360개 전체 배치 검색 + NeuAc-decoy FDR.
