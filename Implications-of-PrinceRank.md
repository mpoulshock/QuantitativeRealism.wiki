In this section, we explore some of the implications of the PrinceRank metric.

# Structural Ideals

What would an agent's ideal world would be like according to PrinceRank? That is, if an agent could structure the relations of a system of equally-sized agents however it wished, what would that power structure be? When we explore possible continuous tactic matrices and select the one that gives an agent the highest PrinceRank, we get something like this:

[image]

The focal agent's ideal arrangement is for every agent in the system to be giving it constructive power, and for it to be reciprocating to some lesser degree. This pattern is reminiscent of imperial systems and their tributary states, and of hierarchical relationships more generally. Historically, weak nations often paid tribute to a strong one, which in turn protected the weak from attack. This type of power relationship has been known to exist since the dawn of recorded history and even though it doesn't exist in the same formal sense in modern international relations, it is still the case that less powerful political entities often provide a disproportionate volume of benefits to more powerful ones, who seek to prevent the disruption of that flow of benefits. These tributary links form the backbone of hierarchical power structures.

The figure above is not saying that this is a preferential arrangement for the three tributary agents; we'll need to build more tools before we can see how they would respond to this situation. But from the focal agent's perspective, it makes sense that this is what they would want. And if this kind of hub-and-spoke structure above is every agent's fantasy, we would expect that when they have the ability to shape networks, they would try to impose this topology upon it.

What is considered optimal in an agent's ideal power structure depends on the specific parameter values used, particularly δ and α. When an agent is shortsighted (low δ) or not interested in absolute growth (low α), then its ideal structure is just to receive constructive power from every other agent and not reciprocate anything in return. In contrast, forward-thinking agents reciprocate in order to create a positive feedback loop of mutual growth, albeit one based upon unequal exchange so that they grow at a faster rate than their minions.

The usefulness of PrinceRank is not immediately obvious if one is focused on asymmetric tactics like this one, which is similar to the focal agent's ideal state:

[image]

In the diagram above, two agents are allocating constructive power at a focal agent who is not reciprocating. While the focal agent is clearly in a strong position at this particular moment, that good fortune is unlikely to persist because the other agents are not going to keep giving away their power without getting something in return. This seemed to me like a flaw in PrinceRank: it should not rate the focal agent's position so highly, because the assumption that no one will change their tactics over future time steps is clearly tenuous here.

One has to correct such asymmetries before applying PrinceRank, and this can be done with the `SymmetrizeTernaryT` function. When symmetrizing the tactics used by a pair of agents, one takes the lower of the two tactical values. For example, using ternary, if one agent is giving constructive power (+1) and the other agent is neutral (0), the symmetrized relationship becomes neutral (0); if one agent is attacking (-1) and the other is neutral, the symmetrized relationship becomes a mutual conflict (-1); etc. Symmetrizing the power structure above and then computing PrinceRank, one now gets:

[image]

which seems like a much sounder appraisal of the situation at hand. For this reason, the discussion below focuses primarily on ternary tactics, which are implicitly symmetrized.

# Pairwise Preferences

# Triadic Structures

# Hierarchy

# Maintaining Hierarchy

# Rebellion

# Divide and Rule

# Competing Alliances

# Latent Tension

# Unity under Threat

# Other Notable Characteristics



___

Next page: [[Legal Moves]]