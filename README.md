# Project 1: Lung Cancer Risk Factors Analysis

## Introduction

This project analyzes a dataset containing medical and lifestyle information to identify key risk factors associated with lung cancer. The primary goal is to uncover patterns related to demographics and specific lifestyle and environmental factors to better understand who is most vulnerable and what behaviors or exposures are most strongly linked to the disease.

## Questions to Answer

1.  **Does lung cancer prevalence increase with age?**
2.  **Are there differences in lung cancer rates between genders?**
3.  **How do factors like family history, secondhand smoke exposure, and smoking history correlate with lung cancer?**

## Dataset

The dataset, `lung_cancer_dataset.csv`, was obtained from Kaggle and contains 50,000 records with the following features:

-   `patient_id`: Unique patient identifier.
-   `age`: Age of the individual.
-   `gender`: Male or Female.
-   `pack_years`: A measure of smoking intensity (packs per day x years smoked).
-   `radon_exposure`: Binary indicator (Yes/No).
-   `asbestos_exposure`: Binary indicator (Yes/No).
-   `secondhand_smoke_exposure`: Binary indicator (Yes/No).
-   `copd_diagnosis`: Chronic obstructive pulmonary disease diagnosis (Yes/No).
-   `alcohol_consumption`: Categorical (None, Moderate, High).
-   `family_history`: Family history of lung cancer (Yes/No).
-   `lung_cancer`: Target variable indicating a lung cancer diagnosis (Yes/No).

## Preprocessing

The initial dataset required several preprocessing steps to prepare it for analysis and visualization:

-   **Binary Encoding**: Categorical "Yes/No" columns (`radon_exposure`, `asbestos_exposure`, `secondhand_smoke_exposure`, `copd_diagnosis`, `family_history`, and `lung_cancer`) were converted to numerical values (1 for 'Yes', 0 for 'No').
-   **Alcohol Consumption Mapping**: The `alcohol_consumption` column was mapped to numerical categories (0 for 'None', 1 for 'Moderate', and 2 for 'High'). Missing values were imputed with `0`, representing no alcohol consumption.
-   **Age Grouping**: The continuous `age` variable was binned into groups (e.g., 18-29, 30-39) to facilitate analysis of prevalence across different life stages.

## Analysis and Findings

The analysis focused on answering the key questions outlined above using data visualization and statistical metrics.

1.  **Age and Lung Cancer**: The analysis showed a clear trend: lung cancer prevalence is higher in older age groups. The rate begins to increase significantly after age 40 and peaks in the 70–79 age group.

2.  **Gender and Lung Cancer**: A comparison of lung cancer rates between genders revealed that **females have a higher prevalence of lung cancer** than males in this dataset.

3.  **Correlation of Risk Factors**:
    -   **Smoking History (`pack_years`)**: There is a strong correlation between **higher pack years and a lung cancer diagnosis**. Individuals with lung cancer have a significantly higher median number of pack years compared to those without the disease.
    -   **Family History**: The analysis found a clear relationship between having a family history of lung cancer and being diagnosed with the disease.
    -   **Secondhand Smoke Exposure**: Individuals exposed to secondhand smoke show a higher rate of lung cancer compared to those without exposure, highlighting the risk of passive smoking.

This project provides a foundational understanding of the demographic and lifestyle factors contributing to lung cancer risk based on the provided dataset. The findings underscore the importance of age, gender, and lifestyle choices as significant indicators of risk.
