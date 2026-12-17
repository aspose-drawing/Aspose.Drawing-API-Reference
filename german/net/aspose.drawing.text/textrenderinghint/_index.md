---
title: "Enum TextRenderingHint"
second_title: "Aspose.Drawing für .NET API-Referenz"
description: "Aspose.Drawing.Text.TextRenderingHint Enum. Gibt die Qualität der Textdarstellung an."
type: docs
weight: 1200
url: /de/net/aspose.drawing.text/textrenderinghint/
---
## TextRenderingHint enumeration

Gibt die Qualität der Textdarstellung an.

```csharp
public enum TextRenderingHint
```

### Werte

| Name | Wert | Beschreibung |
| --- | --- | --- |
| SystemDefault | `0` | Jedes Zeichen wird mit seiner Glyph-Bitmap gezeichnet, wobei der systemweite Standard-Rendering-Hinweis verwendet wird. Der Text wird mit den vom Benutzer für das System ausgewählten Font‑Smoothing‑Einstellungen gezeichnet. |
| SingleBitPerPixelGridFit | `1` | Jedes Zeichen wird mit seiner Glyph‑Bitmap gezeichnet. Hinting wird verwendet, um das Aussehen von Zeichen auf Strichen und Krümmungen zu verbessern. |
| SingleBitPerPixel | `2` | Jedes Zeichen wird mit seiner Glyph‑Bitmap gezeichnet. Hinting wird nicht verwendet. |
| AntiAliasGridFit | `3` | Jedes Zeichen wird mit seiner antialiasierten Glyph‑Bitmap und Hinting gezeichnet. Viel bessere Qualität dank Antialiasing, jedoch zu höheren Leistungskosten. |
| AntiAlias | `4` | Jedes Zeichen wird mit seiner antialiasierten Glyph‑Bitmap ohne Hinting gezeichnet. Bessere Qualität dank Antialiasing. Unterschiede in der Strichbreite können bemerkbar sein, da Hinting deaktiviert ist. |
| ClearTypeGridFit | `5` | Jedes Zeichen wird mit seiner Glyph‑ClearType‑Bitmap und Hinting gezeichnet. Die höchste Qualitätseinstellung. Wird verwendet, um die ClearType‑Schriftfunktionen zu nutzen. |

### Siehe auch

* namespace [Aspose.Drawing.Text](../../aspose.drawing.text/)
* assembly [Aspose.Drawing.Common](../../)


