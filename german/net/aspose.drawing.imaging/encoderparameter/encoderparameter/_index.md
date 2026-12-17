---
title: "EncoderParameter.EncoderParameter"
second_title: "Aspose.Drawing für .NET API-Referenz"
description: "EncoderParameter‑Konstruktor. Initialisiert eine neue Instanz der EncoderParameter‑Klasse mit dem angegebenen Encoder‑Objekt und einem vorzeichenlosen 8‑Bit‑Integer. Setzt die ValueType‑Eigenschaft auf ValueTypeByte und die NumberOfValues‑Eigenschaft auf 1."
type: docs
weight: 10
url: /de/net/aspose.drawing.imaging/encoderparameter/encoderparameter/
---
## EncoderParameter(Encoder, byte) {#constructor}

Initialisiert eine neue Instanz der [`EncoderParameter`](../)-Klasse mit dem angegebenen Encoder‑Objekt und einem vorzeichenlosen 8‑Bit‑Integer. Setzt die ValueType‑Eigenschaft auf ValueTypeByte und die NumberOfValues‑Eigenschaft auf 1.

```csharp
public EncoderParameter(Encoder encoder, byte value)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Encoder | Encoder | Ein Encoder‑Objekt, das den global eindeutigen Bezeichner der Parameterkategorie kapselt. |
| Wert | Byte | Ein vorzeichenloser 8‑Bit‑Integer, der den im EncoderParameter‑Objekt gespeicherten Wert angibt. |

### Siehe auch

* class [Encoder](../../encoder/)
* class [EncoderParameter](../)
* namespace [Aspose.Drawing.Imaging](../../encoderparameter/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EncoderParameter(Encoder, byte, bool) {#constructor_1}

Initialisiert eine neue Instanz der [`EncoderParameter`](../)-Klasse mit dem angegebenen Encoder‑Objekt und einem 8‑Bit‑Wert. Setzt die ValueType‑Eigenschaft auf ValueTypeUndefined oder ValueTypeByte und die NumberOfValues‑Eigenschaft auf 1.

```csharp
public EncoderParameter(Encoder encoder, byte value, bool undefined)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Encoder | Encoder | Ein Encoder‑Objekt, das den global eindeutigen Bezeichner der Parameterkategorie kapselt. |
| Wert | Byte | Ein Byte, das den im EncoderParameter‑Objekt gespeicherten Wert angibt. |
| undefiniert | Boolean | Wenn true, wird die ValueType‑Eigenschaft auf ValueTypeUndefined gesetzt; andernfalls wird die ValueType‑Eigenschaft auf ValueTypeByte gesetzt. |

### Siehe auch

