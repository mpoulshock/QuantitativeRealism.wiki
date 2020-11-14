## Availability of Data
## Subjectivity and Granularity

Since models simplify reality, there are numerous ways to represent a real world situation within the model. A real world power structure, such as the United Nations, is composed of many interacting individuals. Representing each individual in an abstract power structure would be overly complex and burdensome. Decisions have to be made about which entities should be included and excluded from the model, and about how to group those entities into agglomerations. It is rarely clear cut how to do this, and the results of these choices may cause the outputs of the model to vary widely. There’s no way around this problem; the difficulty seems inherent to the endeavor. But it can be managed by being explicit about one’s choices and assumptions.

## Estimating National Power

Over the last seventy years, there have been numerous efforts to [quantify national power](https://github.com/mpoulshock/QuantitativeRealism/wiki/International-Relations-Theory#measuring-power). Here we propose a definition that is consonant with the ideas of quantitative realism.

### Definition

In quantitative realism, [power](https://github.com/mpoulshock/QuantitativeRealism/wiki/Definitions#power) is the ability to affect the power of another state either constructively or destructively. When applied to international relations, how does this correspond to real world quantities? There are several constraints this correspondence should satisfy:

1. The measured quantities should allow for absolute increases in power, since the model allows for absolute growth. This breaks with many definitions of national power, which are based on states' shares of the world total of some quantity, such as GDP.

1. Quantities that are combined into a composite metric should have compatible units of measure. The common method of using shares of world total sidesteps this problem, but due to #1, that is not available to us. We will use U.S. dollars baselined to some relevant year.

1. There should be a coherence between the quantities used for power in motion and power at rest. Power at rest is what is possessed by agents at a point in time; power in motion constitutes transactions of trade, exchange, and violence that occur over some interval of time. The various quantities used for these activities have to be commensurable. Ideally, they would be based on some sort of [accounting identity](https://en.wikipedia.org/wiki/Accounting_identity) that is true by definition.

1. Quantitative realism assumes an immediate fungibility between constructive and destructive power, in that each agent has a single bucket of power that can be used for either purpose. In the real world, this is obviously not the case. A state with immense wealth but no military would not have the ability to apply destructive power. So when estimating expenditures of positive and negative power in the context of international relations, we should take into account each state's capacity for these two activities. The two primary dimensions of interest are overall economic strength and military capacity. While there are numerous indicia of positive and negative relations among states, we assume that destructive power is based primarily upon military capacity, and constructive power is based primarily upon trading capacity.

One formulation which meets the above criteria is to define national power in terms of **national wealth**. National wealth is a stock quantity, estimated at a point in time, and it has a standardized definition in the United Nations System of National Accounts, [section 13.4 (2008)](https://unstats.un.org/unsd/nationalaccount/docs/SNA2008.pdf#page=315). By explicitly separating out the military and non-military components, we could define power at rest as:

```
s = m + c
```

where `m` is the value of a state's military assets and `c` is the value of its non-military (civilian) assets.


### Availability of Data

How these characteristics are estimated depends upon the data available for the historical time period and location. For estimates of national power from 1960 onward, we use:

```
NP = (GDP + ME) / 2
```

where `GDP` is Gross Domestic Product at purchasing power parity (PPP) and `ME` is military expenditure, both expressed as a state’s percentage of total world capacity. For estimates from 1870-1960, prior to the adoption of national economic indicators like GDP, we use [CINC](https://github.com/mpoulshock/QuantitativeRealism/wiki/International-Relations-Theory#measuring-power). Prior to 1870, we use estimates of whatever population, land area, military, and basic macroeconomic data are available, [normalizing](https://github.com/mpoulshock/QuantitativeRealism/wiki/Data-structures#size-vector) over the political entities under consideration (instead of over world totals).