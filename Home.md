# Goal

This module should be a framework to build AIs capable of playing multiplayer turn based games like a typical board game. The user will define the rules of the game and the AI will self-play over many cycles and improve its playing ability.

## Structure and Terminology

The **game state** is comprised of the values of every variable in the game at a particular time. This includes things such as:
* How much money each player has
* Whose turn it is
* What actions are available to take
The rules of the game are baked in to the game state logic. It will not permit an illegal move and can state which moves are legal. After a move is taken, the game state will update itself to reflect any changes.

A **node** is a decision point in the game when a player must take an action. Each decision point has its own type of node. For example, there would be one node for deciding which object to sell and how much to ask for it and a second node for deciding whether or not to accept the offer.

A **model** is a collection of neural networks which make decisions at the nodes. 

A model is comprised of multiple **submodels**, one for each type of node. Submodels take the board state as input and output the probability of selecting each available move and the probability of winning from this board state. In certain cases it may instead output values which can be used to calculate probabilities of selecting moves.

The **board state** is a snapshot of the game state. It is an array of values which is fed directly in to a submodel to produce move probabilities. It may include some or all of the information in the game state.  