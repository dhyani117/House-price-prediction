
# 🏡 House Price Prediction (King County)

A compact, notebook-driven project that explores King County house sales and builds regression models to predict sale prices.

---

## Project Files

```
housesales.ipynb    # Main Jupyter notebook with EDA and models
kc_house_data.csv    # King County house sales dataset (CSV)
README.md            # This file
```

---

## Dataset

The dataset (`kc_house_data.csv`) contains house sale records with features such as bedrooms, bathrooms, square footage, year built, zipcode, latitude/longitude and sale price. This is the King County (Seattle area) house sales dataset.

Source: King County public dataset (local CSV in repo).

---

## Quickstart — Run the notebook

1. Install required packages (if you don't have them already):

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

2. Start Jupyter and open the notebook:

```bash
jupyter notebook housesales.ipynb
```

3. Run cells to reproduce data exploration, model training, and evaluation.

---

## What this notebook shows

- Data loading and cleaning
- Exploratory Data Analysis (visualizations)
- Feature selection and simple feature engineering
- Baseline models (e.g., linear regression)
- More powerful models (e.g., gradient boosting) and evaluation using R2 and MAE

---

## Reproducing results

- Ensure `kc_house_data.csv` is in the same folder as `housesales.ipynb`.
- If you prefer a virtual environment, create one and install the packages above.

---

## Contributing

Improvements welcome: add preprocessing steps, hyperparameter tuning, or Docker/requirements files.

---

## Contact

Open an issue or pull request on the repository, or add your contact details here.


