# Predicting Kyoto's Peak Cherry Blossom Date

## Project goal

This project predicts the day of the year when Kyoto's cherry blossoms reach
peak bloom, using the Aono record from 812 to 2025. Accurate forecasts could
help visitors plan a trip, but the useful forecast must rely only on
information available before the bloom. Peak bloom is recorded as
`blossom_day`; the 20-year average is excluded because it incorporates
neighboring target dates and could leak information.

## Data and methods

The notebook joins blossom observations and climate records by calendar
year, then adds Kyoto weather observations. The joined historical series
contains 837 years, while the monthly Kyoto weather record covers 141 years.
Weather features include January, February, and March temperatures, as well
as January-to-March precipitation, sunlight, and humidity. The climate-index
comparison uses year, observed March temperature, ENSO, and CO₂ growth rate.
Observed March temperature is sparse across the full record, so this model is
limited to years with available inputs.

All models use Ridge regression with median imputation and standardization.
For an initial comparison, the models use the same 118 years (1881–2002),
training on 1881–1978 and testing on 1979–2002. The climate-index model
achieves 2.70 days MAE, while the monthly Kyoto-weather model achieves 1.94
days. Removing observed March temperature raises the climate model's error,
showing that most of its predictive value comes from that temperature
measurement rather than ENSO or CO₂. On the 1997–2025 holdout, monthly
weather has a 1.62-day MAE, but that recent interval is easier to predict and
should not be treated as the main estimate of future performance.

The main comparison uses rolling-origin evaluation from 1921 through 2025.
Each ten-year prediction window is trained only on earlier years, with
settings selected by time-ordered cross-validation within the training data.
This tests both monthly weather and two daily-temperature approaches:
averaged temperature blocks and accumulated growing degree-days. The
degree-day model summarizes warmth above a base temperature from a selected
start date, with these settings tuned using training data only.

## Results and conclusions

Across the rolling-origin period, mean absolute error (MAE, in days) is 5.34
for the mean baseline, 2.48 for the monthly Kyoto-weather model, 2.13 for
monthly temperature alone, and 1.98 for both daily block temperatures and
degree-days. Averaging the two daily models lowers MAE to 1.90 days.
However, the daily models are statistically indistinguishable from one
another in the block-bootstrap comparison. The average's improvement over
the monthly model is clearer; its smaller gain over either daily model is
within uncertainty. Degree-days are therefore an attractive simpler model,
not a proven winner over daily blocks.

Forecast timing matters: degree-day MAE is 2.84 days using weather only
through March 20, versus 1.98 through March 31. March 20 is the strictly
leak-free cutoff because historical blossoms have occurred as early as
March 25; later cutoffs can include post-bloom weather for some years.
Consequently, a practical early forecast should report the cutoff date and
accept greater uncertainty. Results are limited by the 141-year weather
record, the changing difficulty of different eras, and uncertainty among
closely scoring models. Overall, daily temperature patterns predict peak
bloom better than broad climate indices, but a roughly two-to-three-day
error is a more realistic expectation than the best recent holdout score.
