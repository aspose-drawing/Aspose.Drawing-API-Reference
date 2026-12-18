---
title: "EncoderParameter.EncoderParameter"
second_title: "Aspose.Drawing voor .NET API-referentie"
description: "EncoderParameter constructor. Initialiseert een nieuw exemplaar van de EncoderParameter‑klasse met het opgegeven Encoder‑object en één ongetekende 8‑bit integer. Stelt de ValueType‑eigenschap in op ValueTypeByte en stelt de NumberOfValues‑eigenschap in op 1"
type: docs
weight: 10
url: /nl/net/aspose.drawing.imaging/encoderparameter/encoderparameter/
---
## EncoderParameter(Encoder, byte) {#constructor}

Initialiseert een nieuw exemplaar van de [`EncoderParameter`](../)‑klasse met het opgegeven Encoder‑object en één ongetekende 8‑bit integer. Stelt de ValueType‑eigenschap in op ValueTypeByte, en stelt de NumberOfValues‑eigenschap in op 1.

```csharp
public EncoderParameter(Encoder encoder, byte value)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| encoder | Encoder | Een Encoder‑object dat de wereldwijd unieke identifier van de parametercategorie omvat. |
| value | Byte | Een 8‑bit ongetekende integer die de waarde specificeert die is opgeslagen in het EncoderParameter‑object. |

### Zie ook

* class [Encoder](../../encoder/)
* class [EncoderParameter](../)
* namespace [Aspose.Drawing.Imaging](../../encoderparameter/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EncoderParameter(Encoder, byte, bool) {#constructor_1}

Initialiseert een nieuw exemplaar van de [`EncoderParameter`](../)‑klasse met het opgegeven Encoder‑object en één 8‑bit waarde. Stelt de ValueType‑eigenschap in op ValueTypeUndefined of ValueTypeByte, en stelt de NumberOfValues‑eigenschap in op 1.

```csharp
public EncoderParameter(Encoder encoder, byte value, bool undefined)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| encoder | Encoder | Een Encoder‑object dat de wereldwijd unieke identifier van de parametercategorie omvat. |
| value | Byte | Een byte die de waarde specificeert die is opgeslagen in het EncoderParameter‑object. |
| onbepaald | Boolean | Indien true, wordt de ValueType‑eigenschap ingesteld op ValueTypeUndefined; anders wordt de ValueType‑eigenschap ingesteld op ValueTypeByte. |

### Zie ook

