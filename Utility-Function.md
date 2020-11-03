## Motivation

A utility or objective function defines a value that a particular model seeks to optimize. It is a way to quantify an individual's preferences over some domain of choices. Here we define a utility function for agents based on their presumed desire for both absolute and relative power, as stated in Axiom 4.

To recap what Axiom 4 asserts, agents generally want to increase their power in an absolute sense. They want their well-being, capital, and capacity to affect events to rise whenever possible. For example, given the two power structures below, the focal agent (highlighted in red) would prefer the structure on the left, in which it is stronger:

<img src="https://github.com/mpoulshock/QuantitativeRealism/blob/main/Supplementary%20Materials/Wiki%20Images/Foreign%20Policy/Utility%20BW%201.png" width="250" />

At the same time, agents do not merely want to amass as much power as possible. They also are preoccupied with how much power everyone else has and they generally prefer other agents to be relatively weak. For instance:

<img src="https://github.com/mpoulshock/QuantitativeRealism/blob/main/Supplementary%20Materials/Wiki%20Images/Foreign%20Policy/Utility%20BW%202.png" width="350" />

Along the same lines, agents want their competitors to be weak and divided, rather than strong and united. For example, an agent would generally prefer to have five competitors with one unit of power each instead of one competitor with five units of power:

<img src="https://github.com/mpoulshock/QuantitativeRealism/blob/main/Supplementary%20Materials/Wiki%20Images/Foreign%20Policy/Utility%20BW%203.png" width="250" />

An agent's fantasy is to be very large, with tiny competitors, or to have 100% of the market share of power:

<img src="https://github.com/mpoulshock/QuantitativeRealism/blob/main/Supplementary%20Materials/Wiki%20Images/Foreign%20Policy/Utility%20BW%204.png" width="115" />

These two flavors of greed — absolute and relative — are sometimes in tension, such as when one agent can grow in absolute terms only by allowing another agent to grow even more, or when one agent can dominate another in a relative sense only by suffering a reduction in absolute power.

## Derivation and Definition

We encode these conflicting objectives into the utility function u, with the proportion of absolute versus relative greed controlled by the utility exponent α, one of the model parameters. Here's how the utility function is derived.
We can approximate the combination of absolute and relative greed with:

<img src="https://github.com/mpoulshock/QuantitativeRealism/blob/main/Supplementary%20Materials/Wiki%20Images/Foreign%20Policy/Utility%20math%201.jpeg" width="140" />

where Subscript[u, i] is the utility to the ith agent. The first component on the right side of this equation reflects dominance: it is the ratio of an agent's size squared to the total of all the agents' sizes squared. This component embodies the idea that the smaller and more divided one's competition, the better off one is.

The second component on the right side of the equation above provides an incentive for absolute growth. The square root of size is used in order to reflect the diminishing marginal utility of acquiring power, which would mean that one additional unit of power is more valuable to a small agent than to a large one. This is a common facet of economic utility functions.

The equation above is equivalent to:

<img src="https://github.com/mpoulshock/QuantitativeRealism/blob/main/Supplementary%20Materials/Wiki%20Images/Foreign%20Policy/Utility%20math%202.jpg" width="125" />

But we don't want to assume that 2.5 is the correct exponent. To give ourselves more flexibility when running experiments, we replace it with α and posit that α is somewhere in the range α ∈ [2, 3]. The utility function can then be expressed as:

<img src="https://github.com/mpoulshock/QuantitativeRealism/blob/main/Supplementary%20Materials/Wiki%20Images/Foreign%20Policy/Utility%20math%203.jpg" width="125" />

As α decreases, relative power is incentivized and agents become more apt to use violence to cut other agents down to size, so they can hoard market share. As α increases, they're more prone to pursue absolute growth, which requires cooperation (mutual constructive action).

Implemented in code, the utility function takes the size vector and returns a vector representing the utility of all of the agents:

```
Utility[s_] := s^α/Total[s^2]
```

## Behavior

