## Overview

PrinceRank is a measure of an individual agent's satisfaction with a given power structure. In this section, we discuss several metrics that characterize power structures as a whole.

## Polarity

In the academic literature on international relations, the polarity of the international system is often an attribute of concern. This metric has typically been determined by counting the number of great powers, i.e. the large states, which dominate a system. For instance, a system dominated by one large state is a unipolar system; a system with two relatively strong powers is a bipolar system; and a system with more than two is considered multipolar.

The polarity of the system is often taken as an independent variable, and the question is how stable the system is, given its polarity. This is a pivotal issue for the field, one of whose primary objectives is to be able to predict how stable the international system is under various configurations. There are a variety of opinions as to whether unipolar, bipolar, or multipolar systems are the most stable, and indeed whether there is any correlation at all. We'll address that shortly in Section 7.x.x.

Polarity is usually not defined in a rigorous way. It typically entails an informal counting of the great powers in the system at any given time, based on states' "market share" of total power — or equivalently, `MarketShare[s_]:= s/Total[s]` when size vectors are used. It may very well be that this procedure is sufficient and that no additional sophistication is needed; in fact, there are rarely debates about what the polarity is at any given point in time. On the other hand, if quantification is possible, we should like to know how.
To this end, a definition of power concentration was proposed by Singer, et al. in 1972. Here I express their definition of concentration using normalized size vectors:

```
SingerConcentration[s_] := Sqrt[(Total[MarketShare[s]^2] - 1/Length[s])/(1 - 1/Length[s])]
```

In other words:

<img src="https://github.com/mpoulshock/QuantitativeRealism/blob/main/Supplementary%20Materials/Wiki%20Images/Systemic%20Metrics/Polarity%20-%20Singer%20concentration.png" width="350" />

This formula returns a number between 0 (least concentrated) and 1 (most concentrated). Unipolar systems are thought to have values from 0.4-0.5, and bipolar and multipolar systems have values from 0.2-0.4. Though conceptually coherent, this formula is never used in the literature.

Another missed opportunity is that international relations theorists have not repurposed the Herfindahl-Hirschman Index (HHI) of market concentration as a way to quantify polarity. The formula for HHI, `Total[MarketShare[s]^2]`, shares the same beating heart as Singer's formula, but it is simpler, not to mention well-understood from its use in the antitrust context. Though the HHI could have easily been borrowed for this purpose by international relations scholars, I have yet to find a reference for any such adaptation.

But in fact, we can do better than HHI. HHI always returns a value between 0 and 1, and it is interpreted to have three ranges of market concentration, essentially low, medium, and high. But with a slight hack, and by applying it to international power as opposed to market dominance, we can make it approximate the number of relatively large agents in the system. We do this by dividing each agent's market share ms of power by the size of the largest agent, before squaring:

<img src="https://github.com/mpoulshock/QuantitativeRealism/blob/main/Supplementary%20Materials/Wiki%20Images/Systemic%20Metrics/Polarity%20-%20modified%20HHI.png" width="300" />

or in code:

```
ModifiedHHI[s_] := Total[s^2]
```

In other words, if we square a normalized size vector and then total it, the result is a summary of the number of large agents in a given power structure. The table below shows the modified HHI for a few simple size vectors:

| s | ModifiedHHI |
| --- | --- |
| `{1}` | 1 |
| `{1, 1}` | 2 |
| `{1, 0.2}` | 1.04 |
| `{1, 1, 1}` | 3 |
| `{1, 0.5, 0.5}` | 1.5 |
| `{1, 0.1, 0.1}` | 1.02 |
| `{1, 0.75, 0.2}` | 1.6 |
| `{1, 1, 0.05, 0.05}` | 2 |

As indicated, this is a simple way to get an objective count of the number of great powers. 

But we can do better still. The problem with Singer's formula, the HHI, and the modified HHI is not so much that they aren't used, but that they only take into account the sizes of the relevant entities and not the relationships among them. The figure below illustrates why this is an issue:

