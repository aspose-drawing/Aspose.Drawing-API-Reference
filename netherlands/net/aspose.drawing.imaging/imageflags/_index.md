---
title: "Enum ImageFlags"
second_title: "Aspose.Drawing voor .NET API-referentie"
description: "Aspose.Drawing.Imaging.ImageFlags enum. Specificeert de attributen van de pixelgegevens die in een Image‑object zijn opgenomen. De Flags‑eigenschap geeft een lid van deze enumeratie terug. Deze enumeratie heeft een FlagsAttribute‑attribuut dat een bitwise‑combinatie van de ledenwaarden mogelijk maakt"
type: docs
weight: 730
url: /nl/net/aspose.drawing.imaging/imageflags/
---
## ImageFlags enumeration

Specificeert de attributen van de pixelgegevens die in een [`Image`](../../aspose.drawing/image/)‑object zijn opgenomen. De Flags‑eigenschap geeft een lid van deze enumeratie terug. Deze enumeratie heeft een FlagsAttribute‑attribuut dat een bitwise‑combinatie van de ledenwaarden mogelijk maakt.

```csharp
[Flags]
public enum ImageFlags
```

### Waarden

| Naam | Waarde | Beschrijving |
| --- | --- | --- |
| None | `0` | Er is geen formaatinformatie |
| Scalable | `1` | De pixelgegevens zijn schaalbaar. |
| HasAlpha | `2` | De pixelgegevens bevatten alfinformatie. |
| HasTranslucent | `4` | Specificeert dat de pixelgegevens alfabwaarden hebben die anders zijn dan 0 (transparant) en 255 (ondoorzichtig) |
| PartiallyScalable | `8` | De pixelgegevens zijn gedeeltelijk schaalbaar, maar er zijn enkele beperkingen. |
| ColorSpaceRgb | `10` | De pixelgegevens gebruiken een RGB-kleurruimte. |
| ColorSpaceCmyk | `20` | De pixelgegevens gebruiken een CMYK-kleurruimte. |
| ColorSpaceGray | `40` | De pixelgegevens zijn grijswaarden. |
| ColorSpaceYcbcr | `80` | Specificeert dat de afbeelding wordt opgeslagen met een YCBCR-kleurruimte. |
| ColorSpaceYcck | `100` | Specificeert dat de afbeelding wordt opgeslagen met een YCCK-kleurruimte. |
| HasRealDpi | `1000` | Specificeert dat DPI-informatie (dots per inch) in de afbeelding is opgeslagen. |
| HasRealPixelSize | `2000` | Specificeert dat de pixelgrootte in de afbeelding is opgeslagen. |
| ReadOnly | `10000` | De pixelgegevens zijn alleen-lezen. |
| Caching | `20000` | De pixelgegevens kunnen worden gecached voor snellere toegang. |

### Zie ook

* namespace [Aspose.Drawing.Imaging](../../aspose.drawing.imaging/)
* assembly [Aspose.Drawing.Common](../../)


