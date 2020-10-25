Power structures are not static in time. There are two processes at work that cause them to evolve. The first is that the relationships among the agents cause power to be transferred, and these transfers affect the strengths of the other agents. The second process is that agents are continually altering their relationships to respond to the state of the power structure, in a ceaseless quest to improve their position within it. Because one process works at the level of graph vertices and the other at the level of edges, we group the axioms accordingly.

There are seven principles that describe how power structures change over time. Six of these principles are fundamental assumptions, or axioms. One of the principles is a shortcut assumption, or heuristic, that we make for convenience. There are model parameters associated with the axioms that allow us to be precise about the degree to which the axioms have their specified effect. The parameters allow the qualitative statements in the axioms to be quantified.

# Principles of Vertex Change

## Axiom 1: Effect of constructive action

Constructive action is an expenditure of power that increases the power of another agent by more than the amount expended. Constructive action among states might entail trading goods or services, forming a military alliance, supporting an ally with troops and weapons, paying tribute, providing disaster relief, engaging in cultural exchange, or giving other forms of assistance. As a result of a constructive action, the acting agent loses power and the receiving agent gains power. For instance, in a transfer of one unit of constructive power, the acting agent will lose one unit and the receiving agent will gain more than one unit. When agents cooperate by reciprocating constructive exchanges, they make each other more powerful, with each becoming better off than they were before the exchange.

When one agent allocates a positive amount of power to another, the amount received by the other agent is increased by a factor of \[Beta], where \[Beta] > 1. The parameter \[Beta], also called the constructive multiplier, reflects the idea that, regardless of what has been given, it has more value to the recipient than it did to the giver. When one agent forms a positive relationship with another by directing constructive power, the receiving agent becomes stronger. If one agent has taken a unit of its own power and given it to another agent, the receiving agent ends up with slightly more than one unit of power, due to the application of an imaginary interest rate, \[Beta], that makes power more valuable to the recipient than to the donor. 

This may seem arbitrary, but the effect is that when two agents both cooperate by acting constructively towards each other, they both increase slightly in strength as a result of the cooperation. Take the example of a sale of oil between two countries. We can assume that to the purchaser, the oil was more valuable than the money it paid, otherwise it wouldn't have purchased it. Likewise, the money must have been more valuable to the seller than the oil was, or else it wouldn't have put the oil on the market. The transaction served to increase the well-being of both parties. In the case of economic transactions, this increase is a manifestation of the division of labor and the benefits of exchange, and similar justifications can be put forward for other types of transactions. Power is not zero sum: agents can work together to create more of it, with constructive actions building upon each other in a kind of compound interest. The benevolence multiplier allows agents in the model to achieve mutual benefit (growth in power) by cooperating with each other. Power used towards benevolence is expressed as a positive number.

## Axiom 2: Effect of destructive action

Axiom 2: Effect of destructive action. Destructive action is an expenditure of power that decreases the power of another agent, with more impact than constructive action. Destructive action entails the use of violence or the imposition of unwanted consequences. It includes actions like military assault, siege, bombardment, killing, destruction of property and infrastructure, and terrorism. Both the acting agent and the receiving agent lose power as a result of destructive action. Since it is easier to harm another agent than to help them, and easier to destroy value than it is to create it, destructive action has a greater impact than constructive action. For example, it costs much less to raze a city than it does to build (or rebuild) it, and it's much easier to harm someone than to help them to the same degree. When a unit of destructive power is transferred, the acting agent loses one unit and the receiving agent loses more than they would have gained had the transfer been constructive.

Destructive action destroys power.  Like constructive action, it is subject to a multiplier, \[Micro], the destructive multiplier, such that \[Micro] > \[Beta]. That is, when an agent uses power negatively, for every unit of power it expends, it causes a reduction in the recipient's power by \[Micro]. Power used towards malevolence is expressed as a negative number.

Axiom 2 is essentially a statement about entropy and the ease with which states of disorder can be reached, as compared to the amount of effort required to create or impose order. Accordingly, one unit of destructive power reduces the recipient's power by more than the same amount of constructive power would increase it.

## Axiom 3: Dissipation of unused power

Axiom 3: Dissipation of unused power. Agents tend to dissipate power and become weak. They need to consume some baseline amount of constructive power to survive, and if they don't, they will eventually perish. When power is not in motion, it is subject to a kind of depreciation. The amount of depreciation is governed by the parameter \[Lambda], such that \[Lambda] <= 1. 

Agents can't interact with no one and expect their power level to stay the same forever, for under such circumstances it will slowly deplete. This process happens to agents regardless of whether they're individuals, corporations, or nation states. If there's an ultimate scientific justification for it, it is also probably rooted in tendency for entropy to increase. The assumption that power tends to dissipate creates an existential gradient that forces agents to cooperate with each other to survive.

