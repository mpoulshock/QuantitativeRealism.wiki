## Description

The relationships in a power structure determine how the sizes of the agents change over time. Constructive relationships cause the agents to grow; destructive ones cause them to shrink. As power flows around the network, some agents rise in strength and other agents weaken. This process is depicted visually below, acting over four time steps:

<img src="https://github.com/mpoulshock/QuantitativeRealism/blob/main/Supplementary%20Materials/Wiki%20Images/Law%20of%20Motion/LoM1.png" width="450" />

In the figure above, two of the agents are cooperating, and getting stronger over time as a result. The other two agents are attacking each other, and getting weaker as a result of their conflict.

This process is called the **law of motion**, and it describes what happens when power flows through the network. 

The law of motion tells us how the power of agents evolves in time as a result of transactions among the agents. Its significance is that it allows us to calculate and visualize the systemic effects of individual agents' tactics, playing them out over time. Viewing a few examples should start to convince you that the law of motion captures something intuitive and important about power. For instance, below a hegemonic agent at the hub of a network gets stronger over time:

<img src="https://github.com/mpoulshock/QuantitativeRealism/blob/main/Supplementary%20Materials/Wiki%20Images/Law%20of%20Motion/LoM%20hierarchy.png" width="450" />

Conversely, here's how the sizes of the agents would change during a rebellion:

<img src="https://github.com/mpoulshock/QuantitativeRealism/blob/main/Supplementary%20Materials/Wiki%20Images/Law%20of%20Motion/LoM%20rebellion.png" width="450" />

Scenarios often involve combinations of positive and negative relationships that are intertwined with each other, such as this one:

<img src="https://github.com/mpoulshock/QuantitativeRealism/blob/main/Supplementary%20Materials/Wiki%20Images/Law%20of%20Motion/LoM%20bipolar.png" width="500" />

The law of motion operates upon the entire network of a power structure. Its effects on any given agent are not based solely upon the agents with whom it is immediately interacting. Agents in other parts of the network can also affect an agent's fate. Power sloshes around like a fluid, enlarging some agents who become beneficiaries to their downstream clients, and weakening other agents due to conflicts occurring in remote corners of the graph. 

The fluid-like nature of the law of motion may be more evident when we look at an animation:

<img src="https://github.com/mpoulshock/QuantitativeRealism/blob/main/Supplementary%20Materials/Wiki%20Images/Law%20of%20Motion/LoM%20animation%202.gif" width="125" />

Everyone's destinies are interconnected, and while it's not always obvious from looking at a power structure how any given agent will fare, the process is deterministic and predictable. To illustrate that point, consider the power structure below left:

<img src="https://github.com/mpoulshock/QuantitativeRealism/blob/main/Supplementary%20Materials/Wiki%20Images/Law%20of%20Motion/Size%20plot%201.png" width="400" />

The plot on the right shows how the sizes of the agents in this power structure change over 20 time steps, according to the law of motion. Looking at similar size plots from randomly generated, five-agent power structures, we observe that power can move around a network quite dynamically:

<img src="https://github.com/mpoulshock/QuantitativeRealism/blob/main/Supplementary%20Materials/Wiki%20Images/Law%20of%20Motion/Size%20plot%20grid.png" width="450" />

Where there are reversals of fortune — agents growing and then shrinking, or vice versa — it is due to the fact that agents are affected by indirect connections with other agents. Agents several degrees of separation away can affect an agent's growth rate, such as when one's ally is attacked by a  third party:

<img src="https://github.com/mpoulshock/QuantitativeRealism/blob/main/Supplementary%20Materials/Wiki%20Images/Law%20of%20Motion/Size%20plot%202.png" width="250" />

Another phenomenon to note, one that is a consequence of Axiom 2, is that even if an agent were to launch a unilateral attack, it would still lose power:

<img src="https://github.com/mpoulshock/QuantitativeRealism/blob/main/Supplementary%20Materials/Wiki%20Images/Law%20of%20Motion/Size%20plot%203.png" width="450" />

The attack itself expends power, so the attacking agent shrinks, albeit at a slower rate than the agent being attacked.

## Derivation and Formal Representation

Let's look at the mathematical derivation and see how it can be implemented in code.

