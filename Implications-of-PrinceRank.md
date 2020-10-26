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

When there are only two actors in a power structure, what relationships are preferred as a function of their relative sizes?

When the two agents are approximately equal in strength and ternary tactics are used, PrinceRank shows that the agents have an incentive to cooperate with each other:

[image]

As indicated by the three possible relationships above \[LongDash] positive, neutral, and negative \[LongDash] both agents' PrinceRanks are maximized when they cooperate.

On the other hand, when there is a slight size difference between the two agents, the larger entity has an incentive to attack as a way to keep its rival at bay and dominate it while it can:

[image]

Here one cannot help but be reminded of Machiavelli's repeated injunctions that power politics requires the destruction of rivals before they are able to present a danger.

When there is a significant size difference between the two entities and the weaker one is no longer considered a threat, going to war is not worth the expense to the stronger agent, and neutrality appears to be the preferred option: 

[image]

This last example gives the impression that a large agent and a much smaller one will not engage with each other, a conclusion that would appear to be in tension with the incentives noted above regarding hierarchy formation. The reason for the apparent inconsistency is that the scenario above uses ternary tactics, which are not sensitive enough to contemplate small allocations of power when there are only two agents. With more agents, the large agent can subdivide its outgoing allocation among numerous recipients. Here, however, if the agents were allocating 10% of their power to the other party, the large agent's allocation could increase the size of the smaller agent significantly, making it a threat.

In a more nuanced, non-ternary set up, the stronger party could allocate a smaller amount of power, in which case a cooperative protectorate-tributary relationship can then be in both agents' interests:

[image]

As shown above, when continuous tactics are considered by agents with very different sizes, under certain conditions exchange is the preferred option, not neutrality as was the case with ternary tactics. So the incentive structure of PrinceRank does support hierarchy formation when there are only two agents, even if it's not apparent when ternary tactics are used.

The bilateral incentives discussed in this section allow quantitative realism to model the phenomenon that some international relations scholars call the _Thucydides Trap_. This is the observation that a rising power presents a threat to an established power, which in turn feels pressure to attack, as was the case at the outset of the Peloponnesian War. As noted by Thucydides, who chronicled and interpreted that war, "What made war inevitable was the growth of Athenian power and the fear which this caused in Sparta," although scholars debate whether Thucydides actually meant "inevitable" or something more nuanced.

We can model a Thucydides Trap as a sequence like this:

[image]

As the rising power (left) starts to grow (t=1,2,3), the established power's PrinceRank turns green, reflecting its mounting displeasure. At some point (t=4), the rising power is considered a genuine threat, and the established power attacks it while it can still dominate it. Both parties are reduced by the conflict (t=5), until the established power regains a comfortable size difference, at which point it ceases the attack. A tributary relationship may very well form in the aftermath of this conflict.

The Peloponnesian War was obviously much more complex than this, involving numerous parties, many years of combat, and a variety of plot twists that made the result far from inevitable. Nonetheless, in the end, the upstart Athenian Empire was destroyed. I model aspects of that war and the related Greek-Persian conflict in Chapter 8.

The incentive structure described above aligns with certain interpretations of political realism, such as that of Henry Kissinger. In his masterwork Diplomacy, Kissinger asserts that two types of international systems are possible: a universal empire based upon a dominant state, and a balance of power system in which states form coalitions to counterbalance against potentially dominant or aggressive states. Quantitative realism, via PrinceRank, provides a basis for both types of systems. First, it shows that states with large power differences have incentives to form tributary relations and, by extension, imperial structures. Second, it posits that entities that are relatively equal in power have disincentives to fight with each other and that entities with slight size differences have incentives to fight. Here a single entity is interpreted as representing a coalition of allied states acting in concert. So, in this sense, PrinceRank is in accord with Kissinger-style realism, and actually goes further by providing a theoretical foundation for it. 

We can crudely summarize the bilateral preferences described above as: generally engage in positive exchange, but cut down potential rivals. We have seen some initial evidence that, at the level of large-scale power structures such as empires and nation states, this is this a reasonable first approximation of macro-historical patterns.

# Triadic Structures

What about three-agent (triadic) ternary power structures? How would an agent order them according to PrinceRank? Let's consider all triadic ternary structures in which all agents have the same size. There are 18 such scenarios that are unique from a focal agent's perspective. When we sort these by PrinceRank, there is a fair amount of variation in the ordering that results from the parameters chosen. However, the most preferred and least preferred structures tend to remain in the same general place in the list, regardless of the parameter choices. Here are four of the most preferred structures:

[image]

The first scenario is the _schadenfreude_ structure, in which the focal agent takes numerical pleasure in the suffering that the other agents are inflicting upon each other. Their conflict is causing the focal agent's PrinceRank to increase. Some realists call this pattern bloodletting, which is when a state happily watches two rivals weaken each other. We've seen the second, hub-and-spoke structure before; it's every agent's fantasy. The third scenario is a composite: the focal agent has allies who are helping it grow, but the allies are weakening each other. In the fourth, the focal agent has an ally, resulting in growth.

Now let's look at the triadic structures that tend to be among the least preferred, using the same parameters:

[image]

What these power structures have in common is that the focal agent is being attacked, sometimes by two agents and sometimes when the other agents have formed an alliance.

These examples align fairly well with intuition. In the most preferred scenarios, the focal agent is not being attacked, there are no rivals in a position to surpass it, and it is poised to grow in absolute terms. In the least preferred structures, the focal agent is the object of violence, including by hostile alliances.

Here are all 18 triadic, ternary structures (with symmetries eliminated), ordered by the focal agent's PrinceRank, along with the parameters used:

[image]

The ordering is most sensitive to changes in \[Alpha] and \[Delta]. For example, if we raise those two parameters, we see the focal agent's preferences shift slightly in favor of structures that will give it real growth:

[image]

The power structures above all have the same size. Here's how PrinceRank is assessed in a selection of triadic, ternary power structures with randomly generated agent sizes:

[image]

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