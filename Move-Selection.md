In this section, we describe the implementation of a [chess-style](https://www.chessprogramming.org/Main_Page) game engine for quantitative realism. 

## Minimax Game Tree Search

In [combinatorial game theory](https://en.wikipedia.org/wiki/Combinatorial_game_theory), the [minimax algorithm](https://en.wikipedia.org/wiki/Minimax#Example_2) provides a way to search a game tree in order to find the best move for a given player. Because this is a well-known algorithm ([Russell and Norvig, ch. 6](https://github.com/mpoulshock/QuantitativeRealism/wiki/References#r), which includes an example for multiplayer games), we do not explain it here but merely highlight the features that are specific to this implementation of quantitative realism.

First, minimax search requires an evaluation function that assigns a value to each player for any given game state, or position. We use [PrinceRank](https://github.com/mpoulshock/QuantitativeRealism/wiki/Definition-of-PrinceRank) as this evaluation function, because it seems to [reasonably capture](https://github.com/mpoulshock/QuantitativeRealism/wiki/Implications-of-PrinceRank) our intuitions about agent preferences in various power structures. The [utility function](https://github.com/mpoulshock/QuantitativeRealism/wiki/Utility-Function) could also conceivably serve as this evaluation function; however, experiments suggest that it does not lead to hierarchy formation as reliably as PrinceRank does.

Second, minimax game tree search presumes that players move sequentially, rather than simultaneously. Simultaneous play presents a slightly more natural correspondence between the model and reality: everyone moves, the law of motion updates agent sizes, then everyone moves again, etc. In contrast, sequential play introduces a fiction into the (already abstract) model, as we must somehow decide what order the players must move in. Should they go "around the table," completely at random, or with each round randomized? Should a player be able to move twice in a row? Should everyone get an equal number of turns, or should more powerful agents move more frequently? And should the law of motion update after each turn, or each round?

The questions just posed are significant because various answers to them drastically change the behavior of the agents in the model. Our current approach to simulating move sequences is described [here](https://github.com/mpoulshock/QuantitativeRealism/wiki/Move-Sequences-and-Distributions#move-sequences). In short, every player has an equal opportunity to move, but within the game tree search of a particular move, a player's probability of moving is proportional to their PrinceRank, causing them to pay extra attention to the more important players. Admittedly, these questions of move order do not yet feel completely settled and more experimentation is needed.

Because move sequences and minimax search are based on random move orders, they are the primary source of randomness in the model. Randomization is also used within the minimax algorithm to break ties when two moves are of equal value. However, this turns out to rarely occur unless more than one agent dies, and tie-breaking situations can usually be avoided by making sure that no two agents have the same exact initial size.

## Pruning, Breadth, and Depth

The minimax algorithm looks for the sequence of moves through the game tree that represents the players' best responses to each other's moves. The resulting sequence is called a [principal variation](https://www.chessprogramming.org/Principal_Variation), and can be visualized as the red path in the imaginary game tree below:

<img src="https://github.com/mpoulshock/QuantitativeRealism/blob/main/Supplementary%20Materials/Wiki%20Images/Foreign%20Policy/Principal%20variation.png" width="500" />

The first step in the principal variation is the moving player's best move.

Tree traversal is based upon depth first search, using a single processor. The quality of the search for a principal variation depends upon the ability to prune away unpromising branches of the game tree. Game engines for two-person games, like chess, use [alpha-beta pruning](https://en.wikipedia.org/wiki/Alpha%E2%80%93beta_pruning) (ABP) to reduce the size of the tree to be searched. However, ABP is not available for games involving three or more players. As a substitute, we use PrinceRank-based pruning: a node and its children are pruned from the game tree if the value of the node plus some delta value Δ is less than the best known minimax value for the applicable branch. The assumption is that PrinceRank is a reasonable proxy for the minimax value, and if that value is too low, it is unlikely that that node will be a best move. The value Δ is set as a global parameter. Leaf nodes are not pruned. More work is needed to refine this pruning algorithm.

Because PrinceRank-based pruning is used, a maximum breadth can be set for each game tree node. Candidate moves are tested in order of their PrinceRank for the moving player, and a limit on the number of moves to be tested can be imposed.

The depth of the search is limited by the amount of time one is willing to wait for a result. [Iterative deepening](https://en.wikipedia.org/wiki/Iterative_deepening_depth-first_search#Example_2) is not used because it ended up reducing rather than improving performance, presumably because the current implementation does not cache the game tree.

A major goal is to rewrite the game tree search in C++ for maximum performance.

___

Next page: [[Move Sequences and Distributions]]
