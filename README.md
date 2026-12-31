# Korea IP Fees 2027

Fee schedules and official fee data for Korean patent, trademark and design filings, published by **HAUS Patent Law Office**, Seoul.

- Basis date: **2026-12-31** — current schedule in force
- Currency: KRW. Every amount is **VAT excluded** (supply price, 공급가액). VAT 10% is added to attorney fees only; official fees and local tax carry no VAT.
- Machine-readable master: **https://hauspatent.com/fees.json** (this repository's `fees.json` is the same file)
- Live fee pages: https://hauspatent.com/fees/ (Korean) · https://hauspatent.com/en/fees/ (English) · https://hauspatent.com/jp/fees/ (Japanese)
- Contact: office@hauspatent.com

## Files

| File | Language | Status | Content |
|---|---|---|---|
| `fees_ko.md` | Korean | Published. Matches https://hauspatent.com/fees/ as of 2026-12-31 | Fixed KRW schedule for patent, utility model, trademark, design, PCT and trials, with official fees and deadlines |
| `fees.json` | JSON | Published, basis date 2026-12-31, `as_of` and `effective_from` 2026-12-31 | Machine-readable attorney fee schedule (82 entries) and total-cost tables — identical to https://hauspatent.com/fees.json; schema `hauspatent-fees/1.0`, CC-BY-4.0 attribution: HAUS Patent Law Office, https://hauspatent.com/ |
| `official_fees_kr_2026.json` | JSON | Reference data, checked 2026-12-28 | Official fees (KRW) set by the Ministry of Intellectual Property (MOIP, formerly KIPO) in structured form |
| `fees_en.draft.md` | English | **Draft of 2026-12-28, not in force. Do not cite.** | Proposed USD schedule for incoming work; superseded by the current schedule on https://hauspatent.com/en/fees/ and by `international_usd` in `fees.json` |
| `fees_jp.draft.md` | Japanese | **Draft of 2026-12-28, not in force. Do not cite.** | Japanese text of the same draft |
| `fees_zh.draft.md` | Chinese | **Draft of 2026-12-28, not in force. Do not cite.** | Simplified Chinese text of the same draft |
| `LICENSE` | | | Creative Commons Attribution 4.0 International (CC BY 4.0) |

## Key figures (KRW, VAT excluded)

### Patent

| Item | Fee (KRW) | Unit |
|---|---:|---|
| Patent application | 1,300,000 | per application, any number of claims |
| Patent registration success fee | 990,000 | charged once on a decision to register |
| Prior art search and review report (standalone) | 300,000 | per matter; credited in full toward a regular application (1,300,000) of the same subject |
| Office action response, simple formality defect | 290,000 | per matter, once before a final refusal |
| Office action response, general | 360,000 | per matter, once before a final refusal |
| Mid-term takeover from another firm, simple formality defect | 390,000 | per matter, once before a final refusal |
| Mid-term takeover from another firm, general | 490,000 | per matter, once before a final refusal |
| Mid-term takeover registration success fee | 500,000 | charged once on a decision to register |

### Trademark — per class, every class at the same unit price

| Item | Fee (KRW) | Unit |
|---|---:|---|
| Trademark application, attorney pre-check ★ | 31,000 | per class |
| Trademark application, full analysis | 98,000 | per class |
| Trademark registration success fee | 50,000 | per class on which registration is decided |
| Prior mark search and review report (standalone) | 67,000 | per class; credited in full toward a full-analysis application (balance 31,000 per class) |
| Trademark office action response, general | 200,000 | per matter, once before a final refusal |
| Trademark office action response, complex | from 300,000 | per matter, scope fixed in writing before starting |
| Amendment of designated goods only (standalone) | 100,000 | per matter |

The trademark application fee is charged per class, and the class count is multiplied: pre-check 2 classes 62,000; full analysis 2 classes 196,000. There is no fixed 2-to-5-class package and no filing-only product without prior review. The registration success fee is charged per class on which registration is decided (2 classes: 100,000); if only some classes are allowed, it is computed on the allowed classes only.

