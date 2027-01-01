# EGFR Bioactivity Intelligence: ChEMBL API and Drug Discovery Data Extraction

## Project Overview

A Python-based cheminformatics and biomedical data extraction project focused on retrieving experimental bioactivity records associated with the Epidermal Growth Factor Receptor (EGFR) using the ChEMBL REST API.

This project combines API integration, pharmaceutical data extraction, data filtering and structured JSON generation to support computational drug discovery research.

## Problem Statement

Pharmaceutical research and computational drug discovery require access to experimental bioactivity data to investigate interactions between chemical compounds and biological targets.

Manually retrieving and organizing compound activity information from large chemical databases can be inefficient and time-consuming.

Can Python and publicly available cheminformatics APIs automate the extraction of EGFR-associated bioactivity data and transform it into structured datasets for downstream computational analysis?

## Why It Matters

Automated bioactivity data extraction can potentially support:

- Computational drug discovery
- Cancer target research
- Cheminformatics data analysis
- Pharmaceutical data engineering
- Drug-target interaction research
- QSAR modelling
- Structure–activity relationship analysis
- Machine learning applications in drug discovery

Structured bioactivity datasets provide a foundation for subsequent computational and pharmaceutical research.

## Biological Background

Epidermal Growth Factor Receptor (EGFR) is a receptor tyrosine kinase involved in cellular signalling, proliferation, differentiation and survival.

Dysregulation of EGFR signalling is associated with several cancers, making EGFR an important target in oncology research and therapeutic development.

This project retrieves publicly available experimental bioactivity measurements associated with EGFR from the ChEMBL database.

## Business and Research Questions

- How can EGFR-associated bioactivity data be retrieved programmatically?
- Which experimental activity measurements are available for EGFR-associated compounds?
- How can chemical and assay metadata be organized into structured records?
- How can incomplete activity records be filtered during data extraction?
- How can structured bioactivity datasets support downstream cheminformatics and machine learning applications?

## Data Source

**Database:** ChEMBL.

**Organization:** European Bioinformatics Institute (EMBL-EBI).

**Biological target:** Epidermal Growth Factor Receptor (EGFR).

**Target ChEMBL ID:** CHEMBL203.

**API:** ChEMBL REST API.

**Input format:** JSON API response.

**Output format:** Structured JSON dataset.

- ChEMBL Database: https://www.ebi.ac.uk/chembl/
- API endpoint: https://www.ebi.ac.uk/chembl/api/data/activity

## Methodology

1. Define the biological target using its ChEMBL identifier.
2. Connect to the ChEMBL REST API.
3. Configure target-specific query parameters.
4. Request experimental bioactivity records.
5. Check HTTP response status.
6. Parse the JSON API response.
7. Extract relevant molecule and activity metadata.
8. Filter records with missing activity values or activity types.
9. Collect up to 20 activity records.
10. Export the extracted records into a structured JSON file.

## API Integration

The project uses the ChEMBL activity endpoint to retrieve experimental measurements associated with EGFR.

| Query Parameter | Description |
|---|---|
| target_chembl_id | CHEMBL203 |
| limit | 100 requested activity records |
| format | JSON |

The extracted records are filtered before being exported to the final dataset.

## Extracted Bioactivity Features

| Feature | Description |
|---|---|
| molecule_chembl_id | ChEMBL identifier of the chemical compound |
| activity_type | Standardized experimental activity measurement type |
| activity_value | Reported standardized numerical activity value |
| activity_units | Units associated with the activity measurement |
| assay_description | Description of the experimental assay |

## Bioactivity Measurements

The retrieved dataset includes experimental activity measurements such as IC50 and Ki.

| Measurement | Description |
|---|---|
| IC50 | Concentration required to produce 50% inhibition under specified experimental conditions |
| Ki | Inhibition constant associated with inhibitor binding under a specified model |
| nM | Nanomolar concentration unit |

IC50 and Ki represent different experimental quantities and should not be directly compared without appropriate scientific consideration.

Activity measurements may also vary according to assay conditions, experimental protocols and biological systems.

## Workflow Architecture

```text
EGFR Target (CHEMBL203)
          |
          v
ChEMBL REST API
          |
          v
JSON API Response
          |
          v
Bioactivity Data Extraction
          |
          v
Missing-Value Filtering
          |
          v
Structured Activity Records
          |
          v
egfr_molecules.json
```

## Results

