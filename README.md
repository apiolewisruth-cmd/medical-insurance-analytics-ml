# Medical Insurance Analytics & Machine Learning

An end-to-end data analytics and machine learning project using R to investigate medical insurance costs, identify customer risk profiles, and develop predictive models.

## Project Overview

This project explores medical insurance charges using statistical analysis, data visualisation, machine learning, clustering and text mining.

The main objective is to understand the factors associated with insurance costs, develop predictive models and identify meaningful customer segments through data-driven techniques.

The project was completed as part of the **DSC2104: Big Data Analytics (R) & Technologies** university examination.

## Project Objectives

- Clean, validate and prepare medical insurance data for analysis.
- Perform exploratory data analysis to identify patterns and relationships.
- Develop regression and classification models.
- Apply clustering techniques to identify customer risk profiles.
- Generate and analyse synthetic insurance intake notes using text mining.
- Explore ensemble modelling to compare predictive performance.

## Dataset Description

The project uses a medical insurance dataset containing **2,772 records and seven variables**:

| Variable | Description |
|---|---|
| Age | Age of the policyholder |
| Gender | Gender of the policyholder |
| BMI | Body Mass Index |
| Children | Number of children |
| Smoker | Smoking status |
| Region | Geographical region |
| Charges | Annual medical insurance charges |

**Dataset availability:** The original dataset was provided for academic use and is not included in this repository. Anyone wishing to reproduce the analysis should obtain an authorised copy and place it at:

`data/raw/medical_insurance_dataset.csv`

## Project Milestones

### Milestone 1: Data Cleaning, Validation and Exploratory Analysis
- Imported and inspected the dataset.
- Identified and handled data quality issues.
- Prepared variables for analysis.
- Explored distributions, relationships and patterns through visualisations.

### Milestone 2: Regression and Classification Modelling
- Developed predictive models for medical insurance charges.
- Applied classification techniques.
- Evaluated model performance.

### Milestone 3: Unsupervised Clustering and Risk Pool Profiling
- Applied clustering techniques to identify customer segments.
- Investigated differences between the resulting groups.
- Examined potential insurance risk profiles.

### Milestone 4: Text Generation, Cleaning and Feature Extraction
- Generated synthetic insurance intake notes.
- Applied text preprocessing and feature extraction.
- Developed text-enhanced modelling approaches.

### Milestone 5: Ensemble Modelling and Project Summary
- Explored ensemble learning.
- Compared model performance.
- Consolidated findings and project outcomes.

## Technologies and Tools

- **Programming language:** R
- **Development environment:** RStudio
- **Data manipulation:** tidyverse
- **Visualisation:** ggplot2, corrplot
- **Machine learning:** caret, glmnet, rpart, randomForest, gbm
- **Clustering:** cluster, factoextra
- **Text mining:** tm, SnowballC, wordcloud
- **Reporting:** R Markdown

## Repository Structure

```text
medical-insurance-analytics-ml/
│
├── data/
│   ├── raw/
│   └── processed/
│
├── models/
│
├── reports/
│   ├── Apio_DSC2104_Project.html
│   └── DSC2104_Report_Apio.pdf
│
├── Apio_DSC2104_Project.Rmd
├── medical-insurance-analytics-ml.Rproj
├── README.md
└── .gitignore
```

**Note:** Raw data, processed RDS files and saved model objects are excluded from version control. The R Markdown document generates these files during execution.

## Project Reports

The complete project reports are available below:

- [View HTML Project Report](reports/Apio_DSC2104_Project.html)
- [View PDF Project Report](reports/DSC2104_Report_Apio.pdf)

The R Markdown source file is also available:

- [View R Markdown Source](Apio_DSC2104_Project.Rmd)

## How to Run the Project

### 1. Clone the repository

```bash
git clone https://github.com/apiolewisruth-cmd/medical-insurance-analytics-ml.git
```

### 2. Open the project

Open `medical-insurance-analytics-ml.Rproj` in RStudio.

### 3. Obtain the dataset

Obtain an authorised copy of the original dataset and place it in:

```text
data/raw/medical_insurance_dataset.csv
```

### 4. Install the required packages

Run the following command in R:

```r
install.packages(c(
  "tidyverse",
  "corrplot",
  "caret",
  "glmnet",
  "rpart",
  "rpart.plot",
  "cluster",
  "factoextra",
  "tm",
  "SnowballC",
  "wordcloud",
  "RColorBrewer",
  "randomForest",
  "gbm"
))
```

### 5. Run the analysis

Open `Apio_DSC2104_Project.Rmd` in RStudio and use **Knit** to generate the HTML report.

## Reproducibility

A random seed (`set.seed(123)`) is used to support reproducibility.

The project uses relative file paths and saves intermediate datasets and trained models in organised directories.

Reproducing the analysis requires the original dataset and the required R packages.

## Author

**Apio Lewis Ruth**

University Data Science Student

GitHub: [apiolewisruth-cmd](https://github.com/apiolewisruth-cmd)

---

*This project demonstrates practical applications of data cleaning, exploratory analysis, predictive modelling, unsupervised learning and text mining using R.*
