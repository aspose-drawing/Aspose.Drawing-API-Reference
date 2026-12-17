---
title: "GraphicsPath.GetBounds"
second_title: "Aspose.Drawing für .NET API-Referenz"
description: "GraphicsPath-Methode. Gibt ein Rechteck zurück, das diesen GraphicsPath begrenzt."
type: docs
weight: 260
url: /de/net/aspose.drawing.drawing2d/graphicspath/getbounds/
---
## GetBounds() {#getbounds}

Gibt ein Rechteck zurück, das diesen GraphicsPath begrenzt.

```csharp
public RectangleF GetBounds()
```

### Rückgabewert

Ein RectangleF, das ein Rechteck darstellt, das diesen GraphicsPath begrenzt.

### Siehe auch

* struct [RectangleF](../../../aspose.drawing/rectanglef/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)

---

## GetBounds(Matrix) {#getbounds_1}

Gibt ein Rechteck zurück, das diesen GraphicsPath begrenzt, wenn dieser Pfad durch die angegebene Matrix transformiert wird.

```csharp
public RectangleF GetBounds(Matrix matrix)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| matrix | Matrix | Die Matrix, die eine Transformation angibt, die vor der Berechnung des Begrenzungsrechtecks auf diesen Pfad angewendet wird. Dieser Pfad wird nicht dauerhaft transformiert; die Transformation wird nur während des Vorgangs zur Berechnung des Begrenzungsrechtecks verwendet. |

### Rückgabewert

Ein RectangleF, das ein Rechteck darstellt, das diesen GraphicsPath begrenzt.

### Siehe auch

* struct [RectangleF](../../../aspose.drawing/rectanglef/)
* class [Matrix](../../matrix/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)

---

## GetBounds(Matrix, Pen) {#getbounds_2}

Gibt ein Rechteck zurück, das diesen GraphicsPath begrenzt, wenn der aktuelle Pfad durch die angegebene Matrix transformiert und mit dem angegebenen Pen gezeichnet wird.

```csharp
public RectangleF GetBounds(Matrix matrix, Pen pen)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| matrix | Matrix | Die Matrix, die eine Transformation angibt, die vor der Berechnung des Begrenzungsrechtecks auf diesen Pfad angewendet wird. Dieser Pfad wird nicht dauerhaft transformiert; die Transformation wird nur während des Vorgangs zur Berechnung des Begrenzungsrechtecks verwendet. |
| Stift | Stift | Der Stift, mit dem der GraphicsPath gezeichnet wird. |

### Rückgabewert

Ein RectangleF, das ein Rechteck darstellt, das diesen GraphicsPath begrenzt.

### Siehe auch

* struct [RectangleF](../../../aspose.drawing/rectanglef/)
* class [Matrix](../../matrix/)
* class [Pen](../../../aspose.drawing/pen/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)


