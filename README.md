# 한국 이혼·가사·형사 실무 데이터 (Korea Family & Criminal Law Data)

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24752533.svg)](https://doi.org/10.5281/zenodo.24752533)

한국 이혼·가사·형사 사건에서 자주 쓰는 **공식 기준 수치**를 기계가 읽을 수 있는 형태(JSON·CSV)로 정리한 공개 데이터입니다.
대한변호사협회 등록 이혼 전문변호사·형사법 전문변호사 **최염 변호사(BK법률사무소)** 가 관리하며, 홈페이지 [haedaplaw.com](https://www.haedaplaw.com)의 계산기에 실제로 쓰이는 데이터와 같습니다.

> Machine-readable reference data for Korean family and criminal law practice: the Seoul Family Court child-support standard table (2021, in force since 2022-03-01), statutory filing deadlines, and Korean public-holiday rules used for deadline counting. Maintained by attorney Choi Yum (BK Law Office, Seoul). License: CC BY 4.0.

## 파일

| 파일 | 내용 | 출처 |
| --- | --- | --- |
| [`data/child-support-standard-2021.json`](data/child-support-standard-2021.json) | 양육비 산정기준표: 부모 합산 세전 월소득 11개 구간 × 자녀 만 나이 6개 구간의 자녀 1인 월 표준양육비(만 원) | 서울가정법원 「2021년 양육비 산정기준표」(2021. 12. 22. 공표, 2022. 3. 1. 시행) |
| [`data/child-support-standard-2021.csv`](data/child-support-standard-2021.csv) | 위 표의 CSV 버전 | 같음 |
| [`data/legal-deadlines.json`](data/legal-deadlines.json) | 정식재판 청구·항소·상고·친고죄 고소·가사/민사 항소·재산분할·상간자 위자료·숙려기간·이혼신고 기한과 근거 조문, 기간 계산 규칙 | 형사소송법, 민법, 민사소송법, 가사소송법, 가족관계의 등록 등에 관한 법률 |
| [`data/holidays-rules.json`](data/holidays-rules.json) | 기한 계산용 양력 공휴일과 대체공휴일 규칙 | 관공서의 공휴일에 관한 규정 |

각 파일에는 `as_of`(기준일)가 들어 있습니다.

## 사용 예

**양육비 분담액(참고)**: 표준양육비 × (양육비를 줄 부모 소득 ÷ 부모 합산 소득)

```python
import json
t = json.load(open("data/child-support-standard-2021.json", encoding="utf-8"))
# 부모 합산 700만 원(700~799 구간), 만 7세(6~8세) → 표준양육비
print(t["table"][6][2])  # 161.4 (만 원)
```

**법정 기한**: 첫날은 빼고 세며(민법 제157조, 형사소송법 제66조), 마지막 날이 토·일·공휴일이면 다음 날까지 늘어납니다(민법 제161조, 형사소송법 제66조 제3항).

이 데이터로 만든 계산기:
- [양육비 계산기](https://www.haedaplaw.com/tools/child-support-calculator/)
- [법률 기한 계산기](https://www.haedaplaw.com/tools/deadline-calculator/)

## 주의

- 일반적인 참고 자료이며 개별 사건에 대한 법률 자문이 아닙니다. 실제 양육비는 자녀 수, 지역, 학비·의료비, 부모의 재산 등을 반영해 법원이 정하고, 기한은 송달일 등 사건마다 다를 수 있습니다.
- 음력 공휴일(설날·추석·부처님오신날)과 임시공휴일은 공휴일 규칙에 포함되지 않습니다.
- 법령이나 기준표가 바뀌면 매월 점검해 갱신합니다. 원본은 [haedap 저장소의 `data/`](https://github.com/choy2003-coder/haedap/tree/main/data)입니다.

## 라이선스와 인용

[CC BY 4.0](LICENSE) — 출처(최염 변호사, https://www.haedaplaw.com)를 표시하면 자유롭게 복제·배포·수정·상업적 이용이 가능합니다. 인용 정보는 [`CITATION.cff`](CITATION.cff)를 보세요.

**DOI:** [10.5281/zenodo.24752533](https://doi.org/10.5281/zenodo.24752533) (항상 최신판을 가리킴, Zenodo 보존)

> 최염 (2026). 한국 이혼·가사·형사 실무 데이터 (Korea Family & Criminal Law Data). Zenodo. https://doi.org/10.5281/zenodo.24752533

## 관련 자료

- 홈페이지: [haedaplaw.com](https://www.haedaplaw.com) · [이혼](https://www.haedaplaw.com/divorce/) · [형사](https://www.haedaplaw.com/criminal/) · [준비서류 체크리스트](https://www.haedaplaw.com/checklists/)
- 법률 Q&A 데이터셋: [korean-criminal-family-law-faq](https://github.com/choy2003-coder/korean-criminal-family-law-faq)
- 관리자: [최염 변호사](https://www.haedaplaw.com/lawyer/) · BK법률사무소, 서울 서초구 서초대로56길 22, 2층 · 02-584-7977
