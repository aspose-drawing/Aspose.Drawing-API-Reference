---
title: "構造体 Rectangle"
second_title: "Aspose.Drawing（.NET 用）API リファレンス"
description: "Aspose.Drawing.Rectangle 構造体。矩形の位置とサイズを表す 4 つの整数のセットを格納します。"
type: docs
weight: 1000
url: /ja/net/aspose.drawing/rectangle/
---
## Rectangle structure

矩形の位置とサイズを表す 4 つの整数のセットを格納します。

```csharp
public struct Rectangle : IEquatable<Rectangle>
```

## コンストラクタ

| 名前 | 説明 |
| --- | --- |
| [Rectangle](rectangle/#constructor)(Point, Size) | 指定された位置とサイズで `Rectangle` 構造体の新しいインスタンスを初期化します。 |
| [Rectangle](rectangle/#constructor_1)(int, int, int, int) | 指定された位置とサイズで Rectangle 構造体の新しいインスタンスを初期化します。 |

## プロパティ

| 名前 | 説明 |
| --- | --- |
| [Bottom](../../aspose.drawing/rectangle/bottom/) { get; } | この Rectangle 構造体の Y と Height プロパティ値の合計である y 座標を取得します。 |
| [Height](../../aspose.drawing/rectangle/height/) { get; set; } | この Rectangle 構造体の高さを取得または設定します。 |
| [IsEmpty](../../aspose.drawing/rectangle/isempty/) { get; } | この `Rectangle` のすべての数値プロパティがゼロであるかどうかを示す値を取得します。 |
| [Left](../../aspose.drawing/rectangle/left/) { get; } | この Rectangle 構造体の左端の x 座標を取得します。 |
| [Location](../../aspose.drawing/rectangle/location/) { get; set; } | この Rectangle 構造体の左上隅の座標を取得または設定します。 |
| [Right](../../aspose.drawing/rectangle/right/) { get; } | この Rectangle 構造体の X と Width プロパティ値の合計である x 座標を取得します。 |
| [Size](../../aspose.drawing/rectangle/size/) { get; set; } | この Rectangle のサイズを取得または設定します。 |
| [Top](../../aspose.drawing/rectangle/top/) { get; } | この Rectangle 構造体の上端の y 座標を取得します。 |
| [Width](../../aspose.drawing/rectangle/width/) { get; set; } | この Rectangle 構造体の幅を取得または設定します。 |
| [X](../../aspose.drawing/rectangle/x/) { get; set; } | この Rectangle 構造体の左上隅の x 座標を取得または設定します。 |
| [Y](../../aspose.drawing/rectangle/y/) { get; set; } | この Rectangle 構造体の左上隅の y 座標を取得または設定します。 |

## メソッド

| 名前 | 説明 |
| --- | --- |
| static [Ceiling](../../aspose.drawing/rectangle/ceiling/)(RectangleF) | 指定された RectangleF 構造体を、RectangleF の値を次の整数に切り上げて Rectangle 構造体に変換します。 |
| static [FromLTRB](../../aspose.drawing/rectangle/fromltrb/)(int, int, int, int) | 指定されたエッジ位置で Rectangle 構造体を作成します。 |
| static [Inflate](../../aspose.drawing/rectangle/inflate/)(Rectangle, int, int) | 指定された量だけ膨張した `Rectangle` を作成します。 |
| static [Intersect](../../aspose.drawing/rectangle/intersect/)(Rectangle, Rectangle) | 2 つの他の Rectangle 構造体の交差を表す 3 番目の Rectangle 構造体を返します。交差がない場合は空の Rectangle が返されます。 |
| static [Round](../../aspose.drawing/rectangle/round/)(RectangleF) | 指定された RectangleF を、RectangleF の値を最も近い整数に丸めて Rectangle に変換します。 |
| static [Truncate](../../aspose.drawing/rectangle/truncate/)(RectangleF) | 指定された RectangleF を、RectangleF の値を切り捨てて Rectangle に変換します。 |
| static [Union](../../aspose.drawing/rectangle/union/)(Rectangle, Rectangle) | 2 つの Rectangle 構造体の合成を含む Rectangle 構造体を取得します。 |
| [Contains](../../aspose.drawing/rectangle/contains/#contains)(Point) | 指定された点がこの Rectangle 構造体内に含まれるかどうかを判断します。 |
| [Contains](../../aspose.drawing/rectangle/contains/#contains_1)(Rectangle) | *rect* が表す矩形領域が、この `Rectangle` が表す矩形領域に完全に含まれるかどうかを判断します。 |
| [Contains](../../aspose.drawing/rectangle/contains/#contains_2)(int, int) | 指定された点がこの Rectangle 構造体内に含まれるかどうかを判断します。 |
| override [Equals](../../aspose.drawing/rectangle/equals/#equals_1)(object) | obj がこの Rectangle 構造体と同じ位置とサイズを持つ Rectangle 構造体かどうかをテストします。 |
| [Equals](../../aspose.drawing/rectangle/equals/#equals)(Rectangle) | other `Rectangle` 構造体がこの `Rectangle` 構造体と同じ位置とサイズを持つかどうかをテストします。 |
| override [GetHashCode](../../aspose.drawing/rectangle/gethashcode/)() | この Rectangle 構造体のハッシュコードを返します。ハッシュコードの使用に関する情報は GetHashCode を参照してください。 |
| [Inflate](../../aspose.drawing/rectangle/inflate/#inflate)(Size) | この Rectangle を指定された量だけ拡大します。 |
| [Inflate](../../aspose.drawing/rectangle/inflate/#inflate_1)(int, int) | この Rectangle を指定された量だけ拡大します。 |
| [Intersect](../../aspose.drawing/rectangle/intersect/)(Rectangle) | この Rectangle を自身と指定された Rectangle の交差に置き換えます。 |
| [IntersectsWith](../../aspose.drawing/rectangle/intersectswith/)(Rectangle) | この矩形が *rect* と交差するかどうかを判定します。 |
| [Offset](../../aspose.drawing/rectangle/offset/#offset)(Point) | この矩形の位置を指定された量だけ調整します。 |
| [Offset](../../aspose.drawing/rectangle/offset/#offset_1)(int, int) | この矩形の位置を指定された量だけ調整します。 |
| override [ToString](../../aspose.drawing/rectangle/tostring/)() | この `Rectangle` の属性を人間が読みやすい文字列に変換します。 |
| [operator ==](../../aspose.drawing/rectangle/op_equality/) | 2 つの Rectangle 構造体が同じ位置とサイズを持つかどうかをテストします。 |
| [operator !=](../../aspose.drawing/rectangle/op_inequality/) | 2 つの Rectangle 構造体が位置またはサイズが異なるかどうかをテストします。 |

## フィールド

| 名前 | 説明 |
| --- | --- |
| static readonly [Empty](../../aspose.drawing/rectangle/empty/) | プロパティが未初期化のままの Rectangle 構造体を表します。 |

### 参照

* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