<img src="https://github.com/mpoulshock/QuantitativeRealism/blob/main/Supplementary%20Materials/Wiki%20Images/Systemic%20Metrics/Polarity%20-%20need.png" width="250" />

In the two power structures above, the agent sizes are exactly the same. However, it is clear to the eye that the system on the left represents a unipolar reality while the one on the right represents a bipolar system.

We can solve for this by building upon PrinceRank to create a measure of polarity that takes into account the entire power structure — both the sizes and the agents' relationships:

```
Polarity[s_, T_] := Total[NormalizeList[PrinceRank[s, T]]^2]
```

This yields a fairly intuitive, albeit noninteger, value of how many poles or hubs there are in the network. Applying this definition to the two examples above, we get:

<img src="https://github.com/mpoulshock/QuantitativeRealism/blob/main/Supplementary%20Materials/Wiki%20Images/Systemic%20Metrics/Polarity%20-%20example%201.png" width="250" />

This new polarity function provides a more holistic classification of power structures. Of course, the specific results are dependent upon six parameters: β, μ, λ, ρ, δ, and α.

Let's look at some examples using the parameters β=2, μ=3, λ=1, ρ=0.9, δ=0.9, and α=2.25:

<img src="https://github.com/mpoulshock/QuantitativeRealism/blob/main/Supplementary%20Materials/Wiki%20Images/Systemic%20Metrics/Polarity%20-%20example%202.png" width="325" />

Roughly speaking, polarity is the number of agents that are tied for first in PrinceRank. In a way, it is more a statement about the potential future of the system rather than its immediate present, because  PrinceRank looks ahead by simulating the flow of power through the network. So a state that is conventionally believed to have unipolar dominance can have that superiority eroded due to the realignment of the smaller agents in the system. To illustrate, in the example of rebellion below, the polarity value anticipates a future composed of five dominating agents:

<img src="https://github.com/mpoulshock/QuantitativeRealism/blob/main/Supplementary%20Materials/Wiki%20Images/Systemic%20Metrics/Polarity%20-%20example%203.png" width="100" />

Because the polarity function is forward-looking, the relationship structure among the agents can play a large role in how it characterizes them, as shown in these other examples:

<img src="https://github.com/mpoulshock/QuantitativeRealism/blob/main/Supplementary%20Materials/Wiki%20Images/Systemic%20Metrics/Polarity%20-%20example%204.png" width="350" />

One final feature to note about the polarity function is the intuitive way that it handles equal-sized agents in a vacuum:

<img src="https://github.com/mpoulshock/QuantitativeRealism/blob/main/Supplementary%20Materials/Wiki%20Images/Systemic%20Metrics/Polarity%20-%20example%205.png" width="350" />

## Stability

Various definitions of stability exist.

### Pariwise Stability

A power structure is considered pairwise stable if, at the next time step, none of the agents have an incentive to change their relationships with any of the other agents, based on PrinceRank alone.

Pairwise stability and stress only work with discrete (ternary) tactics. All of the other functions presented above work with either continuous or discrete ones.

### Global Stability

TODO

## Destructive Potential

TODO

### Stress

A power structure’s stress refers to its inherent tendencies towards conflict versus cooperation. It can be approximated by considering all Nash equilibria power structures at the next time step, and then computing the average change in power for all agents in those next states.

```
Stress[s_, T_] := Mean[Map[(Total[UpdateS[#]]-Total[s]) / Total[s] &, NashEquilibria[s,T]]]
```

A negative result indicates destructive tendencies; a positive value suggests that there are opportunities for growth latent in the power structure. If there are no Nash equilibria, stress equals 0 by convention. Nash equilibria are based on the following additional assumptions: (1) only ternary tactic vectors are considered; (2) agents cannot alter more than one relationship per move (a kind of social inertia); (3) pairwise relationships are defined by the minimum value of the two agents' individual tactics; and (4) agents seek to maximize PrinceRank.

___

Next page: [[Abstract Results]]