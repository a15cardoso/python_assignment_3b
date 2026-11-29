# Part B — Establish the analysis dataset

## Source and analysis approach

The source is `data/raw/alzheimers_disease_data.csv.csv` (2,149 rows and 35 columns). The original file is retained unchanged. No observations were filtered, and no data values were recoded or derived for this audit. For reporting only, `Diagnosis` values are labelled using the data dictionary (`0` = no Alzheimer’s diagnosis; `1` = Alzheimer’s diagnosis). `PatientID` and `DoctorInCharge` are not treated as explanatory variables: the former is an identifier, and the latter is constant and confidential.

The Part A notebook (`alz_pyhton_ass_partA.ipynb`) is available in the workspace and already includes checks of dimensions, missingness, duplicate rows and variable classification. This section supplements that work with diagnosis counts, a field-by-field audit and explicit analysis decisions. The notebook's saved cells have no execution counts, and its data-loading cell reads from Google Drive; rerun it against the local CSV before relying on its saved outputs.

## Diagnosis outcome

| Diagnosis code | Dictionary meaning | Observations | Proportion |
|---|---|---:|---:|
| 0 | No Alzheimer’s diagnosis | 1,389 | 64.63% |
| 1 | Alzheimer’s diagnosis | 760 | 35.37% |
| **Total** |  | **2,149** | **100.00%** |

The outcome is complete and binary, with both categories represented. These proportions describe this dataset; they should not be assumed to represent prevalence in a broader population.

## Data audit

The CSV stores numeric-looking fields as text until parsed. The table reports their observed/inferred analysis type, distinct-value count, missing count, and observed range or values. “Numeric” means continuous-valued in the source; integer-valued categories (including binary codes) are identified as coded categorical variables, not treated as measurements.

| Variable | Analysis type / documented meaning | Distinct | Missing | Observed range or values |
|---|---|---:|---:|---|
| `PatientID` | Integer identifier | 2,149 | 0 | 4751–6899 |
| `Age` | Integer, years | 31 | 0 | 60–90 |
| `Gender` | Binary category: 0 male, 1 female | 2 | 0 | 0: 1,061; 1: 1,088 |
| `Ethnicity` | Categorical: 0 Caucasian, 1 African American, 2 Asian, 3 Other | 4 | 0 | 0: 1,278; 1: 454; 2: 206; 3: 211 |
| `EducationLevel` | Ordinal category: 0 none, 1 high school, 2 bachelor’s, 3 higher | 4 | 0 | 0: 446; 1: 854; 2: 636; 3: 213 |
| `BMI` | Numeric, body mass index | 2,149 | 0 | 15.0089–39.9928 |
| `Smoking` | Binary category: 0 no, 1 yes | 2 | 0 | 0: 1,529; 1: 620 |
| `AlcoholConsumption` | Numeric, weekly units | 2,149 | 0 | 0.0020031–19.9893 |
| `PhysicalActivity` | Numeric, hours per week | 2,149 | 0 | 0.00361602–9.98743 |
| `DietQuality` | Numeric score | 2,149 | 0 | 0.00938472–9.99835 |
| `SleepQuality` | Numeric score | 2,149 | 0 | 4.00263–9.99984 |
| `FamilyHistoryAlzheimers` | Binary category: 0 no, 1 yes | 2 | 0 | 0: 1,607; 1: 542 |
| `CardiovascularDisease` | Binary category: 0 no, 1 yes | 2 | 0 | 0: 1,839; 1: 310 |
| `Diabetes` | Binary category: 0 no, 1 yes | 2 | 0 | 0: 1,825; 1: 324 |
| `Depression` | Binary category: 0 no, 1 yes | 2 | 0 | 0: 1,718; 1: 431 |
| `HeadInjury` | Binary category: 0 no, 1 yes | 2 | 0 | 0: 1,950; 1: 199 |
| `Hypertension` | Binary category: 0 no, 1 yes | 2 | 0 | 0: 1,829; 1: 320 |
| `SystolicBP` | Integer, mmHg | 90 | 0 | 90–179 |
| `DiastolicBP` | Integer, mmHg | 60 | 0 | 60–119 |
| `CholesterolTotal` | Numeric, mg/dL | 2,149 | 0 | 150.093–299.993 |
| `CholesterolLDL` | Numeric, mg/dL | 2,149 | 0 | 50.2307–199.966 |
| `CholesterolHDL` | Numeric, mg/dL | 2,149 | 0 | 20.0034–99.9803 |
| `CholesterolTriglycerides` | Numeric, mg/dL | 2,149 | 0 | 50.4072–399.942 |
| `MMSE` | Numeric score, 0–30 | 2,149 | 0 | 0.00531215–29.9914 |
| `FunctionalAssessment` | Numeric score, 0–10 | 2,149 | 0 | 0.000459594–9.99647 |
| `MemoryComplaints` | Binary category: 0 no, 1 yes | 2 | 0 | 0: 1,702; 1: 447 |
| `BehavioralProblems` | Binary category: 0 no, 1 yes | 2 | 0 | 0: 1,812; 1: 337 |
| `ADL` | Numeric score, 0–10 | 2,149 | 0 | 0.00128793–9.99975 |
| `Confusion` | Binary category: 0 no, 1 yes | 2 | 0 | 0: 1,708; 1: 441 |
| `Disorientation` | Binary category: 0 no, 1 yes | 2 | 0 | 0: 1,809; 1: 340 |
| `PersonalityChanges` | Binary category: 0 no, 1 yes | 2 | 0 | 0: 1,825; 1: 324 |
| `DifficultyCompletingTasks` | Binary category: 0 no, 1 yes | 2 | 0 | 0: 1,808; 1: 341 |
| `Forgetfulness` | Binary category: 0 no, 1 yes | 2 | 0 | 0: 1,501; 1: 648 |
| `Diagnosis` | Binary outcome: 0 no, 1 yes | 2 | 0 | 0: 1,389; 1: 760 |
| `DoctorInCharge` | Text; confidential field | 1 | 0 | `XXXConfid` for all 2,149 rows |

