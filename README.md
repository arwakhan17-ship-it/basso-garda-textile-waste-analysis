# Raccolta Differenziata dei Tessili nel Basso Garda (2020–2025)

Progetto completo di data analysis in **Microsoft Excel e Power Query** basato su 6 anni di dati aperti ufficiali **ISPRA sui rifiuti urbani (2020–2025)** per tutti i comuni della Lombardia (`8.963` record validati), con un approfondimento comparativo su 6 comuni del **Basso Garda**.

## Perimetro del progetto e segmentazione territoriale
* **Riviera (Turistico):** Desenzano del Garda, Sirmione, Padenghe sul Garda
* **Entroterra (Misto):** Lonato del Garda, Calcinato, Bedizzole
* **Benchmark esterni:** Provincia di Brescia (`Benchmark Brescia`) e Regione Lombardia (`Benchmark Lombardia`)

## Principali evidenze emerse (2020–2025)
* **Crescita dei volumi del +21,3% (`1.716,62 t` complessive):** La raccolta differenziata dei tessili nei 6 comuni è passata da `275,45 t` nel 2020 a `337,70 t` nel 2025, con una media d'area di `3,38 kg/abitante/anno` (`3,96 kg/ab` nel 2025).
* **Primato dell'entroterra rispetto ai benchmark provinciali e regionali:** Il cluster dell'entroterra (`3,64 kg/ab` medi; `4,61 kg/ab` nel 2025) supera sia la media della **Provincia di Brescia** (`3,58 kg/ab`) sia quella della **Regione Lombardia** (`2,78 kg/ab`), trainato dalla continuità di Bedizzole (`4,47 kg/ab`) e dal forte balzo di Calcinato nel 2025 (`6,13 kg/ab`, `+141,1%` su base annua).
* **Effetto denominatore nei comuni turistici (`0,56%` vs `0,78%` sulla RD):** Pur guidando i volumi assoluti (Desenzano del Garda con `533,73 t`), i comuni rivieraschi registrano un'incidenza dei tessili sulla raccolta differenziata inferiore rispetto all'entroterra (`0,56%` contro `0,78%`), poiché i flussi turistici estivi incrementano soprattutto organico e imballaggi senza generare un analogo conferimento di abiti usati.
* **Priorità operative:** Padenghe sul Garda (`1,91 kg/ab/anno`; `0,35%` sulla RD) rappresenta il principale margine di miglioramento attraverso il potenziamento dei punti di conferimento e campagne mirate ai residenti.

## Flusso tecnico e struttura del file Excel
1. **`Clean_data` (ETL in Power Query):** Importazione automatizzata da cartella (`Anno_2020`–`Anno_2025`), estrazione dinamica dell'anno dal nome file, normalizzazione della denominazione comunale (`LONATO`), gestione dei valori nulli ed errori di formato (`63` righe incomplete del benchmark Lombardia rimosse) e creazione di segmentazioni territoriali e normative (`Area_Group`, `Total RU (t)`, `Periodo`).
2. **`Pivot_work` (7 Analisi Strutturate):**
   * **Analisi 1:** Andamento dei volumi annui di raccolta tessili (`t`) per comune
   * **Analisi 2:** Quota percentuale ponderata sulla raccolta differenziata (`% RD`) e sui rifiuti urbani totali (`% RU`)
   * **Analisi 3:** Raccolta normalizzata rispetto alla popolazione residente (`kg/abitante/anno`)
   * **Analisi 4:** Confronto con i benchmark Provincia di Brescia e Regione Lombardia
   * **Analisi 5:** Impatto dell'obbligo normativo 2022 (`2020–2021` Pre-obbligo vs `2022–2025` Post-obbligo)
   * **Analisi 6:** Verifica della completezza delle serie (`36/36` record validi) e analisi delle discontinuità interannuali (`% discordanza da`)
   * **Analisi 7:** Confronto tra cluster (`Riviera` vs `Entroterra`) per valutare l'effetto della stagionalità turistica
3. **`Dashboard`:** Vista esecutiva con KPI dinamici (`INFO.DATI.TAB.PIVOT`), griglia 2×2 dei grafici principali e filtro interattivo per comune (`Filtro dati`).

## File inclusi nel repository
* File Excel completo con pipeline Power Query, 7 analisi con Tabelle Pivot e Dashboard interattiva
* Report completo in italiano con metodologia, risultati e limiti dei dati (*data caveats*)
