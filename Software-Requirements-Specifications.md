Team 11 

Mark Philipp

Joseph Sesate

Steven Che

Jose Garcia

Isaac Fielding

# Table of Contents
1. [Introduction](#introduction)
    
    1.1 [Definitions](#definitions)

2. [System Description](#systemdescription)

    2.1 [Product Perspective](#productperspective)

3. [Functional Requirements](#functionalrequirements)

# 1. Introduction <a name="introduction"></a>
TurnBasedStrategy is a 2D game being developed in the Unity Game Engine using C#. The goal is to create a turn-based strategy game similar to the Game Boy Advanced game [Advanced Wars](https://www.youtube.com/watch?v=sMhkcNi-pXI).

The game will allow two players to play against each other. Each player starts with 3 buildings and 2 units. Whenever a player has their turn, they are allowed to move their units and have their units attack enemy units. All units have limited movement range and can only attack once in a turn. Players can take over buildings by occupying them for 3 turns in a row. When a player takes over a building, their income per turn will increase. Players can use their income to purchase new units at their home base to deploy on the battlefield. A player wins when they have taken over all of the enemy's buildings OR if they have the highest score by turn 200. Highest score will be calculated by combining number of units, number of buildings, and amount of currency that a player has on turn 200.

## 1.1 Definitions <a name="definitions"></a>
Player: A player is a user who is a participant in the game. A player will provide input to the game to make behavior happen.

# 2. System Description <a name="systemdescription"></a>
This section will describe the system that must be implemented

## 2.1 Product Perspective <a name="productperspective"></a>
This game will not need to communicate with any external systems by default. Future additions might require communicating with a server for multiplayer across different machines.

# 3. Functional Requirements<a name="functionalrequirements"></a>

## 3.0 FR0<a name="fr0"></a>
TITLE: Download<br>
DESC: User must be able to download software through a website. This will likely happen using itch.io.<br>
RAT: in order to download program to use it.<br>
DEP: none<br>

## 3.1 FR1<a name="fr1"></a>
TITLE: Main Menu<br>
DESC: When the user first runs the downloaded program, the program will load a main menu scene. This scene will consist of a "Play" button that can be pressed by the user.<br>
RAT: in order to begin a map load process<br>
DEP: Download<br>

## 3.2 FR2<a name="fr2"></a>
TITLE: Load Map<br>
DESC: Upon clicking the "Play" button on the main menu, the program should begin loading a normal game scene. A normal game scene will consist of a tiled map. Each tile will have a sprite. Some tiles will have buildings on them. Both players will start with several units and 3 buildings. A map selection feature may be implemented later.<br>
RAT: in order to start the game<br>
DEP: Main Menu<br>

## 3.3 FR3<a name="fr3"></a>
TITLE: Game Loop<br>
DESC: The core loop of the gameplay is as follows:

1. Player 1's turn begins

2. Player 1 can move units, attack enemies, purchase units

3. Player 1 ends turn

4. Player 2's turn begins

5. Player 2 can move units, attack enemies, purchase units

6. Player 2 ends turn

This process loops until the win condition is met, which will be discussed in another FR.<br>
RAT: in order to create a looping game state<br>
DEP: Load Map<br>

## 3.4 FR4<a name="fr4"></a>
TITLE: Select Unit<br>
DESC: User can click on units in their army. They can only click on units that can still move to an adjacent tile or who haven't attacked yet in the current turn.<br>
RAT: in order to move units and attack enemies<br>
DEP: Game Loop<br>

## 3.5 FR5<a name="fr5"></a>
TITLE: Building<br>
DESC: User can place units onto buildings in order to capture them. Buildings will give the user more gold per turn.<br>
RAT: In order to generate more gold.<br>
DEP: Player<br>

## 3.6 FR6<a name="fr6"></a>
TITLE: Unit Generation<br>
DESC: User can select buildings in their possession and the user interface bar will display constructible units. The user can only do this if there are no units occupying the building tile. The user interface bar will gray out any units that are not affordable. User currency will be decremented after creating the unit. The newly generated unit will not be able to move on the current turn. <br>
RAT: In order to generate units from buildings<br>
DEP:Game Loop<br>

## 3.7 FR6<a name="fr6"></a>
TITLE: Main Menu<br>
DESC: A Screen that waits for the user to press a button in order to start the boot sequence <br>
RAT: In order for user to not be dropped right into the game and add cosmetic appeal. <br>
DEP:None<br>

## 3.8 FR6<a name="fr6"></a>
TITLE: Unit Generation<br>
DESC: User can select buildings in their possession and the user interface bar will display constructible units. The user can only do this if there are no units occupying the building tile. The user interface bar will gray out any units that are not affordable. User currency will be decremented after creating the unit. The newly generated unit will not be able to move on the current turn. <br>
RAT: In order to generate units from buildings<br>
DEP:Game Loop<br>

## 3.9 FR6<a name="fr6"></a>
TITLE: Unit Generation<br>
DESC: User can select buildings in their possession and the user interface bar will display constructible units. The user can only do this if there are no units occupying the building tile. The user interface bar will gray out any units that are not affordable. User currency will be decremented after creating the unit. The newly generated unit will not be able to move on the current turn. <br>
RAT: In order to generate units from buildings<br>
DEP:Game Loop<br>

## 3.10 FR6<a name="fr6"></a>
TITLE: Unit Generation<br>
DESC: User can select buildings in their possession and the user interface bar will display constructible units. The user can only do this if there are no units occupying the building tile. The user interface bar will gray out any units that are not affordable. User currency will be decremented after creating the unit. The newly generated unit will not be able to move on the current turn. <br>
RAT: In order to generate units from buildings<br>
DEP:Game Loop<br>

## 3.11 FR6<a name="fr6"></a>
TITLE: Unit Generation<br>
DESC: User can select buildings in their possession and the user interface bar will display constructible units. The user can only do this if there are no units occupying the building tile. The user interface bar will gray out any units that are not affordable. User currency will be decremented after creating the unit. The newly generated unit will not be able to move on the current turn. <br>
RAT: In order to generate units from buildings<br>
DEP:Game Loop<br>

## 3.12 FR6<a name="fr6"></a>
TITLE: Unit Generation<br>
DESC: User can select buildings in their possession and the user interface bar will display constructible units. The user can only do this if there are no units occupying the building tile. The user interface bar will gray out any units that are not affordable. User currency will be decremented after creating the unit. The newly generated unit will not be able to move on the current turn. <br>
RAT: In order to generate units from buildings<br>
DEP:Game Loop<br>

## 3.13 FR6<a name="fr6"></a>
TITLE: Unit Generation<br>
DESC: User can select buildings in their possession and the user interface bar will display constructible units. The user can only do this if there are no units occupying the building tile. The user interface bar will gray out any units that are not affordable. User currency will be decremented after creating the unit. The newly generated unit will not be able to move on the current turn. <br>
RAT: In order to generate units from buildings<br>
DEP:Game Loop<br>

## 3.14 FR6<a name="fr6"></a>
TITLE: Unit Generation<br>
DESC: User can select buildings in their possession and the user interface bar will display constructible units. The user can only do this if there are no units occupying the building tile. The user interface bar will gray out any units that are not affordable. User currency will be decremented after creating the unit. The newly generated unit will not be able to move on the current turn. <br>
RAT: In order to generate units from buildings<br>
DEP:Game Loop<br>

## 3.15 FR6<a name="fr6"></a>
TITLE: Unit Generation<br>
DESC: User can select buildings in their possession and the user interface bar will display constructible units. The user can only do this if there are no units occupying the building tile. The user interface bar will gray out any units that are not affordable. User currency will be decremented after creating the unit. The newly generated unit will not be able to move on the current turn. <br>
RAT: In order to generate units from buildings<br>
DEP:Game Loop<br>

## 3.16 FR6<a name="fr6"></a>
TITLE: Unit Generation<br>
DESC: User can select buildings in their possession and the user interface bar will display constructible units. The user can only do this if there are no units occupying the building tile. The user interface bar will gray out any units that are not affordable. User currency will be decremented after creating the unit. The newly generated unit will not be able to move on the current turn. <br>
RAT: In order to generate units from buildings<br>
DEP:Game Loop<br>

## 3.17 FR6<a name="fr6"></a>
TITLE: Unit Generation<br>
DESC: User can select buildings in their possession and the user interface bar will display constructible units. The user can only do this if there are no units occupying the building tile. The user interface bar will gray out any units that are not affordable. User currency will be decremented after creating the unit. The newly generated unit will not be able to move on the current turn. <br>
RAT: In order to generate units from buildings<br>
DEP:Game Loop<br>

## 3.18 FR6<a name="fr6"></a>
TITLE: Unit Generation<br>
DESC: User can select buildings in their possession and the user interface bar will display constructible units. The user can only do this if there are no units occupying the building tile. The user interface bar will gray out any units that are not affordable. User currency will be decremented after creating the unit. The newly generated unit will not be able to move on the current turn. <br>
RAT: In order to generate units from buildings<br>
DEP:Game Loop<br>

## 3.19 FR6<a name="fr6"></a>
TITLE: Unit Generation<br>
DESC: User can select buildings in their possession and the user interface bar will display constructible units. The user can only do this if there are no units occupying the building tile. The user interface bar will gray out any units that are not affordable. User currency will be decremented after creating the unit. The newly generated unit will not be able to move on the current turn. <br>
RAT: In order to generate units from buildings<br>
DEP:Game Loop<br>

## 3.20 FR6<a name="fr6"></a>
TITLE: Unit Generation<br>
DESC: User can select buildings in their possession and the user interface bar will display constructible units. The user can only do this if there are no units occupying the building tile. The user interface bar will gray out any units that are not affordable. User currency will be decremented after creating the unit. The newly generated unit will not be able to move on the current turn. <br>
RAT: In order to generate units from buildings<br>
DEP:Game Loop<br>


Will add more functional requirements shortly - Mark