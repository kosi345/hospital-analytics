# 🏥 Hospital Operations Analytics — Final Report
**Project:** Hospital Operations Performance Analysis  
**Dataset:** 1,500 Patient Admissions (2022–2024)  
**Tool:** Microsoft Power BI Desktop  
**Data Model:** Star Schema — 4 connected tables  
**Author:** Data Analytics Portfolio Project  

---

##  Project Overview

This project analyses 1,500 simulated hospital patient admissions across 8 departments to answer one central business question:

> **"How is this hospital actually performing — and where are the biggest opportunities for improvement?"**

The dataset covers everything from patient demographics and clinical outcomes to financial performance and doctor metrics. The goal was to move beyond surface level reporting and produce actionable insights that a real hospital administrator could use to make decisions.

As established at the start of this project:
> *"The job of an analyst is really not a small thing. People usually assume a lot of things — but analysts go a long way to proving those assumptions either wrong or right."*

---

##  Dataset Description

| Property | Detail |
|---|---|
| Total Patient Records | 1,500 |
| Date Range | January 2022 — December 2024 |
| Departments Covered | Emergency, Surgery, ICU, General Ward, Oncology, Cardiology, Paediatrics, Orthopaedics |
| Diagnoses Covered | 15 conditions across 8 medical categories |
| Doctors | 30 doctors across all departments |
| Tables | 4 (Patients, Departments, Doctors, Diagnoses) |

### Table Structure

| Table | Rows | Purpose |
|---|---|---|
| Patients | 1,500 | Main fact table — one row per admission |
| Departments | 8 | Department names, bed capacity, type |
| Doctors | 30 | Doctor names, specialty, experience, rating |
| Diagnoses | 15 | Diagnosis names, category, chronic flag, cost range |

---

##  Data Model

The project uses a **Star Schema** — the industry standard structure for Power BI analytics:

```
              [Diagnoses]
                   |
                   | (1)
                   |
(*)                |                    (*)
[Departments]——(*)[Patients](*)——————[Doctors]
      (1)                                |
                              (inactive relationship
                               to Departments)
```

- **Patients** = Fact Table (contains measurements)
- **Departments, Doctors, Diagnoses** = Dimension Tables (contain descriptions)
- All relationships are Many-to-One
- Doctors → Departments relationship set to inactive to resolve ambiguous path conflict

---

##  Data Cleaning Summary

All cleaning was performed inside **Power Query** in Power BI Desktop.

| Issue | Column | Fix Applied |
|---|---|---|
| Empty strings | insurance_type | Replaced blanks with "Unknown"; kept "None" as valid category |
| Null values | satisfaction_score | Replaced with column average (mean imputation) |
| Null values | wait_time_mins | Replaced with column average |
| Null values | blood_type | Replaced with "Unknown" |
| Null values | region | Replaced with "Unknown" |
| Missing data type | satisfaction_score | Enforced as Decimal Number |
| No age segmentation | age | Added age_group column (Under 18, 18-34, 35-49, 50-64, 65+) |
| No margin metric | billing/cost | Added profit_margin_pct custom column |

### Important Cleaning Decision
The `insurance_type` column had both **blank values** AND **"None"** values. These were treated differently:
- **Blank** = data entry error → replaced with "Unknown"
- **"None"** = patient genuinely has no insurance → kept as is

This distinction matters for financial analysis — uninsured patients represent a specific revenue risk category.

---

##  DAX Measures Created

18 measures were created to power all dashboard visuals:

| Measure | Formula Type | Purpose |
|---|---|---|
| Total Patients | COUNTROWS | Total admissions count |
| Total Revenue | SUM | Total billing amount |
| Total Cost | SUM | Total treatment cost |
| Total Profit | SUM | Total profit |
| Profit Margin % | DIVIDE | Profit as % of revenue |
| Avg Length of Stay | AVERAGE | Average days per admission |
| Avg Billing Amount | AVERAGE | Average charge per patient |
| Readmission Rate % | DIVIDE + FILTER | % of patients readmitted |
| Avg Wait Time | AVERAGE | Average wait in minutes |
| Avg Satisfaction Score | AVERAGE | Patient satisfaction 1-10 |
| Mortality Rate % | DIVIDE + FILTER | % of patients deceased |
| Bed Occupancy Rate % | DIVIDE | % of beds occupied |
| Recovery Rate % | DIVIDE + FILTER | % of patients recovered |
| Emergency Admission Rate % | DIVIDE + FILTER | % emergency vs planned |
| Cost Per Patient | DIVIDE | Average cost per admission |
| Revenue Per Patient | DIVIDE | Average revenue per admission |
| Chronic Patient Rate % | CALCULATE + RELATED | % patients with chronic conditions |
| MoM Revenue Change % | VAR + DATEADD + LAG | Month over month revenue growth |

---

##  Dashboard Structure

The dashboard is organised across **4 pages:**

