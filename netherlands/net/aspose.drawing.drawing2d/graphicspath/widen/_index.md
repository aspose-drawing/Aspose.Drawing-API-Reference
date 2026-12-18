---
title: "GraphicsPath.Widen"
second_title: "Aspose.Drawing voor .NET API-referentie"
description: "GraphicsPath-methode. Voegt een extra omtrek toe aan het pad."
type: docs
weight: 360
url: /nl/net/aspose.drawing.drawing2d/graphicspath/widen/
---
## Widen(Pen) {#widen}

Voegt een extra omtrek toe aan het pad.

```csharp
public void Widen(Pen pen)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| pen | Pen | Een Pen die de breedte specificeert tussen de oorspronkelijke omtrek van het pad en de nieuwe omtrek die deze methode creëert. |

### Uitzonderingen

| exceptie | conditie |
| --- | --- |
| NotImplementedException | Methode niet geïmplementeerd. |

### Zie ook

* class [Pen](../../../aspose.drawing/pen/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Widen(Pen, Matrix) {#widen_1}

Voegt een extra omtrek toe aan het `GraphicsPath`.

```csharp
public void Widen(Pen pen, Matrix matrix)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| pen | Pen | Een Pen die de breedte specificeert tussen de oorspronkelijke omtrek van het pad en de nieuwe omtrek die deze methode creëert. |
| matrix | Matrix | Een Matrix die een transformatie specificeert die op het pad moet worden toegepast vóór het verbreden. |

### Zie ook

* class [Pen](../../../aspose.drawing/pen/)
* class [Matrix](../../matrix/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Widen(Pen, Matrix, float) {#widen_2}

Vervangt dit `GraphicsPath` door krommen die het gebied omsluiten dat wordt gevuld wanneer dit pad wordt getekend met de opgegeven pen.

```csharp
public void Widen(Pen pen, Matrix matrix, float flatness)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| pen | Pen | Een Pen die de breedte specificeert tussen de oorspronkelijke omtrek van het pad en de nieuwe omtrek die deze methode creëert. |
| matrix | Matrix | Een Matrix die een transformatie specificeert die op het pad moet worden toegepast vóór het verbreden. |
| flatness | Single | Een waarde die de vlakheid voor krommen specificeert. |

## Opmerkingen

De MS System.Drawing-implementatie roept Flatten() aan binnen Widen() of gebruikt hetzelfde algoritme. De Aspose.Drawing-implementatie gebruikt het Skia-algoritme zonder de krommen te vervangen door lijnsegmenten. Het negeert de `flatness`-parameter.

### Zie ook

* class [Pen](../../../aspose.drawing/pen/)
* class [Matrix](../../matrix/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)