### Integrity and interpretation checks

- There are no blank cells in the 35 columns and no exact duplicate rows.
- `PatientID` is unique for every row and runs consecutively from 4751 to 6899. The dictionary describes its range as 4751–6900; the upper endpoint is not present in this file. This discrepancy does not affect the diagnosis counts, but should be clarified against the source documentation if the stated ID range matters.
- `DoctorInCharge` has no variation and is not analytically useful. It is omitted from explanatory analyses; it is not necessary to delete it from the original data.
- No other column is constant. Several binary health/history variables are less common in one category, but none has only one observed category. Preserve their counts and report percentages with denominators rather than treating codes as continuous values.
- The dictionary documents the meanings of diagnosis, gender, ethnicity, education, and yes/no indicators, and gives units or score ranges for the measurements. The numeric scale details are not fully specified—for example, the instrument/interpretation for `FunctionalAssessment`, `ADL`, and the diet/sleep quality scores is not described beyond the stated range. Their values can be compared descriptively, but the precise clinical meaning of a one-point difference cannot be established from this codebook alone.
- The dictionary’s stated ranges are generally compatible with the observed values. Some observed maximum values fall below the documented upper limits (for example, blood pressure), which is not by itself an error.
- Many decimal-valued measures have 2,149 distinct values in 2,149 rows, with precision extending to several decimal places. That unusual combination merits scrutiny in the later plausibility review; it may reflect generated/simulated values or preprocessing, and the available dictionary does not explain the measurement precision.

## Analysis dataset decision

Use all 2,149 observations for the descriptive analyses and retain the recorded diagnosis codes as the grouping outcome. Do not filter cases or impute values because this audit found no missingness or duplicate records. In analysis tables and plots, display the documented category labels for readability; this is a presentation choice, not a change to the raw data. Exclude `PatientID` and `DoctorInCharge` from candidate explanatory variables, while keeping both columns intact in the source file.
