# Smoking and Health Analysis Dashboard

**Student:** Yaksh | **Tool used:** Microsoft Power BI

---

## 1. Project Overview

This dashboard was developed for **Sapphire IQ (Healthcare Analytics)** to give the management team an interactive, patient-level view of smoking habits, organ-level health conditions, and cardiovascular biomarkers across **10,000 patient records**. It enables decision-makers to monitor overall cohort KPIs, compare smoking intensity and exposure levels against clinical indicators (cholesterol and blood pressure), and explore demographic patterns across age groups, genders, and regions.

> **Scope note:** This report is designed for exploratory healthcare analytics and educational reporting. It highlights statistical patterns in the recorded cohort and does not establish clinical diagnoses or prove causation.

---

## 2. Dataset

- **Source file:** [`data/Smoking_Health_Analysis.csv`](data/Smoking_Health_Analysis.csv) (kept original and unedited)
- **Size:** `10,000` rows × `15` columns (`10,000` unique `Patient_ID` values)
- **Date range (`Diagnosis_Date`):** `2021-01-01` to `2026-09-30`
- **Columns covered:**
  - *Demographics & Time:* `Patient_ID`, `Age`, `Gender` (`Male`, `Female`, `Other`), `Region` (`North`, `West`, `South`, `East`, `Central`), `Diagnosis_Date`
  - *Smoking Metrics:* `Smoking_Status` (`Current Smoker`, `Former Smoker`, `Never Smoked`), `Cigarettes_Per_Day`, `Years_Smoking`
  - *Organ & Condition Records:* `Diagnosed_Organ` (`Lungs`, `Heart`, `Liver`, `Kidneys`, `No Recorded Organ Condition`), `Health_Condition` (15 specific conditions plus `No Diagnosed Condition`)
  - *Clinical Vitals:* `Total_Cholesterol_mg_dL`, `Systolic_BP_mmHg`, `Diastolic_BP_mmHg`, `BMI`, `Resting_Heart_Rate_bpm`
- **Brief objectives addressed on the dashboard:**
  1. Overall patient health KPIs (Total Patients, Current Smokers, Recorded Organ Patients, Recorded Health Conditions)
  2. DAX calculated columns (`Age Group`, `BP Risk Category`, `Estimated Pack Years`, `Smoking Exposure Group`, `Condition Status`, `BP Data Check`)
  3. Smoking patterns & health indicators (Avg cigarettes/day by status, organ-wise health condition distribution, smoking status share, avg cholesterol across BP risk categories)
  4. Patient demographics & health patterns (Current smokers by age group, health conditions across estimated smoking exposure levels, regional distribution)

---

## 3. Data Preparation & DAX Modeling

### Data Quality Checks Performed
- **Missing values & duplicates:** Verified `0` blank/null cells across all 15 columns and `10,000` distinct `Patient_ID`s (`0` duplicate patients).
- **Blood pressure consistency check (`BP Data Check`):** Flagged `38` rows (`0.38%`) where `Systolic_BP_mmHg < Diastolic_BP_mmHg` (`"Review"` vs `"OK"`) so anomalies are transparently audited without altering the raw CSV.
- **Date preservation:** `Diagnosis_Date` was imported directly as `type date` and never altered.

### Handling Special Categories & Smoking Exposure
- **Unrecorded organ vs. no diagnosed condition:** `"No Recorded Organ Condition"` (`2,773` patients) and `"No Diagnosed Condition"` (`4,228` patients) were **retained in the model** rather than filtered out, so total cohort denominators remain `10,000` while KPI measures explicitly exclude them when counting recorded cases. Notably, `1,237` patients with `"No Recorded Organ Condition"` still carry systemic conditions (`Hypertension`, `High Cholesterol`, `Type 2 Diabetes`).
- **Former smokers' daily intake:** All `2,722` `Former Smoker` records have `Cigarettes_Per_Day = 0` (reflecting current daily consumption rather than historical intake) alongside `Years_Smoking > 0` (mean `16.18` years). Rather than imputing zero pack-years, they are separated into `"Former - Not Estimable"` in `Smoking Exposure Group`.

