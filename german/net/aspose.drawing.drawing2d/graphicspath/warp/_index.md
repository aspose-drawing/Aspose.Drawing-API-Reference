---
title: "GraphicsPath.Warp"
second_title: "Aspose.Drawing für .NET API-Referenz"
description: "GraphicsPath-Methode. Wendet eine Verzerrungstransformation an, die durch ein Rechteck und ein Parallelogramm definiert ist, auf diesen GraphicsPath."
type: docs
weight: 350
url: /de/net/aspose.drawing.drawing2d/graphicspath/warp/
---
## Warp(PointF[], RectangleF) {#warp}

Wendet eine Verzerrungstransformation an, definiert durch ein Rechteck und ein Parallelogramm, auf diesen [`GraphicsPath`](../).

```csharp
public void Warp(PointF[] destPoints, RectangleF srcRect)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| destPoints | PointF[] | Ein Array von PointF-Strukturen, das ein Parallelogramm definiert, zu dem das durch *srcRect* definierte Rechteck transformiert wird. Das Array kann drei oder vier Elemente enthalten. Wenn das Array drei Elemente enthält, wird die rechte untere Ecke des Parallelogramms durch die ersten drei Punkte impliziert. |
| srcRect | RectangleF | Ein RectangleF, das das Rechteck darstellt, das zu dem durch *destPoints* definierten Parallelogramm transformiert wird. |

### Siehe auch

* struct [PointF](../../../aspose.drawing/pointf/)
* struct [RectangleF](../../../aspose.drawing/rectanglef/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Warp(PointF[], RectangleF, Matrix) {#warp_1}

Wendet eine Verzerrungstransformation an, definiert durch ein Rechteck und ein Parallelogramm, auf diesen [`GraphicsPath`](../).

```csharp
public void Warp(PointF[] destPoints, RectangleF srcRect, Matrix matrix)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| destPoints | PointF[] | Ein Array von PointF-Strukturen, das ein Parallelogramm definiert, zu dem das durch *srcRect* definierte Rechteck transformiert wird. Das Array kann drei oder vier Elemente enthalten. Wenn das Array drei Elemente enthält, wird die rechte untere Ecke des Parallelogramms durch die ersten drei Punkte impliziert. |
| srcRect | RectangleF | Ein RectangleF, das das Rechteck darstellt, das zu dem durch *destPoints* definierten Parallelogramm transformiert wird. |
| matrix | Matrix | Ein [`Matrix`](../../matrix/), das eine geometrische Transformation angibt, die auf den Pfad angewendet werden soll. |

### Siehe auch

* struct [PointF](../../../aspose.drawing/pointf/)
* struct [RectangleF](../../../aspose.drawing/rectanglef/)
* class [Matrix](../../matrix/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Warp(PointF[], RectangleF, Matrix, WarpMode) {#warp_2}

Wendet eine Verzerrungstransformation an, definiert durch ein Rechteck und ein Parallelogramm, auf diesen [`GraphicsPath`](../).

```csharp
public void Warp(PointF[] destPoints, RectangleF srcRect, Matrix matrix, WarpMode warpMode)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| destPoints | PointF[] | Ein Array von PointF-Strukturen, das ein Parallelogramm definiert, zu dem das durch *srcRect* definierte Rechteck transformiert wird. Das Array kann drei oder vier Elemente enthalten. Wenn das Array drei Elemente enthält, wird die rechte untere Ecke des Parallelogramms durch die ersten drei Punkte impliziert. |
| srcRect | RectangleF | Ein RectangleF, das das Rechteck darstellt, das zu dem durch *destPoints* definierten Parallelogramm transformiert wird. |
| matrix | Matrix | Ein [`Matrix`](../../matrix/), das eine geometrische Transformation angibt, die auf den Pfad angewendet werden soll. |
| warpMode | WarpMode | Ein [`WarpMode`](../../warpmode/)-Aufzählungstyp, der angibt, ob diese Verzerrungsoperation perspektivisch oder bilinear erfolgt. |

### Siehe auch

* struct [PointF](../../../aspose.drawing/pointf/)
* struct [RectangleF](../../../aspose.drawing/rectanglef/)
* class [Matrix](../../matrix/)
* enum [WarpMode](../../warpmode/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Warp(PointF[], RectangleF, Matrix, WarpMode, float) {#warp_3}

Wendet eine Verzerrungstransformation an, definiert durch ein Rechteck und ein Parallelogramm, auf diesen [`GraphicsPath`](../).

```csharp
public void Warp(PointF[] destPoints, RectangleF srcRect, Matrix matrix, WarpMode warpMode, 
    float flatness)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| destPoints | PointF[] | Ein Array von PointF-Strukturen, das ein Parallelogramm definiert, zu dem das durch *srcRect* definierte Rechteck transformiert wird. Das Array kann drei oder vier Elemente enthalten. Wenn das Array drei Elemente enthält, wird die rechte untere Ecke des Parallelogramms durch die ersten drei Punkte impliziert. |
| srcRect | RectangleF | Ein RectangleF, das das Rechteck darstellt, das zu dem durch *destPoints* definierten Parallelogramm transformiert wird. |
| matrix | Matrix | Ein [`Matrix`](../../matrix/), das eine geometrische Transformation angibt, die auf den Pfad angewendet werden soll. |
| warpMode | WarpMode | Ein [`WarpMode`](../../warpmode/)-Aufzählungstyp, der angibt, ob diese Verzerrungsoperation perspektivisch oder bilinear erfolgt. |
| Flachheit | Single | Ein Wert von 0 bis 1, der angibt, wie flach der resultierende Pfad ist. Weitere Informationen finden Sie in den Flatten-Methoden. |

### Siehe auch

* struct [PointF](../../../aspose.drawing/pointf/)
* struct [RectangleF](../../../aspose.drawing/rectanglef/)
* class [Matrix](../../matrix/)
* enum [WarpMode](../../warpmode/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)


