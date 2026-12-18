---
title: "Klass Font"
second_title: "Aspose.Drawing för .NET API-referens"
description: "System.Drawing.Font-klass. Definierar ett specifikt format för text inklusive teckensnitt, storlek och stilattribut. Denna klass kan inte ärvas."
type: docs
weight: 490
url: /sv/net/system.drawing/font/
---
## Font class

Definierar ett specifikt format för text, inklusive teckensnitt, storlek och stilattribut. Denna klass kan inte ärvas.

```csharp
public sealed class Font : IDisposable
```

## Konstruktörer

| Namn | Beskrivning |
| --- | --- |
| [Font](font/#constructor)(Font, FontStyle) | Initierar en ny instans av `Font`-klassen som använder den angivna befintliga Font och FontStyle‑enumerationen.. |
| [Font](font/#constructor_1)(FontFamily, float) | Initierar en ny instans av `Font`-klassen. |
| [Font](font/#constructor_7)(string, float) | Initierar en ny instans av `Font`-klassen med en angiven storlek. |
| [Font](font/#constructor_2)(FontFamily, float, FontStyle) | Initierar en ny instans av `Font`-klassen med en angiven storlek och stil.. |
| [Font](font/#constructor_6)(FontFamily, float, GraphicsUnit) | Initierar en ny instans av `Font`-klassen med en angiven storlek och enhet. Sätter stilen till Regular. |
| [Font](font/#constructor_8)(string, float, FontStyle) | Initierar en ny instans av `Font`-klassen med en angiven storlek och stil. |
| [Font](font/#constructor_12)(string, float, GraphicsUnit) | Initierar en ny instans av `Font`-klassen med en angiven storlek och enhet. Stilen är satt till Regular. |
| [Font](font/#constructor_3)(FontFamily, float, FontStyle, GraphicsUnit) | Initierar en ny instans av `Font`-klassen med en angiven storlek, stil och enhet. |
| [Font](font/#constructor_9)(string, float, FontStyle, GraphicsUnit) | Initierar en ny instans av `Font`-klassen med en angiven storlek, stil och enhet. |
| [Font](font/#constructor_4)(FontFamily, float, FontStyle, GraphicsUnit, byte) | Initierar en ny instans av `Font`-klassen med en angiven storlek, stil, enhet och teckenuppsättning.. |
| [Font](font/#constructor_10)(string, float, FontStyle, GraphicsUnit, byte) | Initierar en ny instans av `Font`-klassen med en angiven storlek, stil, enhet och teckenuppsättning. |
| [Font](font/#constructor_5)(FontFamily, float, FontStyle, GraphicsUnit, byte, bool) | Initierar en ny instans av `Font`-klassen med en angiven storlek, stil, enhet och teckenuppsättning.. |
| [Font](font/#constructor_11)(string, float, FontStyle, GraphicsUnit, byte, bool) | Initierar en ny instans av `Font`-klassen med den angivna storleken, stilen, enheten och teckenuppsättningen. |

## Egenskaper

| Namn | Beskrivning |
| --- | --- |
| [Bold](../../system.drawing/font/bold/) { get; } | Hämtar ett värde som anger om detta Font är fet. |
| [FontFamily](../../system.drawing/font/fontfamily/) { get; } | Hämtar FontFamily som är associerad med detta Font. |
| [GdiCharSet](../../system.drawing/font/gdicharset/) { get; } | Hämtar ett bytevärde som specificerar GDI-teckenuppsättningen som detta Font använder. |
| [GdiVerticalFont](../../system.drawing/font/gdiverticalfont/) { get; } | Hämtar ett värde som anger om detta Font är härlett från ett vertikalt GDI-typsnitt.. |
| [Height](../../system.drawing/font/height/) { get; } | Hämtar radavståndet för detta typsnitt. |
| [IsSystemFont](../../system.drawing/font/issystemfont/) { get; } | Hämtar ett värde som anger om typsnittet är medlem i SystemFonts. |
| [Italic](../../system.drawing/font/italic/) { get; } | Hämtar ett värde som anger om detta Font är kursivt. |
| [Name](../../system.drawing/font/name/) { get; } | Hämtar ansiktsnamnet för detta Font. |
| [OriginalFontName](../../system.drawing/font/originalfontname/) { get; } | Hämtar namnet på det ursprungligen angivna typsnittet. |
| [Size](../../system.drawing/font/size/) { get; } | Hämtar em-storleken för detta Font mätt i de enheter som anges av egenskapen Unit. |
| [SizeInPoints](../../system.drawing/font/sizeinpoints/) { get; } | Hämtar em-storleken, i punkter, för detta Font. |
| [Strikeout](../../system.drawing/font/strikeout/) { get; } | Hämtar ett värde som anger om detta Font specificerar ett horisontellt streck genom typsnittet. |
| [Style](../../system.drawing/font/style/) { get; } | Hämtar stilinformation för detta Font. |
| [SystemFontName](../../system.drawing/font/systemfontname/) { get; } | Hämtar namnet på systemtypsnittet om egenskapen IsSystemFont returnerar true. |
| [Underline](../../system.drawing/font/underline/) { get; } | Hämtar ett värde som anger om detta Font är understruket. |
| [Unit](../../system.drawing/font/unit/) { get; } | Hämtar måttenheten för detta Font. |

## Metoder

| Namn | Beskrivning |
| --- | --- |
| [Clone](../../system.drawing/font/clone/)() | Skapar en exakt kopia av detta teckensnitt. |
| [Dispose](../../system.drawing/font/dispose/)() | Frigör alla resurser som används av detta teckensnitt. |
| override [Equals](../../system.drawing/font/equals/)(object) | Indikerar om det angivna objektet är ett teckensnitt och har samma egenskapsvärden för FontFamily, GdiVerticalFont, GdiCharSet, Style, Size och Unit som detta teckensnitt. |
| override [GetHashCode](../../system.drawing/font/gethashcode/)() | Hämtar hash-koden för detta teckensnitt. |
| [GetHeight](../../system.drawing/font/getheight/#getheight)() | Returnerar radavståndet, i pixlar, för detta teckensnitt. |
| [GetHeight](../../system.drawing/font/getheight/#getheight_1)(float) | Returnerar höjden, i pixlar, för detta teckensnitt när det ritas på en enhet med den angivna vertikala upplösningen. |
| [GetHeight](../../system.drawing/font/getheight/#getheight_2)(Graphics) | Returnerar radavståndet, i den aktuella enheten för en angiven Graphics, för detta teckensnitt. |
| override [ToString](../../system.drawing/font/tostring/)() | Returnerar en människoläsbar strängrepresentation av detta teckensnitt. |

### Se även

* namespace [System.Drawing](../../system.drawing/)
* assembly [Aspose.Drawing](../../)


