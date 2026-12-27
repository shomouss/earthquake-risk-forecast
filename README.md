# Earthquake Risk Forecast

This is my first data project. I wanted to see if a model could learn from
past earthquakes which areas are most at risk.

It does **not** predict when an earthquake will happen. It estimates the
chance that an area gets at least one M5.5+ earthquake in 2027.

## How it works
- I downloaded earthquake data since 1990 from the USGS
- I split the world into 2° x 2° squares
- For each square, I counted past earthquakes, including nearby ones
- I trained a model (scikit-learn) on the years 2000 to 2014
- I tested it on 2018 to 2025, years it didn't train on
- I showed the results on a 3D globe (Globe.gl)

## Results
| | AUC | Top 5% |
|---|---|---|
| My model | 0.96 | 77% |
| Simple average | 0.94 | 79% |

## Limits
A low risk doesn't mean no risk. Rare earthquakes are very hard to forecast.

The project idea and steps come from newsletter.volkanjs.com.
