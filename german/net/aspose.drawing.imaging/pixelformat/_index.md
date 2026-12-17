---
title: "Enum PixelFormat"
second_title: "Aspose.Drawing für .NET API-Referenz"
description: "Aspose.Drawing.Imaging.PixelFormat Enum. Gibt das Format der Farbdaten für jedes Pixel im Bild an."
type: docs
weight: 810
url: /de/net/aspose.drawing.imaging/pixelformat/
---
## PixelFormat enumeration

Gibt das Format der Farbdaten für jedes Pixel im Bild an.

```csharp
public enum PixelFormat
```

### Werte

| Name | Wert | Beschreibung |
| --- | --- | --- |
| Indexed | `65536` | Die Pixel-Daten enthalten farbindizierte Werte, was bedeutet, dass die Werte ein Index zu Farben in der Systemfarbtabelle sind, im Gegensatz zu einzelnen Farbwerten. |
| Gdi | `131072` | Die Pixel-Daten enthalten GDI-Farben. |
| Alpha | `262144` | Die Pixel-Daten enthalten Alpha-Werte, die nicht vorgemultipliziert sind. |
| PAlpha | `524288` | Das Pixel-Format enthält vorgemultiplizierte Alpha-Werte. |
| Extended | `1048576` | Reservierter Wert. |
| Canonical | `2097152` | Das Standard-Pixel-Format von 32 Bit pro Pixel. Das Format gibt eine Farbtiefe von 24 Bit und einen Alpha-Kanal von 8 Bit an. |
| Undefined | `0` | Das Pixel-Format ist undefiniert. |
| DontCare | `0` | Kein Pixel-Format ist angegeben. |
| Format1bppIndexed | `196865` | Gibt an, dass das Pixel-Format 1 Bit pro Pixel beträgt und indizierte Farben verwendet. Die Farbpalette enthält daher zwei Farben. |
| Format4bppIndexed | `197634` | Gibt an, dass das Format 4 Bit pro Pixel beträgt, indiziert. |
| Format8bppIndexed | `198659` | Gibt an, dass das Format 8 Bit pro Pixel beträgt, indiziert. Die Farbpalette enthält daher 256 Farben. |
| Format16bppGrayScale | `1052676` | Das Pixel-Format beträgt 16 Bit pro Pixel. Die Farbinformation gibt 65.536 Graustufen an. |
| Format16bppRgb555 | `135173` | Gibt an, dass das Format 16 Bit pro Pixel beträgt; jeweils 5 Bit werden für die roten, grünen und blauen Komponenten verwendet. Das verbleibende Bit wird nicht genutzt. |
| Format16bppRgb565 | `135174` | Gibt an, dass das Format 16 Bit pro Pixel beträgt; 5 Bit werden für die rote Komponente, 6 Bit für die grüne Komponente und 5 Bit für die blaue Komponente verwendet. |
| Format16bppArgb1555 | `397319` | Das Pixel-Format beträgt 16 Bit pro Pixel. Die Farbinformation gibt 32.768 Farbabstufungen an, wobei 5 Bit rot, 5 Bit grün, 5 Bit blau und 1 Bit Alpha sind. |
| Format24bppRgb | `137224` | Gibt an, dass das Format 24 Bit pro Pixel beträgt; jeweils 8 Bit werden für die roten, grünen und blauen Komponenten verwendet. |
| Format32bppRgb | `139273` | Gibt an, dass das Format 32 Bit pro Pixel beträgt; jeweils 8 Bit werden für die roten, grünen und blauen Komponenten verwendet. Die verbleibenden 8 Bit werden nicht genutzt. |
| Format32bppArgb | `2498570` | Gibt an, dass das Format 32 Bit pro Pixel beträgt; jeweils 8 Bit werden für die Alpha-, Rot-, Grün- und Blau-Komponenten verwendet. |
| Format32bppPArgb | `925707` | Gibt an, dass das Format 32 Bit pro Pixel beträgt; jeweils 8 Bit werden für die Alpha-, Rot-, Grün- und Blau-Komponenten verwendet. Die roten, grünen und blauen Komponenten sind gemäß der Alpha-Komponente vorgemultipliziert. |
| Format48bppRgb | `1060876` | Gibt an, dass das Format 48 Bit pro Pixel beträgt; jeweils 16 Bit werden für die roten, grünen und blauen Komponenten verwendet. |
| Format64bppArgb | `3424269` | Gibt an, dass das Format 64 Bit pro Pixel beträgt; jeweils 16 Bit werden für die Alpha-, Rot-, Grün- und Blau-Komponenten verwendet. |
| Format64bppPArgb | `1851406` | Gibt an, dass das Format 64 Bit pro Pixel beträgt; jeweils 16 Bit werden für die Alpha-, Rot-, Grün- und Blau-Komponenten verwendet. Die roten, grünen und blauen Komponenten sind gemäß der Alpha-Komponente vorgemultipliziert. |
| Max | `15` | Der maximale Wert für diese Aufzählung. |

### Siehe auch

* namespace [Aspose.Drawing.Imaging](../../aspose.drawing.imaging/)
* assembly [Aspose.Drawing.Common](../../)


