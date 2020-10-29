## Overview

In this section, we explore some of the implications of the PrinceRank metric:

* [What agents want most](https://github.com/mpoulshock/QuantitativeRealism/wiki/Implications-of-PrinceRank#structural-ideals)
* [Pairwise preferences](https://github.com/mpoulshock/QuantitativeRealism/wiki/Implications-of-PrinceRank#pairwise-preferences)
* [Preferences in triadic preferences](https://github.com/mpoulshock/QuantitativeRealism/wiki/Implications-of-PrinceRank#triadic-structures)
* [Hierarchy formation](https://github.com/mpoulshock/QuantitativeRealism/wiki/Implications-of-PrinceRank#hierarchy)
* [Hierarchy maintenance](https://github.com/mpoulshock/QuantitativeRealism/wiki/Implications-of-PrinceRank#maintaining-hierarchy)
* [Rebellion](https://github.com/mpoulshock/QuantitativeRealism/wiki/Implications-of-PrinceRank#rebellion)
* [Divide and rule](https://github.com/mpoulshock/QuantitativeRealism/wiki/Implications-of-PrinceRank#divide-and-rule)
* [Competing alliances](https://github.com/mpoulshock/QuantitativeRealism/wiki/Implications-of-PrinceRank#competing-alliances)
* [Latent tension](https://github.com/mpoulshock/QuantitativeRealism/wiki/Implications-of-PrinceRank#latent-tension)
* [Unity under threat](https://github.com/mpoulshock/QuantitativeRealism/wiki/Implications-of-PrinceRank#unity-under-threat)
* [Other notable characteristics](https://github.com/mpoulshock/QuantitativeRealism/wiki/Implications-of-PrinceRank#other-notable-characteristics)

## Structural Ideals

What would an agent's ideal world would be like according to PrinceRank? That is, if an agent could structure the relations of a system of equally-sized agents however it wished, what would that power structure be? When we explore possible continuous tactic matrices and select the one that gives an agent the highest PrinceRank, we get something like this:

<img src="https://github.com/mpoulshock/QuantitativeRealism/blob/main/Supplementary%20Materials/Wiki%20Images/Foreign%20Policy/IPR%20ideal.png" width="100" />

The focal agent's ideal arrangement is for every agent in the system to be giving it constructive power, and for it to be reciprocating to some lesser degree. This pattern is reminiscent of imperial systems and their tributary states, and of hierarchical relationships more generally. Historically, weak nations often paid tribute to a strong one, which in turn protected the weak from attack. This type of power relationship has been known to exist since the dawn of recorded history and even though it doesn't exist in the same formal sense in modern international relations, it is still the case that less powerful political entities often provide a disproportionate volume of benefits to more powerful ones, who seek to prevent the disruption of that flow of benefits. These tributary links form the backbone of hierarchical power structures.

The figure above is not saying that this is a preferential arrangement for the three tributary agents; we'll need to build more tools before we can see how they would respond to this situation. But from the focal agent's perspective, it makes sense that this is what they would want. And if this kind of hub-and-spoke structure above is every agent's fantasy, we would expect that when they have the ability to shape networks, they would try to impose this topology upon it.

What is considered optimal in an agent's ideal power structure depends on the specific parameter values used, particularly δ and α. When an agent is shortsighted (low δ) or not interested in absolute growth (low α), then its ideal structure is just to receive constructive power from every other agent and not reciprocate anything in return. In contrast, forward-thinking agents reciprocate in order to create a positive feedback loop of mutual growth, albeit one based upon unequal exchange so that they grow at a faster rate than their minions.

The usefulness of PrinceRank is not immediately obvious if one is focused on asymmetric tactics like this one, which is similar to the focal agent's ideal state:

<img src="https://github.com/mpoulshock/QuantitativeRealism/blob/main/Supplementary%20Materials/Wiki%20Images/Foreign%20Policy/IPR%20asymmetric.png" width="80" />

In the diagram above, two agents are allocating constructive power at a focal agent who is not reciprocating. While the focal agent is clearly in a strong position at this particular moment, that good fortune is unlikely to persist because the other agents are not going to keep giving away their power without getting something in return. This seemed to me like a flaw in PrinceRank: it should not rate the focal agent's position so highly, because the assumption that no one will change their tactics over future time steps is clearly tenuous here.

One has to correct such asymmetries before applying PrinceRank, and this can be done with the `SymmetrizeTernaryT` function. When symmetrizing the tactics used by a pair of agents, one takes the lower of the two tactical values. For example, using ternary, if one agent is giving constructive power (+1) and the other agent is neutral (0), the symmetrized relationship becomes neutral (0); if one agent is attacking (-1) and the other is neutral, the symmetrized relationship becomes a mutual conflict (-1); etc. Symmetrizing the power structure above and then computing PrinceRank, one now gets:

<img src="https://github.com/mpoulshock/QuantitativeRealism/blob/main/Supplementary%20Materials/Wiki%20Images/Foreign%20Policy/IPR%20symmetrized.png" width="80" />

which seems like a much sounder appraisal of the situation at hand. For this reason, the discussion below focuses primarily on ternary tactics, which are implicitly symmetrized.

## Pairwise Preferences

When there are only two actors in a power structure, what relationships are preferred as a function of their relative sizes?

When the two agents are approximately equal in strength and ternary tactics are used, PrinceRank shows that the agents have an incentive to cooperate with each other:

<img src="https://github.com/mpoulshock/QuantitativeRealism/blob/main/Supplementary%20Materials/Wiki%20Images/Foreign%20Policy/IPR%20pairwise%201.png" width="300" />

As indicated by the three possible relationships above — positive, neutral, and negative — both agents' PrinceRanks are maximized when they cooperate.

On the other hand, when there is a slight size difference between the two agents, the larger entity has an incentive to attack as a way to keep its rival at bay and dominate it while it can:

<img src="https://github.com/mpoulshock/QuantitativeRealism/blob/main/Supplementary%20Materials/Wiki%20Images/Foreign%20Policy/IPR%20pairwise%202.png" width="300" />

Here one cannot help but be reminded of Machiavelli's repeated injunctions that power politics requires the destruction of rivals before they are able to present a danger.

When there is a significant size difference between the two entities and the weaker one is no longer considered a threat, going to war is not worth the expense to the stronger agent, and neutrality appears to be the preferred option: 

<img src="https://github.com/mpoulshock/QuantitativeRealism/blob/main/Supplementary%20Materials/Wiki%20Images/Foreign%20Policy/IPR%20pairwise%203.png" width="300" />

This last example gives the impression that a large agent and a much smaller one will not engage with each other, a conclusion that would appear to be in tension with the incentives noted above regarding hierarchy formation. The reason for the apparent inconsistency is that the scenario above uses ternary tactics, which are not sensitive enough to contemplate small allocations of power when there are only two agents. With more agents, the large agent can subdivide its outgoing allocation among numerous recipients. Here, however, if the agents were allocating 10% of their power to the other party, the large agent's allocation could increase the size of the smaller agent significantly, making it a threat.

In a more nuanced, non-ternary set up, the stronger party could allocate a smaller amount of power, in which case a cooperative protectorate-tributary relationship can then be in both agents' interests:

<img src="https://github.com/mpoulshock/QuantitativeRealism/blob/main/Supplementary%20Materials/Wiki%20Images/Foreign%20Policy/IPR%20pairwise%204.png" width="400" />

As shown above, when continuous tactics are considered by agents with very different sizes, under certain conditions exchange is the preferred option, not neutrality as was the case with ternary tactics. So the incentive structure of PrinceRank does support hierarchy formation when there are only two agents, even if it's not apparent when ternary tactics are used.

The bilateral incentives discussed in this section allow quantitative realism to model the phenomenon that some international relations scholars call the _Thucydides Trap_. This is the observation that a rising power presents a threat to an established power, which in turn feels pressure to attack, as was the case at the outset of the Peloponnesian War. As noted by Thucydides, who chronicled and interpreted that war, "What made war inevitable was the growth of Athenian power and the fear which this caused in Sparta," although scholars debate whether Thucydides actually meant "inevitable" or something more nuanced.

We can model a Thucydides Trap as a sequence like this:

<img src="https://github.com/mpoulshock/QuantitativeRealism/blob/main/Supplementary%20Materials/Wiki%20Images/Foreign%20Policy/IPR%20Thucydides%20Trap.png" width="600" />

As the rising power (left) starts to grow (t=1,2,3), the established power's PrinceRank turns green, reflecting its mounting displeasure. At some point (t=4), the rising power is considered a genuine threat, and the established power attacks it while it can still dominate it. Both parties are reduced by the conflict (t=5), until the established power regains a comfortable size difference, at which point it ceases the attack. A tributary relationship may very well form in the aftermath of this conflict.

The Peloponnesian War was obviously much more complex than this, involving numerous parties, many years of combat, and a variety of plot twists that made the result far from inevitable. Nonetheless, in the end, the upstart Athenian Empire was destroyed. I model aspects of that war and the related Greek-Persian conflict in Chapter 8.

The incentive structure described above aligns with certain interpretations of political realism, such as that of Henry Kissinger. In his masterwork Diplomacy, Kissinger asserts that two types of international systems are possible: a universal empire based upon a dominant state, and a balance of power system in which states form coalitions to counterbalance against potentially dominant or aggressive states. Quantitative realism, via PrinceRank, provides a basis for both types of systems. First, it shows that states with large power differences have incentives to form tributary relations and, by extension, imperial structures. Second, it posits that entities that are relatively equal in power have disincentives to fight with each other and that entities with slight size differences have incentives to fight. Here a single entity is interpreted as representing a coalition of allied states acting in concert. So, in this sense, PrinceRank is in accord with Kissinger-style realism, and actually goes further by providing a theoretical foundation for it. 

We can crudely summarize the bilateral preferences described above as: generally engage in positive exchange, but cut down potential rivals. We have seen some initial evidence that, at the level of large-scale power structures such as empires and nation states, this is this a reasonable first approximation of macro-historical patterns.

## Triadic Structures

What about three-agent (triadic) ternary power structures? How would an agent order them according to PrinceRank? Let's consider all triadic ternary structures in which all agents have the same size. There are 18 such scenarios that are unique from a focal agent's perspective. When we sort these by PrinceRank, there is a fair amount of variation in the ordering that results from the parameters chosen. However, the most preferred and least preferred structures tend to remain in the same general place in the list, regardless of the parameter choices. Here are four of the most preferred structures:

<img src="https://github.com/mpoulshock/QuantitativeRealism/blob/main/Supplementary%20Materials/Wiki%20Images/Foreign%20Policy/IPR%20triadic%20best.png" width="350" />

The first scenario is the _schadenfreude_ structure, in which the focal agent takes numerical pleasure in the suffering that the other agents are inflicting upon each other. Their conflict is causing the focal agent's PrinceRank to increase. Some realists call this pattern bloodletting, which is when a state happily watches two rivals weaken each other. We've seen the second, hub-and-spoke structure before; it's every agent's fantasy. The third scenario is a composite: the focal agent has allies who are helping it grow, but the allies are weakening each other. In the fourth, the focal agent has an ally, resulting in growth.

Now let's look at the triadic structures that tend to be among the least preferred, using the same parameters:

<img src="https://github.com/mpoulshock/QuantitativeRealism/blob/main/Supplementary%20Materials/Wiki%20Images/Foreign%20Policy/IPR%20triadic%20worst.png" width="350" />

What these power structures have in common is that the focal agent is being attacked, sometimes by two agents and sometimes when the other agents have formed an alliance.

These examples align fairly well with intuition. In the most preferred scenarios, the focal agent is not being attacked, there are no rivals in a position to surpass it, and it is poised to grow in absolute terms. In the least preferred structures, the focal agent is the object of violence, including by hostile alliances.

Here are all 18 triadic, ternary structures (with symmetries eliminated), ordered by the focal agent's PrinceRank, along with the parameters used:

<img src="https://github.com/mpoulshock/QuantitativeRealism/blob/main/Supplementary%20Materials/Wiki%20Images/Foreign%20Policy/IPR%20triadic%20all%201.png" width="500" />

The ordering is most sensitive to changes in \[Alpha] and \[Delta]. For example, if we raise those two parameters, we see the focal agent's preferences shift slightly in favor of structures that will give it real growth:

<img src="https://github.com/mpoulshock/QuantitativeRealism/blob/main/Supplementary%20Materials/Wiki%20Images/Foreign%20Policy/IPR%20triadic%20all%202.png" width="500" />

The power structures above all have the same size. Here's how PrinceRank is assessed in a selection of triadic, ternary power structures with randomly generated agent sizes:

<img src="https://github.com/mpoulshock/QuantitativeRealism/blob/main/Supplementary%20Materials/Wiki%20Images/Foreign%20Policy/IPR%20triadic%20random.png" width="500" />

## Hierarchy

As is evident from an agent's ideal power structure and from the triadic preferences just shown, agents have strong affinities for hierarchy — specifically, hierarchies in which they are the hub. A full account of hierarchy formation will have to wait until the next chapter, when we analyze the dynamics of genuine game play. But even at this stage we can get a sense of how PrinceRank creates a gradient towards hierarchical structures.

Why do hierarchical and tributary relations form in the first place? When one agent is significantly more powerful than another, and the flow of mutual power balanced such that the stronger agent gets an even or disproportionate benefit out of the relationship, the stronger agent need not be threatened by the growth of the weaker one. From the perspective of the weaker agent, it's better to pay tribute than to be unaffiliated and unprotected, particularly when resistance to the hegemon is futile. Under such circumstances, a cooperative tributary relationship is preferable to both parties.

For example, the power structures below show two possible outcomes for the focal agent. It can join the hierarchy as a tributary state (left) or it can go it alone (right):

<img src="https://github.com/mpoulshock/QuantitativeRealism/blob/main/Supplementary%20Materials/Wiki%20Images/Foreign%20Policy/IPR%20hierarchy%20tributary.png" width="225" />

It is obviously in the hub (hegemonic) agent's interest for the focal agent to join. It is also in the focal agent's interest, as indicated by the slight increase in its PrinceRank. This is typical of the mutual incentives that lead to the creation of hierarchies.

Another, presumably related, structural factor that pushes systems towards hierarchies is that, all else being equal, a hierarchy maximizes the total PrinceRank in a system. Consider the following power structures, which all have the size vector `{1, 1, 1, 1, 1}`:

<img src="https://github.com/mpoulshock/QuantitativeRealism/blob/main/Supplementary%20Materials/Wiki%20Images/Foreign%20Policy/IPR%20hierarchy%20total%20juice.png" width="450" />

The hierarchy, far left, has the highest total PrinceRank out of the examples given. In my experimentation, I have yet to find an exception, although I cannot offer proof that this is universally true. I assume that the reason for this phenomenon is that a hub agent is rewarded with so much PrinceRank that it carries the total to an extreme. Regardless, if PrinceRank is equated with well-being, then a hierarchical structure is the topology that maximize's the population's well-being — setting aside the question of whether that well-being is distributed equitably, which it clearly is not.

## Maintaining Hierarchy

Since at least Machiavelli, one strand of realist thought has concerned itself with the maintenance of hierarchy. The idea is that a hegemonic agent at the epicenter of a hierarchy must be vigilant about maintaining its position against possible rivals, and it must discipline coalition members in order to maintain supremacy. As PrinceRank indicates, hub agents don't like when their tributary states are attacked by third parties:

<img src="https://github.com/mpoulshock/QuantitativeRealism/blob/main/Supplementary%20Materials/Wiki%20Images/Foreign%20Policy/IPR%20hierarchy%20third%20party.png" width="225" />

As shown above, the hegemon's PrinceRank decreases in the scenario on the right, in which one of its sources of power is being diminished. This aligns with our natural expectations.

Under some circumstances, PrinceRank suggests that it is in a hegemon's interest to defend its tributary states against this kind of attack. Imagine that the focal agent has to choose among the following three scenarios:

<img src="https://github.com/mpoulshock/QuantitativeRealism/blob/main/Supplementary%20Materials/Wiki%20Images/Foreign%20Policy/IPR%20hierarchy%20defense%20of%20ally.png" width="300" />

The focal agent does best when attacking the bottom agent, which is attacking the focal agent's ally. However, I do not want to create the impression that this kind of retaliation is reflexive or even common. It is a complicated topic that we'll revisit in the next chapter on dynamic behavior, as these situations require the parties to play out the game tree and foresee the consequences of their potential actions.
Not only does PrinceRank sometimes show an incentive for a powerful state to protect its tributaries, it can also highlight incentives for tributary states to join in the powerful state's campaigns against third parties. For example, in the sequence below, at the first time step, agents #1 and #2 are aligned but they have conflicting policies towards agent #3. At the next time step, agent #2 is faced with a choice: continue its alliance with #3 and lose support from #1 (t=2a), or harmonize its foreign policy with agent #1 (t=2b).

<img src="https://github.com/mpoulshock/QuantitativeRealism/blob/main/Supplementary%20Materials/Wiki%20Images/Foreign%20Policy/IPR%20hierarchy%20help%20hegemon.png" width="350" />

PrinceRank shows that agent #1's threat of time branch 2a has the potential to coerce agent #2 into time branch 2b.

The above examples suggest that, under certain conditions, tributary relations can create a kind of mutual defense arrangement in which a strong state defends a weak one to protect its supply of power, and the weak acts as a mercenary to the strong. Again, we will form a more comprehensive view of such dynamics in the next chapter. The point here is that PrinceRank sheds light on the mechanics of hierarchy maintenance, and more generally that it can be used as a way for agents to explore alternative courses of action.

Given a hub-and-spoke structure dominated by a powerful agent (below left), two general challenges present themselves to the leader: coalition members fighting with each other (below center) and coalition members colluding with each other (below right). 

<img src="https://github.com/mpoulshock/QuantitativeRealism/blob/main/Supplementary%20Materials/Wiki%20Images/Foreign%20Policy/IPR%20hierarchy%20collusion.png" width="325" />

Infighting is a problem because it drains the system of constructive power that would otherwise enrich the hegemon, and collusion is a problem because it threatens the hegemon with the rise of an alternate power center. PrinceRank shows that such behavior is generally displeasing to hegemonic agents, as indicated by the focal agent's color shift above.

The hegemon facing infighting or collusion will have to apply carrots and sticks to correct these situations, such as by temporarily withholding support from the offending parties or by inflicting punishment. On the other hand, a hegemon may not mind infighting if it serves to weaken potential rivals, as shown here:

<img src="https://github.com/mpoulshock/QuantitativeRealism/blob/main/Supplementary%20Materials/Wiki%20Images/Foreign%20Policy/IPR%20hierarchy%20infighting.png" width="200" />

The focal agent's PrinceRank is slightly higher in the structure on the right, where the infighting is occurring.

## Rebellion

The desire to rebel against a power structure, and the converse desire of powerful agents to resist disturbance, forms a theme that permeates all of history. The representation of those desires in the context of quantitative realism is straightforward, and PrinceRank reflects the kinds of incentives that one would naturally expect to see.

Consider the sequence below. The canonical starting point is a hub dominated by a powerful agent (t=1). Rebellions are only successful when a critical mass of agents act in concert to overthrow the powerful, and the subsequent time steps show how the preferences of the various parties change as more agents participate in the revolt. The PrinceRank of the focal (hub) agent plummets as more agents join the fray (t=2, 3, 4).

<img src="https://github.com/mpoulshock/QuantitativeRealism/blob/main/Supplementary%20Materials/Wiki%20Images/Foreign%20Policy/IPR%20rebellion%201.png" width="400" />

PrinceRank also reflects the preference of agents to free ride on other's aggression. For example, the PrinceRank of those who don't rebel at t=3 is higher than it would be if no one had rebelled at all (t=1), though this is not distinguishable in the diagrams. Those non-rebelling agents reap the benefits of the fight without incurring any of its costs. Moreover, the PrinceRank of those who do rebel is generally lower than it would have been had they not rebelled at all, reflecting the reality that there's a cost to rebelling. Part of the calculus of revolution is for agents to determine whether those short-term costs are worth taking in light of the probability of overall success.

The PrinceRank of a rebel goes up when more agents rebel along with it, because the hegemon then has to fight on multiple fronts and weakens more quickly. In the examples above, the largest rebel benefits the most when everyone rebels. Not only is its PrinceRank higher than that of all the other agents (above, at t=4), including the soon-to-be former hegemon, it is also higher than it was in the original, hierarchical power structure. This "beta" agent is the only one who would ultimately prefer a full rebellion.

PrinceRank shows that rebels sometimes have an incentive to cooperate with each other. For example, even though one can't discern it in the image below, the smaller agents have incentives to support the beta agent as a counterbalance to the hegemon:

<img src="https://github.com/mpoulshock/QuantitativeRealism/blob/main/Supplementary%20Materials/Wiki%20Images/Foreign%20Policy/IPR%20rebellion%202.png" width="325" />

Notice also how the focal agent is unhappy about this support, for two reasons: it bolsters a rival and it diverts power that would otherwise be allocated to the hegemon. These arrangements are likely to be short-lived if the hegemon has the ability to quell the uprising and reimpose order, and it seems natural that a threatened hegemon would want to fight back. However, the hegemon could also increase the amount power allocated to the disgruntled agents, essentially buying their loyalty.

The final stage of a successful rebellion or revolution is when a new political order is established. Suppose we play out the initial scenario, with all of the agents rebelling simultaneously (t=4,5):

<img src="https://github.com/mpoulshock/QuantitativeRealism/blob/main/Supplementary%20Materials/Wiki%20Images/Foreign%20Policy/IPR%20rebellion%203.png" width="350" />

After the hegemon is defeated (t=5), the victors form a new hierarchy (t=6). In this particular example, all of the rebels end up with a higher PrinceRank than they did when the revolution began, despite the fact they they have all been diminished in absolute size. This is because they have eliminated agent the original hegemon, a giant who was dominating them.

PrinceRank can account for the basic incentive patterns of revolution: agents willing to absorb the short-term pain of fighting in order to achieve the long-term benefits of a newly balanced order, and established powers that struggle to maintain the status quo.

## Divide and Rule

Divide and rule, also known as divide and conquer, is a classic strategy of political control. It entails breaking up larger concentrations of power by sparking rivalries and preventing smaller agents from linking up. In quantitative realism, an agent can't interfere directly with the relationship of two other parties, and it can't create dissension by spreading lies, as there are simply no mechanisms in the model to accomplish that. However, agents can nonetheless choose tactics that use rewards and punishments to break up rival coalitions.

What kind of opposing coalition would an agent would prefer to deal with? As the figure below illustrates, agents would generally prefer a group of rivals to be divided by infighting rather than unified against it, all else being equal:

<img src="https://github.com/mpoulshock/QuantitativeRealism/blob/main/Supplementary%20Materials/Wiki%20Images/Foreign%20Policy/IPR%20DnR%20divided.png" width="250" />

Assuming that an agent finds itself in a situation like the one on the left, how might it attempt to turn it into one more like that on the right? One possibility is to introduce discord into the coalition by attacking some members and co-opting others. This strategy can imbalance relationships, triggering waves of strife and punishment within the coalition, because the co-opted agents have an incentive to turn on each other.

Let's examine the simplest possible case of divide and rule. Suppose that agents #2 and #3 have an alliance, and that agent #1 is stronger and excluded from it (t=1):

<img src="https://github.com/mpoulshock/QuantitativeRealism/blob/main/Supplementary%20Materials/Wiki%20Images/Foreign%20Policy/IPR%20DnR%20simple.png" width="400" />

Agent #1 commences divide and rule operations by co-opting agent #2 and attacking #3 (t=2). Agent #2 then has to choose between two outcomes: remain with #3 and be attacked by #2 (t=3a), or betray #2 and align with #1 (t=3b). As agent #2's PrinceRank indicates, the latter option is preferred, enabling #1 to accomplish its objective of fracturing the opposition.

In the example shown, the agent carrying out divide and rule (#1) used a combination of positive and negative tactics. However, divide and rule can also be more subtle, entailing various kinds of differential treatment among similarly situated agents, as well as flip-flopping between temporary favorites. Agents can also use divide and rule to exploit existing divisions within an opposing coalition, causing other members to get sucked into the fray and diverting destructive power away from the instigating agent.

Even though we've glossed over some of the finer points — for example, the sizes of the agents here do not change at the various time steps — it should be evident that PrinceRank helps illuminate the essential logic underlying divide and rule: both the preference structure that motivates it and the mechanism of its attainment. We will delve deeper into this theme in the next chapter.

## Competing Alliances

Most of the examples I have given thus far have involved hierarchical power structures, even if some of them had been undergoing processes of degeneracy. But multiple hierarchies often coexist together in a single system, forming alliances that sit in potential competition. For example, each of the three power structures below depicts multiple alliances in what are arguably bipolar worlds:

<img src="https://github.com/mpoulshock/QuantitativeRealism/blob/main/Supplementary%20Materials/Wiki%20Images/Foreign%20Policy/IPR%20alliances%20polarity.png" width="325" />

PrinceRank still manages to reasonably reflect each agent's level of satisfaction in these structures.

Hegemonic agents do not like when their tributary states have positive relationships with other powerful agents. They prefer that tribute be given exclusively to them. For example:

<img src="https://github.com/mpoulshock/QuantitativeRealism/blob/main/Supplementary%20Materials/Wiki%20Images/Foreign%20Policy/IPR%20alliances%20exclusive%20tribute.png" width="225" />

Here the focal agent's PrinceRank declines when one of its tributaries also pays allegiance to a rival power.

Given this hegemonic preference for exclusivity of tribute, weaker members of a multipolar system are often faced with a choice of which major power to align with. In the scenarios below, the focal agent can choose between joining either of two alliances:

<img src="https://github.com/mpoulshock/QuantitativeRealism/blob/main/Supplementary%20Materials/Wiki%20Images/Foreign%20Policy/IPR%20alliances%20choice.png" width="250" />

The variations in PrinceRank show that each hegemon would prefer that the focal agent join its gang. For them, every alternate alignment is a double loss: less power for themselves, and more power for a competitor. In the example given, it would be better for the focal agent to align with the alliance on the left. However, the choice might be different if the major power on the right were significantly stronger.

The international relations literature often refers to idiomatic behavior such as balancing, bandwagoning, and buck-passing. Balancing is a broad term that seems to refer to any conduct that attempts to reestablish a balance of power. It could involve shifting alliances to oppose an aggressor state, direct confrontation with an aggressor, internal strengthening, or some sort of signaling. The term bandwagoning is used to describe situations where a weaker state joins with an aggressor, rather than helping to balance against it. And buck-passing is when a state gets another state to do the balancing, either by providing it with support or, more commonly, by doing nothing, i.e. "passing the buck."

Balancing, bandwagoning, and buck-passing can all be represented in the context of abstract power structures. Consider a scenario in which there is one hierarchy, led by the focal agent, and a separate, rival structure:

<img src="https://github.com/mpoulshock/QuantitativeRealism/blob/main/Supplementary%20Materials/Wiki%20Images/Foreign%20Policy/IPR%20alliance%20setup.png" width="100" />

The question is what options the focal agent has for containing its large rival in the southeast. Balancing here can be construed in two different ways: as the initiation of aggression to cut down a rival, or as the formation of an alliance that counterbalances the rival by building strength. Bandwagoning and buck-passing are also depicted below:

<img src="https://github.com/mpoulshock/QuantitativeRealism/blob/main/Supplementary%20Materials/Wiki%20Images/Foreign%20Policy/IPR%20balancing%201.png" width="325" />

Bandwagoning and buck-passing are depicted below:

<img src="https://github.com/mpoulshock/QuantitativeRealism/blob/main/Supplementary%20Materials/Wiki%20Images/Foreign%20Policy/IPR%20balancing%202.png" width="275" />

Even without a full game tree to help us reason through this situation, PrinceRank exposes the preferences of the relevant parties to help us understand what outcomes are possible and mutually desirable.

## Latent Tension

Some power structures have intrinsic stress due to the incentives of certain agents to initiate conflict. We can explore this latent tension by looking at power structures in which there is no active conflict, but where PrinceRank suggests that a party has an incentive to start one. 

Consider the following power structure, in which the great powers that have a slight size difference:

<img src="https://github.com/mpoulshock/QuantitativeRealism/blob/main/Supplementary%20Materials/Wiki%20Images/Foreign%20Policy/IPR%20tension%201.png" width="100" />

At the next time step, they can form one of the three possible ternary relationships:

<img src="https://github.com/mpoulshock/QuantitativeRealism/blob/main/Supplementary%20Materials/Wiki%20Images/Foreign%20Policy/IPR%20tension%202.png" width="325" />

PrinceRank suggests that the focal agent can improve its position at t=2 by instigating a fight with the other great power, which is slightly weaker. It doesn't matter that the other agent's PrinceRank is lowest in this scenario, because of Heuristic 1: if one agent wants to fight, a fight will occur. Accordingly, the power structure at t=1 has a latent tendency for great power conflict — an instability inherent within it that is not immediately obvious on the surface.

Compare the situation above with a variation in which the two most powerful agents are roughly equal in size:

<img src="https://github.com/mpoulshock/QuantitativeRealism/blob/main/Supplementary%20Materials/Wiki%20Images/Foreign%20Policy/IPR%20tension%203.png" width="100" />

Now the incentives of the great powers are different. PrinceRank indicates that it is in their mutual interest to cooperate:

<img src="https://github.com/mpoulshock/QuantitativeRealism/blob/main/Supplementary%20Materials/Wiki%20Images/Foreign%20Policy/IPR%20tension%204.png" width="325" />

So there is less latent potential for great power conflict (although other agents may have incentives to fight).
Obviously, the same kind of tension can exist between any two agents in a system, and not just between great powers. It doesn't mean that two agents will necessarily fight merely because some structural tension is present. Agents also have to consider all of their other possible relationships and any counter-reactions to their actions, which requires game tree analysis. So the depiction above is not meant to suggest that conflict is inevitable under any given set of circumstances.

Power structures with latent tension illustrate the basis of the fear and insecurity that agents experience in an anarchic setting. PrinceRank highlights the fact that power structures that appear to be in equilibrium may actually be fraught with destructive potential.

## Unity under Threat

Another theme in power politics is that agents tend to unify in the face of a common threat. To see how PrinceRank accounts for this incentive, consider the four power structures below:

<img src="https://github.com/mpoulshock/QuantitativeRealism/blob/main/Supplementary%20Materials/Wiki%20Images/Foreign%20Policy/IPR%20unity%201.png" width="450" />

In diagrams (a) and (b), in which all agents are the same size, when two agents unify it increases their PrinceRank by a factor of 2.6. In contrast, in diagrams (c) and (d), in which there is a more powerful agent in the system, cooperating increases PrinceRank by a factor of 4.3. So the mere presence of a dominant agent intensifies the incentives of smaller agents to unite with each other. This sort of four-way comparison is necessary here because agents generally like cooperation and prefer to be the hub of the network, and so would be inclined to cooperate regardless. However, the presence of a more powerful agent has the causal effect of amplifying that desire.

The same incentive exists when the powerful agent is not merely present but also behaving aggressively towards weaker ones:

<img src="https://github.com/mpoulshock/QuantitativeRealism/blob/main/Supplementary%20Materials/Wiki%20Images/Foreign%20Policy/IPR%20unity%202.png" width="450" />

Now the focal agent's PrinceRank increases by a factor of 1.8 when transitioning from (a) to (b), and a factor of 2.3 when going from (c) to (d). Note that this assumes that the power that the smaller agents allocate to cooperation does not detract from the power needed to defend themselves against their attacker.

The tendency of agents to unify in the face of a common threat is another theme that will arise in the next chapter. The point for now is that PrinceRank recognizes that preference.

## Other Notable Characteristics

PrinceRank has a few other characteristics that are worth mentioning before we turn our attention to other concepts.

First, to make explicit how I used it in the decision sequences above, PrinceRank is a position evaluation function. Like a board evaluation function in chess that puts a numeric value on the game state for a player, PrinceRank can rank any two positions against each other from any agent's perspective. PrinceRank is thus the perfect tool to support game tree analysis: after playing out various game paths, PrinceRank will happily and reliably return a number reflecting each player's desire for each end state. This is great because it means that we don't need to infer a position evaluation function from scratch, such as by using Monte Carlo tree search [CITE] or and Alpha Go-type machine learning algorithm [CITE].

Second, PrinceRank can be computationally intensive to calculate, especially when δ requires it to simulate a significant number of time steps ahead. For instance, when δ=0.9, a reasonable setting that I often use, PrinceRank has to compute 29 steps, each of which has an iteration of the law of motion and a utility evaluation. Extending δ a bit farther to 0.95, still reasonable, there are now 59 steps of work to be done. While a single PrinceRank calculation can be done in a thousandth of a second, the tradeoff comes when we start creating game trees, which grow exponentially and require PrinceRank to be run at each leaf state.

To make PrinceRank more efficient, we can approximate it by limiting the number of steps run to a preset parameter k. This way, even if δ=0.99 (299 steps), we need only compute the first, say, k=25 steps of it. Even though the result for an individual agent may be different when we truncate the simulation, experiments suggest that the agents' approximate PrinceRanks relative to each other will be similar enough to be workable:

<img src="https://github.com/mpoulshock/QuantitativeRealism/blob/main/Supplementary%20Materials/Wiki%20Images/Foreign%20Policy/IPR%20other%201.png" width="450" />

Each of the plots above shows the approximated PrinceRank as a function of the agent number; in other words, each graph is the "signature" of the PrinceRank vector. As suggested by these plots, the signature has basically the same contours starting around k=20. Anything past that is simply wasted computation. We want to cut off the long tail of discount function, the values of which approach triviality rapidly and will not be missed. A caveat is that k should be at least as large as the graph radius of the power structure being analyzed. Because power flows through the graph one step at a time, an agent will not feel the effects of an upstream agent that is farther away than the number of time steps elapsed. So if k is too small, PrinceRank won't reflect all of the interlinkages among the agents.

Another notable aspect of PrinceRank is that it helps correct a deficiency in the utility function. An agent can get a high utility score from being large and alone. But due to the law of motion, an agent would not want to be the only one in existence, because then it would stagnate or shrink (Axiom 3), depending on how λ was set:

<img src="https://github.com/mpoulshock/QuantitativeRealism/blob/main/Supplementary%20Materials/Wiki%20Images/Foreign%20Policy/IPR%20other%202.png" width="300" />

PrinceRank is able to see that a power structure with a lone agent in it is destined to decay, because it looks ahead whereas the utility function only looks at the present state.

Finally, PrinceRank is a kind of network centrality measure, vaguely similar to degree, Katz [CITE], Bonacich [CITE], and PageRank [CITE] centrality. These other measures take adjacency graphs (equivalent to tactic matrices) as inputs, but not size vectors. Setting that difference aside, all of these measures move in the same direction when the graph links are positive. When there are negative edges in the graph, PrinceRank goes its own way, emphasizing different aspects and always keeping the result nonnegative. But the differences are probably not so significant that one of these other measures couldn't be used as a coarse position evaluation function. The more important difference is that PrinceRank derives from an axiomatic foundation that has a meaning consistent with the metric's purpose and results. It has a conceptual coherence based on a story about what power is and how it behaves. The other centrality measures may have a coherent meaning in other contexts, but not here.

___

Next page: [[Legal Moves]]