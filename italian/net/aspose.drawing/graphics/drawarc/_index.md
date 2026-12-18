---
title: "Graphics.DrawArc"
second_title: "Riferimento API di Aspose.Drawing per .NET"
description: "Metodo Graphics. Disegna un arco che rappresenta una porzione di un'ellisse specificata da una struttura RectangleF"
type: docs
weight: 260
url: /it/net/aspose.drawing/graphics/drawarc/
---
## DrawArc(Pen, RectangleF, float, float) {#drawarc}

Disegna un arco che rappresenta una porzione di un'ellisse specificata da una struttura RectangleF.

```csharp
public void DrawArc(Pen pen, RectangleF rect, float startAngle, float sweepAngle)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| pen | Pen | Pen che determina il colore, la larghezza e lo stile dell'arco. |
| rect | RectangleF | Struttura RectangleF che definisce i confini dell'ellisse. |
| startAngle | Single | Angolo in gradi misurato in senso orario dall'asse x al punto di partenza dell'arco. |
| sweepAngle | Single | Angolo in gradi misurato in senso orario dal parametro startAngle al punto finale dell'arco. |

### Vedi anche

* class [Pen](../../pen/)
* struct [RectangleF](../../rectanglef/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## DrawArc(Pen, float, float, float, float, float, float) {#drawarc_1}

Disegna un arco che rappresenta una porzione di un'ellisse specificata da una coppia di coordinate, una larghezza e un'altezza.

```csharp
public void DrawArc(Pen pen, float x, float y, float width, float height, float startAngle, 
    float sweepAngle)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| pen | Pen | Pen che determina il colore, la larghezza e lo stile dell'arco. |
| x | Single | La coordinata x dell'angolo superiore sinistro del rettangolo che definisce l'ellisse. |
| y | Single | La coordinata y dell'angolo superiore sinistro del rettangolo che definisce l'ellisse. |
| larghezza | Single | Larghezza del rettangolo che definisce l'ellisse. |
| altezza | Single | Altezza del rettangolo che definisce l'ellisse. |
| startAngle | Single | Angolo in gradi misurato in senso orario dall'asse x al punto di partenza dell'arco. |
| sweepAngle | Single | Angolo in gradi misurato in senso orario dal parametro startAngle al punto finale dell'arco. |

### Vedi anche

* class [Pen](../../pen/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)


