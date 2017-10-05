Team 11 

Mark Philipp

Joseph Sesate

Steven Che

Jose Garcia

Isaac Fielding

# 1. Introduction <a name="introduction"></a>
TurnBasedStrategy is a 2D game being developed in the Unity Game Engine using C#. The goal is to create a turn-based strategy game similar to the Game Boy Advanced game [Advanced Wars](https://www.youtube.com/watch?v=sMhkcNi-pXI).

The game will allow two players to play against each other. Each player starts with 3 buildings and 2 units. Whenever a player has their turn, they are allowed to move their units and have their units attack enemy units. All units have limited movement range and can only attack once in a turn. Players can take over buildings by occupying them for 3 turns in a row. When a player takes over a building, their income per turn will increase. Players can use their income to purchase new units at their home base to deploy on the battlefield. A player wins when they have taken over all of the enemy's buildings OR if they have the highest score by turn 200. Highest score will be calculated by combining number of units, number of buildings, and amount of currency that a player has on turn 200.

## 1.1 Definitions <a name="definitions"></a>
Player: A player is a user who is a participant in the game. A player will provide input to the game to make behavior happen.

# 2. System Description <a name="systemdescription"></a>
This section will describe the system that must be implemented

## 2.1 Product Perspective <a name="productperspective"></a>
This game will not need to communicate with any external systems by default. Future additions might require communicating with a server for multiplayer across different machines.