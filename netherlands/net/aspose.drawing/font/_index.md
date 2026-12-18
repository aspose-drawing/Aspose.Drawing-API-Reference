---
title: "Klasse Font"
second_title: "Aspose.Drawing voor .NET API-referentie"
description: "Aspose.Drawing.Font class. Definieert een specifiek formaat voor tekst, inclusief lettertype, grootte en stijlkenmerken. Deze klasse kan niet worden geërfd"
type: docs
weight: 470
url: /nl/net/aspose.drawing/font/
---
## Font class

Definieert een specifiek formaat voor tekst, inclusief lettertype, grootte en stijlkenmerken. Deze klasse kan niet worden geërfd.

```csharp
public sealed class Font : IDisposable
```

## Constructors

| Naam | Beschrijving |
| --- | --- |
| [Font](font/#constructor)(Font, FontStyle) | Initialiseert een nieuw exemplaar van de `Font`‑klasse die de opgegeven bestaande Font en FontStyle‑enumeratie gebruikt. |
| [Font](font/#constructor_1)(FontFamily, float) | Initialiseert een nieuw exemplaar van de `Font`‑klasse. |
| [Font](font/#constructor_7)(string, float) | Initialiseert een nieuw exemplaar van de `Font`‑klasse met een opgegeven grootte. |
| [Font](font/#constructor_2)(FontFamily, float, FontStyle) | Initialiseert een nieuw exemplaar van de `Font`‑klasse met een opgegeven grootte en stijl. |
| [Font](font/#constructor_6)(FontFamily, float, GraphicsUnit) | Initialiseert een nieuw exemplaar van de `Font`‑klasse met een opgegeven grootte en eenheid. Stelt de stijl in op Regular. |
| [Font](font/#constructor_8)(string, float, FontStyle) | Initialiseert een nieuw exemplaar van de `Font`‑klasse met een opgegeven grootte en stijl. |
| [Font](font/#constructor_12)(string, float, GraphicsUnit) | Initialiseert een nieuw exemplaar van de `Font`‑klasse met een opgegeven grootte en eenheid. De stijl is ingesteld op Regular. |
| [Font](font/#constructor_3)(FontFamily, float, FontStyle, GraphicsUnit) | Initialiseert een nieuw exemplaar van de `Font`-klasse met een opgegeven grootte, stijl en eenheid. |
| [Font](font/#constructor_9)(string, float, FontStyle, GraphicsUnit) | Initialiseert een nieuw exemplaar van de `Font`-klasse met een opgegeven grootte, stijl en eenheid. |
| [Font](font/#constructor_4)(FontFamily, float, FontStyle, GraphicsUnit, byte) | Initialiseert een nieuw exemplaar van de `Font`-klasse met een opgegeven grootte, stijl, eenheid en tekenset.. |
| [Font](font/#constructor_10)(string, float, FontStyle, GraphicsUnit, byte) | Initialiseert een nieuw exemplaar van de `Font`-klasse met een opgegeven grootte, stijl, eenheid en tekenset. |
| [Font](font/#constructor_5)(FontFamily, float, FontStyle, GraphicsUnit, byte, bool) | Initialiseert een nieuw exemplaar van de `Font`-klasse met een opgegeven grootte, stijl, eenheid en tekenset.. |
| [Font](font/#constructor_11)(string, float, FontStyle, GraphicsUnit, byte, bool) | Initialiseert een nieuw exemplaar van de `Font`-klasse met de opgegeven grootte, stijl, eenheid en tekenset. |

## Eigenschappen

| Naam | Beschrijving |
| --- | --- |
| [Bold](../../aspose.drawing/font/bold/) { get; } | Geeft een waarde die aangeeft of dit Font vetgedrukt is. |
| [FontFamily](../../aspose.drawing/font/fontfamily/) { get; } | Geeft de FontFamily terug die aan dit Font is gekoppeld. |
| [GdiCharSet](../../aspose.drawing/font/gdicharset/) { get; } | Geeft een bytewaarde die de GDI-tekenset specificeert die dit Font gebruikt. |
| [GdiVerticalFont](../../aspose.drawing/font/gdiverticalfont/) { get; } | Geeft een waarde die aangeeft of dit Font is afgeleid van een GDI-verticaal font.. |
| [Height](../../aspose.drawing/font/height/) { get; } | Geeft de regelafstand van dit font terug. |
| [IsSystemFont](../../aspose.drawing/font/issystemfont/) { get; } | Geeft een waarde die aangeeft of het font lid is van SystemFonts. |
| [Italic](../../aspose.drawing/font/italic/) { get; } | Geeft een waarde die aangeeft of dit Font cursief is. |
| [Name](../../aspose.drawing/font/name/) { get; } | Geeft de gezichtsnaam van dit Font terug. |
| [OriginalFontName](../../aspose.drawing/font/originalfontname/) { get; } | Geeft de oorspronkelijk opgegeven naam van het font terug. |
| [Size](../../aspose.drawing/font/size/) { get; } | Geeft de em-grootte van dit Font terug, gemeten in de eenheden die zijn opgegeven door de Unit-eigenschap. |
| [SizeInPoints](../../aspose.drawing/font/sizeinpoints/) { get; } | Geeft de em-grootte, in punten, van dit Font terug. |
| [Strikeout](../../aspose.drawing/font/strikeout/) { get; } | Geeft een waarde die aangeeft of dit Font een horizontale streep door het font specificeert. |
| [Style](../../aspose.drawing/font/style/) { get; } | Geeft stijlinformatie voor dit Font terug. |
| [SystemFontName](../../aspose.drawing/font/systemfontname/) { get; } | Geeft de naam van het systeemfont terug als de IsSystemFont-eigenschap true is. |
| [Underline](../../aspose.drawing/font/underline/) { get; } | Geeft een waarde die aangeeft of dit Font onderstreept is. |
| [Unit](../../aspose.drawing/font/unit/) { get; } | Geeft de meeteenheid voor dit Font terug. |

## Methoden

| Naam | Beschrijving |
| --- | --- |
| [Clone](../../aspose.drawing/font/clone/)() | Maakt een exacte kopie van dit Font. |
| [Dispose](../../aspose.drawing/font/dispose/)() | Geeft alle resources vrij die door dit Font worden gebruikt. |
| override [Equals](../../aspose.drawing/font/equals/)(object) | Geeft aan of het opgegeven object een Font is en dezelfde FontFamily, GdiVerticalFont, GdiCharSet, Style, Size en Unit-eigenschapswaarden heeft als dit Font. |
| override [GetHashCode](../../aspose.drawing/font/gethashcode/)() | Geeft de hashcode voor dit Font terug. |
| [GetHeight](../../aspose.drawing/font/getheight/#getheight)() | Retourneert de regelafstand, in pixels, van dit font. |
| [GetHeight](../../aspose.drawing/font/getheight/#getheight_2)(float) | Geeft de hoogte, in pixels, van dit Lettertype terug wanneer het wordt getekend op een apparaat met de opgegeven verticale resolutie. |
| [GetHeight](../../aspose.drawing/font/getheight/#getheight_1)(Graphics) | Geeft de regelafstand, in de huidige eenheid van een opgegeven Graphics, van dit lettertype terug. |
| override [ToString](../../aspose.drawing/font/tostring/)() | Geeft een menselijk leesbare tekenreeksrepresentatie van dit Lettertype terug. |

### Zie ook

* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