* class [Encoder](../../encoder/)
* class [EncoderParameter](../)
* namespace [Aspose.Drawing.Imaging](../../encoderparameter/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EncoderParameter(Encoder, short) {#constructor_4}

Initialisiert eine neue Instanz der [`EncoderParameter`](../)-Klasse mit dem angegebenen Encoder‑Objekt und einem 16‑Bit‑Integer. Setzt die ValueType‑Eigenschaft auf ValueTypeShort und die NumberOfValues‑Eigenschaft auf 1.

```csharp
public EncoderParameter(Encoder encoder, short value)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Encoder | Encoder | Ein Encoder‑Objekt, das den global eindeutigen Bezeichner der Parameterkategorie kapselt. |
| Wert | Int16 | Ein 16‑Bit‑Integer, der den im EncoderParameter‑Objekt gespeicherten Wert angibt. Muss nicht negativ sein. |

### Siehe auch

* class [Encoder](../../encoder/)
* class [EncoderParameter](../)
* namespace [Aspose.Drawing.Imaging](../../encoderparameter/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EncoderParameter(Encoder, long) {#constructor_11}

Initialisiert eine neue Instanz der [`EncoderParameter`](../)-Klasse mit dem angegebenen Encoder‑Objekt und einem 64‑Bit‑Integer. Setzt die Eigenschaft ValueType auf ValueTypeLong (32 Bit) und die Eigenschaft NumberOfValues auf 1.

```csharp
public EncoderParameter(Encoder encoder, long value)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Encoder | Encoder | Ein Encoder‑Objekt, das den global eindeutigen Bezeichner der Parameterkategorie kapselt. |
| Wert | Int64 | Ein 64‑Bit‑Integer, der den im EncoderParameter‑Objekt gespeicherten Wert angibt. Muss nicht negativ sein. Dieser Parameter wird vor der Speicherung im EncoderParameter‑Objekt in einen 32‑Bit‑Integer konvertiert. |

### Siehe auch

* class [Encoder](../../encoder/)
* class [EncoderParameter](../)
* namespace [Aspose.Drawing.Imaging](../../encoderparameter/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EncoderParameter(Encoder, int, int) {#constructor_6}

Initialisiert eine neue Instanz der [`EncoderParameter`](../)-Klasse mit dem angegebenen Encoder‑Objekt und einem Paar von 32‑Bit‑Integers. Das Zahlenpaar stellt einen Bruch dar, wobei der erste Integer der Zähler und der zweite Integer der Nenner ist. Setzt die Eigenschaft ValueType auf ValueTypeRational und die Eigenschaft NumberOfValues auf 1.

```csharp
public EncoderParameter(Encoder encoder, int numerator, int denominator)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Encoder | Encoder | Ein Encoder‑Objekt, das den global eindeutigen Bezeichner der Parameterkategorie kapselt. |
| numerator | Int32 | Ein 32‑Bit‑Integer, der den Zähler eines Bruchs darstellt. Muss nicht negativ sein. |
| denominator | Int32 | Ein 32‑Bit‑Integer, der den Nenner eines Bruchs darstellt. Muss nicht negativ sein. |

### Siehe auch

* class [Encoder](../../encoder/)
* class [EncoderParameter](../)
* namespace [Aspose.Drawing.Imaging](../../encoderparameter/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EncoderParameter(Encoder, long, long) {#constructor_12}

Initialisiert eine neue Instanz der [`EncoderParameter`](../)-Klasse mit dem angegebenen Encoder‑Objekt und einem Paar von 64‑Bit‑Integers. Das Zahlenpaar stellt einen Bereich von Integers dar, wobei der erste Integer die kleinste Zahl im Bereich und der zweite Integer die größte Zahl im Bereich ist. Setzt die Eigenschaft ValueType auf ValueTypeLongRange und die Eigenschaft NumberOfValues auf 1.

```csharp
public EncoderParameter(Encoder encoder, long rangebegin, long rangeend)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Encoder | Encoder | Ein Encoder‑Objekt, das den global eindeutigen Bezeichner der Parameterkategorie kapselt. |
| rangebegin | Int64 | Ein 64‑Bit‑Integer, der die kleinste Zahl in einem Integer‑Bereich darstellt. Muss nicht negativ sein. Dieser Parameter wird vor der Speicherung im EncoderParameter‑Objekt in einen 32‑Bit‑Integer konvertiert. |
| rangeend | Int64 | Ein 64‑Bit‑Integer, der die größte Zahl in einem Integer‑Bereich darstellt. Muss nicht negativ sein. Dieser Parameter wird vor der Speicherung im EncoderParameter‑Objekt in einen 32‑Bit‑Integer konvertiert. |

### Siehe auch

* class [Encoder](../../encoder/)
* class [EncoderParameter](../)
* namespace [Aspose.Drawing.Imaging](../../encoderparameter/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EncoderParameter(Encoder, int, int, int, int) {#constructor_8}

Initialisiert eine neue Instanz der [`EncoderParameter`](../)-Klasse mit dem angegebenen Encoder‑Objekt und vier 32‑Bit‑Integers. Die vier Integers stellen einen Bereich von Brüchen dar. Die ersten beiden Integers repräsentieren den kleinsten Bruch im Bereich, die restlichen beiden Integers den größten Bruch im Bereich. Setzt die Eigenschaft ValueType auf ValueTypeRationalRange und die Eigenschaft NumberOfValues auf 1.

```csharp
public EncoderParameter(Encoder encoder, int numerator1, int demoninator1, int numerator2, 
    int demoninator2)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Encoder | Encoder | Ein Encoder‑Objekt, das den global eindeutigen Bezeichner der Parameterkategorie kapselt. |
| numerator1 | Int32 | Ein 32‑Bit‑Integer, der den Zähler des kleinsten Bruchs im Bereich darstellt. Muss nicht negativ sein. |
| demoninator1 | Int32 | Ein 32‑Bit‑Integer, der den Nenner des kleinsten Bruchs im Bereich darstellt. Muss nicht negativ sein. |
| numerator2 | Int32 | Ein 32‑Bit‑Integer, der den Zähler des größten Bruchs im Bereich darstellt. Muss nicht negativ sein. |
| demoninator2 | Int32 | Ein 32‑Bit‑Integer, der den Nenner des größten Bruchs im Bereich darstellt. Muss nicht negativ sein. |

### Siehe auch

* class [Encoder](../../encoder/)
* class [EncoderParameter](../)
* namespace [Aspose.Drawing.Imaging](../../encoderparameter/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EncoderParameter(Encoder, string) {#constructor_15}

Initialisiert eine neue Instanz der [`EncoderParameter`](../)-Klasse mit dem angegebenen Encoder-Objekt und einer Zeichenkette. Die Zeichenkette wird in eine nullterminierte ASCII-Zeichenkette konvertiert, bevor sie im EncoderParameter-Objekt gespeichert wird. Setzt die Eigenschaft ValueType auf ValueTypeAscii und setzt die Eigenschaft NumberOfValues auf die Länge der ASCII-Zeichenkette einschließlich des NULL‑Terminators.

```csharp
public EncoderParameter(Encoder encoder, string value)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Encoder | Encoder | Ein Encoder‑Objekt, das den global eindeutigen Bezeichner der Parameterkategorie kapselt. |
| Wert | String | Eine Zeichenkette, die den im EncoderParameter-Objekt gespeicherten Wert angibt. |

### Siehe auch

* class [Encoder](../../encoder/)
* class [EncoderParameter](../)
* namespace [Aspose.Drawing.Imaging](../../encoderparameter/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EncoderParameter(Encoder, byte[]) {#constructor_2}

Initialisiert eine neue Instanz der [`EncoderParameter`](../)-Klasse mit dem angegebenen Encoder-Objekt und einem Array von vorzeichenlosen 8‑Bit‑Ganzzahlen. Setzt die Eigenschaft ValueType auf ValueTypeByte und setzt die Eigenschaft NumberOfValues auf die Anzahl der Elemente im Array.

```csharp
public EncoderParameter(Encoder encoder, byte[] value)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Encoder | Encoder | Ein Encoder‑Objekt, das den global eindeutigen Bezeichner der Parameterkategorie kapselt. |
| Wert | Byte[] | Ein Array von vorzeichenlosen 8‑Bit‑Ganzzahlen, das die im EncoderParameter-Objekt gespeicherten Werte angibt. |

### Siehe auch

* class [Encoder](../../encoder/)
* class [EncoderParameter](../)
* namespace [Aspose.Drawing.Imaging](../../encoderparameter/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EncoderParameter(Encoder, byte[], bool) {#constructor_3}

Initialisiert eine neue Instanz der [`EncoderParameter`](../)-Klasse mit dem angegebenen Encoder-Objekt und einem Array von Bytes. Setzt die Eigenschaft ValueType auf ValueTypeUndefined oder ValueTypeByte und setzt die Eigenschaft NumberOfValues auf die Anzahl der Elemente im Array.

```csharp
public EncoderParameter(Encoder encoder, byte[] value, bool undefined)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Encoder | Encoder | Ein Encoder‑Objekt, das den global eindeutigen Bezeichner der Parameterkategorie kapselt. |
| Wert | Byte[] | Ein Array von Bytes, das die im EncoderParameter-Objekt gespeicherten Werte angibt. |
| undefiniert | Boolean | Wenn true, wird die ValueType‑Eigenschaft auf ValueTypeUndefined gesetzt; andernfalls wird die ValueType‑Eigenschaft auf ValueTypeByte gesetzt. |

### Siehe auch

* class [Encoder](../../encoder/)
* class [EncoderParameter](../)
* namespace [Aspose.Drawing.Imaging](../../encoderparameter/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EncoderParameter(Encoder, short[]) {#constructor_5}

Initialisiert eine neue Instanz der [`EncoderParameter`](../)-Klasse mit dem angegebenen Encoder-Objekt und einem Array von 16‑Bit‑Ganzzahlen. Setzt die Eigenschaft ValueType auf ValueTypeShort und setzt die Eigenschaft NumberOfValues auf die Anzahl der Elemente im Array.

```csharp
public EncoderParameter(Encoder encoder, short[] value)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Encoder | Encoder | Ein Encoder‑Objekt, das den global eindeutigen Bezeichner der Parameterkategorie kapselt. |
| Wert | Int16[] | Ein Array von 16‑Bit‑Ganzzahlen, das die im EncoderParameter-Objekt gespeicherten Werte angibt. Die Ganzzahlen im Array müssen nichtnegativ sein. |

### Siehe auch

* class [Encoder](../../encoder/)
* class [EncoderParameter](../)
* namespace [Aspose.Drawing.Imaging](../../encoderparameter/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EncoderParameter(Encoder, long[]) {#constructor_13}

Initialisiert eine neue Instanz der [`EncoderParameter`](../)-Klasse mit dem angegebenen Encoder-Objekt und einem Array von 64‑Bit‑Ganzzahlen. Setzt die Eigenschaft ValueType auf ValueTypeLong (32‑Bit) und setzt die Eigenschaft NumberOfValues auf die Anzahl der Elemente im Array.

```csharp
public EncoderParameter(Encoder encoder, long[] value)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Encoder | Encoder | Ein Encoder‑Objekt, das den global eindeutigen Bezeichner der Parameterkategorie kapselt. |
| Wert | Int64[] | Ein Array von 64‑Bit‑Ganzzahlen, das die im EncoderParameter-Objekt gespeicherten Werte angibt. Die Ganzzahlen im Array müssen nichtnegativ sein. Die 64‑Bit‑Ganzzahlen werden vor dem Speichern im EncoderParameter-Objekt in 32‑Bit‑Ganzzahlen konvertiert. |

### Siehe auch

* class [Encoder](../../encoder/)
* class [EncoderParameter](../)
* namespace [Aspose.Drawing.Imaging](../../encoderparameter/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EncoderParameter(Encoder, int[], int[]) {#constructor_9}

Initialisiert eine neue Instanz der [`EncoderParameter`](../)-Klasse mit dem angegebenen Encoder-Objekt und zwei Arrays von 32‑Bit‑Ganzzahlen. Die beiden Arrays stellen ein Array von Brüchen dar. Setzt die Eigenschaft ValueType auf ValueTypeRational und setzt die Eigenschaft NumberOfValues auf die Anzahl der Elemente im *Zähler*-Array, das dieselbe Anzahl an Elementen wie das *Nenner*-Array haben muss.

```csharp
public EncoderParameter(Encoder encoder, int[] numerator, int[] denominator)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Encoder | Encoder | Ein Encoder‑Objekt, das den global eindeutigen Bezeichner der Parameterkategorie kapselt. |
| numerator | Int32[] | Ein Array von 32‑Bit‑Ganzzahlen, das die Zähler der Brüche angibt. Die Ganzzahlen im Array müssen nichtnegativ sein. |
| denominator | Int32[] | Ein Array von 32‑Bit‑Ganzzahlen, das die Nenner der Brüche angibt. Die Ganzzahlen im Array müssen nichtnegativ sein. Ein Nenner an einem bestimmten Index wird mit dem Zähler desselben Indexes gepaart. |

### Siehe auch

* class [Encoder](../../encoder/)
* class [EncoderParameter](../)
* namespace [Aspose.Drawing.Imaging](../../encoderparameter/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EncoderParameter(Encoder, long[], long[]) {#constructor_14}

Initialisiert eine neue Instanz der [`EncoderParameter`](../)-Klasse mit dem angegebenen Encoder-Objekt und zwei Arrays von 64‑Bit‑Ganzzahlen. Die beiden Arrays stellen einen Ganzzahl‑Bereichs‑Array dar. Setzt die Eigenschaft ValueType auf ValueTypeLongRange und setzt die Eigenschaft NumberOfValues auf die Anzahl der Elemente im *rangebegin*-Array, das dieselbe Anzahl an Elementen wie das *rangeend*-Array haben muss.

```csharp
public EncoderParameter(Encoder encoder, long[] rangebegin, long[] rangeend)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Encoder | Encoder | Ein Encoder‑Objekt, das den global eindeutigen Bezeichner der Parameterkategorie kapselt. |
| rangebegin | Int64[] | Ein Array von 64‑Bit‑Ganzzahlen, das die Minimalwerte für die Ganzzahlbereiche angibt. Die Ganzzahlen im Array müssen nicht negativ sein. Die 64‑Bit‑Ganzzahlen werden in 32‑Bit‑Ganzzahlen konvertiert, bevor sie im EncoderParameter‑Objekt gespeichert werden. |
| rangeend | Int64[] | Ein Array von 64‑Bit‑Ganzzahlen, das die Maximalwerte für die Ganzzahlbereiche angibt. Die Ganzzahlen im Array müssen nicht negativ sein. Die 64‑Bit‑Ganzzahlen werden in 32‑Bit‑Ganzzahlen konvertiert, bevor sie im EncoderParameters‑Objekt gespeichert werden. Ein Maximalwert eines bestimmten Index wird mit dem Minimalwert desselben Indexes gepaart. |

### Siehe auch

* class [Encoder](../../encoder/)
* class [EncoderParameter](../)
* namespace [Aspose.Drawing.Imaging](../../encoderparameter/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EncoderParameter(Encoder, int[], int[], int[], int[]) {#constructor_10}

Initialisiert eine neue Instanz der [`EncoderParameter`](../)-Klasse mit dem angegebenen Encoder-Objekt und vier Arrays von 32‑Bit‑Ganzzahlen. Die vier Arrays stellen einen rationalen Bereichs‑Array dar. Ein rationaler Bereich ist die Menge aller Brüche von einem minimalen Bruchwert bis zu einem maximalen Bruchwert. Setzt die Eigenschaft ValueType auf ValueTypeRationalRange und setzt die Eigenschaft NumberOfValues auf die Anzahl der Elemente im *numerator1*-Array, das dieselbe Anzahl an Elementen wie die anderen drei Arrays haben muss.

```csharp
public EncoderParameter(Encoder encoder, int[] numerator1, int[] denominator1, int[] numerator2, 
    int[] denominator2)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Encoder | Encoder | Ein Encoder‑Objekt, das den global eindeutigen Bezeichner der Parameterkategorie kapselt. |
| numerator1 | Int32[] | Ein Array von 32‑Bit‑Ganzzahlen, das die Zähler der Minimalwerte für die Bereiche angibt. Die Ganzzahlen im Array müssen nicht negativ sein. |
| denominator1 | Int32[] | Ein Array von 32‑Bit‑Ganzzahlen, das die Nenner der Minimalwerte für die Bereiche angibt. Die Ganzzahlen im Array müssen nicht negativ sein. |
| numerator2 | Int32[] | Ein Array von 32‑Bit‑Ganzzahlen, das die Zähler der Maximalwerte für die Bereiche angibt. Die Ganzzahlen im Array müssen nicht negativ sein. |
| denominator2 | Int32[] | Ein Array von 32‑Bit‑Ganzzahlen, das die Nenner der Maximalwerte für die Bereiche angibt. Die Ganzzahlen im Array müssen nicht negativ sein. |

### Siehe auch

* class [Encoder](../../encoder/)
* class [EncoderParameter](../)
* namespace [Aspose.Drawing.Imaging](../../encoderparameter/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EncoderParameter(Encoder, int, int, int) {#constructor_7}

Initialisiert eine neue Instanz der [`EncoderParameter`](../)-Klasse mit dem angegebenen Encoder-Objekt und drei Ganzzahlen, die die Anzahl der Werte, den Datentyp der Werte und einen Zeiger auf die im EncoderParameter‑Objekt gespeicherten Werte angeben.

```csharp
public EncoderParameter(Encoder encoder, int numberOfValues, int type, int value)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Encoder | Encoder | Ein Encoder‑Objekt, das den global eindeutigen Bezeichner der Parameterkategorie kapselt. |
| numberOfValues | Int32 | Eine Ganzzahl, die die im EncoderParameter‑Objekt gespeicherten Werteanzahl angibt. Die Eigenschaft NumberOfValues wird auf diesen Wert gesetzt. |
| Typ | Int32 | Ein Mitglied der Aufzählung EncoderParameterValueType, das den Datentyp der im EncoderParameter‑Objekt gespeicherten Werte angibt. Die Eigenschaften Type und ValueType werden auf diesen Wert gesetzt. |
| Wert | Int32 | Ein Zeiger auf ein Array von Werten des Typs, der durch den *type*-Parameter angegeben wird. |

### Siehe auch

* class [Encoder](../../encoder/)
* class [EncoderParameter](../)
* namespace [Aspose.Drawing.Imaging](../../encoderparameter/)
* assembly [Aspose.Drawing.Common](../../../)


