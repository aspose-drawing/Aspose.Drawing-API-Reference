---
title: "EncoderParameter.EncoderParameter"
second_title: "Aspose.Drawing för .NET API-referens"
description: "EncoderParameter‑konstruktor. Initierar en ny instans av klassen EncoderParameter med det angivna Encoder‑objektet och ett osignerat 8‑bitars heltal. Sätter egenskapen ValueType till ValueTypeByte och sätter egenskapen NumberOfValues till 1."
type: docs
weight: 10
url: /sv/net/aspose.drawing.imaging/encoderparameter/encoderparameter/
---
## EncoderParameter(Encoder, byte) {#constructor}

Initierar en ny instans av klassen [`EncoderParameter`](../) med det angivna Encoder‑objektet och ett osignerat 8‑bitars heltal. Sätter egenskapen ValueType till ValueTypeByte och sätter egenskapen NumberOfValues till 1.

```csharp
public EncoderParameter(Encoder encoder, byte value)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| kodare | Kodare | Ett Encoder‑objekt som kapslar in den globalt unika identifieraren för parameterkategorin. |
| value | Byte | Ett 8‑bitars osignerat heltal som specificerar värdet som lagras i EncoderParameter‑objektet. |

### Se även

* class [Encoder](../../encoder/)
* class [EncoderParameter](../)
* namespace [Aspose.Drawing.Imaging](../../encoderparameter/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EncoderParameter(Encoder, byte, bool) {#constructor_1}

Initierar en ny instans av klassen [`EncoderParameter`](../) med det angivna Encoder‑objektet och ett 8‑bitars värde. Sätter egenskapen ValueType till ValueTypeUndefined eller ValueTypeByte och sätter egenskapen NumberOfValues till 1.

```csharp
public EncoderParameter(Encoder encoder, byte value, bool undefined)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| kodare | Kodare | Ett Encoder‑objekt som kapslar in den globalt unika identifieraren för parameterkategorin. |
| value | Byte | En byte som specificerar värdet som lagras i EncoderParameter‑objektet. |
| odefinierad | Boolean | Om true sätts egenskapen ValueType till ValueTypeUndefined; annars sätts egenskapen ValueType till ValueTypeByte. |

### Se även

