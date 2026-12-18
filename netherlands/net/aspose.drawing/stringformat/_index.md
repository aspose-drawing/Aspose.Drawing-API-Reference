---
title: "Klasse StringFormat"
second_title: "Aspose.Drawing voor .NET API-referentie"
description: "Aspose.Drawing.StringFormat class. Omvat tekst‑layout‑informatie zoals uitlijning, oriëntatie en tab‑stops, weergavemanipulaties zoals invoegen van ellipsis en nationale cijfervervanging, en OpenType‑functies. Deze class kan niet worden geërfd"
type: docs
weight: 1090
url: /nl/net/aspose.drawing/stringformat/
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
| static [GenericDefault](../../aspose.drawing/stringformat/genericdefault/) { get; } | Haalt een generiek standaard StringFormat-object op. |
| static [GenericTypographic](../../aspose.drawing/stringformat/generictypographic/) { get; } | Haalt een generiek typografisch StringFormat-object op. |
| [Alignment](../../aspose.drawing/stringformat/alignment/) { get; set; } | Haalt op of stelt tekstuitlijningsinformatie in op het verticale vlak. |
| [DigitSubstitutionLanguage](../../aspose.drawing/stringformat/digitsubstitutionlanguage/) { get; } | Haalt de taal op die wordt gebruikt wanneer lokale cijfers worden vervangen door westerse cijfers. |
| [DigitSubstitutionMethod](../../aspose.drawing/stringformat/digitsubstitutionmethod/) { get; } | Haalt de methode op die moet worden gebruikt voor cijfervervanging. |
| [FormatFlags](../../aspose.drawing/stringformat/formatflags/) { get; set; } | Haalt op of stelt een StringFormatFlags-enumeratie in die opmaakinformatie bevat. |
| [HotkeyPrefix](../../aspose.drawing/stringformat/hotkeyprefix/) { get; set; } | Haalt op of stelt het HotkeyPrefix-object in voor dit StringFormat-object. |
| [LineAlignment](../../aspose.drawing/stringformat/linealignment/) { get; set; } | Haalt op of stelt de regeluitlijning in op het horizontale vlak. |
| [Trimming](../../aspose.drawing/stringformat/trimming/) { get; set; } | Haalt op of stelt de StringTrimming-enumeratie in voor dit StringFormat-object. |

## Methoden

| Naam | Beschrijving |
| --- | --- |
| [Clone](../../aspose.drawing/stringformat/clone/)() | Maakt een exacte kopie van dit `StringFormat`-object. |
| [Dispose](../../aspose.drawing/stringformat/dispose/)() | Geeft alle bronnen vrij die door dit StringFormat-object worden gebruikt. |
| [GetTabStops](../../aspose.drawing/stringformat/gettabstops/)(out float) | Haalt de tabstops op voor dit StringFormat-object. |
| [SetDigitSubstitution](../../aspose.drawing/stringformat/setdigitsubstitution/)(int, StringDigitSubstitute) | Specificeert de taal en methode die moeten worden gebruikt wanneer lokale cijfers worden vervangen door westerse cijfers. |
| [SetMeasurableCharacterRanges](../../aspose.drawing/stringformat/setmeasurablecharacterranges/)(CharacterRange[]) | Specificeert een array van CharacterRange-structuren die de reeksen tekens vertegenwoordigen die worden gemeten door een aanroep van de MeasureCharacterRanges-methode. |
| [SetTabStops](../../aspose.drawing/stringformat/settabstops/)(float, float[]) | Stelt tabstops in voor dit StringFormat-object. |

### Zie ook

* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


