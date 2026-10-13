# AI Usage Summary

I used AI throughout this project as a programming and documentation
assistant. AI helped me identify climate features that could affect
Kyoto's cherry blossom date, including March temperature, ENSO, and CO₂ growth. It also helped explain the
variables, recommend ways to join the datasets by year, and suggest
machine-learning methods and evaluation metrics.

Representative prompts and interactions included:

- Asking which variables from each dataset could be used to predict
  cherry blossom timing.
- Asking how to clean NOAA files and join all datasets using `Year`.
- Asking how to handle missing values and avoid data leakage.
- Asking for documentation describing each feature and whether it should
  be kept for modeling.
- Asking how to interpret a data file that used 365-day increments.

AI-generated work was reviewed and modified rather than used without
checking. I corrected column names, adjusted file paths, clarified the
target variable, and changed the feature table to include whether each
field is kept for modeling and why. I also rejected or limited some
suggestions when they could introduce data leakage, such as using the
twenty-year blossom average or reconstructed temperature as a primary
predictor.

AI suggested total solar irradiance as a possible feature. However, it
was difficult to find a TSI dataset covering the necessary years, and
the available data did not appear likely to have as strong a direct
effect on blossom timing as local temperature. After checking this
conclusion with another large language model, I excluded TSI as a feature rather than including it as an optional or exploratory feature.

Overall, AI helped with brainstorming, code structure, data
preprocessing, feature documentation, and report writing. I remained
responsible for checking the data, deciding which features were
appropriate, and revising the generated material for accuracy.