The formula for the law of motion follows directly, and trivially, from the first three axioms. Axiom 1 says that a constructive action is a transfer of power from one agent that increases the power of another agent. If agent #1 engages in a constructive action, of magnitude x, with agent #2, then agent #1's power decreases by x and agent #2's power increases by at least x. The resulting changes to the agents' sizes can be represented as:

<img src="https://github.com/mpoulshock/QuantitativeRealism/blob/main/Supplementary%20Materials/Wiki%20Images/Law%20of%20Motion/Math1.jpeg" width="100" />

where the parameter β quantifies the magnitude of agent #2's increase. As noted in Chapter 4, because constructive action increases the other agent's power by more than the amount expended, β>1.

Axiom 2 says that a destructive action is a transfer of power from one agent that decreases the power of another agent. So if agent #1 acts destructively towards agent #2 with a magnitude of x, then agent #1's power decreases by x and agent #2's power decreases by at least x. These changes in size can be expressed as:

<img src="https://github.com/mpoulshock/QuantitativeRealism/blob/main/Supplementary%20Materials/Wiki%20Images/Law%20of%20Motion/Math2.jpg" width="100" />

where the parameter μ quantifies the magnitude of agent #2's decrease. Because destructive action has a greater impact than constructive action, μ>β. 

Note that the law of motion for destructive action is similar to [Lanchester's laws](https://en.wikipedia.org/wiki/Lanchester%27s_laws) of the changing strength of opposing military forces in combat. This theory, expressed as a set of differential equations, describes the rate at which the strength of each party diminishes as the conflict continues. An example of the analogous process in our model is:

<img src="https://github.com/mpoulshock/QuantitativeRealism/blob/main/Supplementary%20Materials/Wiki%20Images/Law%20of%20Motion/Size%20plot%204.png" width="450" />

Axiom 3 says that agents tend to dissipate power. Any power that they don't use will decrease, in each time step, at a rate defined by the parameter λ, where λ<=1.

The variable x used above in the formalization of Axioms 1 and 2 represents the amount of power expended during an action: the percentage of power devoted to the action times the agent's size:

<img src="https://github.com/mpoulshock/QuantitativeRealism/blob/main/Supplementary%20Materials/Wiki%20Images/Law%20of%20Motion/Math3.jpg" width="125" />

where destructive actions are represented by negative values in the tactic matrix **T**, and m is either β, μ, or λ, as appropriate.

The equation for the law of motion uses matrix multiplication to update the sizes of all agents at once:

<img src="https://github.com/mpoulshock/QuantitativeRealism/blob/main/Supplementary%20Materials/Wiki%20Images/Law%20of%20Motion/Math4.jpg" width="175" />

The ∘ operator is the Hadamard product (element-wise matrix multiplication) and **M** is a multiplier matrix defined as:

<img src="https://github.com/mpoulshock/QuantitativeRealism/blob/main/Supplementary%20Materials/Wiki%20Images/Law%20of%20Motion/Math5.jpg" width="175" />

To make **M** a bit more concrete, here's a ternary tactic matrix and its associated multiplier matrix when β=2 and μ=3:

<img src="https://github.com/mpoulshock/QuantitativeRealism/blob/main/Supplementary%20Materials/Wiki%20Images/Law%20of%20Motion/T%20and%20M.png" width="400" />

One thing is not explicit in the law of motion equation above: When an agent dies, its power cannot be less than 0. The existence of negative sizes, besides being meaningless, would cause subsequent update operations to behave counterintuitively. Any negative sizes that result from the law of motion must be set to 0. Though this operation is not stated above, it is clear in the code below.

One way to implement the law of motion in code is: 

```
UpdateS[s_, T_] := Ramp[(T*M[T]).s]
```

The `Ramp` function here prevents agent sizes from becoming negative. The multiplier matrix **M** is determined by:

```
M[T_] := Table[Which[i == j, λ, T[[i, j]] >= 0, β, True, μ], {i, Length[T]}, {j, Length[T]}]
```

The law of motion can be simulated over a number of time steps by applying it iteratively to an initial power structure:

```
Simulate[s_, T_, t_] := Nest[UpdateS[#, T] &, s, t]
```

The function above returns a size vector representing the strengths of the agents at time t.

Note that the implementation shown here has been simplified for didactic purposes. A more optimized version capable of handing edge cases is available in the Appendix.

___

Next page: [[Physical Distance]]