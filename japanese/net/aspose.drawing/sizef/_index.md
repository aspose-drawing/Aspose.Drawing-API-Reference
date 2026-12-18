---
title: "構造体 SizeF"
second_title: "Aspose.Drawing（.NET 用）API リファレンス"
description: "Aspose.Drawing.SizeF 構造体。通常は矩形の幅と高さを表す浮動小数点数の順序付きペアを格納します。"
type: docs
weight: 1050
url: /ja/net/aspose.drawing/sizef/
---
## SizeF structure

浮動小数点数の順序付きペア（通常は矩形の幅と高さ）を格納します。

```csharp
public struct SizeF : IEquatable<SizeF>
```

## コンストラクタ

| 名前 | 説明 |
| --- | --- |
| [SizeF](sizef/#constructor)(PointF) | `SizeF` 構造体の新しいインスタンスを初期化します。 |
| [SizeF](sizef/#constructor_1)(SizeF) | `SizeF` 構造体の新しいインスタンスを初期化します。 |
| [SizeF](sizef/#constructor_2)(float, float) | 指定された寸法から SizeF 構造体の新しいインスタンスを初期化します。 |

## プロパティ

| 名前 | 説明 |
| --- | --- |
| [Height](../../aspose.drawing/sizef/height/) { get; set; } | この SizeF 構造体の垂直成分を取得または設定します。 |
| [IsEmpty](../../aspose.drawing/sizef/isempty/) { get; } | この SizeF 構造体の幅と高さがゼロかどうかを示す値を取得します。 |
| [Width](../../aspose.drawing/sizef/width/) { get; set; } | この SizeF 構造体の水平成分を取得または設定します。 |

## メソッド

| 名前 | 説明 |
| --- | --- |
| static [Add](../../aspose.drawing/sizef/add/)(SizeF, SizeF) | ある SizeF 構造体の幅と高さを別の SizeF 構造体の幅と高さに加算します。 |
| static [Subtract](../../aspose.drawing/sizef/subtract/)(SizeF, SizeF) | ある SizeF 構造体の幅と高さを別の SizeF 構造体の幅と高さから減算します。 |
| override [Equals](../../aspose.drawing/sizef/equals/#equals_1)(object) | 指定されたオブジェクトがこの SizeF 構造体と同じ寸法の SizeF 構造体かどうかをテストします。 |
| [Equals](../../aspose.drawing/sizef/equals/#equals)(SizeF) | 他の `SizeF` 構造体がこの `SizeF` 構造体と同じサイズかどうかをテストします。 |
| override [GetHashCode](../../aspose.drawing/sizef/gethashcode/)() | この SizeF 構造体のハッシュコードを返します。 |
| [ToPointF](../../aspose.drawing/sizef/topointf/)() | SizeF 構造体を PointF 構造体に変換します。 |
| [ToSize](../../aspose.drawing/sizef/tosize/)() | SizeF 構造体を Size 構造体に変換します。 |
| override [ToString](../../aspose.drawing/sizef/tostring/)() | この `SizeF` の属性を人間が読みやすい文字列に変換します。 |
| [operator +](../../aspose.drawing/sizef/op_addition/) | ある SizeF 構造体の幅と高さを別の SizeF 構造体の幅と高さに加算します。 |
| [operator /](../../aspose.drawing/sizef/op_division/) | `SizeF` を Single で除算し、`SizeF` を生成します。 |
| [operator ==](../../aspose.drawing/sizef/op_equality/) | 2 つの SizeF 構造体が等しいかどうかをテストします。 |
| [explicit operator](../../aspose.drawing/sizef/op_explicit/) | 指定された `SizeF` を [`PointF`](../pointf/) に変換します。 |
| [operator !=](../../aspose.drawing/sizef/op_inequality/) | 2 つの SizeF 構造体が異なるかどうかをテストします。 |
| [operator *](../../aspose.drawing/sizef/op_multiply/#op_multiply_1) | `SizeF` を Single で乗算し、`SizeF` を生成します。(2 つの演算子) |
| [operator -](../../aspose.drawing/sizef/op_subtraction/) | ある SizeF 構造体の幅と高さを別の SizeF 構造体の幅と高さから減算します。 |

## フィールド

| 名前 | 説明 |
| --- | --- |
| static readonly [Empty](../../aspose.drawing/sizef/empty/) | 高さと幅の値が 0 の SizeF 構造体を取得します。 |

### 参照

* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


