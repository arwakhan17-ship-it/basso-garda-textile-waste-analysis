# Separate Textile Waste Collection in Basso Garda (2020–2025)

End-to-end data analysis project in **Microsoft Excel & Power Query** examining 6 years of official **ISPRA municipal waste open data (2020–2025)** across ~1,500 Lombardy municipalities (`8,963` validated records), with a deep-dive comparison of 6 neighboring municipalities in southern Lake Garda (**Basso Garda**).

## Project Scope & Territorial Segmentation
* **Lakefront / Tourist Cluster (`Riviera (Turistico)`):** Desenzano del Garda, Sirmione, Padenghe sul Garda
* **Inland / Mixed Cluster (`Entroterra (Misto)`):** Lonato del Garda, Calcinato, Bedizzole
* **External Benchmarks:** Province of Brescia (`Benchmark Brescia`) and Lombardy Region (`Benchmark Lombardia`)

## Key Findings (2020–2025)
* **+21.3% Total Volume Growth (`1,716.62 t` cumulative):** Annual separate textile collection rose from `275.45 t` in 2020 to `337.70 t` in 2025, averaging `3.38 kg/resident/year` (`3.96 kg/resident` in 2025).
* **Inland Municipalities Outperform Benchmarks:** The inland cluster (`3.64 kg/resident/year` average; `4.61 kg` in 2025) consistently outperformed both the Province of Brescia (`3.58 kg`) and Lombardy (`2.78 kg`) averages, led by Bedizzole (`4.47 kg`) and a sharp 2025 surge in Calcinato (`6.13 kg/resident`, `+141.1%` YoY).
* **Tourist Denominator Effect (`0.56%` vs. `0.78%` RD Share):** While Desenzano del Garda led raw tonnage (`533.73 t`), textiles represented a `40%` higher share of total sorted waste in inland towns (`0.78%`) than in lakefront towns (`0.56%`), where summer tourism increases organic and packaging waste without proportionally increasing household clothing drop-offs.
* **Targeted Growth Opportunity:** Padenghe sul Garda (`1.91 kg/resident`; `0.35%` RD share) stands out as the primary candidate for additional drop-off points and resident awareness campaigns.

## Technical Workflow & Workbook Structure
1. **`Clean_data` (Power Query ETL):** Automated multi-file folder ingestion (`Anno_2020`–`Anno_2025`), dynamic year extraction from filenames, entity resolution (`LONATO` vs. `LONATO DEL GARDA`), null/format error handling (`63` incomplete Lombardy benchmark rows removed), and custom territorial/regulatory columns (`Area_Group`, `Total RU (t)`, `Periodo`).
2. **`Pivot_work` (7 Analytical Views):**
   * **Analysis 1:** Annual textile collection volumes (`t`) by municipality
   * **Analysis 2:** Weighted share of sorted waste (`% RD`) and total urban waste (`% RU`)
   * **Analysis 3:** Per-resident normalized collection (`kg/resident/year`)
   * **Analysis 4:** Benchmarking against Province of Brescia & Lombardy
   * **Analysis 5:** Regulatory impact of Italy's 2022 mandate (`2020–2021` Pre-Obligation vs. `2022–2025` Post-Obligation)
   * **Analysis 6:** Data completeness (`36/36` valid records) & year-over-year anomaly check (`% discordanza da`)
   * **Analysis 7:** Cluster comparison (`Riviera` vs. `Entroterra`) testing summer tourism seasonality
3. **`Dashboard`:** Executive view featuring dynamic KPI cards (`GETPIVOTDATA`), a 2×2 chart grid, and an interactive `Comune` Slicer (`Filtro dati`).

## Files Included
* `Rifiuti_Tessili_Basso_Garda_2020_2025.xlsx` — Complete Excel workbook with Power Query pipeline, 7 PivotTable analyses, and interactive Dashboard
* `Report_Analisi_Tessili_Basso_Garda.docx` / `.pdf` — Full written report in Italian including methodology and data caveats
