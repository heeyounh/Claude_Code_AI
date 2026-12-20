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

### 2026-12-20 12:37 KST · linux-ws · gpa_se v1.1-rc5 @ 6248795 + 로컬 수정(미커밋) (Fuc 2개 오동정 수정 시험, TMT set 1개)

- **한 일**: 1 Da 차이 동정과 근거가 약한 Fuc 2개 조성을 걸러내도록 엔진에 옵션 추가. 테스트 385 passed, 옵션을 끄면 기존 출력과 동일(런 1개 확인). TMT set 1개(12분획)로 전후 비교.
- **핵심 수치** (GSM FDR 5%, peptide confirmed): 9,483 → 11,753 GSM, 3,340 → 3,784 glycopeptide, 347 → 398 단백질. entrapment 추정 5.3% → 4.7%. Fuc 2개 조성은 1,002 → 517 GSM.
- **남은 문제**: 전체 결과는 아직 수정 전 조건.
- **다음 할 일**: 같은 조건으로 360개 런 재검색 여부 결정.

### 2026-12-20 11:35 KST · linux-ws · PDC000249 최종 목록 (NeuAc/Fuc 진단 이온 확인)

- **한 일**: 최종 305,537 GSM 전부의 원본 MS2에서 NeuAc·Fuc 진단 이온 존재 여부를 확인.
- **핵심 수치**: NeuAc 포함 GSM 279,900개 중 m/z 657 검출 87.2%(NeuAc 없는 GSM 11.8%), 274/292/657 중 하나 이상 100%. Fuc 포함 GSM 178,705개 중 512 67.5%, 803 2.4%, core-Fuc 이온(펩타이드+HexNAc+Fuc) 75.4%(Fuc 없는 GSM 9.7%). glycopeptide 종류 기준 657 검출 14,674/15,785(93.0%), Fuc 근거 11,509/12,591(91.4%).
- **남은 문제**: precursor가 이론값보다 약 1 Da 큰 GSM 35,910개(11.8%)가 있고 Fuc 2개 조성에 몰려 있어 조성 재확인 필요.
- **다음 할 일**: 1 Da 차이 GSM 처리 방법 결정.

### 2026-12-20 11:30 KST · linux-ws · gpa_se v1.1-rc5 @ 6248795 + 로컬 수정(미커밋) (PDC000249 최종 목록 기준 확정)

- **한 일**: 최종 목록 기준을 GSM 단위 FDR 5%로 확정(사용자 결정). glycopeptide는 통과 GSM에서 종류 수만 집계.
- **핵심 수치** (peptide confirmed): 305,537 GSM · 18,469 glycopeptide · 1,934 펩타이드 · 1,533 site · 691 단백질 · glycan 조성 226종. NeuAc 포함 15,785종.
- **남은 문제**: 통과율이 낮은 측정 묶음 2개의 원인 미확인.
- **다음 할 일**: TMT 정량표 작성 여부 결정.

### 2026-12-20 10:11 KST · linux-ws · gpa_se v1.1-rc5 @ 6248795 + 로컬 수정(미커밋) (PDC000249 전체 360개 런)

- **한 일**: PDC000249 360개 런(TMT set 17개, 측정 묶음 30개)을 859 단백질 DB로 검색(실패 0, 약 6시간 24분). 전체를 합쳐 FDR을 GSM 단위와 glycopeptide 단위로 다시 계산.
- **핵심 수치** (peptide confirmed): GSM 단위 FDR 5%는 305,537 GSM · 18,469 glycopeptide · 691 단백질. entrapment 추정은 GSM 5.6%, glycopeptide 종류 기준 28%. glycopeptide 단위 FDR 5%는 7,909종(추정 10.5%), 여기에 TMT set 3개 이상 조건을 더하면 6,157종 · 740 펩타이드 · 390 단백질(추정 6.4%, 95% CI 5.3–7.8%). glycopeptide 단위 FDR 2%는 3,972종(추정 3.7%).
- **남은 문제**: 측정 묶음 2개는 통과율이 0.38%, 0.56%로 낮음(나머지 1.1–4.0%), 원인 미확인.
- **다음 할 일**: 최종 목록 기준 확정.

### 2026-12-20 03:22 KST · linux-ws · gpa_se v1.1-rc5 @ 6248795 + 로컬 수정(미커밋) (TMT set 1개, 12분획)

- **한 일**: PDC000249 TMT set 1개(12분획)를 859 단백질 DB로 검색, FDR 5% 판정.
- **핵심 수치** (peptide confirmed): 9,483 GSM · 3,340 glycopeptide · 615 펩타이드 · 347 단백질. entrapment 추정 5.3%(95% CI 4.3–6.4%). 2회 이상 검출 glycopeptide 1,597. TMT 10채널 모두 검출 95.9%. 소요 20분, 메모리 최대 약 106GB.
- **남은 문제**: FDR 1%에서는 443 GSM. tied는 entrapment 추정이 100% 이상이라 제외.
- **다음 할 일**: 나머지 set 검색 여부 결정(전체 약 10시간 예상).

### 2026-12-20 02:59 KST · linux-ws · gpa_se v1.1-rc5 @ 6248795 + 로컬 수정(미커밋) (2개 런, FDR 5% 재판정)