To give a feel for how the utility function rates different situations, here are the size and utility vectors of a few small power structures, where α=2.25:

<img src="https://github.com/mpoulshock/QuantitativeRealism/blob/main/Supplementary%20Materials/Wiki%20Images/Foreign%20Policy/Utility%20vectors.png" width="600" />

It is worth noting that this is not how utility is typically assessed by international relations theorists. For one thing, power is not always measured numerically, partly due to longstanding problems in [defining exactly what it is](https://github.com/mpoulshock/QuantitativeRealism/wiki/International-Relations-Theory#measuring-power), and partly because IR has historically been a qualitative discipline. But even when power has been quantitatively compared, other sets of assumptions are used. For example, [Mearsheimer](https://www.amazon.com/Tragedy-Great-Power-Politics-Updated/dp/0393349276) asserts that states in the international system seek to maximize their "market share" or percentage of total power, that is, `s/Total[s]`. While apparently reasonable on the surface, such a metric would be unable to distinguish between the following two scenarios, in which the focal agent has the same market share:

<img src="https://github.com/mpoulshock/QuantitativeRealism/blob/main/Supplementary%20Materials/Wiki%20Images/Foreign%20Policy/Utility%20market%20share.png" width="350" />

Clearly, the focal agent would prefer the scenario on the left, as the utility function recognizes.

Even though there has been much ink spilled in the debate over whether nation states are motivated to seek absolute versus relative gains (see [Powell 1991](https://github.com/mpoulshock/QuantitativeRealism/wiki/References#p)), I am not aware of a mathematical expression having been devised to mediate between those two preferences. 

This utility function not only puts a definite value on those preferences, but also provides a way to identify equivalent outcomes. For example, consider the size vectors `Subscript[s, A] = {1.1, 1.1}` and `Subscript[s, B] = {1, 0.976}`. When α=2.25, agent #1 has the same utility in both of these situations. It can grow by 10% (along with agent #2) or reduce #2's size by around 2.4%, and be equally happy either way. Because destruction is easier to accomplish than cooperation (due to Axiom 2 and because it can be done unilaterally), agents often turn to it as a way to satisfy their utility.

I have been assuming that the parameter alpha applies to all agents. As an alternative, more sophisticated approach, we could allow α to vary for each individual, which might better reflect the heterogeneity of the social world. To implement this in code, all we would need to do is make α a vector rather than a scalar (which works in the Wolfram Language). However, in this book, we'll again keep it simple and assume that α is the same for all agents.

The utility function defined here has a few other desirable properties worth mentioning. First, agents that are the same size have the same payoff, dead agents have a payoff of zero, and the largest agents will have the largest payoff. Adding agents with a size of zero to the population doesn't affect the payoffs to the existing agents. Further, when there are two agents whose sizes differ by a constant amount, their payoffs will tend to converge as their sizes increase by the same amount. For example, the payoffs to agents with `s = {100, 101}` will be closer together than those with `s = {1, 2}`. Finally, the utility function is smooth and well-behaved, except when all agents have a size of zero, in which case there's no one left to care.

<img src="https://github.com/mpoulshock/QuantitativeRealism/blob/main/Supplementary%20Materials/Wiki%20Images/Foreign%20Policy/Utility%20as%20function%20of%20s.png" width="300" />

Probably there are other utility functions that could be devised with properties similar to this one. For example, I don't have a good justification for why the factors for absolute and relative power should be multiplied together, as opposed to added linearly or combined with weighted exponents, as in a [Cobb-Douglas production function](https://en.wikipedia.org/wiki/Cobb%E2%80%93Douglas_production_function).

But this function seems fairly simple and elegant enough, and is basically fit for purpose. It is conceptually similar to the [Herfindahl-Hirschman Index (HHI)](https://en.wikipedia.org/wiki/Herfindahl%E2%80%93Hirschman_Index), a standard measure of competition within a given market, computed from a size vector as `Total[(s/Total[s])^2]`.

___

Next page: [[Definition of PrinceRank]]