## Motivation

This notion of utility considers only the sizes of the agents in a power structure. It is clearly onto something important and interesting in the way it enables the comparison of different power structures. However, it would be very useful to have a metric that also took into consideration the agents' interrelationships. That way, we would be able to see how the alliance structure of the entire network affects each agents' preferences. For example, is an agent in a beneficial position within the network? Or is its security being compromised, with one of its allies being attacked by another agent? We have no way to know these things with the utility function alone.

To illustrate, the four power structures below all have the same size vector, and therefore the utility function gives the agents the same utility rating in each case. Yet the agents are in very different predicaments. The utility function is simply blind to these distinctions:

<img src="https://github.com/mpoulshock/QuantitativeRealism/blob/main/Supplementary%20Materials/Wiki%20Images/Foreign%20Policy/PR%20vs%20utility.png" width="400" />

We need a metric that quantifies an individual agent's preference for a particular power structure, that takes into account the entire structure: both the size vector and the tactic matrix. We can achieve this objective by combining the utility function with the law of motion.

## Definition

We define PrinceRank as follows: For a given power structure, run the law of motion, find the agents' utility at each time step, and then add up the total utility over time, weighting future time steps less heavily than those closer to the present.
Expressed mathematically, the equation is:

<img src="https://github.com/mpoulshock/QuantitativeRealism/blob/main/Supplementary%20Materials/Wiki%20Images/Foreign%20Policy/PR%20math%201.jpg" width="200" />

This intertemporal utility, or **U**, represents an agent's naive appraisal of utility as it accrues over time, naive in the sense that the agent assumes implausibly that all of the agents, including itself, will hold their tactics constant over those future time steps. The equation is a common method of discounting utility, used in the economics literature [CITE].

With a sly wink at Machiavelli, I call this metric **PrinceRank**, after his handbook for aspiring power-mongers, _The Prince_. PrinceRank produces a complete ordering of all possible power structures, reflecting the preferences of a given agent. Equivalently, it also provides a preferential ordering of all agents within a single power structure, making it possible to know how happy each agent is with its position in the structure, relative to the others.

To make it easy to see the agents' PrinceRank in a power structure diagram, I have been coloring the agents' vertices along a blue-green-yellow spectrum. Yellow agents have the highest PrinceRank, while blue agents have the lowest. Green agents are somewhere in the middle.

<img src="https://github.com/mpoulshock/QuantitativeRealism/blob/main/Supplementary%20Materials/Wiki%20Images/Foreign%20Policy/PR%20color%20spectrum.png" width="300" />

PrinceRank can be implemented as:

```
PrinceRank[s_, T_] := (1-δ) Sum[δ^t * Utility[Simulate[s, T, t+1]], {t, 0, Infinity}]
```

which has the same structure as the equation above. Note that this implementation is rather inefficient due to the repetitive invocation of Simulate. Also, for practical purposes, Infinity in the above function can be replaced with `Floor[Log[δ,x]]`, which gives the number of time steps required to approximate PrinceRank by ignoring negligible future states, with the degree of negligibility determined by x (0.1 should suffice).

## Behavior

To help make the PrinceRank equation a bit more transparent, consider the three plots below. On the left is the discounting function, which weighs near-term values more heavily than values farther in the future. In the middle is the utility of an agent in a random simulation of the law of motion. And on the right is discounted utility, which is what you get when you multiply the utility curve by the discounting function. The area under the discounted utility curve, multiplied by 1-δ, is PrinceRank.

<img src="https://github.com/mpoulshock/QuantitativeRealism/blob/main/Supplementary%20Materials/Wiki%20Images/Foreign%20Policy/PR%203%20charts.png" width="400" />

Another way to get a window into what the PrinceRank function is doing is to look at the simplest case of two equal sized agents. In the plot below, the PrinceRank payoffs for each agent are shown as a function of the power that each agent allocates to the other. Agent #1's tactic is `Subscript[T, 2,1]` and agent #2's is `Subscript[T, 1,2]`, while the blue surface represents agent #1's PrinceRank and the orange surface #2's PrinceRank:

<img src="https://github.com/mpoulshock/QuantitativeRealism/blob/main/Supplementary%20Materials/Wiki%20Images/Foreign%20Policy/PR%203D.png" width="350" />

Note that tactical extremes are shown in the plot above because there's no preset self-allocation percentage; whatever power is not allocated to the other agent is self-allocated.

As shown in the next section, the preferences that PrinceRank assigns to individual agents in power structures align well with our intuitions.

___

Next page: [[Implications of PrinceRank]]