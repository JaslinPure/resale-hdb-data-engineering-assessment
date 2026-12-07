# HDB Resale Prices - Data Engineering Assessment

## Overview

This project uses Python to build an ETL pipeline for HDB resale transaction data from January 2012 to December 2017. The January 2012 dataset is used as the authoritative reference for data validation.

## Data Source

The datasets are retrieved from [data.gov.sg](https://data.gov.sg/) using the bulk CSV download API. The raw input files are also included in this repository.

## Libraries Used

- Pandas
- NumPy
- Requests
- ydata-profiling
- HMAC and Hashlib (Python standard libraries)

## How to Run the Notebook

The notebook was developed using Google Colab.

1. Download the .ipynb file from this repository.
2. Open the notebook in Google Colab.
3. Run the dependency installation cell and restart the runtime if required.
4. Run the remaining cells in sequence.

An internet connection is required to retrieve the datasets from the API.

## Pipeline Overview

- Retrieve the datasets and create the master dataset.
- Generate data profiling reports.
- Validate records against the authoritative January 2012 dataset.
- Quarantine invalid records and duplicate copies.
- Calculate the remaining lease as of 1 January 2027.
- Identify potentially anomalous resale prices using IQR.
- Generate unique Resale Identifiers and hash them using HMAC-SHA256.

## Output Groups

| Output Group | Description |
|---|---|
| Raw | Original source data |
| Cleaned | Records that pass the data quality checks |
| Transformed | Data that has undergone the required transformations |
| Quarantined | Invalid records and duplicate copies |
| Hashed | Cleaned data with hashed identifiers |

The outputs can be viewed within the notebook.

## Data Profiling Report

Further details on the profiling results, engineering decisions, assumptions and limitations can be found in the [Data Profiling Report](Data_Profiling_Report.md).
