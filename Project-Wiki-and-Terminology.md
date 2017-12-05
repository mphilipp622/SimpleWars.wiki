Team 11 
* Mark Philipp
* Joseph Sesate
* Steven Che
* Jose Garcia
* Isaac Fielding

# Table of Contents
1. [Introduction](#introduction)
    
    1.1 [Definitions](#definitions)
    

2. [Description](#description)

3. [Functional Requirements](#functionalrequirements)

4. [Tools and Libraries](#toolsandlibraries)

   4.1 [Unity](#unity)

   4.2 [Visual Studio](#visualstudio)

   4.3 [Clip Studio Paint](#clipstudiopaint)

   4.4 [Github](#github)

   4.5 [Draw.io](#drawio)

   4.6 [Google Drive](#googledrive)

   4.7 [Audacity](#audacity)


# 1. Introduction <a name="introduction"></a>

## Description<a name="description"></a>

TurnBasedStrategy is a 2D game being developed in the Unity Game Engine using C#. The goal is to create a turn-based strategy game similar to the Game Boy Advanced game [Advanced Wars](https://www.youtube.com/watch?v=sMhkcNi-pXI).

The game will allow two players to play against each other. Each player starts with 3 buildings and 2 units. Whenever a player has their turn, they are allowed to move their units and have their units attack enemy units. All units have limited movement range and can only attack once in a turn. Players can take over buildings by occupying them for 3 turns in a row. When a player takes over a building, their income per turn will increase. Players can use their income to purchase new units at their home base to deploy on the battlefield. A player wins when they have taken over all of the enemy's buildings OR if they have the highest score by turn 200. Highest score will be calculated by combining number of units, number of buildings, and amount of currency that a player has on turn 200.

## Definitions <a name="definitions"></a>
### Game Development Terminology <a name="gamedevelopmentterminology "></a>

* **Player**: A player is a user who is a participant in the game. A player will provide input to the game to make behavior happen.

* **Sprite**: A image used as a visual representation of the game object.

* **Assets**: Visual mediums, usually artwork, used to represent various objects in the game.

* **Frame**: An individual image, usually used for animation.

* **Animation**: A series of frames played to visually represent actions, for example, walking.

### Gameplay Terminology <a name="gamedevelopmentterminology "></a>
* **Unit**: A unit is a game object that interacts with other units and the environment.

* **Tank**: A specific type of unit.

* **Soldier**: A specific type of unit.

* **Jet**: A specific type of unit.

* **Building**: A game object in the environment that interacts with units.

* **Money**: In-game currency used to purchase units.

* **Turn**: A period of time reserved for each player to conduct their respective actions.

* **Win Condition**: A condition that determines who is the winner based on certain criteria.

# 2. System Description <a name="systemdescription"></a>
This section will describe the system that must be implemented

### 2.1 Product Perspective <a name="productperspective"></a>
This game will not need to communicate with any external systems by default. Future additions might require communicating with a server for multiplayer across different machines.

### 2.2 Product Functions<a name="productfunctions"></a>
The user will be able to play a game with another user.

### 2.3 Product Constraints<a name="productconstraints"></a>
The main constraint is having access to an operation system, like Windows for example.

### 2.4 User Characteristics<a name="usercharacteristics"></a>
The main characteristic will be the user interacting with the game's environment for their actions, such as selecting, moving, and attacking units.


### 2.5 Dependencies<a name="depandencies"></a>
The game is dependent hardware that runs an operating system.

## 3. Functional Requirements<a name="functionalrequirements"></a>

### 3.0 FR0<a name="fr0"></a>
TITLE: Download<br>
DESC: User must be able to download software through a website. This will likely happen using itch.io.<br>
RAT: in order to download program to use it.<br>
DEP: none<br>

### 3.1 FR1<a name="fr1"></a>
TITLE: Main Menu<br>
DESC: When the user first runs the downloaded program, the program will load a main menu scene. This scene will consist of a "Play" button that can be pressed by the user.<br>
RAT: in order to begin a map load process<br>
DEP: Download<br>

### 3.2 FR2<a name="fr2"></a>
TITLE: Load Map<br>
DESC: Upon clicking the "Play" button on the main menu, the program should begin loading a normal game scene. A normal game scene will consist of a tiled map. Each tile will have a sprite. Some tiles will have buildings on them. Both players will start with several units and 3 buildings. A map selection feature may be implemented later.<br>
RAT: in order to start the game<br>
DEP: Main Menu<br>

### 3.3 FR3<a name="fr3"></a>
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

### 3.4 FR4<a name="fr4"></a>
TITLE: Select Unit<br>
DESC: User can click on units in their army. They can only click on units that can still move to an adjacent tile or who haven't attacked yet in the current turn.<br>
RAT: in order to move units and attack enemies<br>
DEP: Game Loop<br>

### 3.5 FR5<a name="fr5"></a>
TITLE: Building<br>
DESC: User can place units onto buildings in order to capture them. Buildings will give the user more gold per turn.<br>
RAT: In order to generate more gold.<br>
DEP: Player<br>

### 3.6 FR6<a name="fr6"></a>
TITLE: Unit Generation<br>
DESC: User can select buildings in their possession and the user interface bar will display constructible units. The user can only do this if there are no units occupying the building tile. The user interface bar will gray out any units that are not affordable. User currency will be decremented after creating the unit. The newly generated unit will not be able to move on the current turn. <br>
RAT: In order to generate units from buildings<br>
DEP:Game Loop<br>

### 3.7 FR7<a name="fr7"></a>
TITLE: Economy Refresh<br>
DESC: A system that takes into account the amount of buildings a player has and updates their current money reserve in order for them to buy troops. <br>
RAT: In order to allow player to continuously purchase troops <br>
DEP:End Turn<br>

### 3.8 FR8<a name="fr8"></a>
TITLE: Unit Refresh<br>
DESC: A function that changes for the values of each players unit at the beginning of each turn. <br>
RAT: In order to allow the player to make moves during their turn.<br>
DEP:End Turn<br>

### 3.9 FR9<a name="fr9"></a>
TITLE: Unit Lock<br>
DESC:This locks the opposing teams units from being clicked on. <br>
RAT: To prevent unintended movements of enemy units<br>
DEP:: None<br>

### 3.10 FR10<a name="fr10"></a>
TITLE: Building Capture<br>
DESC: A function that takes into account whether or not the buildings on the map have been captured. <br>
RAT: This is to keep track of economy bonuses and domination victory counters<br>
DEP:Attack Sequence<br>

### 3.11 FR11<a name="fr11"></a>
TITLE: User Input<br>
DESC: Tracks what the user is doing and allows them to work within the User interface. <br>
RAT: The user needs to be able to interact with the game.<br>
DEP:None<br>

### 3.12 FR12<a name="fr12"></a>
TITLE: Tile Click<br>
DESC: Part of the User Interface allowing the user to start moving units. <br>
RAT:The user is going to need to interact with the map.<br>
DEP: User Input<br>

### 3.13 FR13<a name="fr13"></a>
TITLE: Attack Sequence<br>
DESC: A set of calculations that determine the battle outcome.  <br>
RAT: This is done so the user can destroy enemy units<br>
DEP: Tile Click<br>

### 3.14 FR14<a name="fr14"></a>
TITLE: Move Sequence<br>
DESC: The user will click the open tiles and the unit will move to after a tile check is completed and the new tile is open the unit can take the new position. <br>
RAT: The user will be able to move his units around the map.<br>
DEP:Unit Select / Tile Click <br>

### 3.15 FR15<a name="fr15"></a>
TITLE: Blocked Sequence<br>
DESC: This will prevent the user from moving onto an unmovable tile or onto friendly units already occupied space. <br>
RAT: This will prevent units from moving onto friendly units because unit stacking is not a part of this game.<br>
DEP: Unit Select / Tile Click<br>

### 3.16 FR16<a name="fr16"></a>
TITLE: Unit Build Menu<br>
DESC: A menu that is interactive that allows for the user to access units for him to build <br>
RAT: This will allow units to add units to the map<br>
DEP: Purchasable units.<br>

### 3.17 FR17<a name="fr17"></a>
TITLE: Purchasable units<br>
DESC: A function that runs determining whether or not units in the users list can be purchased and placed on the board. <br>
RAT: This will allow for the unit menu to be updated and display units that can be used and not cause confusion.<br>
DEP: Economy update<br>

### 3.18 FR18<a name="fr18"></a>
TITLE: Select Spawn Tiles<br>
DESC: Once a unit is selected the tiles on the map will become a different color displaying which tiles are available for spawning depending on the nearby buildings. <br>
RAT: This will make it easy for the user to determine where to place units<br>
DEP: Unit Build Unit<br>

### 3.19 FR19<a name="fr19"></a>
TITLE: Spawn Unit<br>
DESC: Once the tile is clicked the unit will appear on the selected tile.  <br>
RAT: This allows for the user to have more units on the battlefield. <br>
DEP: Select Spawn Tiles. <br>

### 3.20 FR20<a name="fr20"></a>
TITLE: Check Turn Counter <br>
DESC: The turn counter will constantly track and display which turn the users are on and allow for a Time Victory to be achieved <br>
RAT: This is to let the players know which turn they are on and allow for a time victory to take place. <br>
DEP: End Turn. <br>

### 3.21 FR21<a name="fr21"></a>
TITLE: Check Domination Victory<br>
DESC:This will check to see if the enemy HQ has been destroyed <br>
RAT: This is a victory condition that will cause the game to end.<br>
DEP: End Turn<br>

### 3.22 FR22<a name="fr22"></a>
TITLE: Win Sequence<br>
DESC:The menu that will display the winner. <br>
RAT: This will allow a clear winner to be shown and let the end of the game to be completed<br>
DEP: Economy update<br>

### 3.23 FR23<a name="fr23"></a>
TITLE: Return to Main Menu<br>
DESC: A button that will take users from the win menu to the main menu and allow the process to begin again.  <br>
RAT: This will prevent the game from dropping into an unending state <br>
DEP: Win Sequence<br>

### 3.24 FR24<a name="fr24"></a>
TITLE: End Turn <br>
DESC: A button that triggers the end of a players turn and allows the next player to become in control, this will also be the trigger for many other functions within the game. <br>
RAT: This is the flag that will be set that allows the game to continue moving<br>
DEP: User Input<br>

### 3.25 FR25<a name="fr25"></a>
TITLE: Background Music <br>
DESC: Music starts playing when you start the game. Music changes after a set amount of turn played. <br>
RAT: In order to enjoy the game.<br>
DEP: User Input<br>

### 3.26 FR26<a name="fr26"></a>
TITLE: Sound Effects<br>
DESC: When a unit moves onto a different tile, an appropriate sound shall be played. When a unit attacks another unit, an appropriate sound effect will be played. <br>
RAT: In order to give auditory cues.<br>
DEP: User Input<br>

# 4. Tools and Libraries<a name="toolsandlibraries"></a>
### Unity <a name="unity"></a>
Unity is a game development platform widely used in game development for 2D, 3D, VR, and AR games and applications. Programming languages include Javascript and C#

### Visual Studio <a name="visualstudio"></a>
Visual Studio is a Integrated Development Environment used for writing, running, and debugging code. It also offers plugins that interact with Unity and its respective libraries. It is used for writing our scripts in C#.

### Clip Studio Paint <a name="clipstudiopaint"></a>
Clip Studio Paint is a digital art application used by digital artists. It provides features that include asset building, illustration layers, and animation timelines. It is used to create and animate our sprites for our game objects.

### Github <a name="github"></a>
A collaboration platform used to share and update code as well as maintaining project objectives.

### Draw.io <a name="drawio"></a>
A diagram platform used to help create our UML charts.

### Google Drive <a name="googledrive"></a>
A collaboration platform by Google used to share game development ideas.

### Audacity <a name="audacity"></a>
A platform used for creating and editing audio files, used for our game sound effects and soundtrack.