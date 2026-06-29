# Urban Governance Analytics (Shanghai 12345 Citizen Hotline)

An end-to-end **KNIME Analytics Platform** workflow that turns ~20,000 raw citizen-service work orders into a layered set of descriptive, geospatial, and machine-learning analyses of urban governance.

Built as a low-code data pipeline, the project demonstrates the full arc of an analytics task: data cleaning and feature engineering, multi-dimensional visualization, and unsupervised clustering to derive a governance typology of Shanghai's 16 districts.

---

## What this project does

Starting from a single CSV of 12345 hotline work orders, one shared data-preparation backbone fans out into eight parallel analytical branches:

| Branch | Technique | Output |
| --- | --- | --- |
| Complaint mix | Aggregation | Share of work orders by category |
| Monthly trend | Time-series pivot | Volume over 24 months |
| **Category × month** | Pivot + heatmap | **Seasonality of complaints** |
| District volume | Aggregation | Work orders per district |
| Response vs. satisfaction | Scatter | Correlation analysis |
| Geographic spread | Lat/long mapping | Spatial distribution of cases |
| On-time rate | Rule-based flag + aggregation | Resolution performance |
| **Governance typology** | **k-means clustering** | **District segmentation** |

## Selected findings

- **Strong seasonality.** Noise complaints roughly double in June–August versus the rest of the year — a clear summer signal visible in the category × month heatmap.
- **Service quality drives satisfaction.** On-time resolutions average **3.9 / 5** satisfaction versus **3.3 / 5** for late ones; satisfaction declines as response time grows.
- **Center–periphery gap.** Central districts resolve cases faster (≈23h) than outer districts (≈29h) on average.
- **Three governance profiles.** Normalized k-means clustering segments the 16 districts into interpretable types — broadly a *low-volume / high-satisfaction* group, a *high-pressure / slower-resolution* group, and a *stable middle* group.
<img width="2002" height="722" alt="Heatmap" src="https://github.com/user-attachments/assets/429af1a7-4eca-49f2-a66b-cadde9dae6bf" />
<img width="2002" height="722" alt="Scatter Plot" src="https://github.com/user-attachments/assets/4474fabf-0252-4285-9112-1be5bb96da59" />
<img width="2002" height="722" alt="Pie Chart" src="https://github.com/user-attachments/assets/a7eaf872-55d3-45b6-a451-a9d2705c678d" />
<img width="2002" height="722" alt="Line Plot" src="https://github.com/user-attachments/assets/7e02d940-3804-4558-a3ba-6e0b58fc4977" />

## Skills demonstrated

- **Data engineering:** type parsing (string → datetime), date-part extraction, rule-based feature creation, type casting
- **Aggregation & reshaping:** GroupBy, pivot tables, multi-metric summaries
- **Visualization:** bar / pie / line charts, heatmaps, scatter plots, geospatial point maps
- **Machine learning:** feature normalization (z-score), k-means clustering, cluster interpretation
- **Reproducibility:** workflow-relative data paths so the pipeline runs without manual reconfiguration

## How to run

1. Install [KNIME Analytics Platform](https://www.knime.com/downloads) (5.x or later).
2. In KNIME, go to **File → Import KNIME Workflow** (or drag the folder into the Local space).
3. Open the workflow and click **Execute all** (Shift + F7).

The CSV is bundled inside the workflow and read via a relative path (`knime://knime.workflow/data/…`), so no path editing is required after import.

## About the data

The dataset is a synthetic table modeled on the structure of Shanghai's 12345 citizen-service hotline — 18 fields spanning district, complaint category, channel, demographics, response/handling time, satisfaction, and geo-coordinates — designed to support the full range of analyses above.

## Tools

`KNIME Analytics Platform` · low-code data pipelines · descriptive analytics · geospatial analysis · unsupervised learning
