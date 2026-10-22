# Kyoto Cherry Blossom Prediction

## Problem and motivation

The goal of this project is to predict the day of the year when cherry
trees reach peak blossom in Kyoto, Japan. This could help someone decide
when to visit Kyoto if they can only travel for one day.

The target variable is `blossom_day`, the day of the year of peak cherry
blossom. The twenty-year average was not used as the target because it is
calculated from neighboring years and could cause data leakage.

## System design overview

The datasets were loaded, cleaned, and joined using the calendar year as
the common key. NOAA metadata rows beginning with `#` were ignored, and
missing-value codes such as `-999.9` and `NA` were converted to missing
values.

The resulting database is saved as:

- `combined_cherry_blossom_database.csv`
- `cherry_blossom_model_data.csv`

The first file preserves all blossom-observation years. The second file
contains only rows with a known blossom date and is used for modeling.

## Features and their relationships to blossom date

| Feature | Description | Expected relationship |
|---|---|---|
| `kyoto_march_temp` | Kyoto March mean temperature, using the reconstruction or observed temperature | Warmer spring temperatures generally cause earlier blossoming, so blossom DOY should decrease |
| `temprec` | Reconstructed Kyoto March temperature | Historical temperature estimate; useful for historical analysis but may not be independent of flowering observations |
| `tempobs` | Instrumentally observed Kyoto March temperature | More directly measured modern temperature |
| `ensoi` | Annual El Niño/Southern Oscillation index | Represents tropical Pacific climate variability that may influence Japan's temperature |
| `ensovar` | Smoothed ENSO variance | Represents changes in ENSO variability and amplitude |
| `CGR` | Reconstructed annual atmospheric CO₂ growth rate | Represents year-to-year changes in the global carbon cycle |
| `CGR_L`, `CGR_U` | Lower and upper 95% confidence bounds for CO₂ growth rate | Describe uncertainty in the CO₂ reconstruction |
| `dTSI` | Change in total solar irradiance, if available | Represents changes in incoming solar energy |
| `dTSI_sigma` | Uncertainty associated with total solar irradiance | Measures uncertainty in the solar reconstruction |
| `Year` | Calendar year used to join the datasets | Captures long-term historical and climate trends |

The TSI dataset is optional because it was not included in the current
project files. Its `YearBP` values must be converted using:

`Year = 1950 - YearBP`

## Features and modeling decisions

The following table documents every field in the combined database and
whether it is used as a machine-learning feature.

| Feature | Description | Kept for modeling? | Reason |
|---|---|---:|---|
| `Year` | Calendar year used to join the datasets | Yes, with caution | Captures long-term trends, but may cause the model to learn historical time rather than climate relationships |
| `blossom_day` | Observed day of peak cherry blossom | No; target variable | This is the value the model is designed to predict |
| `blossom_day_20yr` | Twenty-year average blossom date | No | It is calculated from neighboring years and could cause data leakage |
| `kyoto_march_temp` | Kyoto March temperature, combining reconstructed and observed values | Yes | Warmer March temperatures are expected to cause earlier blossoming |
| `temprec` | Reconstructed Kyoto March temperature | No in the primary model | It may be related to the historical blossom observations and could introduce information leakage |
| `tempobs` | Instrumentally observed Kyoto March temperature | Yes when available | It is independently measured and has a scientifically plausible relationship with blossom timing |
| `ensoi` | Annual El Niño/Southern Oscillation index | Yes | ENSO can influence Japanese temperature and weather patterns |
| `ensovar` | ENSO variability or variance | Yes | Changes in ENSO variability may affect seasonal climate conditions |
| `CGR` | Reconstructed annual atmospheric CO₂ growth rate | Yes, exploratory | It represents large-scale environmental change, although its direct relationship with blossom timing may be weak |
| `CGR_L` | Lower confidence bound for CO₂ growth rate | No in the primary model | It describes reconstruction uncertainty rather than an independent climate signal |
| `CGR_U` | Upper confidence bound for CO₂ growth rate | No in the primary model | It describes reconstruction uncertainty rather than an independent climate signal |

The primary modeling feature set is therefore:

```text
Year
tempobs
ensoi
ensovar
CGR
```

`kyoto_march_temp` may be used in a separate comparison model, but it
should not be used in the strict primary model when it substitutes a
reconstructed temperature for an observed measurement. The uncertainty
columns `CGR_L`, `CGR_U`, and `dTSI_sigma` can be used in a separate
uncertainty-analysis model.

### Pipeline A preprocessing

The initial preprocessing pipeline excludes `tempobs` because 716 of 837
rows (85.5%) are missing that measurement. The model keeps `Year`, `ensoi`,
`ensovar`, and `CGR`. Missing values in the three climate predictors are
replaced with medians calculated from the earlier training years. A separate
missingness indicator is added for `tempobs`, `ensoi`, `ensovar`, and `CGR`,
so the model can distinguish an observed value from an imputed value and can
learn whether data availability itself is informative.

The data are sorted by `Year` and split chronologically: earlier years are
used for training and later years for testing. The imputer is fitted only on
the training portion before it transforms the test portion, preventing
future information from leaking into model evaluation.

## Modeling approach

The data will be sorted chronologically. Earlier years will be used for
training and later years for testing so that future information does not
leak into the past. Models will be evaluated using mean absolute error
(MAE), root mean squared error (RMSE), and R-squared.

A simple mean-date model will provide a baseline. This will be compared
with linear regression, Ridge regression, Random Forest, and gradient
boosting models.

## How AI was used

AI assistance was used to identify relevant climate datasets, explain
their variables, write data-cleaning and joining code, and suggest
appropriate machine-learning evaluation methods.

## Results and evaluation

Results will report the model's MAE in days. An error of two days means
that the predicted blossom date differs from the observed date by an
average of approximately two days.

## Limitations and lessons learned

The blossom observations are irregular before the modern period, so the
database does not contain a complete observation for every year. Several
climate variables are reconstructions and contain uncertainty.

The reconstructed Kyoto temperature may be related to historical
flowering observations, so using it as a predictor can introduce
information leakage. A stricter predictive model should use only
independent temperature observations or climate data available before
the blossom date.

For a real travel-planning prediction, predictor variables must also be
available before the prediction is made. Same-year March temperature
should not be used if the prediction is supposed to occur before March.

## Link to GitHub

Add the project repository URL here.
