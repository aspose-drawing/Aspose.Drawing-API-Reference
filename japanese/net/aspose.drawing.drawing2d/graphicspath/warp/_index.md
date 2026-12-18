---
title: "GraphicsPath.Warp"
second_title: "Aspose.Drawing（.NET 用）API リファレンス"
description: "GraphicsPath メソッド。矩形と平行四辺形で定義されたワープ変換をこの GraphicsPath に適用します。"
type: docs
weight: 350
url: /ja/net/aspose.drawing.drawing2d/graphicspath/warp/
---
## Warp(PointF[], RectangleF) {#warp}

矩形と平行四辺形で定義されたワープ変換をこの [`GraphicsPath`](../) に適用します。

```csharp
public void Warp(PointF[] destPoints, RectangleF srcRect)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| destPoints | PointF[] | *srcRect* で定義された矩形が変換される平行四辺形を定義する PointF 構造体の配列。この配列は 3 要素または 4 要素を含めることができます。配列が 3 要素の場合、平行四辺形の右下隅は最初の 3 点から暗黙的に決定されます。 |
| srcRect | RectangleF | *destPoints* で定義された平行四辺形に変換される矩形を表す RectangleF。 |

### 参照

* struct [PointF](../../../aspose.drawing/pointf/)
* struct [RectangleF](../../../aspose.drawing/rectanglef/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Warp(PointF[], RectangleF, Matrix) {#warp_1}

矩形と平行四辺形で定義されたワープ変換をこの [`GraphicsPath`](../) に適用します。

```csharp
public void Warp(PointF[] destPoints, RectangleF srcRect, Matrix matrix)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| destPoints | PointF[] | *srcRect* で定義された矩形が変換される平行四辺形を定義する PointF 構造体の配列。この配列は 3 要素または 4 要素を含めることができます。配列が 3 要素の場合、平行四辺形の右下隅は最初の 3 点から暗黙的に決定されます。 |
| srcRect | RectangleF | *destPoints* で定義された平行四辺形に変換される矩形を表す RectangleF。 |
| matrix | Matrix | パスに適用する幾何変換を指定する [`Matrix`](../../matrix/)。 |

### 参照

* struct [PointF](../../../aspose.drawing/pointf/)
* struct [RectangleF](../../../aspose.drawing/rectanglef/)
* class [Matrix](../../matrix/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Warp(PointF[], RectangleF, Matrix, WarpMode) {#warp_2}

矩形と平行四辺形で定義されたワープ変換をこの [`GraphicsPath`](../) に適用します。

```csharp
public void Warp(PointF[] destPoints, RectangleF srcRect, Matrix matrix, WarpMode warpMode)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| destPoints | PointF[] | *srcRect* で定義された矩形が変換される平行四辺形を定義する PointF 構造体の配列。この配列は 3 要素または 4 要素を含めることができます。配列が 3 要素の場合、平行四辺形の右下隅は最初の 3 点から暗黙的に決定されます。 |
| srcRect | RectangleF | *destPoints* で定義された平行四辺形に変換される矩形を表す RectangleF。 |
| matrix | Matrix | パスに適用する幾何変換を指定する [`Matrix`](../../matrix/)。 |
| warpMode | WarpMode | このワープ操作が透視モードまたは双一次モードを使用するかを指定する [`WarpMode`](../../warpmode/) 列挙体。 |

### 参照

* struct [PointF](../../../aspose.drawing/pointf/)
* struct [RectangleF](../../../aspose.drawing/rectanglef/)
* class [Matrix](../../matrix/)
* enum [WarpMode](../../warpmode/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Warp(PointF[], RectangleF, Matrix, WarpMode, float) {#warp_3}

矩形と平行四辺形で定義されたワープ変換をこの [`GraphicsPath`](../) に適用します。

```csharp
public void Warp(PointF[] destPoints, RectangleF srcRect, Matrix matrix, WarpMode warpMode, 
    float flatness)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| destPoints | PointF[] | *srcRect* で定義された矩形が変換される平行四辺形を定義する PointF 構造体の配列。この配列は 3 要素または 4 要素を含めることができます。配列が 3 要素の場合、平行四辺形の右下隅は最初の 3 点から暗黙的に決定されます。 |
| srcRect | RectangleF | *destPoints* で定義された平行四辺形に変換される矩形を表す RectangleF。 |
| matrix | Matrix | パスに適用する幾何変換を指定する [`Matrix`](../../matrix/)。 |
| warpMode | WarpMode | このワープ操作が透視モードまたは双一次モードを使用するかを指定する [`WarpMode`](../../warpmode/) 列挙体。 |
| flatness | Single | 0 から 1 の値で、結果のパスがどれだけ平坦かを指定します。詳細については、Flatten メソッドを参照してください。 |

### 参照

* struct [PointF](../../../aspose.drawing/pointf/)
* struct [RectangleF](../../../aspose.drawing/rectanglef/)
* class [Matrix](../../matrix/)
* enum [WarpMode](../../warpmode/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)


