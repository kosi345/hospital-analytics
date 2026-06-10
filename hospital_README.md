## Hospital Operations Analytics Dashboard

> *"The job of an analyst is not a small thing. People assume — analysts prove."*

A complete end-to-end hospital operations analytics project built in **Microsoft Power BI** — analysing 1,500 patient admissions across 8 departments to uncover performance patterns, financial insights and clinical outcomes.

---

## Quick Summary

| Finding | Result |
|---|---|
| Highest revenue department | **Oncology** — $9.2M |
| Longest average length of stay | **Stroke** — 12.4 days |
| Highest readmission diagnosis | **Hypertension** — chronic condition |
| Longest patient wait times | **Surgery** — 143 mins average |
| Equal revenue insurance types | **Private & Government** — $9.6M each |
| Highest mortality diagnoses | **Sepsis & Lung Cancer** |

---

##  Dashboard Preview

### Page 1 — Executive Summary
![Executive Summary](Screenshots\executivesummary.png)

### Page 2 — Patient & Clinical Analysis
![Patient Clinical](Screenshots\Patientandclinicalanalysis.png)

### Page 3 — Financial Performance
![Financial](Screenshots\financialperformance.png)

### Page 4 — Doctor & Operational Performance
![Doctor Operational](Screenshots\Doctorandoperationalanalysis.png)

---

##  Tools Used

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=flat&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-F2C811?style=flat)
![Power Query](https://img.shields.io/badge/Power%20Query-217346?style=flat)

---

##  Project Structure

```
hospital_analytics/
│
├── data/
│   ├── hospital_patients.csv       # 1,500 patient admissions
│   ├── hospital_departments.csv    # 8 departments
│   ├── hospital_doctors.csv        # 30 doctors
│   └── hospital_diagnoses.csv      # 15 diagnoses
│
├── powerbi/
│   └── hospital_dashboard.pbix     # Full Power BI file
│
├── screenshots/
│   ├── page1_executive_summary.png
│   ├── page2_patient_clinical.png
│   ├── page3_financial.png
│   └── page4_doctor_operational.png
│
├── FINAL_REPORT.md                 # Detailed findings
└── README.md                       # This file
```

---

##  How To Open This Project

### Requirements
- Microsoft Power BI Desktop (free download at powerbi.microsoft.com)

### Steps
1. Clone this repository:
```bash
git clone https://github.com/YOUR_USERNAME/hospital-analytics.git
```
2. Open Power BI Desktop
3. Open `powerbi/hospital_dashboard.pbix`
4. The dashboard loads with all 4 pages ready to explore

---

##  Data Model

This project uses a **Star Schema** — industry standard for Power BI:

```
         [Diagnoses]
              |
              |
[Departments]—[Patients]—[Doctors]
```

- **Patients** = Fact Table (measurements and numbers)
- **Departments, Doctors, Diagnoses** = Dimension Tables (descriptions)

---

##  DAX Measures (18 Total)

Key measures built for this project:

| Category | Measures |
|---|---|
| Volume | Total Patients, Emergency Admission Rate % |
| Financial | Total Revenue, Total Cost, Total Profit, Profit Margin %, Cost Per Patient, Revenue Per Patient |
| Clinical | Avg Length of Stay, Readmission Rate %, Recovery Rate %, Mortality Rate % |
| Operational | Bed Occupancy Rate %, Avg Wait Time, Avg Satisfaction Score |
| Time Intelligence | MoM Revenue Change % |
| Patient Mix | Chronic Patient Rate % |

---

##  Key Findings

### 1. Oncology Dominates Revenue
Cancer treatment generates the most revenue because patients require multiple admissions — surgery, chemotherapy, follow-up scans. Not a one-time event.

### 2. Stroke Patients Stay Longest
Average 12.4 days — because stroke recovery requires physiotherapy, speech therapy and occupational therapy before safe discharge.

### 3. Hypertension — The Revolving Door
Highest readmission rate of all diagnoses. Hypertension has no cure — only management. Patients who stop medication or change lifestyle come straight back.

### 4. Surgery Waits Longer Than Emergency
Surgery wait times average 143 minutes vs Emergency's 117 minutes — because surgery requires extensive preparation before the patient enters theatre.

### 5. Spending Does Not Equal Revenue
Oncology spends the most on treatment AND generates the most revenue. Surgery spends less but also earns less. The relationship between cost and revenue varies dramatically by department.

---

##  Recommendations

1. **Expand Oncology capacity** — highest revenue department
2. **Hypertension post-discharge program** — reduce readmissions by 15%
3. **Sepsis early warning system** — automated blood test alerts
4. **Pre-admission surgical assessment** — reduce 143-min wait times
5. **Stroke rehabilitation unit** — reduce 12.4-day average stay
6. **Uninsured patient financial assistance** — recover more from $2.1M gap

---

##  Limitations

- Dataset is simulated — findings are directional not from real hospital records
- No real-time data — historical patterns only
- No patient comorbidity tracking
- No staffing cost data

---

## What I Learned

This project taught me that Power BI is not just a charting tool — it is a complete analytics platform. The real work happens before the charts:

- Understanding the business domain deeply
- Designing a proper data model
- Writing DAX measures that calculate correctly in any context
- Telling a coherent story across multiple dashboard pages

> *"Data analytics is not about making charts. It is about asking the right questions and communicating what you find clearly enough that someone can act on it."*

---

## License

Open source under the [MIT License](LICENSE)

---

*Built with Power BI | Dataset: 1,500 simulated hospital admissions (2022–2024)*
