## Description

In quantitative realism, the power struggles in the model are over nothing more than power itself. In the real world, however, power struggles are often waged over the control of scarce resources. A resource could be many things, including: land, oil, rare earth minerals, food, and water. Here we show how the basic model can be extended to include resources that can be disputed and possessed.

A very simple way to add resources to a power structure is to treat them as nodes that give a certain amount of power to whichever agents exclusively possess them.

<img src="https://github.com/mpoulshock/QuantitativeRealism/blob/main/Supplementary%20Materials/Wiki%20Images/Law%20of%20Motion/Resource%20PS%201.png" width="200" />

In the power structure above, agents are shown in gray and resources in purple. At every time step, each of the resource nodes give power to the agent who possesses it. Agents that possess resources will tend to grow at a faster rate than those that don't. 

This model extends the abstraction of power to encompass the benefits given off by resources: a resource is simply a source of power. In the real world, these sources might be of varying types; but in the model, they are abstracted into a single fluid-like substance.

With resource nodes introduced into a power structure, how is it decided which agent will get access to each resource? There are a variety of rules we could come up with to govern this competitive process. A simple one is: 

> An agent is awarded with possession of a resource if the agent **currently possesses the resource and continues to claim it, or is the sole claimant of the resource**. 

This rule gives a right of continued possession to whichever agent already has a resource, and any resource that is claimed by only one agent goes to that agent. 

The rule implies that when two agents both want to control a resource, two scenarios are possible: First, if one of them already possesses it, the other one has to create incentives for the owner to give up possession. Second, if neither of them own it, they have to fight it out until one of them gives up their claim. Again, other rules are possible, but this seems minimalistic in terms of both the assumptions it makes and the data structures it requires.

## Formal Representation

To implement this rule, we need to add three data objects to a power structure: a resource vector, a possession matrix, and a contention matrix.

A **resource vector r** indicates the amount of power given off by each resource to the possessor at each time step. For example, a vector of four resources might be: `r = {0.029, 0.15, 0.03, 0.041}`. Given this resource vector, whichever agent possesses resource #1 will get 0.029 units of power at every time step.

A **possession matrix P** keeps track of which agents possess which resources. Each row in the possession matrix corresponds to an agent, indicating with a 1 or 0 which resources that agent controls. (Note that this is a different convention from that used in tactic matrices, in which each column is an agent's tactic vector.) For example, in the possession matrix shown below, agent #1 possesses resources 1 and 4 (highlighted in orange):

<img src="https://github.com/mpoulshock/QuantitativeRealism/blob/main/Supplementary%20Materials/Wiki%20Images/Law%20of%20Motion/Possession%20matrix.png" width="115" />

A **contention matrix C** tracks which agents have a claim over which resources. Like the possession matrix, each row represents an agent, and each column represents a resource. A 1 indicates that a particular agent claims that resource; a 0 indicates no claim. In the example below, agents #2 and #3 both have claims over resource 2 (highlighted in orange):

<img src="https://github.com/mpoulshock/QuantitativeRealism/blob/main/Supplementary%20Materials/Wiki%20Images/Law%20of%20Motion/Contention%20matrix.png" width="115" />

The resource vector, possession matrix, and contention matrix can then be appended to a power structure object. For instance, here's a power structure with three agents and two resources:

<img src="https://github.com/mpoulshock/QuantitativeRealism/blob/main/Supplementary%20Materials/Wiki%20Images/Law%20of%20Motion/Resource%20PS%20pretty.png" width="500" />

Given this extended power structure, when the law of motion is applied, two things need to happen. First, the possession matrix needs to be updated by applying the possession rule above. Second, the law of motion needs to take into account the power emitted by each of the resources. We'll illustrate each of these in turn.

To update the possession matrix, we need to know who currently possesses what, and who is staking a claim on what. The following function applies the possession rule described above:

```
UpdateP[P_, C_] := MapThread[Max, {P*C, MapTransposed[If[#.# > 1, 0 #, #] &, C]}, 2]
```

Though it's a bit terse, this code awards each resource to whichever agent is the sole claimant, or to whichever one possesses it and continues to claim it. For example, applying the `UpdateP` function to the sample possession and contention matrices above returns:

<img src="https://github.com/mpoulshock/QuantitativeRealism/blob/main/Supplementary%20Materials/Wiki%20Images/Law%20of%20Motion/UpdateP.png" width="450" />

Resource 1 (highlighted in orange) is both possessed and claimed by agent #1, so agent #1 gets to keep it. Resource 4 (highlighted in green) is claimed by agent #2 and possessed by agent #1, who doesn't want to claim it; so it is awarded to agent #2.

Now we can consider the second update process: updating the size vector in light of both the standard law of motion and the additive power given off by the resources:

```
UpdateS[s_, T_, r_, P_, C_] := UpdateS[s, T] + UpdateP[P, C].r
```

This function generalizes `UpdateS` by taking into account resource possession. After computing the ordinary law of motion, it then allocates resource power to whoever possesses those resources.

Everything just mentioned is an extension of the law of motion. Along with it, at every time step, agents still need to craft their foreign policies, which would now include a claim vector indicating which resources they want to make claims upon.


___

Next page: [[Foreign Policy Formation]]