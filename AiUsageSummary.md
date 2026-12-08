# AI Usage Summary

AI was used as a programming, research, and writing assistant during this
project. It helped explore climate data that might explain Kyoto's peak
cherry blossom date, interpret dataset fields, and develop code to clean and
join the blossom and climate records by year. It also helped compare
candidate predictors, structure notebook experiments, and present evaluation
results. The final notebook and this summary were reviewed against the
available data and executed outputs; AI suggestions were not treated as
authoritative results.

One important contribution was helping identify risks in the modeling
design. The 20-year average blossom date was excluded because it uses
neighboring target observations. The reconstructed Kyoto temperature was
treated cautiously because it may not be independent of historical
flowering observations. The notebook also distinguishes a model that uses
available climate indices from one using Kyoto's local weather, rather than
assuming every proposed feature is useful. Ablation results showed that
observed March temperature accounts for most of the climate-index model's
skill, while ENSO and CO₂ growth rate add little in that comparison.

AI assistance supported iteration from monthly features to daily
temperature summaries. The notebook compares averages over daily blocks
with a growing-degree-day feature, which estimates accumulated warmth above
a base temperature. It also helped frame a more reliable evaluation:
chronological training and testing, time-ordered tuning, and rolling-origin
prediction windows. These choices matter because randomly mixing years or
tuning on the years being evaluated could make historical performance look
better than a real forecast. The notebook reports a recent 1997–2025
holdout, but the rolling-origin results are emphasized because they cover
more historical periods and expose differences in prediction difficulty.

AI also helped explain metrics and communicate their meaning. The project
uses mean absolute error in days as the most direct measure of forecast
error, alongside RMSE and R-squared in the initial comparison. A
block-bootstrap comparison helps show whether small differences between
daily models are persuasive. The results indicate that daily temperature
models outperform the monthly and broad-index approaches in the rolling
evaluation, but that the two daily models are too close to declare a clear
winner. AI-assisted interpretation also drew attention to forecast timing:
weather through March 31 is more predictive, but may include observations
after early historical blooms. A March 20 cutoff avoids that particular
leakage at the cost of higher error.

The project author remained responsible for choosing the target, checking
feature availability and data coverage, running the notebook, assessing
model outputs, and deciding which conclusions were justified. AI-generated
code and interpretations were subject to review and verification. The
reported results are the notebook's computed outputs, not estimates
invented by AI. AI was useful for accelerating exploration and improving
clarity, while careful validation and human judgment remained necessary,
especially for leakage, chronological evaluation, and communicating
uncertainty.
