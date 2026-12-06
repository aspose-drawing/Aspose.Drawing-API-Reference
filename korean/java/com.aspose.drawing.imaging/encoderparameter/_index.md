---
title: "EncoderParameter"
second_title: "Java용 Aspose.Drawing API 참조"
description: "이미지 인코더에 값 또는 값 배열을 전달하는 데 사용됩니다."
type: docs
weight: 20
url: /ko/java/com.aspose.drawing.imaging/encoderparameter/
---
**Inheritance:**
java.lang.Object

**All Implemented Interfaces:**
com.aspose.ms.System.IDisposable
```
public final class EncoderParameter implements System.IDisposable
```

이미지 인코더에 값 또는 값 배열을 전달하는 데 사용됩니다.
## 생성자

| 생성자 | 설명 |
| --- | --- |
| [EncoderParameter(Encoder encoder, byte value)](#EncoderParameter-com.aspose.drawing.imaging.Encoder-byte-) | [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) 클래스의 새 인스턴스를 초기화합니다. 지정된 `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) 객체와 하나의 부호 없는 8비트 정수를 사용합니다. |
| [EncoderParameter(Encoder encoder, byte value, boolean undefined)](#EncoderParameter-com.aspose.drawing.imaging.Encoder-byte-boolean-) | [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) 클래스의 새 인스턴스를 초기화합니다. 지정된 `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) 객체와 하나의 8비트 값을 사용합니다. |
| [EncoderParameter(Encoder encoder, short value)](#EncoderParameter-com.aspose.drawing.imaging.Encoder-short-) | [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) 클래스의 새 인스턴스를 초기화합니다. 지정된 `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) 객체와 하나의 16비트 정수를 사용합니다. |
| [EncoderParameter(Encoder encoder, long value)](#EncoderParameter-com.aspose.drawing.imaging.Encoder-long-) | [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) 클래스의 새 인스턴스를 초기화합니다. 지정된 `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) 객체와 하나의 64비트 정수를 사용합니다. |
| [EncoderParameter(Encoder encoder, int numerator, int denominator)](#EncoderParameter-com.aspose.drawing.imaging.Encoder-int-int-) | [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) 클래스의 새 인스턴스를 초기화합니다. 지정된 \{@link \#\#System\} 객체와 32비트 정수 한 쌍을 사용합니다. |
| [EncoderParameter(Encoder encoder, long rangebegin, long rangeend)](#EncoderParameter-com.aspose.drawing.imaging.Encoder-long-long-) | [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) 클래스의 새 인스턴스를 초기화합니다. 지정된 `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) 객체와 64비트 정수 한 쌍을 사용합니다. |
| [EncoderParameter(Encoder encoder, int numerator1, int demoninator1, int numerator2, int demoninator2)](#EncoderParameter-com.aspose.drawing.imaging.Encoder-int-int-int-int-) | [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) 클래스의 새 인스턴스를 초기화합니다. 지정된 `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) 객체와 네 개의 32비트 정수를 사용합니다. |
| [EncoderParameter(Encoder encoder, String value)](#EncoderParameter-com.aspose.drawing.imaging.Encoder-java.lang.String-) | 지정된 `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) 객체와 문자 문자열을 사용하여 [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) 클래스의 새 인스턴스를 초기화합니다. |
| [EncoderParameter(Encoder encoder, byte[] value)](#EncoderParameter-com.aspose.drawing.imaging.Encoder-byte---) | 지정된 `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) 객체와 부호 없는 8비트 정수 배열을 사용하여 [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) 클래스의 새 인스턴스를 초기화합니다. |
| [EncoderParameter(Encoder encoder, byte[] value, boolean undefined)](#EncoderParameter-com.aspose.drawing.imaging.Encoder-byte---boolean-) | 지정된 `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) 객체와 바이트 배열을 사용하여 [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) 클래스의 새 인스턴스를 초기화합니다. |
| [EncoderParameter(Encoder encoder, short[] value)](#EncoderParameter-com.aspose.drawing.imaging.Encoder-short---) | 지정된 `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) 객체와 16비트 정수 배열을 사용하여 [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) 클래스의 새 인스턴스를 초기화합니다. |
| [EncoderParameter(Encoder encoder, long[] value)](#EncoderParameter-com.aspose.drawing.imaging.Encoder-long---) | 지정된 `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) 객체와 64비트 정수 배열을 사용하여 [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) 클래스의 새 인스턴스를 초기화합니다. |
| [EncoderParameter(Encoder encoder, int[] numerator, int[] denominator)](#EncoderParameter-com.aspose.drawing.imaging.Encoder-int---int---) | 지정된 `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) 객체와 32비트 정수 두 배열을 사용하여 [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) 클래스의 새 인스턴스를 초기화합니다. |
| [EncoderParameter(Encoder encoder, long[] rangebegin, long[] rangeend)](#EncoderParameter-com.aspose.drawing.imaging.Encoder-long---long---) | 지정된 `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) 객체와 64비트 정수 두 배열을 사용하여 [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) 클래스의 새 인스턴스를 초기화합니다. |
| [EncoderParameter(Encoder encoder, int[] numerator1, int[] denominator1, int[] numerator2, int[] denominator2)](#EncoderParameter-com.aspose.drawing.imaging.Encoder-int---int---int---int---) | 지정된 `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) 객체와 32비트 정수 네 배열을 사용하여 [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) 클래스의 새 인스턴스를 초기화합니다. |
| [EncoderParameter(Encoder encoder, int numberOfValues, int type, int value)](#EncoderParameter-com.aspose.drawing.imaging.Encoder-int-int-int-) | 지정된 `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) 객체와 값의 개수, 값의 데이터 형식 및 [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) 객체에 저장된 값에 대한 포인터를 지정하는 세 정수를 사용하여 [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) 클래스의 새 인스턴스를 초기화합니다. |
## 메서드

| 메서드 | 설명 |
| --- | --- |
| [getEncoder()](#getEncoder--) | 이 [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) 객체와 연결된 `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) 객체를 가져오거나 설정합니다. |
| [setEncoder(Encoder value)](#setEncoder-com.aspose.drawing.imaging.Encoder-) | 이 [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) 객체와 연결된 `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) 객체를 가져오거나 설정합니다. |
| [getNumberOfValues()](#getNumberOfValues--) | 이 [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) 객체에 저장된 값 배열의 요소 수를 가져옵니다. |
| [dispose()](#dispose--) | 이 [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) 객체가 사용하는 모든 리소스를 해제합니다. |
### EncoderParameter(Encoder encoder, byte value) {#EncoderParameter-com.aspose.drawing.imaging.Encoder-byte-}
```
public EncoderParameter(Encoder encoder, byte value)
```


지정된 `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) 객체와 하나의 부호 없는 8비트 정수를 사용하여 [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) 클래스의 새 인스턴스를 초기화합니다. `EncoderParameter.ValueType` 속성을 `EncoderParameterValueType.ValueTypeByte` 로 설정하고, `EncoderParameter.NumberOfValues` 속성을 1 로 설정합니다.

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| encoder | [Encoder](../../com.aspose.drawing.imaging/encoder) | 매개변수 카테고리의 전역 고유 식별자를 캡슐화하는 `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) 객체입니다. |
| value | byte | [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) 객체에 저장된 값을 지정하는 8비트 부호 없는 정수입니다. |

### EncoderParameter(Encoder encoder, byte value, boolean undefined) {#EncoderParameter-com.aspose.drawing.imaging.Encoder-byte-boolean-}
```
public EncoderParameter(Encoder encoder, byte value, boolean undefined)
```


지정된 `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) 객체와 하나의 8비트 값을 사용하여 [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) 클래스의 새 인스턴스를 초기화합니다. `EncoderParameter.ValueType` 속성을 `EncoderParameterValueType.ValueTypeUndefined` 또는 `EncoderParameterValueType.ValueTypeByte` 로 설정하고, `EncoderParameter.NumberOfValues` 속성을 1 로 설정합니다.

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| encoder | [Encoder](../../com.aspose.drawing.imaging/encoder) | 매개변수 카테고리의 전역 고유 식별자를 캡슐화하는 `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) 객체입니다. |
| value | byte | [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) 객체에 저장된 값을 지정하는 바이트입니다. |
| undefined | boolean | true이면 `EncoderParameter.ValueType` 속성이 `EncoderParameterValueType.ValueTypeUndefined` 로 설정되고, 그렇지 않으면 `EncoderParameter.ValueType` 속성이 `EncoderParameterValueType.ValueTypeByte` 로 설정됩니다. |

### EncoderParameter(Encoder encoder, short value) {#EncoderParameter-com.aspose.drawing.imaging.Encoder-short-}
```
public EncoderParameter(Encoder encoder, short value)
```


지정된 `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) 객체와 하나의 16비트 정수를 사용하여 [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) 클래스의 새 인스턴스를 초기화합니다. `EncoderParameter.ValueType` 속성을 `EncoderParameterValueType.ValueTypeShort` 로 설정하고, `EncoderParameter.NumberOfValues` 속성을 1 로 설정합니다.

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| encoder | [Encoder](../../com.aspose.drawing.imaging/encoder) | 매개변수 카테고리의 전역 고유 식별자를 캡슐화하는 `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) 객체입니다. |
| value | short | [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) 객체에 저장된 값을 지정하는 16비트 정수입니다. 음수가 아니어야 합니다. |

### EncoderParameter(Encoder encoder, long value) {#EncoderParameter-com.aspose.drawing.imaging.Encoder-long-}
```
public EncoderParameter(Encoder encoder, long value)
```


지정된 `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) 객체와 하나의 64비트 정수를 사용하여 [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) 클래스의 새 인스턴스를 초기화합니다. `EncoderParameter.ValueType` 속성을 `EncoderParameterValueType.ValueTypeLong` (32비트) 로 설정하고, `EncoderParameter.NumberOfValues` 속성을 1 로 설정합니다.

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| encoder | [Encoder](../../com.aspose.drawing.imaging/encoder) | 매개변수 카테고리의 전역 고유 식별자를 캡슐화하는 `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) 객체입니다. |
| value | long | 64비트 정수로, [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) 객체에 저장된 값을 지정합니다. 음수가 아니어야 합니다. 이 매개변수는 [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) 객체에 저장되기 전에 32비트 정수로 변환됩니다. |

### EncoderParameter(Encoder encoder, int numerator, int denominator) {#EncoderParameter-com.aspose.drawing.imaging.Encoder-int-int-}
```
public EncoderParameter(Encoder encoder, int numerator, int denominator)
```


지정된 \\{@link \\#\\#System\\} 객체와 32비트 정수 한 쌍을 사용하여 [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) 클래스의 새 인스턴스를 초기화합니다. 정수 쌍은 분수를 나타내며, 첫 번째 정수가 분자이고 두 번째 정수가 분모입니다. `EncoderParameter.ValueType` 속성을 `EncoderParameterValueType.ValueTypeRational`(으)로 설정하고, `EncoderParameter.NumberOfValues` 속성을 1로 설정합니다.

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| encoder | [Encoder](../../com.aspose.drawing.imaging/encoder) | 매개변수 카테고리의 전역 고유 식별자를 캡슐화하는 `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) 객체입니다. |
| 분자 | int | 분수의 분자를 나타내는 32비트 정수입니다. 음수가 아니어야 합니다. |
| 분모 | int | 분수의 분모를 나타내는 32비트 정수입니다. 음수가 아니어야 합니다. |

### EncoderParameter(Encoder encoder, long rangebegin, long rangeend) {#EncoderParameter-com.aspose.drawing.imaging.Encoder-long-long-}
```
public EncoderParameter(Encoder encoder, long rangebegin, long rangeend)
```


지정된 `Encoder`([.getEncoder](../../null/\\#getEncoder)/[.setEncoder(Encoder)](../../null/\\#setEncoder-Encoder-)) 객체와 64비트 정수 한 쌍을 사용하여 [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) 클래스의 새 인스턴스를 초기화합니다. 정수 쌍은 정수 범위를 나타내며, 첫 번째 정수가 범위에서 가장 작은 수이고 두 번째 정수가 가장 큰 수입니다. `EncoderParameter.ValueType` 속성을 `EncoderParameterValueType.ValueTypeLongRange`(으)로 설정하고, `P:EncoderParameter.NumberOfValues` 속성을 1로 설정합니다.

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| encoder | [Encoder](../../com.aspose.drawing.imaging/encoder) | 매개변수 카테고리의 전역 고유 식별자를 캡슐화하는 `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) 객체입니다. |
| rangebegin | long | 정수 범위에서 가장 작은 수를 나타내는 64비트 정수입니다. 음수가 아니어야 합니다. 이 매개변수는 [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) 객체에 저장되기 전에 32비트 정수로 변환됩니다. |
| rangeend | long | 정수 범위에서 가장 큰 수를 나타내는 64비트 정수입니다. 음수가 아니어야 합니다. 이 매개변수는 [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) 객체에 저장되기 전에 32비트 정수로 변환됩니다. |

### EncoderParameter(Encoder encoder, int numerator1, int demoninator1, int numerator2, int demoninator2) {#EncoderParameter-com.aspose.drawing.imaging.Encoder-int-int-int-int-}
```
public EncoderParameter(Encoder encoder, int numerator1, int demoninator1, int numerator2, int demoninator2)
```


지정된 `Encoder`([.getEncoder](../../null/\\#getEncoder)/[.setEncoder(Encoder)](../../null/\\#setEncoder-Encoder-)) 객체와 네 개의 32비트 정수를 사용하여 [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) 클래스의 새 인스턴스를 초기화합니다. 네 개의 정수는 분수 범위를 나타내며, 처음 두 정수는 범위에서 가장 작은 분수를, 나머지 두 정수는 가장 큰 분수를 나타냅니다. `P:EncoderParameter.ValueType` 속성을 `EncoderParameterValueType.ValueTypeRationalRange`(으)로 설정하고, `P:EncoderParameter.NumberOfValues` 속성을 1로 설정합니다.

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| encoder | [Encoder](../../com.aspose.drawing.imaging/encoder) | 매개변수 카테고리의 전역 고유 식별자를 캡슐화하는 `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) 객체입니다. |
| 분자1 | int | 범위 내 가장 작은 분수의 분자를 나타내는 32비트 정수입니다. 음수가 아니어야 합니다. |
| demoninator1 | int | 범위 내 가장 작은 분수의 분모를 나타내는 32비트 정수입니다. 음수가 아니어야 합니다. |
| numerator2 | int | 범위 내 가장 큰 분수의 분자를 나타내는 32비트 정수입니다. 음수가 아니어야 합니다. |
| demoninator2 | int | 범위 내 가장 큰 분수의 분모를 나타내는 32비트 정수입니다. 음수가 아니어야 합니다. |

### EncoderParameter(Encoder encoder, String value) {#EncoderParameter-com.aspose.drawing.imaging.Encoder-java.lang.String-}
```
public EncoderParameter(Encoder encoder, String value)
```


지정된 `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) 객체와 문자 문자열을 사용하여 [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) 클래스의 새 인스턴스를 초기화합니다. 문자열은 [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) 객체에 저장되기 전에 null로 종료되는 ASCII 문자열로 변환됩니다. `P:EncoderParameter.ValueType` 속성을 `EncoderParameterValueType.ValueTypeAscii` 로 설정하고, `P:EncoderParameter.NumberOfValues` 속성을 NULL 종단자를 포함한 ASCII 문자열의 길이로 설정합니다.

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| encoder | [Encoder](../../com.aspose.drawing.imaging/encoder) | 매개변수 카테고리의 전역 고유 식별자를 캡슐화하는 `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) 객체입니다. |
| value | java.lang.String | [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) 객체에 저장된 값을 지정하는 String입니다. |

### EncoderParameter(Encoder encoder, byte[] value) {#EncoderParameter-com.aspose.drawing.imaging.Encoder-byte---}
```
public EncoderParameter(Encoder encoder, byte[] value)
```


지정된 `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) 객체와 부호 없는 8비트 정수 배열을 사용하여 [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) 클래스의 새 인스턴스를 초기화합니다. `P:EncoderParameter.ValueType` 속성을 `EncoderParameterValueType.ValueTypeByte` 로 설정하고, `P:EncoderParameter.NumberOfValues` 속성을 배열의 요소 개수로 설정합니다.

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| encoder | [Encoder](../../com.aspose.drawing.imaging/encoder) | 매개변수 카테고리의 전역 고유 식별자를 캡슐화하는 `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) 객체입니다. |
| value | byte[] | [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) 객체에 저장된 값을 지정하는 8비트 부호 없는 정수 배열입니다. |

### EncoderParameter(Encoder encoder, byte[] value, boolean undefined) {#EncoderParameter-com.aspose.drawing.imaging.Encoder-byte---boolean-}
```
public EncoderParameter(Encoder encoder, byte[] value, boolean undefined)
```


지정된 `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) 객체와 바이트 배열을 사용하여 [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) 클래스의 새 인스턴스를 초기화합니다. `P:EncoderParameter.ValueType` 속성을 `EncoderParameterValueType.ValueTypeUndefined` 또는 `EncoderParameterValueType.ValueTypeByte` 로 설정하고, `P:EncoderParameter.NumberOfValues` 속성을 배열의 요소 개수로 설정합니다.

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| encoder | [Encoder](../../com.aspose.drawing.imaging/encoder) | 매개변수 카테고리의 전역 고유 식별자를 캡슐화하는 `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) 객체입니다. |
| value | byte[] | [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) 객체에 저장된 값을 지정하는 바이트 배열입니다. |
| undefined | boolean | true인 경우 `P:EncoderParameter.ValueType` 속성을 `EncoderParameterValueType.ValueTypeUndefined` 로 설정하고, 그렇지 않으면 `P:EncoderParameter.ValueType` 속성을 `EncoderParameterValueType.ValueTypeByte` 로 설정합니다. |

### EncoderParameter(Encoder encoder, short[] value) {#EncoderParameter-com.aspose.drawing.imaging.Encoder-short---}
```
public EncoderParameter(Encoder encoder, short[] value)
```


새로운 [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) 클래스의 인스턴스를 지정된 `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) 객체와 16비트 정수 배열로 초기화합니다. `P:EncoderParameter.ValueType` 속성을 `EncoderParameterValueType.ValueTypeShort` 로 설정하고, `P:EncoderParameter.NumberOfValues` 속성을 배열의 요소 수로 설정합니다.

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| encoder | [Encoder](../../com.aspose.drawing.imaging/encoder) | 매개변수 카테고리의 전역 고유 식별자를 캡슐화하는 `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) 객체입니다. |
| value | short[] | 16비트 정수 배열로, [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) 객체에 저장된 값을 지정합니다. 배열의 정수는 음수가 아니어야 합니다. |

### EncoderParameter(Encoder encoder, long[] value) {#EncoderParameter-com.aspose.drawing.imaging.Encoder-long---}
```
public EncoderParameter(Encoder encoder, long[] value)
```


새로운 [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) 클래스의 인스턴스를 지정된 `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) 객체와 64비트 정수 배열로 초기화합니다. `P:EncoderParameter.ValueType` 속성을 `EncoderParameterValueType.ValueTypeLong` (32비트) 로 설정하고, `P:EncoderParameter.NumberOfValues` 속성을 배열의 요소 수로 설정합니다.

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| encoder | [Encoder](../../com.aspose.drawing.imaging/encoder) | 매개변수 카테고리의 전역 고유 식별자를 캡슐화하는 `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) 객체입니다. |
| value | long[] | 64비트 정수 배열로, [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) 객체에 저장된 값을 지정합니다. 배열의 정수는 음수가 아니어야 합니다. 64비트 정수는 [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) 객체에 저장되기 전에 32비트 정수로 변환됩니다. |

### EncoderParameter(Encoder encoder, int[] numerator, int[] denominator) {#EncoderParameter-com.aspose.drawing.imaging.Encoder-int---int---}
```
public EncoderParameter(Encoder encoder, int[] numerator, int[] denominator)
```


새로운 [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) 클래스의 인스턴스를 지정된 `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) 객체와 두 개의 32비트 정수 배열로 초기화합니다. 두 배열은 분수 배열을 나타냅니다. `P:EncoderParameter.ValueType` 속성을 `EncoderParameterValueType.ValueTypeRational` 로 설정하고, `P:EncoderParameter.NumberOfValues` 속성을 `numerator` 배열의 요소 수로 설정합니다. 이 수는 `denominator` 배열의 요소 수와 동일해야 합니다.

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| encoder | [Encoder](../../com.aspose.drawing.imaging/encoder) | 매개변수 카테고리의 전역 고유 식별자를 캡슐화하는 `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) 객체입니다. |
| 분자 | int[] | 32비트 정수 배열로, 분수의 분자를 지정합니다. 배열의 정수는 음수가 아니어야 합니다. |
| 분모 | int[] | 32비트 정수 배열로, 분수의 분모를 지정합니다. 배열의 정수는 음수가 아니어야 합니다. 주어진 인덱스의 분모는 동일한 인덱스의 분자와 짝을 이룹니다. |

### EncoderParameter(Encoder encoder, long[] rangebegin, long[] rangeend) {#EncoderParameter-com.aspose.drawing.imaging.Encoder-long---long---}
```
public EncoderParameter(Encoder encoder, long[] rangebegin, long[] rangeend)
```


새로운 [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) 클래스의 인스턴스를 지정된 `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) 객체와 두 개의 64비트 정수 배열로 초기화합니다. 두 배열은 정수 범위 배열을 나타냅니다. `P:EncoderParameter.ValueType` 속성을 `EncoderParameterValueType.ValueTypeLongRange` 로 설정하고, `P:EncoderParameter.NumberOfValues` 속성을 `rangebegin` 배열의 요소 수로 설정합니다. 이 수는 `rangeend` 배열의 요소 수와 동일해야 합니다.

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| encoder | [Encoder](../../com.aspose.drawing.imaging/encoder) | 매개변수 카테고리의 전역 고유 식별자를 캡슐화하는 `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) 객체입니다. |
| rangebegin | long[] | 64비트 정수 배열로, 정수 범위의 최소값을 지정합니다. 배열의 정수는 음수가 아니어야 합니다. 64비트 정수는 [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) 객체에 저장되기 전에 32비트 정수로 변환됩니다. |
| rangeend | long[] | 64비트 정수 배열로, 정수 범위의 최대값을 지정합니다. 배열의 정수는 음수가 아니어야 합니다. 64비트 정수는 [EncoderParameters](../../com.aspose.drawing.imaging/encoderparameters) 객체에 저장되기 전에 32비트 정수로 변환됩니다. 주어진 인덱스의 최대값은 동일한 인덱스의 최소값과 짝을 이룹니다. |

### EncoderParameter(Encoder encoder, int[] numerator1, int[] denominator1, int[] numerator2, int[] denominator2) {#EncoderParameter-com.aspose.drawing.imaging.Encoder-int---int---int---int---}
```
public EncoderParameter(Encoder encoder, int[] numerator1, int[] denominator1, int[] numerator2, int[] denominator2)
```


새로운 [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) 클래스의 인스턴스를 지정된 `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) 객체와 네 개의 32비트 정수 배열로 초기화합니다. 네 배열은 유리수 범위 배열을 나타냅니다. 유리수 범위는 최소 유리수값부터 최대 유리수값까지의 모든 분수 집합입니다. `P:EncoderParameter.ValueType` 속성을 `EncoderParameterValueType.ValueTypeRationalRange` 로 설정하고, `P:EncoderParameter.NumberOfValues` 속성을 `numerator1` 배열의 요소 수로 설정합니다. 이 수는 다른 세 배열의 요소 수와 동일해야 합니다.

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| encoder | [Encoder](../../com.aspose.drawing.imaging/encoder) | 매개변수 카테고리의 전역 고유 식별자를 캡슐화하는 `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) 객체입니다. |
| 분자1 | int[] | 32비트 정수 배열로, 범위의 최소값에 대한 분자를 지정합니다. 배열의 정수는 음수가 아니어야 합니다. |
| denominator1 | int[] | 32비트 정수 배열로, 범위의 최소값에 대한 분모를 지정합니다. 배열의 정수는 음수가 아니어야 합니다. |
| numerator2 | int[] | 32비트 정수 배열로, 범위의 최대값에 대한 분자를 지정합니다. 배열의 정수는 음수가 아니어야 합니다. |
| denominator2 | int[] | 32비트 정수 배열로, 범위의 최대값에 대한 분모를 지정합니다. 배열의 정수는 음수가 아니어야 합니다. |

### EncoderParameter(Encoder encoder, int numberOfValues, int type, int value) {#EncoderParameter-com.aspose.drawing.imaging.Encoder-int-int-int-}
```
public EncoderParameter(Encoder encoder, int numberOfValues, int type, int value)
```


지정된 `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) 객체와 값의 개수, 값의 데이터 형식 및 [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) 객체에 저장된 값에 대한 포인터를 지정하는 세 정수를 사용하여 [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) 클래스의 새 인스턴스를 초기화합니다.

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| encoder | [Encoder](../../com.aspose.drawing.imaging/encoder) | 매개변수 카테고리의 전역 고유 식별자를 캡슐화하는 `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) 객체입니다. |
| numberOfValues | int | 정수로, [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) 객체에 저장된 값의 개수를 지정합니다. `P:EncoderParameter.NumberOfValues` 속성이 이 값으로 설정됩니다. |
| type | int | 열거형 `EncoderParameterValueType`의 멤버로, [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) 객체에 저장된 값들의 데이터 유형을 지정합니다. Type 및 `P:EncoderParameter.ValueType` 속성이 이 값으로 설정됩니다. |
| value | int | `type` 매개변수에 의해 지정된 유형의 값 배열에 대한 포인터입니다. |

### getEncoder() {#getEncoder--}
```
public Encoder getEncoder()
```


이 [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) 객체와 연결된 `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) 개체를 가져오거나 설정합니다. `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) 개체는 전역 고유 식별자(GUID)를 캡슐화하며, 이 GUID는 (예: `Encoder.Quality`, `Encoder.ColorDepth`, 또는 `Encoder.Compression`) 이 [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) 객체에 저장된 매개변수의 범주를 지정합니다.

**Returns:**
[Encoder](../../com.aspose.drawing.imaging/encoder)
### setEncoder(Encoder value) {#setEncoder-com.aspose.drawing.imaging.Encoder-}
```
public void setEncoder(Encoder value)
```


이 [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) 객체와 연결된 `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) 개체를 가져오거나 설정합니다. `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) 개체는 전역 고유 식별자(GUID)를 캡슐화하며, 이 GUID는 (예: `Encoder.Quality`, `Encoder.ColorDepth`, 또는 `Encoder.Compression`) 이 [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) 객체에 저장된 매개변수의 범주를 지정합니다.

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| value | [Encoder](../../com.aspose.drawing.imaging/encoder) |  |

### getNumberOfValues() {#getNumberOfValues--}
```
public int getNumberOfValues()
```


이 [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) 객체에 저장된 값 배열의 요소 수를 가져옵니다.

**Returns:**
int
### dispose() {#dispose--}
```
public void dispose()
```


이 [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) 객체가 사용하는 모든 리소스를 해제합니다.

