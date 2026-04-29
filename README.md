# Analyzing and Visualizing Usage for HRA User Interfaces Using Amazon CloudFront Logs

**Course:** INFO I590 · Indiana University Bloomington   
**Sponsor:** Rishi Mulkutkar · hmulkut@iu.edu · CNS, Indiana University  
**Team K:** Karthikeyan Sundara Anandam · Kishore Kumar Jayaraj · Mahendravarmaa Anbarasan · Ganeshkumar Ashok · Harish Maheswaran

---

## Project Overview

This project analyses Amazon CloudFront access logs from the Human Reference Atlas (HRA) platform to answer five research questions about user behaviour across the RUI, EUI, and CDE interfaces. The pipeline processes ~12.8M log events and exports summary CSVs for Power BI visualisation.

---

## Repository Contents

| File | Description |
|------|-------------|
| `HRA_Data_Processing_final.ipynb` | Main notebook — cleaning, feature engineering, CSV export |
| `summary_ui_events.csv` | Event counts by UI component and event type |
| `summary_daily_traffic.csv` | Daily request counts by source and traffic type |
| `summary_country.csv` | Request counts by country |
| `summary_hourly.csv` | Hourly usage patterns |
| `summary_top_uris.csv` | Top 50 most-used URI stems (human traffic) |
| `summary_opacity.csv` | RUI opacity change counts over time |
| `summary_spatial_real.csv` | EUI spatial search counts over time |
| `summary_events_real.csv` | Full event type distribution |

---

## Setup & Installation

### 1. Clone the repository
```bash
git clone https://github.com/karthi9080/Analyzing-and-Visualizing-Usage-for-HRA-User-Interfaces-Using-Amazon-CloudFront-Logs.git
cd Analyzing-and-Visualizing-Usage-for-HRA-User-Interfaces-Using-Amazon-CloudFront-Logs
```

### 2. Create a Python environment
```bash
conda create -n hra-env python=3.10 -y
conda activate hra-env
pip install pandas pyarrow fastparquet openpyxl numpy jupyter
```

### 3. Download the data files
Download the two Parquet files from the project Google Drive and place them in the repo root:
- `2026-01-13_hra-logs.parquet`
- `2026-033-23_cns-logs.parquet`

**Dataset:** https://drive.google.com/drive/folders/14KixFe93ZxHf0ps8mBA-hKYqCJHoiRvG  
**Data model:** https://drive.google.com/file/d/1r0aoyW1DmgHDkRlwrpJDY5MJLkXq-F-C/view

### 4. Run the notebook
```bash
jupyter notebook
```
Open `HRA_Data_Processing_final.ipynb` and run **Kernel → Restart & Run All**.

---

## Key Findings

| Research Question | Finding |
|---|---|
| Q1: Event frequency distribution | Ontology query and cell_type_query dominate; HRA traffic surged post-2022 |
| Q2: UI element usage | EUI leads (~2M events); CDE and RUI significantly underutilised |
| Q3: RUI opacity changes | 1,482 events — low but present, spikes align with workshops |
| Q4: EUI spatial searches | 93,130 events — spatial search is a core workflow |
| Q5: CDE histogram/violin downloads | Only 12 events — critical discoverability gap |

---

## Dashboard

The Power BI dashboard (`Info_final.pbix`) requires **Power BI Desktop** (Windows, free).  
Open the file and use the **Source** and **Traffic Type** slicers to filter all visuals.

---

## Links

- **HRA Portal:** https://humanatlas.io  
- **RUI:** https://apps.humanatlas.io/rui  
- **EUI:** https://apps.humanatlas.io/eui  
- **CDE:** https://apps.humanatlas.io/cde  
- **CloudFront Log Docs:** https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/AccessLogs.html