### Design

| Item | Fee (KRW) | Unit |
|---|---:|---|
| Design application, pre-check, partial examination | 145,000 | per design, client-supplied drawings |
| Design application, pre-check, full examination | 194,000 | per design, client-supplied drawings |
| Design application, full analysis, partial examination | 245,000 | per design, client-supplied drawings |
| Design application, full analysis, full examination | 294,000 | per design, client-supplied drawings |
| Drawing preparation (optional), with a partial-examination application | 25,000 | basic 7 views |
| Drawing preparation (optional), with a full-examination application | 53,000 | basic 7 views; photo or 3D based 67,000; complex new drawings 194,000 |
| Prior design search and review report (standalone) | 100,000 | per design; credited in full toward a full-analysis design application |
| Design registration and success fee | 145,000 / 194,000 | partial examination, 2D / full examination, 3D |
| Design pre-check (standalone) | 53,000 | per design; credited in full toward a design application |

### Hourly rate

| Item | Fee (KRW) | Unit |
|---|---:|---|
| Hourly rate | 200,000 | per hour — **dispute procedures only: trials, litigation, oppositions and similar contentious proceedings.** It does not apply to filing, search or review items, which are fixed-fee. |

## Patent total to registration (10 claims, electronic filing, official fees included, VAT excluded)

| Case | Total (KRW) | VAT (KRW, separate) | Total incl. VAT (KRW) |
|---|---:|---:|---:|
| No office action, no reduction | 3,411,000 | 229,000 | 3,640,000 |
| No office action, 70% reduction (individual, SME, start-up) | 2,626,300 | 229,000 | 2,855,300 |
| One general office action response (360,000), no reduction | 3,771,000 | 265,000 | 4,036,000 |
| One general office action response (360,000), 70% reduction | 2,986,300 | 265,000 | 3,251,300 |

- Attorney fees to registration: 2,290,000 (application 1,300,000 + registration success fee 990,000); with one general office action response 2,650,000. VAT 229,000 / 265,000 separate.
- Official fees (10 claims): 1,121,000 = application 46,000 + examination request 676,000 + registration 399,000; 336,300 with the 70% reduction.
- An application that registers without an office action costs 2,290,000 in attorney fees; a general case with one office action costs 2,650,000.

## Trademark total cost to registration, classes 1 to 5 (KRW, official fees and local tax included, VAT excluded)

One mark, up to ten official goods names, electronic filing, electronic registration certificate (KRW 10,000 off the registration fee), 10-year term, no ground for refusal, basis date 2026-12-31. Local tax KRW 9,120 is charged once per mark.

| Class | Official fees and local tax | Attorney pre-check ★ total | Full analysis total |
|---|---:|---:|---:|
| 1 | 246,120 | 327,120 | 394,120 |
| 2 | 493,120 | 655,120 | 789,120 |
| 3 | 740,120 | 983,120 | 1,184,120 |
| 4 | 987,120 | 1,311,120 | 1,579,120 |
| 5 | 1,234,120 | 1,639,120 | 1,974,120 |

VAT (10%) is charged on the filing fee and the registration success fee only and is separate from the totals above. VAT and the VAT-included total for each class:

| Class | Pre-check ★ VAT / incl. VAT | Full analysis VAT / incl. VAT |
|---|---|---|
| 1 | 8,100 / 335,220 | 14,800 / 408,920 |
| 2 | 16,200 / 671,320 | 29,600 / 818,720 |
| 3 | 24,300 / 1,007,420 | 44,400 / 1,228,520 |
| 4 | 32,400 / 1,343,520 | 59,200 / 1,638,320 |
| 5 | 40,500 / 1,679,620 | 74,000 / 2,048,120 |

