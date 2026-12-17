---
title: "Klasse EncoderParameter"
second_title: "Aspose.Drawing für .NET API-Referenz"
description: "Aspose.Drawing.Imaging.EncoderParameter Klasse. Wird verwendet, um einen Wert oder ein Array von Werten an einen Bild‑Encoder zu übergeben"
type: docs
weight: 670
url: /de/net/aspose.drawing.imaging/encoderparameter/
---
## EncoderParameter class

Wird verwendet, um einen Wert oder ein Array von Werten an einen Bild‑Encoder zu übergeben.

```csharp
public sealed class EncoderParameter : IDisposable
```

## Konstruktoren

| Name | Beschreibung |
| --- | --- |
| [EncoderParameter](encoderparameter/#constructor)(Encoder, byte) | Initialisiert eine neue Instanz der `EncoderParameter`‑Klasse mit dem angegebenen Encoder‑Objekt und einem unsigned 8‑Bit‑Integer. Setzt die Eigenschaft ValueType auf ValueTypeByte und setzt die Eigenschaft NumberOfValues auf 1. |
| [EncoderParameter](encoderparameter/#constructor_2)(Encoder, byte[]) | Initialisiert eine neue Instanz der `EncoderParameter`‑Klasse mit dem angegebenen Encoder‑Objekt und einem Array von unsigned 8‑Bit‑Integers. Setzt die Eigenschaft ValueType auf ValueTypeByte und setzt die Eigenschaft NumberOfValues auf die Anzahl der Elemente im Array. |
| [EncoderParameter](encoderparameter/#constructor_11)(Encoder, long) | Initialisiert eine neue Instanz der `EncoderParameter`‑Klasse mit dem angegebenen Encoder‑Objekt und einem 64‑Bit‑Integer. Setzt die Eigenschaft ValueType auf ValueTypeLong (32 Bit) und setzt die Eigenschaft NumberOfValues auf 1. |
| [EncoderParameter](encoderparameter/#constructor_13)(Encoder, long[]) | Initialisiert eine neue Instanz der `EncoderParameter`‑Klasse mit dem angegebenen Encoder‑Objekt und einem Array von 64‑Bit‑Integers. Setzt die Eigenschaft ValueType auf ValueTypeLong (32‑Bit) und setzt die Eigenschaft NumberOfValues auf die Anzahl der Elemente im Array. |
| [EncoderParameter](encoderparameter/#constructor_4)(Encoder, short) | Initialisiert eine neue Instanz der `EncoderParameter`‑Klasse mit dem angegebenen Encoder‑Objekt und einem 16‑Bit‑Integer. Setzt die Eigenschaft ValueType auf ValueTypeShort und setzt die Eigenschaft NumberOfValues auf 1. |
| [EncoderParameter](encoderparameter/#constructor_5)(Encoder, short[]) | Initialisiert eine neue Instanz der `EncoderParameter`‑Klasse mit dem angegebenen Encoder‑Objekt und einem Array von 16‑Bit‑Integers. Setzt die Eigenschaft ValueType auf ValueTypeShort und setzt die Eigenschaft NumberOfValues auf die Anzahl der Elemente im Array. |
| [EncoderParameter](encoderparameter/#constructor_15)(Encoder, string) | Initialisiert eine neue Instanz der `EncoderParameter`‑Klasse mit dem angegebenen Encoder‑Objekt und einer Zeichenkette. Die Zeichenkette wird in eine nullterminierte ASCII‑Zeichenkette konvertiert, bevor sie im EncoderParameter‑Objekt gespeichert wird. Setzt die Eigenschaft ValueType auf ValueTypeAscii und setzt die Eigenschaft NumberOfValues auf die Länge der ASCII‑Zeichenkette einschließlich des NULL‑Terminators. |
| [EncoderParameter](encoderparameter/#constructor_1)(Encoder, byte, bool) | Initialisiert eine neue Instanz der `EncoderParameter`‑Klasse mit dem angegebenen Encoder‑Objekt und einem 8‑Bit‑Wert. Setzt die Eigenschaft ValueType auf ValueTypeUndefined oder ValueTypeByte und setzt die Eigenschaft NumberOfValues auf 1. |
| [EncoderParameter](encoderparameter/#constructor_3)(Encoder, byte[], bool) | Initialisiert eine neue Instanz der `EncoderParameter`-Klasse mit dem angegebenen Encoder-Objekt und einem Byte-Array. Setzt die Eigenschaft ValueType auf ValueTypeUndefined oder ValueTypeByte und setzt die Eigenschaft NumberOfValues auf die Anzahl der Elemente im Array. |
| [EncoderParameter](encoderparameter/#constructor_6)(Encoder, int, int) | Initialisiert eine neue Instanz der `EncoderParameter`-Klasse mit dem angegebenen Encoder-Objekt und einem Paar 32‑Bit‑Integer. Das Paar Integer stellt einen Bruch dar, wobei der erste Integer der Zähler und der zweite Integer der Nenner ist. Setzt die Eigenschaft ValueType auf ValueTypeRational und setzt die Eigenschaft NumberOfValues auf 1. |
| [EncoderParameter](encoderparameter/#constructor_9)(Encoder, int[], int[]) | Initialisiert eine neue Instanz der `EncoderParameter`-Klasse mit dem angegebenen Encoder-Objekt und zwei Arrays von 32‑Bit‑Integern. Die beiden Arrays stellen ein Array von Brüchen dar. Setzt die Eigenschaft ValueType auf ValueTypeRational und setzt die Eigenschaft NumberOfValues auf die Anzahl der Elemente im *numerator*-Array, das dieselbe Anzahl von Elementen wie das *denominator*-Array haben muss. |
| [EncoderParameter](encoderparameter/#constructor_12)(Encoder, long, long) | Initialisiert eine neue Instanz der `EncoderParameter`-Klasse mit dem angegebenen Encoder-Objekt und einem Paar 64‑Bit‑Integer. Das Paar Integer stellt einen Ganzzahlbereich dar, wobei der erste Integer die kleinste Zahl im Bereich und der zweite Integer die größte Zahl im Bereich ist. Setzt die Eigenschaft ValueType auf ValueTypeLongRange und setzt die Eigenschaft NumberOfValues auf 1. |
| [EncoderParameter](encoderparameter/#constructor_14)(Encoder, long[], long[]) | Initialisiert eine neue Instanz der `EncoderParameter`-Klasse mit dem angegebenen Encoder-Objekt und zwei Arrays von 64‑Bit‑Integern. Die beiden Arrays stellen ein Array von Ganzzahlbereichen dar. Setzt die Eigenschaft ValueType auf ValueTypeLongRange und setzt die Eigenschaft NumberOfValues auf die Anzahl der Elemente im *rangebegin*-Array, das dieselbe Anzahl von Elementen wie das *rangeend*-Array haben muss. |
| [EncoderParameter](encoderparameter/#constructor_7)(Encoder, int, int, int) | Initialisiert eine neue Instanz der `EncoderParameter`-Klasse mit dem angegebenen Encoder-Objekt und drei Integern, die die Anzahl der Werte, den Datentyp der Werte und einen Zeiger auf die im EncoderParameter-Objekt gespeicherten Werte angeben. |
| [EncoderParameter](encoderparameter/#constructor_8)(Encoder, int, int, int, int) | Initialisiert eine neue Instanz der `EncoderParameter`-Klasse mit dem angegebenen Encoder-Objekt und vier 32‑Bit‑Integern. Die vier Integer stellen einen Bruchbereich dar. Die ersten beiden Integer repräsentieren den kleinsten Bruch im Bereich, die restlichen beiden Integer den größten Bruch im Bereich. Setzt die Eigenschaft ValueType auf ValueTypeRationalRange und setzt die Eigenschaft NumberOfValues auf 1. |
| [EncoderParameter](encoderparameter/#constructor_10)(Encoder, int[], int[], int[], int[]) | Initialisiert eine neue Instanz der `EncoderParameter`-Klasse mit dem angegebenen Encoder-Objekt und vier Arrays von 32‑Bit‑Integern. Die vier Arrays stellen ein Array rationaler Bereiche dar. Ein rationaler Bereich ist die Menge aller Brüche von einem minimalen Bruchwert bis zu einem maximalen Bruchwert. Setzt die Eigenschaft ValueType auf ValueTypeRationalRange und setzt die Eigenschaft NumberOfValues auf die Anzahl der Elemente im *numerator1*-Array, das dieselbe Anzahl von Elementen wie die anderen drei Arrays haben muss. |

## Eigenschaften

| Name | Beschreibung |
| --- | --- |
| [Encoder](../../aspose.drawing.imaging/encoderparameter/encoder/) { get; set; } | Liest oder setzt das Encoder-Objekt, das mit diesem EncoderParameter-Objekt verknüpft ist. Das Encoder-Objekt kapselt die global eindeutige Kennung (GUID), die die Kategorie (z. B. Qualität, Farbtiefe oder Kompression) des in diesem EncoderParameter-Objekt gespeicherten Parameters angibt. |
| [NumberOfValues](../../aspose.drawing.imaging/encoderparameter/numberofvalues/) { get; } | Liest die Anzahl der Elemente im Werte‑Array, das in diesem EncoderParameter‑Objekt gespeichert ist. |

## Methoden

| Name | Beschreibung |
| --- | --- |
| [Dispose](../../aspose.drawing.imaging/encoderparameter/dispose/)() | Gibt alle von diesem EncoderParameter‑Objekt verwendeten Ressourcen frei. |

### Siehe auch

* namespace [Aspose.Drawing.Imaging](../../aspose.drawing.imaging/)
* assembly [Aspose.Drawing.Common](../../)


