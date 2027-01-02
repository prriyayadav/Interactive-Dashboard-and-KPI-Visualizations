
# Data Sources & Attribution

## 1. Dataset Information

This project uses the **Supermarket Sales Dataset**, originally published by Aung Pyae on Kaggle.

| Attribute | Details |
|---|---|
| Dataset Name | Supermarket Sales |
| Original Author | Aung Pyae |
| Platform | Kaggle |
| Domain | Retail / Supermarket |
| Location | Myanmar |
| Time Period | January – March 2019 |
| Original Records | 1,000 transactions |
| Original Attributes | 17 columns |
| Dataset Format | CSV / Excel |

## 2. Original Dataset Source

**Kaggle Dataset:**

https://www.kaggle.com/datasets/aungpyaeap/supermarket-sales

The dataset contains historical sales transactions from three supermarket branches located in Yangon, Mandalay, and Naypyitaw, Myanmar.

## 3. Files Used in This Project

| File | Description |
|---|---|
| `data/raw/supermarkt_sales.xlsx` | Original Excel workbook used as the raw data source |
| `data/processed/clean_data.csv` | Cleaned dataset prepared for analysis |
| `documentation/data_dictionary.csv` | Documentation of the dataset columns |

## 4. Data Processing

The processed dataset contains 1,000 records and 23 columns.

Additional time-based fields include:

- Hour
- Month
- Month No
- Weekday
- Weekday No

The `Country` field is also present in the supplied processed dataset.

Refer to the data cleaning notebook for the actual transformation steps.

## 5. Attribution

Original dataset:

Aung Pyae. *Supermarket Sales Dataset*. Kaggle.

https://www.kaggle.com/datasets/aungpyaeap/supermarket-sales

This project is an independent educational data analytics project based on the referenced dataset.

## 6. Licensing & Usage

The original dataset is hosted on Kaggle.

Please refer to the original dataset page for its current licence and redistribution conditions before sharing or redistributing the raw data.

The MIT License included in this repository applies to original project code and documentation only. It does not automatically apply to the third-party dataset.

## 7. Disclaimer

This project is created for educational, analytical, and portfolio purposes.

All dataset ownership and original attribution rights remain with their respective owners.