| Page | Focus | Key Visuals |
|---|---|---|
| 1 — Executive Summary | High level overview | KPI cards, trend line, outcomes donut, year slicer |
| 2 — Patient & Clinical Analysis | Patient demographics and clinical performance | Admissions by dept, readmission rates, age groups, length of stay |
| 3 — Financial Performance | Revenue, cost and profitability | Revenue vs cost chart, insurance breakdown, financial table |
| 4 — Doctor & Operational | Staff and operational efficiency | Doctor scatter, wait times, bed occupancy, mortality rates |

---

##  Key Findings

### Finding 1 — Oncology Is The Highest Revenue Department
**What we assumed:** Surgery would be the most expensive department.  
**What the data showed:** Oncology generates the most revenue at **$9.2M** — significantly ahead of Cardiology at **$7.8M.** Surgery is actually the lowest revenue department.

**Why this makes sense:**  
Cancer treatment is not a single event. A patient comes in for surgery to remove a tumour — that is one admission. Then they come back repeatedly for chemotherapy sessions, radiation therapy, follow up scans, managing side effects. Each visit is a new admission with new billing. This repeat-visit nature of cancer care generates more cumulative revenue than a one-time surgery.

**Business implication:**  
Oncology departments need the most sustained resource investment — not just for surgery but for ongoing treatment capacity. Cutting oncology resources to save money would reduce the hospital's highest revenue stream.

---

### Finding 2 — Stroke Has The Longest Average Length of Stay
**What we assumed:** Surgery patients would stay the longest due to recovery time.  
**What the data showed:** Stroke patients have an average length of stay of **12.4 days** — the highest of all diagnoses. Heart attack patients average 8.8 days. Surgery patients are lower.

**Why this makes sense:**  
A stroke damages the brain. Unlike a broken bone that just needs to heal — stroke patients often lose the ability to speak, move or function independently. Recovery requires physiotherapy, speech therapy and occupational therapy — all of which happen in hospital before discharge. This extended rehabilitation process drives up length of stay dramatically.

**Business implication:**  
Stroke patients occupy beds for nearly 2 weeks on average. Hospitals need to plan bed capacity accordingly and invest in rehabilitation services to help patients recover faster and free up beds sooner.

---

### Finding 3 — Hypertension Has The Highest Readmission Rate
**What we assumed:** Cancer and Hypertension would have the highest readmission rates.  
**What the data showed:** Hypertension tops the readmission chart followed by Heart Attack and Stroke — all cardiovascular conditions.

**Your prediction was CORRECT **

**Why this makes sense:**  
Hypertension has no cure — only management. Patients go home with medication but if they don't take it regularly, eat badly, drink alcohol or get stressed — their blood pressure spikes and they're back in hospital. This revolving door pattern is the defining characteristic of chronic condition management.

**Business implication:**  
Hospitals should invest in **post-discharge support programs** for hypertension patients — phone check-ins, medication reminders, dietary counselling. Reducing readmissions saves money (readmissions are often unbillable) and improves patient outcomes simultaneously.

---

### Finding 4 — Private and Government Insurance Generate Equal Revenue
**What we assumed:** Private insurance would generate more revenue since private patients are charged higher rates.  
**What the data showed:** Both Private and Government insurance generated **$9.6M each** — virtually identical.

**Why this is interesting:**  
Government insurance covers more patients but at lower rates per patient. Private insurance covers fewer patients but at higher rates. The two effects cancel each other out resulting in equal total revenue. This is a common pattern in mixed healthcare systems.

**Business implication:**  
The hospital is not over-reliant on any single insurance type — a healthy balance. However uninsured patients (None category) generate only $2.1M despite likely representing significant treatment costs — this gap represents the hospital's charity care burden.

---

### Finding 5 — Surgery Has The Longest Patient Wait Times
**What we assumed:** Emergency would have the longest wait times since it's always busy.  
**What the data showed:** Surgery has the longest average wait time at **143 minutes** followed by ICU at **135 minutes.** Emergency is actually in the middle at **117 minutes.**

**Why this makes sense:**  
Emergency departments are designed for speed — getting patients seen quickly is their entire purpose. Surgery waits are long because operations require extensive preparation — surgical team availability, anaesthetist scheduling, theatre sterilisation, pre-operative assessments. All of this happens before the patient even enters the operating theatre.

**Business implication:**  
Long surgical wait times are partly unavoidable due to preparation requirements. However they can be reduced through better surgical scheduling systems and pre-admission assessment clinics where patients complete pre-operative requirements before their admission date.

---

### Finding 6 — Sepsis and Lung Cancer Have The Highest Mortality Rates
This finding was not in our original hypotheses — the data revealed it independently.

Sepsis and Lung Cancer top the mortality rate chart — both are conditions where late diagnosis dramatically worsens outcomes. Sepsis (blood poisoning) can kill within hours. Lung cancer is often diagnosed at stage 3 or 4 when treatment options are limited.

