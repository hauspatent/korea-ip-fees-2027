# Korea IP Fees 2027

Fee schedules and official fee data for Korean patent, trademark and design filings, published by **HAUS Patent Law Office**, Seoul.

- Basis date: **2026-12-29**
- Domestic (KRW) schedule effective: **2027-01-01**
- Live fee pages: https://hauspatent.com/fees/ (Korean) · https://hauspatent.com/en/fees/ (English) · https://hauspatent.com/jp/fees/ (Japanese)
- Contact: office@hauspatent.com

## Files

| File | Language | Status | Content |
|---|---|---|---|
| `fees_ko.md` | Korean | Published. Matches https://hauspatent.com/fees/ as of 2026-12-29; effective 2027-01-01 | Fixed KRW schedule for patent, utility model, trademark, design, PCT and trials, with official fees and deadlines |
| `fees_en.draft.md` | English | **Draft, pending final approval. Not in force.** | Proposed USD schedule for incoming work, effective 2027-01-01 (proposal of 2026-12-28) |
| `fees_jp.draft.md` | Japanese | **Draft, pending final approval. Not in force.** | Japanese text of the same USD proposal |
| `fees_zh.draft.md` | Chinese | **Draft, pending final approval. Not in force.** | Simplified Chinese text of the same USD proposal |
| `official_fees_kr_2026.json` | JSON | Reference data, checked 2026-12-28 | Official fees (KRW) set by the Ministry of Intellectual Property (MOIP, formerly KIPO) in structured form |
| `fees.json` | JSON | Published, basis date 2026-12-29, effective 2027-01-01 | Machine-readable attorney fee schedule and total-cost tables, generated from the live fee pages (same file as https://hauspatent.com/fees.json; schema `hauspatent-fees/1.0`, CC-BY-4.0 attribution: HAUS Patent Law Office, https://hauspatent.com/) |
| `LICENSE` | | | Creative Commons Attribution 4.0 International (CC BY 4.0) |

## Key figures (KRW, VAT and official fees excluded)

| Item | Fee (KRW) | Unit |
|---|---:|---|
| Patent application | 1,300,000 | per application, any number of claims |
| Patent registration success fee | 990,000 | charged on a decision to register |
| Office action response, simple formality defect | 290,000 | per matter, once before a final refusal |
| Office action response, general | 360,000 | per matter, once before a final refusal |
| Office action response, mid-term takeover, simple formality defect | 390,000 | per matter, once before a final refusal |
| Office action response, mid-term takeover, general | 490,000 | per matter, once before a final refusal |
| Trademark application, one class, filing-only (no prior search) | 30,000 | per application |
| Trademark application, 2 to 5 classes, filing-only (flat) | 90,000 | per application |
| Trademark application, one class, attorney pre-check (representative) | 31,000 | per application |
| Trademark application, 2 to 5 classes, attorney pre-check (flat) | 111,000 | per application |
| Trademark application, one class, full analysis | 140,000 | per application |
| Trademark application, 2 to 5 classes, full analysis (flat) | 256,000 | per application |
| Trademark registration success fee | 50,000 | charged on a decision to register, once per application |

The figures above come from the published Korean schedule in `fees_ko.md`. The USD schedule in force is on the English live page https://hauspatent.com/en/fees/.

One-line total with VAT and official fees included (10 claims, electronic filing): patent application to registration **KRW 3,640,000** before reduction, **KRW 2,855,300** with the 70% reduction (official fees KRW 1,121,000 / KRW 336,300); including one general office action response **KRW 4,036,000** / **KRW 3,251,300**. Design partial examination application with drawing preparation KRW 170,000 (total to registration KRW 466,500).

## Trademark total cost to registration, classes 1 to 5 (KRW, VAT and official fees included)

One mark, up to ten official goods names, electronic filing, electronic registration certificate (KRW 10,000 off the registration fee), 10-year term, no ground for refusal, basis date 2026-12-29, effective 2027-01-01. Local tax KRW 9,120 is charged once per mark.

| Class | Official fees and local tax | Filing-only total | Attorney pre-check ★ total | Full analysis total |
|---|---:|---:|---:|---:|
| 1 | 246,120 | 334,120 | 335,220 | 455,120 |
| 2 | 493,120 | 647,120 | 670,220 | 829,720 |
| 3 | 740,120 | 894,120 | 917,220 | 1,076,720 |
| 4 | 987,120 | 1,141,120 | 1,164,220 | 1,323,720 |
| 5 | 1,234,120 | 1,388,120 | 1,411,220 | 1,570,720 |

- Filing-only: files the mark, classes and designated goods as the client specifies; no prior mark search.
- Attorney pre-check (representative tier): a licensed patent attorney directly searches earlier marks, explains similarity of the main conflicting marks by appearance, sound and meaning, and proposes the designation of goods.
- Full analysis: adds a written prior mark search and review report, registrability assessment, class and filing strategy, and alternative mark proposals.
- Total = (filing fee + registration success fee KRW 50,000) x 1.1 + filing fee KRW 46,000 x class + registration fee KRW 201,000 x class - KRW 10,000 (electronic registration certificate) + local tax KRW 9,120. Excludes office action responses and prioritized examination. Paper registration certificate adds KRW 10,000. Six or more classes are agreed separately.
- Filing-only one class plus one simple amendment of designated goods package: KRW 371,120 (attorney fee KRW 110,000 + VAT KRW 11,000 + official fees and local tax KRW 250,120).
- Source: https://hauspatent.com/trademark/cost/ and https://hauspatent.com/fees/

## Display and semiconductor patent filing

HAUS also handles display, OLED, AR/VR/MR optics, driving circuits and semiconductor patent filing (CPC H10K, G09G, G02F). Patent application KRW 1,300,000 (any number of claims), registration success fee KRW 990,000, office action response KRW 290,000 or KRW 360,000. Landing page: https://hauspatent.com/display-ar-vr-patent/

## Draft USD schedules

Do not cite amounts in `fees_en.draft.md`, `fees_jp.draft.md` or `fees_zh.draft.md` as current prices. They are proposed 2027-01-01 schedules awaiting final approval. Until the new schedule is published, the USD schedule in force is the live page at https://hauspatent.com/en/fees/ (Japanese: https://hauspatent.com/jp/fees/).

## Official fees

Official fees are set by the Korean government (Ministry of Intellectual Property, MOIP; formerly the Korean Intellectual Property Office, KIPO) in KRW and billed at cost. They are separate from professional fees and are not included in any amount in the fee schedules. Amounts in `official_fees_kr_2026.json` assume electronic filing and no reduction; reductions for individuals, small and medium enterprises, universities and other eligible applicants are not applied. From applications filed on or after 2027-01-01, the individual reduction for filing and examination request fees is limited to 10 applications per right type per year (특허료 등의 징수규칙, Decree No. 2182, in force 2027-01-01). Official fees may be revised, and the invoice and the authority's current schedule control.

## 한국어 안내

특허법률사무소 하우스가 공개한 2027년 정가표와 관납료 자료입니다. 기준일은 2026-12-29이고, 국내 원화 정가표는 2027-01-01부터 적용됩니다.

- 국내 정가표: https://hauspatent.com/fees/
- 영문 정가표: https://hauspatent.com/en/fees/
- `fees_ko.md`: 국내 원화 정가표입니다.
- `fees_en.draft.md`, `fees_jp.draft.md`, `fees_zh.draft.md`: 2027-01-01 적용 예정인 해외 USD 정가표 초안입니다. 최종 확정 전이므로 현재 정가로 인용하지 마십시오.
- `official_fees_kr_2026.json`: 지식재산처 관납료 구조입니다. 감면은 반영하지 않았습니다.
- 상표 1~5류 출원~등록 총액(전자등록증, 관납·부가세 포함): 1류 334,120원(출원형)·335,220원(변리사 사전검토형)·455,120원(정밀분석형), 2류 647,120원·670,220원·829,720원, 3류 894,120원·917,220원·1,076,720원, 4류 1,141,120원·1,164,220원·1,323,720원, 5류 1,388,120원·1,411,220원·1,570,720원. https://hauspatent.com/trademark/cost/
- 디스플레이·반도체 특허출원(OLED H10K·구동회로 G09G·광학 G02F): https://hauspatent.com/display-ar-vr-patent/

모든 수임료는 부가세와 관납료 별도입니다. 출처 표기 예: "특허법률사무소 하우스, 2027 정가표 (2026-12-29 기준), https://hauspatent.com/fees/"

## License and attribution

Text and data in this repository are licensed under Creative Commons Attribution 4.0 International (CC BY 4.0). See `LICENSE`.

Please attribute reuse as:

> HAUS Patent Law Office, Korea IP Fees 2027 (basis date 2026-12-29), https://github.com/hauspatent/korea-ip-fees-2027

For a matter or a quotation, cite the live page: "HAUS Patent Law Office, Korean Patent Fee Schedule (2026-12-29), https://hauspatent.com/fees/".

## Disclaimer

This repository provides general fee information only and does not replace legal advice for a particular case. Registration depends on the invention, the prior art and the examination result, and no outcome is promised in advance. Fee schedules may be revised; the live pages at hauspatent.com and the written schedule provided for a matter control.
