# gpa — 작업 진행 로그

> gpa_se 분석 작업의 단계별 로그 (공개용). 로그 항목은 최신이 맨 위.
> 포함: 결과·수치·공개 데이터셋 ID·접근·상태. 비포함: 코드·알고리즘 세부·토큰/계정·내부경로.

---

## 전체 요약 (2026-12-18 기준)

**목표**: phospho(친수성) 농축 분획에 공동 농축되는 glycopeptide를 gpa_se(N-glycopeptide 검색엔진)로 동정. proteome 비교는 논문 수치 사용.

**데이터 (CPTAC PDAC, PDC)**
- **PDC000249** — Phosphoproteome (TMT10): raw 360개 다운로드 ✅ → mzML 360 → ms1/ms2 360 변환 ✅ (실패 0). 분석 대상.
- **PDC000527** — Serum Glycoproteome (label-free): raw 118개 다운로드 ✅ (변환 대기).
- **PDC000248** — Global Proteome: 다운로드 중단(논문 수치 사용).

**변환 파이프라인**: raw→mzML (ProteoWizard msconvert) → ms1/ms2 (자체 추출기). PDC000249 전량 완료(360/360).

**gpa_se 분석 환경**: 워크스테이션에 venv + 의존성 구성. 인덱스 빌드 → 검색 → NeuAc-decoy FDR 파이프라인 end-to-end **스모크 검증 통과**. 현재 full-human 인덱스 빌드 진행 중.

---

## 로그

### 2026-12-18 16:52 KST · linux-ws · gpa_se main @ b2f8ae4

- **한 일**: 검색 DB를 full-human 대신 **proteome에서 동정된 단백질로 한정**하도록 전환(중단 후 재빌드). 이번 연구는 **N-glycosylation만** focus.
- **핵심 수치**: proteome 동정 gene 10,518 → FASTA 단백질 10,545개로 한정(전체 20,411의 51%, gene 매칭 10,443). N-glyco 인덱스 재빌드 시작.
- **남은 문제**: 한정 DB 빌드 메모리/시간 확인 중.
- **다음 할 일(ETA)**: 한정 인덱스 빌드 완료 → PDC000249 ms2 360개 전체 검색 + FDR.

### 2026-12-18 16:42 KST · linux-ws · gpa_se main @ b2f8ae4

- **한 일**: 분석환경 구성(venv + 의존성). 파이프라인 end-to-end 스모크 검증 통과. PDC000249 대상 full-human 인덱스 빌드 진행 중.
- **핵심 수치**: 스모크 — 200단백질 인덱스 927,956 records(62초); ms2 1개 검색 spectrum pairs 8,599, oxonium 통과 80.7%, PSM 5,202. full 빌드 ~21분 경과 · 메모리 207/503GB.
- **남은 문제**: 소규모 DB 스모크라 FDR 과대평가 → full DB에서 재평가 필요. full 빌드 메모리 모니터링(가드 450GB).
- **다음 할 일(ETA)**: full 인덱스 빌드 완료 → PDC000249 ms2 360개 전체 배치 검색 + FDR.
