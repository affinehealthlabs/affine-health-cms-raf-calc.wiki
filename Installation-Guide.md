## Contents

0. [Set Session Variables](#0-set-session-variables)
1. [Create Consumer Database and Tables](#1-create-consumer-database-and-tables)
2. [Install Stored Procedures](#2-install-stored-procedures)
3. [Grant Application Access](#3-grant-application-access)
4. [Run Scoring](#4-run-scoring)
5. [Output Tables](#output-tables)

---

## Install

> **Note:** The following steps require an active subscription and are not available during
> the evaluation period. During evaluation, explore the full dashboard experience using the
> pre-loaded sample data. To activate your subscription, contact
> us at [info@affine-health.io](mailto:info@affine-health.io).

### 0. Set Session Variables

Set these once before running any of the steps below. All subsequent code blocks reference these variables.

```sql
-- default application name; change only if you renamed the app during install
set app_name     = 'affine_health_cms_raf_calc_app';
set scripts_view = $app_name || '.shared_content.setup_scripts_view';
```

### 1. Create Consumer Database and Tables

All setup scripts are available as queryable strings via the application's shared content view. This eliminates the need to manually copy and paste large SQL blocks.

#### List Available Scripts

```sql
select name, description, script
from identifier($scripts_view)
where name like 'raf_ddl%'
order by execution_order;
```

#### Execute Scripts

Set your client database name, then run all DDL scripts in order:

```sql
set my_client_db = '<your_database_name>';

declare
  v_db  string := $my_client_db;
  v_app string := $app_name;
  c cursor for select script from identifier($scripts_view)
               where name like 'raf_ddl%'
               order by execution_order;
begin
  for rec in c do
    let v_sql string := replace(replace(
        rec.script,            '{{clientDb}}', v_db),
                               '{{appName}}',  v_app);
    execute immediate v_sql;
  end for;
end;
```

This creates the following schemas and objects in `$my_client_db`:

- **`raf_ref`** — Views over the app's shared CMS-HCC reference data
  - `hcc_coefficients`,
  - `hcc_hierarchy`,
  - `hcc_labels`,
  - `hcc_model_hccs`
  - `icd10_cc_xwalk`,
  - `icd10_edit_rules`,
  - `score_model_catalog`
- **`raf_source`** — Input tables
  - `person` — Beneficiary demographics (DOB, sex, OREC, Medicaid flags)
  - `person_diagnosis` — Diagnosis-level claims data (ICD-10 codes, source system, encounter)
- **`raf_results`** — Scoring output tables
  - `scoring_output_summary` — Person-level scores and HCC counts per run
  - `scoring_output_hcc_detail` — Per-person CC/HCC status with hierarchy suppression
  - `scoring_output_diag_detail` — Full diagnosis-to-HCC lineage with source tracking
  - `scoring_output_score_detail` — Per-variable coefficient contributions
- **`raf_score`** — Execution infrastructure
  - `seq_run_id` — Sequence for linking output tables to audit log
  - `hcc_execution_log` — Audit trail with run IDs, row counts, and timestamps

### 2. Install Stored Procedures

Deploy the scoring stored procedures into your database using the same pattern as DDL.

#### List Available Stored Procedure Scripts

```sql
select name, description, script
from identifier($scripts_view)
where name like 'raf_sp%'
order by execution_order;
```

#### Execute Scripts

```sql
declare
  v_db  string := $my_client_db;
  v_app string := $app_name;
  c cursor for select script from identifier($scripts_view)
               where name like 'raf_sp%'
               order by execution_order;
begin
  for rec in c do
    let v_sql string := replace(replace(
        rec.script,            '{{clientDb}}', v_db),
                               '{{appName}}',  v_app);
    execute immediate v_sql;
  end for;
end;
```

This installs all scoring stored procedures into `$my_client_db.raf_score`.

### 3. Grant Application Access

The Streamlit dashboard reads directly from your `raf_results` schema. Grant the application the privileges it needs before opening the dashboard.

```sql
set my_results_schema = $my_client_db || '.raf_results';
set my_raf_schema     = $my_client_db || '.raf_score';

grant usage on database identifier($my_client_db) to application identifier($app_name);
grant usage on schema identifier($my_results_schema) to application identifier($app_name);
grant select on all views in schema identifier($my_results_schema) to application identifier($app_name);
grant usage on schema identifier($my_raf_schema) to application identifier($app_name);
grant usage on all procedures in schema identifier($my_raf_schema) to application identifier($app_name);
```

> Re-run the `grant select` and `grant usage` statements after adding new views or procedures.

### 4. Run Scoring

Call the unified scoring stored procedure with your input table names, model version, and reference date. Results are written to the `raf_results` output tables.

```sql
use database identifier($my_client_db);

-- score V28
call raf_score.sp_hcc_score(
    'raf_source.person',
    'raf_source.person_diagnosis',
    1,
    'V28',
    '2026-01-01'
);

-- score V22 for side-by-side comparison
call raf_score.sp_hcc_score(
    'raf_source.person',
    'raf_source.person_diagnosis',
    1,
    'V22',
    '2026-01-01'
);

-- score RX
call raf_score.sp_hcc_score(
    'raf_source.person',
    'raf_source.person_diagnosis',
    1,
    'RX',
    '2026-01-01'
);

-- score ESRD (with dual normalization factors)
call raf_score.sp_hcc_score(
    'raf_source.person',
    'raf_source.person_diagnosis',
    1,
    'ESRD',
    '2026-01-01',
    1,
    1.0,
    1.0
);
```

#### Procedure Signature

```sql
call raf_score.sp_hcc_score(
    p_inp_person       varchar,           -- e.g. 'raf_source.person'
    p_ind_diag         varchar,           -- e.g. 'raf_source.person_diagnosis'
    p_source_system_id integer,           -- REQUIRED, e.g. 1
    p_model_version    varchar  default 'V22',   -- V22, V24, V28, RX, RX25, ESRD
    p_date_asof        date     default '2026-02-01',
    p_sedits           integer  default 1,
    p_df               float    default 1.0,
    p_df_postg         float    default null     -- ESRD only
);
```

#### View Results

Person-level scores (most recent run):

```sql
select person_id, model_version, score_community_na, score_community_nd, hcc_count
from raf_results.scoring_output_summary
order by scored_at desc;
```

Side-by-side V22 vs V28:

```sql
select
  v22.person_id,
  v22.score_community_na as v22_cna,
  v28.score_community_na as v28_cna,
  v28.score_community_na - v22.score_community_na as delta
from raf_results.scoring_output_summary v22
join raf_results.scoring_output_summary v28
  on v22.person_id = v28.person_id
where v22.model_version = 'V22' and v28.model_version = 'V28'
order by abs(delta) desc;
```

HCC detail for a person:

```sql
select cc_number, hcc_label, hcc_active, hier_suppressed, suppressed_by_cc
from raf_results.scoring_output_hcc_detail
where person_id = 'P001' and model_version = 'V28'
order by cc_number;
```

Score decomposition — what drove this person's score:

```sql
select variable_name, coefficient, score_contribution
from raf_results.scoring_output_score_detail
where person_id = 'P001' and model_prefix = 'CNA_'
order by abs(score_contribution) desc;
```

---

## Output Tables

These tables are created in your consumer database under `$my_client_db`:

### Reference Data (`raf_ref`)

- **`hcc_coefficients`** — Model coefficients by variable and version
- **`hcc_hierarchy`** — Parent/child HCC hierarchy rules
- **`hcc_labels`** — HCC descriptive labels
- **`hcc_model_hccs`** — HCCs included in each model version
- **`icd10_cc_xwalk`** — ICD-10 to CC crosswalk mappings
- **`icd10_edit_rules`** — Diagnosis edit rules (age/sex edits)
- **`score_model_catalog`** — Model version metadata

### Input Tables (`raf_source`)

- **`person`** — Beneficiary demographics (DOB, sex, OREC, Medicaid flags)
- **`person_diagnosis`** — Diagnosis-level claims data (ICD-10 codes, source system, encounter)

### Scoring Output (`raf_results`)

- **`scoring_output_summary`** — Person-level scores and HCC counts per run
- **`scoring_output_hcc_detail`** — Per-person CC/HCC status with hierarchy suppression
- **`scoring_output_diag_detail`** — Full diagnosis-to-HCC lineage with source tracking
- **`scoring_output_score_detail`** — Per-variable coefficient contributions

### Execution Infrastructure (`raf_score`)

- **`seq_run_id`** — Sequence for linking output tables to audit log
- **`hcc_execution_log`** — Audit trail with run IDs, row counts, and timestamps