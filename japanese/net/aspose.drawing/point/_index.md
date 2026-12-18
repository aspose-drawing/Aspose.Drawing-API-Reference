---
title: "構造体 Point"
second_title: "Aspose.Drawing（.NET 用）API リファレンス"
description: "Aspose.Drawing.Point 構造体。2 次元平面上の点を定義する整数の x と y 座標の順序付きペアを表します。"
type: docs
weight: 900
url: /ja/net/aspose.drawing/point/
---
## Point structure

2 次元平面上の点を定義する整数の x 座標と y 座標の順序付きペアを表します。

```csharp
public struct Point : IEquatable<Point>
```

## コンストラクタ

| 名前 | 説明 |
| --- | --- |
| [Point](point/#constructor_1)(int) | `Point` 構造体の新しいインスタンスを、整数値で指定された座標を使用して初期化します。 |
| [Point](point/#constructor)(Size) | `Point` 構造体の新しいインスタンスを、[`Size`](../size/) から初期化します。 |
| [Point](point/#constructor_2)(int, int) | 指定された座標で `Point` 構造体の新しいインスタンスを初期化します。 |

## プロパティ

| 名前 | 説明 |
| --- | --- |
| [IsEmpty](../../aspose.drawing/point/isempty/) { get; } | この Point が空かどうかを示す値を取得します。 |
| [X](../../aspose.drawing/point/x/) { get; set; } | この Point の x 座標を取得または設定します。 |
| [Y](../../aspose.drawing/point/y/) { get; set; } | この Point の y 座標を取得または設定します。 |

## メソッド

| 名前 | 説明 |
| --- | --- |
| static [Add](../../aspose.drawing/point/add/)(Point, Size) | 指定された Size を指定された Point に加算します。 |
| static [Ceiling](../../aspose.drawing/point/ceiling/)(PointF) | [`PointF`](../pointf/) をすべての座標に対して切り上げ操作を行い、`Point` に変換します。 |
| static [Round](../../aspose.drawing/point/round/)(PointF) | 指定された PointF を最も近い整数に丸めて、Point オブジェクトに変換します。 |
| static [Subtract](../../aspose.drawing/point/subtract/)(Point, Size) | 与えられた [`Size`](../size/) の負の値で `Point` を平行移動します。 |
| static [Truncate](../../aspose.drawing/point/truncate/)(PointF) | すべての座標に対して切り捨て操作を行い、PointF を Point に変換します。 |
| override [Equals](../../aspose.drawing/point/equals/#equals_1)(object) | この Point が指定されたオブジェクトと同じ座標を含むかどうかを指定します。 |
| [Equals](../../aspose.drawing/point/equals/#equals)(Point) | 他の `Point` 構造体がこの `Point` 構造体と同じ位置かどうかをテストします。 |
| override [GetHashCode](../../aspose.drawing/point/gethashcode/)() | この Point のハッシュコードを返します。 |
| [Offset](../../aspose.drawing/point/offset/#offset)(Point) | この Point を指定された Point で平行移動します。 |
| [Offset](../../aspose.drawing/point/offset/#offset_1)(int, int) | この Point を指定された量だけ平行移動します。 |
| override [ToString](../../aspose.drawing/point/tostring/)() | この `Point` の属性を人間が読みやすい文字列に変換します。 |
| [operator +](../../aspose.drawing/point/op_addition/) | `Point` を与えられた [`Size`](../size/) で平行移動します。 |
| [operator ==](../../aspose.drawing/point/op_equality/) | 2 つの Point オブジェクトを比較します。結果は、2 つの Point オブジェクトの X および Y プロパティの値が等しいかどうかを示します。 |
| [explicit operator](../../aspose.drawing/point/op_explicit/) | 指定された `Point` の座標で [`Size`](../size/) を作成します。 |
| [implicit operator](../../aspose.drawing/point/op_implicit/) | 指定された Point 構造体を PointF 構造体に変換します。 |
| [operator !=](../../aspose.drawing/point/op_inequality/) | 2 つの Point オブジェクトを比較します。結果は、2 つの Point オブジェクトの X または Y プロパティの値が等しくないかどうかを示します。 |
| [operator -](../../aspose.drawing/point/op_subtraction/) | 与えられた [`Size`](../size/) の負の値で `Point` を平行移動します。 |

## フィールド

| 名前 | 説明 |
| --- | --- |
| static readonly [Empty](../../aspose.drawing/point/empty/) | X と Y の値がゼロに設定された Point を表します。 |

### 参照

* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


