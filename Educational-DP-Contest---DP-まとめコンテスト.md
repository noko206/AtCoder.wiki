## これは何？

[Educational DP Contest / DP まとめコンテスト](https://atcoder.jp/contests/dp/tasks) の要点や感想をまとめたページです。

## 問題

### [R - Walk](https://atcoder.jp/contests/dp/tasks/dp_r)

★解説AC★

行列累乗。

$dp[n][i][j]:=$ 頂点 $i$ から 頂点 $j$ へ行く長さ $n$ のパスの個数

と定義したとき、状態遷移は以下のようになる。

$dp[n][i][j]=\sum_k dp[n-1][i][k]*a[k][j]$

天才をすると、これが行列の積で書けることがわかって、<br>
$A^K$ の各成分の合計が答えとなることがわかる。

コツとしては、↓らしい……。

* 制約を見る
  * $N \le 50$ や、 $K$ が $10^9, 10^{18}$ みたいな場合は、サイズ $N^2$ の行列を $K$ 乗したら解けるかも
* 繰り返しに着目
  * 同じ状態遷移を繰り返すものは行列累乗かも

https://atcoder.jp/contests/dp/submissions/49358404

↑ 行列の掛け算と累乗の計算をするライブラリを作った（パクった）。