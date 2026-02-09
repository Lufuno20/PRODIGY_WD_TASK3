# 🎮 Tic Tac Toe Game – README

## Overview

This is a web-based Tic Tac Toe game with Single Player (AI) and Multiplayer modes.
It includes a scoreboard, end-game animations (GIFs), and persistent scores using browser storage.
The game is built with HTML, CSS, and JavaScript.

# Game Modes
## 1. Single Player (AI)

* Play against the computer
* Tracks:
* Wins
* Losses
* Draws
* Each completed game is saved with:
* Player result (Win / Lose / Draw)
* Date and time played

# 2. Multiplayer

* Players must enter their names before the game starts
* Names replace X and O in the game
* Tracks:
- Player 1 wins
- Player 2 wins
- Draws
- Scores are saved and shown in the scoreboard

# Scoreboard
## Features 

## Separate tabs for:

* AI (Single Player)
* Multiplayer
* Updates in real time after each game
* Groups games by day
* Shows a message when empty:
* “No scores yet”
* Data Storage
* Uses localStorage
* Scores persist after page refresh
* Can be cleared safely without breaking the game
* End Game Screen

# After every game:

* A GIF animation is displayed
* Two buttons appear:
- Restart – starts a new game
- Back – returns to the main menu 

## This works for:

* AI wins
* Multiplayer wins
* Draws

# Controls

* Menu Buttons
- Single Player – start AI game
- Multiplayer – enter names, then start
- Scoreboard – view scores only (no gameplay)

* In-Game Buttons
- Restart – replay current mode
- Back – return to main menu
- Known Behaviors (By Design)
- Scoreboard does not interrupt gameplay
- Opening the scoreboard does not trigger end-game UI
- Multiplayer games cannot start without player names

# Technologies Used 

* HTML
* CSS
* JavaScript
* localStorage (for saving scores)

# How to Run

* Open the project folder
* Double-click *tic-tac-toe.html*
* Play the game in your browser
* No installation required.

# Notes for Developers

AI and Multiplayer scores are stored separately
End-game UI is triggered only by actual game completion
Scoreboard reads only from saved game history
Avoid adding new storage keys unless required

# Author
Created By: Lufuno Dagada

