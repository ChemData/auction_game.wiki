# Goal

This module should be a framework to build AIs capable of playing multiplayer turn based games like a typical board game. The user will define the rules of the game and the AI will self-play over many cycles and improve its playing ability.

## Structure and Terminology

The **game state** is comprised of the values of every variable in the game at a particular time. This includes things such as:
* How much money each player has
* Whose turn it is
* What actions are available to take
The rules of the game are baked in to the game state logic. It will not permit an illegal move and can state which moves are legal. After a move is taken, the game state will update itself to reflect any changes.

A **node** is a decision point in the game. When a player must take an action

**model**

**submodel**

**board state**