* class [Encoder](../../encoder/)
* class [EncoderParameter](../)
* namespace [Aspose.Drawing.Imaging](../../encoderparameter/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EncoderParameter(Encoder, short) {#constructor_4}

Initialiseert een nieuw exemplaar van de [`EncoderParameter`](../)‑klasse met het opgegeven Encoder‑object en één 16‑bit integer. Stelt de ValueType‑eigenschap in op ValueTypeShort, en stelt de NumberOfValues‑eigenschap in op 1.

```csharp
public EncoderParameter(Encoder encoder, short value)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| encoder | Encoder | Een Encoder‑object dat de wereldwijd unieke identifier van de parametercategorie omvat. |
| value | Int16 | Een 16‑bit integer die de waarde specificeert die is opgeslagen in het EncoderParameter‑object. Moet niet‑negatief zijn. |

### Zie ook

* class [Encoder](../../encoder/)
* class [EncoderParameter](../)
* namespace [Aspose.Drawing.Imaging](../../encoderparameter/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EncoderParameter(Encoder, long) {#constructor_11}

Initialiseert een nieuw exemplaar van de [`EncoderParameter`](../)‑klasse met het opgegeven Encoder‑object en één 64‑bit integer. Stelt de ValueType‑eigenschap in op ValueTypeLong (32 bits), en stelt de NumberOfValues‑eigenschap in op 1.

```csharp
public EncoderParameter(Encoder encoder, long value)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| encoder | Encoder | Een Encoder‑object dat de wereldwijd unieke identifier van de parametercategorie omvat. |
| value | Int64 | Een 64‑bit integer die de waarde specificeert die is opgeslagen in het EncoderParameter‑object. Moet niet‑negatief zijn. Deze parameter wordt geconverteerd naar een 32‑bit integer voordat deze wordt opgeslagen in het EncoderParameter‑object. |

### Zie ook

* class [Encoder](../../encoder/)
* class [EncoderParameter](../)
* namespace [Aspose.Drawing.Imaging](../../encoderparameter/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EncoderParameter(Encoder, int, int) {#constructor_6}

Initialiseert een nieuw exemplaar van de [`EncoderParameter`](../)‑klasse met het opgegeven Encoder‑object en een paar 32‑bit integers. Het paar integers stelt een breuk voor, waarbij de eerste integer de teller is en de tweede integer de noemer. Stelt de ValueType‑eigenschap in op ValueTypeRational, en stelt de NumberOfValues‑eigenschap in op 1.

```csharp
public EncoderParameter(Encoder encoder, int numerator, int denominator)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| encoder | Encoder | Een Encoder‑object dat de wereldwijd unieke identifier van de parametercategorie omvat. |
| teller | Int32 | Een 32-bit geheel getal dat de teller van een breuk vertegenwoordigt. Moet niet-negatief zijn. |
| noemer | Int32 | Een 32-bit geheel getal dat de noemer van een breuk vertegenwoordigt. Moet niet-negatief zijn. |

### Zie ook

* class [Encoder](../../encoder/)
* class [EncoderParameter](../)
* namespace [Aspose.Drawing.Imaging](../../encoderparameter/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EncoderParameter(Encoder, long, long) {#constructor_12}

Initialiseert een nieuw exemplaar van de [`EncoderParameter`](../)‑klasse met het opgegeven Encoder‑object en een paar 64‑bit integers. Het paar integers stelt een bereik van integers voor, waarbij de eerste integer het kleinste getal in het bereik is en de tweede integer het grootste getal in het bereik. Stelt de ValueType‑eigenschap in op ValueTypeLongRange, en stelt de NumberOfValues‑eigenschap in op 1.

```csharp
public EncoderParameter(Encoder encoder, long rangebegin, long rangeend)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| encoder | Encoder | Een Encoder‑object dat de wereldwijd unieke identifier van de parametercategorie omvat. |
| rangebegin | Int64 | Een 64‑bit integer die het kleinste getal in een bereik van integers vertegenwoordigt. Moet niet‑negatief zijn. Deze parameter wordt geconverteerd naar een 32‑bit integer voordat deze wordt opgeslagen in het EncoderParameter‑object. |
| rangeend | Int64 | Een 64‑bit integer die het grootste getal in een bereik van integers vertegenwoordigt. Moet niet‑negatief zijn. Deze parameter wordt geconverteerd naar een 32‑bit integer voordat deze wordt opgeslagen in het EncoderParameter‑object. |

### Zie ook

* class [Encoder](../../encoder/)
* class [EncoderParameter](../)
* namespace [Aspose.Drawing.Imaging](../../encoderparameter/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EncoderParameter(Encoder, int, int, int, int) {#constructor_8}

Initialiseert een nieuw exemplaar van de [`EncoderParameter`](../)‑klasse met het opgegeven Encoder‑object en vier 32‑bit integers. De vier integers vertegenwoordigen een bereik van breuken. De eerste twee integers vertegenwoordigen de kleinste breuk in het bereik, en de resterende twee integers vertegenwoordigen de grootste breuk in het bereik. Stelt de ValueType‑eigenschap in op ValueTypeRationalRange, en stelt de NumberOfValues‑eigenschap in op 1.

```csharp
public EncoderParameter(Encoder encoder, int numerator1, int demoninator1, int numerator2, 
    int demoninator2)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| encoder | Encoder | Een Encoder‑object dat de wereldwijd unieke identifier van de parametercategorie omvat. |
| numerator1 | Int32 | Een 32‑bit geheel getal dat de teller van de kleinste breuk in het bereik vertegenwoordigt. Moet niet‑negatief zijn. |
| demoninator1 | Int32 | Een 32‑bit geheel getal dat de noemer van de kleinste breuk in het bereik vertegenwoordigt. Moet niet‑negatief zijn. |
| numerator2 | Int32 | Een 32‑bit geheel getal dat de teller van de grootste breuk in het bereik vertegenwoordigt. Moet niet‑negatief zijn. |
| demoninator2 | Int32 | Een 32‑bit geheel getal dat de noemer van de grootste breuk in het bereik vertegenwoordigt. Moet niet‑negatief zijn. |

### Zie ook

* class [Encoder](../../encoder/)
* class [EncoderParameter](../)
* namespace [Aspose.Drawing.Imaging](../../encoderparameter/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EncoderParameter(Encoder, string) {#constructor_15}

Initialiseert een nieuw exemplaar van de [`EncoderParameter`](../)‑klasse met het opgegeven Encoder‑object en een tekenreeks. De tekenreeks wordt geconverteerd naar een null‑terminerende ASCII‑reeks voordat deze wordt opgeslagen in het EncoderParameter‑object. Stelt de ValueType‑eigenschap in op ValueTypeAscii, en stelt de NumberOfValues‑eigenschap in op de lengte van de ASCII‑reeks inclusief de NULL‑terminator.

```csharp
public EncoderParameter(Encoder encoder, string value)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| encoder | Encoder | Een Encoder‑object dat de wereldwijd unieke identifier van de parametercategorie omvat. |
| value | String | Een String die de waarde specificeert die is opgeslagen in het EncoderParameter‑object. |

### Zie ook

* class [Encoder](../../encoder/)
* class [EncoderParameter](../)
* namespace [Aspose.Drawing.Imaging](../../encoderparameter/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EncoderParameter(Encoder, byte[]) {#constructor_2}

Initialiseert een nieuw exemplaar van de [`EncoderParameter`](../) klasse met het opgegeven Encoder‑object en een array van onondertekende 8‑bit gehele getallen. Stelt de ValueType‑eigenschap in op ValueTypeByte en stelt de NumberOfValues‑eigenschap in op het aantal elementen in de array.

```csharp
public EncoderParameter(Encoder encoder, byte[] value)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| encoder | Encoder | Een Encoder‑object dat de wereldwijd unieke identifier van de parametercategorie omvat. |
| value | Byte[] | Een array van 8‑bit onondertekende gehele getallen die de waarden specificeert die zijn opgeslagen in het EncoderParameter‑object. |

### Zie ook

* class [Encoder](../../encoder/)
* class [EncoderParameter](../)
* namespace [Aspose.Drawing.Imaging](../../encoderparameter/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EncoderParameter(Encoder, byte[], bool) {#constructor_3}

Initialiseert een nieuw exemplaar van de [`EncoderParameter`](../) klasse met het opgegeven Encoder‑object en een array van bytes. Stelt de ValueType‑eigenschap in op ValueTypeUndefined of ValueTypeByte en stelt de NumberOfValues‑eigenschap in op het aantal elementen in de array.

```csharp
public EncoderParameter(Encoder encoder, byte[] value, bool undefined)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| encoder | Encoder | Een Encoder‑object dat de wereldwijd unieke identifier van de parametercategorie omvat. |
| value | Byte[] | Een array van bytes die de waarden specificeert die zijn opgeslagen in het EncoderParameter‑object. |
| onbepaald | Boolean | Indien true, wordt de ValueType‑eigenschap ingesteld op ValueTypeUndefined; anders wordt de ValueType‑eigenschap ingesteld op ValueTypeByte. |

### Zie ook

* class [Encoder](../../encoder/)
* class [EncoderParameter](../)
* namespace [Aspose.Drawing.Imaging](../../encoderparameter/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EncoderParameter(Encoder, short[]) {#constructor_5}

Initialiseert een nieuw exemplaar van de [`EncoderParameter`](../) klasse met het opgegeven Encoder‑object en een array van 16‑bit gehele getallen. Stelt de ValueType‑eigenschap in op ValueTypeShort en stelt de NumberOfValues‑eigenschap in op het aantal elementen in de array.

```csharp
public EncoderParameter(Encoder encoder, short[] value)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| encoder | Encoder | Een Encoder‑object dat de wereldwijd unieke identifier van de parametercategorie omvat. |
| value | Int16[] | Een array van 16‑bit gehele getallen die de waarden specificeert die zijn opgeslagen in het EncoderParameter‑object. De gehele getallen in de array moeten niet‑negatief zijn. |

### Zie ook

* class [Encoder](../../encoder/)
* class [EncoderParameter](../)
* namespace [Aspose.Drawing.Imaging](../../encoderparameter/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EncoderParameter(Encoder, long[]) {#constructor_13}

Initialiseert een nieuw exemplaar van de [`EncoderParameter`](../) klasse met het opgegeven Encoder‑object en een array van 64‑bit gehele getallen. Stelt de ValueType‑eigenschap in op ValueTypeLong (32‑bit) en stelt de NumberOfValues‑eigenschap in op het aantal elementen in de array.

```csharp
public EncoderParameter(Encoder encoder, long[] value)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| encoder | Encoder | Een Encoder‑object dat de wereldwijd unieke identifier van de parametercategorie omvat. |
| value | Int64[] | Een array van 64‑bit gehele getallen die de waarden specificeert die zijn opgeslagen in het EncoderParameter‑object. De gehele getallen in de array moeten niet‑negatief zijn. De 64‑bit gehele getallen worden geconverteerd naar 32‑bit gehele getallen voordat ze worden opgeslagen in het EncoderParameter‑object. |

### Zie ook

* class [Encoder](../../encoder/)
* class [EncoderParameter](../)
* namespace [Aspose.Drawing.Imaging](../../encoderparameter/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EncoderParameter(Encoder, int[], int[]) {#constructor_9}

Initialiseert een nieuw exemplaar van de [`EncoderParameter`](../) klasse met het opgegeven Encoder‑object en twee arrays van 32‑bit gehele getallen. De twee arrays vertegenwoordigen een array van breuken. Stelt de ValueType‑eigenschap in op ValueTypeRational en stelt de NumberOfValues‑eigenschap in op het aantal elementen in de *numerator*-array, die gelijk moet zijn aan het aantal elementen in de *denominator*-array.

```csharp
public EncoderParameter(Encoder encoder, int[] numerator, int[] denominator)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| encoder | Encoder | Een Encoder‑object dat de wereldwijd unieke identifier van de parametercategorie omvat. |
| teller | Int32[] | Een array van 32-bits gehele getallen die de tellers van de breuken specificeert. De gehele getallen in de array moeten niet-negatief zijn. |
| noemer | Int32[] | Een array van 32-bits gehele getallen die de noemers van de breuken specificeert. De gehele getallen in de array moeten niet-negatief zijn. Een noemer op een bepaalde index wordt gekoppeld aan de teller van dezelfde index. |

### Zie ook

* class [Encoder](../../encoder/)
* class [EncoderParameter](../)
* namespace [Aspose.Drawing.Imaging](../../encoderparameter/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EncoderParameter(Encoder, long[], long[]) {#constructor_14}

Initialiseert een nieuw exemplaar van de [`EncoderParameter`](../) klasse met het opgegeven Encoder‑object en twee arrays van 64‑bit gehele getallen. De twee arrays vertegenwoordigen een reeks gehele getallen. Stelt de ValueType‑eigenschap in op ValueTypeLongRange en stelt de NumberOfValues‑eigenschap in op het aantal elementen in de *rangebegin*-array, die gelijk moet zijn aan het aantal elementen in de *rangeend*-array.

```csharp
public EncoderParameter(Encoder encoder, long[] rangebegin, long[] rangeend)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| encoder | Encoder | Een Encoder‑object dat de wereldwijd unieke identifier van de parametercategorie omvat. |
| rangebegin | Int64[] | Een array van 64‑bit gehele getallen die de minimumwaarden voor de reeksen van gehele getallen specificeert. De gehele getallen in de array moeten niet‑negatief zijn. De 64‑bit gehele getallen worden geconverteerd naar 32‑bit gehele getallen voordat ze worden opgeslagen in het EncoderParameter‑object. |
| rangeend | Int64[] | Een array van 64‑bit gehele getallen die de maximumwaarden voor de reeksen van gehele getallen specificeert. De gehele getallen in de array moeten niet‑negatief zijn. De 64‑bit gehele getallen worden geconverteerd naar 32‑bit gehele getallen voordat ze worden opgeslagen in het EncoderParameters‑object. Een maximumwaarde van een bepaalde index wordt gekoppeld aan de minimumwaarde van dezelfde index. |

### Zie ook

* class [Encoder](../../encoder/)
* class [EncoderParameter](../)
* namespace [Aspose.Drawing.Imaging](../../encoderparameter/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EncoderParameter(Encoder, int[], int[], int[], int[]) {#constructor_10}

Initialiseert een nieuw exemplaar van de [`EncoderParameter`](../) klasse met het opgegeven Encoder‑object en vier arrays van 32‑bit gehele getallen. De vier arrays vertegenwoordigen een reeks rationale reeksen. Een rationale reeks is de verzameling van alle breuken van een minimum fractionele waarde tot een maximum fractionele waarde. Stelt de ValueType‑eigenschap in op ValueTypeRationalRange en stelt de NumberOfValues‑eigenschap in op het aantal elementen in de *numerator1*-array, die gelijk moet zijn aan het aantal elementen in de andere drie arrays.

```csharp
public EncoderParameter(Encoder encoder, int[] numerator1, int[] denominator1, int[] numerator2, 
    int[] denominator2)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| encoder | Encoder | Een Encoder‑object dat de wereldwijd unieke identifier van de parametercategorie omvat. |
| numerator1 | Int32[] | Een array van 32-bits gehele getallen die de tellers van de minimumwaarden voor de bereiken specificeert. De gehele getallen in de array moeten niet‑negatief zijn. |
| denominator1 | Int32[] | Een array van 32-bits gehele getallen die de noemers van de minimumwaarden voor de bereiken specificeert. De gehele getallen in de array moeten niet‑negatief zijn. |
| numerator2 | Int32[] | Een array van 32-bits gehele getallen die de tellers van de maximumwaarden voor de bereiken specificeert. De gehele getallen in de array moeten niet‑negatief zijn. |
| denominator2 | Int32[] | Een array van 32-bits gehele getallen die de noemers van de maximumwaarden voor de bereiken specificeert. De gehele getallen in de array moeten niet‑negatief zijn. |

### Zie ook

* class [Encoder](../../encoder/)
* class [EncoderParameter](../)
* namespace [Aspose.Drawing.Imaging](../../encoderparameter/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EncoderParameter(Encoder, int, int, int) {#constructor_7}

Initialiseert een nieuw exemplaar van de [`EncoderParameter`](../) klasse met het opgegeven Encoder‑object en drie gehele getallen die respectievelijk het aantal waarden, het gegevenstype van de waarden en een pointer naar de waarden die zijn opgeslagen in het EncoderParameter‑object specificeren.

```csharp
public EncoderParameter(Encoder encoder, int numberOfValues, int type, int value)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| encoder | Encoder | Een Encoder‑object dat de wereldwijd unieke identifier van de parametercategorie omvat. |
| numberOfValues | Int32 | Een geheel getal dat het aantal waarden specificeert dat is opgeslagen in het EncoderParameter‑object. De NumberOfValues‑eigenschap wordt op deze waarde ingesteld. |
| type | Int32 | Een lid van de EncoderParameterValueType-enumeratie die het gegevenstype van de waarden die zijn opgeslagen in het EncoderParameter-object specificeert. De eigenschappen Type en ValueType worden op deze waarde ingesteld. |
| value | Int32 | Een pointer naar een array van waarden van het type dat wordt opgegeven door de *type*-parameter. |

### Zie ook

* class [Encoder](../../encoder/)
* class [EncoderParameter](../)
* namespace [Aspose.Drawing.Imaging](../../encoderparameter/)
* assembly [Aspose.Drawing.Common](../../../)


