---
title: "Klasse EncoderParameter"
second_title: "Aspose.Drawing voor .NET API-referentie"
description: "Aspose.Drawing.Imaging.EncoderParameter class. Wordt gebruikt om een waarde of een array van waarden door te geven aan een beeldencoder"
type: docs
weight: 670
url: /nl/net/aspose.drawing.imaging/encoderparameter/
---
## EncoderParameter class

Wordt gebruikt om een waarde, of een array van waarden, door te geven aan een afbeelding-encoder.

```csharp
public sealed class EncoderParameter : IDisposable
```

## Constructors

| Naam | Beschrijving |
| --- | --- |
| [EncoderParameter](encoderparameter/#constructor)(Encoder, byte) | Initialiseert een nieuw exemplaar van de `EncoderParameter`-klasse met het opgegeven Encoder-object en één unsigned 8-bit integer. Stelt de ValueType-eigenschap in op ValueTypeByte en stelt de NumberOfValues-eigenschap in op 1. |
| [EncoderParameter](encoderparameter/#constructor_2)(Encoder, byte[]) | Initialiseert een nieuw exemplaar van de `EncoderParameter`-klasse met het opgegeven Encoder-object en een array van unsigned 8-bit integers. Stelt de ValueType-eigenschap in op ValueTypeByte en stelt de NumberOfValues-eigenschap in op het aantal elementen in de array. |
| [EncoderParameter](encoderparameter/#constructor_11)(Encoder, long) | Initialiseert een nieuw exemplaar van de `EncoderParameter`-klasse met het opgegeven Encoder-object en één 64-bit integer. Stelt de ValueType-eigenschap in op ValueTypeLong (32 bits) en stelt de NumberOfValues-eigenschap in op 1. |
| [EncoderParameter](encoderparameter/#constructor_13)(Encoder, long[]) | Initialiseert een nieuw exemplaar van de `EncoderParameter`-klasse met het opgegeven Encoder-object en een array van 64-bit integers. Stelt de ValueType-eigenschap in op ValueTypeLong (32-bit) en stelt de NumberOfValues-eigenschap in op het aantal elementen in de array. |
| [EncoderParameter](encoderparameter/#constructor_4)(Encoder, short) | Initialiseert een nieuw exemplaar van de `EncoderParameter`-klasse met het opgegeven Encoder-object en één 16-bit integer. Stelt de ValueType-eigenschap in op ValueTypeShort en stelt de NumberOfValues-eigenschap in op 1. |
| [EncoderParameter](encoderparameter/#constructor_5)(Encoder, short[]) | Initialiseert een nieuw exemplaar van de `EncoderParameter`-klasse met het opgegeven Encoder-object en een array van 16-bit integers. Stelt de ValueType-eigenschap in op ValueTypeShort en stelt de NumberOfValues-eigenschap in op het aantal elementen in de array. |
| [EncoderParameter](encoderparameter/#constructor_15)(Encoder, string) | Initialiseert een nieuw exemplaar van de `EncoderParameter`-klasse met het opgegeven Encoder-object en een tekenreeks. De tekenreeks wordt geconverteerd naar een null-terminerende ASCII-reeks voordat deze wordt opgeslagen in het EncoderParameter-object. Stelt de ValueType‑eigenschap in op ValueTypeAscii en stelt de NumberOfValues‑eigenschap in op de lengte van de ASCII-reeks inclusief de NULL-terminator. |
| [EncoderParameter](encoderparameter/#constructor_1)(Encoder, byte, bool) | Initialiseert een nieuw exemplaar van de `EncoderParameter`-klasse met het opgegeven Encoder-object en één 8‑bitwaarde. Stelt de ValueType‑eigenschap in op ValueTypeUndefined of ValueTypeByte en stelt de NumberOfValues‑eigenschap in op 1. |
| [EncoderParameter](encoderparameter/#constructor_3)(Encoder, byte[], bool) | Initialiseert een nieuw exemplaar van de `EncoderParameter`-klasse met het opgegeven Encoder-object en een array van bytes. Stelt de ValueType‑eigenschap in op ValueTypeUndefined of ValueTypeByte en stelt de NumberOfValues‑eigenschap in op het aantal elementen in de array. |
| [EncoderParameter](encoderparameter/#constructor_6)(Encoder, int, int) | Initialiseert een nieuw exemplaar van de `EncoderParameter`-klasse met het opgegeven Encoder-object en een paar 32‑bit‑integers. Het paar integers vertegenwoordigt een breuk, waarbij de eerste integer de teller is en de tweede integer de noemer. Stelt de ValueType‑eigenschap in op ValueTypeRational en stelt de NumberOfValues‑eigenschap in op 1. |
| [EncoderParameter](encoderparameter/#constructor_9)(Encoder, int[], int[]) | Initialiseert een nieuw exemplaar van de `EncoderParameter`-klasse met het opgegeven Encoder-object en twee arrays van 32‑bit‑integers. De twee arrays vertegenwoordigen een reeks breuken. Stelt de ValueType‑eigenschap in op ValueTypeRational en stelt de NumberOfValues‑eigenschap in op het aantal elementen in de *numerator*-array, die gelijk moet zijn aan het aantal elementen in de *denominator*-array. |
| [EncoderParameter](encoderparameter/#constructor_12)(Encoder, long, long) | Initialiseert een nieuw exemplaar van de `EncoderParameter`-klasse met het opgegeven Encoder-object en een paar 64‑bit‑integers. Het paar integers vertegenwoordigt een bereik van gehele getallen, waarbij de eerste integer het kleinste getal in het bereik is en de tweede integer het grootste getal in het bereik. Stelt de ValueType‑eigenschap in op ValueTypeLongRange en stelt de NumberOfValues‑eigenschap in op 1. |
| [EncoderParameter](encoderparameter/#constructor_14)(Encoder, long[], long[]) | Initialiseert een nieuw exemplaar van de `EncoderParameter`-klasse met het opgegeven Encoder-object en twee arrays van 64‑bit‑integers. De twee arrays vertegenwoordigen een reeks gehele getalbereiken. Stelt de ValueType‑eigenschap in op ValueTypeLongRange en stelt de NumberOfValues‑eigenschap in op het aantal elementen in de *rangebegin*-array, die gelijk moet zijn aan het aantal elementen in de *rangeend*-array. |
| [EncoderParameter](encoderparameter/#constructor_7)(Encoder, int, int, int) | Initialiseert een nieuw exemplaar van de `EncoderParameter`-klasse met het opgegeven Encoder-object en drie integers die het aantal waarden, het gegevenstype van de waarden en een pointer naar de waarden die zijn opgeslagen in het EncoderParameter-object specificeren. |
| [EncoderParameter](encoderparameter/#constructor_8)(Encoder, int, int, int, int) | Initialiseert een nieuw exemplaar van de `EncoderParameter`-klasse met het opgegeven Encoder-object en vier 32‑bit‑integers. De vier integers vertegenwoordigen een bereik van breuken. De eerste twee integers vertegenwoordigen de kleinste breuk in het bereik, en de resterende twee integers vertegenwoordigen de grootste breuk in het bereik. Stelt de ValueType‑eigenschap in op ValueTypeRationalRange en stelt de NumberOfValues‑eigenschap in op 1. |
| [EncoderParameter](encoderparameter/#constructor_10)(Encoder, int[], int[], int[], int[]) | Initialiseert een nieuw exemplaar van de `EncoderParameter`-klasse met het opgegeven Encoder-object en vier arrays van 32‑bit‑integers. De vier arrays vertegenwoordigen een reeks rationale bereiken. Een rationaal bereik is de verzameling van alle breuken van een minimale fractionele waarde tot een maximale fractionele waarde. Stelt de ValueType‑eigenschap in op ValueTypeRationalRange en stelt de NumberOfValues‑eigenschap in op het aantal elementen in de *numerator1*-array, die gelijk moet zijn aan het aantal elementen in de andere drie arrays. |

## Eigenschappen

| Naam | Beschrijving |
| --- | --- |
| [Encoder](../../aspose.drawing.imaging/encoderparameter/encoder/) { get; set; } | Haalt het Encoder-object op of stelt het in dat is gekoppeld aan dit EncoderParameter-object. Het Encoder-object omvat de wereldwijd unieke identifier (GUID) die de categorie (bijvoorbeeld Quality, ColorDepth of Compression) van de parameter die is opgeslagen in dit EncoderParameter-object specificeert. |
| [NumberOfValues](../../aspose.drawing.imaging/encoderparameter/numberofvalues/) { get; } | Haalt het aantal elementen op in de array met waarden die is opgeslagen in dit EncoderParameter-object. |

## Methoden

| Naam | Beschrijving |
| --- | --- |
| [Dispose](../../aspose.drawing.imaging/encoderparameter/dispose/)() | Vrijgeeft alle bronnen die door dit EncoderParameter-object worden gebruikt. |

### Zie ook

* namespace [Aspose.Drawing.Imaging](../../aspose.drawing.imaging/)
* assembly [Aspose.Drawing.Common](../../)


