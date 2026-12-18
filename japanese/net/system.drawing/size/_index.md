---
title: "構造体 Size"
second_title: "Aspose.Drawing（.NET 用）API リファレンス"
description: "System.Drawing.Size 構造体。通常は矩形の幅と高さを表す整数の順序付きペアを格納します。"
type: docs
weight: 1040
url: /ja/net/system.drawing/size/
---
## Size structure

整数の順序付きペア（通常は矩形の幅と高さ）を格納します。

```csharp
public struct Size : IEquatable<Size>
```

## コンストラクタ

| 名前 | 説明 |
| --- | --- |
| [Size](size/#constructor_1)(Point) | 指定された Point から `Size` 構造体の新しいインスタンスを初期化します。 |
| [Size](size/#constructor)(int, int) | 指定された寸法から `Size` 構造体の新しいインスタンスを初期化します。 |

## プロパティ

| 名前 | 説明 |
| --- | --- |
| [Height](../../system.drawing/size/height/) { get; set; } | この Size の垂直成分を取得または設定します。 |
| [IsEmpty](../../system.drawing/size/isempty/) { get; } | この Size の幅と高さが 0 であるかどうかを示す値を取得します。 |
| [Width](../../system.drawing/size/width/) { get; set; } | この Size の水平成分を取得または設定します。 |

## メソッド

| 名前 | 説明 |
| --- | --- |
| static [Add](../../system.drawing/size/add/)(Size, Size) | ある Size 構造体の幅と高さを別の Size 構造体の幅と高さに加算します。 |
| static [Ceiling](../../system.drawing/size/ceiling/)(SizeF) | 指定された SizeF 構造体を、Size 構造体に変換します。SizeF の値を次の整数に切り上げてから変換します。 |
| static [Round](../../system.drawing/size/round/)(SizeF) | 指定された SizeF 構造体を、Size 構造体に変換します。SizeF の値を最も近い整数に丸めてから変換します。 |
| static [Subtract](../../system.drawing/size/subtract/)(Size, Size) | ある Size 構造体の幅と高さを別の Size 構造体の幅と高さから減算します。 |
| static [Truncate](../../system.drawing/size/truncate/)(SizeF) | 指定された SizeF 構造体を、Size 構造体に変換します。SizeF の値を次の整数に切り捨ててから変換します。 |
| override [Equals](../../system.drawing/size/equals/#equals_1)(object) | 指定されたオブジェクトが、この Size と同じ寸法の Size であるかどうかをテストします。 |
| [Equals](../../system.drawing/size/equals/#equals)(Size) | `Size` 構造体が、この `Size` 構造体と同じサイズかどうかをテストします。 |
| override [GetHashCode](../../system.drawing/size/gethashcode/)() | この Size 構造体のハッシュコードを返します。 |
| override [ToString](../../system.drawing/size/tostring/)() | この `Size` の属性を人間が読みやすい文字列に変換します。 |
| [operator +](../../system.drawing/size/op_addition/) | ある Size 構造体の幅と高さを別の Size 構造体の幅と高さに加算します。 |
| [operator /](../../system.drawing/size/op_division/#op_division) | `Size` を Int32 で除算し、`Size` を生成します。(演算子 2 つ) |
| [operator ==](../../system.drawing/size/op_equality/) | 2 つの Size 構造体が等しいかどうかをテストします。 |
| [explicit operator](../../system.drawing/size/op_explicit/) | 指定された Size を Point に変換します。 |
| [implicit operator](../../system.drawing/size/op_implicit/) | 指定された Size を SizeF に変換します。 |
| [operator !=](../../system.drawing/size/op_inequality/) | 2 つの Size 構造体が異なるかどうかをテストします。 |
| [operator *](../../system.drawing/size/op_multiply/#op_multiply) | `Size` を Int32 と掛け算し、`Size` を生成します。(演算子 4 つ) |
| [operator -](../../system.drawing/size/op_subtraction/) | ある Size 構造体の幅と高さを別の Size 構造体の幅と高さから減算します。 |

## フィールド

| 名前 | 説明 |
| --- | --- |
| static readonly [Empty](../../system.drawing/size/empty/) | 高さと幅が 0 の Size 構造体を取得します。 |

### 参照

* namespace [System.Drawing](../../system.drawing/)
* assembly [Aspose.Drawing](../../)


