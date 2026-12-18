---
title: "構造体 Point"
second_title: "Aspose.Drawing（.NET 用）API リファレンス"
description: "System.Drawing.Point 構造体。整数の x と y 座標の順序付けられたペアを表し、2 次元平面上の点を定義します。"
type: docs
weight: 900
url: /ja/net/system.drawing/point/
---
## Point structure

2 次元平面上の点を定義する整数の x 座標と y 座標の順序付きペアを表します。

```csharp
public struct Point : IEquatable<Point>
```

## コンストラクタ

| 名前 | 説明 |
| --- | --- |
| [Point](point/#constructor)(int) | `Point` 構造体の新しいインスタンスを、整数値で指定された座標を使用して初期化します。 |
| [Point](point/#constructor_2)(Size) | `Point` 構造体の新しいインスタンスを、[`Size`](../size/) から初期化します。 |
| [Point](point/#constructor_1)(int, int) | 指定された座標で `Point` 構造体の新しいインスタンスを初期化します。 |

## プロパティ

| 名前 | 説明 |
| --- | --- |
| [IsEmpty](../../system.drawing/point/isempty/) { get; } | この Point が空かどうかを示す値を取得します。 |
| [X](../../system.drawing/point/x/) { get; set; } | この Point の x 座標を取得または設定します。 |
| [Y](../../system.drawing/point/y/) { get; set; } | この Point の y 座標を取得または設定します。 |

## メソッド

| 名前 | 説明 |
| --- | --- |
| static [Add](../../system.drawing/point/add/)(Point, Size) | 指定された Size を指定された Point に加算します。 |
| static [Ceiling](../../system.drawing/point/ceiling/)(PointF) | [`PointF`](../pointf/) をすべての座標に対して切り上げ操作を行い、`Point` に変換します。 |
| static [Round](../../system.drawing/point/round/)(PointF) | 指定された PointF を最も近い整数に丸めて、Point オブジェクトに変換します。 |
| static [Subtract](../../system.drawing/point/subtract/)(Point, Size) | 与えられた [`Size`](../size/) の負の値で `Point` を平行移動します。 |
| static [Truncate](../../system.drawing/point/truncate/)(PointF) | すべての座標に対して切り捨て操作を行い、PointF を Point に変換します。 |
| override [Equals](../../system.drawing/point/equals/#equals_1)(object) | この Point が指定されたオブジェクトと同じ座標を含むかどうかを指定します。 |
| [Equals](../../system.drawing/point/equals/#equals)(Point) | 他の `Point` 構造体がこの `Point` 構造体と同じ位置かどうかをテストします。 |
| override [GetHashCode](../../system.drawing/point/gethashcode/)() | この Point のハッシュコードを返します。 |
| [Offset](../../system.drawing/point/offset/#offset_1)(Point) | この Point を指定された Point で平行移動します。 |
| [Offset](../../system.drawing/point/offset/#offset)(int, int) | この Point を指定された量だけ平行移動します。 |
| override [ToString](../../system.drawing/point/tostring/)() | この `Point` の属性を人間が読みやすい文字列に変換します。 |
| [operator +](../../system.drawing/point/op_addition/) | `Point` を与えられた [`Size`](../size/) で平行移動します。 |
| [operator ==](../../system.drawing/point/op_equality/) | 2 つの Point オブジェクトを比較します。結果は、2 つの Point オブジェクトの X および Y プロパティの値が等しいかどうかを示します。 |
| [explicit operator](../../system.drawing/point/op_explicit/) | 指定された `Point` の座標で [`Size`](../size/) を作成します。 |
| [implicit operator](../../system.drawing/point/op_implicit/) | 指定された Point 構造体を PointF 構造体に変換します。 |
| [operator !=](../../system.drawing/point/op_inequality/) | 2 つの Point オブジェクトを比較します。結果は、2 つの Point オブジェクトの X または Y プロパティの値が等しくないかどうかを示します。 |
| [operator -](../../system.drawing/point/op_subtraction/) | 与えられた [`Size`](../size/) の負の値で `Point` を平行移動します。 |

## フィールド

| 名前 | 説明 |
| --- | --- |
| static readonly [Empty](../../system.drawing/point/empty/) | X と Y の値がゼロに設定された Point を表します。 |

### 参照

* namespace [System.Drawing](../../system.drawing/)
* assembly [Aspose.Drawing](../../)


