---
title: "構造体 RectangleF"
second_title: "Aspose.Drawing（.NET 用）API リファレンス"
description: "System.Drawing.RectangleF 構造体。四つの浮動小数点数のセットを格納し、矩形の位置とサイズを表します。より高度な領域機能を使用するには Region オブジェクトを使用してください。"
type: docs
weight: 1010
url: /ja/net/system.drawing/rectanglef/
---
## RectangleF structure

矩形の位置とサイズを表す 4 つの浮動小数点数のセットを格納します。より高度な領域機能を使用する場合は、Region オブジェクトを使用してください。

```csharp
public struct RectangleF : IEquatable<RectangleF>
```

## コンストラクタ

| 名前 | 説明 |
| --- | --- |
| [RectangleF](rectanglef/#constructor_1)(PointF, SizeF) | 指定された位置とサイズで RectangleF 構造体の新しいインスタンスを初期化します。 |
| [RectangleF](rectanglef/#constructor)(float, float, float, float) | 指定された位置とサイズで RectangleF 構造体の新しいインスタンスを初期化します。 |

## プロパティ

| 名前 | 説明 |
| --- | --- |
| [Bottom](../../system.drawing/rectanglef/bottom/) { get; } | この RectangleF 構造体の Y と Height の合計である y 座標を取得します。 |
| [Height](../../system.drawing/rectanglef/height/) { get; set; } | この RectangleF 構造体の高さを取得または設定します。 |
| [IsEmpty](../../system.drawing/rectanglef/isempty/) { get; } | この RectangleF の Width または Height プロパティがゼロであるかどうかを示す値を取得します。 |
| [Left](../../system.drawing/rectanglef/left/) { get; } | この RectangleF 構造体の左端の x 座標を取得します。 |
| [Location](../../system.drawing/rectanglef/location/) { get; set; } | この RectangleF 構造体の左上隅の座標を取得または設定します。 |
| [Right](../../system.drawing/rectanglef/right/) { get; } | この RectangleF 構造体の X と Width の合計である x 座標を取得します。 |
| [Size](../../system.drawing/rectanglef/size/) { get; set; } | この RectangleF のサイズを取得または設定します。 |
| [Top](../../system.drawing/rectanglef/top/) { get; } | この RectangleF 構造体の上端の y 座標を取得します。 |
| [Width](../../system.drawing/rectanglef/width/) { get; set; } | この RectangleF 構造体の幅を取得または設定します。 |
| [X](../../system.drawing/rectanglef/x/) { get; set; } | この RectangleF 構造体の左上隅の x 座標を取得または設定します。 |
| [Y](../../system.drawing/rectanglef/y/) { get; set; } | この RectangleF 構造体の左上隅の x 座標を取得または設定します。 |

## メソッド

| 名前 | 説明 |
| --- | --- |
| static [FromLTRB](../../system.drawing/rectanglef/fromltrb/)(float, float, float, float) | 指定された位置に左上隅と右下隅を持つ RectangleF 構造体を作成します。 |
| static [Inflate](../../system.drawing/rectanglef/inflate/)(RectangleF, float, float) | 指定された RectangleF 構造体の拡張コピーを作成して返します。コピーは指定された量だけ拡張されます。元の矩形は変更されません。 |
| static [Intersect](../../system.drawing/rectanglef/intersect/)(RectangleF, RectangleF) | 2 つの矩形の交差を表す RectangleF 構造体を返します。交差がない場合は空の RectangleF が返されます。 |
| static [Union](../../system.drawing/rectanglef/union/)(RectangleF, RectangleF) | 結合を形成する 2 つの矩形の両方を含むことができる、可能な限り最小の第 3 の矩形を作成します。 |
| [Contains](../../system.drawing/rectanglef/contains/#contains_1)(PointF) | 指定された点がこの RectangleF 構造体内に含まれるかどうかを判断します。 |
| [Contains](../../system.drawing/rectanglef/contains/#contains_2)(RectangleF) | *rect* が表す矩形領域がこの RectangleF 構造体内に完全に含まれるかどうかを判断します。 |
| [Contains](../../system.drawing/rectanglef/contains/#contains)(float, float) | 指定された点がこの RectangleF 構造体内に含まれるかどうかを判断します。 |
| override [Equals](../../system.drawing/rectanglef/equals/#equals_1)(object) | 指定された Object がこのインスタンスと等しいかどうかを判断します。 |
| [Equals](../../system.drawing/rectanglef/equals/#equals)(RectangleF) | 他の `RectangleF` 構造体がこの `RectangleF` 構造体と同じ位置とサイズかどうかをテストします。 |
| override [GetHashCode](../../system.drawing/rectanglef/gethashcode/)() | このインスタンスのハッシュコードを返します。 |
| [Inflate](../../system.drawing/rectanglef/inflate/#inflate_1)(SizeF) | この RectangleF を指定された量だけ拡大します。 |
| [Inflate](../../system.drawing/rectanglef/inflate/#inflate)(float, float) | この RectangleF 構造体を指定された量だけ拡大します。 |
| [Intersect](../../system.drawing/rectanglef/intersect/)(RectangleF) | この RectangleF 構造体を、自己と指定された RectangleF 構造体との交差部分に置き換えます。 |
| [IntersectsWith](../../system.drawing/rectanglef/intersectswith/)(RectangleF) | この矩形が *rect* と交差するかどうかを判定します。 |
| [Offset](../../system.drawing/rectanglef/offset/#offset_1)(PointF) | この矩形の位置を指定された量だけ調整します。 |
| [Offset](../../system.drawing/rectanglef/offset/#offset)(float, float) | この矩形の位置を指定された量だけ調整します。 |
| override [ToString](../../system.drawing/rectanglef/tostring/)() | この [`Rectangle`](../rectangle/) の属性を人間が読みやすい文字列に変換します。 |
| [operator ==](../../system.drawing/rectanglef/op_equality/) | 2 つの RectangleF 構造体が同じ位置とサイズかどうかをテストします。 |
| [implicit operator](../../system.drawing/rectanglef/op_implicit/) | 指定された Rectangle 構造体を RectangleF 構造体に変換します。 |
| [operator !=](../../system.drawing/rectanglef/op_inequality/) | 2 つの RectangleF 構造体が位置またはサイズが異なるかどうかをテストします。 |

## フィールド

| 名前 | 説明 |
| --- | --- |
| static readonly [Empty](../../system.drawing/rectanglef/empty/) | メンバーが未初期化の RectangleF クラスのインスタンスを表します。 |

### 参照

* namespace [System.Drawing](../../system.drawing/)
* assembly [Aspose.Drawing](../../)


