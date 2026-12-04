---
title: "EncoderParameter"
second_title: "Aspose.Drawing für Java API-Referenz"
description: "Wird verwendet, um einen Wert oder ein Array von Werten an einen Bild‑Encoder zu übergeben."
type: docs
weight: 20
url: /de/java/com.aspose.drawing.imaging/encoderparameter/
---
**Inheritance:**
java.lang.Object

**All Implemented Interfaces:**
com.aspose.ms.System.IDisposable
```
public final class EncoderParameter implements System.IDisposable
```

Wird verwendet, um einen Wert oder ein Array von Werten an einen Bild-Encoder zu übergeben.
## Konstruktoren

| Konstruktor | Beschreibung |
| --- | --- |
| [EncoderParameter(Encoder encoder, byte value)](#EncoderParameter-com.aspose.drawing.imaging.Encoder-byte-) | Initialisiert eine neue Instanz der [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter)-Klasse mit dem angegebenen `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-))-Objekt und einem vorzeichenlosen 8‑Bit‑Integer. |
| [EncoderParameter(Encoder encoder, byte value, boolean undefined)](#EncoderParameter-com.aspose.drawing.imaging.Encoder-byte-boolean-) | Initialisiert eine neue Instanz der [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) Klasse mit dem angegebenen `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) Objekt und einem 8‑Bit‑Wert. |
| [EncoderParameter(Encoder encoder, short value)](#EncoderParameter-com.aspose.drawing.imaging.Encoder-short-) | Initialisiert eine neue Instanz der [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) Klasse mit dem angegebenen `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) Objekt und einem 16‑Bit‑Integer. |
| [EncoderParameter(Encoder encoder, long value)](#EncoderParameter-com.aspose.drawing.imaging.Encoder-long-) | Initialisiert eine neue Instanz der [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) Klasse mit dem angegebenen `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) Objekt und einem 64‑Bit‑Integer. |
| [EncoderParameter(Encoder encoder, int numerator, int denominator)](#EncoderParameter-com.aspose.drawing.imaging.Encoder-int-int-) | Initialisiert eine neue Instanz der [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) Klasse mit dem angegebenen {@link ##System} Objekt und einem Paar von 32‑Bit‑Integern. |
| [EncoderParameter(Encoder encoder, long rangebegin, long rangeend)](#EncoderParameter-com.aspose.drawing.imaging.Encoder-long-long-) | Initialisiert eine neue Instanz der [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) Klasse mit dem angegebenen `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) Objekt und einem Paar von 64‑Bit‑Integern. |
| [EncoderParameter(Encoder encoder, int numerator1, int demoninator1, int numerator2, int demoninator2)](#EncoderParameter-com.aspose.drawing.imaging.Encoder-int-int-int-int-) | Initialisiert eine neue Instanz der [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) Klasse mit dem angegebenen `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) Objekt und vier 32‑Bit‑Integern. |
| [EncoderParameter(Encoder encoder, String value)](#EncoderParameter-com.aspose.drawing.imaging.Encoder-java.lang.String-) | Initialisiert eine neue Instanz der [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) Klasse mit dem angegebenen `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) Objekt und einer Zeichenkette. |
| [EncoderParameter(Encoder encoder, byte[] value)](#EncoderParameter-com.aspose.drawing.imaging.Encoder-byte---) | Initialisiert eine neue Instanz der [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) Klasse mit dem angegebenen `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) Objekt und einem Array von vorzeichenlosen 8‑Bit‑Integern. |
| [EncoderParameter(Encoder encoder, byte[] value, boolean undefined)](#EncoderParameter-com.aspose.drawing.imaging.Encoder-byte---boolean-) | Initialisiert eine neue Instanz der [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) Klasse mit dem angegebenen `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) Objekt und einem Array von Bytes. |
| [EncoderParameter(Encoder encoder, short[] value)](#EncoderParameter-com.aspose.drawing.imaging.Encoder-short---) | Initialisiert eine neue Instanz der [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) Klasse mit dem angegebenen `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) Objekt und einem Array von 16‑Bit‑Integern. |
| [EncoderParameter(Encoder encoder, long[] value)](#EncoderParameter-com.aspose.drawing.imaging.Encoder-long---) | Initialisiert eine neue Instanz der [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) Klasse mit dem angegebenen `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) Objekt und einem Array von 64‑Bit‑Integern. |
| [EncoderParameter(Encoder encoder, int[] numerator, int[] denominator)](#EncoderParameter-com.aspose.drawing.imaging.Encoder-int---int---) | Initialisiert eine neue Instanz der [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) Klasse mit dem angegebenen `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) Objekt und zwei Arrays von 32‑Bit‑Ganzzahlen. |
| [EncoderParameter(Encoder encoder, long[] rangebegin, long[] rangeend)](#EncoderParameter-com.aspose.drawing.imaging.Encoder-long---long---) | Initialisiert eine neue Instanz der [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) Klasse mit dem angegebenen `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) Objekt und zwei Arrays von 64‑Bit‑Ganzzahlen. |
| [EncoderParameter(Encoder encoder, int[] numerator1, int[] denominator1, int[] numerator2, int[] denominator2)](#EncoderParameter-com.aspose.drawing.imaging.Encoder-int---int---int---int---) | Initialisiert eine neue Instanz der [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) Klasse mit dem angegebenen `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) Objekt und vier Arrays von 32‑Bit‑Ganzzahlen. |
| [EncoderParameter(Encoder encoder, int numberOfValues, int type, int value)](#EncoderParameter-com.aspose.drawing.imaging.Encoder-int-int-int-) | Initialisiert eine neue Instanz der [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) Klasse mit dem angegebenen `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) Objekt und drei Ganzzahlen, die die Anzahl der Werte, den Datentyp der Werte und einen Zeiger auf die im [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) Objekt gespeicherten Werte angeben. |
## Methoden

| Methode | Beschreibung |
| --- | --- |
| [getEncoder()](#getEncoder--) | Liest oder setzt das `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) Objekt, das mit diesem [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) Objekt verknüpft ist. |
| [setEncoder(Encoder value)](#setEncoder-com.aspose.drawing.imaging.Encoder-) | Liest oder setzt das `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) Objekt, das mit diesem [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) Objekt verknüpft ist. |
| [getNumberOfValues()](#getNumberOfValues--) | Liest die Anzahl der Elemente im Werte‑Array, das in diesem [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) Objekt gespeichert ist. |
| [dispose()](#dispose--) | Gibt alle von diesem [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) Objekt verwendeten Ressourcen frei. |
### EncoderParameter(Encoder encoder, byte value) {#EncoderParameter-com.aspose.drawing.imaging.Encoder-byte-}
```
public EncoderParameter(Encoder encoder, byte value)
```


Initialisiert eine neue Instanz der [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) Klasse mit dem angegebenen `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) Objekt und einer vorzeichenlosen 8‑Bit‑Ganzzahl. Setzt die Eigenschaft `EncoderParameter.ValueType` auf `EncoderParameterValueType.ValueTypeByte` und die Eigenschaft `EncoderParameter.NumberOfValues` auf 1.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| encoder | [Encoder](../../com.aspose.drawing.imaging/encoder) | Ein `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) Objekt, das den global eindeutigen Bezeichner der Parameterkategorie kapselt. |
| value | byte | Eine vorzeichenlose 8‑Bit‑Ganzzahl, die den im [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) Objekt gespeicherten Wert angibt. |

### EncoderParameter(Encoder encoder, byte value, boolean undefined) {#EncoderParameter-com.aspose.drawing.imaging.Encoder-byte-boolean-}
```
public EncoderParameter(Encoder encoder, byte value, boolean undefined)
```


Initialisiert eine neue Instanz der [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) Klasse mit dem angegebenen `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) Objekt und einem 8‑Bit‑Wert. Setzt die Eigenschaft `EncoderParameter.ValueType` auf `EncoderParameterValueType.ValueTypeUndefined` oder `EncoderParameterValueType.ValueTypeByte` und die Eigenschaft `EncoderParameter.NumberOfValues` auf 1.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| encoder | [Encoder](../../com.aspose.drawing.imaging/encoder) | Ein `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) Objekt, das den global eindeutigen Bezeichner der Parameterkategorie kapselt. |
| value | byte | Ein Byte, das den im [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter)-Objekt gespeicherten Wert angibt. |
| undefiniert | boolean | Wenn true, wird die Eigenschaft `EncoderParameter.ValueType` auf `EncoderParameterValueType.ValueTypeUndefined` gesetzt; andernfalls wird die Eigenschaft `EncoderParameter.ValueType` auf `EncoderParameterValueType.ValueTypeByte` gesetzt. |

### EncoderParameter(Encoder encoder, short value) {#EncoderParameter-com.aspose.drawing.imaging.Encoder-short-}
```
public EncoderParameter(Encoder encoder, short value)
```


Initialisiert eine neue Instanz der Klasse [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) mit dem angegebenen `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-))-Objekt und einem 16‑Bit‑Integer. Setzt die Eigenschaft `EncoderParameter.ValueType` auf `EncoderParameterValueType.ValueTypeShort` und die Eigenschaft `EncoderParameter.NumberOfValues` auf 1.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| encoder | [Encoder](../../com.aspose.drawing.imaging/encoder) | Ein `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) Objekt, das den global eindeutigen Bezeichner der Parameterkategorie kapselt. |
| value | short | Ein 16‑Bit‑Integer, der den im [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter)-Objekt gespeicherten Wert angibt. Muss nicht negativ sein. |

### EncoderParameter(Encoder encoder, long value) {#EncoderParameter-com.aspose.drawing.imaging.Encoder-long-}
```
public EncoderParameter(Encoder encoder, long value)
```


Initialisiert eine neue Instanz der Klasse [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) mit dem angegebenen `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-))-Objekt und einem 64‑Bit‑Integer. Setzt die Eigenschaft `EncoderParameter.ValueType` auf `EncoderParameterValueType.ValueTypeLong` (32 Bit) und die Eigenschaft `EncoderParameter.NumberOfValues` auf 1.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| encoder | [Encoder](../../com.aspose.drawing.imaging/encoder) | Ein `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) Objekt, das den global eindeutigen Bezeichner der Parameterkategorie kapselt. |
| value | long | Ein 64‑Bit‑Integer, der den im [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter)-Objekt gespeicherten Wert angibt. Muss nicht negativ sein. Dieser Parameter wird vor dem Speichern im [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter)-Objekt in einen 32‑Bit‑Integer konvertiert. |

### EncoderParameter(Encoder encoder, int numerator, int denominator) {#EncoderParameter-com.aspose.drawing.imaging.Encoder-int-int-}
```
public EncoderParameter(Encoder encoder, int numerator, int denominator)
```


Initialisiert eine neue Instanz der Klasse [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) mit dem angegebenen \{@link \#\#System\}-Objekt und einem Paar von 32‑Bit‑Integers. Das Zahlenpaar stellt einen Bruch dar, wobei der erste Integer der Zähler und der zweite Integer der Nenner ist. Setzt die Eigenschaft `EncoderParameter.ValueType` auf `EncoderParameterValueType.ValueTypeRational` und die Eigenschaft `EncoderParameter.NumberOfValues` auf 1.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| encoder | [Encoder](../../com.aspose.drawing.imaging/encoder) | Ein `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) Objekt, das den global eindeutigen Bezeichner der Parameterkategorie kapselt. |
| Zähler | int | Ein 32‑Bit‑Integer, der den Zähler eines Bruchs darstellt. Muss nicht negativ sein. |
| Nenner | int | Ein 32‑Bit‑Integer, der den Nenner eines Bruchs darstellt. Muss nicht negativ sein. |

### EncoderParameter(Encoder encoder, long rangebegin, long rangeend) {#EncoderParameter-com.aspose.drawing.imaging.Encoder-long-long-}
```
public EncoderParameter(Encoder encoder, long rangebegin, long rangeend)
```


Initialisiert eine neue Instanz der Klasse [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) mit dem angegebenen `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-))-Objekt und einem Paar von 64‑Bit‑Integers. Das Zahlenpaar stellt einen Wertebereich dar, wobei der erste Integer die kleinste Zahl im Bereich und der zweite Integer die größte Zahl im Bereich ist. Setzt die Eigenschaft `EncoderParameter.ValueType` auf `EncoderParameterValueType.ValueTypeLongRange` und die Eigenschaft `P:EncoderParameter.NumberOfValues` auf 1.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| encoder | [Encoder](../../com.aspose.drawing.imaging/encoder) | Ein `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) Objekt, das den global eindeutigen Bezeichner der Parameterkategorie kapselt. |
| rangebegin | long | Ein 64‑Bit‑Integer, der die kleinste Zahl in einem Ganzzahlbereich darstellt. Muss nicht negativ sein. Dieser Parameter wird in einen 32‑Bit‑Integer konvertiert, bevor er im [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter)-Objekt gespeichert wird. |
| rangeend | long | Ein 64‑Bit‑Integer, der die größte Zahl in einem Ganzzahlbereich darstellt. Muss nicht negativ sein. Dieser Parameter wird in einen 32‑Bit‑Integer konvertiert, bevor er im [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter)-Objekt gespeichert wird. |

### EncoderParameter(Encoder encoder, int numerator1, int demoninator1, int numerator2, int demoninator2) {#EncoderParameter-com.aspose.drawing.imaging.Encoder-int-int-int-int-}
```
public EncoderParameter(Encoder encoder, int numerator1, int demoninator1, int numerator2, int demoninator2)
```


Initialisiert eine neue Instanz der [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter)-Klasse mit dem angegebenen `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-))-Objekt und vier 32‑Bit‑Integern. Die vier Integer repräsentieren einen Bruchbereich. Die ersten beiden Integer stellen den kleinsten Bruch im Bereich dar, die restlichen beiden Integer stellen den größten Bruch im Bereich dar. Setzt die `P:EncoderParameter.ValueType`‑Eigenschaft auf `EncoderParameterValueType.ValueTypeRationalRange` und setzt die `P:EncoderParameter.NumberOfValues`‑Eigenschaft auf 1.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| encoder | [Encoder](../../com.aspose.drawing.imaging/encoder) | Ein `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) Objekt, das den global eindeutigen Bezeichner der Parameterkategorie kapselt. |
| numerator1 | int | Ein 32‑Bit‑Integer, der den Zähler des kleinsten Bruchs im Bereich darstellt. Muss nicht negativ sein. |
| demoninator1 | int | Ein 32‑Bit‑Integer, der den Nenner des kleinsten Bruchs im Bereich darstellt. Muss nicht negativ sein. |
| numerator2 | int | Ein 32‑Bit‑Integer, der den Zähler des größten Bruchs im Bereich darstellt. Muss nicht negativ sein. |
| demoninator2 | int | Ein 32‑Bit‑Integer, der den Nenner des größten Bruchs im Bereich darstellt. Muss nicht negativ sein. |

### EncoderParameter(Encoder encoder, String value) {#EncoderParameter-com.aspose.drawing.imaging.Encoder-java.lang.String-}
```
public EncoderParameter(Encoder encoder, String value)
```


Initialisiert eine neue Instanz der [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter)-Klasse mit dem angegebenen `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-))-Objekt und einer Zeichenkette. Die Zeichenkette wird in eine nullterminierte ASCII‑Zeichenkette konvertiert, bevor sie im [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter)-Objekt gespeichert wird. Setzt die `P:EncoderParameter.ValueType`‑Eigenschaft auf `EncoderParameterValueType.ValueTypeAscii` und setzt die `P:EncoderParameter.NumberOfValues`‑Eigenschaft auf die Länge der ASCII‑Zeichenkette einschließlich des NULL‑Terminators.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| encoder | [Encoder](../../com.aspose.drawing.imaging/encoder) | Ein `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) Objekt, das den global eindeutigen Bezeichner der Parameterkategorie kapselt. |
| value | java.lang.String | Ein String, der den im [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter)-Objekt gespeicherten Wert angibt. |

### EncoderParameter(Encoder encoder, byte[] value) {#EncoderParameter-com.aspose.drawing.imaging.Encoder-byte---}
```
public EncoderParameter(Encoder encoder, byte[] value)
```


Initialisiert eine neue Instanz der [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter)-Klasse mit dem angegebenen `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-))-Objekt und einem Array von vorzeichenlosen 8‑Bit‑Integern. Setzt die `P:EncoderParameter.ValueType`‑Eigenschaft auf `EncoderParameterValueType.ValueTypeByte` und setzt die `P:EncoderParameter.NumberOfValues`‑Eigenschaft auf die Anzahl der Elemente im Array.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| encoder | [Encoder](../../com.aspose.drawing.imaging/encoder) | Ein `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) Objekt, das den global eindeutigen Bezeichner der Parameterkategorie kapselt. |
| value | byte[] | Ein Array von 8‑Bit‑vorzeichenlosen Ganzzahlen, das die im [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) Objekt gespeicherten Werte angibt. |

### EncoderParameter(Encoder encoder, byte[] value, boolean undefined) {#EncoderParameter-com.aspose.drawing.imaging.Encoder-byte---boolean-}
```
public EncoderParameter(Encoder encoder, byte[] value, boolean undefined)
```


Initialisiert eine neue Instanz der Klasse [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) mit dem angegebenen `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) Objekt und einem Byte‑Array. Setzt die Eigenschaft `P:EncoderParameter.ValueType` auf `EncoderParameterValueType.ValueTypeUndefined` oder `EncoderParameterValueType.ValueTypeByte` und setzt die Eigenschaft `P:EncoderParameter.NumberOfValues` auf die Anzahl der Elemente im Array.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| encoder | [Encoder](../../com.aspose.drawing.imaging/encoder) | Ein `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) Objekt, das den global eindeutigen Bezeichner der Parameterkategorie kapselt. |
| value | byte[] | Ein Byte‑Array, das die im [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) Objekt gespeicherten Werte angibt. |
| undefiniert | boolean | Falls true, wird die Eigenschaft `P:EncoderParameter.ValueType` auf `EncoderParameterValueType.ValueTypeUndefined` gesetzt; andernfalls wird die Eigenschaft `P:EncoderParameter.ValueType` auf `EncoderParameterValueType.ValueTypeByte` gesetzt. |

### EncoderParameter(Encoder encoder, short[] value) {#EncoderParameter-com.aspose.drawing.imaging.Encoder-short---}
```
public EncoderParameter(Encoder encoder, short[] value)
```


Initialisiert eine neue Instanz der Klasse [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) mit dem angegebenen `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) Objekt und einem Array von 16‑Bit‑Ganzzahlen. Setzt die Eigenschaft `P:EncoderParameter.ValueType` auf `EncoderParameterValueType.ValueTypeShort` und setzt die Eigenschaft `P:EncoderParameter.NumberOfValues` auf die Anzahl der Elemente im Array.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| encoder | [Encoder](../../com.aspose.drawing.imaging/encoder) | Ein `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) Objekt, das den global eindeutigen Bezeichner der Parameterkategorie kapselt. |
| value | short[] | Ein Array von 16‑Bit‑Ganzzahlen, das die im [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) Objekt gespeicherten Werte angibt. Die Ganzzahlen im Array müssen nicht negativ sein. |

### EncoderParameter(Encoder encoder, long[] value) {#EncoderParameter-com.aspose.drawing.imaging.Encoder-long---}
```
public EncoderParameter(Encoder encoder, long[] value)
```


Initialisiert eine neue Instanz der Klasse [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) mit dem angegebenen `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) Objekt und einem Array von 64‑Bit‑Ganzzahlen. Setzt die Eigenschaft `P:EncoderParameter.ValueType` auf `EncoderParameterValueType.ValueTypeLong` (32‑Bit) und setzt die Eigenschaft `P:EncoderParameter.NumberOfValues` auf die Anzahl der Elemente im Array.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| encoder | [Encoder](../../com.aspose.drawing.imaging/encoder) | Ein `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) Objekt, das den global eindeutigen Bezeichner der Parameterkategorie kapselt. |
| value | long[] | Ein Array von 64‑Bit‑Ganzzahlen, das die im [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) Objekt gespeicherten Werte angibt. Die Ganzzahlen im Array müssen nicht negativ sein. Die 64‑Bit‑Ganzzahlen werden in 32‑Bit‑Ganzzahlen konvertiert, bevor sie im [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) Objekt gespeichert werden. |

### EncoderParameter(Encoder encoder, int[] numerator, int[] denominator) {#EncoderParameter-com.aspose.drawing.imaging.Encoder-int---int---}
```
public EncoderParameter(Encoder encoder, int[] numerator, int[] denominator)
```


Initialisiert eine neue Instanz der [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter)-Klasse mit dem angegebenen `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-))-Objekt und zwei Arrays von 32‑Bit‑Ganzzahlen. Die beiden Arrays stellen ein Array von Brüchen dar. Setzt die Eigenschaft `P:EncoderParameter.ValueType` auf `EncoderParameterValueType.ValueTypeRational` und setzt die Eigenschaft `P:EncoderParameter.NumberOfValues` auf die Anzahl der Elemente im `numerator`‑Array, das dieselbe Anzahl von Elementen wie das `denominator`‑Array haben muss.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| encoder | [Encoder](../../com.aspose.drawing.imaging/encoder) | Ein `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) Objekt, das den global eindeutigen Bezeichner der Parameterkategorie kapselt. |
| Zähler | int[] | Ein Array von 32‑Bit‑Ganzzahlen, das die Zähler der Brüche angibt. Die Ganzzahlen im Array müssen nichtnegativ sein. |
| Nenner | int[] | Ein Array von 32‑Bit‑Ganzzahlen, das die Nenner der Brüche angibt. Die Ganzzahlen im Array müssen nichtnegativ sein. Ein Nenner an einem bestimmten Index wird mit dem Zähler desselben Indexes gepaart. |

### EncoderParameter(Encoder encoder, long[] rangebegin, long[] rangeend) {#EncoderParameter-com.aspose.drawing.imaging.Encoder-long---long---}
```
public EncoderParameter(Encoder encoder, long[] rangebegin, long[] rangeend)
```


Initialisiert eine neue Instanz der [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter)-Klasse mit dem angegebenen `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-))-Objekt und zwei Arrays von 64‑Bit‑Ganzzahlen. Die beiden Arrays stellen ein Array von Ganzzahlbereichen dar. Setzt die Eigenschaft `P:EncoderParameter.ValueType` auf `EncoderParameterValueType.ValueTypeLongRange` und setzt die Eigenschaft `P:EncoderParameter.NumberOfValues` auf die Anzahl der Elemente im `rangebegin`‑Array, das dieselbe Anzahl von Elementen wie das `rangeend`‑Array haben muss.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| encoder | [Encoder](../../com.aspose.drawing.imaging/encoder) | Ein `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) Objekt, das den global eindeutigen Bezeichner der Parameterkategorie kapselt. |
| rangebegin | long[] | Ein Array von 64‑Bit‑Ganzzahlen, das die Minimalwerte für die Ganzzahlbereiche angibt. Die Ganzzahlen im Array müssen nichtnegativ sein. Die 64‑Bit‑Ganzzahlen werden vor dem Speichern im [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter)-Objekt in 32‑Bit‑Ganzzahlen konvertiert. |
| rangeend | long[] | Ein Array von 64‑Bit‑Ganzzahlen, das die Maximalwerte für die Ganzzahlbereiche angibt. Die Ganzzahlen im Array müssen nichtnegativ sein. Die 64‑Bit‑Ganzzahlen werden vor dem Speichern im [EncoderParameters](../../com.aspose.drawing.imaging/encoderparameters)-Objekt in 32‑Bit‑Ganzzahlen konvertiert. Ein Maximalwert an einem bestimmten Index wird mit dem Minimalwert desselben Indexes gepaart. |

### EncoderParameter(Encoder encoder, int[] numerator1, int[] denominator1, int[] numerator2, int[] denominator2) {#EncoderParameter-com.aspose.drawing.imaging.Encoder-int---int---int---int---}
```
public EncoderParameter(Encoder encoder, int[] numerator1, int[] denominator1, int[] numerator2, int[] denominator2)
```


Initialisiert eine neue Instanz der [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter)-Klasse mit dem angegebenen `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-))-Objekt und vier Arrays von 32‑Bit‑Ganzzahlen. Die vier Arrays stellen ein Array rationaler Bereiche dar. Ein rationaler Bereich ist die Menge aller Brüche von einem minimalen Bruchwert bis zu einem maximalen Bruchwert. Setzt die Eigenschaft `P:EncoderParameter.ValueType` auf `EncoderParameterValueType.ValueTypeRationalRange` und setzt die Eigenschaft `P:EncoderParameter.NumberOfValues` auf die Anzahl der Elemente im `numerator1`‑Array, das dieselbe Anzahl von Elementen wie die anderen drei Arrays haben muss.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| encoder | [Encoder](../../com.aspose.drawing.imaging/encoder) | Ein `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) Objekt, das den global eindeutigen Bezeichner der Parameterkategorie kapselt. |
| numerator1 | int[] | Ein Array von 32‑Bit‑Ganzzahlen, das die Zähler der Minimalwerte für die Bereiche angibt. Die Ganzzahlen im Array müssen nicht negativ sein. |
| denominator1 | int[] | Ein Array von 32‑Bit‑Ganzzahlen, das die Nenner der Minimalwerte für die Bereiche angibt. Die Ganzzahlen im Array müssen nicht negativ sein. |
| numerator2 | int[] | Ein Array von 32‑Bit‑Ganzzahlen, das die Zähler der Maximalwerte für die Bereiche angibt. Die Ganzzahlen im Array müssen nicht negativ sein. |
| denominator2 | int[] | Ein Array von 32‑Bit‑Ganzzahlen, das die Nenner der Maximalwerte für die Bereiche angibt. Die Ganzzahlen im Array müssen nicht negativ sein. |

### EncoderParameter(Encoder encoder, int numberOfValues, int type, int value) {#EncoderParameter-com.aspose.drawing.imaging.Encoder-int-int-int-}
```
public EncoderParameter(Encoder encoder, int numberOfValues, int type, int value)
```


Initialisiert eine neue Instanz der [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) Klasse mit dem angegebenen `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) Objekt und drei Ganzzahlen, die die Anzahl der Werte, den Datentyp der Werte und einen Zeiger auf die im [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) Objekt gespeicherten Werte angeben.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| encoder | [Encoder](../../com.aspose.drawing.imaging/encoder) | Ein `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) Objekt, das den global eindeutigen Bezeichner der Parameterkategorie kapselt. |
| numberOfValues | int | Eine Ganzzahl, die die Anzahl der im [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter)-Objekt gespeicherten Werte angibt. Die Eigenschaft `P:EncoderParameter.NumberOfValues` wird auf diesen Wert gesetzt. |
| type | int | Ein Mitglied der Aufzählung `EncoderParameterValueType`, das den Datentyp der im [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter)-Objekt gespeicherten Werte angibt. Die Eigenschaften Type und `P:EncoderParameter.ValueType` werden auf diesen Wert gesetzt. |
| value | int | Ein Zeiger auf ein Array von Werten des Typs, der durch den Parameter `type` angegeben wird. |

### getEncoder() {#getEncoder--}
```
public Encoder getEncoder()
```


Liest oder setzt das `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-))-Objekt, das mit diesem [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter)-Objekt verknüpft ist. Das `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-))-Objekt kapselt die global eindeutige Kennung (GUID), die die Kategorie (z. B. `Encoder.Quality`, `Encoder.ColorDepth` oder `Encoder.Compression`) des in diesem [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter)-Objekts gespeicherten Parameters angibt.

**Returns:**
[Encoder](../../com.aspose.drawing.imaging/encoder)
### setEncoder(Encoder value) {#setEncoder-com.aspose.drawing.imaging.Encoder-}
```
public void setEncoder(Encoder value)
```


Liest oder setzt das `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-))-Objekt, das mit diesem [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter)-Objekt verknüpft ist. Das `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-))-Objekt kapselt die global eindeutige Kennung (GUID), die die Kategorie (z. B. `Encoder.Quality`, `Encoder.ColorDepth` oder `Encoder.Compression`) des in diesem [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter)-Objekts gespeicherten Parameters angibt.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| value | [Encoder](../../com.aspose.drawing.imaging/encoder) |  |

### getNumberOfValues() {#getNumberOfValues--}
```
public int getNumberOfValues()
```


Liest die Anzahl der Elemente im Werte‑Array, das in diesem [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) Objekt gespeichert ist.

**Returns:**
int
### dispose() {#dispose--}
```
public void dispose()
```


Gibt alle von diesem [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) Objekt verwendeten Ressourcen frei.

