# Malaysia Public Health & Mental Health Workforce Analytics (Power BI)

## 📌 Project Overview
This project features an interactive, one-page **Power BI Dashboard** designed to evaluate Malaysia's public healthcare capacity, socioeconomic indicators, and mental health workforce distribution across all states and federal territories. 

By integrating demographic, economic, and Ministry of Health (MOH) datasets, this dashboard moves beyond surface-level headcounts to analyze **workforce equity**, **per-capita density against international benchmarks**, and **state-level staffing deficits**.

---

## 📊 Dashboard Architecture & Layout

The dashboard is structured into four primary analytical zones:

1. **Global Interactive Slicers:** Dynamic filtering by `Year`, `State`, and `Profession Category`.
2. **Executive KPI Cards:** High-level summary metrics tracking Total Population, Average Poverty Rate, PeKa B40 Screenings, Psychiatric Service Expenditure (RM), and Total Clinical Staff.
3. **Health & Workforce Distribution:**
   * **Choropleth Map:** Geographic distribution of adult mental health prevalence overlaid with PeKa B40 screening volume.
   * **Clustered Column Charts:** Comparative analysis of adult vs. child mental health prevalence and state-by-state clinical workforce gaps.
   * **Stacked Bar Chart:** Breakdown of Allied Health Professionals across primary, secondary, and state-level hospital facilities.
4. **Socioeconomic & Clinical Burden Correlations:**
   * **Scatter Plots:** Correlating mean household income against severe depression (DASS-21) detection rates, and clinical workforce density against psychiatric bed-occupancy rates.
   * **Time-Series Trends:** Tracking the growth of Allied Health Professionals across Peninsular Malaysia, Sabah, and Sarawak.

---

## 📂 Data Sources & Data Modeling

The underlying star-schema data model connects multiple public health and socioeconomic datasets using centralized **State** and **Year** dimension tables:

* `moh fact 2.csv`: Psychiatric clinical workforce headcounts, psychiatrists, psychiatric nurses, hospital bed occupancy rates, mental health prevalence, DASS-21 screening detection, and psychiatric expenditure (RM).
* `demographics.csv`: Historical and current population totals, age brackets, and ethnic compositions by state.
* `economy state.csv`: State-level poverty rates and mean household income.
* `HR_Post 2.csv` & `Public AHP 2.csv`: Healthcare human resource allocations across hospital tiers and regional Allied Health Professional trends.
* `Profession_Dimension.csv`: Lookup table categorizing medical and allied health specialties.
* `Peka_B40_Data_Cleaned.csv`: Daily health screening uptake for the B40 income group.

---

## 🧮 Key DAX Measures

To uncover true staffing shortages and prevent population skews, the following custom DAX measures were engineered:

### 1. Clinical Workforce Density (Per 100k Population)
Standardizes headcount relative to state population size to allow fair comparisons against World Health Organization (WHO) and regional benchmarks.
```dax
Clinical Workforce per 100k = 
DIVIDE(
    SUM('public fact_moh'[num_clinical_workforce]),
    SUM('public demographics'[population_total]),
    BLANK()
) * 100000
```

### 2. Required Workforce & Staffing Gap (Target: 13 per 100k)
Calculates the exact number of clinical mental health workers required per state based on the latest census year, identifying specific headcount deficits (positive values) or surpluses (negative values).
```dax
Required Clinical Workforce = 
VAR LatestYear = MAX('public demographics'[year])
VAR CurrentPop = 
    CALCULATE(
        SUM('public demographics'[population_total]),
        'public demographics'[year] = LatestYear
    )
RETURN
    DIVIDE(CurrentPop, 100000, 0) * 13

Workforce Gap = 
VAR TargetStaff = [Required Clinical Workforce]
VAR ActualStaff = SUM('public fact_moh'[num_clinical_workforce])
RETURN
    TargetStaff - ActualStaff
```

### 3. Workforce Equity Ratio
Evaluates whether a state holds a proportionate share of the national mental health workforce relative to its share of the national population ($>1.0$ indicates over-representation; $<1.0$ indicates under-representation).
```dax
Workforce Equity Ratio = 
VAR StateWorkforce = SUM('public fact_moh'[num_clinical_workforce])
VAR NationalWorkforce = 
    CALCULATE(
        SUM('public fact_moh'[num_clinical_workforce]), 
        REMOVEFILTERS('public dim_state'[state_name])
    )
VAR StateWorkforceShare = DIVIDE(StateWorkforce, NationalWorkforce, 0)

VAR StatePop = SUM('public demographics'[population_total])
VAR NationalPop = 
    CALCULATE(
        SUM('public demographics'[population_total]), 
        REMOVEFILTERS('public dim_state'[state_name])
    )
VAR StatePopShare = DIVIDE(StatePop, NationalPop, 0)

RETURN
    DIVIDE(StateWorkforceShare, StatePopShare, 0)
```

---

## 🔍 Key Analytical Insights

* **Distribution Skew vs. Absolute Shortage:** While the *Workforce Equity Ratio* highlights severe centralization in Federal Territories (such as W.P. Putrajaya and W.P. Labuan) due to small local populations and federal headquarters staffing, absolute *Workforce Density* confirms an overarching national shortage across major states.
* **High-Deficit States:** Measured against a target benchmark of 13 mental health workers per 100,000 residents, high-population states face the steepest absolute staffing deficits—led by **Selangor (~765 staff deficit)**, **Johor (~377)**, and **Sabah (~300)**.
* **Data Caveats & Cleaning:** Historical population tables were filtered to the latest census year to prevent multi-decade aggregation inflation. Additionally, 2019 psychiatric expenditure entries reflect standardized placeholder values (RM 200,000 across states) and should be interpreted alongside historical multi-year spending trends.

---

## 🚀 How to Use
1. Clone this repository to your local machine.
2. Open the `.pbix` file in **Power BI Desktop**.
3. If refreshing data sources, update the file path parameters in **Power Query Editor** (`Transform Data` -> `Data source settings`) to point to the local `/data` folder containing the `.csv` files.
