## Network Centrality Measures

There are a variety of network centrality measures that are vaguely similar to [PrinceRank](https://github.com/mpoulshock/QuantitativeRealism/wiki/Definition-of-PrinceRank), including PageRank. Of particular interest are measures that address signed (aka [ternary](https://github.com/mpoulshock/QuantitativeRealism/wiki/Data-structures#ternary-tactics)) graphs, or those with negative links.

* [Bonacich (1987)](https://github.com/mpoulshock/QuantitativeRealism/wiki/References#b) defines a function c(α, β) which provides a generalized measure of network centrality. While not directly applicable to quantitative realism, this is a seminal article in eigenvector centrality, which is similar to PrinceRank. Bonacich centrality seems to work with negative edges, although the meaning is not entirely clear.
* [Friedkin (1991)](https://github.com/mpoulshock/QuantitativeRealism/wiki/References#f) argues that it is preferable for centrality measures to be theoretically grounded.
* [Kaur (2016)](https://github.com/mpoulshock/QuantitativeRealism/wiki/References#k) provides a very good summary of centrality measures in signed networks.
* Smith, et al, in [_Power in Politically Charged Networks_](https://github.com/mpoulshock/QuantitativeRealismResearch/blob/main/Network%20Theory%20and%20the%20Economics%20of%20Networks/Smith%20-%20Power%20in%20Politically%20Charged%20Networks.pdf), define the Political Independence Index, which quantifies political power as a function of network structure. The PII is based on the idea of adding up the centrality of positive links to each node and then subtracting the centrality of the negative links. The motivation here is very similar to that of quantitative realism.
* [Tai (2005)](https://github.com/mpoulshock/QuantitativeRealism/wiki/References#t) uses a dummy node to represent aggregate effects of negative relations.
* [Tang (2016)](https://github.com/mpoulshock/QuantitativeRealism/wiki/References#t) discusses the handling of negative links by subtracting the PageRank of the negative links from that of the positive links, effectively breaking the network in two.
* [Traag (2010)](https://github.com/mpoulshock/QuantitativeRealism/wiki/References#t) describes "exponential ranking," which accounts for negative links by analogy to trust and reputation metrics.
* [Valente (2008)](https://github.com/mpoulshock/QuantitativeRealism/wiki/References#v) observes that despite the variety of network centrality measures, they are strongly correlated, especially in non-directed graphs.

## Models of International Trade

The international trade network provides clues to the nature of the world power structure. The literature on this subject seems to be clustered around five basic types of models:

* Gravity models and the study of trade frictions
* Application of statistical network analysis to trade networks
* Regression (correlation) models between GDP and trade
* Network wealth/asset exchange models, which have a similar flow concept to quantitative realism but take a stochastic modeling approach
* Input-output models


### Input-Output Models

Economic input-output models, particularly those based upon a single commodity, bear a resemblance to the flow of power in the law of motion. Of note are:

* [Galbusera (2018)](https://github.com/mpoulshock/QuantitativeRealism/wiki/References#g), describing ways that I-O models can be used “in reverse” to quantify the impact of some disaster on production.
* [Luo and Tsang (2020)](https://github.com/mpoulshock/QuantitativeRealism/wiki/References#l), which uses input-output analysis to determine labor supply shock to China's GDP from Covid-19 and then calculates the effects on other countries' GDPs.
* [United Nations (1999)](https://github.com/mpoulshock/QuantitativeRealism/wiki/References#u), providing a primer on the mathematics of I-O models.

## The Relationship between Trade and War
___

Next page: [[Political Philosophy and the Philosophy of History]]