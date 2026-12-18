---
title: "GraphicsPath.AddCurve"
second_title: "Riferimento API di Aspose.Drawing per .NET"
description: "Metodo GraphicsPath. Aggiunge una curva spline alla figura corrente. Viene utilizzata una curva spline cardinale perché la curva passa attraverso ciascuno dei punti nell'array"
type: docs
weight: 110
url: /it/net/aspose.drawing.drawing2d/graphicspath/addcurve/
---
## AddCurve(Point[]) {#addcurve_3}

Aggiunge una curva spline alla figura corrente. Viene utilizzata una curva spline cardinale perché la curva passa attraverso ciascuno dei punti nell'array.

```csharp
public void AddCurve(Point[] points)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| punti | Point[] | Un array di strutture Point che rappresenta i punti che definiscono la curva. |

### Vedi anche

* struct [Point](../../../aspose.drawing/point/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)

---

## AddCurve(PointF[]) {#addcurve}

Aggiunge una curva spline alla figura corrente. Viene utilizzata una curva spline cardinale perché la curva passa attraverso ciascuno dei punti nell'array.

```csharp
public void AddCurve(PointF[] points)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| punti | PointF[] | Un array di strutture PointF che rappresenta i punti che definiscono la curva. |

### Vedi anche

* struct [PointF](../../../aspose.drawing/pointf/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)

---

## AddCurve(PointF[], float) {#addcurve_2}

Aggiunge una curva spline alla figura corrente.

```csharp
public void AddCurve(PointF[] points, float tension)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| punti | PointF[] | Un array di strutture PointF che rappresenta i punti che definiscono la curva. |
| tensione | Single | Un valore che specifica la quantità di curvatura della curva tra i punti di controllo. Valori superiori a 1 producono risultati imprevedibili. |

### Vedi anche

* struct [PointF](../../../aspose.drawing/pointf/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)

---

## AddCurve(PointF[], int, int, float) {#addcurve_1}

Aggiunge una curva spline alla figura corrente.

```csharp
public void AddCurve(PointF[] points, int offset, int numberOfSegments, float tension)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| punti | PointF[] | Un array di strutture PointF che rappresenta i punti che definiscono la curva. |
| offset | Int32 | L'indice dell'elemento nell'array *points* che viene usato come primo punto della curva. |
| numberOfSegments | Int32 | Il numero di segmenti usati per disegnare la curva. Un segmento può essere considerato una linea che collega due punti. |
| tensione | Single | Un valore che specifica la quantità di curvatura della curva tra i punti di controllo. Valori superiori a 1 producono risultati imprevedibili. |

### Vedi anche

* struct [PointF](../../../aspose.drawing/pointf/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)


