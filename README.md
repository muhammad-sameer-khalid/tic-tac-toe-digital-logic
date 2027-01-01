# Tic Tac Toe – Digital Logic Design

A hardware-based implementation of the classic Tic Tac Toe game, designed using digital logic components in **Proteus Design Suite**.

This project was developed as a graded course project for **Logical Networks** at **Tongji University, Shanghai**, during Fall 2018.

## Overview

The project implements a two-player Tic Tac Toe game using digital logic circuits rather than conventional software programming.

The game board consists of a 3×3 grid represented by nine bi-color LEDs. Each LED represents one cell and displays the moves of both players using different colors.

Players interact with the circuit through push buttons, while the underlying logic stores their moves, evaluates the game state, and determines whether the match ends in a win or a draw.

## Features

- **3×3 Game Board:** Nine bi-color LEDs represent the nine positions on the board.
- **Two-Player Gameplay:** Push buttons allow both players to make their moves.
- **Move Storage:** Flip-flops store the states of individual game positions.
- **Visual Player Identification:** Bi-color LEDs distinguish between the two players.
- **Win Detection:** Digital logic evaluates the board to identify winning conditions.
- **Draw Detection:** The circuit identifies when all positions are occupied without a winner.
- **Match Stopwatch:** Displays the duration of each game.
- **Game Status Indicators:** Separate LEDs indicate a win or draw.

## How It Works

### 1. Player Input

Players interact with the circuit using switches and push buttons. The input logic determines whether a move belongs to the first or second player.

### 2. State Storage

The moves are stored using flip-flops. Each game position has its corresponding stored state, allowing the circuit to retain the players' moves.

### 3. Game Board Display

The outputs of the flip-flops control the nine bi-color LEDs.

Each LED represents a single position on the board, with its color indicating which player has occupied that position.

### 4. Win and Draw Detection

The circuit evaluates the outputs of the flip-flops to check for winning combinations.

If a winning condition is satisfied, the win indicator LED is activated. If all nine positions are occupied without a winning combination, the draw indicator is activated.

### 5. Match Stopwatch

A stopwatch circuit measures and displays the duration of each match.

## Technologies & Components

- **Proteus Design Suite** – Circuit design and simulation.
- **Digital Logic Components** – Implementation of game logic.
- **Flip-Flops** – Storage of player moves and game states.
- **Bi-color LEDs** – Visual representation of the game board.
- **Push Buttons and Switches** – Player inputs.
- **Combinational Logic Gates** – Win and draw condition detection.
- **Stopwatch Circuit** – Match duration measurement.

## Course Information

| Detail | Information |
|---|---|
| Project | Tic Tac Toe – Digital Logic Design |
| Course | Logical Networks |
| University | Tongji University, Shanghai |
| Semester | Fall 2018 |
| Design Environment | Proteus Design Suite |
| Project Type | Academic / Graded Project |

## Repository Contents

The repository contains the project files and related resources for the digital logic implementation.

*Refer to the repository files for the circuit design and simulation resources.*

## License

No license has been specified yet. Please check the original project ownership and licensing before reusing or distributing the design.