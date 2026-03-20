# NRI Dual-Country Tax Estimator

A free, self-contained web application for Non-Resident Indians (NRIs) returning from the US to India who need to estimate their tax obligations in **both countries** for the same income year.

> **Disclaimer:** This tool is for planning purposes only and does not constitute professional tax, legal, or financial advice. Always consult a cross-border CPA and a qualified Chartered Accountant before filing tax returns or making financial decisions.

---

## Live App

**[Launch the Tax Estimator →](https://drvramanuj.github.io/nri-tax-estimator/)**

---

## Who Is This For?

This tool is designed specifically for NRIs who:

- Returned from the US to India and hold an **RNOR or ROR** residency status in India
- Own **US rental property** and earn annual rental income
- Have made or are planning **401(k) / IRA withdrawals** from US retirement accounts
- Earn **passive FDAP income** in the US (I-Bond interest, dividends, royalties)
- Are planning or have completed a **US property sale** subject to FIRPTA withholding
- Need to understand their obligations to both the **IRS (US)** and the **Indian Income Tax Department**
- Want to understand how the **India-US Double Tax Avoidance Agreement (DTAA)** reduces double taxation

---

## What the App Computes

### US Federal Tax
- **Net rental income** after all deductions (mortgage interest, property tax, HOA, insurance, management fees, depreciation)
- **ECI (Effectively Connected Income):** 401(k) / IRA withdrawals are classified as deferred compensation ECI — combined with net rental income and taxed at **NRA graduated rates** on Form 1040-NR, *not* at a flat 30%
- **FDAP income** (dividends, I-Bond interest, royalties) taxed at flat 30% NRA rate
- **Early withdrawal penalty** — 10% IRC §72(t) penalty for withdrawals before age 59.5
- **FIRPTA withholding** — 15% of gross sale price withheld at closing on property sales, with estimated refund based on actual capital gains tax
- **IRS withholding reconciliation** — total obligation vs amounts already withheld, showing net balance due or refund on Form 1040-NR

### US State Tax
- Select your state from a dropdown of all 50 states + DC with pre-filled 2025 rates
- Override with a custom rate if needed
- State tax computed on ECI + FDAP + property sale gain
- Combined federal + state obligation shown

### Property Sale (FIRPTA)
- Adjusted basis calculation (purchase price + improvements − depreciation)
- **Section 121 exclusion** — up to $500,000 (MFJ) or $250,000 (single) for qualifying primary residence
- **Depreciation recapture** taxed at 25% (IRC §1250)
- Long-term vs short-term capital gains rates
- FIRPTA withholding vs actual tax — estimated refund clearly shown

### India Tax
- **RNOR status:** All US-source income is exempt — only India-source salary is taxable
- **ROR status:** Global income is taxable in India at your salary slab rate (20% or 30%)
- **DTAA credit (Article 23):** US taxes paid on ECI and FDAP are creditable against India tax — penalty excluded
- India LTCG on property sale: 12.5% for assets held > 2 years (post-July 2024 budget)
- **Section 89A / Form 10-EE** note for deferring India tax on 401(k) accruals to year of withdrawal
- Advance tax due dates flagged for India

---

## Key Tax Concepts Explained in the App

### Why 401(k) is ECI, not FDAP
A 401(k) or IRA lump-sum withdrawal is **deferred compensation** — classified as Effectively Connected Income (ECI) under US tax law. It is combined with your net rental income and taxed together at NRA graduated rates on Form 1040-NR. The 30% withheld by your plan administrator at source is a **prepayment mechanism**, not the final tax — any excess is refunded when you file.

This is different from passive FDAP income (dividends, interest, royalties) which remains subject to flat 30% NRA withholding with no deductions.

### FIRPTA Explained
When an NRA sells US real estate, the buyer's settlement agent withholds **15% of the gross sale price** at closing under IRC §1445. This is not the final tax — it's a deposit. You file Form 1040-NR, compute actual capital gains tax on the net gain, and receive a refund for any excess. If the actual gain is much lower than 15% of the price (common when expenses are high), file **Form 8288-B** *before closing* to reduce the withholding.

### DTAA Credit
Under the India-US Double Tax Avoidance Agreement (Article 23), India gives you a credit for US taxes actually paid on the same income. The credit is the **lower of India tax or US taxes paid**. Penalties (like the IRC §72(t) early withdrawal penalty) are not taxes and are **not creditable** — they represent a pure additional cost.

To claim the DTAA credit in India, you must file **Form 67** before submitting your ITR. US taxes must be paid or withheld before the credit can be claimed.

### Section 89A / Form 10-EE
Both RNOR and ROR taxpayers may elect to pay India tax on US retirement account distributions only in the **year of actual withdrawal** (not on annual accruals). This is a significant planning tool. File **Form 10-EE** before the ITR due date to make this election.

---

## Input Fields Reference

### Tax Year & Status
| Field | Description |
|---|---|
| US tax year | 2024, 2025, or 2026 — selects correct NRA bracket thresholds |
| India tax status | RNOR (foreign income exempt) or ROR (global income taxable) |
| India salary slab | 20% or 30% — your applicable India income tax rate on salary |

### US Rental Income
| Field | Description |
|---|---|
| Gross rental income | Total annual rent received |
| Mortgage interest paid | Deductible against rental income |
| Property tax | Annual property tax — fully deductible |
| Property management fees | Deductible |
| Home insurance | Deductible |
| HOA fees | Deductible |
| Other deductible expenses | Repairs, depreciation taken, etc. |

### 401(k) / IRA Withdrawal
| Field | Description |
|---|---|
| Your age | If under 59.5, a 10% early withdrawal penalty (IRC §72(t)) applies |
| 401(k) withdrawal amount | Combined with net rental income — taxed at graduated NRA rates |
| 401(k) withholding already remitted | From Form 1099-R box 4 — the prepayment credited against your final tax |

### FDAP Income
| Field | Description |
|---|---|
| FDAP income | Dividends, I-Bond interest, royalties — taxed at flat 30% |
| FDAP withholding already remitted | Enter 0 for I-Bond / Treasury direct (no withholding at source) |

### US State Tax
| Field | Description |
|---|---|
| State | Select from dropdown — auto-fills the state income tax rate |
| State income tax rate | Override if your actual marginal rate differs |
| State withholding already paid | Usually $0 for NRAs — paid on filing state return |

### Property Sale (FIRPTA)
| Field | Description |
|---|---|
| Expected sale price | Gross sale price |
| Original purchase price | Your cost basis |
| Capital improvements | Renovations, additions — increases adjusted basis |
| Total depreciation claimed | Cumulative depreciation deducted — reduces basis, recaptured at 25% on sale |
| Selling costs | Realtor commissions, title, attorney fees — reduces taxable gain |
| Years owned | >1 year = long-term capital gains rates |
| Section 121 exclusion | Up to $500k (MFJ) or $250k (single) if used as primary home 2 of last 5 years |
| Filing status | Determines Section 121 exclusion cap |

---

## US NRA Tax Brackets (Reference)

### 2025 Federal (Form 1040-NR — Graduated ECI Rates)
| Bracket | Rate |
|---|---|
| $0 – $11,925 | 10% |
| $11,925 – $48,475 | 12% |
| $48,475 – $103,350 | 22% |
| $103,350 – $197,300 | 24% |
| $197,300 – $394,600 | 32% |
| $394,600 – $501,050 | 35% |
| Over $501,050 | 37% |

### FDAP Flat Rate
All passive FDAP income (dividends, interest, royalties) — **30% flat**, no brackets, no deductions.

### Long-Term Capital Gains (2025)
| Gain | Rate |
|---|---|
| Up to $48,350 | 0% |
| $48,350 – $533,400 | 15% |
| Over $533,400 | 20% |

---

## Important Dates & Deadlines

### US
| Deadline | Event |
|---|---|
| April 15 | US individual tax return due (interest accrues from this date even for NRAs) |
| June 15 | Extended filing deadline for NRAs with no US withholding |
| Before closing | File Form 8288-B to reduce FIRPTA withholding if actual gain < 15% of sale price |

### India
| Deadline | Event |
|---|---|
| June 15 | First advance tax installment — 15% of estimated annual liability |
| September 15 | Second installment — cumulative 45% |
| December 15 | Third installment — cumulative 75% |
| March 15 | Final installment — 100% |
| Before ITR | File Form 67 to claim DTAA credit |
| Before ITR | File Form 10-EE to elect Section 89A 401(k) deferral |

---

## Forms Referenced

| Form | Purpose |
|---|---|
| **Form 1040-NR** | US Non-Resident Alien Income Tax Return — filed with IRS |
| **Form 1099-R** | Reports 401(k) / IRA distributions — box 4 shows withholding |
| **Form 8288-B** | Application for withholding certificate to reduce FIRPTA withholding before closing |
| **Form 67** | Filed with India ITR to claim DTAA foreign tax credit |
| **Form 10-EE** | India election to defer taxation of retirement income under Section 89A |

---

## Limitations & Caveats

- **NRA graduated rates are used** for ECI — verify with your CPA whether the India-US DTAA Article 20 periodic pension exemption applies to your specific 401(k) withdrawal structure (periodic vs lump sum)
- **3.8% Net Investment Income Tax (NIIT)** — NRAs are generally exempt; not modeled
- **State taxes** are computed at a flat rate on ECI + FDAP — actual state liability may vary based on state-specific deductions and filing rules
- **India figures** use an approximate USD/INR conversion of ₹84 and exclude surcharge and 4% Health & Education Cess
- **FIRPTA refund timelines** are typically 6–12 months after filing Form 1040-NR
- **Section 121 exclusion** eligibility is subject to the 2-year ownership and use tests and the 2-year frequency rule
- This tool does **not** cover: state inheritance tax, gift tax, FBAR/FATCA obligations, or AMT

---

## Technical Details

- **Single-file HTML application** — no server, no backend, no data sent anywhere
- All computation happens in your browser in JavaScript
- PDF export powered by [jsPDF](https://github.com/parallax/jsPDF) (CDN-loaded)
- Dark mode supported via CSS `prefers-color-scheme`
- No cookies, no tracking, no analytics

---

## Uploading to GitHub Pages

1. Rename `NRI_Tax_Estimator.html` to `index.html`
2. Create a new GitHub repository (e.g. `nri-tax-estimator`)
3. Upload `index.html` and `README.md` to the repository root
4. Go to **Settings → Pages → Deploy from branch → main → / (root) → Save**
5. Your app will be live at `https://yourusername.github.io/nri-tax-estimator/`

To update the app, simply re-upload `index.html` — GitHub Pages redeploys automatically within a minute.

---

## Changelog

| Version | Changes |
|---|---|
| v1.0 | Initial release — rental income, FDAP, RNOR/ROR India tax, DTAA credit, PDF export |
| v1.1 | Added property tax input field |
| v1.2 | Added age-based 401(k) early withdrawal penalty (IRC §72(t)) |
| v1.3 | Added property sale / FIRPTA section with Section 121 exclusion and depreciation recapture |
| v1.4 | Added IRS withholding reconciliation — balance due or refund clearly separated from gross obligation |
| v1.5 | **Corrected 401(k) tax treatment** — reclassified from FDAP (flat 30%) to ECI (graduated NRA rates); 401(k) now combined with net rental income for correct Form 1040-NR computation |
| v1.6 | Added US state income tax — all 50 states + DC dropdown with pre-filled rates, combined federal + state summary |

---

## License

This tool is provided free of charge for personal planning use. No warranty is provided. The author is not responsible for any tax filings made in reliance on estimates produced by this tool.