This axiom is rooted more in aesthetics than necessity. Simply put, it seems like it should be the case. For example, if a trading nation were to suddenly disconnect from the rest of the international trade network, we would expect it to undergo a sudden and severe economic contraction. That's the effect that this axiom models. However, in the practical simulations that we run, it tends to have little impact on the outcome. For this reason, I take a relaxed approach and allow \[Lambda] to be equal to 1, even though doing so undercuts the rationale for this axiom.

# Principles of Edge Change

## Axiom 4: Pursuit of absolute and relative power

Agents prefer other agents to be relatively weak. They are preoccupied with how much power other agents have. They want to be relatively powerful while keeping others relatively powerless. Moreover, given the choice, agents would prefer that their competition be weak and divided, rather than strong and united. For example, an agent would generally prefer five competitors with one unit of power each to one competitor with five units of power. At the same time, agents want to become more powerful in absolute terms, meaning that they want the amount of power they have to go up, rather than to decrease or remain constant.

In Chapter 5, I offer a utility function that quantifies an agent's preference, taking into account the absolute and relative sizes of the agents. As I'll describe in that section, the parameter \[Alpha] controls the importance of absolute versus relative power.

## Axiom 5: Social inertia

It cannot be the case that agents are free to choose whatever tactics they like. In the real world, the past, or more specifically the present, binds their options. For example, a country could not one day suddenly alter its entire foreign policy. Processes like trade agreements, peace talks, mergers and acquisitions, and divorces all take time, because social relationships have a kind of stickiness that resists rapid change. This phenomenon is called social inertia [CITE: Wikipedia 2016], and it makes it less likely that agents will be able to effect dramatic tactical changes.

The parameter rho is used to express the degree of social inertia present in a power structure. I will discuss it in Chapter 5.

## Axiom 6: Ongoing interaction

Agents engage in ongoing interaction. They do not interact merely one time. Nor do they necessarily know how long the interaction will continue, but they expect to continue interacting with each other in the future.

The ongoing interaction of the agents is not controlled by a parameter per se, but is instead represented by time t. For practical purposes, we model t using discrete, as opposed to continuous, time. This means that the model proceeds in time steps, and the other parameters together control how much activity can occur at each step. For example, we could configure the parameters such that a lot of power is transferred at each time step, or an incremental amount. This might correspond to the system changing every decade or every year, respectively. Such decisions are not merely about the "speed" at which events in the simulation unfold. They may yield qualitatively different results. Ultimately, parameters must be chosen so as to give rise to intuitive behavior that corresponds with the real world phenomena being modeled.

It is theoretically possible to devise a continuous-time model of quantitative realism, replacing the difference equations below with differential equations. However, for computational purposes, discrete time models are easier to manage and that is what I describe and use here.

## Heuristic 1: Reciprocity

Though agents could behave asymmetrically towards each other, with one engaging in a constructive action and the other engaging in a destructive one, such asymmetrical actions are likely to be short-lived. A constructive action will likely only be continued if it is reciprocated, and an agent who is attacked will tend to attack back [Axelrod 1984]. So relationships are presumed to be reciprocal. This means that agent actions towards each other have the same polarity, even if each agent does not necessarily allocate the same amount of power. To resolve cases in which agents cannot agree on a relationship, this axiom assumes that one agent can start a conflict unilaterally, whereas cooperation requires mutual consent.

There is no parameter associated with the reciprocity axiom. This may suggest that this axiom is not actually fundamental, and that it can instead be derived from the other axioms. I will return to this topic when I discuss how agent moves are determined based on algorithms that drive the model.

# Relation of the Axioms to Political Realism

Consolidating, here are the principles and their associated parameters:

* A1. Effect of constructive action (\[Beta] > 1)
* A2. Effect of destructive action (\[Micro] > \[Beta])
* A3. Dissipation of unused power (\[Lambda] <= 1)
* A4. Pursuit of absolute and relative power (2 <= \[Alpha] <= 3)
* A5. Social inertia (0 < \[Sigma] < 1)
* A6. Ongoing interaction (0 < \[Delta] < 1)
* H1. Reciprocity

Though on the surface it might appear that these starting assumptions are a radical departure from realism as traditionally conceived, they can be interpreted as a generalization of those of traditional realism. The traditional assumptions that states have military capacity and interact under anarchy are, here, abstracted into the simple idea that agents can use their power to render each other powerless, and possibly even nonexistent. And in both paradigms, agents interact repeatedly and are assumed to take self-help action to promote their own survival in light of the current distribution of power. What this new formulation adds are the following: First, the conception of power is more general. It's not solely about destructive capacity and it's not zero sum: power can be created as a result of cooperation. Second, agents make tactical decisions based upon their interrelationships and not solely upon the distribution of power, as in traditional realism. Finally, agents' use of power has quantitative effects on other agents' power levels, causing the distribution of power to change in potentially measurable ways. Overall, this generalization allows quantifiable consequences to follow directly from the starting assumptions.

___

Next page: [[Data Structures]]