The project successfully generated a structured dataset containing 20 EGFR-associated bioactivity records.

| Evaluation Parameter | Result |
|---|---|
| Biological target | EGFR |
| Target identifier | CHEMBL203 |
| API records requested | 100 |
| Bioactivity records exported | 20 |
| Metadata fields extracted | 5 |
| Activity measurements | IC50 and Ki |
| Output format | JSON |
| Missing activity filtering | Implemented |
| HTTP status checking | Implemented |

Multiple activity records may correspond to the same chemical compound because different assays can report different experimental measurements.

Therefore, the number of bioactivity records does not represent the number of unique chemical compounds.

## Technologies Used

- Python
- Requests
- REST API Integration
- HTTP Requests
- JSON
- Data Extraction
- Data Filtering
- Cheminformatics
- Bioinformatics
- Pharmaceutical Data Processing
- Jupyter Notebook
- Google Colab

## Run the Project Using Google Colab

The Jupyter notebook provides an interactive environment for executing the bioactivity extraction workflow.

1. Download `ChEMBL_API.ipynb` from this repository.
2. Open https://colab.research.google.com/
3. Select **File → Upload notebook**.
4. Upload the downloaded notebook.
5. Select **Runtime → Run all**.
6. Review the extracted EGFR bioactivity records and generated JSON output.

An active internet connection is required to access the ChEMBL REST API.

## Run Locally (Alternative)

Install the required Python dependency:

```bash
python -m pip install requests
```

Execute the Python script:

```bash
python chembl_api.py
```

The script retrieves activity data, filters the records and generates the JSON output file.

## Repository Structure

```text
chembl_egfr_search/
├── ChEMBL_API.ipynb
├── chembl_api.py
├── egfr_molecules.json
└── README.md
```

## Project Outputs

The primary output is:

`egfr_molecules.json`

This file contains structured EGFR-associated experimental bioactivity records, including compound identifiers, activity measurements, activity units and assay descriptions.

The generated dataset can serve as a starting point for downstream cheminformatics analysis after additional data curation.

## Potential Applications

| Application | Potential Use |
|---|---|
| Drug discovery research | Collection of target-associated experimental measurements |
| Cheminformatics | Compound activity data processing |
| Oncology research | Investigation of EGFR-associated bioactivity |
| QSAR modelling | Preparation of curated activity datasets |
| Machine learning | Development of compound activity prediction workflows |
| Pharmaceutical analytics | Automated collection of experimental data |
| Biomedical data engineering | Development of chemical database integration pipelines |

These applications represent potential downstream extensions rather than completed analyses.

## Limitations

- The current implementation is restricted to EGFR.
- Only 20 activity records are exported.
- Multiple records may correspond to the same compound.
- Activity measurements are derived from different experimental conditions.
- IC50 and Ki values are not directly interchangeable.
- Activity relations and assay confidence scores are not currently retained.
- Molecular structures and SMILES representations are not currently extracted.
- Comprehensive activity standardization and duplicate analysis are not implemented.
- Large-scale API pagination is not implemented.
- Extracted activity measurements do not establish clinical efficacy or drug safety.

## Future Improvements

- Dynamic biological target selection
- Large-scale bioactivity extraction using API pagination
- API retry mechanisms and request timeouts
- Unique compound identification
- Activity relation and assay confidence filtering
- Molecular structure and SMILES extraction
- RDKit-based molecular descriptor calculation
- Activity unit standardization
- pIC50 calculation for appropriately curated measurements
- Exploratory bioactivity data analysis
- Structure–activity relationship analysis
- QSAR machine learning model development
- Molecular fingerprint generation
- CSV and database export
- Interactive drug discovery dashboard using Streamlit
- Automated testing and reproducible data pipelines

## Responsible Use

This independent educational portfolio project uses publicly available experimental bioactivity data from ChEMBL.

It is intended to demonstrate Python programming, API integration, cheminformatics, pharmaceutical data extraction and biomedical data engineering skills.

The extracted measurements are not independently validated by this project and should not be interpreted as evidence of clinical effectiveness, therapeutic suitability or compound safety.

Users should acknowledge ChEMBL and cite the relevant original experimental publications when using the data.

## Author

**Anurag Yadav**

M.Tech Bioinformatics | University of Hyderabad

Research interests: Data Science, Machine Learning, Bioinformatics, Cheminformatics, Computational Drug Discovery and Artificial Intelligence.
