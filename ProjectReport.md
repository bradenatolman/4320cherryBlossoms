Braden Tolman | David Templeton

### Problem and motivation
The goal of this project is to predict the day of the year when cherry trees reach peak blossom in Kyoto, Japan. This could help someone decide when to visit Kyoto if they can only travel for one day. The target variable is blossom_day, the day of the year of peak cherry blossom.

### System/design overview
The datasets were loaded, cleaned, and joined using the calendar year as the common key. NOAA metadata rows beginning with `#` were ignored, and missing-value codes such as `-999.9` and `NA` were converted to missing values. The twenty-year average was not used as the target because it is calculated from neighboring years and could cause data leakage.

### How AI coding tools were used
We used AI in most parts of the project. An initial hurdle to overcome was data acquisition. We used AI to search for data and eventually found a Japanese national weather page. It was entirely in Japanese so we used AI to translate and help navigate the page so we could figure out how to get the data that we wanted. We also used AI in the validation of our data and models. We got lots of data with lots of features and found after evaluation that not all of the features were useful and just added noise. This allowed us to cut back the dimensionality of our data and have a simpler model.

### Results and evaluation
We found the most important features were as follows:
year: Calendar year used to join the datasets captures long-term historical and climate trends.
tempobs: Instrumentally observed Kyoto March temperature, more directly measured modern temperature.
Ensoi: Annual El Niño/Southern Oscillation index, represents tropical Pacific climate variability that may influence Japan's temperature.
Ensovar: Smoothed ENSO variance, represents changes in ENSO variability and amplitude.
CGR: Reconstructed annual atmospheric CO₂ growth rate, represents year-to-year changes in the global carbon cycle.
Using these features we found that we could predict the blossoming day to within 15 days of accuracy. This is good, but still leaves significant room for improvement when trying to plan a trip to Japan.

### Limitations and lessons learned
We found that having data wasn’t as good as having good data. This was so important. The accuracy of the input data increased the accuracy of the output data. There’s very little you can do to compensate for bad data.

### GitHub link to your project
https://github.com/bradenatolman/4320cherryBlossoms
