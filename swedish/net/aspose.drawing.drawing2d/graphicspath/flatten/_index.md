---
title: "GraphicsPath.Flatten"
second_title: "Aspose.Drawing för .NET API-referens"
description: "GraphicsPath-metod. Konverterar varje kurva i denna sökväg till en sekvens av sammanhängande linjesegment"
type: docs
weight: 250
url: /sv/net/aspose.drawing.drawing2d/graphicspath/flatten/
---
## Flatten() {#flatten}

Konverterar varje kurva i denna bana till en sekvens av sammanhängande linjesegment.

```csharp
public void Flatten()
```

### Se även

* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Flatten(Matrix) {#flatten_1}

Tillämpar den angivna transformen och konverterar sedan varje kurva i detta `GraphicsPath`.

```csharp
public void Flatten(Matrix matrix)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| matris | Matrix | En Matrix som ska användas för att transformera detta GraphicsPath innan plattning. |

### Se även

* class [Matrix](../../matrix/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Flatten(Matrix, float) {#flatten_2}

Konverterar varje kurva i detta `GraphicsPath` till en sekvens av sammanhängande linjesegment.

```csharp
public void Flatten(Matrix matrix, float flatness)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| matris | Matrix | En Matrix som ska användas för att transformera detta GraphicsPath innan plattning. |
| flatness | Single | Specificerar det maximalt tillåtna felet mellan kurvan och dess plattade approximation. Ett värde på 0,25 är standard. Att minska flatness-värdet kommer att öka antalet linjesegment i approximationen. |

### Se även

* class [Matrix](../../matrix/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)


