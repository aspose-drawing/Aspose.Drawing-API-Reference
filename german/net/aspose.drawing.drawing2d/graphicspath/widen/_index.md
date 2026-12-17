---
title: "GraphicsPath.Widen"
second_title: "Aspose.Drawing für .NET API-Referenz"
description: "GraphicsPath-Methode. Fügt dem Pfad eine zusätzliche Kontur hinzu."
type: docs
weight: 360
url: /de/net/aspose.drawing.drawing2d/graphicspath/widen/
---
## Widen(Pen) {#widen}

Fügt dem Pfad eine zusätzliche Kontur hinzu.

```csharp
public void Widen(Pen pen)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Stift | Stift | Ein Pen, der die Breite zwischen der ursprünglichen Kontur des Pfads und der neuen Kontur, die diese Methode erstellt, angibt. |

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| NotImplementedException | Methode nicht implementiert. |

### Siehe auch

* class [Pen](../../../aspose.drawing/pen/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Widen(Pen, Matrix) {#widen_1}

Fügt dem GraphicsPath eine zusätzliche Kontur hinzu.

```csharp
public void Widen(Pen pen, Matrix matrix)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Stift | Stift | Ein Pen, der die Breite zwischen der ursprünglichen Kontur des Pfads und der neuen Kontur, die diese Methode erstellt, angibt. |
| matrix | Matrix | Eine Matrix, die eine Transformation angibt, die vor dem Verbreitern auf den Pfad angewendet wird. |

### Siehe auch

* class [Pen](../../../aspose.drawing/pen/)
* class [Matrix](../../matrix/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Widen(Pen, Matrix, float) {#widen_2}

Ersetzt dieses GraphicsPath durch Kurven, die den Bereich umschließen, der gefüllt wird, wenn dieser Pfad mit dem angegebenen Stift gezeichnet wird.

```csharp
public void Widen(Pen pen, Matrix matrix, float flatness)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Stift | Stift | Ein Pen, der die Breite zwischen der ursprünglichen Kontur des Pfads und der neuen Kontur, die diese Methode erstellt, angibt. |
| matrix | Matrix | Eine Matrix, die eine Transformation angibt, die vor dem Verbreitern auf den Pfad angewendet wird. |
| Flachheit | Single | Ein Wert, der die Flachheit für Kurven angibt. |

## Hinweise

Die MS System.Drawing-Implementierung ruft Flatten() innerhalb von Widen() auf oder verwendet denselben Algorithmus. Die Aspose.Drawing-Implementierung verwendet den Skia-Algorithmus, ohne die Kurven in Liniensegmente umzuwandeln. Sie ignoriert den `flatness`-Parameter.

### Siehe auch

* class [Pen](../../../aspose.drawing/pen/)
* class [Matrix](../../matrix/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)


