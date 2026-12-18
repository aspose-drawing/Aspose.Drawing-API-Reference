---
title: "Enum TextRenderingHint"
second_title: "Aspose.Drawing voor .NET API-referentie"
description: "Aspose.Drawing.Text.TextRenderingHint enum. Specificeert de kwaliteit van tekstweergave"
type: docs
weight: 1200
url: /nl/net/aspose.drawing.text/textrenderinghint/
---
## TextRenderingHint enumeration

Specificeert de kwaliteit van tekstweergave.

```csharp
public enum TextRenderingHint
```

### Waarden

| Naam | Waarde | Beschrijving |
| --- | --- | --- |
| SystemDefault | `0` | Elk teken wordt getekend met behulp van zijn glyph-bitmap, met de standaard renderingshint van het systeem. De tekst wordt getekend met de font‑smoothinginstellingen die de gebruiker voor het systeem heeft geselecteerd. |
| SingleBitPerPixelGridFit | `1` | Elk teken wordt getekend met behulp van zijn glyph-bitmap. Hinting wordt gebruikt om de weergave van tekens op stelen en krommingen te verbeteren. |
| SingleBitPerPixel | `2` | Elk teken wordt getekend met behulp van zijn glyph-bitmap. Hinting wordt niet gebruikt. |
| AntiAliasGridFit | `3` | Elk teken wordt getekend met behulp van zijn anti‑aliased glyph-bitmap met hinting. Veel betere kwaliteit dankzij anti‑aliasing, maar tegen een hogere prestatiekost. |
| AntiAlias | `4` | Elk teken wordt getekend met behulp van zijn anti‑aliased glyph-bitmap zonder hinting. Betere kwaliteit dankzij anti‑aliasing. Verschillen in stemplijndikte kunnen merkbaar zijn omdat hinting is uitgeschakeld. |
| ClearTypeGridFit | `5` | Elk teken wordt getekend met behulp van zijn glyph ClearType-bitmap met hinting. De hoogste kwaliteitinstelling. Gebruikt om te profiteren van ClearType-lettertype‑functies. |

### Zie ook

* namespace [Aspose.Drawing.Text](../../aspose.drawing.text/)
* assembly [Aspose.Drawing.Common](../../)


