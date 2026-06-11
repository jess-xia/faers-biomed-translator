# Lab Notebook: FAERS & Biomedical Translator Integration

## 2026-06-09
* **Objective:** Set up project
* **Action:** 
    * Created the overall project directory: `D:\Users\Jessica\faers-biomed-translator`
    * Set up a dedicated virtual environment called `faers-translator` 
    Created project folder and virtual environment, downloaded dependencies
    * Bash commands run:
    ```bash
    # Initialized virtual environment
    conda create -p ./.conda_env python=3.11 -c conda-forge -y
    conda activate ./.conda_env

    # Install Jupyter in the environment
    pip install jupyter ipykernel
    pip install requests pandas
    ```

## 2026-06-11
* **Objective:** Download and explore the dataset of the most recent quarter.
* **Action:** Viewed and computed summary statistics for the DEMO, DRUG, and REAC files in `01_faers_exploration.ipynb`.
* **Result:** There are more than 12k unique adverse event terms, however many of these are uninformative e.g. OFF LABEL USE or DRUG INEFFECTIVE. Requested access to MedDRA via Athena. 









## 2026-06-
* **Objective:** 
* **Action:** 
* **Result:** 