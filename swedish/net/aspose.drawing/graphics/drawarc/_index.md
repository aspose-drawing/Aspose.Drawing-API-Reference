---
title: "Graphics.DrawArc"
second_title: "Aspose.Drawing för .NET API-referens"
description: "Graphics-metoden. Ritar en båge som representerar en del av en ellips specificerad av en RectangleF-struktur"
type: docs
weight: 260
url: /sv/net/aspose.drawing/graphics/drawarc/
---
## DrawArc(Pen, RectangleF, float, float) {#drawarc}

Ritar en båge som representerar en del av en ellips specificerad av en RectangleF-struktur.

```csharp
public void DrawArc(Pen pen, RectangleF rect, float startAngle, float sweepAngle)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| penna | Penna | Penna som bestämmer färgen, bredden och stilen på bågen. |
| rect | RectangleF | RectangleF‑struktur som definierar ellipsens gränser. |
| startAngle | Single | Vinkel i grader mätt medurs från x-axeln till startpunkten för bågen. |
| sweepAngle | Single | Vinkel i grader mätt medurs från startAngle‑parametern till slutpunkten för bågen. |

### Se även

* class [Pen](../../pen/)
* struct [RectangleF](../../rectanglef/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## DrawArc(Pen, float, float, float, float, float, float) {#drawarc_1}

Ritar en båge som representerar en del av en ellips specificerad av ett koordinatpar, en bredd och en höjd.

```csharp
public void DrawArc(Pen pen, float x, float y, float width, float height, float startAngle, 
    float sweepAngle)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| penna | Penna | Penna som bestämmer färgen, bredden och stilen på bågen. |
| x | Single | x‑koordinaten för det övre vänstra hörnet på rektangeln som definierar ellipsen. |
| y | Single | y‑koordinaten för det övre vänstra hörnet på rektangeln som definierar ellipsen. |
| bredd | Single | Bredden på rektangeln som definierar ellipsen. |
| höjd | Single | Höjden på rektangeln som definierar ellipsen. |
| startAngle | Single | Vinkel i grader mätt medurs från x-axeln till startpunkten för bågen. |
| sweepAngle | Single | Vinkel i grader mätt medurs från startAngle‑parametern till slutpunkten för bågen. |

### Se även

* class [Pen](../../pen/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)


