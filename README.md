# Alzheimer’s Data Analysis — Assignment 3B

## About this project

This project presents a descriptive analysis of a dataset about Alzheimer’s diagnosis. It explores how demographic, social, lifestyle, health, cognitive, and functional measures differ between diagnosis groups.

The project also checks data quality and considers whether the values are plausible. The analysis is exploratory. Differences between groups do not prove that one factor causes Alzheimer’s, show how well a test can diagnose the disease, or represent the rate of Alzheimer’s in the general population.

## Questions

- How many records are in each diagnosis group?
- What differences can be seen in demographic, lifestyle, and health-related factors?
- How do cognitive and functional measures differ between the groups?
- Are the data complete, plausible, and well documented?
- What are the main limits of the analysis, and what extra data could improve it?

## Files shared in this repository

```text
.
├── .gitignore
├── Assignment_3B_Alzheimers_Evidence.docx.md
├── 01_analysis_dataset.md
├── 02_partB_analysis.ipynb
└── README.md
```

- **`02_partB_analysis.ipynb`** — the main Part B notebook. It contains the data audit, descriptive analysis, charts, data-quality review, and final summary.
- **`01_analysis_dataset.md`** — notes about the dataset and its initial audit.
- **`Assignment_3B_Alzheimers_Evidence.docx.md`** — the assignment requirements.
- **`.gitignore`** — prevents files in `data/raw/` from being added to Git by mistake.

The Part A notebook, the Word data dictionary, the raw CSV, and the HTML export are not included. The Part A notebook and HTML export contain many saved tables, and the Part A notebook refers to a Google Drive location. Review and clean saved outputs, confirm access and sharing permissions, and make sure paths work locally before adding them to GitHub. The raw dataset is excluded to protect privacy and follow course or institutional rules.

## Data description

The dataset contains **2,149 rows and 35 columns**. Each row represents one patient record. The columns describe:

- **Demographic and social information:** age, gender, ethnicity, and education level.
- **Lifestyle and body measures:** BMI, smoking, alcohol consumption, physical activity, diet quality, and sleep quality.
- **Medical history and health measures:** family history of Alzheimer’s, cardiovascular disease, diabetes, depression, head injury, hypertension, blood pressure, and cholesterol.
- **Cognitive, functional, and symptom measures:** MMSE, FunctionalAssessment, ADL, memory complaints, behavioral problems, confusion, disorientation, personality changes, difficulty completing tasks, and forgetfulness.
- **Other fields:** `PatientID` is an identifier, `Diagnosis` is the outcome, and `DoctorInCharge` is a constant confidential field. The identifier and confidential field are not used as explanatory variables.

The `Diagnosis` outcome has two documented codes: `0` means no Alzheimer’s diagnosis and `1` means an Alzheimer’s diagnosis. In this dataset, 1,389 records (64.63%) have code 0, and 760 records (35.37%) have code 1. These proportions describe this dataset only.

The audit found no missing values or exact duplicate rows. Numeric measures include age, blood pressure, BMI, cholesterol, lifestyle scores, and clinical scores. Some units and score ranges are listed in the data dictionary, but the documentation does not fully describe all measurement tools or how the sample and diagnoses were collected. Many continuous variables also have a high level of decimal precision, which is discussed as a data-quality concern in the notebook.

## Data and privacy

The notebook expects the CSV file at this path, relative to the project folder:

```text
data/raw/alzheimers_disease_data.csv.csv
```

The data file is not included in this repository. To run the notebook, get the file from an approved course source and save it at the path above. The `.gitignore` excludes `data/raw/`. Do not upload patient data or other restricted data to GitHub unless you have checked that sharing is allowed. Follow your course and institution’s rules, even when using a private repository.

## How to run the notebook

1. Install Python and Jupyter Notebook or JupyterLab.
2. Install the libraries used in the notebook:

   ```bash
   python -m pip install pandas numpy matplotlib seaborn
   ```

3. Save the approved CSV file at `data/raw/alzheimers_disease_data.csv.csv`.
4. Open `02_partB_analysis.ipynb` in Jupyter or VS Code.
5. Select the Python environment with the required libraries and run the cells in order from the project folder.

The notebook should not change the original CSV file. Category labels are added only to make tables and charts easier to understand.

## Main results

The analysed dataset has **2,149 records and 35 variables**. Diagnosis is coded as `0` (no Alzheimer’s diagnosis) and `1` (Alzheimer’s diagnosis). There are 1,389 records (64.63%) in group 0 and 760 records (35.37%) in group 1.

The clearest descriptive differences are in cognitive and functional measures. Average MMSE, FunctionalAssessment, and ADL scores are lower in the diagnosis group. Differences in the demographic, lifestyle, and health-related variables studied are generally smaller. These results describe this dataset only and do not show cause or personal risk.

## Limits of the analysis

- This is a descriptive analysis. It does not show which factor came first or prove cause and effect.
- The documentation does not fully explain the measurement tools, data collection methods, or how the diagnosis was made.
- Many continuous measures have many unique values and several decimal places. This pattern needs further review, but it does not prove that the data are synthetic.
- The results should not be treated as the rate of Alzheimer’s in the general population or as proof that a clinical prediction method works.

## Reproducibility

Results may depend on the software versions, Python environment, and CSV file used. 
