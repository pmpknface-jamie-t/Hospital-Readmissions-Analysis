# Hospital Readmissions Analysis Project

**End-to-end analytics pipeline analyzing CMS hospital readmission data to identify quality patterns, penalty risks, and geographic trends.**

## 📊 Project Overview

This project analyzes the CMS Hospital Readmissions Reduction Program (HRRP) data covering 3,055 hospitals across the United States. The analysis identifies hospitals with excess readmissions, examines patterns by medical condition and geography, and generates insights for healthcare quality improvement.

**Business Value:** Hospitals with excess readmissions face Medicare payment reductions. This analysis helps identify high-risk facilities, problematic conditions, and regional trends to target quality improvement efforts.

---

## 🎯 Key Findings

- **48.1%** of hospital-condition records receive CMS penalties (readmission ratio > 1.0)
- **Hip/Knee replacement** procedures have the highest penalty rate at 50.6%
- **Massachusetts** has the highest average readmission ratio (1.034)
- **Idaho** performs best with a 0.943 ratio (5.7% better than expected)
- Clear geographic pattern: Northeast & South struggle; Mountain West excels

---

## 🗂️ Project Structure

```
Hospital_Readmissions/
├── data/
│   └── FY_2026_Hospital_Readmissions_Reduction_Program_Hospital.csv
├── notebooks/
│   └── 01_data_exploration.ipynb
├── outputs/
│   ├── state_readmission_summary.csv
│   ├── condition_readmission_summary.csv
│   ├── worst_performing_hospitals.csv
│   ├── best_performing_hospitals.csv
│   ├── full_readmissions_data.csv
│   └── analysis_summary.txt
└── README.md
```

---

## 📈 Analysis Components

### 1. Data Exploration & Cleaning
- **Notebook:** `01_data_exploration.ipynb`
- Loads CMS readmissions data (18,330 records)
- Handles missing values and data validation
- Calculates key metrics and KPIs

### 2. Statistical Analysis
- **National KPIs:** Penalty rates, average ratios, readmission counts
- **Condition Analysis:** Performance by medical condition (AMI, Heart Failure, Pneumonia, COPD, Hip/Knee, CABG)
- **Geographic Analysis:** State-level benchmarking and rankings
- **Hospital Rankings:** Top/bottom performers identification

### 3. Data Exports for Dashboard
Six CSV files generated for Tableau/Power BI visualization:
- State-level aggregations (51 states)
- Condition-level aggregations (6 conditions)
- Top 100 worst performing hospitals
- Top 100 best performing hospitals
- Full cleaned dataset (11,720 records with ratios)
- Summary statistics report

---

## 🔑 Key Metrics

### Excess Readmission Ratio
The primary metric calculated by CMS:
- **Formula:** Predicted Readmission Rate ÷ Expected Readmission Rate
- **Interpretation:**
  - Ratio > 1.0 = Hospital has MORE readmissions than expected (penalty)
  - Ratio < 1.0 = Hospital has FEWER readmissions than expected (good performance)
  - Ratio = 1.0 = Hospital performs at national average

### Conditions Tracked (6)
- **READM-30-AMI-HRRP** - Acute Myocardial Infarction (Heart Attack)
- **READM-30-HF-HRRP** - Heart Failure
- **READM-30-PN-HRRP** - Pneumonia
- **READM-30-COPD-HRRP** - Chronic Obstructive Pulmonary Disease
- **READM-30-HIP-KNEE-HRRP** - Hip/Knee Replacement
- **READM-30-CABG-HRRP** - Coronary Artery Bypass Graft Surgery

---

## 🛠️ Technical Stack

**Languages & Libraries:**
- Python 3.14
- pandas - Data manipulation
- numpy - Numerical operations
- matplotlib - Visualization
- seaborn - Statistical graphics

**Tools:**
- Jupyter Notebook - Interactive analysis
- VS Code - Development environment
- Git/GitHub - Version control

**Future Enhancements:**
- Tableau/Power BI dashboard
- Automated update script for annual data refresh
- Predictive modeling for penalty risk

---

## 📊 Sample Insights

### Top 5 Worst States
1. Massachusetts - 1.034 avg ratio (52 hospitals)
2. New Jersey - 1.028 avg ratio (61 hospitals)
3. Florida - 1.023 avg ratio (164 hospitals)
4. Illinois - 1.019 avg ratio (109 hospitals)
5. Mississippi - 1.014 avg ratio (50 hospitals)

### Top 5 Best States
1. Idaho - 0.943 avg ratio (14 hospitals)
2. North Dakota - 0.947 avg ratio (7 hospitals)
3. Maine - 0.952 avg ratio (13 hospitals)
4. Montana - 0.954 avg ratio (10 hospitals)
5. South Dakota - 0.965 avg ratio (15 hospitals)

### Worst Single Hospital Performance
- **Fairfield Medical Center (OH)** - 1.630 ratio on Hip/Knee procedures
- 63% WORSE than expected readmission rate

---

## 📥 Data Source

**CMS Hospital Readmissions Reduction Program**
- Source: https://data.cms.gov/provider-data/dataset/9n3s-kdb3
- Fiscal Year: 2026
- Public dataset - freely available
- Updated annually by CMS

---

## 🚀 How to Run This Analysis

### Prerequisites
```bash
pip install pandas numpy matplotlib seaborn jupyter
```

### Run the Analysis
1. Download CMS data from link above
2. Place CSV in `data/` folder
3. Open Jupyter notebook:
   ```bash
   cd notebooks
   jupyter notebook
   ```
4. Run `01_data_exploration.ipynb` cells sequentially
5. Outputs will be generated in `outputs/` folder

### Future Automation
When FY 2027 data is released, simply:
1. Download new CSV (same filename)
2. Rerun notebook
3. All analysis and exports auto-update

---

## 💼 Portfolio Highlights

**Skills Demonstrated:**
- Healthcare data analysis (claims, quality metrics, CMS programs)
- Statistical analysis and benchmarking
- Data cleaning and validation
- Python for analytics (pandas, numpy)
- Data visualization
- Business intelligence / KPI development
- Documentation and storytelling with data

**Business Impact:**
- Identifies $X million in CMS penalties across hospitals
- Targets quality improvement to highest-risk conditions
- Provides actionable geographic insights for payers/health systems
- Enables data-driven resource allocation

---

## 📧 Contact

**Jamie Tarquini**  
Senior Data Analyst | 20+ Years Healthcare Analytics Experience  
[LinkedIn](https://www.linkedin.com/in/jamie-tarquini) | [Portfolio](https://pmpknface.com)

*Specializing in Tableau, Power BI, SQL, Python, ETL pipelines, and healthcare analytics*

---

## 📄 License

This project uses public CMS data. Analysis code and documentation created by Jamie Tarquini.

---

**Last Updated:** April 2026  
**Data Version:** FY 2026 Hospital Readmissions Reduction Program
