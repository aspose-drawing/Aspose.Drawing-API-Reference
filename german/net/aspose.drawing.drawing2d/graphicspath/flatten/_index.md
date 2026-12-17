---
title: "GraphicsPath.Flatten"
second_title: "Aspose.Drawing für .NET API-Referenz"
description: "GraphicsPath-Methode. Konvertiert jede Kurve in diesem Pfad in eine Sequenz verbundener Liniensegmente"
type: docs
weight: 250
url: /de/net/aspose.drawing.drawing2d/graphicspath/flatten/
---
## Flatten() {#flatten}

Konvertiert jede Kurve in diesem Pfad in eine Sequenz verbundener Liniensegmente.

```csharp
public void Flatten()
```

### Siehe auch

* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Flatten(Matrix) {#flatten_1}

Wendet die angegebene Transformation an und konvertiert dann jede Kurve in diesem GraphicsPath.

```csharp
public void Flatten(Matrix matrix)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| matrix | Matrix | Eine Matrix, mit der dieser GraphicsPath vor dem Glätten transformiert wird. |

### Siehe auch

* class [Matrix](../../matrix/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Flatten(Matrix, float) {#flatten_2}

Konvertiert jede Kurve in diesem GraphicsPath in eine Sequenz verbundener Liniensegmente.

```csharp
public void Flatten(Matrix matrix, float flatness)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| matrix | Matrix | Eine Matrix, mit der dieser GraphicsPath vor dem Glätten transformiert wird. |
| Flachheit | Single | Gibt den maximal zulässigen Fehler zwischen der Kurve und ihrer abgeflachten Annäherung an. Der Standardwert ist 0,25. Das Reduzieren des Glättungswerts erhöht die Anzahl der Liniensegmente in der Annäherung. |

### Siehe auch

* class [Matrix](../../matrix/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)


