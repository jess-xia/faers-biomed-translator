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
* **Action:** 
    * Viewed and computed summary statistics for the DEMO, DRUG, and REAC files in `01_faers_exploration.ipynb`.
    * Set up git repository and pushed to github
    ```bash
    # Initialize the repository and force the default branch to 'main'
    git init -b main

    # Check what Git can see (you should see your notebooks and your .gitignore, but NO giant data files)
    git status

    # Stage everything that isn't ignored
    git add .

    # Lock in your first official snapshot
    git commit -m "Initial commit: Add exploration notebooks and lab logs"

    # Link your local folder to your remote GitHub vault
    git remote add origin https://github.com/jess-xia/faers-biomed-translator.git

    # Push your code upstream to the cloud
    git push -u origin main
    ```
* **Result:** There are more than 12k unique adverse event terms, however many of these are uninformative e.g. OFF LABEL USE or DRUG INEFFECTIVE. Requested access to MedDRA via Athena. 


## 2026-07-16
* **Objective:** Understand the underlying structure of the MedDRA database

* **Action:** 
    * U of T has a MedDRA subscription. To access, go to: https://apps.meddra.org/selfservice/, under User Credentials- Retrieve MedDRA ID, Retrieve MedDRA Password
    * See `.env` for the saved username and password
    * Instructional videos: https://www.meddra.org/instructional-videos
    * Web browser access: https://tools.meddra.org/wbb/
    * Downloaded MedDRA version 29.0 from here https://www.meddra.org/software-packages
        * Unzip password stored in .env
    * See `02_MedDRA_exploration.ipynb` for python code
    
* **Result:** 
    * There are 5 level in the MedDRA hierarchy: https://www.meddra.org/how-to-use/basics/hierarchy
        * LLT - Lowest Level Term (e.g. feeling queasy)
        * PT - Preferred Term (e.g. nausea)
        * HLT - High Level Term (e.g. nausea and vomiting symptoms)
        * HLGT - High Level Group Term (e.g. Gastrointestinal signs and symptoms)
        * SOC - System Organ Class (e.g. Gastrointestinal disorders)
    * System Organ Class (SOC) and Standard Medical Query (SMQ) are two ways that terms in MedDRA is organized
        * SOC is strictly hierarchical, one preferred term can map to multiple SOCs
        * SMQ is grouped collections. 
        * Both can be useful for my purposes. I will start with SOC for now. 
        * https://www.lexjansen.com/phuse/2014/is/IS03.pdf

## 2026-07-21
* **Objective:** Explore the biomedical translator KG and understand its underlying structure
* **Action:**
    * Downloaded `tmkp.tar.zst` from `https://kgx-storage.ci.transltr.io/releases/tmkp/latest/` to `data\raw\translator`
        * TMKP stands for text mining knolwedge provider. Looking at the webpage and the direct paths extracted between drugs and genes, most were from the `Text Mining Targeted Association API`
        * Also downloaded `translator_kg_open.tar.zst` but for some reason there were much fewer hits and no directionality
    * See `03_NCATS_translator_exploration.ipynb` for python code