### Calculated Columns Created in DAX
```dax
Age Group =
SWITCH(
    TRUE(),
    'Smoking_Health_Analysis'[Age] <= 29, "18-29",
    'Smoking_Health_Analysis'[Age] <= 44, "30-44",
    'Smoking_Health_Analysis'[Age] <= 59, "45-59",
    "60+"
)

BP Risk Category =
VAR Sys = 'Smoking_Health_Analysis'[Systolic_BP_mmHg]
VAR Dia = 'Smoking_Health_Analysis'[Diastolic_BP_mmHg]
RETURN
SWITCH(
    TRUE(),
    Sys < 120 && Dia < 80, "Lower Range",
    Sys >= 120 && Sys <= 129 && Dia < 80, "Elevated",
    "High"
)

Estimated Pack Years =
IF(
    'Smoking_Health_Analysis'[Smoking_Status] = "Current Smoker",
    DIVIDE(
        'Smoking_Health_Analysis'[Cigarettes_Per_Day] * 'Smoking_Health_Analysis'[Years_Smoking],
        20
    ),
    BLANK()
)

Smoking Exposure Group =
VAR P = 'Smoking_Health_Analysis'[Estimated Pack Years]
RETURN
SWITCH(
    TRUE(),
    'Smoking_Health_Analysis'[Smoking_Status] = "Never Smoked", "Never Smoked",
    'Smoking_Health_Analysis'[Smoking_Status] = "Former Smoker", "Former - Not Estimable",
    P < 5, "Low Exposure",
    P < 15, "Moderate Exposure",
    "High Exposure"
)

Condition Status =
IF(
    'Smoking_Health_Analysis'[Health_Condition] = "No Diagnosed Condition",
    "No Diagnosed Condition",
    "Recorded Health Condition"
)

BP Data Check =
IF(
    'Smoking_Health_Analysis'[Systolic_BP_mmHg] < 'Smoking_Health_Analysis'[Diastolic_BP_mmHg],
    "Review",
    "OK"
)
```
Hidden sort-helper columns (`Age Group Sort`, `BP Risk Sort`, `Smoking Exposure Sort`) were also added and bound via `Sort By Column` so categories display in clinical/logical order.

---

## 4. KPI Definitions (DAX Measures)

- **Total Patients** = `DISTINCTCOUNT('Smoking_Health_Analysis'[Patient_ID])` → **`10,000`**
- **Current Smokers** = `CALCULATE([Total Patients], 'Smoking_Health_Analysis'[Smoking_Status] = "Current Smoker")` → **`3,015`**
- **Current Smoker %** = `DIVIDE([Current Smokers], [Total Patients], 0)` → **`30.2%`**
- **Recorded Organ Patients** = `CALCULATE([Total Patients], 'Smoking_Health_Analysis'[Diagnosed_Organ] <> "No Recorded Organ Condition")` → **`7,227`** (`72.3%` via `Organ Condition %`)
- **Diagnosed Patients** = `CALCULATE([Total Patients], 'Smoking_Health_Analysis'[Health_Condition] <> "No Diagnosed Condition")` → **`5,772`** (`57.7%` via `Diagnosed Condition %`)
- **Avg Cigarettes Per Day** = `AVERAGE('Smoking_Health_Analysis'[Cigarettes_Per_Day])` (`17.11` among Current Smokers; `0.00` for Former/Never)
- **Avg Cholesterol** = `AVERAGE('Smoking_Health_Analysis'[Total_Cholesterol_mg_dL])` → **`196.9 mg/dL`**
- **Avg Systolic BP** = `AVERAGE('Smoking_Health_Analysis'[Systolic_BP_mmHg])` → **`123.2 mmHg`**
- **Avg Age** = `AVERAGE('Smoking_Health_Analysis'[Age])` → **`51.3 yrs`**

---

## 5. Dashboard Preview

### Page 1 — Overview & Smoking Patterns
![Overview & Smoking Patterns](screenshots/page1.png)

### Page 2 — Organs & Health Conditions
![Organs & Health Conditions](screenshots/page2.png)

### Page 3 — Demographics & Smoking Exposure
![Demographics & Smoking Exposure](screenshots/page3.png)

*(Working Power BI file: [`dashboard/Smoking_Health_Analysis_Dashboard.pbix`](dashboard/Smoking_Health_Analysis_Dashboard.pbix) | Full PDF export: [`screenshots/Smoking_Health_Analysis_Dashboard.pdf`](screenshots/Smoking_Health_Analysis_Dashboard.pdf))*

---

## 6. Key Findings

1. **Nearly one-third of the cohort are active smokers, with substantial clinical burden overall:** Out of `10,000` patients, **`3,015` (`30.2%`)** are Current Smokers (averaging **`17.11` cigarettes/day** and **`17.67` years** of smoking), `2,722` (`27.2%`) are Former Smokers, and `4,263` (`42.6%`) Never Smoked. Across all patients, **`72.3%` (`7,227`)** have a recorded organ category and **`57.7%` (`5,772`)** have a diagnosed health condition.
2. **Active smoking aligns with elevated cholesterol, blood pressure, and heart rate — while former smokers mirror non-smokers:** Current Smokers average **`202.5 mg/dL`** total cholesterol, **`126.0 mmHg`** systolic BP, and **`77.0 bpm`** resting heart rate, compared to **`194.6 mg/dL` / `121.9 mmHg` / `74.2 bpm`** for Former Smokers and **`194.4 mg/dL` / `122.0 mmHg` / `74.0 bpm`** for Never Smoked. Across pack-year tiers, average cholesterol rises steadily from `194.4 mg/dL` (Never Smoked) to `200.5` (Low), `202.2` (Moderate), and **`204.7 mg/dL`** (High Exposure, 15+ pack-years).
3. **High BP risk affects `60.5%` of patients and tracks higher cholesterol:** `6,049` patients (`60.5%`) fall into the **High** BP Risk Category (with `64.9%` of Current Smokers in High BP risk vs. `57.0%` of Former Smokers and `59.6%` of Never Smoked). Average cholesterol increases from **`195.4 mg/dL`** (`Lower Range`, `n = 2,500`) and **`195.7 mg/dL`** (`Elevated`, `n = 1,451`) to **`197.8 mg/dL`** (`High`, `n = 6,049`).
4. **Lungs and Heart account for nearly half of the entire cohort (`49.9%`):** `Lungs` is the most frequently affected organ (`2,792` patients; `1,956` diagnosed with **COPD** `717`, **Reduced Lung Function** `689`, or **Asthma** `550`), followed by `Heart` (`2,197` patients; `1,218` diagnosed with **Coronary Artery Disease** `530`, **Arrhythmia** `403`, or **Heart Failure** `285`), `Liver` (`1,231`), and `Kidneys` (`1,007`). Additionally, `1,237` patients with no recorded organ category still carry systemic diagnoses (**Hypertension** `494`, **High Cholesterol** `476`, **Type 2 Diabetes** `267`).
5. **Older adults drive total smoker volume while middle-aged adults show the highest smoking rate:** Patients aged **`60+`** represent the largest volume of current smokers (**`1,124` smokers**, `37.3%` of all current smokers), whereas the **`45–59`** group has the highest smoking prevalence (**`31.4%`**, `715 / 2,279`). Regionally, **`North` (`721`)** and **`West` (`672`)** hold the highest smoker counts, while **`Central` (`32.2%`)** has the highest smoking share.