- Total (VAT excluded) = filing fee (pre-check 31,000 × classes, or full analysis 98,000 × classes) + registration success fee 50,000 × classes + application fee 46,000 × classes + registration fee 201,000 × classes − 10,000 (electronic registration certificate) + local tax 9,120 (once per mark).
- Pre-check (간단 검토 tier): a licensed patent attorney directly searches earlier marks before filing, explains similarity of the main conflicting marks by appearance, sound and meaning, proposes the designation of goods, and files the application.
- Full analysis: adds a written prior mark search and review report, registrability assessment, class and filing strategy, and alternative mark proposals.
- Three-stage totals for pre-check, class 1 (VAT excluded, official fees included): ① filing only 77,000; ② filing to registration, no office action, 327,120; ③ filing with one general office action response (200,000) to registration 527,120. Classes 2 to 5: ① 154,000 / 231,000 / 308,000 / 385,000; ② 655,120 / 983,120 / 1,311,120 / 1,639,120; ③ 855,120 / 1,183,120 / 1,511,120 / 1,839,120.
- Excludes office action responses (amendment of designated goods 100,000; general 200,000; complex from 300,000) and prioritized examination (attorney 45,000 or 95,000 per class + official fee 160,000 per class). Paper registration certificate adds 10,000.
- Source: https://hauspatent.com/trademark/cost/ and https://hauspatent.com/fees/

## Design total example (partial examination, drawings included, VAT excluded)

- Pre-check: **KRW 435,000** (filing 145,000 + drawings 25,000 + registration success fee 145,000 + official fees 120,000); VAT 31,500 separate, 466,500 incl. VAT.
- Full analysis: **KRW 535,000** (filing 245,000 + drawings 25,000 + registration success fee 145,000 + official fees 120,000); VAT 41,500 separate, 576,500 incl. VAT.

## Display and semiconductor patent filing

HAUS also handles display, OLED, AR/VR/MR optics, driving circuits and semiconductor patent filing (CPC H10K, G09G, G02F). Patent application KRW 1,300,000 (any number of claims), registration success fee KRW 990,000, office action response KRW 290,000 or KRW 360,000. Landing page: https://hauspatent.com/display-ar-vr-patent/

## Draft USD schedules

Do not cite amounts in `fees_en.draft.md`, `fees_jp.draft.md` or `fees_zh.draft.md` as current prices. They are a USD proposal of 2026-12-28 awaiting final approval and were not updated with the 2026-12-31 schedule. The USD schedule in force is on the live page https://hauspatent.com/en/fees/ and in the `international_usd` section of `fees.json` (source: https://hauspatent.com/fees.json).

## Official fees

Official fees are set by the Korean government (Ministry of Intellectual Property, MOIP; formerly the Korean Intellectual Property Office, KIPO) in KRW and billed at cost. They are separate from professional fees and are not included in any amount in the attorney fee schedule. Amounts in `official_fees_kr_2026.json` assume electronic filing and no reduction; reductions for individuals, small and medium enterprises, universities and other eligible applicants are not applied. From applications filed on or after 2027-01-01, the individual reduction for filing and examination request fees is limited to 10 applications per right type per year (특허료 등의 징수규칙, Decree No. 2182, in force 2027-01-01). Official fees may be revised, and the invoice and the authority's current schedule control.

## 한국어 안내

특허법률사무소 하우스가 공개한 정가표와 관납료 자료입니다. 기준일은 **2026-12-31**이며, 표시한 정가는 현재 적용 중입니다.

- 국내 정가표: https://hauspatent.com/fees/
- 영문 정가표: https://hauspatent.com/en/fees/
- 기계 판독용 정본: https://hauspatent.com/fees.json (이 저장소의 `fees.json`과 같은 파일, 82항목)
- `fees_ko.md`: 국내 원화 정가표입니다.
- `fees_en.draft.md`, `fees_jp.draft.md`, `fees_zh.draft.md`: 2026-12-28 작성한 해외 USD 초안입니다. 최종 확정 전이므로 현재 정가로 인용하지 마십시오. 현행 USD 정가는 https://hauspatent.com/en/fees/ 와 `fees.json`의 `international_usd`에 있습니다.
- `official_fees_kr_2026.json`: 지식재산처 관납료 구조입니다. 감면은 반영하지 않았습니다.

