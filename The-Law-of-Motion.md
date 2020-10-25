The relationships in a power structure determine how the sizes of the agents change over time. Constructive relationships cause the agents to grow; destructive ones cause them to shrink. As power flows around the network, some agents rise in strength and other agents weaken. This process is depicted visually below, acting over four time steps:

[image]

In the figure above, two of the agents are cooperating, and getting stronger over time as a result. The other two agents are attacking each other, and getting weaker as a result of their conflict.

This process is called the **law of motion**, and it describes what happens when power flows through the network. 

The law of motion tells us how the power of agents evolves in time as a result of transactions among the agents. Its significance is that it allows us to calculate and visualize the systemic effects of individual agents' tactics, playing them out over time. Viewing a few examples should start to convince you that the law of motion captures something intuitive and important about power. For instance, below a hegemonic agent at the hub of a network gets stronger over time:

[image]

Conversely, here's how the sizes of the agents would change during a rebellion:

[image]

Scenarios often involve combinations of positive and negative relationships that are intertwined with each other, such as this one:

[image]

The law of motion operates upon the entire network of a power structure. Its effects on any given agent are not based solely upon the agents with whom it is immediately interacting. Agents in other parts of the network can also affect an agent's fate. Power sloshes around like a fluid, enlarging some agents who become beneficiaries to their downstream clients, and weakening other agents due to conflicts occurring in remote corners of the graph. Everyone's destinies are interconnected, and while it's not always obvious from looking at a power structure how any given agent will fare, the process is deterministic and predictable.

To illustrate that point, consider the power structure below left:

[image]

The plot on the right shows how the sizes of the agents in this power structure change over 20 time steps, according to the law of motion. Looking at similar size plots from randomly generated, five-agent power structures, we observe that power can move around a network quite dynamically:

[image]

Where there are reversals of fortune \[LongDash] agents growing and then shrinking, or vice versa \[LongDash] it is due to the fact that agents are affected by indirect connections with other agents. Agents several degrees of separation away can affect an agent's growth rate, such as when one's ally is attacked by a  third party:

[image]

Another phenomenon to note, one that is a consequence of Axiom 2, is that even if an agent were to launch a unilateral attack, it would still lose power:

[image]

The attack itself expends power, so the attacking agent shrinks, albeit at a slower rate than the agent being attacked.

Now that we have some intuition for how the law of motion works, let's look at the mathematical derivation and see how it can be implemented in code.

The formula for the law of motion follows directly, and trivially, from the first three axioms. Axiom 1 says that a constructive action is a transfer of power from one agent that increases the power of another agent. If agent #1 engages in a constructive action, of magnitude x, with agent #2, then agent #1's power decreases by x and agent #2's power increases by at least x. The resulting changes to the agents' sizes can be represented as:

[math]

where the parameter \[Beta] quantifies the magnitude of agent #2's increase. As noted in Chapter 4, because constructive action increases the other agent's power by more than the amount expended, \[Beta] > 1.

Axiom 2 says that a destructive action is a transfer of power from one agent that decreases the power of another agent. So if agent #1 acts destructively towards agent #2 with a magnitude of x, then agent #1's power decreases by x and agent #2's power decreases by at least x. These changes in size can be expressed as:

[math]

where the parameter \[Mu] quantifies the magnitude of agent #2's decrease. Because destructive action has a greater impact than constructive action, \[Mu] > \[Beta]. 

Note that the law of motion for destructive action is similar to Frederick Lanchester's law of the changing strength of opposing military forces in combat [CITE Wikipedia]. This theory, expressed as a set of differential equations, describes the rate at which the strength of each party diminishes as the conflict continues. An example of the analogous process in our model is:

[image]

Axiom 3 says that agents tend to dissipate power. Any power that they don't use will decrease, in each time step, at a rate defined by the parameter \[Lambda], where \[Lambda] <= 1.

The variable x used above in the formalization of Axioms 1 and 2 represents the amount of power expended during an action: the percentage of power devoted to the action times the agent's size:

[math]

where destructive actions are represented by negative values in the tactic matrix T, and m is either \[Beta], \[Mu], or \[Lambda], as appropriate.

The equation for the law of motion uses matrix multiplication to update the sizes of all agents at once:

[math]

The \[SmallCircle] operator is the Hadamard product (element-wise matrix multiplication) and M is a multiplier matrix defined as:

[math]

To make M a bit more concrete, here's a ternary tactic matrix and its associated multiplier matrix when \[Beta]=2 and \[Mu]=3:

[image]

One thing is not explicit in the law of motion equation above: When an agent dies, its power cannot be less than 0. The existence of negative sizes, besides being meaningless, would cause subsequent update operations to behave counterintuitively. Any negative sizes that result from the law of motion must be set to 0. Though this operation is not stated above, it is clear in the code below.

One way to implement the law of motion in code is: 

```
UpdateS[s_, T_] := Ramp[(T*M[T]).s]
```

The Ramp function here prevents agent sizes from becoming negative. The multiplier matrix M is determined by:

```
M[T_] := Table[
  Which[i == j, \[Lambda], T[[i, j]] >= 0, \[Beta], True, \[Mu]], {i, 
   Length[T]}, {j, Length[T]}]
```

The law of motion can be simulated over a number of time steps by applying it iteratively to an initial power structure:

```
Simulate[s_, T_, t_] := Nest[UpdateS[#, T] &, s, t]
```

The function above returns a size vector representing the strengths of the agents at time t.

Note that the implementation shown here has been simplified for didactic purposes. A more optimized version capable of handing edge cases is available in the Appendix.

___

Next page: [[Physical Distance]]