---

## 7. Recommendations

1. **Prioritize smoking cessation and lipid/BP screening for High-Exposure and 45+ cohorts:** Target patients aged `45–59` (`31.4%` smoking rate) and `60+` (`1,124` current smokers) — especially those in the `Moderate` and `High Exposure` tiers (`avg cholesterol > 202 mg/dL`) — with combined cessation counseling and lipid/hypertension management, since Former Smokers in the cohort exhibit near-baseline cholesterol (`194.6 mg/dL`) and systolic BP (`121.9 mmHg`).
2. **Deploy integrated respiratory and cardiovascular screening protocols:** Because `COPD` (`717`), `Reduced Lung Function` (`689`), `Asthma` (`550`), and `Coronary Artery Disease` (`530`) are the top four recorded diagnoses, clinics should pair spirometry/pulmonary screening with ECG/lipid panels for current smokers and `60+` patients.
3. **Include systemic metabolic screening for patients without organ-specific complaints & focus outreach on North, West, and Central regions:** `1,237` patients with `"No Recorded Organ Condition"` still present with `Hypertension`, `High Cholesterol`, or `Type 2 Diabetes`, so routine BP and metabolic checks should not wait for organ symptoms. Regional outreach should allocate cessation capacity by volume in **North (`721`)** and **West (`672`)** and targeted prevention programs in **Central (`32.2%` smoking rate)**.

---

## 8. How to Use the Dashboard

The report is organized across **3 spacious pages** (`1600×900`), accessible via the **top page navigation bar** or bottom page tabs:

1. **1. Overview & Smoking:** Executive KPI cards (`Total Patients`, `Current Smokers`, `Recorded Organ Patients`, `Diagnosed Patients`, `Avg Cholesterol` / `Avg Systolic BP`), *Patients by Smoking Status* donut chart, *Avg Cigarettes / Day by Smoking Status* bar chart, and *Avg Cholesterol Across BP Risk Categories* column chart.
2. **2. Organs & Conditions:** *Patients by Diagnosed Organ & Condition Status* stacked bar chart, *Organ-Wise Proportional Funnel* (`Lungs` down to `Kidneys`), ranked *Recorded Health Conditions* bar chart (excluding unrecorded cases), and *Organ Clinical Summary* matrix.
3. **3. Demographics & Exposure:** *Current Smokers & Share by Age Group* combo chart, *Recorded Health Conditions Across Smoking Exposure Tiers* stacked column chart, *Cholesterol & Systolic BP by Exposure Tier* combo chart, and *Current Smokers by Region* bar chart.

- **Filter Bar (all 3 pages):** Use the four dropdown slicers (**Smoking Status**, **Age Group**, **Region**, **Gender**) to filter KPIs and visuals dynamically, or click **Reset Filters** (`ClearAllSlicers`) to clear all selections in one click.
- **Cross-Filtering:** Click any chart bar, donut slice, or treemap tile to cross-filter the rest of the current page.

---

## 9. Limitations

- **Observational / cross-sectional structure:** The dataset reflects point-in-time patient records (`2021–2026`) without longitudinal follow-up, so smoking status and exposure cannot establish causal onset of conditions (notably, overall condition diagnosis rates appear flat ~55.5%–60.4% across pack-year groups, even though biomarkers like cholesterol and systolic BP rise clearly with exposure).
- **Former smoker exposure gap:** `Cigarettes_Per_Day` is recorded as `0` for all `2,722` Former Smokers, preventing pack-year estimation for that group.
- **Minor vital-sign anomalies:** `38` records (`0.38%`) have `Systolic_BP_mmHg < Diastolic_BP_mmHg` (`BP Data Check = "Review"`), which are preserved intact for auditability rather than modified.
