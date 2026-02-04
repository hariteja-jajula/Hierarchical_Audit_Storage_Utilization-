
# Hierarchical Audit of Theta Storage Utilization

This repository contains the analysis workflow described in the paper **"A Hierarchical Audit of Production Storage Utilization on the Theta Supercomputer"**. The notebook processes production Darshan logs to categorize storage utilization efficiency and identify actionable intervention sets for facility operators.

## Repository Contents

* **`Hierarchical_Analysis.ipynb`**: The primary Jupyter Notebook implementing the hierarchical audit. It performs volumetric partitioning, calculates robust I/O-time bandwidth, and classifies workloads into remediation categories (Application-limited vs. Stripe-limited).

## Data Availability

The analysis relies on public production logs from the Argonne Leadership Computing Facility (ALCF). You must download the specific 2023 datasets to run the notebook.

**Source:** [ALCF Reports Data](https://reports.alcf.anl.gov/data/)

### Download Instructions:

1. Navigate to the **Theta** section on the ALCF Reports page.
2. Locate and download the data for the **2023 calendar year** (2023-01-01 to 2023-12-31) for the following two datasets:
* **DARSHAN** (Format: CSV)
* **DIM_JOB_COMPOSITE** (Format: CSV) — *referred to as DJC in the code*


3. Once downloaded, ensure the CSV files are placed in the root directory of this repository.

*Note: The notebook expects filenames formatted similarly to `ANL-ALCF-DARSHAN-THETA_20230101_20231231.csv` and `ANL-ALCF-DJC-THETA_20230101_20231231.csv`.

##  Usage

1. **Install Prerequisites:**
Ensure you have a Python environment with `pandas` and `numpy` installed.
```bash
pip install pandas numpy notebook

```


2. **Run the Analysis:**
Launch the Jupyter Notebook:
```bash
jupyter notebook Hierarchical_Analysis.ipynb

```


Execute the cells sequentially to reproduce the audit logic, efficiency tables, and user-concentration statistics found in the paper.
