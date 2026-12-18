---
title: "Enum PixelFormat"
second_title: "Aspose.Drawing voor .NET API-referentie"
description: "Aspose.Drawing.Imaging.PixelFormat enum. Specificeert het formaat van de kleurgegevens voor elke pixel in de afbeelding"
type: docs
weight: 810
url: /nl/net/aspose.drawing.imaging/pixelformat/
---
## PixelFormat enumeration

Specificeert het formaat van de kleurgegevens voor elke pixel in de afbeelding.

```csharp
public enum PixelFormat
```

### Waarden

| Naam | Waarde | Beschrijving |
| --- | --- | --- |
| Indexed | `65536` | De pixelgegevens bevatten kleur-geïndexeerde waarden, wat betekent dat de waarden een index naar kleuren in de systeemtabel zijn, in plaats van individuele kleurwaarden. |
| Gdi | `131072` | De pixelgegevens bevatten GDI-kleuren. |
| Alpha | `262144` | De pixelgegevens bevatten alpha-waarden die niet voorvermenigvuldigd zijn. |
| PAlpha | `524288` | Het pixelformaat bevat voorvermenigvuldigde alpha-waarden. |
| Extended | `1048576` | Gereseveerde waarde. |
| Canonical | `2097152` | Het standaard pixelformaat van 32 bits per pixel. Het formaat specificeert een kleurdiepte van 24 bits en een alpha-kanaal van 8 bits. |
| Undefined | `0` | Het pixelformaat is ongedefinieerd. |
| DontCare | `0` | Er is geen pixelformaat gespecificeerd. |
| Format1bppIndexed | `196865` | Specificeert dat het pixelformaat 1 bit per pixel is en dat het geïndexeerde kleuren gebruikt. De kleurentabel bevat daarom twee kleuren. |
| Format4bppIndexed | `197634` | Specificeert dat het formaat 4 bits per pixel is, geïndexeerd. |
| Format8bppIndexed | `198659` | Specificeert dat het formaat 8 bits per pixel is, geïndexeerd. De kleurentabel bevat daarom 256 kleuren. |
| Format16bppGrayScale | `1052676` | Het pixelformaat is 16 bits per pixel. De kleurinformatie specificeert 65.536 grijstinten. |
| Format16bppRgb555 | `135173` | Specificeert dat het formaat 16 bits per pixel is; 5 bits elk worden gebruikt voor de rode, groene en blauwe componenten. De resterende bit wordt niet gebruikt. |
| Format16bppRgb565 | `135174` | Specificeert dat het formaat 16 bits per pixel is; 5 bits worden gebruikt voor de rode component, 6 bits voor de groene component en 5 bits voor de blauwe component. |
| Format16bppArgb1555 | `397319` | Het pixelformaat is 16 bits per pixel. De kleurinformatie specificeert 32.768 kleurtinten, waarvan 5 bits rood, 5 bits groen, 5 bits blauw en 1 bit alpha zijn. |
| Format24bppRgb | `137224` | Specificeert dat het formaat 24 bits per pixel is; 8 bits elk worden gebruikt voor de rode, groene en blauwe componenten. |
| Format32bppRgb | `139273` | Specificeert dat het formaat 32 bits per pixel is; 8 bits elk worden gebruikt voor de rode, groene en blauwe componenten. De resterende 8 bits worden niet gebruikt. |
| Format32bppArgb | `2498570` | Specificeert dat het formaat 32 bits per pixel is; 8 bits elk worden gebruikt voor de alpha-, rode, groene en blauwe componenten. |
| Format32bppPArgb | `925707` | Specificeert dat het formaat 32 bits per pixel is; 8 bits elk worden gebruikt voor de alpha-, rode, groene en blauwe componenten. De rode, groene en blauwe componenten zijn voorvermenigvuldigd volgens de alpha-component. |
| Format48bppRgb | `1060876` | Specificeert dat het formaat 48 bits per pixel is; 16 bits elk worden gebruikt voor de rode, groene en blauwe componenten. |
| Format64bppArgb | `3424269` | Specificeert dat het formaat 64 bits per pixel is; 16 bits elk worden gebruikt voor de alpha-, rode, groene en blauwe componenten. |
| Format64bppPArgb | `1851406` | Specificeert dat het formaat 64 bits per pixel is; 16 bits elk worden gebruikt voor de alpha-, rode, groene en blauwe componenten. De rode, groene en blauwe componenten zijn voorvermenigvuldigd volgens de alpha-component. |
| Max | `15` | De maximale waarde voor deze enumeratie. |

### Zie ook

* namespace [Aspose.Drawing.Imaging](../../aspose.drawing.imaging/)
* assembly [Aspose.Drawing.Common](../../)


