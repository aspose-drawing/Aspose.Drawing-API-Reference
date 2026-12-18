---
title: "Classe EncoderParameter"
second_title: "Riferimento API di Aspose.Drawing per .NET"
description: "System.Drawing.Imaging.EncoderParameter classe. Utilizzato per passare un valore o un array di valori a un codificatore di immagini."
type: docs
weight: 690
url: /it/net/system.drawing.imaging/encoderparameter/
---
## EncoderParameter class

Utilizzato per passare un valore, o un array di valori, a un encoder di immagine.

```csharp
public sealed class EncoderParameter : IDisposable
```

## Costruttori

| Nome | Descrizione |
| --- | --- |
| [EncoderParameter](encoderparameter/#constructor)(Encoder, byte) | Inizializza una nuova istanza della classe `EncoderParameter` con l'oggetto Encoder specificato e un intero senza segno a 8 bit. Imposta la proprietà ValueType su ValueTypeByte e imposta la proprietà NumberOfValues su 1. |
| [EncoderParameter](encoderparameter/#constructor_2)(Encoder, byte[]) | Inizializza una nuova istanza della classe `EncoderParameter` con l'oggetto Encoder specificato e un array di interi senza segno a 8 bit. Imposta la proprietà ValueType su ValueTypeByte e imposta la proprietà NumberOfValues sul numero di elementi nell'array. |
| [EncoderParameter](encoderparameter/#constructor_11)(Encoder, long) | Inizializza una nuova istanza della classe `EncoderParameter` con l'oggetto Encoder specificato e un intero a 64 bit. Imposta la proprietà ValueType su ValueTypeLong (32 bit) e imposta la proprietà NumberOfValues su 1. |
| [EncoderParameter](encoderparameter/#constructor_13)(Encoder, long[]) | Inizializza una nuova istanza della classe `EncoderParameter` con l'oggetto Encoder specificato e un array di interi a 64 bit. Imposta la proprietà ValueType su ValueTypeLong (32 bit) e imposta la proprietà NumberOfValues sul numero di elementi nell'array. |
| [EncoderParameter](encoderparameter/#constructor_4)(Encoder, short) | Inizializza una nuova istanza della classe `EncoderParameter` con l'oggetto Encoder specificato e un intero a 16 bit. Imposta la proprietà ValueType su ValueTypeShort e imposta la proprietà NumberOfValues su 1. |
| [EncoderParameter](encoderparameter/#constructor_5)(Encoder, short[]) | Inizializza una nuova istanza della classe `EncoderParameter` con l'oggetto Encoder specificato e un array di interi a 16 bit. Imposta la proprietà ValueType su ValueTypeShort e imposta la proprietà NumberOfValues sul numero di elementi nell'array. |
| [EncoderParameter](encoderparameter/#constructor_15)(Encoder, string) | Inizializza una nuova istanza della classe `EncoderParameter` con l'oggetto Encoder specificato e una stringa di caratteri. La stringa viene convertita in una stringa ASCII terminata da null prima di essere memorizzata nell'oggetto EncoderParameter. Imposta la proprietà ValueType su ValueTypeAscii e imposta la proprietà NumberOfValues sulla lunghezza della stringa ASCII includendo il terminatore NULL. |
| [EncoderParameter](encoderparameter/#constructor_1)(Encoder, byte, bool) | Inizializza una nuova istanza della classe `EncoderParameter` con l'oggetto Encoder specificato e un valore a 8 bit. Imposta la proprietà ValueType su ValueTypeUndefined o ValueTypeByte e imposta la proprietà NumberOfValues su 1. |
| [EncoderParameter](encoderparameter/#constructor_3)(Encoder, byte[], bool) | Inizializza una nuova istanza della classe `EncoderParameter` con l'oggetto Encoder specificato e un array di byte. Imposta la proprietà ValueType su ValueTypeUndefined o ValueTypeByte e imposta la proprietà NumberOfValues sul numero di elementi nell'array. |
| [EncoderParameter](encoderparameter/#constructor_6)(Encoder, int, int) | Inizializza una nuova istanza della classe `EncoderParameter` con l'oggetto Encoder specificato e una coppia di interi a 32 bit. La coppia di interi rappresenta una frazione, il primo intero è il numeratore e il secondo è il denominatore. Imposta la proprietà ValueType su ValueTypeRational e imposta la proprietà NumberOfValues su 1. |
| [EncoderParameter](encoderparameter/#constructor_9)(Encoder, int[], int[]) | Inizializza una nuova istanza della classe `EncoderParameter` con l'oggetto Encoder specificato e due array di interi a 32 bit. I due array rappresentano un array di frazioni. Imposta la proprietà ValueType su ValueTypeRational e imposta la proprietà NumberOfValues sul numero di elementi nell'array *numerator*, che deve essere lo stesso del numero di elementi nell'array *denominator*. |
| [EncoderParameter](encoderparameter/#constructor_12)(Encoder, long, long) | Inizializza una nuova istanza della classe `EncoderParameter` con l'oggetto Encoder specificato e una coppia di interi a 64 bit. La coppia di interi rappresenta un intervallo di interi, il primo intero è il numero più piccolo dell'intervallo e il secondo intero è il numero più grande dell'intervallo. Imposta la proprietà ValueType su ValueTypeLongRange e imposta la proprietà NumberOfValues a 1. |
| [EncoderParameter](encoderparameter/#constructor_14)(Encoder, long[], long[]) | Inizializza una nuova istanza della classe `EncoderParameter` con l'oggetto Encoder specificato e due array di interi a 64 bit. I due array rappresentano un array di intervalli interi. Imposta la proprietà ValueType su ValueTypeLongRange e imposta la proprietà NumberOfValues sul numero di elementi nell'array *rangebegin*, che deve essere lo stesso del numero di elementi nell'array *rangeend*. |
| [EncoderParameter](encoderparameter/#constructor_7)(Encoder, int, int, int) | Inizializza una nuova istanza della classe `EncoderParameter` con l'oggetto Encoder specificato e tre interi che specificano il numero di valori, il tipo di dati dei valori e un puntatore ai valori memorizzati nell'oggetto EncoderParameter. |
| [EncoderParameter](encoderparameter/#constructor_8)(Encoder, int, int, int, int) | Inizializza una nuova istanza della classe `EncoderParameter` con l'oggetto Encoder specificato e quattro interi a 32 bit. I quattro interi rappresentano un intervallo di frazioni. I primi due interi rappresentano la frazione più piccola dell'intervallo, e i due interi rimanenti rappresentano la frazione più grande dell'intervallo. Imposta la proprietà ValueType su ValueTypeRationalRange e imposta la proprietà NumberOfValues a 1. |
| [EncoderParameter](encoderparameter/#constructor_10)(Encoder, int[], int[], int[], int[]) | Inizializza una nuova istanza della classe `EncoderParameter` con l'oggetto Encoder specificato e quattro array di interi a 32 bit. I quattro array rappresentano un array di intervalli razionali. Un intervallo razionale è l'insieme di tutte le frazioni da un valore frazionario minimo a un valore frazionario massimo. Imposta la proprietà ValueType su ValueTypeRationalRange e imposta la proprietà NumberOfValues sul numero di elementi nell'array *numerator1*, che deve essere lo stesso del numero di elementi negli altri tre array. |

## Proprietà

| Nome | Descrizione |
| --- | --- |
| [Encoder](../../system.drawing.imaging/encoderparameter/encoder/) { get; set; } | Ottiene o imposta l'oggetto Encoder associato a questo oggetto EncoderParameter. L'oggetto Encoder incapsula l'identificatore univoco globale (GUID) che specifica la categoria (ad esempio Quality, ColorDepth o Compression) del parametro memorizzato in questo oggetto EncoderParameter. |
| [NumberOfValues](../../system.drawing.imaging/encoderparameter/numberofvalues/) { get; } | Ottiene il numero di elementi nell'array di valori memorizzato in questo oggetto EncoderParameter. |

## Metodi

| Nome | Descrizione |
| --- | --- |
| [Dispose](../../system.drawing.imaging/encoderparameter/dispose/)() | Rilascia tutte le risorse utilizzate da questo oggetto EncoderParameter. |

### Vedi anche

* namespace [System.Drawing.Imaging](../../system.drawing.imaging/)
* assembly [Aspose.Drawing](../../)


