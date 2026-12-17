---
title: "Klasse StringFormat"
second_title: "Aspose.Drawing für .NET API-Referenz"
description: "Aspose.Drawing.StringFormat-Klasse. Kapselt Informationen zur Textanordnung wie Ausrichtung, Orientierung und Tabulatoren sowie Anzeige-Manipulationen wie das Einfügen von Auslassungszeichen, nationale Ziffernersetzung und OpenType‑Funktionen. Diese Klasse kann nicht abgeleitet werden."
type: docs
weight: 1090
url: /de/net/aspose.drawing/stringformat/
---
## StringFormat class

Kapselt Informationen zur Textanordnung (wie Ausrichtung, Orientierung und Tabulatoren), Anzeige-Manipulationen (wie das Einfügen von Auslassungszeichen und nationale Ziffernersetzung) und OpenType‑Funktionen. Diese Klasse kann nicht abgeleitet werden.

```csharp
public sealed class StringFormat : IDisposable
```

## Konstruktoren

| Name | Beschreibung |
| --- | --- |
| [StringFormat](stringformat/#constructor)() | Initialisiert eine neue Instanz der `StringFormat`-Klasse. |
| [StringFormat](stringformat/#constructor_1)(StringFormat) | Initialisiert eine neue Instanz der `StringFormat`-Klasse aus dem angegebenen vorhandenen StringFormat‑Objekt. |
| [StringFormat](stringformat/#constructor_2)(StringFormatFlags) | Initialisiert eine neue Instanz der `StringFormat`-Klasse mit der angegebenen StringFormatFlags‑Aufzählung. |
| [StringFormat](stringformat/#constructor_3)(StringFormatFlags, int) | Initialisiert eine neue Instanz der `StringFormat`-Klasse mit der angegebenen [`StringFormatFlags`](../stringformatflags/)-Aufzählung und Sprache. |

## Eigenschaften

| Name | Beschreibung |
| --- | --- |
| static [GenericDefault](../../aspose.drawing/stringformat/genericdefault/) { get; } | Ruft ein generisches Standard‑StringFormat‑Objekt ab. |
| static [GenericTypographic](../../aspose.drawing/stringformat/generictypographic/) { get; } | Ruft ein generisches typografisches StringFormat‑Objekt ab. |
| [Alignment](../../aspose.drawing/stringformat/alignment/) { get; set; } | Ruft die Textausrichtungsinformationen in der Vertikalen ab oder legt sie fest. |
| [DigitSubstitutionLanguage](../../aspose.drawing/stringformat/digitsubstitutionlanguage/) { get; } | Ruft die Sprache ab, die verwendet wird, wenn lokale Ziffern durch westliche Ziffern ersetzt werden. |
| [DigitSubstitutionMethod](../../aspose.drawing/stringformat/digitsubstitutionmethod/) { get; } | Ruft die Methode ab, die für die Ziffernersetzung verwendet wird. |
| [FormatFlags](../../aspose.drawing/stringformat/formatflags/) { get; set; } | Ruft eine StringFormatFlags‑Aufzählung ab oder legt sie fest, die Formatierungsinformationen enthält. |
| [HotkeyPrefix](../../aspose.drawing/stringformat/hotkeyprefix/) { get; set; } | Ruft das HotkeyPrefix‑Objekt für dieses StringFormat‑Objekt ab oder legt es fest. |
| [LineAlignment](../../aspose.drawing/stringformat/linealignment/) { get; set; } | Ruft die Zeilenausrichtung in der Horizontalen ab oder legt sie fest. |
| [Trimming](../../aspose.drawing/stringformat/trimming/) { get; set; } | Ruft die StringTrimming‑Aufzählung für dieses StringFormat‑Objekt ab oder legt sie fest. |

## Methoden

| Name | Beschreibung |
| --- | --- |
| [Clone](../../aspose.drawing/stringformat/clone/)() | Erstellt eine exakte Kopie dieses `StringFormat`-Objekts. |
| [Dispose](../../aspose.drawing/stringformat/dispose/)() | Gibt alle von diesem StringFormat-Objekt verwendeten Ressourcen frei. |
| [GetTabStops](../../aspose.drawing/stringformat/gettabstops/)(out float) | Liefert die Tabulatoren für dieses StringFormat-Objekt. |
| [SetDigitSubstitution](../../aspose.drawing/stringformat/setdigitsubstitution/)(int, StringDigitSubstitute) | Gibt die Sprache und Methode an, die verwendet werden soll, wenn lokale Ziffern durch westliche Ziffern ersetzt werden. |
| [SetMeasurableCharacterRanges](../../aspose.drawing/stringformat/setmeasurablecharacterranges/)(CharacterRange[]) | Gibt ein Array von CharacterRange-Strukturen an, die die Zeichenbereiche darstellen, die durch einen Aufruf der MeasureCharacterRanges-Methode gemessen werden. |
| [SetTabStops](../../aspose.drawing/stringformat/settabstops/)(float, float[]) | Setzt die Tabulatoren für dieses StringFormat-Objekt. |

### Siehe auch

* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


