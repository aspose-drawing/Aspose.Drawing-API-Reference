---
title: "TextRenderingHint"
second_title: "Aspose.Drawing für Java API-Referenz"
description: "Gibt die Qualität der Textdarstellung an."
type: docs
weight: 14
url: /de/java/com.aspose.drawing.text/textrenderinghint/
---
**Inheritance:**
java.lang.Object, com.aspose.ms.System.ValueType, com.aspose.ms.System.Enum
```
public final class TextRenderingHint extends System.Enum
```

Gibt die Qualität der Textdarstellung an.
## Felder

| Feld | Beschreibung |
| --- | --- |
| [SystemDefault](#SystemDefault) | Jedes Zeichen wird mit seiner Glyph-Bitmap gezeichnet, mit dem systemstandardmäßigen Rendering-Hinweis. |
| [SingleBitPerPixelGridFit](#SingleBitPerPixelGridFit) | Jedes Zeichen wird mit seiner Glyph-Bitmap gezeichnet. |
| [SingleBitPerPixel](#SingleBitPerPixel) | Jedes Zeichen wird mit seiner Glyph-Bitmap gezeichnet. |
| [AntiAliasGridFit](#AntiAliasGridFit) | Jedes Zeichen wird mit seiner antialiasierten Glyph-Bitmap mit Hinting gezeichnet. |
| [AntiAlias](#AntiAlias) | Jedes Zeichen wird mit seiner antialiasierten Glyph-Bitmap ohne Hinting gezeichnet. |
| [ClearTypeGridFit](#ClearTypeGridFit) | Jedes Zeichen wird mit seiner Glyph-ClearType-Bitmap mit Hinting gezeichnet. |
### SystemDefault {#SystemDefault}
```
public static final int SystemDefault
```


Jedes Zeichen wird mit seiner Glyph-Bitmap gezeichnet, mit dem systemstandardmäßigen Rendering-Hinweis. Der Text wird mit den vom Benutzer für das System ausgewählten Schriftglättungseinstellungen gezeichnet.

### SingleBitPerPixelGridFit {#SingleBitPerPixelGridFit}
```
public static final int SingleBitPerPixelGridFit
```


Jedes Zeichen wird mit seiner Glyph-Bitmap gezeichnet. Hinting wird verwendet, um das Erscheinungsbild von Zeichenstämmen und Krümmungen zu verbessern.

### SingleBitPerPixel {#SingleBitPerPixel}
```
public static final int SingleBitPerPixel
```


Jedes Zeichen wird mit seiner Glyph-Bitmap gezeichnet. Hinting wird nicht verwendet.

### AntiAliasGridFit {#AntiAliasGridFit}
```
public static final int AntiAliasGridFit
```


Jedes Zeichen wird mit seiner antialiasierten Glyph-Bitmap mit Hinting gezeichnet. Viel bessere Qualität dank Antialiasing, jedoch zu höheren Leistungskosten.

### AntiAlias {#AntiAlias}
```
public static final int AntiAlias
```


Jedes Zeichen wird mit seiner antialiasierten Glyph-Bitmap ohne Hinting gezeichnet. Bessere Qualität dank Antialiasing. Unterschiede in der Strichstärke können auffallen, weil Hinting deaktiviert ist.

### ClearTypeGridFit {#ClearTypeGridFit}
```
public static final int ClearTypeGridFit
```


Jedes Zeichen wird mit seiner Glyph-ClearType-Bitmap mit Hinting gezeichnet. Die höchste Qualitätseinstellung. Wird verwendet, um die ClearType-Schriftfunktionen zu nutzen.

