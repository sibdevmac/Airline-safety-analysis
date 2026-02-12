# ✈️ Airline Safety Risk Analysis (1985–2014)

## 📌 Project Overview
Recent air accidents highlight the importance of identifying **riskier airlines**, understanding **safety trends over time**, and embedding **evidence-based aviation policies** to reduce incidents and fatalities.

This project performs a **data-driven airline safety analysis using Python**.  
Statistical analysis, clustering, and geographic visualization techniques are applied to evaluate airline performance and operational risk.

Tools & libraries used:
- Python
- Pandas
- NumPy
- Matplotlib / Seaborn
- Scikit-learn (KMeans clustering)
- Plotly (interactive maps & globe visualizations)

Dataset source:
https://github.com/fivethirtyeight/data/blob/master/airline-safety/airline-safety.csv

The analysis is restricted to airline safety data up to **2014**.

---

## 🎯 Main Research Question
**How has airline safety performance changed over time relative to operational exposure, and how does risk vary geographically across airlines?**

---

## 🔍 Sub-Research Questions

- **RQ1:** Did incidents decrease from 1985–1999 → 2000–2014?
- **RQ2:** Which airlines appear unsafe as per the latest incident rates?
- **RQ3:** Do airplane sizes affect the incidence of accidents?
- **RQ4:** Are fewer incidents but more severe crashes happening?
- **RQ5:** What are the common risk clusters of these airlines?
- **RQ6:** Which geographic areas show higher risk density?

---

## 🧪 Methodology

### Data Processing
- Clean airline safety dataset
- Normalize incidents by exposure (seat-km)
- Compute incident rates
- Compute severity (fatalities per accident)

### Analysis Techniques
- Incident rate comparison (old vs new period)
- Correlation between exposure and risk
- Severity analysis
- Risk score computation
- KMeans clustering (risk segmentation)
- Geographic mapping with Plotly (2D & 3D globe)

---

## 📊 Key Findings

###  RQ1 – Incident Trends
The **Incident Rate Comparison Across Airlines** plot shows:
- Airlines below the diagonal line → improved safety
- Airlines above the line → worsening safety

<img width="523" height="545" alt="image" src="https://github.com/user-attachments/assets/0eab656a-5fe9-4978-85a1-8bf9e7529b7a" />

Most airlines show **reduced incident rates post-2000**, indicating overall industry improvement.

---

###  RQ2 – Riskier Airlines
Airlines with higher recent incident rates include:
- Pakistan International
- Saudi Arabian
- Sri Lankan
- Others with elevated risk metrics

These carriers require closer monitoring and safety improvements.

---

###  RQ3 – Effect of Airline Size
A negative relationship was observed:

```
avail_seat_km_per_week ↑  →  incident_rate ↓
```

Larger airlines tend to:
- have better safety systems
- maintain newer fleets
- implement stricter regulations

<img width="567" height="448" alt="image" src="https://github.com/user-attachments/assets/be0b446e-5e40-4a6a-94e0-84d3e94281b4" />

Hence, **bigger carriers generally show lower risk**.

---

###  RQ4 – Crash Severity
Severity decreased over time:

- Old period: ~50 fatalities per accident
- New period: ~35 fatalities per accident

≈ **30% reduction in severity**

This indicates improved:
- aircraft design
- emergency response
- survivability

---

### RQ5 – Risk Clusters (KMeans)

<img width="668" height="545" alt="image" src="https://github.com/user-attachments/assets/c1e8ec6a-ff50-416d-8424-c0cebc1d3dd9" />

Three natural airline groups emerged:

| Cluster | Exposure | Risk | Interpretation |
|--------|----------|-------|----------------|
| 0 (Purple) | High | Very Low | Safe carriers |
| 1 (Green) | Medium | Medium | Moderate risk |
| 2 (Yellow) | Low | High | High risk |

Examples:

**Cluster 2 (High Risk)**
- Gulf Air
- Pakistan International
- Kenya Airways

**Cluster 1 (Moderate Risk)**
- Air India
- China Airlines

**Cluster 0 (Low Risk / Safe)**
- American Airlines
- British Airways

---

###  RQ6 – Geographic Risk Density
Airlines with higher spatial risk concentration include:

- Kenya Airways
- Malaysia Airlines
- Gulf Air
- China Airlines
- Ethiopian Airlines
- Air India
- SAS
- Pakistan International
- TAM
- Air France

Interactive geographic and 3D globe maps highlight these hotspots.

---

## 📌 Conclusion
This study shows that airline safety improvements are measurable when analyzing **incident frequency, severity, and exposure together**.  

While the overall industry has become safer, **a small number of airlines contribute disproportionately to risk**, suggesting that **targeted regulation and monitoring** is more effective than broad policies.

---

## Author
Sibankar Saha