- **한 일**: 같은 2개 런의 검색 결과를 FDR 5%로 다시 판정.
- **핵심 수치** (peptide confirmed): 200 단백질 DB 792 GSM·432 glycopeptide·77 단백질(entrapment 추정 3.8%), 859 단백질 DB 1,020 GSM·583 glycopeptide·132 단백질(9.6%). 200 DB의 792개 중 788개가 859 DB에서도 같은 glycopeptide.
- **남은 문제**: 859 DB는 실제 오류율 추정이 5%보다 높음. tied(site inferred)는 entrapment 추정이 약 100%라 제외.
- **다음 할 일**: TMT set 1개(12분획) 검색 여부 결정.

### 2026-12-20 02:55 KST · linux-ws · gpa_se v1.1-rc5 @ 6248795 + 로컬 수정(미커밋) (2개 런 시험 검색)

- **한 일**: PDC000249 TMT set 1개의 2개 분획으로 시험 검색(효모 entrapment 포함). precursor 입력값 문제를 찾아 수정, 테스트 377 passed.
- **핵심 수치**: 수정 전 통과 10 → 수정 후 372 (200 단백질 DB, q 1%; entrapment 추정 3.3%, 95% CI 1.3–6.7%). 859 단백질 DB는 통과 38, entrapment 8.6%. oxonium 이온은 스캔의 약 77%에서 검출.
- **남은 문제**: 통과 수가 적고 entrapment가 기준(약 1%)을 넘음. 탈락은 대부분 glycan 단계.
- **다음 할 일**: 탈락 원인 분석 후 검색 조건 결정. 전체 360개 검색은 보류.

### 2026-12-20 02:30 KST · linux-ws · gpa_se v1.1-rc5 @ 6248795 (검색 DB 준비)

- **한 일**: PDC000249/PDC000527 다운로드·변환 상태 재점검. 단백체 동정 단백질 중 N-glycosylation 주석 단백질로 검색 DB를 축소해 시험용·본검색용 2개 생성, 엔진 로딩 확인.
- **핵심 수치**: raw 360/360·118/118 크기 일치. 시험용 DB 200 단백질(313,236행), 본검색용 DB 859 단백질(1,060,166행), glycan 226종(NeuGc 없음). 두 DB 모두 로딩 누락 0.
- **남은 문제**: PDC000249 중 4개 런은 MS2가 매우 적음(159~6,454 scan). precursor 질량오차 점검과 entrapment DB 미완.
- **다음 할 일**: 질량오차 점검 → TMT set 1개(12분획) + entrapment 시험 검색(사용자 확인 후).

### 2026-12-18 16:59 KST · linux-ws · gpa_se v1.1-rc5 @ 6248795 (v1 전환·검증)

- **한 일**: v1.1-rc5를 별도 worktree로 체크아웃(main 트리 유지). Python 3.9 격리환경 구성 후 회귀 테스트 실행. CPTAC(HCD-only·TMT10) 워크플로 정리.
- **핵심 수치**: 회귀 테스트 **372 passed**(AGP two-level 13 passed), numpy 1.21.5/pandas 1.4.4/Python 3.9.25. PDC000249 ms2 = 17개 TMT set 그룹(각 12분획, 일부 2~3회 재획득). HCD 단독.
- **남은 문제**: 검색 DB를 N-glyco 주석 단백질로 더 축소 필요(현재 10,545는 과대 — 가이드 권장 처음 100~200). v1 CPTAC 데이터/가이드/glycan 목록은 rc5 태그 이후분이라 별도 반영. 검색 전 precursor 질량오차(±7.18ppm 고정) 사전 점검 필요.
- **다음 할 일**: TMT set 1개(12분획) + entrapment 1회 시험 검색(사용자 확인 후 실행). decoy-mode 기본 symmetric, 데이터셋 1개=단일 TDC 그룹.

### 2026-12-18 16:52 KST · linux-ws · gpa_se main @ b2f8ae4 (전체 검색 전 점검)

- **한 일**: 사용 엔진이 v1이 아니라 **main(v0.12.1)** 임을 확인. v1은 별도(브랜치 `v1-dev`, 최신 태그 **`v1.1-rc5`**)에 있으며 HCD-only·isobaric label(TMT)·reporter 정량 기능과 CPTAC 가이드 문서를 포함. PDC000249 ms2 활성화 구성 및 v1의 TMT10/reporter 옵션 점검.
- **핵심 수치**: PDC000249 ms2 3파일 모두 **HCD 단독**(76,011 / 77,262 / 75,812 scans; CID·ETD 0). v1은 `--label tmt10` 지원 + reporter(126–131) 스코어링 제외 & 채널 정량 추출 확인.
- **남은 문제**: 지금까지 준비는 main 기준인데 데이터(HCD-only + TMT10)에는 v1이 적합. v1은 사전구축 GPADB 입력 방식이라 워크플로 상이. v1 요구 환경 Python 3.9(현재 3.12).
- **다음 할 일**: v1 전환 여부 결정 → v1 CPTAC 워크플로(GPADB + HCD-only + TMT10 라벨 + reporter 제외) 정리·세팅.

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
