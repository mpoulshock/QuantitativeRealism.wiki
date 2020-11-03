In this section, we introduce the concept of a **legal move**. Legal moves should be distinguished from legal tactics: A "move" is a change in an agent's tactics. On the other hand, whether a tactic vector is legal is explained [here](https://github.com/mpoulshock/QuantitativeRealism/wiki/Data-structures#conventions). 

### The Concept of Legality

When we model a power structure using symmetric, ternary tactics, when one player makes a move, they also alter an opposing player's relationship to them. For example, considering the following:

[image]

In the sequence above, the focal agent attacks another player. Due to the use of ternary tactics that are reciprocal in nature, the attacked player is assumed to attack back. This assumption of reciprocity comes from [Heuristic 1](https://github.com/mpoulshock/QuantitativeRealism/wiki/Axioms#heuristic-1-reciprocity). 

The problem is that if the focal agent is allowed to make whatever move she wants, she could force the other player into a situation that is against their interests. For example, in the sequence below, the focal agent initiates cooperation with a larger competitor, who may not necessarily agree that it wants to cooperate under those circumstances.

[image]

Accordingly, we introduce the concept of legality to avoid this sort of situation, based on the following rule:

>A move is only considered legal if, where a tactic requires increased positivity, it also increases the PrinceRank of the other agent. 

In other words, if cooperation increases, it has to be in the other player's interest. On the other hand, a player can start a conflict with anyone (Heuristic 1).

We can implement legality checking in code with:

```
LegalMoveQ[ps1_Association, ps2_Association, i_Integer, pr1_List] := Block[{j},
     For[j = 1, j <= Length[pr1], j++,
      If[i != j && T2[[i, j]] > T1[[i, j]] && pr2[[i]] <= pr1[[i]], 
       Return[False]]
      ];
     Return[True];
    ]
```

TODO - examples

Again, the need for move legality is due to the use of symmetric tactics. And the use of symmetric tactics is due to the challenge of modeling reciprocity in a game (see [Axelrod 2006](https://github.com/mpoulshock/QuantitativeRealism/wiki/References#a)). This challenge arises in the context of minimax game tree search because of the backward induction problem: players have an incentive to defect in the last round, making it difficult for cooperation to be sustained. It would be interesting to explore how reciprocity might emerge in a quantitative realist model, perhaps using machine learning, instead of assuming it.

### What percentage of moves are legal?

TODO


___

Next page: [[Move Selection]]