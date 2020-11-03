In this section, we describe the implementation of a [chess-style](https://www.chessprogramming.org/Main_Page) game engine for quantitative realism. 

## Minimax Game Tree Search

In [combinatorial game theory](https://en.wikipedia.org/wiki/Combinatorial_game_theory), the [minimax algorithm](https://en.wikipedia.org/wiki/Minimax#Example_2) provides a way to search a game tree in order to find the best move for a given player. Because this is a well-known algorithm ([Russell and Norvig, ch. 6](https://github.com/mpoulshock/QuantitativeRealism/wiki/References#r)), we do not explain it here but merely highlight the features that are specific to this implementation of quantitative realism.

First, minimax search requires an evaluation function that assigns a value to each player for any given game state, or position. We use [PrinceRank](https://github.com/mpoulshock/QuantitativeRealism/wiki/Definition-of-PrinceRank) as this evaluation function, because it seems to [reasonably capture](https://github.com/mpoulshock/QuantitativeRealism/wiki/Implications-of-PrinceRank) our intuitions about agent preferences in various power structures. The [utility function](https://github.com/mpoulshock/QuantitativeRealism/wiki/Utility-Function) could also conceivably serve as this evaluation function; however, experiments suggest that it does not lead to hierarchy formation as reliably as PrinceRank does.

Second, minimax game tree search presumes that players move sequentially, rather than simultaneously. Simultaneous play presents a slightly more natural correspondence between the model and reality: everyone moves, the law of motion updates agent sizes, then everyone moves again, etc. In contrast, sequential play introduces a fiction into the (already abstract) model: 

## Pruning

The Minimax function finds the sequence of minimax moves, or principal variation, through a game tree, given an initial state ps and a move order. The tree traversal is effectively depth first search (DFS), with node pruning as described below. Iterative deepening was not used because it reduced performance, presumably because the method below does not cache the game tree. The parameter b sets a maximum breadth (or branching factor) at each node.

<img src="https://github.com/mpoulshock/QuantitativeRealism/blob/main/Supplementary%20Materials/Wiki%20Images/Foreign%20Policy/Principal%20variation.png" width="500" />

* breadth, and depth
* Principal variation

Game engines for two-person games, like chess, use alpha-beta pruning (ABP) to reduce the size of the tree to be searched. However, ABP is not available for games where n>2. Instead, I use objective function-based pruning: a node and its children are pruned from the game tree if the value of the node plus some delta value Δ is less than the best known minimax value for the applicable branch. The assumption is that the objective function is a reasonable proxy for the minimax value, and if that value is too low, it is unlikely that that node will be a best move. Experimentally, Δ seems to be between 0 and 0.05, with lower values resulting in more aggressive pruning. This value is set as a global parameter. Leaf nodes are not pruned.

## Move Order and Determinism

* Significance of more order, PrinceRank-weighted moves


___

Next page: [[Move Sequences and Distributions]]
