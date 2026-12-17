# Car Insurance Claims Dashboard in Tableau: data visualization and storytelling

**An interactive Tableau Public dashboard on 7,647 car insurance policyholders. It explores who claims, how often and how much, by driver profile (age, gender, education, occupation, income, kids), vehicle (car type, use, age, Blue Book value) and area (urban vs rural).**

🔗 **Live dashboard:** [Insurance Claim Statistics on Tableau Public](https://public.tableau.com/app/profile/deepti.agrawal2022/viz/DVTProject_DeeptiAgrawal/InsuranceClaimStatistics)

---

## What this project does

- **Data:** `Car claims for insurance.xlsx`, 7,647 rows × 21 columns:
  - driver: `BIRTH`, `GENDER`, `MSTATUS`, `EDUCATION`, `OCCUPATION`, `INCOME`, `HOME_VAL`, `KIDSDRIV`, `HOMEKIDS`, `PARENT1`, `YOJ`, `TRAVTIME`
  - vehicle: `CAR_TYPE`, `CAR_USE` (private / commercial), `CAR_AGE`, `BLUEBOOK`
  - claims: `OLDCLAIM`, `CLM_FREQ`, `CLM_AMT`
  - area: `URBANICITY`
- **Dashboard:** claim frequency and claim amounts cut by these driver, vehicle and area attributes, with filters and tooltips to drill down.
- **Report:** `DVT Project_DeeptiAgrawal.docx` explains each view and the insights.

## Workflow

```mermaid
flowchart TB
    X["Car claims for insurance.xlsx<br/>7,647 × 21"] --> C["Clean in Tableau<br/>currency fields · age from birth date · bins"] --> V["Worksheets<br/>by driver · vehicle · area"] --> D["Dashboard + story<br/>filters · tooltips"] --> P["Tableau Public"]
```

## Prerequisites

- [Tableau Public](https://public.tableau.com/app/discover) (free desktop app) to rebuild or extend the dashboard
- Or just a browser to view the live version

## How to use it

```bash
git clone https://github.com/deept-agl/insurance-claims-data-visualization.git
```

1. **View:** open the live dashboard link above.
2. **Rebuild:** in Tableau Public Desktop, Connect > Microsoft Excel > `Car claims for insurance.xlsx`. Convert `INCOME`, `HOME_VAL`, `BLUEBOOK`, `OLDCLAIM` and `CLM_AMT` to numbers if they come in as text, and work out age from `BIRTH`.
3. **Download the original workbook:** on the Tableau Public page, use the download button to get the `.twbx`.

## Questions it helps answer

- Which car types and uses (private vs commercial) claim most often and for the most money?
- How do claim frequency and amount change with driver age, education, occupation and income?
- Do urban drivers claim more than rural ones?
- Does having young drivers in the household (`KIDSDRIV`) raise claims?

## Troubleshooting

| Problem | Fix |
|---|---|
| Amounts show as text (with `$`) | Change the field's data type to Number (decimal), or clean it in the data source. |
| Age not available | Create a calculated field from `BIRTH`, for example `DATEDIFF('year', [BIRTH], TODAY())`. |

## What you'll learn

- Preparing messy Excel data in Tableau
- Choosing chart types for categorical and numeric comparisons
- Building an interactive dashboard and a story for non-technical readers
## More from DeeptiBuilds

I build real Snowflake, data engineering and Gen AI projects every week and share the code here.

[![YouTube](https://img.shields.io/badge/YouTube-@DeeptiBuilds-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/@DeeptiBuilds)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Deepti%20Agrawal-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/deeptiagrawal29)
[![Medium](https://img.shields.io/badge/Medium-Articles-000000?style=for-the-badge&logo=medium&logoColor=white)](https://medium.com/@deepti.agl2912)

If this helped, a ⭐ on the repo helps other people find it.
