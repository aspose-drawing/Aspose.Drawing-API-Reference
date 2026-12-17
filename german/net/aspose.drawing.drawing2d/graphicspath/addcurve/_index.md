---
title: "GraphicsPath.AddCurve"
second_title: "Aspose.Drawing für .NET API-Referenz"
description: "GraphicsPath-Methode. Fügt der aktuellen Figur eine Spline-Kurve hinzu. Es wird eine kardinale Spline-Kurve verwendet, weil die Kurve durch jeden der Punkte im Array verläuft."
type: docs
weight: 110
url: /de/net/aspose.drawing.drawing2d/graphicspath/addcurve/
---
## AddCurve(Point[]) {#addcurve_3}

Fügt der aktuellen Figur eine Spline-Kurve hinzu. Es wird eine Kardinal-Spline-Kurve verwendet, weil die Kurve durch jeden Punkt im Array verläuft.

```csharp
public void AddCurve(Point[] points)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| points | Point[] | Ein Array von Point-Strukturen, das die Punkte darstellt, die die Kurve definieren. |

### Siehe auch

* struct [Point](../../../aspose.drawing/point/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)

---

## AddCurve(PointF[]) {#addcurve}

Fügt der aktuellen Figur eine Spline-Kurve hinzu. Es wird eine Kardinal-Spline-Kurve verwendet, weil die Kurve durch jeden Punkt im Array verläuft.

```csharp
public void AddCurve(PointF[] points)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| points | PointF[] | Ein Array von PointF-Strukturen, das die Punkte darstellt, die die Kurve definieren. |

### Siehe auch

* struct [PointF](../../../aspose.drawing/pointf/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)

---

## AddCurve(PointF[], float) {#addcurve_2}

Fügt der aktuellen Figur eine Spline-Kurve hinzu.

```csharp
public void AddCurve(PointF[] points, float tension)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| points | PointF[] | Ein Array von PointF-Strukturen, das die Punkte darstellt, die die Kurve definieren. |
| tension | Single | Ein Wert, der die Menge angibt, um die die Kurve zwischen den Kontrollpunkten gebogen wird. Werte größer als 1 führen zu unvorhersehbaren Ergebnissen. |

### Siehe auch

* struct [PointF](../../../aspose.drawing/pointf/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)

---

## AddCurve(PointF[], int, int, float) {#addcurve_1}

Fügt der aktuellen Figur eine Spline-Kurve hinzu.

```csharp
public void AddCurve(PointF[] points, int offset, int numberOfSegments, float tension)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| points | PointF[] | Ein Array von PointF-Strukturen, das die Punkte darstellt, die die Kurve definieren. |
| offset | Int32 | Der Index des Elements im *points*-Array, das als erster Punkt der Kurve verwendet wird. |
| numberOfSegments | Int32 | Die Anzahl der Segmente, die zum Zeichnen der Kurve verwendet werden. Ein Segment kann als eine Linie betrachtet werden, die zwei Punkte verbindet. |
| tension | Single | Ein Wert, der die Menge angibt, um die die Kurve zwischen den Kontrollpunkten gebogen wird. Werte größer als 1 führen zu unvorhersehbaren Ergebnissen. |

### Siehe auch

* struct [PointF](../../../aspose.drawing/pointf/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)


