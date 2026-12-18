---
title: "Enum InterpolationMode"
second_title: "Aspose.Drawing voor .NET API-referentie"
description: "Aspose.Drawing.Drawing2D.InterpolationMode enum. De InterpolationMode‑enumeratie specificeert het algoritme dat wordt gebruikt wanneer afbeeldingen worden geschaald of geroteerd"
type: docs
weight: 280
url: /nl/net/aspose.drawing.drawing2d/interpolationmode/
---
## InterpolationMode enumeration

De InterpolationMode-enumeratie specificeert het algoritme dat wordt gebruikt wanneer afbeeldingen worden geschaald of geroteerd.

```csharp
public enum InterpolationMode
```

### Waarden

| Naam | Waarde | Beschrijving |
| --- | --- | --- |
| Invalid | `-1` | Gelijk aan het Invalid-element van de QualityMode enumeratie. |
| Default | `0` | Specificeert de standaardmodus. |
| Low | `1` | Specificeert interpolatie van lage kwaliteit. |
| High | `2` | Specificeert interpolatie van hoge kwaliteit. |
| Bilinear | `3` | Specificeert bilineaire interpolatie. Er wordt geen prefiltering uitgevoerd. Deze modus is niet geschikt om een afbeelding te verkleinen tot minder dan 50 procent van de oorspronkelijke grootte. |
| Bicubic | `4` | Specificeert bicubische interpolatie. Er wordt geen prefiltering uitgevoerd. Deze modus is niet geschikt om een afbeelding te verkleinen tot minder dan 25 procent van de oorspronkelijke grootte. |
| NearestNeighbor | `5` | Specificeert nearest-neighbor interpolatie. |
| HighQualityBilinear | `6` | Specificeert hoge kwaliteit, bilineaire interpolatie. Prefiltering wordt uitgevoerd om een verkleining van hoge kwaliteit te garanderen. |
| HighQualityBicubic | `7` | Specificeert hoge kwaliteit, bicubische interpolatie. Prefiltering wordt uitgevoerd om een verkleining van hoge kwaliteit te garanderen. Deze modus levert de hoogste kwaliteit getransformeerde afbeeldingen. |

### Zie ook

* namespace [Aspose.Drawing.Drawing2D](../../aspose.drawing.drawing2d/)
* assembly [Aspose.Drawing.Common](../../)


