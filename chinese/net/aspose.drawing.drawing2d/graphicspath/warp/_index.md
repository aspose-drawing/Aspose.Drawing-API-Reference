---
title: "GraphicsPath.Warp"
second_title: "Aspose.Drawing 适用于 .NET API 参考"
description: "GraphicsPath 方法。对该 GraphicsPath 应用由矩形和平行四边形定义的扭曲变换。"
type: docs
weight: 350
url: /zh/net/aspose.drawing.drawing2d/graphicspath/warp/
---
## Warp(PointF[], RectangleF) {#warp}

对该 [`GraphicsPath`](../) 应用由矩形和平行四边形定义的扭曲变换。

```csharp
public void Warp(PointF[] destPoints, RectangleF srcRect)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| destPoints | PointF[] | 一个 PointF 结构数组，定义一个平行四边形，矩形 *srcRect* 将被转换到该平行四边形。数组可以包含三或四个元素。如果数组包含三个元素，则平行四边形的右下角由前三个点暗示。 |
| srcRect | RectangleF | 一个 RectangleF，表示被转换到由 *destPoints* 定义的平行四边形的矩形。 |

### 另请参阅

* struct [PointF](../../../aspose.drawing/pointf/)
* struct [RectangleF](../../../aspose.drawing/rectanglef/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Warp(PointF[], RectangleF, Matrix) {#warp_1}

对该 [`GraphicsPath`](../) 应用由矩形和平行四边形定义的扭曲变换。

```csharp
public void Warp(PointF[] destPoints, RectangleF srcRect, Matrix matrix)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| destPoints | PointF[] | 一个 PointF 结构数组，定义一个平行四边形，矩形 *srcRect* 将被转换到该平行四边形。数组可以包含三或四个元素。如果数组包含三个元素，则平行四边形的右下角由前三个点暗示。 |
| srcRect | RectangleF | 一个 RectangleF，表示被转换到由 *destPoints* 定义的平行四边形的矩形。 |
| matrix | Matrix | 一个 [`Matrix`](../../matrix/) 用于指定要应用于路径的几何变换。 |

### 另请参阅

* struct [PointF](../../../aspose.drawing/pointf/)
* struct [RectangleF](../../../aspose.drawing/rectanglef/)
* class [Matrix](../../matrix/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Warp(PointF[], RectangleF, Matrix, WarpMode) {#warp_2}

对该 [`GraphicsPath`](../) 应用由矩形和平行四边形定义的扭曲变换。

```csharp
public void Warp(PointF[] destPoints, RectangleF srcRect, Matrix matrix, WarpMode warpMode)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| destPoints | PointF[] | 一个 PointF 结构数组，用于定义一个平行四边形，矩形由 *srcRect* 定义并被转换到该平行四边形。数组可以包含三或四个元素。如果数组包含三个元素，则平行四边形的右下角由前三个点暗示。 |
| srcRect | RectangleF | 一个 RectangleF，表示被转换到由 *destPoints* 定义的平行四边形的矩形。 |
| matrix | Matrix | 一个 [`Matrix`](../../matrix/) 用于指定要应用于路径的几何变换。 |
| warpMode | WarpMode | 一个 [`WarpMode`](../../warpmode/) 枚举，用于指定此扭曲操作是使用透视模式还是双线性模式。 |

### 另请参阅

* struct [PointF](../../../aspose.drawing/pointf/)
* struct [RectangleF](../../../aspose.drawing/rectanglef/)
* class [Matrix](../../matrix/)
* enum [WarpMode](../../warpmode/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Warp(PointF[], RectangleF, Matrix, WarpMode, float) {#warp_3}

对该 [`GraphicsPath`](../) 应用由矩形和平行四边形定义的扭曲变换。

```csharp
public void Warp(PointF[] destPoints, RectangleF srcRect, Matrix matrix, WarpMode warpMode, 
    float flatness)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| destPoints | PointF[] | 一个 PointF 结构数组，定义一个平行四边形，矩形 *srcRect* 将被转换到该平行四边形。数组可以包含三或四个元素。如果数组包含三个元素，则平行四边形的右下角由前三个点暗示。 |
| srcRect | RectangleF | 一个 RectangleF，表示被转换到由 *destPoints* 定义的平行四边形的矩形。 |
| matrix | Matrix | 一个 [`Matrix`](../../matrix/) 用于指定要应用于路径的几何变换。 |
| warpMode | WarpMode | 一个 [`WarpMode`](../../warpmode/) 枚举，用于指定此扭曲操作是使用透视模式还是双线性模式。 |
| 平滑度 | Single | 一个介于 0 到 1 之间的值，用于指定结果路径的平坦程度。更多信息，请参阅 Flatten 方法。 |

### 另请参阅

* struct [PointF](../../../aspose.drawing/pointf/)
* struct [RectangleF](../../../aspose.drawing/rectanglef/)
* class [Matrix](../../matrix/)
* enum [WarpMode](../../warpmode/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)


