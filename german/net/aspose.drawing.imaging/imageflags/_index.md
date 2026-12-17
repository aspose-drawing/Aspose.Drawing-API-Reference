---
title: "Enum ImageFlags"
second_title: "Aspose.Drawing für .NET API-Referenz"
description: "Aspose.Drawing.Imaging.ImageFlags enum. Gibt die Attribute der in einem Image-Objekt enthaltenen Pixel-Daten an. Die Flags-Eigenschaft gibt ein Mitglied dieser Aufzählung zurück. Diese Aufzählung hat ein FlagsAttribute-Attribut, das eine bitweise Kombination ihrer Mitgliedswerte ermöglicht."
type: docs
weight: 730
url: /de/net/aspose.drawing.imaging/imageflags/
---
## ImageFlags enumeration

Gibt die Attribute der in einem [`Image`](../../aspose.drawing/image/) Objekt enthaltenen Pixel-Daten an. Die Flags-Eigenschaft gibt ein Mitglied dieser Aufzählung zurück. Diese Aufzählung hat ein FlagsAttribute-Attribut, das eine bitweise Kombination ihrer Mitgliedswerte ermöglicht.

```csharp
[Flags]
public enum ImageFlags
```

### Werte

| Name | Wert | Beschreibung |
| --- | --- | --- |
| None | `0` | Es gibt keine Formatinformationen |
| Scalable | `1` | Die Pixeldaten sind skalierbar. |
| HasAlpha | `2` | Die Pixeldaten enthalten Alphainformationen. |
| HasTranslucent | `4` | Gibt an, dass die Pixeldaten Alphawerte besitzen, die nicht 0 (transparent) und 255 (undurchsichtig) sind |
| PartiallyScalable | `8` | Die Pixeldaten sind teilweise skalierbar, aber es gibt einige Einschränkungen. |
| ColorSpaceRgb | `10` | Die Pixeldaten verwenden einen RGB-Farbraum. |
| ColorSpaceCmyk | `20` | Die Pixeldaten verwenden einen CMYK-Farbraum. |
| ColorSpaceGray | `40` | Die Pixeldaten sind in Graustufen. |
| ColorSpaceYcbcr | `80` | Gibt an, dass das Bild mit einem YCBCR-Farbraum gespeichert wird. |
| ColorSpaceYcck | `100` | Gibt an, dass das Bild mit einem YCCK-Farbraum gespeichert wird. |
| HasRealDpi | `1000` | Gibt an, dass DPI-Informationen im Bild gespeichert sind. |
| HasRealPixelSize | `2000` | Gibt an, dass die Pixelgröße im Bild gespeichert ist. |
| ReadOnly | `10000` | Die Pixeldaten sind schreibgeschützt. |
| Caching | `20000` | Die Pixeldaten können für schnelleren Zugriff zwischengespeichert werden. |

### Siehe auch

* namespace [Aspose.Drawing.Imaging](../../aspose.drawing.imaging/)
* assembly [Aspose.Drawing.Common](../../)


