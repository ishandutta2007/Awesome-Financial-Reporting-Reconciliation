# Awesome-Financial-Reporting-Reconciliation

## Top Financial Reporting & Reconciliation Ecosystem



**Curated List of SaaS/Commercial Products & Open-Source GitHub Projects**  

*Focused on Automated Bank-to-Ledger & Payment-to-Payout Reconciliation, High-Volume Transaction Matching, Double-Entry Programmable Ledgers, Month-End Financial Close, Fuzzy Entity/Record Matching & Audit-Ready Reporting*  

**Last updated: December 2026**



This repository tracks notable **SaaS/commercial platforms** and **open-source projects** for **Financial Reporting & Reconciliation**. These matching engines, programmable double-entry ledgers, close-management workbenches, and data quality pipelines automate the hardest part of financial operations—reconciling millions of Stripe/Adyen/Razorpay payment settlements, bank statements (MT940/CAMT.053/CSV/OFX), and ERP sub-ledgers with zero-penny variance, flagging breaks and exceptions, and producing audit-ready close schedules.



**Examples** include Stripe Reporting (Balance & Payout Reconciliation), BlackLine, FloQast, Trintech (Cadency & Adra), ReconArt, Ledge, Modern Treasury, Numeric, OneStream, and AutoRek (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, programmable double-entry financial ledgers & reconciliation engines (Formance Ledger, TigerBeetle, Blnk, Apache Fineract), ERP bank-reconciliation suites (ERPNext, Odoo Community, Actual Budget, Firefly III, hledger/Beancount), high-volume SQL/fuzzy matching & data-quality tools (dbt Core, DuckDB, Great Expectations, Splink), and close-management workbenches (Grist, Plane, Paperless-ngx) — ideal for financial controllers, FinTech ledger architects, payment operations leads, and internal auditors.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## SaaS/Hosted Platforms

| Platform | Description | Starting Price | Free Tier / Trial Limits |
| :--- | :--- | :--- | :--- |
| **[Stripe Reporting (Balance, Payout & Revenue Reconciliation)](https://stripe.com)** | Automated payment and settlement reporting suite itemizing gross charges, processing fees, refunds, disputes, FX conversions, and net bank payouts with direct ERP/warehouse sync. | **Stripe Sigma:** $10/mo (annual) or $15/mo (monthly) for up to 250 charges; **Revenue Recognition:** ~$45/mo (scales with billing volume) | 30-day free trial for Sigma and Revenue Recognition; free indefinitely in Stripe test mode/sandbox |
| **[BlackLine](https://blackline.com)** | Industry-benchmark financial close and account reconciliation SaaS automating high-volume multi-way transaction matching, balance sheet substantiation, journal entry governance, and audit binder preparation. | ~$15,000–$18,000/yr (entry-level estimate; median ~$34,000–$77,000/yr) | No free tier or self-serve free trial; guided sales demo only |
| **[FloQast](https://floqast.com)** | Accounting workflow and close management platform built by former auditors uniting month-end close checklists, automated account reconciliations, Flux variance analysis, and SOX compliance controls. | ~$999/mo (~$12,000/yr entry-level estimate; median ~$24,000/yr) | No free tier or self-serve free trial; scheduled sales demo only |
| **[Trintech (Cadency & Adra)](https://trintech.com)** | Enterprise Record-to-Report (R2R) and financial reconciliation suite delivering automated bank/credit-card/intercompany matching, exception management, and close compliance. | **Adra:** ~$30,000/yr (mid-market estimate); **Cadency:** ~$300,000/yr (enterprise estimate) | No free tier, sandbox, or self-serve free trial; custom sales demo only |
| **[ReconArt](https://reconart.com)** | End-to-end enterprise reconciliation software handling bank, credit card, payment processor, intercompany, and balance sheet reconciliations with configurable matching rules and audit trails. | ~$300/user/mo (directory baseline estimate; edition-based annual subscription) | No free tier or self-serve free trial; customized product demo only |
| **[Ledge](https://ledge.co)** | Automated finance operations and continuous reconciliation platform connecting banks, payment processors, and ERPs to match transactions in real time without engineering maintenance. | Quote-based single platform SaaS fee with unlimited user seats (tailored to workflow/volume) | No free tier or self-serve free trial; sales-led demo only |
| **[Modern Treasury](https://moderntreasury.com)** | Payment operations and programmable double-entry ledger platform automating bank file initiation (ACH, Fedwire, SEPA, RTP), real-time bank statement reconciliation, and cash visibility. | ~$2,000/mo on annual commitments (platform access estimate; scales with volume) | No free trial for live funds; free developer sandbox/test environment available |
| **[Numeric](https://numeric.io)** | AI-driven financial close and accounting operations platform uniting month-end close checklists, automated account reconciliations, Flux variance explanations, and technical accounting guidance. | ~$30/user/mo (historical Essentials baseline; currently modular quote-based packages) | No free tier or self-serve free trial; sales-led demo only |
| **[OneStream](https://onestream.com)** | Unified Corporate Performance Management (CPM) platform uniting multi-entity financial consolidation, close management, account reconciliations, and statutory reporting in one system. | ~$50,000–$100,000/yr (entry-level estimate; average enterprise ~$150,000–$300,000/yr) | No free tier or self-serve free trial; scheduled custom demo only |
| **[AutoRek](https://autorek.com)** | High-volume financial controls, data management, and regulatory reconciliation platform engineered for banking, payments, insurance, and asset management institutions. | Quote-based enterprise licensing (tailored to modules, data volume/rows, and user seats) | No free tier or self-serve free trial; customized demo via sales or Azure Marketplace |



## Open-Source GitHub Projects



- **[Formance Ledger (`formancehq/ledger` & Formance Stack)](https://github.com)**  

  Flagship programmable open-source double-entry financial ledger written in Go featuring the Numscript DSL and automated payment/bank reconciliation workflows for FinTechs and marketplaces.



- **[TigerBeetle (`tigerbeetle/tigerbeetle`)](https://github.com)**  

  Mission-critical, strictly serializable open-source distributed financial accounting database written in Zig—engineered for deterministic high-throughput clearing, settlement, and two-phase ledger reconciliation.



- **[Blnk (`jerry-enebeli/blnk`)](https://github.com)**  

  Developer-first open-source financial ledger and reconciliation engine written in Go featuring built-in **automated external statement reconciliation**, custom matching rules, multi-currency wallets, and audit trails.



- **[ERPNext (`frappe/erpnext` - Bank Reconciliation Tool & Payment Gateway Sync)](https://github.com)**  

  Comprehensive 100% open-source enterprise ERP offering an interactive Bank Reconciliation Tool matching imported bank statements (CSV/XLSX/OFX) against Payment Entries, Journal Entries, and Invoices with auto-voucher creation.



- **[Odoo Community Edition (`odoo/odoo` - Bank Synchronization & Reconciliation Models)](https://github.com)**  

  Modular open-source business suite uniting automated bank feeds, configurable reconciliation rule models (for bank fees, FX differences, and write-offs), and real-time accounting dashboards.



- **[dbt Core (`dbt-labs/dbt-core`)](https://github.com)**  

  Industry-standard open-source SQL transformation framework widely used by FinTech data teams to codify many-to-many Stripe/Adyen/Razorpay payout-to-bank reconciliation models and zero-variance assertions in Git.



- **[DuckDB (`duckdb/duckdb`)](https://github.com)**  

  Blazing-fast open-source in-process analytical SQL database capable of joining and reconciling millions of payment processor rows, Parquet logs, and bank CSV files in milliseconds.



- **[Great Expectations (`great-expectations/great_expectations`) & Soda Core (`sodadata/soda-core`)](https://github.com)**  

  Leading open-source data quality frameworks enforcing automated financial reconciliation gates (`SUM(debits) == SUM(credits)`, `ledger_payout == bank_settlement`, zero orphan transactions) before close.



- **[Actual Budget (`actualbudget/actual`) & Firefly III (`firefly-iii/firefly-iii`)](https://github.com)**  

  Local-first and self-hosted open-source financial ledger engines featuring rule-based transaction auto-categorization, multi-account statement reconciliation, and duplicate detection.



- **[hledger (`simonmichael/hledger`) & Beancount (`beancount/beancount` with Fava)](https://github.com)**  

  Auditable, Git-versioned open-source Plain Text Accounting engines offering built-in balance assertions (`= $12,450.00`), bank statement importers, and automated discrepancy detection.



- **[Grist (`gristlabs/grist-core`)](https://github.com)**  

  Modern open-source relational spreadsheet-database hybrid (BlackLine/Numeric reconciliation-schedule alternative) combining Excel-compatible and Python formulas, cell-level revision history, and granular ACLs.



- **[Splink (`moj-analytical-services/splink`)](https://github.com)**  

  High-scale open-source probabilistic record-linkage and fuzzy-matching library written in Python (running on DuckDB/Spark) ideal for matching messy bank remittance descriptions to customer invoices.



- **[Apache Fineract (`apache/fineract`)](https://github.com)**  

  Apache Foundation open-source core banking and financial ledger platform featuring built-in General Ledger accounting, teller/cash reconciliation, maker-checker dual approvals, and audit trails.



- **[Moov ACH (`moov-io/ach`) & Moov ISO 20022 (`moov-io/iso20022`)](https://github.com)**  

  Industry-standard open-source Go libraries and microservices for parsing, generating, and validating NACHA ACH and ISO 20022 (`camt.053` / `pain.001`) bank settlement files for automated reconciliation.



- **[Airbyte (`airbytehq/airbyte`) & dlt (`dlt-hub/dlt`)](https://github.com)**  

  Leading open-source ELT data ingestion platforms automatically extracting settlement reports and ledgers from Stripe, Xero, QuickBooks, NetSuite, Shopify, and PostgreSQL into reconciliation warehouses.



- **[Paperless-ngx (`paperless-ngx/paperless-ngx`) & Camelot (`camelot-dev/camelot`)](https://github.com)**  

  Self-hosted OCR document archive and PDF table extraction tools converting monthly PDF bank statements and merchant settlement advice into structured, auditable reconciliation tables.



- **[ImmuDB (`codenotary/immudb`) & pgAudit (`pgaudit/pgaudit`)](https://github.com)**  

  Cryptographic Merkle-tree immutable database and PostgreSQL audit-logging extension ensuring reconciliation sign-offs, write-off journals, and ledger balances remain tamper-evident.



- **[Plane (`makeplane/plane`) & OpenProject (`opf/openproject`)](https://github.com)**
