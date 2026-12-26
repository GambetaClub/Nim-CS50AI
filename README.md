<p align="center"><img src=".github/icon.svg" width="96" height="96" alt="Nim-CS50AI icon"></p>

<div align="center">

# Nim

**An AI that teaches itself to play Nim through reinforcement learning.**

</div>

Coursework: the *Nim* project of Harvard's [CS50 AI](https://cs50.harvard.edu/ai/).

## How it works

The AI plays 10,000 games against itself and updates a Q-learning table after each move. Then you play against it in the terminal.

During training every move is currently random, because `choose_action` weighs the `epsilon` flag instead of `self.epsilon`.

## How to run

```sh
python play.py
```

## Credits

- Course starter code: the `Nim` game, the `NimAI` setup and `update`, `train`, `play` and `play.py`.
- Mine: `get_q_value`, `update_q_value`, `best_future_reward`, `choose_action` and a helper for listing actions. `test.py` is a scratch script.
