# 💳 Beyond Card Count
### HDFC Bank Credit & Debit Card Usage Intelligence | 2026

**An end-to-end banking analytics project** transforming RBI card statistics into actionable insights through **MySQL · Power Query · DAX · Power BI**.

> [!NOTE]
> **Portfolio case study** · January–October 2026 · 65 banks · 634 bank-month observations · 4 interactive dashboard pages

---

## ✨ At a Glance

| 📌 Scope | 📊 Analytics | 🎯 Business Focus |
| :--- | :--- | :--- |
| 10 months of RBI data | 4-page Power BI experience | Card growth and market share |
| 65 banks across 5 types | MySQL + DAX measures | Spend intensity and digital adoption |
| 634 validated records | Peer comparisons | Debit-card cash dependence |

## 👨‍🎓 Project & Author

| Detail | Information |
| :--- | :--- |
| **Student Name** | **Tamil Selvan** |
| **Student Code** | **AF05360599** |
| **Training Organization** | **ANUDIP FOUNDATION** |
| **Course** | **DATA ANALYTICS WITH AI** |
| **Project Name** | **HDFC Card Usage Intelligence 2026** |
| **Repository** | `hdfc-card-usage-intelligence-2026` |

## 🧭 Explore the Project

- [Business Questions](#-project-objectives)
- [Dataset & Quality](#-data-source--scope)
- [Tools & Workflow](#-tools--skills)
- [Dashboard Gallery](#-power-bi-dashboard-gallery)
- [October 2026 KPIs](#-key-hdfc-metrics-october-2026)
- [Business Insights](#-major-findings)
- [Recommendations](#-business-recommendations)
- [Repository Setup](#-repository-files)

---

## 🎯 Project Objectives

- Measure credit card growth and market share across the observation period.
- Analyze monthly credit spend per card and average transaction value.
- Compare HDFC Bank with SBI, ICICI Bank, and Axis Bank.
- Examine online, point-of-sale (POS), and ATM cash usage.
- Convert data-backed findings into practical business recommendations.

## 🗂 Data Source & Scope

**Source:** [Reserve Bank of India](https://www.rbi.org.in/), bank-wise ATM, POS, and card statistics, January–October 2026.

- **Granularity:** Bank-month aggregated records, not individual customers.
- **Size:** 634 rows, 65 banks, 5 bank types, 29 columns in the cleaned fact dataset.
- **Quality controls:** Monthly totals reconciled against RBI totals; duplicate files detected using checksums; missing months and partial-period banks flagged; units normalized from ₹ thousand to ₹ crore where needed.

## 🛠 Tools & Skills

| Tool | Application |
| --- | --- |
| MySQL | Store bank-month records and dimension tables |
| Power Query | Clean datasets, assign types, check gaps and duplicates |
| Power BI | Develop interactive dashboard pages and slicers |
| DAX | Calculate KPIs, spend ratios, and market shares |
| Claude & Microsoft Copilot | AI-assisted analysis, with source figures manually checked |

## 🔄 Workflow

1. Collect and consolidate ten monthly RBI source files.
2. Validate totals, duplicates, month coverage, and measurement units.
3. Load the clean CSV into a MySQL model: `bank_card_monthly`, `dim_bank`, and `dim_month`.
4. Connect the tables to Power BI; clean with Power Query and define relationships.
5. Write DAX measures for closing card base, spending, market share, and channel mix.
6. Build four dashboard pages and interpret the results.

> **Important modeling rule:** Card counts are month-end stocks. Summing outstanding cards across ten months overstates the actual closing card base. Use the selected closing month instead.

## 📸 Power BI Dashboard Gallery

**Four views. Four business questions. One connected analytical story.**

The screenshots below are extracted from pages 10–13 of the supplied presentation. Each screenshot appears immediately below its dashboard title; the actual image files are bundled in `images/`.

### 01 · Executive Overview

![Executive Overview dashboard](<img width="1599" height="899" alt="Executive overview " src="https://github.com/user-attachments/assets/194dbcf0-63d7-43d4-889c-5997bd07d222" />
)

**Question:** How big is the card portfolio, and how is it changing?

Overall credit/debit card volumes, monthly trends, spending, ATM withdrawals, and key highlights.

### 02 · Spend and Usage Analysis

![Spend and Usage Analysis dashboard](<img width="2576" height="1159" alt="Page2_Spend_and_Usage_Analysis" src="https://github.com/user-attachments/assets/2b79128a-46c6-46b0-ae6b-16f36723747a" />
)

**Question:** How much value does each card generate?

Credit and debit card spend, monthly comparisons, spend per card, average ticket size, and top spending banks.

### 03 · Digital Channel Insights

![Digital Channel Insights dashboard](<img width="2576" height="1159" alt="Page3_Digital_Channel_Insights" src="https://github.com/user-attachments/assets/e19eb5d2-8be9-4503-9421-782783608e30" />
)

**Question:** Are payments happening online, at POS, or as cash withdrawals?

Online and POS spend, online share, monthly changes, and ATM cash metrics.

### 04 · Peer Bank Benchmarking

![Peer Bank Benchmarking dashboard](<img width="2576" height="1159" alt="Page4_Peer_Bank_Benchmarking" src="https://github.com/user-attachments/assets/cd8b5cd9-2f76-4bbc-a4cc-16a3435da9ce" />
)

**Question:** How does HDFC perform against major peers?

HDFC share of credit cards, bank-type market shares, and comparisons with SBI, ICICI Bank, and Axis Bank.

## 📈 Key HDFC Metrics (October 2026)

| KPI | Value |
| --- | ---: |
| Credit cards outstanding | **27.43 million** |
| Debit cards outstanding | **~65.0 million** |
| Credit card spend | **₹70,115 crore** |
| Share of credit cards outstanding | **21.6%** |
| Monthly credit spend per card | **₹25,559** |
| Online spend share, combined credit-and-debit metric | **63.5%** |
| Average ticket size, combined credit-and-debit metric | **₹4,392** |
| ATM cash share of debit card use | **72.7%** |

*These values are reported in the supplied project presentation, based on computations from the cleaned RBI data.*

## 💡 Major Findings

1. **Market share declined:** HDFC credit card base grew **5.1%** (26.11M to 27.43M), while the overall market grew **8.6%** (116.65M to 126.72M). Its share moved from **22.4% to 21.6%**.
2. **High spending intensity:** HDFC monthly credit spend per card was **₹25,559**, compared with a market average of **₹19,334** in October 2026.
3. **Digital comparison:** Online spending represented **64.7%** of HDFC credit card spending, versus **74.4%** at ICICI Bank.
4. **Cash-heavy debit usage:** ATM cash made up **72.7%** of HDFC debit card use, against **85.2%** across all banks in the analysis.

## 🚀 Business Recommendations

- Focus on both card-base growth and quality of spending engagement.
- Encourage active POS and online credit card usage with targeted rewards.
- Explore e-commerce promotions to improve online channel penetration.
- Encourage debit customers to adopt more cashless purchases when appropriate.

*These are the analyst's suggestions, not official HDFC Bank policies or statements.*

## 📁 Repository Files

```text
hdfc-card-usage-intelligence-2026/
├── README.md
└── images/
    ├── executive-overview.png
    ├── spend-and-usage-analysis.png
    ├── digital-channel-insights.png
    └── peer-bank-benchmarking.png
```

**GitHub setup:** Upload `README.md` and the complete `images` folder together to the repository root. The relative image paths above will then render in the README. SQL scripts, DAX measures, and the live Power BI report are described in the source presentation as available on request, so they are not falsely listed as included files.

## 📚 Credits & Disclaimer

- **Prepared by:** Tamil Selvan · **AF05360599** · **ANUDIP FOUNDATION** · **DATA ANALYTICS WITH AI**
- **Data:** Reserve Bank of India bank-wise card statistics (January–October 2026).
- **Screenshot source:** *Beyond Card Count: HDFC Bank Credit and Debit Card Usage Intelligence (2026)*, project presentation by Tamil Selvan, pages 10–13.

This is an independent educational portfolio project using public aggregated data; it is not endorsed by HDFC Bank or RBI and contains no customer-level records.