* class [Encoder](../../encoder/)
* class [EncoderParameter](../)
* namespace [Aspose.Drawing.Imaging](../../encoderparameter/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EncoderParameter(Encoder, short) {#constructor_4}

Initierar en ny instans av klassen [`EncoderParameter`](../) med det angivna Encoder‑objektet och ett 16‑bitars heltal. Sätter egenskapen ValueType till ValueTypeShort och sätter egenskapen NumberOfValues till 1.

```csharp
public EncoderParameter(Encoder encoder, short value)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| kodare | Kodare | Ett Encoder‑objekt som kapslar in den globalt unika identifieraren för parameterkategorin. |
| value | Int16 | Ett 16‑bitars heltal som specificerar värdet som lagras i EncoderParameter‑objektet. Måste vara icke‑negativt. |

### Se även

* class [Encoder](../../encoder/)
* class [EncoderParameter](../)
* namespace [Aspose.Drawing.Imaging](../../encoderparameter/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EncoderParameter(Encoder, long) {#constructor_11}

Initierar en ny instans av klassen [`EncoderParameter`](../) med det angivna Encoder‑objektet och ett 64‑bitars heltal. Sätter egenskapen ValueType till ValueTypeLong (32 bitar) och sätter egenskapen NumberOfValues till 1.

```csharp
public EncoderParameter(Encoder encoder, long value)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| kodare | Kodare | Ett Encoder‑objekt som kapslar in den globalt unika identifieraren för parameterkategorin. |
| value | Int64 | Ett 64‑bitars heltal som specificerar värdet som lagras i EncoderParameter‑objektet. Måste vara icke‑negativt. Denna parameter konverteras till ett 32‑bitars heltal innan den lagras i EncoderParameter‑objektet. |

### Se även

* class [Encoder](../../encoder/)
* class [EncoderParameter](../)
* namespace [Aspose.Drawing.Imaging](../../encoderparameter/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EncoderParameter(Encoder, int, int) {#constructor_6}

Initierar en ny instans av klassen [`EncoderParameter`](../) med det angivna Encoder‑objektet och ett par 32‑bitars heltal. Parets heltal representerar en bråkdel, där det första heltalet är täljaren och det andra heltalet är nämnaren. Sätter egenskapen ValueType till ValueTypeRational och sätter egenskapen NumberOfValues till 1.

```csharp
public EncoderParameter(Encoder encoder, int numerator, int denominator)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| kodare | Kodare | Ett Encoder‑objekt som kapslar in den globalt unika identifieraren för parameterkategorin. |
| täljare | Int32 | Ett 32‑bits heltal som representerar täljaren i ett bråk. Måste vara icke‑negativt. |
| nämnare | Int32 | Ett 32‑bits heltal som representerar nämnaren i ett bråk. Måste vara icke‑negativt. |

### Se även

* class [Encoder](../../encoder/)
* class [EncoderParameter](../)
* namespace [Aspose.Drawing.Imaging](../../encoderparameter/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EncoderParameter(Encoder, long, long) {#constructor_12}

Initierar en ny instans av klassen [`EncoderParameter`](../) med det angivna Encoder‑objektet och ett par 64‑bitars heltal. Parets heltal representerar ett intervall av heltal, där det första heltalet är det minsta talet i intervallet och det andra heltalet är det största talet i intervallet. Sätter egenskapen ValueType till ValueTypeLongRange och sätter egenskapen NumberOfValues till 1.

```csharp
public EncoderParameter(Encoder encoder, long rangebegin, long rangeend)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| kodare | Kodare | Ett Encoder‑objekt som kapslar in den globalt unika identifieraren för parameterkategorin. |
| rangebegin | Int64 | Ett 64‑bitars heltal som representerar det minsta talet i ett intervall av heltal. Måste vara icke‑negativt. Denna parameter konverteras till ett 32‑bitars heltal innan den lagras i EncoderParameter‑objektet. |
| rangeend | Int64 | Ett 64‑bitars heltal som representerar det största talet i ett intervall av heltal. Måste vara icke‑negativt. Denna parameter konverteras till ett 32‑bitars heltal innan den lagras i EncoderParameter‑objektet. |

### Se även

* class [Encoder](../../encoder/)
* class [EncoderParameter](../)
* namespace [Aspose.Drawing.Imaging](../../encoderparameter/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EncoderParameter(Encoder, int, int, int, int) {#constructor_8}

Initierar en ny instans av klassen [`EncoderParameter`](../) med det angivna Encoder-objektet och fyra 32‑bitars heltal. De fyra heltalen representerar ett intervall av bråktal. De två första heltalen representerar den minsta bråktalet i intervallet, och de återstående två heltalen representerar det största bråktalet i intervallet. Sätter egenskapen ValueType till ValueTypeRationalRange och sätter egenskapen NumberOfValues till 1.

```csharp
public EncoderParameter(Encoder encoder, int numerator1, int demoninator1, int numerator2, 
    int demoninator2)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| kodare | Kodare | Ett Encoder‑objekt som kapslar in den globalt unika identifieraren för parameterkategorin. |
| numerator1 | Int32 | Ett 32‑bitars heltal som representerar täljaren för den minsta bråkdelen i intervallet. Måste vara icke‑negativ. |
| demoninator1 | Int32 | Ett 32‑bitars heltal som representerar nämnaren för den minsta bråkdelen i intervallet. Måste vara icke‑negativ. |
| numerator2 | Int32 | Ett 32‑bitars heltal som representerar täljaren för den största bråkdelen i intervallet. Måste vara icke‑negativ. |
| demoninator2 | Int32 | Ett 32‑bitars heltal som representerar nämnaren för den största bråkdelen i intervallet. Måste vara icke‑negativ. |

### Se även

* class [Encoder](../../encoder/)
* class [EncoderParameter](../)
* namespace [Aspose.Drawing.Imaging](../../encoderparameter/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EncoderParameter(Encoder, string) {#constructor_15}

Initierar en ny instans av klassen [`EncoderParameter`](../) med det angivna Encoder-objektet och en teckensträng. Strängen konverteras till en null‑terminerad ASCII‑sträng innan den lagras i EncoderParameter‑objektet. Sätter egenskapen ValueType till ValueTypeAscii och sätter egenskapen NumberOfValues till längden på ASCII‑strängen inklusive NULL‑terminatorn.

```csharp
public EncoderParameter(Encoder encoder, string value)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| kodare | Kodare | Ett Encoder‑objekt som kapslar in den globalt unika identifieraren för parameterkategorin. |
| value | String | En sträng som specificerar värdet som lagras i EncoderParameter‑objektet. |

### Se även

* class [Encoder](../../encoder/)
* class [EncoderParameter](../)
* namespace [Aspose.Drawing.Imaging](../../encoderparameter/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EncoderParameter(Encoder, byte[]) {#constructor_2}

Initierar en ny instans av klassen [`EncoderParameter`](../) med det angivna Encoder-objektet och en matris av osignerade 8‑bitars heltal. Sätter egenskapen ValueType till ValueTypeByte och sätter egenskapen NumberOfValues till antalet element i matrisen.

```csharp
public EncoderParameter(Encoder encoder, byte[] value)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| kodare | Kodare | Ett Encoder‑objekt som kapslar in den globalt unika identifieraren för parameterkategorin. |
| value | Byte[] | En matris av 8‑bitars osignerade heltal som specificerar värdena som lagras i EncoderParameter‑objektet. |

### Se även

* class [Encoder](../../encoder/)
* class [EncoderParameter](../)
* namespace [Aspose.Drawing.Imaging](../../encoderparameter/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EncoderParameter(Encoder, byte[], bool) {#constructor_3}

Initierar en ny instans av klassen [`EncoderParameter`](../) med det angivna Encoder-objektet och en matris av byte. Sätter egenskapen ValueType till ValueTypeUndefined eller ValueTypeByte och sätter egenskapen NumberOfValues till antalet element i matrisen.

```csharp
public EncoderParameter(Encoder encoder, byte[] value, bool undefined)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| kodare | Kodare | Ett Encoder‑objekt som kapslar in den globalt unika identifieraren för parameterkategorin. |
| value | Byte[] | En matris av byte som specificerar värdena som lagras i EncoderParameter‑objektet. |
| odefinierad | Boolean | Om true sätts egenskapen ValueType till ValueTypeUndefined; annars sätts egenskapen ValueType till ValueTypeByte. |

### Se även

* class [Encoder](../../encoder/)
* class [EncoderParameter](../)
* namespace [Aspose.Drawing.Imaging](../../encoderparameter/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EncoderParameter(Encoder, short[]) {#constructor_5}

Initierar en ny instans av klassen [`EncoderParameter`](../) med det angivna Encoder-objektet och en matris av 16‑bitars heltal. Sätter egenskapen ValueType till ValueTypeShort och sätter egenskapen NumberOfValues till antalet element i matrisen.

```csharp
public EncoderParameter(Encoder encoder, short[] value)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| kodare | Kodare | Ett Encoder‑objekt som kapslar in den globalt unika identifieraren för parameterkategorin. |
| value | Int16[] | En matris av 16‑bitars heltal som specificerar värdena som lagras i EncoderParameter‑objektet. Heltalen i matrisen måste vara icke‑negativa. |

### Se även

* class [Encoder](../../encoder/)
* class [EncoderParameter](../)
* namespace [Aspose.Drawing.Imaging](../../encoderparameter/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EncoderParameter(Encoder, long[]) {#constructor_13}

Initierar en ny instans av klassen [`EncoderParameter`](../) med det angivna Encoder-objektet och en matris av 64‑bitars heltal. Sätter egenskapen ValueType till ValueTypeLong (32‑bit) och sätter egenskapen NumberOfValues till antalet element i matrisen.

```csharp
public EncoderParameter(Encoder encoder, long[] value)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| kodare | Kodare | Ett Encoder‑objekt som kapslar in den globalt unika identifieraren för parameterkategorin. |
| value | Int64[] | En matris av 64‑bitars heltal som specificerar värdena som lagras i EncoderParameter‑objektet. Heltalen i matrisen måste vara icke‑negativa. De 64‑bitars heltalen konverteras till 32‑bitars heltal innan de lagras i EncoderParameter‑objektet. |

### Se även

* class [Encoder](../../encoder/)
* class [EncoderParameter](../)
* namespace [Aspose.Drawing.Imaging](../../encoderparameter/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EncoderParameter(Encoder, int[], int[]) {#constructor_9}

Initierar en ny instans av klassen [`EncoderParameter`](../) med det angivna Encoder-objektet och två matriser av 32‑bitars heltal. De två matriserna representerar en matris av bråktal. Sätter egenskapen ValueType till ValueTypeRational och sätter egenskapen NumberOfValues till antalet element i *numerator*-matrisen, som måste vara samma som antalet element i *denominator*-matrisen.

```csharp
public EncoderParameter(Encoder encoder, int[] numerator, int[] denominator)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| kodare | Kodare | Ett Encoder‑objekt som kapslar in den globalt unika identifieraren för parameterkategorin. |
| täljare | Int32[] | En array av 32-bitars heltal som specificerar täljarna i bråken. Heltalen i arrayen måste vara icke-negativa. |
| nämnare | Int32[] | En array av 32-bitars heltal som specificerar nämnarna i bråken. Heltalen i arrayen måste vara icke-negativa. En nämnare på ett givet index paras ihop med täljaren på samma index. |

### Se även

* class [Encoder](../../encoder/)
* class [EncoderParameter](../)
* namespace [Aspose.Drawing.Imaging](../../encoderparameter/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EncoderParameter(Encoder, long[], long[]) {#constructor_14}

Initierar en ny instans av klassen [`EncoderParameter`](../) med det angivna Encoder-objektet och två arrayer av 64‑bitars heltal. De två arrayerna representerar ett heltalsintervall. Sätter egenskapen ValueType till ValueTypeLongRange och sätter egenskapen NumberOfValues till antalet element i *rangebegin*-arrayen, som måste vara samma som antalet element i *rangeend*-arrayen.

```csharp
public EncoderParameter(Encoder encoder, long[] rangebegin, long[] rangeend)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| kodare | Kodare | Ett Encoder‑objekt som kapslar in den globalt unika identifieraren för parameterkategorin. |
| rangebegin | Int64[] | En array av 64‑bitars heltal som specificerar minimivärdena för heltalsintervallen. Heltalen i arrayen måste vara icke‑negativa. De 64‑bitars heltalen konverteras till 32‑bitars heltal innan de lagras i EncoderParameter‑objektet. |
| rangeend | Int64[] | En array av 64‑bitars heltal som specificerar maxvärdena för heltalsintervallen. Heltalen i arrayen måste vara icke‑negativa. De 64‑bitars heltalen konverteras till 32‑bitars heltal innan de lagras i EncoderParameters‑objektet. Ett maxvärde för ett givet index paras ihop med minimivärdet för samma index. |

### Se även

* class [Encoder](../../encoder/)
* class [EncoderParameter](../)
* namespace [Aspose.Drawing.Imaging](../../encoderparameter/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EncoderParameter(Encoder, int[], int[], int[], int[]) {#constructor_10}

Initierar en ny instans av klassen [`EncoderParameter`](../) med det angivna Encoder‑objektet och fyra arrayer av 32‑bitars heltal. De fyra arrayerna representerar ett rationellt intervall. Ett rationellt intervall är mängden av alla bråktal från ett minimalt bråkvärde till ett maximalt bråkvärde. Sätter egenskapen ValueType till ValueTypeRationalRange och sätter egenskapen NumberOfValues till antalet element i *numerator1*-arrayen, som måste vara samma som antalet element i de övriga tre arrayerna.

```csharp
public EncoderParameter(Encoder encoder, int[] numerator1, int[] denominator1, int[] numerator2, 
    int[] denominator2)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| kodare | Kodare | Ett Encoder‑objekt som kapslar in den globalt unika identifieraren för parameterkategorin. |
| numerator1 | Int32[] | En array av 32‑bitars heltal som specificerar täljarna för minimivärdena i intervallen. Heltalen i arrayen måste vara icke‑negativa. |
| denominator1 | Int32[] | En array av 32‑bitars heltal som specificerar nämnarna för minimivärdena i intervallen. Heltalen i arrayen måste vara icke‑negativa. |
| numerator2 | Int32[] | En array av 32‑bitars heltal som specificerar täljarna för maxvärdena i intervallen. Heltalen i arrayen måste vara icke‑negativa. |
| denominator2 | Int32[] | En array av 32‑bitars heltal som specificerar nämnarna för maxvärdena i intervallen. Heltalen i arrayen måste vara icke‑negativa. |

### Se även

* class [Encoder](../../encoder/)
* class [EncoderParameter](../)
* namespace [Aspose.Drawing.Imaging](../../encoderparameter/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EncoderParameter(Encoder, int, int, int) {#constructor_7}

Initierar en ny instans av klassen [`EncoderParameter`](../) med det angivna Encoder‑objektet och tre heltal som specificerar antalet värden, datatypen för värdena och en pekare till värdena som lagras i EncoderParameter‑objektet.

```csharp
public EncoderParameter(Encoder encoder, int numberOfValues, int type, int value)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| kodare | Kodare | Ett Encoder‑objekt som kapslar in den globalt unika identifieraren för parameterkategorin. |
| numberOfValues | Int32 | Ett heltal som specificerar antalet värden som lagras i EncoderParameter‑objektet. Egenskapen NumberOfValues sätts till detta värde. |
| typ | Int32 | En medlem i uppräkningen EncoderParameterValueType som specificerar datatypen för värdena som lagras i EncoderParameter‑objektet. Egenskaperna Type och ValueType sätts till detta värde. |
| value | Int32 | En pekare till en array av värden av den typ som anges av *type*-parametern. |

### Se även

* class [Encoder](../../encoder/)
* class [EncoderParameter](../)
* namespace [Aspose.Drawing.Imaging](../../encoderparameter/)
* assembly [Aspose.Drawing.Common](../../../)


