### Availability of Data
### Subjectivity and Granularity

Since models simplify reality, there are numerous ways to represent a real world situation within the model. A real world power structure, such as the United Nations, is composed of many interacting individuals. Representing each individual in an abstract power structure would be overly complex and burdensome. Decisions have to be made about which entities should be included and excluded from the model, and about how to group those entities into agglomerations. It is rarely clear cut how to do this, and the results of these choices may cause the outputs of the model to vary widely. There’s no way around this problem; the difficulty seems inherent to the endeavor. But it can be managed by being explicit about one’s choices and assumptions.

### Estimating National Power

How does power in quantitative realism correspond to real world quantities? For applied models, national power is defined in light of a state’s ability to affect the power of another state either constructively or destructively. There are several constraints this correspondence has to satisfy:

1. The measured quantities have to allow for absolute increases in power, since the model allows for absolute growth. This breaks with many [definitions of national power](https://github.com/mpoulshock/QuantitativeRealism/wiki/International-Relations-Theory#measuring-power), which are based on states' shares of the world total of some quantity, such as GDP.

1. Quantities that are combined into a composite metric must have compatible units of measure. The common method of using shares of world total sidesteps this problem. We will use U.S. dollars baselined to some relevant year.

1. There has to be a coherence between the quantities used for power in motion and power at rest. Power at rest is what is possessed by agents at a point in time; power in motion constitutes transactions of trade, exchange, and violence that occur over some interval of time. The various quantities used for these activities have to be commensurable. Ideally, they would be based on some sort of [accounting identity](https://en.wikipedia.org/wiki/Accounting_identity) that is true by definition.

1. Quantitative realism assumes an immediate fungibility between constructive and destructive power, in that each agent has a single bucket of power that can be used for either purpose. In the real world, this is obviously not the case. A state with immense wealth but no military would not have the ability to apply destructive power. So when estimating expenditures of positive and negative power in the context of international relations, we need to take into account each state's capacity for these two activities.

While there are numerous indicia of positive and negative relations among states, we will assume that destructive power is primarily based upon military capacity, and constructive power is primarily based upon trading capacity.

******** TODO **********

To that end, the two primary dimensions of interest are overall economic strength and military capacity. How these characteristics are estimated depends upon the data available for the historical time period and location. For estimates of national power from 1960 onward, we use:

```
NP = (GDP + ME) / 2
```

where `GDP` is Gross Domestic Product at purchasing power parity (PPP) and `ME` is military expenditure, both expressed as a state’s percentage of total world capacity. For estimates from 1870-1960, prior to the adoption of national economic indicators like GDP, we use [CINC](https://github.com/mpoulshock/QuantitativeRealism/wiki/International-Relations-Theory#measuring-power). Prior to 1870, we use estimates of whatever population, land area, military, and basic macroeconomic data are available, [normalizing](https://github.com/mpoulshock/QuantitativeRealism/wiki/Data-structures#size-vector) over the political entities under consideration (instead of over world totals).