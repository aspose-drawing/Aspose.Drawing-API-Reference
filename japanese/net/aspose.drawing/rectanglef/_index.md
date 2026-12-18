---
title: "構造体 RectangleF"
second_title: "Aspose.Drawing（.NET 用）API リファレンス"
description: "Aspose.Drawing.RectangleF 構造体。矩形の位置とサイズを表す 4 つの浮動小数点数を格納します。より高度な領域機能を使用する場合は Region オブジェクトを使用してください。"
type: docs
weight: 1010
url: /ja/net/aspose.drawing/rectanglef/
---
## RectangleF structure

矩形の位置とサイズを表す 4 つの浮動小数点数のセットを格納します。より高度な領域機能を使用する場合は、Region オブジェクトを使用してください。

```csharp
public struct RectangleF : IEquatable<RectangleF>
```

## コンストラクタ

| 名前 | 説明 |
| --- | --- |
| [RectangleF](rectanglef/#constructor)(PointF, SizeF) | 指定された位置とサイズで RectangleF 構造体の新しいインスタンスを初期化します。 |
| [RectangleF](rectanglef/#constructor_1)(float, float, float, float) | 指定された位置とサイズで RectangleF 構造体の新しいインスタンスを初期化します。 |

## プロパティ

| 名前 | 説明 |
| --- | --- |
| [Bottom](../../aspose.drawing/rectanglef/bottom/) { get; } | この RectangleF 構造体の Y と Height の合計である y 座標を取得します。 |
| [Height](../../aspose.drawing/rectanglef/height/) { get; set; } | この RectangleF 構造体の高さを取得または設定します。 |
| [IsEmpty](../../aspose.drawing/rectanglef/isempty/) { get; } | この RectangleF の Width または Height プロパティがゼロであるかどうかを示す値を取得します。 |
| [Left](../../aspose.drawing/rectanglef/left/) { get; } | この RectangleF 構造体の左端の x 座標を取得します。 |
| [Location](../../aspose.drawing/rectanglef/location/) { get; set; } | この RectangleF 構造体の左上隅の座標を取得または設定します。 |
| [Right](../../aspose.drawing/rectanglef/right/) { get; } | この RectangleF 構造体の X と Width の合計である x 座標を取得します。 |
| [Size](../../aspose.drawing/rectanglef/size/) { get; set; } | この RectangleF のサイズを取得または設定します。 |
| [Top](../../aspose.drawing/rectanglef/top/) { get; } | この RectangleF 構造体の上端の y 座標を取得します。 |
| [Width](../../aspose.drawing/rectanglef/width/) { get; set; } | この RectangleF 構造体の幅を取得または設定します。 |
| [X](../../aspose.drawing/rectanglef/x/) { get; set; } | この RectangleF 構造体の左上隅の x 座標を取得または設定します。 |
| [Y](../../aspose.drawing/rectanglef/y/) { get; set; } | この RectangleF 構造体の左上隅の x 座標を取得または設定します。 |

## メソッド

| 名前 | 説明 |
| --- | --- |
| static [FromLTRB](../../aspose.drawing/rectanglef/fromltrb/)(float, float, float, float) | 指定された位置に左上隅と右下隅を持つ RectangleF 構造体を作成します。 |
| static [Inflate](../../aspose.drawing/rectanglef/inflate/)(RectangleF, float, float) | 指定された RectangleF 構造体の拡張コピーを作成して返します。コピーは指定された量だけ拡張されます。元の矩形は変更されません。 |
| static [Intersect](../../aspose.drawing/rectanglef/intersect/)(RectangleF, RectangleF) | 2 つの矩形の交差を表す RectangleF 構造体を返します。交差がない場合は空の RectangleF が返されます。 |
| static [Union](../../aspose.drawing/rectanglef/union/)(RectangleF, RectangleF) | 結合を形成する 2 つの矩形の両方を含むことができる、可能な限り最小の第 3 の矩形を作成します。 |
| [Contains](../../aspose.drawing/rectanglef/contains/#contains)(PointF) | 指定された点がこの RectangleF 構造体内に含まれるかどうかを判断します。 |
| [Contains](../../aspose.drawing/rectanglef/contains/#contains_1)(RectangleF) | *rect* が表す矩形領域がこの RectangleF 構造体内に完全に含まれるかどうかを判断します。 |
| [Contains](../../aspose.drawing/rectanglef/contains/#contains_2)(float, float) | 指定された点がこの RectangleF 構造体内に含まれるかどうかを判断します。 |
| override [Equals](../../aspose.drawing/rectanglef/equals/#equals_1)(object) | 指定された Object がこのインスタンスと等しいかどうかを判断します。 |
| [Equals](../../aspose.drawing/rectanglef/equals/#equals)(RectangleF) | 他の `RectangleF` 構造体がこの `RectangleF` 構造体と同じ位置とサイズかどうかをテストします。 |
| override [GetHashCode](../../aspose.drawing/rectanglef/gethashcode/)() | このインスタンスのハッシュコードを返します。 |
| [Inflate](../../aspose.drawing/rectanglef/inflate/#inflate)(SizeF) | この RectangleF を指定された量だけ拡大します。 |
| [Inflate](../../aspose.drawing/rectanglef/inflate/#inflate_1)(float, float) | この RectangleF 構造体を指定された量だけ拡大します。 |
| [Intersect](../../aspose.drawing/rectanglef/intersect/)(RectangleF) | この RectangleF 構造体を、自己と指定された RectangleF 構造体との交差部分に置き換えます。 |
| [IntersectsWith](../../aspose.drawing/rectanglef/intersectswith/)(RectangleF) | この矩形が *rect* と交差するかどうかを判定します。 |
| [Offset](../../aspose.drawing/rectanglef/offset/#offset)(PointF) | この矩形の位置を指定された量だけ調整します。 |
| [Offset](../../aspose.drawing/rectanglef/offset/#offset_1)(float, float) | この矩形の位置を指定された量だけ調整します。 |
| override [ToString](../../aspose.drawing/rectanglef/tostring/)() | この [`Rectangle`](../rectangle/) の属性を人間が読みやすい文字列に変換します。 |
| [operator ==](../../aspose.drawing/rectanglef/op_equality/) | 2 つの RectangleF 構造体が同じ位置とサイズかどうかをテストします。 |
| [implicit operator](../../aspose.drawing/rectanglef/op_implicit/) | 指定された Rectangle 構造体を RectangleF 構造体に変換します。 |
| [operator !=](../../aspose.drawing/rectanglef/op_inequality/) | 2 つの RectangleF 構造体が位置またはサイズが異なるかどうかをテストします。 |

## フィールド

| 名前 | 説明 |
| --- | --- |
| static readonly [Empty](../../aspose.drawing/rectanglef/empty/) | メンバーが未初期化の RectangleF クラスのインスタンスを表します。 |

### 参照

* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


