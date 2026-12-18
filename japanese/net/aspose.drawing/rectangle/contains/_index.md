---
title: "Rectangle.Contains"
second_title: "Aspose.Drawing（.NET 用）API リファレンス"
description: "Rectangle メソッド。指定された点がこの Rectangle 構造体に含まれているかどうかを判定します。"
type: docs
weight: 210
url: /ja/net/aspose.drawing/rectangle/contains/
---
## Contains(int, int) {#contains_2}

指定された点がこの Rectangle 構造体内に含まれるかどうかを判断します。

```csharp
public bool Contains(int x, int y)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| x | Int32 | テストする点の x 座標。 |
| y | Int32 | テストする点の y 座標。 |

### 戻り値

このメソッドは、*x* と *y* で定義された点がこの Rectangle 構造体に含まれている場合に `true` を返し、そうでない場合は `false` を返します。

### 参照

* struct [Rectangle](../)
* namespace [Aspose.Drawing](../../rectangle/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Contains(Point) {#contains}

指定された点がこの Rectangle 構造体内に含まれるかどうかを判断します。

```csharp
public bool Contains(Point pt)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| pt | Point | テストする Point。 |

### 戻り値

このメソッドは、*pt* で表される点がこの Rectangle 構造体に含まれている場合に `true` を返し、そうでない場合は `false` を返します。

### 参照

* struct [Point](../../point/)
* struct [Rectangle](../)
* namespace [Aspose.Drawing](../../rectangle/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Contains(Rectangle) {#contains_1}

この [`Rectangle`](../) で表される矩形領域に、*rect* で表される矩形領域が完全に含まれているかどうかを判定します。

```csharp
public bool Contains(Rectangle rect)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| rect | Rectangle | テストする [`Rectangle`](../)。 |

### 戻り値

このメソッドは、*rect* で表される矩形がこの [`Rectangle`](../) で表される矩形領域に完全に含まれている場合に `true` を返し、そうでない場合は `false` を返します。

### 参照

* struct [Rectangle](../)
* namespace [Aspose.Drawing](../../rectangle/)
* assembly [Aspose.Drawing.Common](../../../)


