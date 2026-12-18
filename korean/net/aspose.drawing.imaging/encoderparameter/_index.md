---
title: "클래스 EncoderParameter"
second_title: "Aspose.Drawing for .NET API 참조"
description: "Aspose.Drawing.Imaging.EncoderParameter class. 이미지 인코더에 값 또는 값 배열을 전달하는 데 사용됩니다"
type: docs
weight: 670
url: /ko/net/aspose.drawing.imaging/encoderparameter/
---
## EncoderParameter class

이미지 인코더에 값 또는 값 배열을 전달하는 데 사용됩니다.

```csharp
public sealed class EncoderParameter : IDisposable
```

## Constructors

| Name | 설명 |
| --- | --- |
| [EncoderParameter](encoderparameter/#constructor)(Encoder, byte) | `EncoderParameter` 클래스의 새 인스턴스를 지정된 Encoder 객체와 하나의 부호 없는 8비트 정수로 초기화합니다. ValueType 속성을 ValueTypeByte로 설정하고, NumberOfValues 속성을 1로 설정합니다. |
| [EncoderParameter](encoderparameter/#constructor_2)(Encoder, byte[]) | `EncoderParameter` 클래스의 새 인스턴스를 지정된 Encoder 객체와 부호 없는 8비트 정수 배열로 초기화합니다. ValueType 속성을 ValueTypeByte로 설정하고, NumberOfValues 속성을 배열의 요소 수로 설정합니다. |
| [EncoderParameter](encoderparameter/#constructor_11)(Encoder, long) | `EncoderParameter` 클래스의 새 인스턴스를 지정된 Encoder 객체와 하나의 64비트 정수로 초기화합니다. ValueType 속성을 ValueTypeLong(32비트)으로 설정하고, NumberOfValues 속성을 1로 설정합니다. |
| [EncoderParameter](encoderparameter/#constructor_13)(Encoder, long[]) | `EncoderParameter` 클래스의 새 인스턴스를 지정된 Encoder 객체와 64비트 정수 배열로 초기화합니다. ValueType 속성을 ValueTypeLong(32비트)으로 설정하고, NumberOfValues 속성을 배열의 요소 수로 설정합니다. |
| [EncoderParameter](encoderparameter/#constructor_4)(Encoder, short) | `EncoderParameter` 클래스의 새 인스턴스를 지정된 Encoder 객체와 하나의 16비트 정수로 초기화합니다. ValueType 속성을 ValueTypeShort로 설정하고, NumberOfValues 속성을 1로 설정합니다. |
| [EncoderParameter](encoderparameter/#constructor_5)(Encoder, short[]) | `EncoderParameter` 클래스의 새 인스턴스를 지정된 Encoder 객체와 16비트 정수 배열로 초기화합니다. ValueType 속성을 ValueTypeShort로 설정하고, NumberOfValues 속성을 배열의 요소 수로 설정합니다. |
| [EncoderParameter](encoderparameter/#constructor_15)(Encoder, string) | `EncoderParameter` 클래스의 새 인스턴스를 지정된 Encoder 객체와 문자 문자열로 초기화합니다. 문자열은 EncoderParameter 객체에 저장되기 전에 널 종료 ASCII 문자열로 변환됩니다. ValueType 속성을 ValueTypeAscii로 설정하고, NumberOfValues 속성을 NULL 종료자를 포함한 ASCII 문자열 길이로 설정합니다. |
| [EncoderParameter](encoderparameter/#constructor_1)(Encoder, byte, bool) | `EncoderParameter` 클래스의 새 인스턴스를 지정된 Encoder 객체와 하나의 8비트 값으로 초기화합니다. ValueType 속성을 ValueTypeUndefined 또는 ValueTypeByte로 설정하고, NumberOfValues 속성을 1로 설정합니다. |
| [EncoderParameter](encoderparameter/#constructor_3)(Encoder, byte[], bool) | `EncoderParameter` 클래스의 새 인스턴스를 지정된 Encoder 객체와 바이트 배열로 초기화합니다. ValueType 속성을 ValueTypeUndefined 또는 ValueTypeByte로 설정하고, NumberOfValues 속성을 배열의 요소 수로 설정합니다. |
| [EncoderParameter](encoderparameter/#constructor_6)(Encoder, int, int) | `EncoderParameter` 클래스의 새 인스턴스를 지정된 Encoder 객체와 32비트 정수 한 쌍으로 초기화합니다. 이 정수 쌍은 분수를 나타내며, 첫 번째 정수가 분자이고 두 번째 정수가 분모입니다. ValueType 속성을 ValueTypeRational로 설정하고, NumberOfValues 속성을 1로 설정합니다. |
| [EncoderParameter](encoderparameter/#constructor_9)(Encoder, int[], int[]) | `EncoderParameter` 클래스의 새 인스턴스를 지정된 Encoder 객체와 32비트 정수 두 배열로 초기화합니다. 두 배열은 분수 배열을 나타냅니다. ValueType 속성을 ValueTypeRational로 설정하고, NumberOfValues 속성을 *numerator* 배열의 요소 수로 설정합니다. 이 수는 *denominator* 배열의 요소 수와 동일해야 합니다. |
| [EncoderParameter](encoderparameter/#constructor_12)(Encoder, long, long) | `EncoderParameter` 클래스의 새 인스턴스를 지정된 Encoder 객체와 64비트 정수 한 쌍으로 초기화합니다. 이 정수 쌍은 정수 범위를 나타내며, 첫 번째 정수가 범위의 최소값이고 두 번째 정수가 최대값입니다. ValueType 속성을 ValueTypeLongRange로 설정하고, NumberOfValues 속성을 1로 설정합니다. |
| [EncoderParameter](encoderparameter/#constructor_14)(Encoder, long[], long[]) | `EncoderParameter` 클래스의 새 인스턴스를 지정된 Encoder 객체와 64비트 정수 두 배열로 초기화합니다. 두 배열은 정수 범위 배열을 나타냅니다. ValueType 속성을 ValueTypeLongRange로 설정하고, NumberOfValues 속성을 *rangebegin* 배열의 요소 수로 설정합니다. 이 수는 *rangeend* 배열의 요소 수와 동일해야 합니다. |
| [EncoderParameter](encoderparameter/#constructor_7)(Encoder, int, int, int) | `EncoderParameter` 클래스의 새 인스턴스를 지정된 Encoder 객체와 값의 개수, 값의 데이터 유형, 그리고 EncoderParameter 객체에 저장된 값에 대한 포인터를 지정하는 세 정수로 초기화합니다. |
| [EncoderParameter](encoderparameter/#constructor_8)(Encoder, int, int, int, int) | 지정된 Encoder 객체와 네 개의 32비트 정수를 사용하여 `EncoderParameter` 클래스의 새 인스턴스를 초기화합니다. 네 개의 정수는 분수 범위를 나타냅니다. 처음 두 정수는 범위 내 가장 작은 분수를 나타내고, 나머지 두 정수는 가장 큰 분수를 나타냅니다. ValueType 속성을 ValueTypeRationalRange로 설정하고, NumberOfValues 속성을 1로 설정합니다. |
| [EncoderParameter](encoderparameter/#constructor_10)(Encoder, int[], int[], int[], int[]) | 지정된 Encoder 객체와 네 개의 32비트 정수 배열을 사용하여 `EncoderParameter` 클래스의 새 인스턴스를 초기화합니다. 네 개의 배열은 배열 형태의 유리 범위를 나타냅니다. 유리 범위는 최소 분수값부터 최대 분수값까지의 모든 분수 집합입니다. ValueType 속성을 ValueTypeRationalRange로 설정하고, NumberOfValues 속성을 *numerator1* 배열의 요소 수로 설정합니다. 이 요소 수는 다른 세 배열의 요소 수와 동일해야 합니다. |

## Properties

| Name | 설명 |
| --- | --- |
| [Encoder](../../aspose.drawing.imaging/encoderparameter/encoder/) { get; set; } | 이 `EncoderParameter` 객체와 연결된 Encoder 객체를 가져오거나 설정합니다. Encoder 객체는 이 `EncoderParameter` 객체에 저장된 매개변수의 카테고리(예: Quality, ColorDepth, Compression)를 지정하는 전역 고유 식별자(GUID)를 포함합니다. |
| [NumberOfValues](../../aspose.drawing.imaging/encoderparameter/numberofvalues/) { get; } | 이 `EncoderParameter` 객체에 저장된 값 배열의 요소 개수를 가져옵니다. |

## 메서드

| Name | 설명 |
| --- | --- |
| [Dispose](../../aspose.drawing.imaging/encoderparameter/dispose/)() | 이 `EncoderParameter` 객체가 사용한 모든 리소스를 해제합니다. |

### See Also

* namespace [Aspose.Drawing.Imaging](../../aspose.drawing.imaging/)
* assembly [Aspose.Drawing.Common](../../)


