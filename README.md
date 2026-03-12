# Pong Game

A classic Pong game implementation in Python using the Turtle graphics library.

## Overview

This is a two-player Pong game where players control paddles to hit a ball back and forth across the screen. The game keeps track of scores and features progressive difficulty as the ball gets hit more times.

## Features

- **Two-Player Gameplay**: Left and right paddles controlled by different players
- **Score Tracking**: Real-time scoreboard display showing both players' scores
- **Ball Physics**: 
  - Bounces off top and bottom walls
  - Bounces off paddles with increasing speed
  - Resets position when a player misses
- **Progressive Difficulty**: Ball speed increases with each paddle hit
- **Smooth Graphics**: Built with Python's Turtle graphics library

## Requirements

- Python 3.x
- Turtle graphics library (included with Python standard library)

## Installation

1. Clone or download this project to your local machine
2. Navigate to the project directory:
   ```bash
   cd pong_game
   ```

## How to Play

Run the game with:
```bash
python main.py
```

### Controls

- **Right Paddle** (Right side of screen):
  - `Up Arrow` - Move paddle up
  - `Down Arrow` - Move paddle down

- **Left Paddle** (Left side of screen):
  - `W` - Move paddle up
  - `S` - Move paddle down

### Game Rules

- The ball bounces off the top and bottom walls automatically
- Players must use their paddles to bounce the ball back
- If a player fails to hit the ball, the opponent scores a point
- The ball resets to the center after a point is scored
- The ball speed increases slightly with each successful paddle hit, making the game progressively harder

## File Structure

- **main.py** - Main game loop and collision detection
- **paddle.py** - Paddle class for player-controlled paddles
- **ball.py** - Ball class with movement and bounce mechanics
- **scoreboard.py** - Scoreboard class for tracking and displaying scores

## Project Structure

```
pong_game/
├── main.py           # Game initialization and main loop
├── paddle.py         # Paddle class definition
├── ball.py           # Ball class definition
├── scoreboard.py     # Scoreboard class definition
└── README.md         # This file
```

## Technical Details

### Classes

#### Paddle
- Inherits from Turtle
- Methods: `go_up()`, `go_down()`
- Position-based movement with step size of 20 units

#### Ball
- Inherits from Turtle
- Methods: `move()`, `bounce_y()`, `bounce_x()`, `reset_position()`
- Initial speed: 0.1 seconds per frame
- Speed increases by 10% with each paddle bounce

#### Scoreboard
- Inherits from Turtle
- Tracks scores for both left and right players
- Methods: `update_scoreboard()`, `l_point()`, `r_point()`


## License

Free to use and modify for educational purposes.

