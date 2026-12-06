---
title: "EncoderParameter"
second_title: "Riferimento API di Aspose.Drawing per Java"
description: "Usato per passare un valore o un array di valori a un codificatore di immagini."
type: docs
weight: 20
url: /it/java/com.aspose.drawing.imaging/encoderparameter/
---
**Inheritance:**
java.lang.Object

**All Implemented Interfaces:**
com.aspose.ms.System.IDisposable
```
public final class EncoderParameter implements System.IDisposable
```

Utilizzato per passare un valore, o un array di valori, a un codificatore di immagine.
## Costruttori

| Costruttore | Descrizione |
| --- | --- |
| [EncoderParameter(Encoder encoder, byte value)](#EncoderParameter-com.aspose.drawing.imaging.Encoder-byte-) | Inizializza una nuova istanza della classe [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) con l'oggetto `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) specificato e un intero senza segno a 8 bit. |
| [EncoderParameter(Encoder encoder, byte value, boolean undefined)](#EncoderParameter-com.aspose.drawing.imaging.Encoder-byte-boolean-) | Inizializza una nuova istanza della classe [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) con l'oggetto `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) specificato e un valore a 8 bit. |
| [EncoderParameter(Encoder encoder, short value)](#EncoderParameter-com.aspose.drawing.imaging.Encoder-short-) | Inizializza una nuova istanza della classe [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) con l'oggetto `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) specificato e un intero a 16 bit. |
| [EncoderParameter(Encoder encoder, long value)](#EncoderParameter-com.aspose.drawing.imaging.Encoder-long-) | Inizializza una nuova istanza della classe [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) con l'oggetto `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) specificato e un intero a 64 bit. |
| [EncoderParameter(Encoder encoder, int numerator, int denominator)](#EncoderParameter-com.aspose.drawing.imaging.Encoder-int-int-) | Inizializza una nuova istanza della classe [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) con l'oggetto \{@link \#\#System\} specificato e una coppia di interi a 32 bit. |
| [EncoderParameter(Encoder encoder, long rangebegin, long rangeend)](#EncoderParameter-com.aspose.drawing.imaging.Encoder-long-long-) | Inizializza una nuova istanza della classe [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) con l'oggetto `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) specificato e una coppia di interi a 64 bit. |
| [EncoderParameter(Encoder encoder, int numerator1, int demoninator1, int numerator2, int demoninator2)](#EncoderParameter-com.aspose.drawing.imaging.Encoder-int-int-int-int-) | Inizializza una nuova istanza della classe [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) con l'oggetto `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) specificato e quattro interi a 32 bit. |
| [EncoderParameter(Encoder encoder, String value)](#EncoderParameter-com.aspose.drawing.imaging.Encoder-java.lang.String-) | Inizializza una nuova istanza della classe [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) con l'oggetto `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) specificato e una stringa di caratteri. |
| [EncoderParameter(Encoder encoder, byte[] value)](#EncoderParameter-com.aspose.drawing.imaging.Encoder-byte---) | Inizializza una nuova istanza della classe [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) con l'oggetto `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) specificato e un array di interi senza segno a 8 bit. |
| [EncoderParameter(Encoder encoder, byte[] value, boolean undefined)](#EncoderParameter-com.aspose.drawing.imaging.Encoder-byte---boolean-) | Inizializza una nuova istanza della classe [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) con l'oggetto `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) specificato e un array di byte. |
| [EncoderParameter(Encoder encoder, short[] value)](#EncoderParameter-com.aspose.drawing.imaging.Encoder-short---) | Inizializza una nuova istanza della classe [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) con l'oggetto `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) specificato e un array di interi a 16 bit. |
| [EncoderParameter(Encoder encoder, long[] value)](#EncoderParameter-com.aspose.drawing.imaging.Encoder-long---) | Inizializza una nuova istanza della classe [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) con l'oggetto `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) specificato e un array di interi a 64 bit. |
| [EncoderParameter(Encoder encoder, int[] numerator, int[] denominator)](#EncoderParameter-com.aspose.drawing.imaging.Encoder-int---int---) | Inizializza una nuova istanza della classe [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) con l'oggetto `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) specificato e due array di interi a 32 bit. |
| [EncoderParameter(Encoder encoder, long[] rangebegin, long[] rangeend)](#EncoderParameter-com.aspose.drawing.imaging.Encoder-long---long---) | Inizializza una nuova istanza della classe [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) con l'oggetto `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) specificato e due array di interi a 64 bit. |
| [EncoderParameter(Encoder encoder, int[] numerator1, int[] denominator1, int[] numerator2, int[] denominator2)](#EncoderParameter-com.aspose.drawing.imaging.Encoder-int---int---int---int---) | Inizializza una nuova istanza della classe [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) con l'oggetto `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) specificato e quattro array di interi a 32 bit. |
| [EncoderParameter(Encoder encoder, int numberOfValues, int type, int value)](#EncoderParameter-com.aspose.drawing.imaging.Encoder-int-int-int-) | Inizializza una nuova istanza della classe [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) con l'oggetto `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) specificato e tre interi che specificano il numero di valori, il tipo di dati dei valori e un puntatore ai valori memorizzati nell'oggetto [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter). |
## Metodi

| Metodo | Descrizione |
| --- | --- |
| [getEncoder()](#getEncoder--) | Ottiene o imposta l'oggetto `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) associato a questo oggetto [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter). |
| [setEncoder(Encoder value)](#setEncoder-com.aspose.drawing.imaging.Encoder-) | Ottiene o imposta l'oggetto `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) associato a questo oggetto [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter). |
| [getNumberOfValues()](#getNumberOfValues--) | Restituisce il numero di elementi nell'array di valori memorizzato in questo oggetto [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter). |
| [dispose()](#dispose--) | Rilascia tutte le risorse utilizzate da questo oggetto [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter). |
### EncoderParameter(Encoder encoder, byte value) {#EncoderParameter-com.aspose.drawing.imaging.Encoder-byte-}
```
public EncoderParameter(Encoder encoder, byte value)
```


Inizializza una nuova istanza della classe [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) con l'oggetto `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) specificato e un intero senza segno a 8 bit. Imposta la proprietà `EncoderParameter.ValueType` su `EncoderParameterValueType.ValueTypeByte` e imposta la proprietà `EncoderParameter.NumberOfValues` su 1.

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| encoder | [Encoder](../../com.aspose.drawing.imaging/encoder) | Un oggetto `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) che incapsula l'identificatore univoco globale della categoria del parametro. |
| value | byte | Un intero senza segno a 8 bit che specifica il valore memorizzato nell'oggetto [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter). |

### EncoderParameter(Encoder encoder, byte value, boolean undefined) {#EncoderParameter-com.aspose.drawing.imaging.Encoder-byte-boolean-}
```
public EncoderParameter(Encoder encoder, byte value, boolean undefined)
```


Inizializza una nuova istanza della classe [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) con l'oggetto `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) specificato e un valore a 8 bit. Imposta la proprietà `EncoderParameter.ValueType` su `EncoderParameterValueType.ValueTypeUndefined` o `EncoderParameterValueType.ValueTypeByte` e imposta la proprietà `EncoderParameter.NumberOfValues` su 1.

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| encoder | [Encoder](../../com.aspose.drawing.imaging/encoder) | Un oggetto `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) che incapsula l'identificatore univoco globale della categoria del parametro. |
| value | byte | Un byte che specifica il valore memorizzato nell'oggetto [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter). |
| non definito | boolean | Se true, la proprietà `EncoderParameter.ValueType` è impostata su `EncoderParameterValueType.ValueTypeUndefined`; altrimenti, la proprietà `EncoderParameter.ValueType` è impostata su `EncoderParameterValueType.ValueTypeByte`. |

### EncoderParameter(Encoder encoder, short value) {#EncoderParameter-com.aspose.drawing.imaging.Encoder-short-}
```
public EncoderParameter(Encoder encoder, short value)
```


Inizializza una nuova istanza della classe [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) con l'oggetto `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) specificato e un intero a 16 bit. Imposta la proprietà `EncoderParameter.ValueType` su `EncoderParameterValueType.ValueTypeShort` e imposta la proprietà `EncoderParameter.NumberOfValues` su 1.

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| encoder | [Encoder](../../com.aspose.drawing.imaging/encoder) | Un oggetto `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) che incapsula l'identificatore univoco globale della categoria del parametro. |
| value | short | Un intero a 16 bit che specifica il valore memorizzato nell'oggetto [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter). Deve essere non negativo. |

### EncoderParameter(Encoder encoder, long value) {#EncoderParameter-com.aspose.drawing.imaging.Encoder-long-}
```
public EncoderParameter(Encoder encoder, long value)
```


Inizializza una nuova istanza della classe [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) con l'oggetto `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) specificato e un intero a 64 bit. Imposta la proprietà `EncoderParameter.ValueType` su `EncoderParameterValueType.ValueTypeLong` (32 bit) e imposta la proprietà `EncoderParameter.NumberOfValues` su 1.

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| encoder | [Encoder](../../com.aspose.drawing.imaging/encoder) | Un oggetto `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) che incapsula l'identificatore univoco globale della categoria del parametro. |
| value | long | Un intero a 64 bit che specifica il valore memorizzato nell'oggetto [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter). Deve essere non negativo. Questo parametro viene convertito in un intero a 32 bit prima di essere memorizzato nell'oggetto [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter). |

### EncoderParameter(Encoder encoder, int numerator, int denominator) {#EncoderParameter-com.aspose.drawing.imaging.Encoder-int-int-}
```
public EncoderParameter(Encoder encoder, int numerator, int denominator)
```


Inizializza una nuova istanza della classe [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) con l'oggetto \{@link \#\#System\} specificato e una coppia di interi a 32 bit. La coppia di interi rappresenta una frazione, il primo intero è il numeratore e il secondo intero è il denominatore. Imposta la proprietà `EncoderParameter.ValueType` su `EncoderParameterValueType.ValueTypeRational` e imposta la proprietà `EncoderParameter.NumberOfValues` su 1.

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| encoder | [Encoder](../../com.aspose.drawing.imaging/encoder) | Un oggetto `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) che incapsula l'identificatore univoco globale della categoria del parametro. |
| numeratore | int | Un intero a 32 bit che rappresenta il numeratore di una frazione. Deve essere non negativo. |
| denominatore | int | Un intero a 32 bit che rappresenta il denominatore di una frazione. Deve essere non negativo. |

### EncoderParameter(Encoder encoder, long rangebegin, long rangeend) {#EncoderParameter-com.aspose.drawing.imaging.Encoder-long-long-}
```
public EncoderParameter(Encoder encoder, long rangebegin, long rangeend)
```


Inizializza una nuova istanza della classe [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) con l'oggetto `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) specificato e una coppia di interi a 64 bit. La coppia di interi rappresenta un intervallo di interi, il primo intero è il numero più piccolo dell'intervallo e il secondo intero è il numero più grande dell'intervallo. Imposta la proprietà `EncoderParameter.ValueType` su `EncoderParameterValueType.ValueTypeLongRange` e imposta la proprietà `P:EncoderParameter.NumberOfValues` su 1.

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| encoder | [Encoder](../../com.aspose.drawing.imaging/encoder) | Un oggetto `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) che incapsula l'identificatore univoco globale della categoria del parametro. |
| rangebegin | long | Un intero a 64 bit che rappresenta il numero più piccolo in un intervallo di interi. Deve essere non negativo. Questo parametro viene convertito in un intero a 32 bit prima di essere memorizzato nell'oggetto [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter). |
| rangeend | long | Un intero a 64 bit che rappresenta il numero più grande in un intervallo di interi. Deve essere non negativo. Questo parametro viene convertito in un intero a 32 bit prima di essere memorizzato nell'oggetto [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter). |

### EncoderParameter(Encoder encoder, int numerator1, int demoninator1, int numerator2, int demoninator2) {#EncoderParameter-com.aspose.drawing.imaging.Encoder-int-int-int-int-}
```
public EncoderParameter(Encoder encoder, int numerator1, int demoninator1, int numerator2, int demoninator2)
```


Inizializza una nuova istanza della classe [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) con l'oggetto `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) specificato e quattro interi a 32 bit. I quattro interi rappresentano un intervallo di frazioni. I primi due interi rappresentano la frazione più piccola nell'intervallo, e i due restanti rappresentano la frazione più grande nell'intervallo. Imposta la proprietà `P:EncoderParameter.ValueType` su `EncoderParameterValueType.ValueTypeRationalRange` e imposta la proprietà `P:EncoderParameter.NumberOfValues` su 1.

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| encoder | [Encoder](../../com.aspose.drawing.imaging/encoder) | Un oggetto `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) che incapsula l'identificatore univoco globale della categoria del parametro. |
| numerator1 | int | Un intero a 32 bit che rappresenta il numeratore della frazione più piccola nell'intervallo. Deve essere non negativo. |
| demoninator1 | int | Un intero a 32 bit che rappresenta il denominatore della frazione più piccola nell'intervallo. Deve essere non negativo. |
| numerator2 | int | Un intero a 32 bit che rappresenta il numeratore della frazione più grande nell'intervallo. Deve essere non negativo. |
| demoninator2 | int | Un intero a 32 bit che rappresenta il denominatore della frazione più grande nell'intervallo. Deve essere non negativo. |

### EncoderParameter(Encoder encoder, String value) {#EncoderParameter-com.aspose.drawing.imaging.Encoder-java.lang.String-}
```
public EncoderParameter(Encoder encoder, String value)
```


Inizializza una nuova istanza della classe [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) con l'oggetto `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) specificato e una stringa di caratteri. La stringa viene convertita in una stringa ASCII terminata da null prima di essere memorizzata nell'oggetto [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter). Imposta la proprietà `P:EncoderParameter.ValueType` su `EncoderParameterValueType.ValueTypeAscii` e imposta la proprietà `P:EncoderParameter.NumberOfValues` sulla lunghezza della stringa ASCII includendo il terminatore NULL.

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| encoder | [Encoder](../../com.aspose.drawing.imaging/encoder) | Un oggetto `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) che incapsula l'identificatore univoco globale della categoria del parametro. |
| value | java.lang.String | Una stringa che specifica il valore memorizzato nell'oggetto [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter). |

### EncoderParameter(Encoder encoder, byte[] value) {#EncoderParameter-com.aspose.drawing.imaging.Encoder-byte---}
```
public EncoderParameter(Encoder encoder, byte[] value)
```


Inizializza una nuova istanza della classe [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) con l'oggetto `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) specificato e un array di interi senza segno a 8 bit. Imposta la proprietà `P:EncoderParameter.ValueType` su `EncoderParameterValueType.ValueTypeByte` e imposta la proprietà `P:EncoderParameter.NumberOfValues` sul numero di elementi nell'array.

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| encoder | [Encoder](../../com.aspose.drawing.imaging/encoder) | Un oggetto `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) che incapsula l'identificatore univoco globale della categoria del parametro. |
| value | byte[] | Un array di interi senza segno a 8 bit che specifica i valori memorizzati nell'oggetto [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter). |

### EncoderParameter(Encoder encoder, byte[] value, boolean undefined) {#EncoderParameter-com.aspose.drawing.imaging.Encoder-byte---boolean-}
```
public EncoderParameter(Encoder encoder, byte[] value, boolean undefined)
```


Inizializza una nuova istanza della classe [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) con l'oggetto `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) specificato e un array di byte. Imposta la proprietà `P:EncoderParameter.ValueType` su `EncoderParameterValueType.ValueTypeUndefined` o `EncoderParameterValueType.ValueTypeByte` e imposta la proprietà `P:EncoderParameter.NumberOfValues` sul numero di elementi nell'array.

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| encoder | [Encoder](../../com.aspose.drawing.imaging/encoder) | Un oggetto `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) che incapsula l'identificatore univoco globale della categoria del parametro. |
| value | byte[] | Un array di byte che specifica i valori memorizzati nell'oggetto [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter). |
| non definito | boolean | Se true, la proprietà `P:EncoderParameter.ValueType` è impostata su `EncoderParameterValueType.ValueTypeUndefined`; altrimenti, la proprietà `P:EncoderParameter.ValueType` è impostata su `EncoderParameterValueType.ValueTypeByte`. |

### EncoderParameter(Encoder encoder, short[] value) {#EncoderParameter-com.aspose.drawing.imaging.Encoder-short---}
```
public EncoderParameter(Encoder encoder, short[] value)
```


Inizializza una nuova istanza della classe [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) con l'oggetto `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) specificato e un array di interi a 16 bit. Imposta la proprietà `P:EncoderParameter.ValueType` su `EncoderParameterValueType.ValueTypeShort` e imposta la proprietà `P:EncoderParameter.NumberOfValues` sul numero di elementi nell'array.

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| encoder | [Encoder](../../com.aspose.drawing.imaging/encoder) | Un oggetto `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) che incapsula l'identificatore univoco globale della categoria del parametro. |
| value | short[] | Un array di interi a 16 bit che specifica i valori memorizzati nell'oggetto [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter). Gli interi nell'array devono essere non negativi. |

### EncoderParameter(Encoder encoder, long[] value) {#EncoderParameter-com.aspose.drawing.imaging.Encoder-long---}
```
public EncoderParameter(Encoder encoder, long[] value)
```


Inizializza una nuova istanza della classe [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) con l'oggetto `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) specificato e un array di interi a 64 bit. Imposta la proprietà `P:EncoderParameter.ValueType` su `EncoderParameterValueType.ValueTypeLong` (32 bit) e imposta la proprietà `P:EncoderParameter.NumberOfValues` sul numero di elementi nell'array.

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| encoder | [Encoder](../../com.aspose.drawing.imaging/encoder) | Un oggetto `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) che incapsula l'identificatore univoco globale della categoria del parametro. |
| value | long[] | Un array di interi a 64 bit che specifica i valori memorizzati nell'oggetto [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter). Gli interi nell'array devono essere non negativi. Gli interi a 64 bit vengono convertiti in interi a 32 bit prima di essere memorizzati nell'oggetto [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter). |

### EncoderParameter(Encoder encoder, int[] numerator, int[] denominator) {#EncoderParameter-com.aspose.drawing.imaging.Encoder-int---int---}
```
public EncoderParameter(Encoder encoder, int[] numerator, int[] denominator)
```


Inizializza una nuova istanza della classe [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) con l'oggetto `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) specificato e due array di interi a 32 bit. I due array rappresentano un array di frazioni. Imposta la proprietà `P:EncoderParameter.ValueType` su `EncoderParameterValueType.ValueTypeRational` e imposta la proprietà `P:EncoderParameter.NumberOfValues` sul numero di elementi nell'array `numerator`, che deve essere lo stesso del numero di elementi nell'array `denominator`.

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| encoder | [Encoder](../../com.aspose.drawing.imaging/encoder) | Un oggetto `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) che incapsula l'identificatore univoco globale della categoria del parametro. |
| numeratore | int[] | Un array di interi a 32 bit che specifica i numeratori delle frazioni. Gli interi nell'array devono essere non negativi. |
| denominatore | int[] | Un array di interi a 32 bit che specifica i denominatori delle frazioni. Gli interi nell'array devono essere non negativi. Un denominatore di un dato indice è associato al numeratore dello stesso indice. |

### EncoderParameter(Encoder encoder, long[] rangebegin, long[] rangeend) {#EncoderParameter-com.aspose.drawing.imaging.Encoder-long---long---}
```
public EncoderParameter(Encoder encoder, long[] rangebegin, long[] rangeend)
```


Inizializza una nuova istanza della classe [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) con l'oggetto `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) specificato e due array di interi a 64 bit. I due array rappresentano un intervallo di interi. Imposta la proprietà `P:EncoderParameter.ValueType` su `EncoderParameterValueType.ValueTypeLongRange` e imposta la proprietà `P:EncoderParameter.NumberOfValues` sul numero di elementi nell'array `rangebegin`, che deve essere lo stesso del numero di elementi nell'array `rangeend`.

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| encoder | [Encoder](../../com.aspose.drawing.imaging/encoder) | Un oggetto `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) che incapsula l'identificatore univoco globale della categoria del parametro. |
| rangebegin | long[] | Un array di interi a 64 bit che specifica i valori minimi per gli intervalli di interi. Gli interi nell'array devono essere non negativi. Gli interi a 64 bit vengono convertiti in interi a 32 bit prima di essere memorizzati nell'oggetto [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter). |
| rangeend | long[] | Un array di interi a 64 bit che specifica i valori massimi per gli intervalli di interi. Gli interi nell'array devono essere non negativi. Gli interi a 64 bit vengono convertiti in interi a 32 bit prima di essere memorizzati nell'oggetto [EncoderParameters](../../com.aspose.drawing.imaging/encoderparameters). Un valore massimo di un dato indice è associato al valore minimo dello stesso indice. |

### EncoderParameter(Encoder encoder, int[] numerator1, int[] denominator1, int[] numerator2, int[] denominator2) {#EncoderParameter-com.aspose.drawing.imaging.Encoder-int---int---int---int---}
```
public EncoderParameter(Encoder encoder, int[] numerator1, int[] denominator1, int[] numerator2, int[] denominator2)
```


Inizializza una nuova istanza della classe [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) con l'oggetto `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) specificato e quattro array di interi a 32 bit. I quattro array rappresentano intervalli razionali. Un intervallo razionale è l'insieme di tutte le frazioni da un valore frazionario minimo a un valore frazionario massimo. Imposta la proprietà `P:EncoderParameter.ValueType` su `EncoderParameterValueType.ValueTypeRationalRange` e imposta la proprietà `P:EncoderParameter.NumberOfValues` sul numero di elementi nell'array `numerator1`, che deve essere lo stesso del numero di elementi negli altri tre array.

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| encoder | [Encoder](../../com.aspose.drawing.imaging/encoder) | Un oggetto `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) che incapsula l'identificatore univoco globale della categoria del parametro. |
| numerator1 | int[] | Un array di interi a 32 bit che specifica i numeratori dei valori minimi per gli intervalli. Gli interi nell'array devono essere non negativi. |
| denominator1 | int[] | Un array di interi a 32 bit che specifica i denominatori dei valori minimi per gli intervalli. Gli interi nell'array devono essere non negativi. |
| numerator2 | int[] | Un array di interi a 32 bit che specifica i numeratori dei valori massimi per gli intervalli. Gli interi nell'array devono essere non negativi. |
| denominator2 | int[] | Un array di interi a 32 bit che specifica i denominatori dei valori massimi per gli intervalli. Gli interi nell'array devono essere non negativi. |

### EncoderParameter(Encoder encoder, int numberOfValues, int type, int value) {#EncoderParameter-com.aspose.drawing.imaging.Encoder-int-int-int-}
```
public EncoderParameter(Encoder encoder, int numberOfValues, int type, int value)
```


Inizializza una nuova istanza della classe [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) con l'oggetto `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) specificato e tre interi che specificano il numero di valori, il tipo di dati dei valori e un puntatore ai valori memorizzati nell'oggetto [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter).

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| encoder | [Encoder](../../com.aspose.drawing.imaging/encoder) | Un oggetto `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) che incapsula l'identificatore univoco globale della categoria del parametro. |
| numberOfValues | int | Un intero che specifica il numero di valori memorizzati nell'oggetto [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter). La proprietà `P:EncoderParameter.NumberOfValues` è impostata a questo valore. |
| type | int | Un membro dell'enumerazione `EncoderParameterValueType` che specifica il tipo di dati dei valori memorizzati nell'oggetto [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter). Le proprietà Type e `P:EncoderParameter.ValueType` sono impostate a questo valore. |
| value | int | Un puntatore a un array di valori del tipo specificato dal parametro `type`. |

### getEncoder() {#getEncoder--}
```
public Encoder getEncoder()
```


Ottiene o imposta l'oggetto `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) associato a questo oggetto [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter). L'oggetto `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) incapsula l'identificatore unico globale (GUID) che specifica la categoria (ad esempio `Encoder.Quality`, `Encoder.ColorDepth` o `Encoder.Compression`) del parametro memorizzato in questo oggetto [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter).

**Returns:**
[Encoder](../../com.aspose.drawing.imaging/encoder)
### setEncoder(Encoder value) {#setEncoder-com.aspose.drawing.imaging.Encoder-}
```
public void setEncoder(Encoder value)
```


Ottiene o imposta l'oggetto `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) associato a questo oggetto [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter). L'oggetto `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) incapsula l'identificatore unico globale (GUID) che specifica la categoria (ad esempio `Encoder.Quality`, `Encoder.ColorDepth` o `Encoder.Compression`) del parametro memorizzato in questo oggetto [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter).

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| value | [Encoder](../../com.aspose.drawing.imaging/encoder) |  |

### getNumberOfValues() {#getNumberOfValues--}
```
public int getNumberOfValues()
```


Restituisce il numero di elementi nell'array di valori memorizzato in questo oggetto [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter).

**Returns:**
int
### dispose() {#dispose--}
```
public void dispose()
```


Rilascia tutte le risorse utilizzate da questo oggetto [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter).