**Business implication:**  
Hospitals should invest in **early warning systems** for sepsis — automated alerts when blood test results indicate infection spreading to the bloodstream. For lung cancer — community screening programs that catch the disease earlier dramatically improve survival rates.

---

##  Hypothesis Testing Results

At the start of the project four hypotheses were made based on domain knowledge:

| Hypothesis | Prediction | Result |
|---|---|---|
| H1 — Surgery most expensive | Surgery has highest cost | ❌ Oncology is highest revenue |
| H2 — Emergency highest burden | Emergency has most patients | ⚠️ Partially — Emergency is busy but Cardiology has most admissions |
| H3 — Cancer highest readmissions | Cancer top readmission diagnosis | ⚠️ Partially — Hypertension tops it, Cancer is high |
| H4 — Hypertension keeps returning | Hypertension high readmissions | ✅ Confirmed — highest readmission rate |

**Key lesson:**  
2 out of 4 hypotheses were wrong or only partially correct. This is completely normal and actually the point of data analysis. If our assumptions were always right we wouldn't need analysts. The value is in finding where reality differs from assumption — because that gap is where improvement opportunities live.

---

## Recommendations

Based on all findings the following recommendations are made:

**1. Invest in Oncology capacity**  
It is the highest revenue department. Expanding oncology beds and treatment capacity directly grows hospital revenue while serving patients with complex long-term needs.

**2. Create a Hypertension Management Program**  
Post-discharge phone follow-ups, medication adherence support and dietary counselling for hypertension patients. Target: reduce readmission rate by 15% within 12 months.

**3. Implement Sepsis Early Warning System**  
Automated alerts for sepsis indicators in blood test results. Sepsis caught early has survival rates above 80%. Sepsis caught late drops below 30%. Technology investment here saves lives.

**4. Reduce Surgical Wait Times Through Better Scheduling**  
Introduce pre-admission assessment clinics where surgical patients complete all pre-operative requirements before their admission date. This reduces day-of-surgery delays and improves theatre utilisation.

**5. Stroke Rehabilitation Investment**  
Average length of stay of 12.4 days is very high. Investing in an on-site rehabilitation unit with physiotherapy and speech therapy reduces length of stay and frees up beds for new admissions.

**6. Uninsured Patient Financial Assistance**  
Uninsured patients (None category) generate only $2.1M. A financial assistance and payment plan program could recover more revenue from this group while maintaining the hospital's community service obligation.

---

##  Limitations

| Limitation | Impact |
|---|---|
| Dataset is simulated | Findings are directional — not from real hospital records |
| No real-time data | Dashboard shows historical patterns not live operations |
| No patient comorbidities | Real patients often have multiple conditions simultaneously |
| No staffing data | Cannot analyse nurse-to-patient ratios or staffing costs |
| No readmission tracking across years | Cannot see if same patient readmitted multiple times |

---

##  Tools & Technologies Used

| Tool | Purpose |
|---|---|
| Python | Dataset generation |
| Power BI Desktop | Data cleaning, modeling, DAX measures, dashboard |
| Power Query | Data transformation and cleaning |
| DAX | Calculated measures and KPIs |
| GitHub | Version control and portfolio publishing |

---

##  Project Structure

```
hospital_analytics/
│
├── data/
│   ├── hospital_patients.csv       # Main patient admissions data
│   ├── hospital_departments.csv    # Department reference data
│   ├── hospital_doctors.csv        # Doctor reference data
│   └── hospital_diagnoses.csv      # Diagnosis reference data
│
├── powerbi/
│   └── hospital_dashboard.pbix     # Full Power BI dashboard file
│
├── screenshots/
│   ├── page1_executive_summary.png
│   ├── page2_patient_clinical.png
│   ├── page3_financial.png
│   └── page4_doctor_operational.png
│
├── FINAL_REPORT.md                 # This report
└── README.md                       # Project overview for GitHub
```

---

##  Personal Reflection

This project covered the complete lifecycle of a real-world data analytics project:

- Understanding a new domain (hospital operations) from scratch
- Designing a multi-table dataset with realistic patterns
- Cleaning data using Power Query
- Building a professional Star Schema data model
- Writing 18 DAX measures from basic SUM to advanced CALCULATE and DATEADD
- Designing a 4-page interactive dashboard
- Drawing insights and making recommendations

The most important lesson from this project:

> *"Data analytics is not about making charts. It is about asking the right questions, letting the data answer honestly, and communicating what you find clearly enough that someone can act on it."*

Every finding in this report started as a question. The data answered some questions the way we expected. Others it answered completely differently. Both outcomes are valuable — because the goal was never to be right. The goal was to find the truth.

---

*Report generated as part of a Power BI data analytics portfolio project.*  
*Dataset: 1,500 simulated hospital admissions | Period: 2022–2024*
