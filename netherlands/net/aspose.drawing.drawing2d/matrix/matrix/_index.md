---
title: "Matrix.Matrix"
second_title: "Aspose.Drawing voor .NET API-referentie"
description: "Matrix-constructeur. Initialiseert een nieuw exemplaar van de Matrix-klasse als de identiteitsmatrix."
type: docs
weight: 10
url: /nl/net/aspose.drawing.drawing2d/matrix/matrix/
---
## Matrix() {#constructor}

Initialiseert een nieuw exemplaar van de Matrix-klasse als de identiteitsmatrix.

```csharp
public Matrix()
```

### Zie ook

* class [Matrix](../)
* namespace [Aspose.Drawing.Drawing2D](../../matrix/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Matrix(float, float, float, float, float, float) {#constructor_3}

Initialiseert een nieuw exemplaar van de Matrix-klasse met de opgegeven elementen.

```csharp
public Matrix(float m11, float m12, float m21, float m22, float dx, float dy)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| m11 | Single | De waarde in de eerste rij en eerste kolom van de nieuwe Matrix. |
| m12 | Single | De waarde in de eerste rij en tweede kolom van de nieuwe Matrix. |
| m21 | Single | De waarde in de tweede rij en eerste kolom van de nieuwe Matrix. |
| m22 | Single | De waarde in de tweede rij en tweede kolom van de nieuwe Matrix. |
| dx | Single | De waarde in de derde rij en eerste kolom van de nieuwe Matrix. |
| dy | Single | De waarde in de derde rij en tweede kolom van de nieuwe Matrix. |

### Zie ook

* class [Matrix](../)
* namespace [Aspose.Drawing.Drawing2D](../../matrix/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Matrix(Rectangle, Point[]) {#constructor_1}

Initialiseert een nieuw exemplaar van de [`Matrix`](../) klasse naar de geometrische transformatie die wordt gedefinieerd door het opgegeven rechthoek en array van punten.

```csharp
public Matrix(Rectangle rect, Point[] plgpts)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| rect | Rectangle | Een Rectangle-structuur die het te transformeren rechthoek vertegenwoordigt. |
| plgpts | Point[] | Een array van drie Point-structuren die de punten van een parallellogram vertegenwoordigt waartoe de linkerboven-, rechterboven- en linksonderhoek van het rechthoek worden getransformeerd. De rechteronderhoek van het parallellogram wordt geïmpliceerd door de eerste drie hoeken. |

### Zie ook

* struct [Rectangle](../../../aspose.drawing/rectangle/)
* struct [Point](../../../aspose.drawing/point/)
* class [Matrix](../)
* namespace [Aspose.Drawing.Drawing2D](../../matrix/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Matrix(RectangleF, PointF[]) {#constructor_2}

Initialiseert een nieuw exemplaar van de [`Matrix`](../) klasse naar de geometrische transformatie die wordt gedefinieerd door het opgegeven rechthoek en array van punten.

```csharp
public Matrix(RectangleF rect, PointF[] plgpts)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| rect | RectangleF | Een RectangleF-structuur die de te transformeren rechthoek vertegenwoordigt. |
| plgpts | PointF[] | Een array van drie PointF-structuren die de punten van een parallellogram vertegenwoordigen waartoe de linkerboven-, rechterboven- en linksonderhoeken van de rechthoek moeten worden getransformeerd. De rechteronderhoek van het parallellogram wordt geïmpliceerd door de eerste drie hoeken. |

### Zie ook

* struct [RectangleF](../../../aspose.drawing/rectanglef/)
* struct [PointF](../../../aspose.drawing/pointf/)
* class [Matrix](../)
* namespace [Aspose.Drawing.Drawing2D](../../matrix/)
* assembly [Aspose.Drawing.Common](../../../)


