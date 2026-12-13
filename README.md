Pairs

A memory match game with cobalt-and-gold tiles, written in Python. Flip two tiles at a time to find the pairs. It has three board sizes, a move counter, a timer, and best scores saved between sessions.

Based on a project I completed in CS 1110 at Cornell.

Run it

Needs Python 3 (tkinter comes with the standard installer from python.org). No packages to install.

python pairs.py
Controls
Click a tile to flip it
Arrow keys move the highlight, Space or Enter flips the highlighted tile
N starts a new game
Easy, Medium, and Hard buttons change the board size
Features
Three board sizes (12, 16, and 24 tiles)
Move counter and timer
Best score for each level, saved in ~/.pairs_best.json
Game rules kept in a separate Game class from the graphics