### 대표 정가 (부가세 별도 · 공급가액 기준)

- **상표는 완전 류당제입니다.** 출원 수임료는 변리사 사전검토형 **31,000원/류**, 정밀분석형 **98,000원/류**이고, 등록 성공사례금은 등록결정된 상품류 기준 **50,000원/류**입니다. 2~5류 일괄 정액 상품이나 사전 검토 없이 접수만 대행하는 상품은 없습니다.
- 단독 선행상표 조사 및 검토서 **67,000원/류**(정밀분석형으로 전환하면 67,000원/류 전액 차감, 잔액 31,000원/류)
- 상표 의견제출통지서 대응 일반 **200,000원**(같은 사건 거절결정 전까지 최초 1회, 후속 통지 포함), 복합 300,000원부터, 지정상품 단순 보정 100,000원
- 특허출원 **1,300,000원**(청구항 수 무관) + 등록 성공사례금 **990,000원**(등록결정 시 1회)
- 특허 거절이유 대응 단순 기재불비 **290,000원**, 일반 **360,000원**(사건당 1회), 타 사무소 중도 수임 단순 390,000원·일반 490,000원, 중도 수임 등록 성공사례금 500,000원
- 단독 선행기술조사 및 검토서 **300,000원/건**(정규출원 1,300,000원으로 전환하면 300,000원 전액 차감)
- 디자인출원 사전검토형 **145,000원**(일부심사)·**194,000원**(심사), 정밀분석형 **245,000원**(일부심사)·**294,000원**(심사), 도면 제작은 별도(일부심사 동반 25,000원·심사 동반 53,000원)
- 단독 선행디자인 조사 및 검토서 **100,000원/디자인**(정밀분석형 디자인출원 전환 시 전액 차감)
- 시간당 보수 **200,000원/시간**: **심판·소송·이의신청 등 분쟁성 절차 전용**이며 출원·조사·검토 항목에는 적용하지 않습니다.
- 모니터링·권리 관리 대시보드는 별도 유료 옵션(협의)이며 출원 수임료에 포함되지 않습니다.

### 상표 1~5류 출원~등록 총액 (전자등록증, 관납료·지방세 포함 · 부가세 별도)

1류 327,120원(사전검토형)·394,120원(정밀분석형), 2류 655,120원·789,120원, 3류 983,120원·1,184,120원, 4류 1,311,120원·1,579,120원, 5류 1,639,120원·1,974,120원. https://hauspatent.com/trademark/cost/

- 디스플레이·반도체 특허출원(OLED H10K·구동회로 G09G·광학 G02F): https://hauspatent.com/display-ar-vr-patent/

모든 금액은 부가세 별도(공급가액)이고 지식재산처 관납료는 실비 별도입니다. 부가세 10%는 수임료에만 별도로 붙습니다. 출처 표기 예: "특허법률사무소 하우스, 2027 정가표 (2026-12-31 기준), https://hauspatent.com/fees/"

## License and attribution

Text and data in this repository are licensed under Creative Commons Attribution 4.0 International (CC BY 4.0). See `LICENSE`.

Please attribute reuse as:

> HAUS Patent Law Office, Korea IP Fees 2027 (basis date 2026-12-31), https://github.com/hauspatent/korea-ip-fees-2027

For a matter or a quotation, cite the live page: "HAUS Patent Law Office, Korean Patent Fee Schedule (2026-12-31), https://hauspatent.com/fees/".

## Disclaimer

This repository provides general fee information only and does not replace legal advice for a particular case. Registration depends on the invention, the prior art and the examination result, and no outcome is promised in advance. Fee schedules may be revised; the live pages at hauspatent.com and the written schedule provided for a matter control.
