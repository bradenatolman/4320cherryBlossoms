# AI Usage Summary

AI was used as a programming and documentation assistant throughout this
project. It helped identify potentially useful climate variables, explain
the datasets, clean and join files by `Year`, and recommend machine
learning models and evaluation metrics.

AI also helped identify possible data leakage. As a result, the
twenty-year blossom average was excluded from modeling because it uses
neighboring target values. TSI was also excluded because it was not
necessary for the final model.

I used AI to compare missing-data strategies and selected a conservative
approach. The data was split chronologically, missing values were
imputed using training-set medians, and missingness indicators were
included where appropriate. These steps helped prevent information from
the test period from entering the training process.

AI was also used to simplify the notebook and improve the presentation of
model results. After comparing the models, I determined that the Kyoto
weather data from January through March was more useful than the original
ENSO, CO₂, and sparse temperature features. I reviewed and modified the
AI-generated code, checked the column names and file paths, and made the
final decisions about preprocessing, features, and model evaluation.