---
title: "Klasse StringFormat"
second_title: "Aspose.Drawing voor .NET API-referentie"
description: "System.Drawing.StringFormat klasse. Omvat tekstlay-outinformatie zoals uitlijningsoriëntatie en tabstops, weergavemanipulaties zoals het invoegen van een ellips, nationale cijfervervanging en OpenType-functies. Deze klasse kan niet worden geërfd."
type: docs
weight: 1090
url: /nl/net/system.drawing/stringformat/
---
## StringFormat class

Omvat tekstindelingsinformatie (zoals uitlijning, oriëntatie en tabstops), weergavemanipulaties (zoals het invoegen van ellipsis en nationale cijfervervanging) en OpenType-functies. Deze klasse kan niet worden geërfd.

```csharp
public sealed class StringFormat : IDisposable
```

## Constructors

| Naam | Beschrijving |
| --- | --- |
| [StringFormat](stringformat/#constructor)() | Initialiseert een nieuwe instantie van de `StringFormat`-klasse. |
| [StringFormat](stringformat/#constructor_1)(StringFormat) | Initialiseert een nieuwe instantie van de `StringFormat`-klasse vanuit het opgegeven bestaande StringFormat-object. |
| [StringFormat](stringformat/#constructor_2)(StringFormatFlags) | Initialiseert een nieuwe instantie van de `StringFormat`-klasse met de opgegeven StringFormatFlags-enumeratie. |
| [StringFormat](stringformat/#constructor_3)(StringFormatFlags, int) | Initialiseert een nieuwe instantie van de `StringFormat`-klasse met de opgegeven [`StringFormatFlags`](../stringformatflags/) enumeratie en taal. |

## Eigenschappen

| Naam | Beschrijving |
| --- | --- |
| static [GenericDefault](../../system.drawing/stringformat/genericdefault/) { get; } | Haalt een generiek standaard StringFormat-object op. |
| static [GenericTypographic](../../system.drawing/stringformat/generictypographic/) { get; } | Haalt een generiek typografisch StringFormat-object op. |
| [Alignment](../../system.drawing/stringformat/alignment/) { get; set; } | Haalt op of stelt tekstuitlijningsinformatie in op het verticale vlak. |
| [DigitSubstitutionLanguage](../../system.drawing/stringformat/digitsubstitutionlanguage/) { get; } | Haalt de taal op die wordt gebruikt wanneer lokale cijfers worden vervangen door westerse cijfers. |
| [DigitSubstitutionMethod](../../system.drawing/stringformat/digitsubstitutionmethod/) { get; } | Haalt de methode op die moet worden gebruikt voor cijfervervanging. |
| [FormatFlags](../../system.drawing/stringformat/formatflags/) { get; set; } | Haalt op of stelt een StringFormatFlags-enumeratie in die opmaakinformatie bevat. |
| [HotkeyPrefix](../../system.drawing/stringformat/hotkeyprefix/) { get; set; } | Haalt op of stelt het HotkeyPrefix-object in voor dit StringFormat-object. |
| [LineAlignment](../../system.drawing/stringformat/linealignment/) { get; set; } | Haalt op of stelt de regeluitlijning in op het horizontale vlak. |
| [Trimming](../../system.drawing/stringformat/trimming/) { get; set; } | Haalt op of stelt de StringTrimming-enumeratie in voor dit StringFormat-object. |

## Methoden

| Naam | Beschrijving |
| --- | --- |
| [Clone](../../system.drawing/stringformat/clone/)() | Maakt een exacte kopie van dit `StringFormat`-object. |
| [Dispose](../../system.drawing/stringformat/dispose/)() | Geeft alle bronnen vrij die door dit StringFormat-object worden gebruikt. |
| [GetTabStops](../../system.drawing/stringformat/gettabstops/)(out float) | Haalt de tabstops op voor dit StringFormat-object. |
| [SetDigitSubstitution](../../system.drawing/stringformat/setdigitsubstitution/)(int, StringDigitSubstitute) | Specificeert de taal en methode die moeten worden gebruikt wanneer lokale cijfers worden vervangen door westerse cijfers. |
| [SetMeasurableCharacterRanges](../../system.drawing/stringformat/setmeasurablecharacterranges/)(CharacterRange[]) | Specificeert een array van CharacterRange-structuren die de reeksen tekens vertegenwoordigen die worden gemeten door een aanroep van de MeasureCharacterRanges-methode. |
| [SetTabStops](../../system.drawing/stringformat/settabstops/)(float, float[]) | Stelt tabstops in voor dit StringFormat-object. |

### Zie ook

* namespace [System.Drawing](../../system.drawing/)
* assembly [Aspose.Drawing](../../)


