---
title: "Klass StringFormat"
second_title: "Aspose.Drawing för .NET API-referens"
description: "Aspose.Drawing.StringFormat class. Inkapslar information om textlayout såsom justering, orientering och tabbstopp, samt visningsmanipulationer som ellipsis‑infogning, nationell siffrors substitution och OpenType‑funktioner. Denna klass kan inte ärvas"
type: docs
weight: 1090
url: /sv/net/aspose.drawing/stringformat/
---
## StringFormat class

Innesluter textlayoutinformation (såsom justering, orientering och tabbstopp) visningsmanipulationer (såsom ellipsisinfogning och nationell siffrors substitution) och OpenType-funktioner. Denna klass kan inte ärvas.

```csharp
public sealed class StringFormat : IDisposable
```

## Konstruktörer

| Namn | Beskrivning |
| --- | --- |
| [StringFormat](stringformat/#constructor)() | Initierar en ny instans av `StringFormat`-klassen. |
| [StringFormat](stringformat/#constructor_1)(StringFormat) | Initierar en ny instans av `StringFormat`-klassen från det angivna befintliga StringFormat‑objektet. |
| [StringFormat](stringformat/#constructor_2)(StringFormatFlags) | Initierar en ny instans av `StringFormat`-klassen med den angivna StringFormatFlags‑enumerationen. |
| [StringFormat](stringformat/#constructor_3)(StringFormatFlags, int) | Initierar en ny instans av `StringFormat`-klassen med den angivna [`StringFormatFlags`](../stringformatflags/)‑enumerationen och språk. |

## Egenskaper

| Namn | Beskrivning |
| --- | --- |
| static [GenericDefault](../../aspose.drawing/stringformat/genericdefault/) { get; } | Hämtar ett generiskt standard‑StringFormat‑objekt. |
| static [GenericTypographic](../../aspose.drawing/stringformat/generictypographic/) { get; } | Hämtar ett generiskt typografiskt StringFormat-objekt. |
| [Alignment](../../aspose.drawing/stringformat/alignment/) { get; set; } | Hämtar eller anger information om textjustering på den vertikala planet. |
| [DigitSubstitutionLanguage](../../aspose.drawing/stringformat/digitsubstitutionlanguage/) { get; } | Hämtar språket som används när lokala siffror ersätts med västerländska siffror. |
| [DigitSubstitutionMethod](../../aspose.drawing/stringformat/digitsubstitutionmethod/) { get; } | Hämtar metoden som ska användas för siffersubstitution. |
| [FormatFlags](../../aspose.drawing/stringformat/formatflags/) { get; set; } | Hämtar eller anger en StringFormatFlags‑enumeration som innehåller formateringsinformation. |
| [HotkeyPrefix](../../aspose.drawing/stringformat/hotkeyprefix/) { get; set; } | Hämtar eller anger HotkeyPrefix‑objektet för detta StringFormat‑objekt. |
| [LineAlignment](../../aspose.drawing/stringformat/linealignment/) { get; set; } | Hämtar eller anger radjusteringen på det horisontella planet. |
| [Trimming](../../aspose.drawing/stringformat/trimming/) { get; set; } | Hämtar eller anger StringTrimming‑enumerationen för detta StringFormat‑objekt. |

## Metoder

| Namn | Beskrivning |
| --- | --- |
| [Clone](../../aspose.drawing/stringformat/clone/)() | Skapar en exakt kopia av detta `StringFormat`‑objekt. |
| [Dispose](../../aspose.drawing/stringformat/dispose/)() | Frigör alla resurser som används av detta StringFormat‑objekt. |
| [GetTabStops](../../aspose.drawing/stringformat/gettabstops/)(out float) | Hämtar tabbstopp för detta StringFormat‑objekt. |
| [SetDigitSubstitution](../../aspose.drawing/stringformat/setdigitsubstitution/)(int, StringDigitSubstitute) | Anger språket och metoden som ska användas när lokala siffror ersätts med västerländska siffror. |
| [SetMeasurableCharacterRanges](../../aspose.drawing/stringformat/setmeasurablecharacterranges/)(CharacterRange[]) | Anger en matris av CharacterRange‑strukturer som representerar teckenintervall som mäts av ett anrop till MeasureCharacterRanges‑metoden. |
| [SetTabStops](../../aspose.drawing/stringformat/settabstops/)(float, float[]) | Anger tabbstopp för detta StringFormat‑objekt. |

### Se även

* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


