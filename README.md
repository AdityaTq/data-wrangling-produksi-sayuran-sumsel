# Data Wrangling and Visualization of Vegetable Production in South Sumatra (2023)

## Overview

This project focuses on the application of data wrangling techniques to vegetable production data in South Sumatra, Indonesia, for the year 2023.

The analysis was conducted using R to transform raw statistical data into a structured and analysis-ready dataset. The workflow includes data cleaning, transformation, feature engineering, aggregation, and visualization to explore vegetable production patterns across regencies/cities and commodity types.

This project was developed as part of the **Statistical Computing** course at the Department of Data Science, Institut Teknologi Sumatera (ITERA).

## Objectives

- Identify and handle inconsistencies in raw statistical data.
- Clean and standardize dataset structures and data types.
- Transform raw data into an analysis-ready format.
- Generate derived variables to support further analysis.
- Aggregate production data by region and vegetable commodity.
- Visualize production patterns to support data interpretation.

## Dataset

The dataset contains vegetable production statistics by regency/city and commodity type in South Sumatra for 2023.

| Attribute | Description |
|---|---|
| Region | Regency/city in South Sumatra |
| Commodity | Type of vegetable |
| Production | Production volume |
| Period | 2023 |

**Data Source:** Statistics Indonesia (BPS), South Sumatra Province.

[Access the Original Dataset – BPS South Sumatra](https://sumsel.bps.go.id/id/statistics-table/3/ZUhFd1JtZzJWVVpqWTJsV05XTllhVmhRSzFoNFFUMDkjMw%3D%3D/produksi-tanaman-sayuran-menurut-kabupaten-kota-dan-jenis-tanaman-di-provinsi-sumatera-selatan--2023.html?year=2023)

## Methodology

The project follows a structured data processing workflow:

1. **Data Loading** — Importing raw statistical data into R.
2. **Data Cleaning** — Removing irrelevant records and handling missing or inconsistent values.
3. **Data Transformation** — Standardizing column names, data types, and data formats.
4. **Feature Engineering** — Creating derived variables to support the analysis.
5. **Data Aggregation** — Summarizing production data across regions and commodities.
6. **Data Visualization** — Presenting the processed data through graphical representations.

## Technology Stack

| Technology | Purpose |
|---|---|
| R | Data processing and statistical computing |
| RStudio | Development environment |
| R Markdown | Reproducible analysis and reporting |
| Tidyverse | Data manipulation workflow |
| dplyr | Data transformation and aggregation |
| tidyr | Data reshaping |
| ggplot2 | Data visualization |
| readr | Data importing |

## Repository Structure

```text
data-wrangling-produksi-sayuran-sumsel/
├── dataset/          # Raw and supporting datasets
├── src/              # R Markdown source code
├── report/           # Project report
├── poster/           # Project poster
├── presentation/     # Presentation slides
├── references/       # Research references
└── README.md         # Project documentation
```

## Results

The project produces a cleaned and transformed dataset along with visualizations of vegetable production across regencies/cities and commodity types in South Sumatra.

The analysis provides a structured overview of regional and commodity-level production patterns based on the available 2023 statistical data.

For further details, refer to the project report and presentation included in this repository.

## Project Presentation Video

Watch the project presentation through the following link:

[View Project Presentation Video – Google Drive](https://drive.google.com/file/d/1uHFTkzk-G0CO8kfYX9glE86RvFgbFKvt/view?usp=sharing)

## How to Run

1. Clone this repository:

   ```bash
   git clone https://github.com/AdityaTq/data-wrangling-produksi-sayuran-sumsel.git
   ```

2. Open the R Markdown file in the `src/` directory using RStudio.
3. Ensure the dataset is available in the `dataset/` directory.
4. Check the dataset path in the source code.
5. Install the required R packages if they are not already available.
6. Run the R Markdown file using **Knit** to generate the HTML report.

## Project Team

- Aditya Taufiqurrohman
- Nurul Izzah Istiqomah
- Fathya Intami Gusda
- Cindy Laura Manik

## Academic Information

**Course:** Statistical Computing  
**Program:** Data Science  
**Institution:** Institut Teknologi Sumatera (ITERA)  
**Project:** Group Assignment  
**Year:** 2025
