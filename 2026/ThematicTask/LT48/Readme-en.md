# LT48 Development of the Black-Box Optimization Framework “Optuna” (Long Term)

## Coding Task
For this theme, solve the following two tasks.
- Task 1: (Undisclosed problem)
- Task 2: Factory Anomaly Detection

Please provide your solution using one of the following languages:
- Python3
- Rust

## Thematic Task
**Question 1**
Write a code example to efficiently perform parallel optimization of the following objective function using Optuna's TPESampler. Ensure that the number of parallel workers is set to 10 and the total number of evaluations is 1,000. Additionally, please explain any key implementation details or specific techniques you used.

```python
import optuna

def objective(trial: optuna.Trial) -> float:
    x = trial.suggest_float("x", -10, 10)
    y = trial.suggest_float("y", -10, 10)
    return (x - 5) ** 2 + (y + 3) ** 2
```

**Question 2**
In the context of Bayesian optimization, the "constant liar" algorithm is a well-known technique for improving parallelization efficiency. Provide an overview of this technique and explain how it is implemented within Optuna's TPESampler by referring to Optuna’s source code available on GitHub (https://github.com/optuna/optuna).
