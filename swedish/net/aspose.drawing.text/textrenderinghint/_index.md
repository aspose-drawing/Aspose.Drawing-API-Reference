---
title: "Enum TextRenderingHint"
second_title: "Aspose.Drawing för .NET API-referens"
description: "Aspose.Drawing.Text.TextRenderingHint enum. Anger kvaliteten på textåtergivning"
type: docs
weight: 1200
url: /sv/net/aspose.drawing.text/textrenderinghint/
---
## TextRenderingHint enumeration

Anger kvaliteten på textrendering.

```csharp
public enum TextRenderingHint
```

### Värden

| Namn | Värde | Beskrivning |
| --- | --- | --- |
| SystemDefault | `0` | Varje tecken ritas med sin glyph bitmap, med systemets standardrenderingstips. Texten kommer att ritas med de font‑smoothing‑inställningar som användaren har valt för systemet. |
| SingleBitPerPixelGridFit | `1` | Varje tecken ritas med sin glyph bitmap. Hinting används för att förbättra teckenutseendet på stavar och kurvor. |
| SingleBitPerPixel | `2` | Varje tecken ritas med sin glyph bitmap. Hinting används inte. |
| AntiAliasGridFit | `3` | Varje tecken ritas med sin antialiasade glyph bitmap med hinting. Mycket bättre kvalitet på grund av antialiasing, men med högre prestandakostnad. |
| AntiAlias | `4` | Varje tecken ritas med sin antialiasade glyph bitmap utan hinting. Bättre kvalitet på grund av antialiasing. Skillnader i stavbredd kan märkas eftersom hinting är avstängt. |
| ClearTypeGridFit | `5` | Varje tecken ritas med sin glyph ClearType bitmap med hinting. Den högsta kvalitetsinställningen. Används för att utnyttja ClearType-fontegenskaper. |

### Se även

* namespace [Aspose.Drawing.Text](../../aspose.drawing.text/)
* assembly [Aspose.Drawing.Common](../../)


