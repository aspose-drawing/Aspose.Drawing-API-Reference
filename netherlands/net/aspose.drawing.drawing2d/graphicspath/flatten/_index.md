---
title: "GraphicsPath.Flatten"
second_title: "Aspose.Drawing voor .NET API-referentie"
description: "GraphicsPath-methode. Converteert elke curve in dit pad naar een reeks verbonden lijnsegmenten"
type: docs
weight: 250
url: /nl/net/aspose.drawing.drawing2d/graphicspath/flatten/
---
## Flatten() {#flatten}

Converteert elke kromme in dit pad naar een reeks verbonden lijnsegmenten.

```csharp
public void Flatten()
```

### Zie ook

* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Flatten(Matrix) {#flatten_1}

Past de opgegeven transformatie toe en converteert vervolgens elke kromme in deze `GraphicsPath`.

```csharp
public void Flatten(Matrix matrix)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| matrix | Matrix | Een Matrix waarmee deze GraphicsPath wordt getransformeerd vóór het afvlakken. |

### Zie ook

* class [Matrix](../../matrix/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Flatten(Matrix, float) {#flatten_2}

Converteert elke kromme in deze `GraphicsPath` naar een reeks verbonden lijnsegmenten.

```csharp
public void Flatten(Matrix matrix, float flatness)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| matrix | Matrix | Een Matrix waarmee deze GraphicsPath wordt getransformeerd vóór het afvlakken. |
| flatness | Single | Specificeert de maximaal toegestane fout tussen de curve en de afgevlakte benadering. Een waarde van 0,25 is de standaard. Het verlagen van de vlakheidswaarde zal het aantal lijnsegmenten in de benadering verhogen. |

### Zie ook

* class [Matrix](../../matrix/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)


