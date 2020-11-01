There are five fundamental definitions. We will encounter other defined concepts as we go, but for the most part they will be built up from these foundational notions.

## Agent

First, an **agent** is an individual actor or a collection of individuals presumed to be acting in concert, in other words, a political unit. An agent can represent any number of real world political entities that are able to amass and utilize power. It could be a country, an institution, a group of people, or an individual person. It could even be a planet, should intergalactic warfare ever become a concern. China, the Persian Empire, the Egyptian Pharaoh, the British Labour party, a high school principal, a oil company lobbyist, a terrorist cell, Human Rights Watch, and Singapore could all be agents in a power structure. That the definition of agent can be used at so many levels of social magnification goes a long way towards explaining the wide applicability of quantitative realism. Because this book focuses on world order, an agent in the models below is likely to be an empire, a nation, or some other large-scale political entity.

As I will discuss in more detail later, there is a certain subjectivity in how historical situations are characterized, such that it may be debatable how the individuals and coalitions should be grouped into abstract agents. This is essentially a question the level of granularity at which the model should be applied. For example, in the Persian War, one might simplify the situation to be a case of two agents: Persia and Greece. Alternately, one might decompose Persia into its provinces, some of which rebelled during the conflict, and model the Greeks as being composed of a Spartan coalition and a Athenian one. One could go further and model each Greek city state as an agent. With a greater level of detail, one gets more nuanced and interesting political behavior, but one also begins to run into computational limits and other factors beyond mere power.

As a rule of thumb, we can expect that the more an agent reflects a real world aggregation of smaller entities, the more likely it will be to follow the assumptions soon to be delineated below. Conversely, the smaller the agent - at an extreme, a single individual - the more likely it is that other variables external to this model will intervene, causing the agent's behavior to deviate from the simplistic assumptions below. Other writers have analogized this to statistical mechanics [CITE], which describes the behavior of gases in the aggregate, ignoring the contribution of individual molecules. Such physical laws are assumed to hold in the limit, meaning that they are more accurate when there are more individual particles in the system being analyzed. We take a similar approach here: the larger the agent, the more likely it is to be described by quantitative realism, such that we would expect the theory to reasonably model empires and countries, but perform much worse when describing the behavior of individual people.

I sometimes use the term **player** as a synonym for agent, particularly when referring to the model as if it were a formal game.

## Power

Second, **power** is a quantity reflecting an agent's ability to affect the power of other agents. This is a deliberately recursive definition and in that sense, it's mildly unsatisfying. But it strikes at the heart of what is obvious about power: those who have it can render others powerless, or conversely, empower them. Power is essentially the capacity to administer rewards and punishments, carrots and sticks. It could be loosely thought of as well-being or capital. It's a broad, deliberately abstract definition, not meant to correspond at all times to a single real-world quantity. In some contexts, it may not necessarily be measurable at all, such as where its means of use are unquantifiable or where there are many of them. Whatever specific form it may take, power must allow for a fungibility between wealth and violence. Capital must be convertible into violence, and vice versa.

One might object to this definition as being circular or reductive, or even meaningless. Before leaping to such a conclusion, it's important to understand it in the context of the wider theory. On its own, this definition doesn't give much indication of how power works. And without saying how it works, we can't say what it is. So the definition really only makes sense in combination with the rest of the axiomatic structure below. And if it's any consolation, this is typical of mathematical objects: they are usually determined by their relationships to other objects.

Another, related, objection is that the definition of power above is really offbeat and not in line with how power is conceptualized in the social sciences. While the concept is indeed slippery, there is a fairly strong consensus in political science, international relations, sociology, anthropology, and psychology that power essentially has to do with the ability of one agent to compel another to do something it would not otherwise do [CITE]. Glossing over a host of nuances and semantic squabbles, I will merely point out that there is not necessarily a conflict between this traditional definition and the one I proposed above. My definition is simply more abstract, encompassing both the means of compulsion, be it carrots or sticks, and the act being compelled. This is not to say that my definition is in some objective sense superior, but merely that making it will allow us to better understand power relations within a network of agents.

## Action

The third definition is that of an **action**. An action is an allocation or transfer of power from one agent to another. Actions are what cause other agents' power levels to change. They are essentially the relationships that agents form with each other, and they can be either friendly or antagonistic, and to varying degrees. 

## Tactic

One agent's actions toward the other agents in the system is called a **tactic**. A tactic is essentially an agent's foreign policy, expressed numerically. A tactic is a list of numbers indicating the agent's actions with respect to the other agents.

## Power structure

The fifth and final definition is that of a power structure, which I introduced earlier in the book. This is our primary object of concern. In everyday life, this term refers to a system of relationships in which power and authority are distributed among people or organizations. We will be using it in exactly the same way, but as an abstraction that can be applied to a variety of real world situations.
Power structures are readily comprehended visually, as graphs. For example, here are three power structures:

<img src="https://github.com/mpoulshock/QuantitativeRealism/blob/main/Supplementary%20Materials/Wiki%20Images/Foundations/Three%20power%20structures.png" width="400" />

A power structure is composed of agents and their interrelationships. Each agent is represented by one of the nodes in the graph. The larger the node, the more powerful the agent is; conversely, smaller nodes have less power. For this reason, we use the term size synonymously with power. Friendly relationships are indicated by solid lines connecting two agents. Hostile relationships are denoted by dashed lines. When two agents have the same attitude toward each other, the relationship is displayed as an undirected edge (one without arrows). Asymmetrical relationships are displayed as directed edges. Vertex placement is not based on spatial or geographical distances, unless so indicated. I'll explain what the node colors mean when we get to chapter 5; for now, let's just say that they represent how happy each agent is with its place in the network.

Power structures pull together the first four definitions: agents, power, actions, and tactics. Power structures are composed of agents, each of whom has some level of power, who take actions toward other agents by allocating their power in a tactic. If someone were to look at a power structure diagram like the one above, without knowing any other historical or political details about a situation, they would have a decent first approximation of the power struggle at hand.

A power structure exists at a point in time. What we want to know, and what the axioms describe, is how a given power structure will evolve.

<img src="https://github.com/mpoulshock/QuantitativeRealism/blob/main/Supplementary%20Materials/Wiki%20Images/Foundations/Persian%20Empire.png" width="500" />

Above is a model of the Persian Empire c. 500 BC, based on the tribute paid by each satrapy. The data comes from [Herodotus 3.89-3.95](https://github.com/mpoulshock/QuantitativeRealism/wiki/References#h), but we rely on the converted amounts listed in [Wikipedia](https://en.wikipedia.org/wiki/Districts_of_the_Achaemenid_Empire). This is possibly the first geopolitical power structure for which we have quantitative data.
___

Next page: [[Axioms]]