---
title: "構造体 PointF"
second_title: "Aspose.Drawing（.NET 用）API リファレンス"
description: "Aspose.Drawing.PointF 構造体。2 次元平面上の点を定義する、浮動小数点の x と y 座標の順序付きペアを表します。"
type: docs
weight: 910
url: /ja/net/aspose.drawing/pointf/
---
## PointF structure

2 次元平面上の点を定義する浮動小数点の x 座標と y 座標の順序付きペアを表します。

```csharp
public struct PointF : IEquatable<PointF>
```

## コンストラクタ

| 名前 | 説明 |
| --- | --- |
| [PointF](pointf/)(float, float) | 指定された座標で PointF 構造体の新しいインスタンスを初期化します。 |

## プロパティ

| 名前 | 説明 |
| --- | --- |
| [IsEmpty](../../aspose.drawing/pointf/isempty/) { get; } | この PointF が空であるかどうかを示す値を取得します。 |
| [X](../../aspose.drawing/pointf/x/) { get; set; } | この PointF の x 座標を取得または設定します。 |
| [Y](../../aspose.drawing/pointf/y/) { get; set; } | この PointF の y 座標を取得または設定します。 |

## メソッド

| 名前 | 説明 |
| --- | --- |
| static [Add](../../aspose.drawing/pointf/add/#add)(PointF, Size) | 指定された SizeF によって与えられた PointF を平行移動します。 |
| static [Add](../../aspose.drawing/pointf/add/#add_1)(PointF, SizeF) | 指定された SizeF によって与えられた PointF を平行移動します。 |
| static [Subtract](../../aspose.drawing/pointf/subtract/#subtract)(PointF, Size) | 指定された [`Size`](../size/) の負の値で `PointF` を平行移動します。 |
| static [Subtract](../../aspose.drawing/pointf/subtract/#subtract_1)(PointF, SizeF) | 指定された [`Size`](../size/) の負の値で `PointF` を平行移動します。 |
| override [Equals](../../aspose.drawing/pointf/equals/#equals_1)(object) | この PointF が指定されたオブジェクトと同じ座標を含むかどうかを指定します。 |
| [Equals](../../aspose.drawing/pointf/equals/#equals)(PointF) | 他の `PointF` 構造体がこの `PointF` 構造体と同じ位置にあるかどうかをテストします。 |
| override [GetHashCode](../../aspose.drawing/pointf/gethashcode/)() | このインスタンスのハッシュコードを返します。 |
| override [ToString](../../aspose.drawing/pointf/tostring/)() | この `PointF` の属性を人間が読みやすい文字列に変換します。 |
| [operator +](../../aspose.drawing/pointf/op_addition/#op_addition) | 指定された [`Size`](../size/) で `PointF` を平行移動します。（2 つの演算子） |
| [operator ==](../../aspose.drawing/pointf/op_equality/) | 2 つの PointF 構造体を比較します。結果は、2 つの PointF 構造体の X および Y プロパティの値が等しいかどうかを指定します。 |
| [operator !=](../../aspose.drawing/pointf/op_inequality/) | 指定された点の座標が等しくないかどうかを判定します。 |
| [operator -](../../aspose.drawing/pointf/op_subtraction/#op_subtraction) | 指定された [`Size`](../size/) の負の値で `PointF` を平行移動します。（2 つの演算子） |

## フィールド

| 名前 | 説明 |
| --- | --- |
| static readonly [Empty](../../aspose.drawing/pointf/empty/) | メンバーデータが未初期化のままの PointF クラスの新しいインスタンスを表します。 |

### 参照

* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


