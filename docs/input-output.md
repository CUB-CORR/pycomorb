# Input and output

## Input

One row per diagnosis, in long format:

| id | code | age | year |
|---|---|---|---|
| 1 | I21 | 66 | 2012 |
| 1 | E11.9 | 66 | 2012 |
| 2 | C349 | 81 | 2010 |

- `id_col` and `code_col` are required; `age_col` (Charlson with `weights="charlson"`) and `year_col` (year-specific implementations, [ICD modification](icd-modification.md)) only where the score needs them. Age and year repeat on every row of a patient.
- **`year_col` is the year of the ICD catalogue the record was coded with.** It usually matches the year of the stay, but not always: ICD-10-CM editions change on 1 October, and ICD-10-GM editions on 1 January. Use the catalogue year where you know it. It must not contain missing values when it is used.
- polars and pandas DataFrames are accepted. The result has the type of the input.
- **Codes must be strings.** Numeric columns are rejected with a `ValueError`, because `250.1` and `"250.10"` are different ICD-9 codes. Categorical columns are converted.

### How codes are matched

Codes are cleaned (dots removed, whitespace stripped, upper-cased) and then matched by **prefix**: the definition `I21` matches `I21`, `I219` and `I21.9`. A code belongs to every category that lists any of its prefixes. `E11.9` and `E119` are the same code. Missing and blank codes match nothing; their patients stay in the result with all categories 0.

## Output

One row per patient:

<div class="wide-2 wide-3" markdown="1">

| Score | Columns without `return_categories` | Added by `return_categories=True` |
|---|---|---|
| `charlson` | `id`, `Charlson Comorbidity Index`, `Charlson Age-Comorbidity Score` (only with `weights="charlson"`) | one 0/1 column per category (before the index), `Age Score` (only with `weights="charlson"`) |
| `elixhauser` | `id`, `Elixhauser Comorbidity Index` | one 0/1 column per category |
| `combined` | `id`, `Combined Comorbidity Score` | one 0/1 column per category |
| `hfrs` | `id`, `HFRS Score` | one 0/1 column per category |
| `custom` | `id`, `score_col_name` | one 0/1 column per category |

</div>

- The Charlson index is the sum of the category weights; the *Age-Comorbidity Score* adds the age points. Only `weights="charlson"` has age points. For `schneeweiss`, `quan`, `rcs` and `uk_shmi` the result has just the index.
- Patients without a matching code are kept, with all categories 0.
- **The row order of the result is not the order of the input.** Sort or join on `id` if you need an order.

## Warnings and errors

Invalid arguments or data raise a `ValueError`. A missing file in `read_reporting` raises a `FileNotFoundError`. The `UserWarning` cases continue with a changed setting.

<div class="wide-2 wide-3" markdown="1">

| Type | Message | Cause |
|---|---|---|
| `ValueError` | `score`, `implementation` or `weights` must be one of: …<br>Unknown score / icd_modification: … | The value is not one of the supported ones. The message lists them |
| `ValueError` | icd_version must be one of: … | `icd_version` is not `icd9`, `icd10` or `icd9_10`; `hfrs` only accepts `icd10` |
| `ValueError` | weights='ahrq' requires icd_version 'icd9' or 'icd10' | `weights="ahrq"` with `icd_version="icd9_10"` |
| `ValueError` | Column '…' must be present … | A required column is missing: `id_col`, `code_col`, `age_col` (Charlson with `weights="charlson"`), `year_col` (year-specific implementations and ICD modification) or `icd_version_col` (`icd9_10`) |
| `ValueError` | Column 'year' (year) must not contain missing values … | Missing values in `year_col` for a year-specific implementation, a custom definition with a `year` column, or an ICD modification |
| `ValueError` | Column 'code' must contain ICD codes as strings | Numeric code column |
| `ValueError` | All values in column 'code' must start with an uppercase letter (A-Z) | ICD modification on codes that are not ICD-10 (e.g. ICD-9 codes with `icd_version="icd10"`) |
| `ValueError` | Target year must be between 2015 and 2027 | `icd_modification_target_year` outside the table. The message shows the range of the chosen modification: 2004–2026 for `icd10gm`, 2015–2027 for `icd10cm` |
| `ValueError` | icd_modification cannot be combined with the year-specific implementation '…' | `icd_modification` together with `sokolowski` or `ahrq_icd10`, which choose their code list by `year_col` |
| `ValueError` | 'category' column not found in definition file<br>mutual_exclusion_rules refer to unknown categories: … | A [custom](custom.md) definition lacks its category or weight column, or a rule names a category that does not exist |
| `ValueError` | study_info keys must be among: … | `comorbidity_reporting` received an unknown `study_info` key |
| `ValueError` | codes.csv has rows that are not in weights.csv | The tables in a `read_reporting` folder do not belong together, see [reporting](reporting.md) |
| `FileNotFoundError` | 'weights.csv' not found in … | `read_reporting` folder lacks `weights.csv`, `codes.csv` or `hierarchy.csv` |
| `UserWarning` | Implementation 'deyo' only uses ICD-9. Setting ICD version to 'icd9' | The implementation covers one ICD version only; your `icd_version` was replaced |
| `UserWarning` | Implementation 'rcs' requires 'rcs_weights'. Overriding weights=… | `weights` other than the implementation's own for `rcs`, `uk_shmi`, `ahrq_icd9`, `ahrq_icd10` |
| `UserWarning` | Codes with year(s) [2030] in column 'year' lie outside the transfer table (2015-2027) and are used unchanged | [ICD modification](icd-modification.md) for years the table does not cover |

</div>

## Validation

The scoring is tested against an independent re-implementation in plain Python that reads the same mapping and weight files, for every implementation and weighting scheme and for every category. The test suite requires 100 % coverage and runs on Python 3.10–3.13, including the lowest supported polars version. See [Development](development.md) to run it.
