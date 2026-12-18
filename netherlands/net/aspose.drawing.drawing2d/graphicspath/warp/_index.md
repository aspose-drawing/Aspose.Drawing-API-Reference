---
title: "GraphicsPath.Warp"
second_title: "Aspose.Drawing voor .NET API-referentie"
description: "GraphicsPath-methode. Past een warp-transformatie toe die gedefinieerd is door een rechthoek en een parallellogram op deze GraphicsPath"
type: docs
weight: 350
url: /nl/net/aspose.drawing.drawing2d/graphicspath/warp/
---
## Warp(PointF[], RectangleF) {#warp}

Past een warp-transformatie, gedefinieerd door een rechthoek en een parallellogram, toe op deze [`GraphicsPath`](../).

```csharp
public void Warp(PointF[] destPoints, RectangleF srcRect)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| destPoints | PointF[] | Een array van PointF-structuren die een parallellogram definiëren waartoe de door *srcRect* gedefinieerde rechthoek wordt getransformeerd. De array kan drie of vier elementen bevatten. Als de array drie elementen bevat, wordt de rechteronderhoek van het parallellogram geïmpliceerd door de eerste drie punten. |
| srcRect | RectangleF | Een RectangleF die de rechthoek vertegenwoordigt die wordt getransformeerd naar het parallellogram gedefinieerd door *destPoints*. |

### Zie ook

* struct [PointF](../../../aspose.drawing/pointf/)
* struct [RectangleF](../../../aspose.drawing/rectanglef/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Warp(PointF[], RectangleF, Matrix) {#warp_1}

Past een warp-transformatie, gedefinieerd door een rechthoek en een parallellogram, toe op deze [`GraphicsPath`](../).

```csharp
public void Warp(PointF[] destPoints, RectangleF srcRect, Matrix matrix)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| destPoints | PointF[] | Een array van PointF-structuren die een parallellogram definiëren waartoe de door *srcRect* gedefinieerde rechthoek wordt getransformeerd. De array kan drie of vier elementen bevatten. Als de array drie elementen bevat, wordt de rechteronderhoek van het parallellogram geïmpliceerd door de eerste drie punten. |
| srcRect | RectangleF | Een RectangleF die de rechthoek vertegenwoordigt die wordt getransformeerd naar het parallellogram gedefinieerd door *destPoints*. |
| matrix | Matrix | Een [`Matrix`](../../matrix/) die een geometrische transformatie specificeert die op het pad moet worden toegepast. |

### Zie ook

* struct [PointF](../../../aspose.drawing/pointf/)
* struct [RectangleF](../../../aspose.drawing/rectanglef/)
* class [Matrix](../../matrix/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Warp(PointF[], RectangleF, Matrix, WarpMode) {#warp_2}

Past een warp-transformatie, gedefinieerd door een rechthoek en een parallellogram, toe op deze [`GraphicsPath`](../).

```csharp
public void Warp(PointF[] destPoints, RectangleF srcRect, Matrix matrix, WarpMode warpMode)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| destPoints | PointF[] | Een array van PointF-structuren die een parallellogram definiëren waartoe de door *srcRect* gedefinieerde rechthoek wordt getransformeerd. De array kan drie of vier elementen bevatten. Als de array drie elementen bevat, wordt de rechteronderhoek van het parallellogram geïmpliceerd door de eerste drie punten. |
| srcRect | RectangleF | Een RectangleF die de rechthoek vertegenwoordigt die wordt getransformeerd naar het parallellogram gedefinieerd door *destPoints*. |
| matrix | Matrix | Een [`Matrix`](../../matrix/) die een geometrische transformatie specificeert die op het pad moet worden toegepast. |
| warpMode | WarpMode | Een [`WarpMode`](../../warpmode/) enumeratie die aangeeft of deze warp-bewerking perspectief- of bilineaire modus gebruikt. |

### Zie ook

* struct [PointF](../../../aspose.drawing/pointf/)
* struct [RectangleF](../../../aspose.drawing/rectanglef/)
* class [Matrix](../../matrix/)
* enum [WarpMode](../../warpmode/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Warp(PointF[], RectangleF, Matrix, WarpMode, float) {#warp_3}

Past een warp-transformatie, gedefinieerd door een rechthoek en een parallellogram, toe op deze [`GraphicsPath`](../).

```csharp
public void Warp(PointF[] destPoints, RectangleF srcRect, Matrix matrix, WarpMode warpMode, 
    float flatness)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| destPoints | PointF[] | Een array van PointF-structuren die een parallellogram definiëren waartoe de door *srcRect* gedefinieerde rechthoek wordt getransformeerd. De array kan drie of vier elementen bevatten. Als de array drie elementen bevat, wordt de rechteronderhoek van het parallellogram geïmpliceerd door de eerste drie punten. |
| srcRect | RectangleF | Een RectangleF die de rechthoek vertegenwoordigt die wordt getransformeerd naar het parallellogram gedefinieerd door *destPoints*. |
| matrix | Matrix | Een [`Matrix`](../../matrix/) die een geometrische transformatie specificeert die op het pad moet worden toegepast. |
| warpMode | WarpMode | Een [`WarpMode`](../../warpmode/) enumeratie die aangeeft of deze warp-bewerking perspectief- of bilineaire modus gebruikt. |
| flatness | Single | Een waarde van 0 tot 1 die aangeeft hoe vlak het resulterende pad is. Voor meer informatie, zie de Flatten methods. |

### Zie ook

* struct [PointF](../../../aspose.drawing/pointf/)
* struct [RectangleF](../../../aspose.drawing/rectanglef/)
* class [Matrix](../../matrix/)
* enum [WarpMode](../../warpmode/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)


