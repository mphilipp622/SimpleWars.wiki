Welcome to the TurnBasedStrategy wiki!

Team 11: Mark Philipp, Joseph Sesate, Steven Che, Jose Garcia, Isaac Fielding

# Project Description
TurnBasedStrategy is a 2D game being developed in the Unity Game Engine using C#. The goal is to create a turn-based strategy game similar to the Game Boy Advanced game [Advanced Wars](https://www.youtube.com/watch?v=sMhkcNi-pXI).

The game will allow two players to play against each other. Each player starts with 3 buildings and 2 units. Whenever a player has their turn, they are allowed to move their units and have their units attack enemy units. All units have limited movement range and can only attack once in a turn. Players can take over buildings by occupying them for 3 turns in a row. When a player takes over a building, their income per turn will increase. Players can use their income to purchase new units at their home base to deploy on the battlefield. A player wins when they have taken over all of the enemy's buildings OR if they have the highest score by turn 200. Highest score will be calculated by combining number of units, number of buildings, and amount of currency that a player has on turn 200.

# Code Guidelines
## Variable and Function Naming
Variable names should follow this kind of syntax
_wordWordWord = val;_

the first word of a variable name should be lower-case. Following words should have the first letter upper case. You can use underscores (_) if you want. I tend not to but a lot of people will use _ in variable names.

Function names should follow this syntax
_FunctionName()_

First word has upper-case first letter. Subsequent words have upper-case first letters too. Again, you can use underscores if you want.

**Make sure your variable names are self-describing.**
This example is NOT OK for an integer that holds a sum of two numbers:
int a = num1 + num2;

Do this instead:
int sum = num1 + num1;

or even
int sumOfTwoNumbers = num1 + num2;

## Privacy: Public, Private, Protected
In general, all the variables in your classes should be private. You should create separate functions or C# properties for getting and setting those variables. You only need Getters and Setters if you plan on other scripts needing to access the member variable in question.

Here's an example class:

    class MyClass
    {
        private int num;
        private float pi;

        public int numProperty
        {
            // c# property. Other scripts can call MyClass.numProperty and it will return num. 
            // You can also set num in another script by saying MyClass.numProperty = 5;
            get
            {
                return num;
            }
            set
            {
                num = value;
            }
        }

        void Start()
        {
            pi = 3.14;
        }

        public void GetPi()
        {
            // Other scripts can Get Pi but there is no Set for Pi. Assume we want Pi to be unchanging.
            // No other script can change Pi. Only this class can change Pi. Other scripts can access the value of Pi, 
    though.
            return pi;
        }
    }

## Code Structure and Single Responsibility
[Single Responsibility](https://en.wikipedia.org/wiki/Single_responsibility_principle) refers to a programming guideline. 

It basically says that any class or function should be in charge of dealing with a single task. For instance, if you have a Sum() function. That function should have code that is only necessary for executing a summation.

