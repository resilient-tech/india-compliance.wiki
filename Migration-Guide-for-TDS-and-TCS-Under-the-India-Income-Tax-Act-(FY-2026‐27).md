The **Income Tax Act, 2025** (ITA 2025), effective from **FY 2026-27 (1 April 2026)**, replaces the old Income Tax Act, 1961. This brings a **complete overhaul** of TDS section codes, category naming, and rate structures.

India Compliance **v16.3.1** / **v15.27.1** (released 1 April 2026) has been updated to align with the new IT Rules 2026 — here’s everything you need to know.

---

## 1. New Section Numbering System

The familiar alphabetic TDS sections (194C, 194H, 194J, etc.) under the old Income Tax Act - 1961, have been replaced with **numeric codes** under the new Act. For example:

| Old Section (IT Act 1961) | New Code (ITA 2025) | Description                                       |
| ------------------------- | ------------------- | ------------------------------------------------- |
| 194C                      | 1023 / 1024         | Payment to Contractors (Individual/HUF vs Others) |
| 194H                      | 1006                | Commission / Brokerage                            |
| 194I(a)                   | 1008                | Rent on Plant / Machinery                         |
| 194I(b)                   | 1009                | Rent on Land / Building / Furniture / Fitting     |
| 194JA                     | 1026                | Technical Fees                                    |
| 194JB                     | 1027                | Professional Fees                                 |
| 194Q                      | 1031                | Purchase of Goods                                 |
| 194A                      | 1022                | Interest Other than Securities                    |
| 194D                      | 1005                | Insurance Commission                              |
| 194IA                     | 393(1) Sl.3(i)      | Transfer of Immovable Property                    |
| 194IB                     | 393(1) Sl.2(i)      | Rent by Individual / HUF                          |
| 194M                      | 393(1) Sl.6(ii)     | Payment to Contractors/Professionals by Ind/HUF   |
| 195                       | 1057                | Other NR Payments                                 |
| 194T                      | 1067                | Partner Remuneration                              |


We are using section codes instead of section names as they are easier to maintain and required for reporting.<br>
ref: https://www.incometaxindia.gov.in/documents/d/guest/en-notified-it-rules-2026-20-03-2026-pdf
---

## 2. New TDS Categories Added

Several **new categories** have been introduced under ITA 2025 that did not exist earlier:

* **Director Remuneration** (Code 1028)

* **Benefit or Perquisite** (Code 1033 — cash; Code 1034 — in kind)

* **E-Commerce Participant** (Code 1035)

* **Virtual Digital Asset Transfer** (Code 1037 — cash; Code 1038 — in kind)

* **Business Trust** — broken into Interest (1014), Dividend (1015), and Rental Income (1016)

* **Income from Securitisation Trust** (Code 1018)

* **Interest - Senior Citizen** (Code 1020) — separate from bank/PO interest

* **Interest - Bank / Post Office** (Code 1021) — separate from general interest

* **Cash Withdrawal - Co-operative Society** (Code 1064) — separate from general cash withdrawal (1065)

* **NSS Payments** (Code 1066)

* **Partner Remuneration** (Code 1067)

* **Lottery / Gambling Winnings** and **Online Game Winnings** (Codes 1058–1061, with in-kind variants)

* **Horse Race Winnings** (Code 1062)

* **Lottery Commission** (Code 1063)

---

## 3. Updated TDS Rates for FY 2026-27

The rates and thresholds have been updated as per the IT Rules 2026.

> **No PAN / Invalid PAN** categories continue to attract a **20% withholding rate** across all sections as before.



---

## 4. Old Section Preserved for Reference

A new **read-only field** called **“Old Income Tax Section”** (`old_income_tax_section`) has been added to the Tax Withholding Category form. This stores the pre-FY 2026-27 section code (e.g., 194C, 194H) so you can trace each category back to the old Act for reference during the transition period.

<img width="1452" height="872" alt="image" src="https://github.com/user-attachments/assets/4ce30227-d0fe-4cb7-85e1-3a13f1c59b7b" />



---

## 5. Automatic Migration

When you update to this version, a **migration patch** runs automatically that:

1. **Backfills** any missing `tds_section` and `entity_type` fields from older naming patterns.

2. **Copies** the current section code into the new `old_income_tax_section` field.

3. **Maps** old sections to new ITA 2025 codes automatically — no manual re-mapping needed.

The mapping is context-aware: for example, `194C - Individual` maps to code **1023** (Contractor — Ind/HUF), while `194C - Company` maps to **1024** (Contractor — Others).

> **No action required from users** — your existing Tax Withholding Categories will be migrated seamlessly.


---
## 6. Descriptive Category Names

Category names have been **simplified for readability**. The old `"TDS - SECTION - ENTITY"` naming convention is replaced with **descriptions - Entity**:


| Old Name                     | New Name                                                    |
| ---------------------------- | ----------------------------------------------------------- |
| TDS - 194C - Company         | Payment to Contractors (Others) - Company                   |
| TDS - 194C - Individual      | Payment to Contractors (Individual / HUF) - Individual      |
| TDS - 194H - Individual      | Commission / Brokerage - Individual                         |
| TDS - 194I(a) - Company      | Rent on Plant / Machinery - Company                         |
| TDS - 194I(b) - Individual   | Rent on Land / Building / Furniture / Fitting - Individual  |
| TDS - 194JA - Company        | Technical Fees - Company                                    |
| TDS - 194JB - Individual     | Professional Fees - Individual                              |
| TDS - 194Q - Company         | TDS on Purchase of Goods - Company                          |
| TDS - 194DA - Individual     | Life Insurance Policy Payout - Individual                   |


Note: For new installations only. Existing users have to rename them manually.

---

## What Do You Need to Do?

**Nothing!** Simply update India Compliance to the latest version. The migration will:

* Automatically map your existing TDS sections to the new ITA 2025 codes.

* Preserve old section references in the “Old Income Tax Section” field.

* Create new Tax Withholding Categories with FY 2026-27 rates for every Indian company.

After updating, verify your Tax Withholding Categories to ensure the new codes and rates look correct for your setup.

---
References:
- https://www.incometaxindia.gov.in/w/section-393-5
- https://www.incometaxindia.gov.in/documents/d/guest/en-notified-it-rules-2026-20-03-2026-pdf
- https://www.incometaxindia.gov.in/documents/81799/11848482/FAQs-on-Interplay-and-Transition.pdf/05f80c1a-073c-a5d7-fb6f-55509242be53?t=1774082865717

\*Available in [v16.3.1](https://github.com/resilient-tech/india-compliance/releases/tag/v16.3.1) and [v15.27.1](https://github.com/resilient-tech/india-compliance/releases/tag/v15.27.1) of India Compliance App.