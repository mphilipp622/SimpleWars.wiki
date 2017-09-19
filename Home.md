Welcome to the TurnBasedStrategy wiki!

Team 11: Mark Philipp, Joseph Sesate, Steven Che, Jose Garcia, Isaac Fielding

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

