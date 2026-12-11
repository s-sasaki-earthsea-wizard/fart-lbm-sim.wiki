- **Status:** Accepted（2026-12-11 改訂）
- **Date:** 2026-12-11
- **Decided by:** Syota Sasaki（AI の支援を受けて作成）

## 決定

音は、出口の流量 Q の時間変化 dQ/dt から作る。
仮想マイクの圧力は、渦の様子を見る診断に使い、音にはしない。

## 理由

M1 の計算で、仮想マイクが拾うのは音ではないとわかった。

- **渦の圧力を拾う。** マイクの位置では、通り過ぎる渦の圧力が、見積もった音より 2 桁大きい。
- **置き場所がない。** 計算領域のほとんどは[減速層](https://github.com/s-sasaki-earthsea-wizard/fart-lbm-sim/wiki/ADR-0004-Drag-Layer)の中で、層の外は噴流に近すぎる。

声の研究では、振動する弁の音源を脈動する流量とみなすのが標準である（[調査レポート](https://github.com/s-sasaki-earthsea-wizard/fart-lbm-sim/wiki/Flatus-Sound-Mechanism)）。

## 影響

- 出口の流量 Q(t) は、これまでどおり毎ステップ記録する。
- 当初 M1 で出力していた `mic.wav` は、M2 のプログラムから出力しない。

## 改訂の記録

- **2026-12-11:** 当初は、マイクの圧力と dQ/dt の両方を WAV に出力して聴き比べることにしていた。M1 の結果と調査を受けて、dQ/dt だけにした。
