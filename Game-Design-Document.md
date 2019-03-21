# Game Design Document

## Team and Title Details
- Scott
- Alex 
- Daria

Title: Tic-tac-toe


## Overview of the gameplay

### Description
Players try to get 3 of their symbol in a row. 

### Target platform
Windows

### Visual style
Chalk on a chalkboard theme - fake hand drawn

### Audio style
Fun kids music

## Game screens and flow

![Lab3_Diagram](https://user-images.githubusercontent.com/33645953/54741276-f374c700-4bf8-11e9-9014-71752fa04cca.jpg)
## User Interface
The main gameplay screen will have the tic tac toe board as well as information about the 2 players - such as their names and their symbol.

The interface will display whose turn it is to place a circle or cross.

Clicking with the mouse on the board results in the circle or cross being added to the board. A sound is played and an animation is played. After a small delay the next player can have their turn.

![](https://user-images.githubusercontent.com/48510499/54740863-8f053800-4bf7-11e9-8f86-d31a4e6478c3.png)

## Gameplay
* Game starts with empty 3x3 board.
* Players have a symbol - either X or O and it stays the same for the whole game.
* X or O starts first - this alternates between games.
* On a player's turn they must choose 1 square to place their symbol. They can only place their symbol in a square that is unoccupied by another symbol.
* Once a player finishes their turn, it is the other player's turn.
* The game ends when a player has 3 of their symbol in a row ( horizontal, vertical or diagonal). That player wins that game.
* Alternatively, if neither player gets 3 in a row, the game ends once all squares are occupied.

## Assets

Pictures of:
-tic-tac-toe grid
-background
-x 0 symbols
-navigation buttons

Sounds:
- for choosing the symbol(move)
- for loose screen 
- for win screen 
- splash screen sound

Other assets:
- score board
- instruction board

