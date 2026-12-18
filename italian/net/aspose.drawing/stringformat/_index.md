---
title: "Classe StringFormat"
second_title: "Riferimento API di Aspose.Drawing per .NET"
description: "Aspose.Drawing.StringFormat class. Incapsula informazioni di layout del testo come allineamento, orientamento e tabulazioni, manipolazioni di visualizzazione come l'inserimento di ellissi e la sostituzione di cifre nazionali e le funzionalità OpenType. Questa classe non può essere ereditata"
type: docs
weight: 1090
url: /it/net/aspose.drawing/stringformat/
---
## StringFormat class

Incapsula le informazioni di layout del testo (come allineamento, orientamento e tabulazioni), le manipolazioni di visualizzazione (come l'inserimento di ellissi e la sostituzione di cifre nazionali) e le funzionalità OpenType. Questa classe non può essere ereditata.

```csharp
public sealed class StringFormat : IDisposable
```

## Costruttori

| Nome | Descrizione |
| --- | --- |
| [StringFormat](stringformat/#constructor)() | Inizializza una nuova istanza della classe `StringFormat`. |
| [StringFormat](stringformat/#constructor_1)(StringFormat) | Inizializza una nuova istanza della classe `StringFormat` dall'oggetto StringFormat esistente specificato. |
| [StringFormat](stringformat/#constructor_2)(StringFormatFlags) | Inizializza una nuova istanza della classe `StringFormat` con l'enumerazione StringFormatFlags specificata. |
| [StringFormat](stringformat/#constructor_3)(StringFormatFlags, int) | Inizializza una nuova istanza della classe `StringFormat` con l'enumerazione [`StringFormatFlags`](../stringformatflags/) specificata e la lingua. |

## Proprietà

| Nome | Descrizione |
| --- | --- |
| static [GenericDefault](../../aspose.drawing/stringformat/genericdefault/) { get; } | Ottiene un oggetto StringFormat predefinito generico. |
| static [GenericTypographic](../../aspose.drawing/stringformat/generictypographic/) { get; } | Ottiene un oggetto StringFormat tipografico generico. |
| [Alignment](../../aspose.drawing/stringformat/alignment/) { get; set; } | Ottiene o imposta le informazioni di allineamento del testo sul piano verticale. |
| [DigitSubstitutionLanguage](../../aspose.drawing/stringformat/digitsubstitutionlanguage/) { get; } | Ottiene la lingua utilizzata quando le cifre locali vengono sostituite con quelle occidentali. |
| [DigitSubstitutionMethod](../../aspose.drawing/stringformat/digitsubstitutionmethod/) { get; } | Ottiene il metodo da utilizzare per la sostituzione delle cifre. |
| [FormatFlags](../../aspose.drawing/stringformat/formatflags/) { get; set; } | Ottiene o imposta un'enumerazione StringFormatFlags che contiene le informazioni di formattazione. |
| [HotkeyPrefix](../../aspose.drawing/stringformat/hotkeyprefix/) { get; set; } | Ottiene o imposta l'oggetto HotkeyPrefix per questo oggetto StringFormat. |
| [LineAlignment](../../aspose.drawing/stringformat/linealignment/) { get; set; } | Ottiene o imposta l'allineamento della linea sul piano orizzontale. |
| [Trimming](../../aspose.drawing/stringformat/trimming/) { get; set; } | Ottiene o imposta l'enumerazione StringTrimming per questo oggetto StringFormat. |

## Metodi

| Nome | Descrizione |
| --- | --- |
| [Clone](../../aspose.drawing/stringformat/clone/)() | Crea una copia esatta di questo oggetto `StringFormat`. |
| [Dispose](../../aspose.drawing/stringformat/dispose/)() | Rilascia tutte le risorse utilizzate da questo oggetto StringFormat. |
| [GetTabStops](../../aspose.drawing/stringformat/gettabstops/)(out float) | Ottiene le tabulazioni per questo oggetto StringFormat. |
| [SetDigitSubstitution](../../aspose.drawing/stringformat/setdigitsubstitution/)(int, StringDigitSubstitute) | Specifica la lingua e il metodo da utilizzare quando le cifre locali vengono sostituite con quelle occidentali. |
| [SetMeasurableCharacterRanges](../../aspose.drawing/stringformat/setmeasurablecharacterranges/)(CharacterRange[]) | Specifica un array di strutture CharacterRange che rappresentano gli intervalli di caratteri misurati da una chiamata al metodo MeasureCharacterRanges. |
| [SetTabStops](../../aspose.drawing/stringformat/settabstops/)(float, float[]) | Imposta le tabulazioni per questo oggetto StringFormat. |

### Vedi anche

* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


