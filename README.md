# Dynamic Invoice Allocation Excel Template & Multi-Entity Cost Distribution System

<img width="1920" height="790" alt="Dynamic Invoice Allocation Excel Template Overview" src="https://github.com/user-attachments/assets/3a80f546-ec3c-47a2-a89f-c0ecc823e961" />

![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)
![Platform](https://img.shields.io/badge/Platform-Excel%20%2B%20Browser%20Trial-success)
![Tool](https://img.shields.io/badge/Tool-Financial%20Decision%20Support-orange)

A rules-based **invoice allocation Excel template** and **multi-entity cost distribution system** built for corporate finance teams, fund administrators, real estate asset managers, and family office accountants. Allocate supplier invoices accurately across assets, funds, SPVs, operating companies, and geographies using a single centralized calculation engine—producing reconciled, audit-ready journal prep data without maintaining duplicated worksheets or manually refreshing Pivot Tables.

> **Try the workflow:** [Open the interactive browser trial](https://hyvoid.github.io/multi-entity-expense-allocation/) — Explore a representative invoice allocation workflow in your browser. This experience demonstrates the core allocation logic and review flow; it does not include the full analysis capabilities, offline workbook structure, or reusable master-data sheets of the Excel workbook.
>
> **Use the Excel workbook:** [Get the Multi-Entity Cost Distribution Excel Template (.xlsx)](https://www.theseusworkshop.com/l/vooco?utm_source=github&utm_medium=GitHub%20README&utm_campaign=readme%20new%20launch&utm_content=invoice-allocation-calculator) — Run the full offline allocation engine on your own portfolio and invoice data, with complete audit trails, validation checks, and dynamic Fund and Geography summaries.

---

## Browser Trial vs. Excel Workbook at a Glance

The browser trial and the Excel workbook follow the same underlying allocation methodology—decoupling asset master data, invoice inputs, and allocation rules. The browser trial lets you walk through a representative allocation scenario online, while the downloadable `.xlsx` workbook provides the complete, reusable month-end accounting environment for real financial data.

| Capability / Component | Browser Trial (GitHub Pages) | Excel Workbook (`.xlsx`) |
|---|:---:|:---:|
| **Best For** | Exploring how the allocation rules and workflow operate | Running recurring month-end cost distribution on real portfolios |
| **Offline Use & Data Control** | Runs in browser for interactive exploration (use synthetic data only) | Runs locally in Excel; financial records stay in your own files |
| **Save & Reuse Work** | Session-oriented trial walkthrough | Full local saving, versioned monthly closes, and reusable master data |
| **Centralized Allocation Engine** | Representative web workflow demonstration | Full dynamic-array engine (`LET`, `FILTER`, `REDUCE`, `LAMBDA`, `SWITCH`) |
| **Allocation Methodologies** | Illustrative methodology preview | Full switching across Asset Count, Capacity, and Ownership Capacity |
| **VAT & Currency Configuration** | Basic demonstration | Global Settings sheet plus invoice-level VAT rate overrides |
| **Data Health & Mapping Validation** | Basic demonstration | Automated `Unmapped Target` guard flags and input validation rules |
| **Audit Trail (`Allocation Detail`)** | Representative output view | Complete line-by-line lineage linking Net, VAT, and Gross to source invoices |
| **Management Reporting (`Allocation Summary`)** | Basic summary view | Dynamic Fund and Geography summaries (`UNIQUE`, `SORT`, `SUMIFS`)—no Pivot Tables |
| **Access Route** | [Launch Browser Trial](https://hyvoid.github.io/multi-entity-expense-allocation/) | [Get the Excel Template (.xlsx)](https://www.theseusworkshop.com/l/vooco?utm_source=github&utm_medium=GitHub%20README&utm_campaign=readme%20new%20launch&utm_content=invoice-allocation-calculator) |

---

## What It Helps You Track

This workbook bridges raw supplier invoices and General Ledger (GL) journal preparation. It maps recurring multi-entity cost-sharing bottlenecks to structured, verifiable spreadsheet outputs.

| Finance Question / Cost Allocation Bottleneck | What the Workbook Handles | Output or Decision Supported |
|---|---|---|
| **How should shared overhead be split consistently across entities?** | **Centralized Allocation Rules Engine:** Applies one global methodology (*Asset Count*, *Capacity*, or *Ownership Capacity*) across all incoming supplier invoices from the `Settings` sheet. | Standardized intercompany billing and verifiable compliance with fund or group expense policies. |
| **Where did each allocated line item originate?** | **End-to-End Invoice Lineage:** Preserves original invoice metadata and tracks allocated Net, VAT, and Gross amounts back to the originating supplier bill in `Allocation Detail`. | Audit-ready journal preparation records that simplify external auditor reviews and month-end closes. |
| **How do VAT rules work when specific invoices differ from the default rate?** | **Global Rate + Invoice-Level Override:** Applies the default VAT rate from `Settings` automatically while allowing individual invoices in `Invoice Input` to specify a custom VAT rate. | Accurate tax and gross cost attribution without editing formulas per transaction. |
| **Which funds or regions carry the heaviest cost burden this period?** | **Dynamic Fund & Geography Summaries:** Generates management-ready totals by Fund and Geography using `UNIQUE()`, `SORT()`, and `SUMIFS()` without Pivot Table refreshes. | Immediate multi-entity cost visibility for controllers, asset managers, and investors. |
| **Are any invoices silently dropped due to misspelled or missing entities?** | **Data Health & Mapping Validation:** Cross-checks every billing entity against `Asset Import` and surfaces missing matches as explicit `⚠ Unmapped Target` warning records. | Prevents orphaned overhead costs and silent reconciliation gaps before ERP posting. |

---

## Quick Start Workflow

Follow four sequential steps to move from raw accounting exports to reconciled, GL-ready allocation summaries:

1. **Configure Global Allocation Rules (`Settings`)**
   Define the workbook's single source of truth: set your default VAT rate, currency symbol, and primary *Allocation Basis* (*Asset Count*, *Capacity*, or *Ownership Capacity*). Updating a parameter here recalculates the entire workbook automatically.
2. **Import Master Data and Supplier Invoices (`Asset Import` & `Invoice Input`)**
   Paste your portfolio asset register (including entity mapping, ownership percentages, and physical capacity) into `Asset Import`, and paste raw supplier bills from ERP exports or CSV files into `Invoice Input`. Dynamic ranges expand automatically as rows are added.
3. **Audit Distributed Lines and Mapping Health (`Allocation Detail` & `Allocation Summary`)**
   Review the auto-generated line-level breakdown in `Allocation Detail` and rolled-up Fund and Geography totals in `Allocation Summary`. Check for any `⚠ Unmapped Target` flags to resolve entity naming mismatches before closing the period.
4. **Reconcile Totals and Export GL Journal Prep Data**
   Confirm that allocated Net, VAT, and Gross totals tie back to the original supplier invoices with zero variance, then export the structured allocation lines for import into your central ERP or accounting platform.

> **Browser trial vs. workbook scope:** You can try the core allocation concept—testing how rules split sample invoice costs across entities—in the [interactive browser trial](https://hyvoid.github.io/multi-entity-expense-allocation/). Managing full asset registers, pasting monthly ERP invoice exports, auditing invoice-level VAT overrides, and generating reusable Fund and Geography summaries require the Excel workbook (`.xlsx`).

---

## The Business Logic & Methodology

This system is built on three management accounting principles:

1. **Decoupling Source Data from Calculation Logic:** Raw supplier invoices (the *What*) and asset master registers (the *Where*) live in isolated input layers, while a centralized engine handles the distribution (the *How*).
2. **Pro-Rata & Activity-Based Costing (ABC) Readiness:** Physical or economic drivers—such as asset count, operational capacity, or ownership-weighted capacity—translate directly into proportional financial ratios.
3. **Immutable Audit Trails:** Every allocated fraction retains a direct, traceable link to its source invoice's Net, VAT, and Gross amounts to satisfy internal controls and external audit reviews.

### The Industry Logic Behind Multi-Entity Invoice Allocation (and 3 Costly Blind Spots)

> **Operational Principle:** Cost allocation logic belongs in one centralized rules engine—not scattered across entity-specific tabs—and every invoice dollar must reconcile visibly to either a valid asset or an explicit exception.

Even experienced finance teams regularly run into three structural traps when managing multi-entity overhead in spreadsheets:

#### 1. Worksheet Proliferation (Copying Entity-Specific Tabs)
- **What happens in practice:** A new SPV or operating company is acquired, so someone duplicates an existing allocation worksheet to get through month-end quickly.
- **Why the common approach fails:** Calculation logic becomes embedded inside separate tabs. Months later, when VAT handling or an allocation rule changes, only some tabs get updated—leaving the organization running conflicting versions of its own methodology.
- **The consequence:** Inconsistent intercompany charges, fragile workbooks, and tedious multi-tab audits.
- **How this workbook addresses it:** One dynamic-array `Allocation Engine` processes all billing entities simultaneously. Adding a new company only requires appending rows to `Asset Import`—never duplicating formulas or tabs.

#### 2. Equal-Split Distortion (Assuming Equal Allocation Is Always Fair)
- **What happens in practice:** Shared maintenance, management, or advisory invoices are divided equally across all assets under an operating company.
- **Why the common approach fails:** Equal splits ignore operational scale and economic ownership. For example, consider an illustrative **£240,000** annual maintenance invoice across four solar assets with ownership capacities of **60 MW, 30 MW, 20 MW, and 10 MW** (120 MW total). An equal split charges **£60,000** to every asset—understating the 60 MW asset (which economically carries **50%**, or **£120,000**) while tripling the charge on the 10 MW asset (economically **8.33%**, or **£20,000**).
- **The consequence:** Distorted asset-level margins, misstated SPV profitability, and disputes during investor or partner reviews.
- **How this workbook addresses it:** The `Settings` sheet lets you switch dynamically between *Asset Count*, *Capacity*, and *Ownership Capacity* via a `SWITCH()` selector without altering downstream reporting tabs.

#### 3. Silent Lookup Failures (Assuming Imported Data Is Always Complete)
- **What happens in practice:** Invoices are pasted from an ERP export where one supplier bill carries a slightly misspelled billing entity or references a newly formed SPV not yet added to the master table.
- **Why the common approach fails:** Standard lookup spreadsheets return empty results or omit unmatched rows from Pivot Tables. Management summaries still look visually clean while part of the invoice pool quietly disappears.
- **The consequence:** Uncaptured overhead costs, understated expenses in entity P&Ls, and painful post-close variances.
- **How this workbook addresses it:** Before allocation lines are finalized, `FILTER()` validates entity membership against `Asset Import`. Unrecognized entities generate an explicit **`⚠ Unmapped Target`** record so missing master-data relationships are corrected prior to financial posting.

### Why Understanding Pro-Rata Allocation Is Easy — But Applying It Manually Breaks Down

Dividing one invoice by four percentages takes seconds. The challenge appears during recurring month-end closes when multiple operational variables shift at the same time:

| Interacting Factor | What Goes Wrong in a Manual / DIY Spreadsheet | How This Workbook Handles It |
|---|---|---|
| **Changing Portfolio Structure** | Adding or divesting an asset forces manual formula dragging, range edits, and re-checking that ratios sum to 100%. | `Asset Import` acts as a dynamic master table; `FILTER()` and dynamic spill arrays automatically recalculate denominators and splits. |
| **Switching Allocation Bases** | Moving from equal split to capacity- or ownership-weighted allocation requires rewriting formulas across multiple columns or tabs. | A single `Settings` parameter drives a `SWITCH()` block inside `Allocation Engine`, updating every allocated line consistently. |
| **Mixed VAT / Tax Treatments** | Hardcoding tax rates into invoice rows leads to missed overrides or stale default rates across periods. | `Invoice Input` applies the global default VAT rate from `Settings` automatically while honoring invoice-specific overrides when entered. |
| **Entity Naming Drift** | Minor spelling discrepancies between ERP exports and master lists cause silent lookup blanks and unallocated spend. | Missing matches trigger an explicit `⚠ Unmapped Target` warning row rather than dropping the invoice silently. |
| **Multi-Dimensional Rollups** | Rebuilding or refreshing Pivot Tables by Fund and Geography introduces stale caches or broken reference ranges. | `Allocation Summary` dynamically builds sorted Fund and Geography lists with `UNIQUE()`, `SORT()`, and `SUMIFS()`—updating live on recalculation. |
| **Line-to-Invoice Reconciliation** | Tracing a $0.01 rounding discrepancy or verifying total allocated gross spend across dozens of tabs becomes manual detective work. | Every allocated row stays mathematically tied to its source invoice's Net, VAT, and Gross amounts in `Allocation Detail`. |

### Everyday DIY Spreadsheets vs. This Workbook

Manual spreadsheets can work for a single static entity with a handful of bills. Once multiple SPVs, funds, or changing asset structures are involved, structural differences matter:

| Real-World Month-End Challenge | Common DIY / Manual Spreadsheet Approach | How This Workbook Handles It |
|---|---|---|
| **Managing Multiple Legal Entities** | Separate tabs or copied calculators per SPV, requiring manual synchronization whenever rules change. | One centralized `Allocation Engine` routes every supplier invoice to matching assets based on the billing entity. |
| **Updating Portfolio Asset Lists** | Manually inserting rows, expanding sum ranges, and checking percentage totals before running allocations. | Append new assets to `Asset Import`; ownership capacities and proportional splits recalculate automatically. |
| **Reconciling Journal Prep Totals** | Cross-checking distributed amounts across separate tabs and manually hunting for unallocated invoices. | Auto-reconciled `Allocation Detail` and `Allocation Summary` outputs keep every line locked to source invoice totals, with explicit unmapped-entity flags. |
| **Audit & Review Traceability** | Reviewers inspect pasted values or fragmented lookup chains across multiple sheets. | Isolated input sheets feed one transparent formula engine, preserving full invoice-to-asset lineage from input to summary. |

---

## Who Uses This Workbook & Supported Scenarios

### Intended Users & Workflows

- **Corporate Finance Teams & Group Controllers:** Distribute centralized operating expenses and shared services across subsidiaries, cost centers, and operating entities for consistent intercompany billing without rebuilding Pivot Tables each month.
- **Private Equity & Fund Administrators:** Route legal, audit, advisory, and management fees across investment vehicles (SPVs) and funds using asset count, physical capacity, or ownership-weighted methodologies.
- **Real Estate & Infrastructure Asset Managers:** Allocate portfolio-level maintenance, insurance, and utility invoices across operating properties or renewable energy assets while maintaining an investor-ready audit trail.
- **Family Office Accountants:** Standardize overhead distribution across family trusts and holding entities prior to preparing monthly ERP journal entries.

### Scope & Boundaries

- **What this workbook supports:** Multi-entity expense and supplier invoice allocation, configurable pro-rata rules (Asset Count, Capacity, Ownership Capacity), global VAT with invoice-level overrides, unmapped-entity exception flagging, and dynamic Fund/Geography reporting for journal preparation.
- **What is outside scope:** This workbook is a spreadsheet-based allocation and journal-prep tool. It is not a direct ERP API integration, an accounts-payable approval system, or a multi-currency FX translation/revaluation subledger (all invoices in a single run are evaluated under the configured workbook currency).

---

## Technical Details

<details>
<summary><strong>Click to expand: Workbook architecture, worked example, formula reference, and validation rules</strong></summary>

### Workbook Architecture

The Excel workbook enforces a strict separation between user guidance, configuration, master data, transaction inputs, calculation logic, and reporting outputs.

```text
                User Guidance
                     │
                     ▼
              Instructions Sheet
                     │
      ┌──────────────┴──────────────┐
      ▼                             ▼
 Settings                    Asset Import
      │                             │
      └──────────────┬──────────────┘
                     ▼
              Invoice Input
                     │
                     ▼
          Allocation Engine
                     │
          ┌──────────┴──────────┐
          ▼                     ▼
 Allocation Detail      Allocation Summary
```

| Layer | Worksheet | Primary Responsibility |
|---|---|---|
| Guidance | `Instructions` | Operating procedures and troubleshooting guidance |
| Configuration | `Settings` | Default VAT rate, currency symbol, and global allocation methodology |
| Master Data | `Asset Import` | Single source of truth for asset metadata, entity mapping, ownership %, and capacity |
| Transaction Input | `Invoice Input` | Raw supplier invoice entry and optional invoice-level VAT overrides |
| Calculation | `Allocation Engine` | Dynamic-array invoice distribution engine |
| Detailed Output | `Allocation Detail` | Line-by-line auditable allocation records tied to source invoices |
| Decision Support | `Allocation Summary` | Dynamic Fund and Geography reporting without Pivot Tables |

### Data Flow

```text
Settings
        \
Asset Import ---> Allocation Engine ---> Allocation Detail
        /                           \
Invoice Input -----------------------> Allocation Summary
```

Validation runs before reporting: invoices cannot be allocated to assets unless the billing entity exists in `Asset Import`.

---

### Worked Example (Illustrative Scenario)

A renewable energy investment manager receives an annual maintenance invoice totaling **£240,000** before VAT, billed to the operating company overseeing four solar assets. **Ownership Capacity** is selected in `Settings`.

**Asset Master (`Asset Import`):**

| Asset | Ownership Capacity (MW) | Calculated Ratio | Allocated Net |
|---|---:|---:|---:|
| Asset A | 60 | 50.00% | £120,000 |
| Asset B | 30 | 25.00% | £60,000 |
| Asset C | 20 | 16.67% | £40,000 |
| Asset D | 10 | 8.33% | £20,000 |
| **Total** | **120** | **100.00%** | **£240,000** |

VAT is calculated using either the invoice-specific override or the global VAT rate from `Settings`. The resulting rows immediately feed `Allocation Detail` and `Allocation Summary` (by Fund and Geography) while preserving full lineage back to the original supplier invoice.

---

### Formula Reference

#### Settings & Configuration
- **Default VAT Rate:** Referenced by `Invoice Input` and `Allocation Engine`. Applied whenever an invoice leaves the override column blank:
  ```excel
  IF(VAT_Override="", Default_VAT_Rate, VAT_Override)
  ```
- **Default Allocation Basis:** Drives a dynamic `SWITCH()` selector supporting `Asset Count`, `Capacity`, and `Ownership Capacity` without modifying downstream formulas.

#### Asset Import
- **Ownership Capacity:** Multiplies Ownership % (`G`) by Capacity (`H`) dynamically as rows are added:
  ```excel
  =IF(A2:A100000="","",G2:G100000*H2:H100000)
  ```

#### Invoice Input
- **Taxable Net:**
  ```excel
  =IF(A2:A100000="","",E2:E100000*F2:F100000)
  ```
- **VAT Amount** (honors invoice-level VAT override in column `H`, falling back to `Settings!$B$4`):
  ```excel
  =IF(A2:A100000="","",I2:I100000*IF(H2:H100000="",Settings!$B$4,H2:H100000))
  ```
- **Gross Amount:**
  ```excel
  =IF(A2:A100000="","",I2:I100000+J2:J100000)
  ```

#### Allocation Engine
Implemented as a single dynamic-array formula using modern Excel functions:

| Function | Role in the Engine |
|---|---|
| `LET` | Defines intermediate variables for readability and performance |
| `FILTER` | Matches assets belonging to the selected billing entity |
| `REDUCE` | Iterates across every active imported invoice |
| `LAMBDA` | Encapsulates reusable row-level allocation logic |
| `SWITCH` | Selects the configured allocation methodology dynamically |
| `MAKEARRAY` | Generates proportional allocation rows automatically |
| `HSTACK` / `VSTACK` | Assembles output columns and stacks invoice allocation blocks |

**Ratio Calculations:**
- **Asset Count:** `1 / Number of Matching Assets`
- **Capacity:** `Asset Capacity / Total Matching Capacity`
- **Ownership Capacity:** `Asset Ownership Capacity / Total Matching Ownership Capacity`

Calculated ratios multiply source Net, VAT, and Gross amounts to produce reconciled allocation records.

#### Summary Sheets
- **Dynamic Dimensions:** `UNIQUE()`, `SORT()`, and `FILTER()` generate complete Fund and Geography reporting lists automatically.
- **Totals:** `SUMIFS()` aggregates Net, VAT, and Gross without requiring Pivot Tables.

---

### Validation Rules & Automatic Guard Conditions

| Field | Validation Rule | Error / Guard Behavior |
|---|---|---|
| Invoice Number | Cannot be blank for active records | Blank row ignored |
| Invoice Date | Must be a valid Excel date | User correction required |
| Quantity | Must be numeric and `>= 0` | Calculation prevented |
| Unit Price | Must be numeric | Calculation prevented |
| Allocation Target | Must match an existing `Company to Invoice` | Warning record generated (`⚠ Unmapped Target`) |
| VAT Override | Blank or valid percentage | Falls back to Default VAT rate |
| Company to Invoice | Must exist in `Asset Import` | Allocation blocked / flagged |
| Ownership % | Between 0% and 100% | Invalid values excluded |
| Capacity | Must be positive (`> 0`) | Capacity allocation unavailable |
| Ownership Capacity | Formula-generated only | Protected calculated column |
| Default VAT Rate | Between 0% and 100% | Configuration warning |
| Allocation Basis | `Asset Count` / `Capacity` / `Ownership Capacity` | Defaults to `Asset Count` |

**Automatic Guard Conditions:**
- Empty invoice rows and empty asset rows are ignored automatically.
- Unrecognized billing entities generate an explicit **`⚠ Unmapped Target`** record instead of failing silently.
- Dynamic spill arrays expand automatically without manually copying formulas.
- Summary dashboards refresh automatically upon workbook recalculation, reconciling back to originating invoice totals.

### Browser Trial Scope Note

The GitHub Pages deployment (`https://hyvoid.github.io/multi-entity-expense-allocation/`) is a browser-based interactive walkthrough designed to demonstrate how allocation rules distribute sample invoices. It is intentionally scoped as a trial experience and does not replicate the full multi-sheet Excel architecture, dynamic-array workbook formulas, or local file management of the `.xlsx` template.

</details>

---

## Questions, Feedback & Ongoing Product Updates

This product is maintained and improved through practical use and user feedback. If you use the workbook or explore the browser trial, you can ask questions, suggest workflow improvements, report issues, or follow product updates through the links below:

- **Questions & workflow fit:** [Ask a question](https://github.com/HyVoid/business-decision-toolbox/discussions/categories/questions)
- **Ideas & improvements:** [Suggest an improvement](https://github.com/HyVoid/business-decision-toolbox/discussions/categories/ideas)
- **Report a bug or issue:** [Open the product issue form](https://github.com/HyVoid/multi-entity-expense-allocation/issues/new?template=bug-report.yml) *(include the workbook version, affected worksheet or workflow step, expected vs. actual result, and reproducible steps)*
- **Product updates & changelog:** [Follow product updates](https://github.com/HyVoid/business-decision-toolbox/discussions/categories/product-updates)

*Privacy reminder: Use synthetic or adequately de-identified data only when reporting issues or asking questions. Do not publish raw workbooks, supplier invoices, legal entity identifiers, fund or SPV details, tax IDs, bank details, audit workpapers, credentials, or confidential journal entries in public GitHub issues or discussions. For browser-based trials, do not infer data storage or retention behavior from the interface alone—use synthetic data when testing.*

---

## About Theseus Workshop

**Practical industry frameworks, simplified into everyday Excel tools.**

Theseus Workshop turns established business and operational logic into practical, lightweight decision tools. Our focus is to make useful analysis accessible through familiar spreadsheets, with clear workflows and without unnecessary software complexity.

- **Get this tool:** [Multi-Entity Cost Distribution Excel Template](https://www.theseusworkshop.com/l/vooco?utm_source=github&utm_medium=GitHub%20README&utm_campaign=readme%20new%20launch&utm_content=invoice-allocation-calculator)
- **Browse all toolkits:** [Theseus Workshop](https://theseusworkshop.com)

### Companion Tools

Explore related tools that support adjacent corporate finance, fund administration, and multi-entity accounting decisions:

- **[assisted-living-cost-allocation-excel](https://github.com/HyVoid/assisted-living-cost-allocation-excel)** — Allocate shared corporate expenses across individual operating units while preserving source transactions and reconciling unit-level margins to company totals.
- **[investment-pool-nav-excel-template](https://github.com/HyVoid/investment-pool-nav-excel-template)** — Track multi-participant investment pool ownership continuously using NAV-based unit accounting.
- **[3-statement-financial-model-excel](https://github.com/HyVoid/3-statement-financial-model-excel)** — Forecast integrated income statement, balance sheet, and cash flow scenarios by linking revenue, operating expenses, working capital, and debt.
- **[rolling-cashflow-forecast](https://github.com/HyVoid/rolling-cashflow-forecast)** — Forecast future cash liquidity and working-capital pressure under changing operational and financial assumptions.
- **[Real-Estate-Valuation-all-in-one-calculator](https://github.com/HyVoid/Real-Estate-Valuation-all-in-one-calculator)** — Evaluate property assets across multiple valuation methodologies alongside tax and capital expenditure assumptions.

---

## License

The documentation, repository assets, and browser trial source files in this repository are licensed under the **Apache License 2.0**. See the `LICENSE` file in this repository for the complete license text.

Please check the `LICENSE` file and the [Theseus Workshop product page](https://www.theseusworkshop.com/l/vooco?utm_source=github&utm_medium=GitHub%20README&utm_campaign=readme%20new%20launch&utm_content=invoice-allocation-calculator) for the applicable terms governing any downloaded `.xlsx` workbook package.

---

## Stay Connected with Theseus Workshop

This workbook is part of a wider collection of practical tools for recurring business decisions. **Theseus Workshop** turns established business and industry logic into straightforward Excel tools that everyday operators can use—without unnecessary software complexity.

If you would like to hear about new tools, practical workflow ideas, and updates from our work, you are welcome to follow along *(completely optional)*:

1. **Browse all toolkits:** [Theseus Workshop](https://theseusworkshop.com)
2. **Read the Journal:** [learn the magic here](https://blog.theseusworkshop.com/)
3. **subscribe to our latest updates:** [let's see what's cool next](https://theseusworkshop.com/subscribe)

Thank you again for being part of **Theseus Workshop**. We hope this workbook makes your month-end cost allocation and financial reporting clearer, smoother, and more rewarding.
