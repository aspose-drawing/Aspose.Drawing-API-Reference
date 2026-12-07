---
title: "EncoderParameter"
second_title: "Référence de l'API Aspose.Drawing for Java"
description: "Utilisé pour transmettre une valeur ou un tableau de valeurs à un encodeur d'image."
type: docs
weight: 20
url: /fr/java/com.aspose.drawing.imaging/encoderparameter/
---
**Inheritance:**
java.lang.Object

**All Implemented Interfaces:**
com.aspose.ms.System.IDisposable
```
public final class EncoderParameter implements System.IDisposable
```

Utilisé pour transmettre une valeur, ou un tableau de valeurs, à un encodeur d'image.
## Constructeurs

| Constructeur | Description |
| --- | --- |
| [EncoderParameter(Encoder encoder, byte value)](#EncoderParameter-com.aspose.drawing.imaging.Encoder-byte-) | Initialise une nouvelle instance de la classe [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) avec l'objet `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) spécifié et un entier non signé de 8 bits. |
| [EncoderParameter(Encoder encoder, byte value, boolean undefined)](#EncoderParameter-com.aspose.drawing.imaging.Encoder-byte-boolean-) | Initialise une nouvelle instance de la classe [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) avec l'objet `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) spécifié et une valeur de 8 bits. |
| [EncoderParameter(Encoder encoder, short value)](#EncoderParameter-com.aspose.drawing.imaging.Encoder-short-) | Initialise une nouvelle instance de la classe [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) avec l'objet `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) spécifié et un entier de 16 bits. |
| [EncoderParameter(Encoder encoder, long value)](#EncoderParameter-com.aspose.drawing.imaging.Encoder-long-) | Initialise une nouvelle instance de la classe [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) avec l'objet `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) spécifié et un entier de 64 bits. |
| [EncoderParameter(Encoder encoder, int numerator, int denominator)](#EncoderParameter-com.aspose.drawing.imaging.Encoder-int-int-) | Initialise une nouvelle instance de la classe [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) avec l'objet \{@link \#\#System\} spécifié et une paire d'entiers de 32 bits. |
| [EncoderParameter(Encoder encoder, long rangebegin, long rangeend)](#EncoderParameter-com.aspose.drawing.imaging.Encoder-long-long-) | Initialise une nouvelle instance de la classe [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) avec l'objet `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) spécifié et une paire d'entiers de 64 bits. |
| [EncoderParameter(Encoder encoder, int numerator1, int demoninator1, int numerator2, int demoninator2)](#EncoderParameter-com.aspose.drawing.imaging.Encoder-int-int-int-int-) | Initialise une nouvelle instance de la classe [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) avec l'objet `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) spécifié et quatre entiers de 32 bits. |
| [EncoderParameter(Encoder encoder, String value)](#EncoderParameter-com.aspose.drawing.imaging.Encoder-java.lang.String-) | Initialise une nouvelle instance de la classe [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) avec l'objet `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) spécifié et une chaîne de caractères. |
| [EncoderParameter(Encoder encoder, byte[] value)](#EncoderParameter-com.aspose.drawing.imaging.Encoder-byte---) | Initialise une nouvelle instance de la classe [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) avec l'objet `Encoder` spécifié et un tableau d'entiers non signés de 8 bits. |
| [EncoderParameter(Encoder encoder, byte[] value, boolean undefined)](#EncoderParameter-com.aspose.drawing.imaging.Encoder-byte---boolean-) | Initialise une nouvelle instance de la classe [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) avec l'objet `Encoder` spécifié et un tableau d'octets. |
| [EncoderParameter(Encoder encoder, short[] value)](#EncoderParameter-com.aspose.drawing.imaging.Encoder-short---) | Initialise une nouvelle instance de la classe [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) avec l'objet `Encoder` spécifié et un tableau d'entiers de 16 bits. |
| [EncoderParameter(Encoder encoder, long[] value)](#EncoderParameter-com.aspose.drawing.imaging.Encoder-long---) | Initialise une nouvelle instance de la classe [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) avec l'objet `Encoder` spécifié et un tableau d'entiers de 64 bits. |
| [EncoderParameter(Encoder encoder, int[] numerator, int[] denominator)](#EncoderParameter-com.aspose.drawing.imaging.Encoder-int---int---) | Initialise une nouvelle instance de la classe [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) avec l'objet `Encoder` spécifié et deux tableaux d'entiers de 32 bits. |
| [EncoderParameter(Encoder encoder, long[] rangebegin, long[] rangeend)](#EncoderParameter-com.aspose.drawing.imaging.Encoder-long---long---) | Initialise une nouvelle instance de la classe [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) avec l'objet `Encoder` spécifié et deux tableaux d'entiers de 64 bits. |
| [EncoderParameter(Encoder encoder, int[] numerator1, int[] denominator1, int[] numerator2, int[] denominator2)](#EncoderParameter-com.aspose.drawing.imaging.Encoder-int---int---int---int---) | Initialise une nouvelle instance de la classe [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) avec l'objet `Encoder` spécifié et quatre tableaux d'entiers de 32 bits. |
| [EncoderParameter(Encoder encoder, int numberOfValues, int type, int value)](#EncoderParameter-com.aspose.drawing.imaging.Encoder-int-int-int-) | Initialise une nouvelle instance de la classe [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) avec l'objet `Encoder` spécifié et trois entiers qui indiquent le nombre de valeurs, le type de données des valeurs et un pointeur vers les valeurs stockées dans l'objet [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter). |
## Méthodes

| Méthode | Description |
| --- | --- |
| [getEncoder()](#getEncoder--) | Obtient ou définit l'objet `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) associé à cet objet [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter). |
| [setEncoder(Encoder value)](#setEncoder-com.aspose.drawing.imaging.Encoder-) | Obtient ou définit l'objet `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) associé à cet objet [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter). |
| [getNumberOfValues()](#getNumberOfValues--) | Obtient le nombre d'éléments dans le tableau de valeurs stocké dans cet objet [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter). |
| [dispose()](#dispose--) | Libère toutes les ressources utilisées par cet objet [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter). |
### EncoderParameter(Encoder encoder, byte value) {#EncoderParameter-com.aspose.drawing.imaging.Encoder-byte-}
```
public EncoderParameter(Encoder encoder, byte value)
```


Initialise une nouvelle instance de la classe [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) avec l'objet `Encoder` spécifié et un entier non signé de 8 bits. Définit la propriété `EncoderParameter.ValueType` sur `EncoderParameterValueType.ValueTypeByte` et définit la propriété `EncoderParameter.NumberOfValues` sur 1.

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| encoder | [Encoder](../../com.aspose.drawing.imaging/encoder) | Un objet `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) qui encapsule l'identifiant unique global de la catégorie de paramètre. |
| value | byte | Un entier non signé de 8 bits qui spécifie la valeur stockée dans l'objet [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter). |

### EncoderParameter(Encoder encoder, byte value, boolean undefined) {#EncoderParameter-com.aspose.drawing.imaging.Encoder-byte-boolean-}
```
public EncoderParameter(Encoder encoder, byte value, boolean undefined)
```


Initialise une nouvelle instance de la classe [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) avec l'objet `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) spécifié et une valeur de 8 bits. Définit la propriété `EncoderParameter.ValueType` sur `EncoderParameterValueType.ValueTypeUndefined` ou `EncoderParameterValueType.ValueTypeByte`, et définit la propriété `EncoderParameter.NumberOfValues` sur 1.

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| encoder | [Encoder](../../com.aspose.drawing.imaging/encoder) | Un objet `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) qui encapsule l'identifiant unique global de la catégorie de paramètre. |
| value | byte | Un octet qui spécifie la valeur stockée dans l'objet [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter). |
| indéfini | boolean | Si vrai, la propriété `EncoderParameter.ValueType` est définie sur `EncoderParameterValueType.ValueTypeUndefined` ; sinon, la propriété `EncoderParameter.ValueType` est définie sur `EncoderParameterValueType.ValueTypeByte`. |

### EncoderParameter(Encoder encoder, short value) {#EncoderParameter-com.aspose.drawing.imaging.Encoder-short-}
```
public EncoderParameter(Encoder encoder, short value)
```


Initialise une nouvelle instance de la classe [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) avec l'objet `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) spécifié et un entier de 16 bits. Définit la propriété `EncoderParameter.ValueType` sur `EncoderParameterValueType.ValueTypeShort`, et définit la propriété `EncoderParameter.NumberOfValues` sur 1.

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| encoder | [Encoder](../../com.aspose.drawing.imaging/encoder) | Un objet `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) qui encapsule l'identifiant unique global de la catégorie de paramètre. |
| value | short | Un entier de 16 bits qui spécifie la valeur stockée dans l'objet [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter). Doit être non négatif. |

### EncoderParameter(Encoder encoder, long value) {#EncoderParameter-com.aspose.drawing.imaging.Encoder-long-}
```
public EncoderParameter(Encoder encoder, long value)
```


Initialise une nouvelle instance de la classe [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) avec l'objet `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) spécifié et un entier de 64 bits. Définit la propriété `EncoderParameter.ValueType` sur `EncoderParameterValueType.ValueTypeLong` (32 bits), et définit la propriété `EncoderParameter.NumberOfValues` sur 1.

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| encoder | [Encoder](../../com.aspose.drawing.imaging/encoder) | Un objet `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) qui encapsule l'identifiant unique global de la catégorie de paramètre. |
| value | long | Un entier de 64 bits qui spécifie la valeur stockée dans l'objet [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter). Doit être non négatif. Ce paramètre est converti en entier de 32 bits avant d'être stocké dans l'objet [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter). |

### EncoderParameter(Encoder encoder, int numerator, int denominator) {#EncoderParameter-com.aspose.drawing.imaging.Encoder-int-int-}
```
public EncoderParameter(Encoder encoder, int numerator, int denominator)
```


Initialise une nouvelle instance de la classe [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) avec l'objet \{@link \#\#System\} spécifié et une paire d'entiers de 32 bits. La paire d'entiers représente une fraction, le premier entier étant le numérateur, et le deuxième entier étant le dénominateur. Définit la propriété `EncoderParameter.ValueType` sur `EncoderParameterValueType.ValueTypeRational`, et définit la propriété `EncoderParameter.NumberOfValues` sur 1.

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| encoder | [Encoder](../../com.aspose.drawing.imaging/encoder) | Un objet `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) qui encapsule l'identifiant unique global de la catégorie de paramètre. |
| numérateur | int | Un entier de 32 bits qui représente le numérateur d'une fraction. Doit être non négatif. |
| dénominateur | int | Un entier de 32 bits qui représente le dénominateur d'une fraction. Doit être non négatif. |

### EncoderParameter(Encoder encoder, long rangebegin, long rangeend) {#EncoderParameter-com.aspose.drawing.imaging.Encoder-long-long-}
```
public EncoderParameter(Encoder encoder, long rangebegin, long rangeend)
```


Initialise une nouvelle instance de la classe [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) avec l'objet `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) spécifié et une paire d'entiers de 64 bits. La paire d'entiers représente une plage d'entiers, le premier entier étant le plus petit nombre de la plage, et le deuxième entier étant le plus grand nombre de la plage. Définit la propriété `EncoderParameter.ValueType` sur `EncoderParameterValueType.ValueTypeLongRange`, et définit la propriété `P:EncoderParameter.NumberOfValues` sur 1.

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| encoder | [Encoder](../../com.aspose.drawing.imaging/encoder) | Un objet `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) qui encapsule l'identifiant unique global de la catégorie de paramètre. |
| rangebegin | long | Un entier de 64 bits qui représente le plus petit nombre d'une plage d'entiers. Doit être non négatif. Ce paramètre est converti en entier de 32 bits avant d'être stocké dans l'objet [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter). |
| rangeend | long | Un entier de 64 bits qui représente le plus grand nombre d'une plage d'entiers. Doit être non négatif. Ce paramètre est converti en entier de 32 bits avant d'être stocké dans l'objet [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter). |

### EncoderParameter(Encoder encoder, int numerator1, int demoninator1, int numerator2, int demoninator2) {#EncoderParameter-com.aspose.drawing.imaging.Encoder-int-int-int-int-}
```
public EncoderParameter(Encoder encoder, int numerator1, int demoninator1, int numerator2, int demoninator2)
```


Initialise une nouvelle instance de la classe [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) avec l'objet `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) spécifié et quatre entiers 32 bits. Les quatre entiers représentent une plage de fractions. Les deux premiers entiers représentent la plus petite fraction de la plage, et les deux entiers restants représentent la plus grande fraction de la plage. Définit la propriété `P:EncoderParameter.ValueType` sur `EncoderParameterValueType.ValueTypeRationalRange` et définit la propriété `P:EncoderParameter.NumberOfValues` sur 1.

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| encoder | [Encoder](../../com.aspose.drawing.imaging/encoder) | Un objet `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) qui encapsule l'identifiant unique global de la catégorie de paramètre. |
| numerator1 | int | Un entier 32 bits qui représente le numérateur de la plus petite fraction de la plage. Doit être non négatif. |
| demoninator1 | int | Un entier 32 bits qui représente le dénominateur de la plus petite fraction de la plage. Doit être non négatif. |
| numerator2 | int | Un entier 32 bits qui représente le numérateur de la plus grande fraction de la plage. Doit être non négatif. |
| demoninator2 | int | Un entier 32 bits qui représente le dénominateur de la plus grande fraction de la plage. Doit être non négatif. |

### EncoderParameter(Encoder encoder, String value) {#EncoderParameter-com.aspose.drawing.imaging.Encoder-java.lang.String-}
```
public EncoderParameter(Encoder encoder, String value)
```


Initialise une nouvelle instance de la classe [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) avec l'objet `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) spécifié et une chaîne de caractères. La chaîne est convertie en une chaîne ASCII terminée par un caractère nul avant d'être stockée dans l'objet [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter). Définit la propriété `P:EncoderParameter.ValueType` sur `EncoderParameterValueType.ValueTypeAscii` et définit la propriété `P:EncoderParameter.NumberOfValues` sur la longueur de la chaîne ASCII incluant le terminateur NULL.

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| encoder | [Encoder](../../com.aspose.drawing.imaging/encoder) | Un objet `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) qui encapsule l'identifiant unique global de la catégorie de paramètre. |
| value | java.lang.String | Une chaîne qui spécifie la valeur stockée dans l'objet [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter). |

### EncoderParameter(Encoder encoder, byte[] value) {#EncoderParameter-com.aspose.drawing.imaging.Encoder-byte---}
```
public EncoderParameter(Encoder encoder, byte[] value)
```


Initialise une nouvelle instance de la classe [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) avec l'objet `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) spécifié et un tableau d'entiers non signés de 8 bits. Définit la propriété `P:EncoderParameter.ValueType` sur `EncoderParameterValueType.ValueTypeByte` et définit la propriété `P:EncoderParameter.NumberOfValues` sur le nombre d'éléments du tableau.

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| encoder | [Encoder](../../com.aspose.drawing.imaging/encoder) | Un objet `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) qui encapsule l'identifiant unique global de la catégorie de paramètre. |
| value | byte[] | Un tableau d'entiers non signés de 8 bits qui spécifie les valeurs stockées dans l'objet [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter). |

### EncoderParameter(Encoder encoder, byte[] value, boolean undefined) {#EncoderParameter-com.aspose.drawing.imaging.Encoder-byte---boolean-}
```
public EncoderParameter(Encoder encoder, byte[] value, boolean undefined)
```


Initialise une nouvelle instance de la classe [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) avec l'objet `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) spécifié et un tableau d'octets. Définit la propriété `P:EncoderParameter.ValueType` sur `EncoderParameterValueType.ValueTypeUndefined` ou `EncoderParameterValueType.ValueTypeByte` et définit la propriété `P:EncoderParameter.NumberOfValues` sur le nombre d'éléments du tableau.

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| encoder | [Encoder](../../com.aspose.drawing.imaging/encoder) | Un objet `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) qui encapsule l'identifiant unique global de la catégorie de paramètre. |
| value | byte[] | Un tableau d'octets qui spécifie les valeurs stockées dans l'objet [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter). |
| indéfini | boolean | Si vrai, la propriété `P:EncoderParameter.ValueType` est définie sur `EncoderParameterValueType.ValueTypeUndefined` ; sinon, la propriété `P:EncoderParameter.ValueType` est définie sur `EncoderParameterValueType.ValueTypeByte`. |

### EncoderParameter(Encoder encoder, short[] value) {#EncoderParameter-com.aspose.drawing.imaging.Encoder-short---}
```
public EncoderParameter(Encoder encoder, short[] value)
```


Initialise une nouvelle instance de la classe [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) avec l'objet `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) spécifié et un tableau d'entiers de 16 bits. Définit la propriété `P:EncoderParameter.ValueType` sur `EncoderParameterValueType.ValueTypeShort` et définit la propriété `P:EncoderParameter.NumberOfValues` sur le nombre d'éléments du tableau.

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| encoder | [Encoder](../../com.aspose.drawing.imaging/encoder) | Un objet `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) qui encapsule l'identifiant unique global de la catégorie de paramètre. |
| value | short[] | Un tableau d'entiers 16 bits qui spécifie les valeurs stockées dans l'objet [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter). Les entiers du tableau doivent être non négatifs. |

### EncoderParameter(Encoder encoder, long[] value) {#EncoderParameter-com.aspose.drawing.imaging.Encoder-long---}
```
public EncoderParameter(Encoder encoder, long[] value)
```


Initialise une nouvelle instance de la classe [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) avec l'objet `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) spécifié et un tableau d'entiers 64 bits. Définit la propriété `P:EncoderParameter.ValueType` sur `EncoderParameterValueType.ValueTypeLong` (32 bits) et définit la propriété `P:EncoderParameter.NumberOfValues` sur le nombre d'éléments du tableau.

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| encoder | [Encoder](../../com.aspose.drawing.imaging/encoder) | Un objet `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) qui encapsule l'identifiant unique global de la catégorie de paramètre. |
| value | long[] | Un tableau d'entiers 64 bits qui spécifie les valeurs stockées dans l'objet [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter). Les entiers du tableau doivent être non négatifs. Les entiers 64 bits sont convertis en entiers 32 bits avant d'être stockés dans l'objet [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter). |

### EncoderParameter(Encoder encoder, int[] numerator, int[] denominator) {#EncoderParameter-com.aspose.drawing.imaging.Encoder-int---int---}
```
public EncoderParameter(Encoder encoder, int[] numerator, int[] denominator)
```


Initialise une nouvelle instance de la classe [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) avec l'objet `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) spécifié et deux tableaux d'entiers 32 bits. Les deux tableaux représentent un tableau de fractions. Définit la propriété `P:EncoderParameter.ValueType` sur `EncoderParameterValueType.ValueTypeRational` et définit la propriété `P:EncoderParameter.NumberOfValues` sur le nombre d'éléments du tableau `numerator`, qui doit être identique au nombre d'éléments du tableau `denominator`.

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| encoder | [Encoder](../../com.aspose.drawing.imaging/encoder) | Un objet `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) qui encapsule l'identifiant unique global de la catégorie de paramètre. |
| numérateur | int[] | Un tableau d'entiers 32 bits qui spécifie les numérateurs des fractions. Les entiers du tableau doivent être non négatifs. |
| dénominateur | int[] | Un tableau d'entiers 32 bits qui spécifie les dénominateurs des fractions. Les entiers du tableau doivent être non négatifs. Un dénominateur à un indice donné est associé au numérateur du même indice. |

### EncoderParameter(Encoder encoder, long[] rangebegin, long[] rangeend) {#EncoderParameter-com.aspose.drawing.imaging.Encoder-long---long---}
```
public EncoderParameter(Encoder encoder, long[] rangebegin, long[] rangeend)
```


Initialise une nouvelle instance de la classe [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) avec l'objet `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) spécifié et deux tableaux d'entiers 64 bits. Les deux tableaux représentent des plages d'entiers. Définit la propriété `P:EncoderParameter.ValueType` sur `EncoderParameterValueType.ValueTypeLongRange` et définit la propriété `P:EncoderParameter.NumberOfValues` sur le nombre d'éléments du tableau `rangebegin`, qui doit être identique au nombre d'éléments du tableau `rangeend`.

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| encoder | [Encoder](../../com.aspose.drawing.imaging/encoder) | Un objet `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) qui encapsule l'identifiant unique global de la catégorie de paramètre. |
| rangebegin | long[] | Un tableau d'entiers 64 bits qui spécifie les valeurs minimales pour les plages d'entiers. Les entiers du tableau doivent être non négatifs. Les entiers 64 bits sont convertis en entiers 32 bits avant d'être stockés dans l'objet [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter). |
| rangeend | long[] | Un tableau d'entiers 64 bits qui spécifie les valeurs maximales pour les plages d'entiers. Les entiers du tableau doivent être non négatifs. Les entiers 64 bits sont convertis en entiers 32 bits avant d'être stockés dans l'objet [EncoderParameters](../../com.aspose.drawing.imaging/encoderparameters). Une valeur maximale à un indice donné est associée à la valeur minimale du même indice. |

### EncoderParameter(Encoder encoder, int[] numerator1, int[] denominator1, int[] numerator2, int[] denominator2) {#EncoderParameter-com.aspose.drawing.imaging.Encoder-int---int---int---int---}
```
public EncoderParameter(Encoder encoder, int[] numerator1, int[] denominator1, int[] numerator2, int[] denominator2)
```


Initialise une nouvelle instance de la classe [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) avec l'objet `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) spécifié et quatre tableaux d'entiers 32 bits. Les quatre tableaux représentent des plages rationnelles. Une plage rationnelle est l'ensemble de toutes les fractions d'une valeur fractionnaire minimale à une valeur fractionnaire maximale. Définit la propriété `P:EncoderParameter.ValueType` sur `EncoderParameterValueType.ValueTypeRationalRange` et définit la propriété `P:EncoderParameter.NumberOfValues` sur le nombre d'éléments du tableau `numerator1`, qui doit être identique au nombre d'éléments des trois autres tableaux.

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| encoder | [Encoder](../../com.aspose.drawing.imaging/encoder) | Un objet `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) qui encapsule l'identifiant unique global de la catégorie de paramètre. |
| numerator1 | int[] | Un tableau d'entiers 32 bits qui spécifie les numérateurs des valeurs minimales pour les intervalles. Les entiers du tableau doivent être non négatifs. |
| denominator1 | int[] | Un tableau d'entiers 32 bits qui spécifie les dénominateurs des valeurs minimales pour les intervalles. Les entiers du tableau doivent être non négatifs. |
| numerator2 | int[] | Un tableau d'entiers 32 bits qui spécifie les numérateurs des valeurs maximales pour les intervalles. Les entiers du tableau doivent être non négatifs. |
| denominator2 | int[] | Un tableau d'entiers 32 bits qui spécifie les dénominateurs des valeurs maximales pour les intervalles. Les entiers du tableau doivent être non négatifs. |

### EncoderParameter(Encoder encoder, int numberOfValues, int type, int value) {#EncoderParameter-com.aspose.drawing.imaging.Encoder-int-int-int-}
```
public EncoderParameter(Encoder encoder, int numberOfValues, int type, int value)
```


Initialise une nouvelle instance de la classe [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) avec l'objet `Encoder` spécifié et trois entiers qui indiquent le nombre de valeurs, le type de données des valeurs et un pointeur vers les valeurs stockées dans l'objet [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter).

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| encoder | [Encoder](../../com.aspose.drawing.imaging/encoder) | Un objet `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) qui encapsule l'identifiant unique global de la catégorie de paramètre. |
| numberOfValues | int | Un entier qui spécifie le nombre de valeurs stockées dans l'objet [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter). La propriété `P:EncoderParameter.NumberOfValues` est définie sur cette valeur. |
| type | int | Un membre de l'énumération `EncoderParameterValueType` qui spécifie le type de données des valeurs stockées dans l'objet [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter). Les propriétés Type et `P:EncoderParameter.ValueType` sont définies sur cette valeur. |
| value | int | Un pointeur vers un tableau de valeurs du type spécifié par le paramètre `type`. |

### getEncoder() {#getEncoder--}
```
public Encoder getEncoder()
```


Obtient ou définit l'objet `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) associé à cet objet [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter). L'objet `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) encapsule l'identifiant unique global (GUID) qui spécifie la catégorie (par exemple `Encoder.Quality`, `Encoder.ColorDepth` ou `Encoder.Compression`) du paramètre stocké dans cet objet [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter).

**Returns:**
[Encoder](../../com.aspose.drawing.imaging/encoder)
### setEncoder(Encoder value) {#setEncoder-com.aspose.drawing.imaging.Encoder-}
```
public void setEncoder(Encoder value)
```


Obtient ou définit l'objet `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) associé à cet objet [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter). L'objet `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) encapsule l'identifiant unique global (GUID) qui spécifie la catégorie (par exemple `Encoder.Quality`, `Encoder.ColorDepth` ou `Encoder.Compression`) du paramètre stocké dans cet objet [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter).

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| value | [Encoder](../../com.aspose.drawing.imaging/encoder) |  |

### getNumberOfValues() {#getNumberOfValues--}
```
public int getNumberOfValues()
```


Obtient le nombre d'éléments dans le tableau de valeurs stocké dans cet objet [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter).

**Returns:**
int
### dispose() {#dispose--}
```
public void dispose()
```


Libère toutes les ressources utilisées par cet objet [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter).

