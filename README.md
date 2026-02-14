Treasure Island – Python Text Adventure Game
Overview

Treasure Island is a simple command-line text adventure game written in Python. The player makes a sequence of choices that determine whether they find the treasure or lose the game. The project demonstrates fundamental programming concepts such as input handling, conditional logic, and control flow.

Features

ASCII art intro screen for visual appeal

Interactive user input via terminal

Branching story based on player decisions

Multiple endings (win or game over)

Beginner-friendly Python logic

Technologies Used

Language: Python 3

Concepts:

print() statements

input() for user interaction

if-elif-else conditions

String methods like .lower()

How the Game Works

The game starts with an ASCII treasure map.

The player is asked to choose directions (left/right).

Based on the choice, the story progresses through different scenarios:

Lake decision: wait or swim

Door decision: red, yellow, or blue

Only the correct sequence of choices leads to the treasure.

Winning path:

left → wait → yellow

Any other combination results in Game Over.

How to Run the Program

Install Python (version 3.x).

Copy the code into a file named:

treasure_island.py

Open terminal or command prompt.

Run the program:

python treasure_island.py

Follow the on-screen instructions and type your choices.

Example Gameplay
Welcome to Treasure Island
Your mission is to find the treasure.
You're at a cross road. Where do you want to go? left
You've come to a lake. wait or swim? wait
Which colour do you choose? yellow
You found the treasure! You Win!
Learning Objectives

This project helps beginners practice:

Writing interactive console programs

Using nested conditions

Understanding program flow

Handling user input safely

Possible Improvements

Fix case-sensitivity issues in color choice

Add replay option

Add more story paths

Use functions to organize code

Add sound or GUI (Tkinter/Pygame)

Author

Created as a beginner Python practice project for learning conditional logic and user interaction.
