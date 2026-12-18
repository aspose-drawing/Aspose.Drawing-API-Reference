---
title: "Enum InterpolationMode"
second_title: "Aspose.Drawing för .NET API-referens"
description: "System.Drawing.Drawing2D.InterpolationMode enum. InterpolationMode‑enumerationen specificerar den algoritm som används när bilder skalas eller roteras"
type: docs
weight: 310
url: /sv/net/system.drawing.drawing2d/interpolationmode/
---
## InterpolationMode enumeration

Enumeration InterpolationMode specificerar algoritmen som används när bilder skalas eller roteras.

```csharp
public enum InterpolationMode
```

### Värden

| Namn | Värde | Beskrivning |
| --- | --- | --- |
| Invalid | `-1` | Motsvarar Invalid-elementet i uppräkningen QualityMode. |
| Default | `0` | Anger standardläge. |
| Low | `1` | Anger interpolering med låg kvalitet. |
| High | `2` | Anger interpolering med hög kvalitet. |
| Bilinear | `3` | Anger bilinjär interpolation. Ingen förfiltrering utförs. Detta läge är inte lämpligt för att krympa en bild till under 50 procent av dess originalstorlek. |
| Bicubic | `4` | Anger bikubisk interpolation. Ingen förfiltrering utförs. Detta läge är inte lämpligt för att krympa en bild till under 25 procent av dess originalstorlek. |
| NearestNeighbor | `5` | Anger närmaste-granne-interpolation. |
| HighQualityBilinear | `6` | Anger högkvalitativ, bilinjär interpolation. Förfiltrering utförs för att säkerställa högkvalitativ krympning. |
| HighQualityBicubic | `7` | Anger högkvalitativ, bikubisk interpolation. Förfiltrering utförs för att säkerställa högkvalitativ krympning. Detta läge producerar de högsta kvalitetsförändrade bilderna. |

### Se även

* namespace [System.Drawing.Drawing2D](../../system.drawing.drawing2d/)
* assembly [Aspose.Drawing](../../)


