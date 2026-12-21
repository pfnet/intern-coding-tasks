## Task 2

工場に置かれたある機械は、一個ずつお菓子を生産します。この機械には $K$ 種類のモード $1, \ldots, K$ があります。モード $i$ で生産されるお菓子の重さは、平均 $\mu_i$、標準偏差 $\sigma$ の正規分布に従う独立な確率変数であるとみなしてよいです。

A machine installed in a factory produces sweets one at a time. This machine has $K$ different operating modes labeled $1, \ldots, K$. The weight of each sweet produced in mode $i$ may be modeled as an independent random variable following a normal distribution with mean $\mu_i$ and standard deviation $\sigma$.

この機械が連続して $N$ 個のお菓子を生産しました。この機械は、最初のお菓子を生産した時点ではモード $1$ であったことが分かっています。しかし、従業員の誰かが途中で誤ってモードを変更していたことが判明しました。あなたは、検品担当の従業員が計測した $N$ 個のお菓子の重さのデータ $a_1, \ldots, a_N$ を利用して、モード変更がどのように行われたか推定してみることにしました。

The machine produced $N$ sweets consecutively. It is known that the machine was in mode $1$ when it produced the first sweet. However, it was later discovered that an employee accidentally changed the mode at some point during production. Using the measured weights of the $N$ sweets, $a_1, \ldots, a_N$, recorded by a quality control employee, you aim to estimate how the mode change occurred.

単純化のため、モード変更が途中一度だけ行われたと仮定します。すなわち、ある $t \in \\{ 2, \ldots, N \\}$ と $x \in \\{ 2, \ldots, K \\}$ が存在し、

- $1$ 個目から $(t - 1)$ 個目のお菓子はモード $1$ で生産された
- $t$ 個目から $N$ 個目のお菓子はモード $x$ で生産された

とします。

For simplicity, assume that the mode was changed exactly once during production. That is, there exist some $t \in \\{ 2,\ldots,N \\}$ and $x \in \\{ 2,\ldots,K \\}$ such that:

* The first $(t - 1)$ sweets were produced in mode $1$
* The $t$-th through $N$-th sweets were produced in mode $x$

さらに事前分布として、 $t$ と $x$ が独立で、それぞれ一様分布に従うと仮定したとき、事後確率が最大となる $(t, x)$ を求めてください。

Furthermore, assuming $t$ and $x$ are independent and each has a uniform prior distribution, determine the pair $(t, x)$ that maximizes the posterior probability.

## 実装の詳細 / Implementation

### 入力ルール / Input Rules

以下のフォーマットの標準入力が与えられます。

The input is given via standard input in the following format:

$N$ $K$ $\sigma$  
$a_1$ $\ldots$ $a_N$  
$\mu_1$ $\ldots$ $\mu_K$

先頭の行に、生産されたお菓子の数 $N$ と機械のモードの種類数 $K$、および全モード共通の標準偏差 $\sigma$ が与えられます。 $N,K$ はともに $2$ 以上 $2 \times 10^5$ 以下の整数です。
2 行目には $N$ 個のお菓子の重さのデータ $a_1, \ldots, a_N$ が与えられます。 $a_i$ は $i$ 番目に生産されたお菓子の重さです。
3 行目には $K$ 種類の各モードの平均 $\mu_1, \ldots, \mu_K$ が与えられます。

The first line contains the number of produced sweets $N$, the number of machine modes $K$, and the standard deviation $\sigma$ common to all modes. Both $N$ and $K$ are integers between $2$ and $2 \times 10^5,$ inclusive.
The second line contains the weight data $a_1, \ldots, a_N$ for the $N$ sweets. $a_i$ represents the weight of the $i$-th produced sweet.
The third line contains the means $\mu_1, \ldots, \mu_K$ for each of the $K$ modes.

全ての $\mu_i$ は互いに異なり、 $\mu_2, \ldots, \mu_K$ は昇順で与えられます（ $\mu_1$ には順序の制約はありません）。
$a_i$, $\mu_i$, $\sigma$ はいずれも $1$ 以上 $10^5$ 以下の数値です。

All $\mu_i$ values are distinct, and $\mu_2, \ldots, \mu_K$ are given in ascending order (there is no ordering constraint on $\mu_1$).
All values $a_i$, $\mu_i$, and $\sigma$ are between $1$ and $10^5,$ inclusive.

なお、用意された全てのテストケースで、事後確率を最大化する $(t, x)$ は一意に定まり、想定される解法において倍精度浮動小数点数を用いた実装で正しく答えを求められます。すなわち、この問題で計算誤差起因の誤りを避けるために任意精度演算などの高度な実装・ライブラリを使用する必要はありません。

Note that for all provided test cases, the pair $(t, x)$ that maximizes the posterior probability is unique, and any implementation using double-precision floating-point numbers can correctly compute the solution according to the expected solution method. In other words, there is no need for advanced implementations or libraries such as arbitrary-precision arithmetic to avoid errors due to computational precision in this problem.

### 出力ルール / Output Rules

1 行目に答えとなる $t, x$ の組を半角空白区切りで出力してください。

Print the solution pair $t, x$ on the first line, separated by a single space.

### 得点 / Score

- テストケースは 100 個存在し、全て公開されています。 **注：選考時にはテストケースを全て受験者に公開しておりました。**
- 2 秒の実行時間制限のもとで正しい結果が出力できたテストケースの個数がそのまま得点になります。
- 全体の 40% のテストケースが $2 \le N \le 50$ かつ $2 \le K \le 50$ を満たします。また、全体の 40% のテストケースが $51 \le N \le 2 \times 10^5$ かつ $2 \le K \le 50$ を満たします。残りの 20% のテストケースには追加の制約はありません。

* There are 100 test cases, all of which are publicly available. **Note: All test cases were visible to applicants during the selection process.**
* Your score will be the number of test cases for which your program outputs the correct result within the 2-second time limit.
* 40% of all test cases satisfy both $2 \le N \le 50$ and $2 \le K \le 50$. Additionally, 40% of all test cases satisfy $51 \le N \le 2 \times 10^5$ and $2 \le K \le 50$. The remaining 20% of test cases have no additional constraints.

## 入出力例 / Input & Output Samples

### 例 1 / Sample 1

標準入力 / Sample Input (`00_sample001.in`)

```plain
6 4 1.25
2.12 5.03 4.48 3.12 1.2 4.1
4 2 3 5.5
```

標準出力 / Sample Output

```plain
4 3
```

事後確率が最大となるのは $(t, x) = (4, 3)$ です。これは、 $a_1, a_2, a_3$ がモード $1$、また $a_4, a_5, a_6$ がモード $3$ で生産されたとみなす場合に対応します。

The posterior probability is maximized at $(t, x) = (4, 3)$.
This corresponds to assuming that $a_1, a_2, a_3$ were produced in mode $1$, and $a_4, a_5, a_6$ were produced in mode $3$.
