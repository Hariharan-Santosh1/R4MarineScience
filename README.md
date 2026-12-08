# **R for Marine Science**

**Techniques in Marine Science 1 (MB5370)** · James Cook University

Code, data and outputs from my R workshops: turning messy ecological records into clean tables, clear figures and a written analysis.

---

## **Contents**

1. [About this repository](#about-this-repository)
2. [Repository structure](#repository-structure)
3. [Portfolio and project links](#portfolio-and-project-links)
4. [The Keystone Species exercise](#the-keystone-species-exercise)
5. [Repository structure](#repository-structure)
6. [Figures](#figures)
7. [Output tables](#output-tables)
8. [Get in touch](#get-in-touch)

---

## **About this repository**

This repository collects my work for **Techniques in Marine Science 1 (MB5370)** at James Cook University, as part of my Master of Marine Biology. The unit teaches **data wrangling and visualisation in R** using the tidyverse, with ecological and marine datasets.

Real ecological data are rarely ready to analyse. Survey and catch records arrive as several files with mismatched names, inconsistent dates, sensor error codes and no record of the species that were not caught. Every step that fixes this is written as code, so the raw data are never edited by hand and the whole analysis can be rerun and checked.

---

## **Repository structure**

```text
R4MarineScience/
├── code/
│   ├── Keystone_Species_Exercise.Rmd     # Main analysis (R Markdown)
│   ├── Keystone_Species_Exercise.html    # Rendered report
│   ├── W2_FinalEx.qmd                    # Workshop 2 final exercise (Quarto)
│   ├── diw_sensor.R                      # Sensor data script
│   └── workhop1_4.qmd                    # Workshop 1 to 4 notes and exercises (Quarto)
├── data/                                 # Input datasets used in the workshops
│   ├── workshop1/
│   │   ├── acoustic_telemetry_stream.txt
│   │   ├── fish_catch_data.xlsx
│   │   ├── mangrove_survey_raw.csv
│   │   └── reef_cover_log.csv
│   └── workshop2/
│       ├── estuary_catch_log.xlsx
│       ├── estuary_metadata.csv
│       ├── estuary_sonde_data.csv
│       └── species_dictionary.csv
├── Output/
│   ├── Figures/
│   │   ├── abundance_vs_salinity.png
│   │   ├── assemblage_composition.png
│   │   ├── mean_catch_by_zone.png
│   │   └── water_quality_by_zone.png
│   └── Tables/
│       ├── master_dataset.csv
│       └── summary_table.csv
├── .gitignore
└── README.md
```

| **Path** | **What it is** |
|---|---|
| [`code/`](code/) | R Markdown, Quarto and R scripts for the workshops |
| [`data/`](data/) | Raw input datasets (never edited by hand) |
| [`data/workshop1/`](data/workshop1/) | Workshop 1 datasets: acoustic telemetry, fish catch, mangrove survey and reef cover |
| [`data/workshop2/`](data/workshop2/) | Workshop 2 datasets: estuary catch, metadata, sonde readings and a species dictionary |
| [`Output/Figures/`](Output/Figures/) | Figures produced by the analysis |
| [`Output/Tables/`](Output/Tables/) | Cleaned and summarised tables saved as CSV |
---

## **Portfolio and project links**

<!-- Update any link below if a page address changes. -->

| **Where** | **Link** |
|---|---|
| 📘 **Keystone Species page (ePortfolio)** | [sites.google.com/view/hariharansantosh/data-wrangling-in-r/keystone-species](https://sites.google.com/view/hariharansantosh/data-wrangling-in-r/keystone-species) |
| 🧹 **Data Wrangling in R (module page)** | [sites.google.com/view/hariharansantosh/data-wrangling-in-r](https://sites.google.com/view/hariharansantosh/data-wrangling-in-r) |
| 🏠 **ePortfolio home** | [sites.google.com/view/hariharansantosh/home](https://sites.google.com/view/hariharansantosh/home) |
| 📄 **Rendered code report** | [Keystone_Species_Exercise.html](https://hariharan-santosh1.github.io/R4MarineScience/code/Keystone_Species_Exercise.html) |
| 💻 **Source code** | [`code/Keystone_Species_Exercise.Rmd`](code/Keystone_Species_Exercise.Rmd) |

The ePortfolio page holds the written interpretation (findings, insight, limitations and takeaway). This repository holds the code, data and outputs behind it, so every figure and number can be traced back to the script that made it.

---

## **The Keystone Species exercise**

### **Question**

Does salinity structure an estuarine fish community, and which species is the strongest keystone candidate?

### **Data**

Estuary catch, site, species and sonde (water quality sensor) data, covering four fish taxa across four estuary zones (upstream, middle, downstream and marine).

| **Taxon** | **Common context** |
|---|---|
| *Lates calcarifer* | Barramundi |
| *Platycephalus* spp. | Flathead |
| *Acanthopagrus* spp. | Bream |
| *Lates argentimaculatus* | Fish caught in all zones |

### **Workflow**

1. Import the catch, site, species and sonde files.
2. Tidy site and species names so the tables match.
3. Parse dates into a consistent format.
4. Turn sensor error codes (-999) into missing values.
5. Join everything into one master table, adding zero counts for species that were absent.
6. Reshape the table into tidy form and summarise catch and salinity by species and estuary zone.
7. Plot the results in `ggplot2`.

### **Key findings**

| **Finding** | **Result** |
|---|---|
| **Main environmental gradient** | Salinity rose in distinct steps from about 5 PSU upstream to about 34 PSU in the marine zone. Temperature and turbidity barely differed between zones. |
| ***L. calcarifer*** | 4.80 ± 0.31 fish per sampling event upstream, against 1.57 ± 0.25 in the marine zone. |
| ***Platycephalus* spp.** | 5.67 ± 0.24 fish per sampling event in the marine zone, about 2.5 to 3 times higher than in other zones. |
| ***Acanthopagrus* spp. and *L. argentimaculatus*** | No clear trend with salinity. |
| **Keystone candidate** | *L. calcarifer*, because its catch changed most and barramundi recruitment is linked to freshwater flow. Confirming a keystone role needs formal tests and food web data. |

### **Limitations**

- The sonde data gave only four distinct salinity values, so salinity and zone cannot be separated.
- Each species-zone combination had 30 sampling events, and no formal statistical tests were run.
- Some upstream salinity readings were below zero, which points to sensor errors beyond the removed -999 codes.

The full discussion is on the [ePortfolio page](https://sites.google.com/view/hariharansantosh/data-wrangling-in-r/keystone-species).

---

## **Figures**

### **Figure 1: Catch against salinity**

<img src="Output/Figures/abundance_vs_salinity.png" width="700" alt="Catch against salinity for each fish taxon">

### **Figure 2: Composition of the catch by zone**

<img src="Output/Figures/assemblage_composition.png" width="700" alt="Composition of the catch in each estuary zone">

### **Figure 3: Mean catch per sampling event by zone**

<img src="Output/Figures/mean_catch_by_zone.png" width="700" alt="Mean catch per sampling event in each zone">

### **Figure 4: Water quality by zone**

<img src="Output/Figures/water_quality_by_zone.png" width="700" alt="Salinity, temperature and turbidity in each zone">

---

## **Output tables**

| **File** | **Contents** |
|---|---|
| [`master_dataset.csv`](Output/Tables/master_dataset.csv) | The single cleaned table built by joining catch, site, species and sonde data |
| [`summary_table.csv`](Output/Tables/summary_table.csv) | Mean catch and water quality summarised by species and estuary zone |

---

## **Get in touch**

| **Platform** | **Link** |
|---|---|
| **LinkedIn** | [Hariharan Santosh](https://www.linkedin.com/in/hariharan-santosh-0b350328a/) |
| **Email** | [hariharansantosh2025@gmail.com](mailto:hariharansantosh2025@gmail.com) |
| **GitHub** | [Hariharan-Santosh1](https://github.com/Hariharan-Santosh1) |

**Hari Haran** · Master of Marine Biology, James Cook University
