# LT48 ブラックボックス最適化フレームワーク Optuna の開発（長期）

## コーディング課題
このテーマでは、以下の 2 問を解いてください。
- Task 1: (非公開の問題)
- Task 2: 工場の異常検知

コーディング課題の回答にあたっては、以下のいずれかの言語を用いて回答してください。
- Python3
- Rust

## テーマ別課題
**問1**
OptunaのTPESamplerで次の目的関数を、効率的に並列最適化するコード例を記述してください。ただし、並列数は10、総評価回数は1000となるようにしてください。実装上、工夫した点があれば説明を行って下さい。

```python
import optuna

def objective(trial: optuna.Trial) -> float:
    x = trial.suggest_float("x", -10, 10)
    y = trial.suggest_float("y", -10, 10)
    return (x - 5) ** 2 + (y + 3) ** 2
```

**問2**
ベイズ最適化において並列化を効率的に行うための一般的なテクニックとして、“constant liar”という手法が知られています。これがどのような手法かを概説してください。また、本手法がOptunaのTPESamplerにおいてどのように実装されているか、Optunaのソースコードを参照し説明してください。ソースコードは、OptunaのGitHubリポジトリ (https://github.com/optuna/optuna) から入手できます。
