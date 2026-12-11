2 次元の格子ボルツマン法でおならの音を計算する [fart-lbm-sim](https://github.com/s-sasaki-earthsea-wizard/fart-lbm-sim) の Wiki。

## 設計の決定（ADR）

| 番号 | 決定 | 状態 |
|---|---|---|
| [ADR-0001](https://github.com/s-sasaki-earthsea-wizard/fart-lbm-sim/wiki/ADR-0001-Viscosity-and-Resolution) | 粘性を空気の約 17 倍に上げ、TRT、τ = 0.51、Δx = 0.125 mm で計算する | Accepted（M3 の前に見直す） |
| [ADR-0002](https://github.com/s-sasaki-earthsea-wizard/fart-lbm-sim/wiki/ADR-0002-Slit-Length) | スリットの長さは 10 mm とし、出口付近だけをモデルにする | Accepted |
| [ADR-0003](https://github.com/s-sasaki-earthsea-wizard/fart-lbm-sim/wiki/ADR-0003-Audio-Sources) | 音は仮想マイクの圧力と流量の変化 dQ/dt の両方から作る | Accepted |
