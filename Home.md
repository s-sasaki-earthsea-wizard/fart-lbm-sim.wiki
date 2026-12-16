2 次元の格子ボルツマン法でおならの音を計算する [fart-lbm-sim](https://github.com/s-sasaki-earthsea-wizard/fart-lbm-sim) の Wiki。

## 設計の決定（ADR）

| 番号 | 決定 | 状態 |
|---|---|---|
| [ADR-0001](https://github.com/s-sasaki-earthsea-wizard/fart-lbm-sim/wiki/ADR-0001-Viscosity-and-Resolution) | 粘性を空気の約 17 倍に上げ、TRT、τ = 0.51、Δx = 0.125 mm で計算する | Accepted（M3 の前に見直す） |
| [ADR-0002](https://github.com/s-sasaki-earthsea-wizard/fart-lbm-sim/wiki/ADR-0002-Slit-Length) | スリットの長さは 10 mm とし、出口付近だけをモデルにする | Accepted |
| [ADR-0003](https://github.com/s-sasaki-earthsea-wizard/fart-lbm-sim/wiki/ADR-0003-Audio-Sources) | 音は流量の変化 dQ/dt から作り、5 kHz 以上はシュー音に置き換える | Accepted（2026-12-11 改訂） |
| [ADR-0004](https://github.com/s-sasaki-earthsea-wizard/fart-lbm-sim/wiki/ADR-0004-Drag-Layer) | 開放境界の手前に減速層を置く | Accepted |
| [ADR-0005](https://github.com/s-sasaki-earthsea-wizard/fart-lbm-sim/wiki/ADR-0005-Pressure-and-Opening) | M2 は差圧 2.8 kPa、開き 0〜2 mm で計算する | Accepted（仮の値） |
| [ADR-0006](https://github.com/s-sasaki-earthsea-wizard/fart-lbm-sim/wiki/ADR-0006-Moving-Walls) | 動く壁は partially saturated 法で計算し、1 セル傾ける | Accepted |
| [ADR-0007](https://github.com/s-sasaki-earthsea-wizard/fart-lbm-sim/wiki/ADR-0007-Fart-Likeness-Score) | おならっぽさを、試聴に加えて、AudioSet で学習した判定器のスコアと、特徴量の分布でも評価する | Accepted（2026-12-16 改訂。M3 の前に実施する） |

## 調査と試聴

- [試聴の記録](https://github.com/s-sasaki-earthsea-wizard/fart-lbm-sim/wiki/Listening-Tests)（2026-12-11）
- [おならレビュー全集](https://github.com/s-sasaki-earthsea-wizard/fart-lbm-sim/wiki/Listening-Reviews)（2026-12-11）
- [おならの音の発生機構](https://github.com/s-sasaki-earthsea-wizard/fart-lbm-sim/wiki/Flatus-Sound-Mechanism)（2026-12-11）
