- **Status:** Accepted
- **Date:** 2026-12-11
- **Decided by:** Syota Sasaki（AI の支援を受けて作成）

## 決定

スリットの長さ（流れ方向）は 10 mm とする。
肛門管の全長ではなく、出口付近だけをモデルにしたものと割り切る。

## 理由

実際の肛門管は 3〜4 cm ほどある（一般的な目安で、文献は確認していない）。
しかし[空気より高い粘性を使う](https://github.com/s-sasaki-earthsea-wizard/fart-lbm-sim/wiki/ADR-0001-Viscosity-and-Resolution)ため、スリットを長くすると壁の摩擦が実物以上に効き、流れが弱くなりすぎる。

## 見直す条件

うまくいかなかった場合に、その時点で長さを考え直す。
