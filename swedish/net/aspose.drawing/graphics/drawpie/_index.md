---
title: "Graphics.DrawPie"
second_title: "Aspose.Drawing för .NET API-referens"
description: "Graphics‑metod. Ritar en pajform definierad av en ellips specificerad av en RectangleF‑struktur och två radiala linjer"
type: docs
weight: 400
url: /sv/net/aspose.drawing/graphics/drawpie/
---
## DrawPie(Pen, RectangleF, float, float) {#drawpie}

Ritar en pajform definierad av en ellips som anges av en RectangleF-struktur och två radiala linjer.

```csharp
public void DrawPie(Pen pen, RectangleF rect, float startAngle, float sweepAngle)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| penna | Penna | Pen som bestämmer färg, bredd och stil för pajformen. |
| rect | RectangleF | RectangleF‑struktur som representerar den omgivande rektangeln som definierar ellipsen varifrån pajformen härrör. |
| startAngle | Single | Vinkel mätt i grader medurs från x‑axeln till den första sidan av pajformen. |
| sweepAngle | Single | Vinkel mätt i grader medurs från startAngle-parametern till den andra sidan av pajformen. |

### Se även

* class [Pen](../../pen/)
* struct [RectangleF](../../rectanglef/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## DrawPie(Pen, float, float, float, float, float, float) {#drawpie_1}

Ritar en pajform definierad av en ellips som anges av ett koordinatpar, en bredd, en höjd och två radiala linjer.

```csharp
public void DrawPie(Pen pen, float x, float y, float width, float height, float startAngle, 
    float sweepAngle)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| penna | Penna | Pen som bestämmer färg, bredd och stil för pajformen. |
| x | Single | x-koordinaten för det övre vänstra hörnet av den avgränsande rektangeln som definierar ellipsen som pajformen härrör från. |
| y | Single | y-koordinaten för det övre vänstra hörnet av den avgränsande rektangeln som definierar ellipsen som pajformen härrör från. |
| bredd | Single | Bredden på den avgränsande rektangeln som definierar ellipsen som pajformen härrör från. |
| höjd | Single | Höjden på den avgränsande rektangeln som definierar ellipsen som pajformen härrör från. |
| startAngle | Single | Vinkel mätt i grader medurs från x‑axeln till den första sidan av pajformen. |
| sweepAngle | Single | Vinkel mätt i grader medurs från startAngle-parametern till den andra sidan av pajformen. |

### Se även

* class [Pen](../../pen/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)


