---
title: "構造体 Rectangle"
second_title: "Aspose.Drawing（.NET 用）API リファレンス"
description: "System.Drawing.Rectangle 構造体。矩形の位置とサイズを表す 4 つの整数の集合を格納します。"
type: docs
weight: 1000
url: /ja/net/system.drawing/rectangle/
---
## Rectangle structure

矩形の位置とサイズを表す 4 つの整数のセットを格納します。

```csharp
public struct Rectangle : IEquatable<Rectangle>
```

## コンストラクタ

| 名前 | 説明 |
| --- | --- |
| [Rectangle](rectangle/#constructor_1)(Point, Size) | 指定された位置とサイズで `Rectangle` 構造体の新しいインスタンスを初期化します。 |
| [Rectangle](rectangle/#constructor)(int, int, int, int) | 指定された位置とサイズで Rectangle 構造体の新しいインスタンスを初期化します。 |

## プロパティ

| 名前 | 説明 |
| --- | --- |
| [Bottom](../../system.drawing/rectangle/bottom/) { get; } | この Rectangle 構造体の Y と Height プロパティ値の合計である y 座標を取得します。 |
| [Height](../../system.drawing/rectangle/height/) { get; set; } | この Rectangle 構造体の高さを取得または設定します。 |
| [IsEmpty](../../system.drawing/rectangle/isempty/) { get; } | この `Rectangle` のすべての数値プロパティがゼロであるかどうかを示す値を取得します。 |
| [Left](../../system.drawing/rectangle/left/) { get; } | この Rectangle 構造体の左端の x 座標を取得します。 |
| [Location](../../system.drawing/rectangle/location/) { get; set; } | この Rectangle 構造体の左上隅の座標を取得または設定します。 |
| [Right](../../system.drawing/rectangle/right/) { get; } | この Rectangle 構造体の X と Width プロパティ値の合計である x 座標を取得します。 |
| [Size](../../system.drawing/rectangle/size/) { get; set; } | この Rectangle のサイズを取得または設定します。 |
| [Top](../../system.drawing/rectangle/top/) { get; } | この Rectangle 構造体の上端の y 座標を取得します。 |
| [Width](../../system.drawing/rectangle/width/) { get; set; } | この Rectangle 構造体の幅を取得または設定します。 |
| [X](../../system.drawing/rectangle/x/) { get; set; } | この Rectangle 構造体の左上隅の x 座標を取得または設定します。 |
| [Y](../../system.drawing/rectangle/y/) { get; set; } | この Rectangle 構造体の左上隅の y 座標を取得または設定します。 |

## メソッド

| 名前 | 説明 |
| --- | --- |
| static [Ceiling](../../system.drawing/rectangle/ceiling/)(RectangleF) | 指定された RectangleF 構造体を、RectangleF の値を次の整数に切り上げて Rectangle 構造体に変換します。 |
| static [FromLTRB](../../system.drawing/rectangle/fromltrb/)(int, int, int, int) | 指定されたエッジ位置で Rectangle 構造体を作成します。 |
| static [Inflate](../../system.drawing/rectangle/inflate/)(Rectangle, int, int) | 指定された量だけ膨張した `Rectangle` を作成します。 |
| static [Intersect](../../system.drawing/rectangle/intersect/)(Rectangle, Rectangle) | 2 つの他の Rectangle 構造体の交差を表す 3 番目の Rectangle 構造体を返します。交差がない場合は空の Rectangle が返されます。 |
| static [Round](../../system.drawing/rectangle/round/)(RectangleF) | 指定された RectangleF を、RectangleF の値を最も近い整数に丸めて Rectangle に変換します。 |
| static [Truncate](../../system.drawing/rectangle/truncate/)(RectangleF) | 指定された RectangleF を、RectangleF の値を切り捨てて Rectangle に変換します。 |
| static [Union](../../system.drawing/rectangle/union/)(Rectangle, Rectangle) | 2 つの Rectangle 構造体の合成を含む Rectangle 構造体を取得します。 |
| [Contains](../../system.drawing/rectangle/contains/#contains_1)(Point) | 指定された点がこの Rectangle 構造体内に含まれるかどうかを判断します。 |
| [Contains](../../system.drawing/rectangle/contains/#contains_2)(Rectangle) | *rect* が表す矩形領域が、この `Rectangle` が表す矩形領域に完全に含まれるかどうかを判断します。 |
| [Contains](../../system.drawing/rectangle/contains/#contains)(int, int) | 指定された点がこの Rectangle 構造体内に含まれるかどうかを判断します。 |
| override [Equals](../../system.drawing/rectangle/equals/#equals_1)(object) | obj がこの Rectangle 構造体と同じ位置とサイズを持つ Rectangle 構造体かどうかをテストします。 |
| [Equals](../../system.drawing/rectangle/equals/#equals)(Rectangle) | other `Rectangle` 構造体がこの `Rectangle` 構造体と同じ位置とサイズを持つかどうかをテストします。 |
| override [GetHashCode](../../system.drawing/rectangle/gethashcode/)() | この Rectangle 構造体のハッシュコードを返します。ハッシュコードの使用に関する情報は GetHashCode を参照してください。 |
| [Inflate](../../system.drawing/rectangle/inflate/#inflate_1)(Size) | この Rectangle を指定された量だけ拡大します。 |
| [Inflate](../../system.drawing/rectangle/inflate/#inflate)(int, int) | この Rectangle を指定された量だけ拡大します。 |
| [Intersect](../../system.drawing/rectangle/intersect/)(Rectangle) | この Rectangle を自身と指定された Rectangle の交差に置き換えます。 |
| [IntersectsWith](../../system.drawing/rectangle/intersectswith/)(Rectangle) | この矩形が *rect* と交差するかどうかを判定します。 |
| [Offset](../../system.drawing/rectangle/offset/#offset_1)(Point) | この矩形の位置を指定された量だけ調整します。 |
| [Offset](../../system.drawing/rectangle/offset/#offset)(int, int) | この矩形の位置を指定された量だけ調整します。 |
| override [ToString](../../system.drawing/rectangle/tostring/)() | この `Rectangle` の属性を人間が読みやすい文字列に変換します。 |
| [operator ==](../../system.drawing/rectangle/op_equality/) | 2 つの Rectangle 構造体が同じ位置とサイズを持つかどうかをテストします。 |
| [operator !=](../../system.drawing/rectangle/op_inequality/) | 2 つの Rectangle 構造体が位置またはサイズが異なるかどうかをテストします。 |

## フィールド

| 名前 | 説明 |
| --- | --- |
| static readonly [Empty](../../system.drawing/rectangle/empty/) | プロパティが未初期化のままの Rectangle 構造体を表します。 |

### 参照

* namespace [System.Drawing](../../system.drawing/)
* assembly [Aspose.Drawing](../../)


