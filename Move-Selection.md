In this section, we describe the implementation of a chess-style game engine for quantitative realism. 

## Minimax Game Tree Search

* Simultaneous vs. sequential moves
* Minimax + PrinceRank

([Russell and Norvig](https://github.com/mpoulshock/QuantitativeRealism/wiki/References#r))

<img src="https://github.com/mpoulshock/QuantitativeRealism/blob/main/Supplementary%20Materials/Wiki%20Images/Foreign%20Policy/Game%20tree%20sketch.png" width="500" />

The Minimax function finds the sequence of minimax moves, or principal variation, through a game tree, given an initial state ps and a move order. The tree traversal is effectively depth first search (DFS), with node pruning as described below. Iterative deepening was not used because it reduced performance, presumably because the method below does not cache the game tree. The parameter b sets a maximum breadth (or branching factor) at each node.

* breadth, and depth
* Principal variation

## Pruning

Game engines for two-person games, like chess, use alpha-beta pruning (ABP) to reduce the size of the tree to be searched. However, ABP is not available for games where n>2. Instead, I use objective function-based pruning: a node and its children are pruned from the game tree if the value of the node plus some delta value \[CapitalDelta] is less than the best known minimax value for the applicable branch. The assumption is that the objective function is a reasonable proxy for the minimax value, and if that value is too low, it is unlikely that that node will be a best move. Experimentally, \[CapitalDelta] seems to be between 0 and 0.05, with lower values resulting in more aggressive pruning. This value is set as a global parameter. Leaf nodes are not pruned.

## Move Order and Determinism

* Significance of more order, PrinceRank-weighted moves


___

Next page: [[Move Sequences and Distributions]]
