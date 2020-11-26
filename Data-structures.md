Here we describe the technical representation of quantitative realism. 

## Power Structure

A power structure is an object composed of a size vector **s** and a tactic matrix **T**. In the Wolfram Language, a power structure is represented using an Association object of the form:

```
<|"s" -> s, "T" -> T|>
```

For convenience, we define the function `PowerStructure[s,T]` as a way to instantiate a power structure object that takes the form of the expression above.

The variable `n` represents the number of agents in the power structure. It is often convenient to refer to agents by an index number `i` that indicates the position of that agent's data in each data structure. (In the Wolfram Language, list indexes start at 1, not 0.)

## Size Vector

The variable s, for size, is a nonnegative number representing the amount of power an agent has. The larger the number, the greater the agent's power. It is always the case that s >= 0. Zero power means that the agent has no influence and is effectively dead.

The vector `s` lists the sizes of all agents in a power structure. For example, the list `{.8, 1, .5}` could be a size vector in a power structure with three agents, with agent #3 having a size of 0.5.

By convention, size vectors are normalized at the beginning of a simulation such that the largest agent has a size of 1, using:

```
NormalizeS[s_] := s/Max[s]
```

Normalization ensures that size vectors with the same proportions but at different scales give rise to the same behavior in the course of a simulation. This is necessary due to [Axiom 4](https://github.com/mpoulshock/QuantitativeRealism/wiki/Axioms#axiom-4-pursuit-of-absolute-and-relative-power), which recognizes that agents want their power to increase in an absolute sense. Thus two power structures with the size vectors `{.8, 1, .5}` and `{1.6, 2, 1}`, although the same in all other respects, might evolve differently without first normalizing because the agents in the second vector are more sated. 

A random size vector can be generated using the function:

```
RandomS[n_] := NormalizeS[RandomReal[{0, 1}, n]]
```

Random power structures are useful points of departure for exploring the consequences of quantitative realism.

## Tactic Matrix

A tactic τ is expressed as a vector of real numbers, indicating how an agent's power is to be allocated to the other agents and to itself. The element `Subscript[τ, j]` represents the amount of power being allocated from the agent whose tactic vector it is to agent j. The slot in the tactic vector at the agent's own index number indicates the amount of power that the agent is self-allocating, in other words, keeping to itself and not transferring to other agents. Constructive action in a tactic vector is represented by a positive number; destructive action by a negative number.

### Conventions

There are four conventions related to tactic vectors. The first is that every element of a tactic vector must be between -1 and 1. Second, an agent cannot use more (or less) power than it has. Therefore, the sum of the absolute values of the numbers in the vector must be 1. Expressing these two rules mathematically, we get:

<img src="https://github.com/mpoulshock/QuantitativeRealism/blob/main/Supplementary%20Materials/Wiki%20Images/Foundations/Tactic%20vectors.png" width="250" />

In other words, a tactic vector shows how an agent's power is to be distributed, by percentage. For example, if agent #2's tactic vector is `{.1, .8, .04, .06}`, it is allocating 4% of its power to agent #3 and 80% to itself. We can test a tactic vector for compliance with these constraints using:

```
LegalTacticQ[tactic_] := Total[Abs[tactic]] == 1
```

A tactic vector can be legalized by normalizing it with:

```
NormalizeTactic[tactic_] := tactic / Total[Abs[tactic]]
```

We can use this normalization to generate random tactic vectors. A simple approach is to pick a random point on a sphere of dimension n+1 and then normalize it:

```
RandomTactic[n_] := NormalizeTactic[RandomPoint[Sphere[Table[0, n]]]]
```

Normalization essentially adjusts the length of the vector such that it falls on the surface of a cross-polytope of dimension n. We can see this by generating random tactics and plotting them.

A two dimensional cross-polytope is a square and the randomly generated n=2 tactics form the outline of that square:

<img src="https://github.com/mpoulshock/QuantitativeRealism/blob/main/Supplementary%20Materials/Wiki%20Images/Foundations/Cross-polytope%202D.png" width="200" />

If the tactics generated above were for agent #1, the x-axis would represent the agent's self-allocation and the y-axis would represent the amount of power allocated to the other agent. In three dimensions, legal tactics fall upon the surface of an octahedron:

<img src="https://github.com/mpoulshock/QuantitativeRealism/blob/main/Supplementary%20Materials/Wiki%20Images/Foundations/Cross-polytope%203D.png" width="200" />

The third convention helps simulations maintain a higher level of fidelity to the real world, by limiting the amount of power that the agents can expend in any given time step. Without such a limit, they could conceivably expend all of their power at one time, and the result would be herky-jerky simulations that bore little resemblance to any realistic situation. We can correct for this using an additional parameter ρ, which establishes a minimum percentage of power that each agent must allocate to itself. An example of a tactic vector generated using this self-allocation percentage is `{0, 0.9, 0.02, -0.05, 0.03}`, where the tactic is for agent #2 and ρ=0.9. The self-allocation percentage controls the tempo of a simulation: the more power that agents allocate to themselves, the less they allocate to others, and therefore the less change occurs from one time step to the next. Experience has shown that suitable values for ρ are typically in the range ρ>=0.9.

The fourth convention is that agents do not engage in self-harm and therefore their self-allocation is never negative. We make this reasonable assumption for practical reasons, to avoid searching for self-destructive tactics that an agent will likely never engage in. 

We can generate random tactic vectors that fulfill all of the above conventions using:

```
RandomTactic[n_, i_, ρ_] := With[{a = RandomReal[{ρ, 1}]}, 
  Insert[(1 - a) RandomTactic[n - 1], a, i]
]
```

This function uses our initial definition of RandomTactic above to build a tactic vector for a given agent i. For instance, to generate a random four-agent vector for agent #2, one would evaluate `RandomTactic[4, 2, .9]` to get, for example `{-0.00981004, 0.915844, 0.0135742, -0.0607714}`.

Note that ρ does not set a fixed amount, but instead a floor below which the self-allocation percentage cannot fall.

### Social Inertia

One way to implement the concept of social inertia ([Axiom 5](https://github.com/mpoulshock/QuantitativeRealism/wiki/Axioms#axiom-5-social-inertia)) is to limit the tactical choices available to an agent to tactic vectors that are in some way nearby the agent's current tactic. That way, when the agent considers its possible moves, it only looks at those within a certain tactical distance. A natural way to define this is using the Euclidean distance between the two tactic vectors, either `EuclideanDistance[a,b]` or `Norm[a-b]`. We can use the parameter σ to define the maximum acceptable distance and then exploit this concept to generate random tactics that are within σ nearness of our starting tactic:

```
RandomTacticNear[tactic_, i_, σ_] := NormalizeTactic[MapAt[Abs, RandomPoint[Sphere[tactic, σ]], i]]
```

The function above works by: (1) starting from a point represented by the original tactic, (2) picking a random point on a sphere of radius σ, centered at the original point, (3) ensuring that the self-allocation is nonnegative, and (4) normalizing the tactic. This provides a way to find random tactics (black) near a given starting tactic (red):

<img src="https://github.com/mpoulshock/QuantitativeRealism/blob/main/Supplementary%20Materials/Wiki%20Images/Foundations/Cross-polytope%20social%20inertia.png" width="200" />

This implementation is admittedly quick-and-dirty. For one thing, it does not enforce the self-allocation percentage ρ, so any nonconforming tactic vectors will have to be discarded. For another, as illustrated in the image above, the random points are not distributed evenly across the surface of the cross-polytope, but instead tend to cluster at the perimeter of the circle defined by σ. Finally, rendering agent i's self-allocation positive can bring the resulting tactic out of the σ radius. At any rate, more complex versions of this function could be created that address these deficiencies, but for our purposes here that will not be necessary.

### Random Tactic Matrices

The tactic vectors of the agents are aggregated together into a tactic matrix **T** in which each tactic vector is a column vector. The tactic matrix encodes all information about how power is allocated within the power structure. We generate random tactic matrices using the function:

```
RandomT[n_] := Transpose[Table[RandomTactic[n, i], {i, n}]]
```

at which point we are now able to generate random power structures such as:

<img src="https://github.com/mpoulshock/QuantitativeRealism/blob/main/Supplementary%20Materials/Wiki%20Images/Foundations/Continuous%20PS%20-%20pretty%20data.png" width="400" />

Even though the data structures and algorithms in the model are fundamentally numeric, it's much easier to comprehend a power structure by looking at a picture of it. Here's a depiction of the one above:

<img src="https://github.com/mpoulshock/QuantitativeRealism/blob/main/Supplementary%20Materials/Wiki%20Images/Foundations/Continuous%20PS%20-%20diagram.png" width="200" />

Even though this is easier to understand than a raw numeric data structure, it's still fairly busy, showing every transaction among the agents. It also violates [Heuristic 1](https://github.com/mpoulshock/QuantitativeRealism/wiki/Axioms#heuristic-1-reciprocity)'s assumption that all relationships are reciprocal in polarity.

### Ternary Tactics

For these and other reasons, it is easier to initialize and interpret simulations using ternary matrices, which use 1 to represent constructive power, -1 for destructive power, and 0 for null relationships. For most of the simulations in this book, tactic vectors and matrices are composed of only the elements {-1, 0, 1}. They are then converted to legal (continuous) tactic objects, with power being allocated equally among the downstream agents. A ternary tactic matrix can be legalized using the function:

```
NormalizeTernaryTactic[tactic_, i_] := 
     ReplacePart[NormalizeTactic[ReplacePart[tactic, i -> 0.]] * (1. - ρ), i -> ρ]
```

This function can be applied to all columns in a tactic matrix to convert it from a ternary to continuous matrix. By convention, an agent's self-allocation in ternary is always 0.

Conversely, a continuous tactic matrix can be converted to ternary using:

```
ToTernary[T_] := ReplacePart[Sign[T], {i_, i_} -> 0]
```

Using this function the tactic matrix in the power structure above, in ternary, becomes:

<img src="https://github.com/mpoulshock/QuantitativeRealism/blob/main/Supplementary%20Materials/Wiki%20Images/Foundations/Continuous%20PS%20-%20pretty%20T.png" width="115" />

Notice that this matrix is not symmetrical about the main diagonal, as is also evident from the visualization above. We can symmetrize this based on the concept in [Heuristic 1](https://github.com/mpoulshock/QuantitativeRealism/wiki/Axioms#heuristic-1-reciprocity) that one party in a relationship can singlehandedly start a conflict, whereas it takes two to cooperate:

```
SymmetrizeTernaryT[T_] := MapThread[Min, {T, Transpose[T]}, 2]
```

Symmetrizing the matrix above would yield:

<img src="https://github.com/mpoulshock/QuantitativeRealism/blob/main/Supplementary%20Materials/Wiki%20Images/Foundations/Continuous%20PS%20-%20symmetric%20T.png" width="115" />

The power structure above, converted to ternary and symmetrized, is now:

<img src="https://github.com/mpoulshock/QuantitativeRealism/blob/main/Supplementary%20Materials/Wiki%20Images/Foundations/Continuous%20PS%20-%20symmetrized%20pretty.png" width="400" />

and it looks like:

<img src="https://github.com/mpoulshock/QuantitativeRealism/blob/main/Supplementary%20Materials/Wiki%20Images/Foundations/Continuous%20PS%20-%20symmetrized%20diagram.png" width="100" />

This interpretation tells a simpler story: an alliance of three agents attacking a fourth.

Ternary vectors are preferable because they're easier to set up and interpret, and because they dramatically narrow the state space to be explored. (There are an infinite number of continuous tactics that can be considered, even within the limitations of social inertia.) However, ternary tactics fail to capture situations where an agent has some relationships that are more intense than others, because an agent's outgoing power is divided equally among its recipients. For example, compare the two numeric power structures above. This limitation glosses over some behavioral nuances and has to be borne in mind when evaluating the apparent preferences of agents in a given simulation.

Just as we had a need to find nearby continuous tactic vectors, we also need to be able to find ternary tactics that are somehow near a given vector. With ternary tactics, a natural way to think about distance is based on the number of elements that are altered. This can be computed as the Hamming distance, for example `HammingDistance[{-1, 0, 0, 1, 1}, {0, 0, -1, 0, 1}]` is 3.

Given a ternary tactic vector and an agent index i, the following function returns all ternary tactic vectors within a given Hamming distance dx:

```
TernaryTacticsNear[tactic_, i_, dx_] := DeleteDuplicates[Flatten[Map[
    Tuples[ReplacePart[Partition[tactic, 1], 
       Map[# -> {-1, 0, 1} &, #]]] &, 
    Subsets[Delete[Range[Length[tactic]], i], {dx}]], 1]]
```

For example, `TernaryTacticsNear[{0, 1, -1}, 1, 1]` will return `{{0, -1, -1}, {0, 0, -1}, {0, 1, -1}, {0, 1, 0}, {0, 1, 1}}`.

We use dx as opposed to σ, even though they both express notions of social inertia, so as not to confuse the two approaches. 

Because of the symmetry imposed by [Heuristic 1](https://github.com/mpoulshock/QuantitativeRealism/wiki/Axioms#heuristic-1-reciprocity), we generally want to find nearby symmetric tactic matrices, which are generated by:

```
SymmetricTsNear[T_, i_, dx_] := 
     Map[ReplacePart[ReplaceColumn[T, i, #], i -> #] &, TernaryTacticsNear[T[[All, i]], i, dx]]
```

For instance, the following symmetric tactic matrices are within a Hamming distance of 1, for agent #1, starting from the 0 matrix.

<img src="https://github.com/mpoulshock/QuantitativeRealism/blob/main/Supplementary%20Materials/Wiki%20Images/Foundations/SymmetricTsNear%20example.png" width="600" />

Other notions of distance are possible with ternary tactics. For example, we could start with all possible ternary tactics and then filter out ones that are beyond the Euclidean distance defined by σ. Or we could forbid changing a -1 to a 1, or vice versa, without first making the tactic a 0. But for our purposes, the simplicity of using the Hamming distance will suffice.

### "Gravitized" Tactics

When ternary tactics are normalized with `NormalizeTernaryTactic`, as described above, an agent's outgoing power is allocated equally among its downstream recipients. An alternative approach is to make the outgoing allocations proportional to the sizes of the recipient, thereby emulating the relationship structure of a [gravity model of trade](https://en.wikipedia.org/wiki/Gravity_model_of_trade). A ternary tactic can be "gravitized" with the function:

```
GravitizeTernaryT[T_, s_] := NormalizeTernaryT[s*T]
```

where `NormalizeTernaryT` is just `NormalizeTernaryTactic` mapped over every column in the tactic matrix. 

A gravitized ternary tactic would look something like this, where the amount of power transferred is proportional to the thickness of each arrow:

<img src="https://github.com/mpoulshock/QuantitativeRealism/blob/main/Supplementary%20Materials/Wiki%20Images/Foundations/Gravitized%20tactics.png" width="150" />

An alternative way to gravitize tactics is to have each relationship represent a fixed amount of potential power that's proportional to the other agents' sizes. The tactic vector is then normalized by allocating all unused power back to each agent:

```
GravitizeTernaryTactic[tactic_, s_, i_] := InsertSelfAllocation[tactic*s*(1 - ρ)/Total[s], i]
```

With this approach, agents would have an incentive to diversify their relationships: the more cooperative relationships, the faster they would grow. There would still be jealousy, as an agent's PrinceRank would decrease if another agent cooperated with a third party. There would also still be a disincentive to two-front wars, as such a conflict would more rapidly wear down an agent.

As you can see, there are some intricacies in how tactic vectors and matrices are defined, manipulated, and permuted. These finer points generally follow from the requirements imposed by the axioms and by our need to create realistic simulations that are reasonable to initialize and interpret.

## Other Assumptions

This formalization is based upon two other assumptions: First, agents have complete information, meaning that they know the entire power structure. This is obviously a significant simplification, one that is almost never true in the real world, in which the management of information is the primary art of statecraft and politics. There, agents may not know the entire power structure with certainty. Their knowledge is approximate, gleaned from signals, and often subject to misinformation, deception, and cognitive errors. Nonetheless, in the international context, it is generally reasonable to assume that actors for the most part operate with a shared understanding of the salient power relationships.

Second, events proceed in discrete, as opposed to continuous, time.

___

Next page: [[Parameters]]