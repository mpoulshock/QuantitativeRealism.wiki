### Availability of Data
### Subjectivity
### Granularity

### Estimating National Power

For applied models, national power is defined in light of a state’s ability to affect the power of another state either constructively or destructively. To that end, the two primary dimensions of interest are overall economic strength and military capacity. How these characteristics are estimated depends upon the data available for the historical time period and location. For estimates of national power from 1960 onward, we use:

```
NP = (GDP + ME) / 2
```

where `GDP` is Gross Domestic Product at purchasing power parity (PPP) and `ME` is military expenditure, both expressed as a state’s percentage of total world capacity. For estimates from 1870-1960, prior to the adoption of national economic indicators like GDP, we use [CINC](https://github.com/mpoulshock/QuantitativeRealism/wiki/International-Relations-Theory#measuring-power). Prior to 1870, we use estimates of whatever population, land area, military, and basic macroeconomic data are available, [normalizing](https://github.com/mpoulshock/QuantitativeRealism/wiki/Data-structures#size-vector) over the political entities under consideration (instead of over world totals).