---
title: "列挙型 HatchStyle"
second_title: "Aspose.Drawing（.NET 用）API リファレンス"
description: "Aspose.Drawing.Drawing2D.HatchStyle 列挙型。HatchBrush オブジェクトで使用できるさまざまなパターンを指定します"
type: docs
weight: 270
url: /ja/net/aspose.drawing.drawing2d/hatchstyle/
---
## HatchStyle enumeration

HatchBrush オブジェクトで使用できるさまざまなパターンを指定します。

```csharp
public enum HatchStyle
```

### 値

| 名前 | 値 | 説明 |
| --- | --- | --- |
| Horizontal | `0` | 水平線のパターンです。 |
| Vertical | `1` | 垂直線のパターンです。 |
| ForwardDiagonal | `2` | 左上から右下へ対角線上に配置された線のパターンです。 |
| BackwardDiagonal | `3` | 右上から左下へ対角線上に配置された線のパターンです。 |
| Cross | `4` | 水平線と垂直線が交差することを指定します。 |
| DiagonalCross | `5` | 交差する対角線のパターンです。 |
| Percent05 | `6` | 5% のハッチを指定します。前景色と背景色の比率は 5:100 です。 |
| Percent10 | `7` | 10% のハッチを指定します。前景色と背景色の比率は 10:100 です。 |
| Percent20 | `8` | 20% のハッチを指定します。前景色と背景色の比率は 20:100 です。 |
| Percent25 | `9` | 25% のハッチを指定します。前景色と背景色の比率は 25:100 です。 |
| Percent30 | `10` | 30% のハッチを指定します。前景色と背景色の比率は 30:100 です。 |
| Percent40 | `11` | 40% のハッチを指定します。前景色と背景色の比率は 40:100 です。 |
| Percent50 | `12` | 50% のハッチを指定します。前景色と背景色の比率は 50:100 です。 |
| Percent60 | `13` | 60% のハッチを指定します。前景色と背景色の比率は 60:100 です。 |
| Percent70 | `14` | 70% のハッチを指定します。前景色と背景色の比率は 70:100 です。 |
| Percent75 | `15` | 75% のハッチを指定します。前景色と背景色の比率は 75:100 です。 |
| Percent80 | `16` | 80% のハッチを指定します。前景色と背景色の比率は 80:100 です。 |
| Percent90 | `17` | 90% のハッチを指定します。前景色と背景色の比率は 90:100 です。 |
| LightDownwardDiagonal | `18` | 上部の点から下部の点へ右方向に傾く対角線を指定し、ForwardDiagonal より 50% 間隔を詰めますが、アンチエイリアスは適用されません。 |
| LightUpwardDiagonal | `19` | 上部の点から下部の点へ左方向に傾く対角線を指定し、BackwardDiagonal より 50% 間隔を詰めますが、アンチエイリアスは適用されません。 |
| DarkDownwardDiagonal | `20` | 上部の点から下部の点へ右方向に傾く対角線を指定し、ForwardDiagonal より 50% 間隔を詰め、幅を 2 倍にします。このハッチパターンはアンチエイリアスされていません。 |
| DarkUpwardDiagonal | `21` | 上部の点から下部の点へ左方向に傾く対角線を指定し、BackwardDiagonal より 50% 間隔を詰め、幅を 2 倍にしますが、線はアンチエイリアスされていません。 |
| WideDownwardDiagonal | `22` | 上部の点から下部の点へ右方向に傾く対角線を指定し、ハッチスタイル ForwardDiagonal と同じ間隔で、幅を 3 倍にしますが、アンチエイリアスは適用されません。 |
| WideUpwardDiagonal | `23` | 上部の点から下部の点へ左方向に傾く対角線を指定し、ハッチスタイル BackwardDiagonal と同じ間隔で、幅を 3 倍にしますが、アンチエイリアスは適用されません。 |
| LightVertical | `24` | Vertical より 50% 間隔を詰めた垂直線を指定します。 |
| LightHorizontal | `25` | Horizontal より 50% 間隔を詰めた水平線を指定します。 |
| NarrowVertical | `26` | ハッチスタイル Vertical より 75% 間隔を詰めた（または LightVertical より 25% 間隔を詰めた）垂直線を指定します。 |
| NarrowHorizontal | `27` | ハッチスタイルの Horizontal より 75% 間隔が狭い水平線を指定します（または LightHorizontal より 25% 間隔が狭い）。 |
| DarkVertical | `28` | Vertical より 50% 間隔が狭く、幅が 2 倍の垂直線を指定します。 |
| DarkHorizontal | `29` | Horizontal より 50% 間隔が狭く、幅が Horizontal の 2 倍の水平線を指定します。 |
| DashedDownwardDiagonal | `30` | 上端から下端へ右方向に傾く破線の対角線を指定します。 |
| DashedUpwardDiagonal | `31` | 上端から下端へ左方向に傾く破線の対角線を指定します。 |
| DashedHorizontal | `32` | 破線の水平線を指定します。 |
| DashedVertical | `33` | 破線の垂直線を指定します。 |
| SmallConfetti | `34` | 紙吹雪のような外観のハッチを指定します。 |
| LargeConfetti | `35` | 紙吹雪のような外観のハッチを指定します。SmallConfetti より大きなピースで構成されています。 |
| ZigZag | `36` | ジグザグで構成された水平線を指定します。 |
| Wave | `37` | チルダで構成された水平線を指定します。 |
| DiagonalBrick | `38` | 上端から下端へ左方向に傾く層状のレンガの外観を持つハッチを指定します。 |
| HorizontalBrick | `39` | 水平に層状のレンガの外観を持つハッチを指定します。 |
| Weave | `40` | 織物のような外観のハッチを指定します。 |
| Plaid | `41` | チェック柄のような外観のハッチを指定します。 |
| Divot | `42` | 凹みのような外観のハッチを指定します。 |
| DottedGrid | `43` | 点で構成された水平線と垂直線が交差するハッチを指定します。 |
| DottedDiamond | `44` | 点で構成された前方対角線と後方対角線が交差するハッチを指定します。 |
| Shingle | `45` | 上端から下端へ右方向に傾く対角に層状のシングルの外観を持つハッチを指定します。 |
| Trellis | `46` | 格子のような外観のハッチを指定します。 |
| Sphere | `47` | 隣接して配置された球体のような外観のハッチを指定します。 |
| SmallGrid | `48` | ハッチスタイルの Cross より 50% 間隔が狭く、交差する水平線と垂直線を指定します。 |
| SmallCheckerBoard | `49` | チェッカーボードのような外観のハッチを指定します。 |
| LargeCheckerBoard | `50` | SmallCheckerBoard の 2 倍のサイズの正方形を持つチェッカーボードのような外観のハッチを指定します。 |
| OutlinedDiamond | `51` | 交差する前方対角線と後方対角線を指定しますが、アンチエイリアスは適用されません。 |
| SolidDiamond | `52` | 対角線に配置されたチェッカーボードの外観を持つハッチを指定します。 |
| LargeGrid | `4` | ハッチスタイル Cross を指定します。 |
| Min | `0` | ハッチスタイル Horizontal を指定します。 |
| Max | `4` | ハッチスタイル SolidDiamond を指定します。 |

### 参照

* namespace [Aspose.Drawing.Drawing2D](../../aspose.drawing.drawing2d/)
* assembly [Aspose.Drawing.Common](../../)


