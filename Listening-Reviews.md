2026-12-11 に、計算したおならの音をプロジェクトの作者が聴き、その場で書いた感想の全文。

言葉は原文のままで、時刻は聴いた音声ファイルの中の位置を表す。
音の条件と結果のまとめは[試聴の記録](https://github.com/s-sasaki-earthsea-wizard/fart-lbm-sim/wiki/Listening-Tests)にある。
聴いた音は、各節の「音」のリンクから取得できる（GitHub 上では再生できず、ダウンロードになる）。
ファイルの作り方は[`sounds/listening/`](https://github.com/s-sasaki-earthsea-wizard/fart-lbm-sim/tree/3149522a3fa64724f8d45ef7d51785b71d7b0adf/sounds/listening)にある。

> あと、自分で言うのも変だけど、わたしのおならレビュー、記録に残してもらえますか？
> 後から笑い話にできそうなので

## 最初の音: 固定スリット

壁が動かないスリットから、ガスを噴き出させた（Milestone 1）。
音: [`0_m1_dqdt.wav`](https://github.com/s-sasaki-earthsea-wizard/fart-lbm-sim/blob/3149522a3fa64724f8d45ef7d51785b71d7b0adf/sounds/listening/0_m1_dqdt.wav)、[`0_m1_mic.wav`](https://github.com/s-sasaki-earthsea-wizard/fart-lbm-sim/blob/3149522a3fa64724f8d45ef7d51785b71d7b0adf/sounds/listening/0_m1_mic.wav)

> まぁなんかおならみたいな音じゃなくてマイクが切れた時みたいなノイズですね。

**この後:** 人体の仕組みを調べ直した（[調査レポート](https://github.com/s-sasaki-earthsea-wizard/fart-lbm-sim/wiki/Flatus-Sound-Mechanism)）。
固定スリットには流れを断続させる弁が無いとわかり、壁を動かすことにした。

## 第 1 回: 壁を動かしてみる

14 通りの動きを、簡易モデルで音にした。
音: [`1_aperture_trial.wav`](https://github.com/s-sasaki-earthsea-wizard/fart-lbm-sim/blob/3149522a3fa64724f8d45ef7d51785b71d7b0adf/sounds/listening/1_aperture_trial.wav)（このレビューの後に直した 0:16 の音は [`1_hiss_after_fix.wav`](https://github.com/s-sasaki-earthsea-wizard/fart-lbm-sim/blob/3149522a3fa64724f8d45ef7d51785b71d7b0adf/sounds/listening/1_hiss_after_fix.wav)）

> 0:08がすごいおならっぽいですねw
> 0:09はちょっと下痢の時の音みたいw
>
> すみません、ゲラゲラ笑いながら聞いてしまいましたw

続けて、もう 1 つ。

> 0:16も電子音ぽくはあるけどおならに近い感じ。
> baseもlbmも単独ではおならっぽくなくて、それ以外の効果を加えるとおならっぽくなっていく感じがします

| 時刻 | 音 |
|---|---|
| 0:08 | 閉じる周期と開き幅が不規則（110 Hz） |
| 0:09 | もっと低く、もっと不規則（45 Hz） |
| 0:16 | 規則的な動きに、シュー音を足したもの |
| base | 規則的な動き（150 Hz） |
| lbm | base と同じ動きで、空気の粘性を LBM と同じにしたもの |

**この後:** 0:08 の何が効いているのかを、1 つずつ切り分けることにした。

## 第 2 回: 効果を 1 つずつ足す

音: [`2_aperture_trial2.wav`](https://github.com/s-sasaki-earthsea-wizard/fart-lbm-sim/blob/3149522a3fa64724f8d45ef7d51785b71d7b0adf/sounds/listening/2_aperture_trial2.wav)

| 時刻 | 音 | レビュー |
|---|---|---|
| 0:00 | 規則的 | ただの電子音、ブザーに聞こえる |
| 0:01 | 周期だけ不規則 | 最初に比べておならっぽくなるけどまだ電子音 |
| 0:03 | 開き幅だけ不規則 | 電子音っぽいブザー |
| 0:04 | 両方が不規則 | おならっぽい |
| 0:05 | 両方が控えめに不規則 | 規則的なものほどではないけど電子音に聞こえる |
| 0:06 | 0:04 とシュー音 | おならっぽい |
| 0:08 | 0:04 と、強いシュー音 | ちょっと中身まで出てそうな音 |
| 0:09 | 0:06 で、音程が下がる | なんか急にリアルなおならっぽくなってきた |
| 0:10 | 0:09 を 0.35 秒に短くしたもの | 一発ブッって感じがおならっぽい |
| 0:11 | 0:06 の粘性を LBM と同じにしたもの | 0:09と味わいは違うけどおならの音 |

> 1番は難しいけど、0:09と0:10が甲乙つけがたい感じのおなららしさ
> 0:06と0:11は違って聞こえる、0:11の方がおならに近く聞こえる

**この後:** 0:09 と 0:10 の動きを LBM に渡した。
0:11 のほうが近いという感想から、粘性は[ADR-0001](https://github.com/s-sasaki-earthsea-wizard/fart-lbm-sim/wiki/ADR-0001-Viscosity-and-Resolution) のままにした。

## 第 3 回: いよいよ LBM

音: [`3_m2_compare.wav`](https://github.com/s-sasaki-earthsea-wizard/fart-lbm-sim/blob/3149522a3fa64724f8d45ef7d51785b71d7b0adf/sounds/listening/3_m2_compare.wav)

| 時刻 | 音 | レビュー |
|---|---|---|
| 0:00 | LBM、0.35 秒 | おならっぽい |
| 0:01 | 同じ動きの簡易モデル | 我慢したけど漏れたおならっぽい |
| 0:02 | LBM、0.8 秒 | おならっぽい |
| 0:03 | 同じ動きの簡易モデル | 中身が出てそう |
| 0:05 | LBM、規則的な動き | ただの電子音のブザー |
| 0:06 | 0:00 の 4 kHz 以上をカット | 0:05よりおならっぽいけど、ブザーっぽい |
| 0:07 | 0:02 の 4 kHz 以上をカット | ブザーっぽさは低減されてるけど、おならっぽさは前半ほど出ない |

> LBM使っても規則正しい動きだと電子音になる、不規則さが鍵っぽい。
> 簡易モデルより
> 特定の高周波をカットするとおならっぽさは減ってしまう、気がする

**この後:** 高い音をカットするのをやめた。
カットした帯域はほとんどが計算上の雑音だったので、正体のわかる音に置き換えることにした。

## 第 4 回: シュー音というスパイス

音: [`4_m2_hiss.wav`](https://github.com/s-sasaki-earthsea-wizard/fart-lbm-sim/blob/3149522a3fa64724f8d45ef7d51785b71d7b0adf/sounds/listening/4_m2_hiss.wav)

| 時刻 | 音 | レビュー |
|---|---|---|
| 0:00 | 第 3 回の 0:02 | まずベースではあるけど、おならっぽい音になってる |
| 0:01 | 5 kHz 以上をシュー音に置き換え | 違うタイプだけど十分おならっぽい |
| 0:03 | 同じく、2 倍のシュー音 | 十分おならっぽい、2番目と3番目はおなららしさが増してて、シュー音が多分いいスパイスになってる |
| 0:04 | 5 kHz 以上をカット | ブザーらしさは減ってるけど、でもブザーに近く聞こえる |
| 0:06 | 空洞の共鳴を除く | おなららしさは2,3番目に劣るけど、電子音のブザーっぽさはだいぶ減ってる |

**この後:** 0:01 のシュー音を採用した（[ADR-0003](https://github.com/s-sasaki-earthsea-wizard/fart-lbm-sim/wiki/ADR-0003-Audio-Sources)）。
0:06 の感想から、空洞の共鳴を消すことが次の課題になった。
