---
title: "Enum ImageFlags"
second_title: "Aspose.Drawing för .NET API-referens"
description: "System.Drawing.Imaging.ImageFlags enum. Anger attributen för pixeldata som finns i ett Image-objekt. Egenskapen Flags returnerar en medlem av denna uppräkning. Denna uppräkning har ett FlagsAttribute-attribut som möjliggör en bitvis kombination av dess medlemsvärden"
type: docs
weight: 750
url: /sv/net/system.drawing.imaging/imageflags/
---
## ImageFlags enumeration

Anger attributen för pixeldata som finns i ett [`Image`](../../system.drawing/image/)‑objekt. Egenskapen Flags returnerar en medlem av denna uppräkning. Denna uppräkning har ett FlagsAttribute‑attribut som möjliggör en bitvis kombination av dess medlemsvärden.

```csharp
[Flags]
public enum ImageFlags
```

### Värden

| Namn | Värde | Beskrivning |
| --- | --- | --- |
| None | `0` | Det finns ingen formatinformation |
| Scalable | `1` | Pixeldata är skalbar. |
| HasAlpha | `2` | Pixeldata innehåller alfainformation. |
| HasTranslucent | `4` | Anger att pixeldata har alfavärden som inte är 0 (transparent) och 255 (opak) |
| PartiallyScalable | `8` | Pixeldata är delvis skalbar, men det finns vissa begränsningar. |
| ColorSpaceRgb | `10` | Pixeldata använder ett RGB-färgrymd. |
| ColorSpaceCmyk | `20` | Pixeldata använder ett CMYK-färgrymd. |
| ColorSpaceGray | `40` | Pixeldata är gråskala. |
| ColorSpaceYcbcr | `80` | Anger att bilden lagras med ett YCBCR-färgrymd. |
| ColorSpaceYcck | `100` | Anger att bilden lagras med ett YCCK-färgrymd. |
| HasRealDpi | `1000` | Anger att information om punkter per tum lagras i bilden. |
| HasRealPixelSize | `2000` | Anger att pixelstorleken lagras i bilden. |
| ReadOnly | `10000` | Pixeldata är skrivskyddad. |
| Caching | `20000` | Pixeldata kan cachas för snabbare åtkomst. |

### Se även

* namespace [System.Drawing.Imaging](../../system.drawing.imaging/)
* assembly [Aspose.Drawing](../../)


