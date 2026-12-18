---
title: "GraphicsPath.GetBounds"
second_title: "Aspose.Drawing för .NET API-referens"
description: "GraphicsPath-metod. Returnerar en rektangel som avgränsar detta GraphicsPath"
type: docs
weight: 260
url: /sv/net/aspose.drawing.drawing2d/graphicspath/getbounds/
---
## GetBounds() {#getbounds}

Returnerar en rektangel som omger detta `GraphicsPath`.

```csharp
public RectangleF GetBounds()
```

### Returvärde

En RectangleF som representerar en rektangel som avgränsar detta GraphicsPath.

### Se även

* struct [RectangleF](../../../aspose.drawing/rectanglef/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)

---

## GetBounds(Matrix) {#getbounds_1}

Returnerar en rektangel som omger detta `GraphicsPath` när denna bana transformeras med den angivna `Matrix`.

```csharp
public RectangleF GetBounds(Matrix matrix)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| matris | Matrix | Matrix som specificerar en transformation som ska tillämpas på denna sökväg innan den avgränsande rektangeln beräknas. Denna sökväg transformeras inte permanent; transformationen används endast under beräkningen av den avgränsande rektangeln. |

### Returvärde

En RectangleF som representerar en rektangel som avgränsar detta GraphicsPath.

### Se även

* struct [RectangleF](../../../aspose.drawing/rectanglef/)
* class [Matrix](../../matrix/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)

---

## GetBounds(Matrix, Pen) {#getbounds_2}

Returnerar en rektangel som omger detta `GraphicsPath` när den aktuella banan transformeras med den angivna `Matrix` och ritas med den angivna `Pen`.

```csharp
public RectangleF GetBounds(Matrix matrix, Pen pen)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| matris | Matrix | Matrix som specificerar en transformation som ska tillämpas på denna sökväg innan den avgränsande rektangeln beräknas. Denna sökväg transformeras inte permanent; transformationen används endast under beräkningen av den avgränsande rektangeln. |
| penna | Penna | Pen som ska användas för att rita GraphicsPath. |

### Returvärde

En RectangleF som representerar en rektangel som avgränsar detta GraphicsPath.

### Se även

* struct [RectangleF](../../../aspose.drawing/rectanglef/)
* class [Matrix](../../matrix/)
* class [Pen](../../../aspose.drawing/pen/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)


