---
title: "GraphicsPath.AddCurve"
second_title: "Aspose.Drawing voor .NET API-referentie"
description: "GraphicsPath-methode. Voegt een spline-curve toe aan de huidige figuur. Er wordt een cardinal spline-curve gebruikt omdat de curve door elk van de punten in de array loopt."
type: docs
weight: 110
url: /nl/net/aspose.drawing.drawing2d/graphicspath/addcurve/
---
## AddCurve(Point[]) {#addcurve_3}

Voegt een spline‑curve toe aan de huidige figuur. Er wordt een cardinal‑spline‑curve gebruikt omdat de curve door elk punt in de array loopt.

```csharp
public void AddCurve(Point[] points)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| punten | Point[] | Een array van Point-structuren die de punten vertegenwoordigen die de curve definiëren. |

### Zie ook

* struct [Point](../../../aspose.drawing/point/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)

---

## AddCurve(PointF[]) {#addcurve}

Voegt een spline‑curve toe aan de huidige figuur. Er wordt een cardinal‑spline‑curve gebruikt omdat de curve door elk punt in de array loopt.

```csharp
public void AddCurve(PointF[] points)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| punten | PointF[] | Een array van PointF-structuren die de punten vertegenwoordigen die de curve definiëren. |

### Zie ook

* struct [PointF](../../../aspose.drawing/pointf/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)

---

## AddCurve(PointF[], float) {#addcurve_2}

Voegt een spline‑curve toe aan de huidige figuur.

```csharp
public void AddCurve(PointF[] points, float tension)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| punten | PointF[] | Een array van PointF-structuren die de punten vertegenwoordigen die de curve definiëren. |
| spanning | Single | Een waarde die de hoeveelheid aangeeft waarmee de curve buigt tussen controlepunten. Waarden groter dan 1 geven onvoorspelbare resultaten. |

### Zie ook

* struct [PointF](../../../aspose.drawing/pointf/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)

---

## AddCurve(PointF[], int, int, float) {#addcurve_1}

Voegt een spline‑curve toe aan de huidige figuur.

```csharp
public void AddCurve(PointF[] points, int offset, int numberOfSegments, float tension)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| punten | PointF[] | Een array van PointF-structuren die de punten vertegenwoordigen die de curve definiëren. |
| offset | Int32 | De index van het element in de *points*-array dat wordt gebruikt als het eerste punt in de curve. |
| numberOfSegments | Int32 | Het aantal segmenten dat wordt gebruikt om de curve te tekenen. Een segment kan worden gezien als een lijn die twee punten verbindt. |
| spanning | Single | Een waarde die de hoeveelheid aangeeft waarmee de curve buigt tussen controlepunten. Waarden groter dan 1 geven onvoorspelbare resultaten. |

### Zie ook

* struct [PointF](../../../aspose.drawing/pointf/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)


