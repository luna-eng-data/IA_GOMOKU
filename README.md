# IA Gomoku

A Python AI that plays Gomoku (Five in a Row) against a human opponent using Minimax with alpha-beta pruning.

## Overview

The AI plays on a 15x15 board following the **Long Pro** opening variant. The game runs entirely in the terminal. The human chooses their color (black or white) and takes turns against the AI until one side aligns 5 stones or all pieces are placed.

## Features

- **Minimax with alpha-beta pruning** for efficient game tree search
- **Heuristic evaluation** based on:
  - Alignment scoring (sequences of 3, 4, or 5 stones weighted exponentially)
  - Opponent blocking detection (rewards moves that interrupt opponent sequences)
- **Long Pro opening**: first stone placed at center (7,7), second stone restricted to a 7x7 zone
- **Text interface**: board displayed with labeled rows (A–O) and columns (0–14)
- Move input format: `A7`, `H0`, `O14`, etc.

## Requirements

- Python 3.x
- NumPy

```bash
pip install numpy
```

## Usage

```bash
python gomoku_propre.py
```

You will be asked whether you want to play as black (X) or white (O). The AI always plays the opposite color.

## Project Structure

```
IA_GOMOKU/
├── gomoku_propre.py   # Main game file (board, AI, interface)
└── README.md
```

## Implementation Details

| Component | Description |
|---|---|
| Board | 15x15 NumPy array, `-` for empty, `X` for black, `O` for white |
| Search | Minimax with alpha-beta pruning (`limit_prf` controls depth) |
| Evaluation | Alignment counts across rows, columns, diagonals, and anti-diagonals |
| Opening | Long Pro variant enforced via `long_pro()` |
| Terminal test | Win (5 aligned) or draw (no pieces remaining) |

## Skills

Python · AI Algorithms · Minimax · Alpha-Beta Pruning · NumPy
