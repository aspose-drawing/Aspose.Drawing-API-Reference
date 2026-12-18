---
title: "GraphicsPath.GetBounds"
second_title: "Aspose.Drawing（.NET 用）API リファレンス"
description: "GraphicsPath メソッド。この GraphicsPath を囲む矩形を返します。"
type: docs
weight: 260
url: /ja/net/aspose.drawing.drawing2d/graphicspath/getbounds/
---
## GetBounds() {#getbounds}

この GraphicsPath を囲む矩形を返します。

```csharp
public RectangleF GetBounds()
```

### 戻り値

この GraphicsPath を囲む矩形を表す RectangleF です。

### 参照

* struct [RectangleF](../../../aspose.drawing/rectanglef/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)

---

## GetBounds(Matrix) {#getbounds_1}

指定された行列でこのパスが変換されたときに、この GraphicsPath を囲む矩形を返します。

```csharp
public RectangleF GetBounds(Matrix matrix)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| matrix | Matrix | バウンディング矩形が計算される前にこのパスに適用される変換を指定する Matrix です。このパスは永続的に変換されるわけではなく、変換はバウンディング矩形の計算中のみ使用されます。 |

### 戻り値

この GraphicsPath を囲む矩形を表す RectangleF です。

### 参照

* struct [RectangleF](../../../aspose.drawing/rectanglef/)
* class [Matrix](../../matrix/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)

---

## GetBounds(Matrix, Pen) {#getbounds_2}

指定された行列で現在のパスが変換され、指定されたペンで描画されたときに、この GraphicsPath を囲む矩形を返します。

```csharp
public RectangleF GetBounds(Matrix matrix, Pen pen)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| matrix | Matrix | バウンディング矩形が計算される前にこのパスに適用される変換を指定する Matrix です。このパスは永続的に変換されるわけではなく、変換はバウンディング矩形の計算中のみ使用されます。 |
| ペン | Pen | GraphicsPath を描画するための Pen です。 |

### 戻り値

この GraphicsPath を囲む矩形を表す RectangleF です。

### 参照

* struct [RectangleF](../../../aspose.drawing/rectanglef/)
* class [Matrix](../../matrix/)
* class [Pen](../../../aspose.drawing/pen/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)


