1. [What Is the Affine Health CMS RAF Calculator?](#what-is-the-affine-health-cms-raf-calculator)
2. [Capabilities](#capabilities)
3. [Scoring Models](#scoring-models)
4. [Getting Started](#getting-started)

## What Is the Affine Health CMS RAF Calculator?

The Affine Health CMS RAF Calculator is a **Snowflake Native Application** for CMS-HCC risk adjustment scoring. It provides a fully data-driven, multi-version scoring engine that translates the CMS SAS model into a modular SQL pipeline supporting V22, V24, V28, RX, RX25, and ESRD side-by-side, with an architecture designed to accept future model versions without structural changes.

## Capabilities

- **Reference Data** - CMS-HCC crosswalks, edit rules, hierarchy rules, labels, and coefficients delivered via shared content views
- **Multi-Version Scoring** - V22, V24, V28, RX, RX25, and ESRD models scored from a single unified pipeline
- **Score Decomposition** - Per-variable coefficient contributions for full audit and explainability
- **Hierarchy Suppression** - Automated parent/child HCC zeroing per CMS rules
- **Diagnosis Lineage** - Full trace from source system through diagnosis edit to CC to HCC status
- **RAF Dashboard** - Interactive Streamlit dashboard for plan-level and member-level RAF analytics

## Scoring Models

Each scoring run produces scores for multiple payment models per person:

| Prefix | Model | V22 | V24 | V28 |
|--------|-------|:---:|:---:|:---:|
| `CNA_` | Community NonDual Aged | ✓ | ✓ | ✓ |
| `CND_` | Community NonDual Disabled | ✓ | ✓ | ✓ |
| `CFA_` | Community Full Benefit Dual Aged | ✓ | ✓ | ✓ |
| `CFD_` | Community Full Benefit Dual Disabled | ✓ | ✓ | ✓ |
| `CPA_` | Community Partial Benefit Dual Aged | ✓ | ✓ | ✓ |
| `CPD_` | Community Partial Benefit Dual Disabled | ✓ | ✓ | ✓ |
| `INS_` | Long Term Institutional | ✓ | ✓ | ✓ |
| `NE_`  | New Enrollees | ✓ | ✓ | ✓ |
| `SNPNE_` | SNP New Enrollees | ✓ | ✓ | ✓ |

## Getting Started

The application includes a fully interactive Streamlit dashboard with pre-loaded sample data — no additional setup required. Navigate to the application in Snowsight and open the dashboard to explore:

- **Population Analytics** — Risk band distributions, age/sex cohorts, HCC burden profiles, and enrollment category breakdowns
- **Score Drivers** — Top HCC contributors to population spend and co-morbidity pair analysis
- **Model Comparison** — Side-by-side V22 vs V24 vs V28 scoring with delta analysis
- **Member Risk Profiles** — Individual-level score decomposition and HCC detail
- **Run-over-Run Trends** — Track how population metrics change across scoring runs
- **SSBCI Analytics** — Three-prong eligibility, benefit class distributions, and gap analysis

Sample data is shared directly through the application and requires no consumer-side data loading. Once you subscribe and are ready to score your own population, continue with the installation steps below.

1. **[Installation Guide](Installation-Guide)** — Set up the consumer database, install stored procedures, and run scoring