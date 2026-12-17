---
title: "Klasse Font"
second_title: "Aspose.Drawing für .NET API-Referenz"
description: "Aspose.Drawing.Font Klasse. Definiert ein bestimmtes Format für Text, einschließlich Schriftart, Größe und Stil‑Attribute. Diese Klasse kann nicht abgeleitet werden."
type: docs
weight: 470
url: /de/net/aspose.drawing/font/
---
## Font class

Definiert ein bestimmtes Format für Text, einschließlich Schriftart, Größe und Stil‑Attribute. Diese Klasse kann nicht abgeleitet werden.

```csharp
public sealed class Font : IDisposable
```

## Konstruktoren

| Name | Beschreibung |
| --- | --- |
| [Font](font/#constructor)(Font, FontStyle) | Initialisiert eine neue Instanz der `Font`-Klasse, die die angegebene vorhandene Schriftart und die FontStyle‑Aufzählung verwendet.. |
| [Font](font/#constructor_1)(FontFamily, float) | Initialisiert eine neue Instanz der `Font`-Klasse. |
| [Font](font/#constructor_7)(string, float) | Initialisiert eine neue Instanz der `Font`-Klasse mit einer angegebenen Größe. |
| [Font](font/#constructor_2)(FontFamily, float, FontStyle) | Initialisiert eine neue Instanz der `Font`-Klasse mit einer angegebenen Größe und einem Stil.. |
| [Font](font/#constructor_6)(FontFamily, float, GraphicsUnit) | Initialisiert eine neue Instanz der `Font`-Klasse mit einer angegebenen Größe und Einheit. Setzt den Stil auf Regular. |
| [Font](font/#constructor_8)(string, float, FontStyle) | Initialisiert eine neue Instanz der `Font`-Klasse mit einer angegebenen Größe und einem Stil. |
| [Font](font/#constructor_12)(string, float, GraphicsUnit) | Initialisiert eine neue Instanz der `Font`-Klasse mit einer angegebenen Größe und Einheit. Der Stil ist auf Regular gesetzt. |
| [Font](font/#constructor_3)(FontFamily, float, FontStyle, GraphicsUnit) | Initialisiert eine neue Instanz der `Font`-Klasse mit einer angegebenen Größe, Stil und Einheit. |
| [Font](font/#constructor_9)(string, float, FontStyle, GraphicsUnit) | Initialisiert eine neue Instanz der `Font`-Klasse mit einer angegebenen Größe, Stil und Einheit. |
| [Font](font/#constructor_4)(FontFamily, float, FontStyle, GraphicsUnit, byte) | Initialisiert eine neue Instanz der `Font`-Klasse mit einer angegebenen Größe, Stil, Einheit und Zeichensatz.. |
| [Font](font/#constructor_10)(string, float, FontStyle, GraphicsUnit, byte) | Initialisiert eine neue Instanz der `Font`-Klasse mit einer angegebenen Größe, Stil, Einheit und Zeichensatz. |
| [Font](font/#constructor_5)(FontFamily, float, FontStyle, GraphicsUnit, byte, bool) | Initialisiert eine neue Instanz der `Font`-Klasse mit einer angegebenen Größe, Stil, Einheit und Zeichensatz.. |
| [Font](font/#constructor_11)(string, float, FontStyle, GraphicsUnit, byte, bool) | Initialisiert eine neue Instanz der `Font`-Klasse mit der angegebenen Größe, Stil, Einheit und Zeichensatz. |

## Eigenschaften

| Name | Beschreibung |
| --- | --- |
| [Bold](../../aspose.drawing/font/bold/) { get; } | Ermittelt einen Wert, der angibt, ob diese Font fett ist. |
| [FontFamily](../../aspose.drawing/font/fontfamily/) { get; } | Ermittelt die FontFamily, die mit dieser Font verknüpft ist. |
| [GdiCharSet](../../aspose.drawing/font/gdicharset/) { get; } | Ermittelt einen Byte‑Wert, der den GDI‑Zeichensatz angibt, den diese Font verwendet. |
| [GdiVerticalFont](../../aspose.drawing/font/gdiverticalfont/) { get; } | Gibt einen Wert zurück, der angibt, ob diese Schriftart von einer GDI‑vertikalen Schriftart abgeleitet ist. |
| [Height](../../aspose.drawing/font/height/) { get; } | Gibt den Zeilenabstand dieser Schriftart zurück. |
| [IsSystemFont](../../aspose.drawing/font/issystemfont/) { get; } | Gibt einen Wert zurück, der angibt, ob die Schriftart Mitglied von SystemFonts ist. |
| [Italic](../../aspose.drawing/font/italic/) { get; } | Gibt einen Wert zurück, der angibt, ob diese Schriftart kursiv ist. |
| [Name](../../aspose.drawing/font/name/) { get; } | Gibt den Namen des Schriftschnitts dieser Schriftart zurück. |
| [OriginalFontName](../../aspose.drawing/font/originalfontname/) { get; } | Gibt den ursprünglich angegebenen Namen der Schriftart zurück. |
| [Size](../../aspose.drawing/font/size/) { get; } | Gibt die Em-Größe dieser Schriftart zurück, gemessen in den durch die Eigenschaft Unit angegebenen Einheiten. |
| [SizeInPoints](../../aspose.drawing/font/sizeinpoints/) { get; } | Gibt die Em-Größe dieser Schriftart in Punkten zurück. |
| [Strikeout](../../aspose.drawing/font/strikeout/) { get; } | Gibt einen Wert zurück, der angibt, ob diese Schriftart eine horizontale Durchstreichung definiert. |
| [Style](../../aspose.drawing/font/style/) { get; } | Gibt Stilinformationen für diese Schriftart zurück. |
| [SystemFontName](../../aspose.drawing/font/systemfontname/) { get; } | Gibt den Namen der Systemschriftart zurück, wenn die Eigenschaft IsSystemFont true zurückgibt. |
| [Underline](../../aspose.drawing/font/underline/) { get; } | Gibt einen Wert zurück, der angibt, ob diese Schriftart unterstrichen ist. |
| [Unit](../../aspose.drawing/font/unit/) { get; } | Gibt die Maßeinheit für diese Schriftart zurück. |

## Methoden

| Name | Beschreibung |
| --- | --- |
| [Clone](../../aspose.drawing/font/clone/)() | Erstellt eine exakte Kopie dieser Schriftart. |
| [Dispose](../../aspose.drawing/font/dispose/)() | Gibt alle von dieser Schriftart verwendeten Ressourcen frei. |
| override [Equals](../../aspose.drawing/font/equals/)(object) | Gibt an, ob das angegebene Objekt eine Schriftart ist und dieselben Werte für FontFamily, GdiVerticalFont, GdiCharSet, Style, Size und Unit wie diese Schriftart hat. |
| override [GetHashCode](../../aspose.drawing/font/gethashcode/)() | Gibt den Hashcode für diese Schriftart zurück. |
| [GetHeight](../../aspose.drawing/font/getheight/#getheight)() | Gibt den Zeilenabstand dieses Schrifts in Pixel zurück. |
| [GetHeight](../../aspose.drawing/font/getheight/#getheight_2)(float) | Gibt die Höhe dieser Schriftart in Pixel zurück, wenn sie auf ein Gerät mit der angegebenen vertikalen Auflösung gezeichnet wird. |
| [GetHeight](../../aspose.drawing/font/getheight/#getheight_1)(Graphics) | Gibt den Zeilenabstand dieses Schrifts in der aktuellen Einheit eines angegebenen Graphics zurück. |
| override [ToString](../../aspose.drawing/font/tostring/)() | Gibt eine menschenlesbare Zeichenkettenrepräsentation dieser Schriftart zurück. |

### Siehe auch

* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


