---
title: "Klass EncoderParameter"
second_title: "Aspose.Drawing för .NET API-referens"
description: "Aspose.Drawing.Imaging.EncoderParameter class. Används för att skicka ett värde eller en array av värden till en bildkodare"
type: docs
weight: 670
url: /sv/net/aspose.drawing.imaging/encoderparameter/
---
## EncoderParameter class

Används för att skicka ett värde, eller en array av värden, till en bildkodare.

```csharp
public sealed class EncoderParameter : IDisposable
```

## Konstruktörer

| Namn | Beskrivning |
| --- | --- |
| [EncoderParameter](encoderparameter/#constructor)(Encoder, byte) | Initierar en ny instans av klassen `EncoderParameter` med det angivna Encoder-objektet och en osignerad 8-bitars heltal. Sätter egenskapen ValueType till ValueTypeByte och sätter egenskapen NumberOfValues till 1. |
| [EncoderParameter](encoderparameter/#constructor_2)(Encoder, byte[]) | Initierar en ny instans av `EncoderParameter`-klassen med det angivna Encoder-objektet och en matris av osignerade 8‑bitars heltal. Sätter egenskapen ValueType till ValueTypeByte och sätter egenskapen NumberOfValues till antalet element i matrisen. |
| [EncoderParameter](encoderparameter/#constructor_11)(Encoder, long) | Initierar en ny instans av `EncoderParameter`-klassen med det angivna Encoder-objektet och ett 64‑bitars heltal. Sätter egenskapen ValueType till ValueTypeLong (32 bitar) och sätter egenskapen NumberOfValues till 1. |
| [EncoderParameter](encoderparameter/#constructor_13)(Encoder, long[]) | Initierar en ny instans av `EncoderParameter`-klassen med det angivna Encoder-objektet och en matris av 64‑bitars heltal. Sätter egenskapen ValueType till ValueTypeLong (32‑bit) och sätter egenskapen NumberOfValues till antalet element i matrisen. |
| [EncoderParameter](encoderparameter/#constructor_4)(Encoder, short) | Initierar en ny instans av `EncoderParameter`-klassen med det angivna Encoder-objektet och ett 16‑bitars heltal. Sätter egenskapen ValueType till ValueTypeShort och sätter egenskapen NumberOfValues till 1. |
| [EncoderParameter](encoderparameter/#constructor_5)(Encoder, short[]) | Initierar en ny instans av `EncoderParameter`-klassen med det angivna Encoder-objektet och en matris av 16‑bitars heltal. Sätter egenskapen ValueType till ValueTypeShort och sätter egenskapen NumberOfValues till antalet element i matrisen. |
| [EncoderParameter](encoderparameter/#constructor_15)(Encoder, string) | Initierar en ny instans av `EncoderParameter`-klassen med det angivna Encoder-objektet och en teckensträng. Strängen konverteras till en null‑terminerad ASCII‑sträng innan den lagras i EncoderParameter-objektet. Sätter egenskapen ValueType till ValueTypeAscii och sätter egenskapen NumberOfValues till längden på ASCII‑strängen inklusive NULL‑terminatorn. |
| [EncoderParameter](encoderparameter/#constructor_1)(Encoder, byte, bool) | Initierar en ny instans av `EncoderParameter`-klassen med det angivna Encoder-objektet och ett 8‑bitars värde. Sätter egenskapen ValueType till ValueTypeUndefined eller ValueTypeByte och sätter egenskapen NumberOfValues till 1. |
| [EncoderParameter](encoderparameter/#constructor_3)(Encoder, byte[], bool) | Initierar en ny instans av `EncoderParameter`-klassen med det angivna Encoder-objektet och en matris av byte. Sätter egenskapen ValueType till ValueTypeUndefined eller ValueTypeByte och sätter egenskapen NumberOfValues till antalet element i matrisen. |
| [EncoderParameter](encoderparameter/#constructor_6)(Encoder, int, int) | Initierar en ny instans av `EncoderParameter`-klassen med det angivna Encoder-objektet och ett par 32‑bitars heltal. Parets heltal representerar en bråkdel, där det första heltalet är täljaren och det andra heltalet är nämnaren. Sätter egenskapen ValueType till ValueTypeRational och sätter egenskapen NumberOfValues till 1. |
| [EncoderParameter](encoderparameter/#constructor_9)(Encoder, int[], int[]) | Initierar en ny instans av `EncoderParameter`-klassen med det angivna Encoder-objektet och två matriser av 32‑bitars heltal. De två matriserna representerar en matris av bråktal. Sätter egenskapen ValueType till ValueTypeRational och sätter egenskapen NumberOfValues till antalet element i *täljare*-matrisen, som måste vara samma som antalet element i *nämnare*-matrisen. |
| [EncoderParameter](encoderparameter/#constructor_12)(Encoder, long, long) | Initierar en ny instans av `EncoderParameter`-klassen med det angivna Encoder-objektet och ett par 64‑bitars heltal. Parets heltal representerar ett intervall av heltal, där det första heltalet är det minsta talet i intervallet och det andra heltalet är det största talet i intervallet. Sätter egenskapen ValueType till ValueTypeLongRange och sätter egenskapen NumberOfValues till 1. |
| [EncoderParameter](encoderparameter/#constructor_14)(Encoder, long[], long[]) | Initierar en ny instans av klassen `EncoderParameter` med det angivna Encoder-objektet och två arrayer av 64-bitars heltal. De två arrayerna representerar ett heltalsintervall. Sätter egenskapen ValueType till ValueTypeLongRange och sätter egenskapen NumberOfValues till antalet element i *rangebegin*-arrayen, som måste vara samma som antalet element i *rangeend*-arrayen. |
| [EncoderParameter](encoderparameter/#constructor_7)(Encoder, int, int, int) | Initierar en ny instans av klassen `EncoderParameter` med det angivna Encoder-objektet och tre heltal som specificerar antalet värden, datatypen för värdena och en pekare till värdena som lagras i EncoderParameter-objektet. |
| [EncoderParameter](encoderparameter/#constructor_8)(Encoder, int, int, int, int) | Initierar en ny instans av klassen `EncoderParameter` med det angivna Encoder-objektet och fyra 32-bitars heltal. De fyra heltalen representerar ett intervall av bråktal. De två första heltalen representerar den minsta bråkdelen i intervallet, och de återstående två heltalen representerar den största bråkdelen i intervallet. Sätter egenskapen ValueType till ValueTypeRationalRange och sätter egenskapen NumberOfValues till 1. |
| [EncoderParameter](encoderparameter/#constructor_10)(Encoder, int[], int[], int[], int[]) | Initierar en ny instans av klassen `EncoderParameter` med det angivna Encoder-objektet och fyra arrayer av 32-bitars heltal. De fyra arrayerna representerar en samling rationella intervall. Ett rationellt intervall är mängden av alla bråktal från ett minimalt bråkvärde till ett maximalt bråkvärde. Sätter egenskapen ValueType till ValueTypeRationalRange och sätter egenskapen NumberOfValues till antalet element i *numerator1*-arrayen, som måste vara samma som antalet element i de andra tre arrayerna. |

## Egenskaper

| Namn | Beskrivning |
| --- | --- |
| [Encoder](../../aspose.drawing.imaging/encoderparameter/encoder/) { get; set; } | Hämtar eller anger Encoder-objektet som är associerat med detta EncoderParameter-objekt. Encoder-objektet kapslar in den globalt unika identifieraren (GUID) som specificerar kategorin (t.ex. Quality, ColorDepth eller Compression) för parametern som lagras i detta EncoderParameter-objekt. |
| [NumberOfValues](../../aspose.drawing.imaging/encoderparameter/numberofvalues/) { get; } | Hämtar antalet element i värdearrayen som lagras i detta EncoderParameter-objekt. |

## Metoder

| Namn | Beskrivning |
| --- | --- |
| [Dispose](../../aspose.drawing.imaging/encoderparameter/dispose/)() | Frigör alla resurser som används av detta EncoderParameter-objekt. |

### Se även

* namespace [Aspose.Drawing.Imaging](../../aspose.drawing.imaging/)
* assembly [Aspose.Drawing.Common](../../)


