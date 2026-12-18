---
title: "EncoderParameter.EncoderParameter"
second_title: "Aspose.Drawing for .NET API 참조"
description: "EncoderParameter 생성자. 지정된 Encoder 객체와 하나의 부호 없는 8비트 정수를 사용하여 EncoderParameter 클래스의 새 인스턴스를 초기화합니다. ValueType 속성을 ValueTypeByte로 설정하고 NumberOfValues 속성을 1로 설정합니다."
type: docs
weight: 10
url: /ko/net/aspose.drawing.imaging/encoderparameter/encoderparameter/
---
## EncoderParameter(Encoder, byte) {#constructor}

지정된 Encoder 객체와 하나의 부호 없는 8비트 정수를 사용하여 [`EncoderParameter`](../) 클래스의 새 인스턴스를 초기화합니다. ValueType 속성을 ValueTypeByte로 설정하고 NumberOfValues 속성을 1로 설정합니다.

```csharp
public EncoderParameter(Encoder encoder, byte value)
```

| Parameter | Type | 설명 |
| --- | --- | --- |
| encoder | Encoder | 파라미터 카테고리의 전역 고유 식별자를 캡슐화하는 Encoder 객체. |
| 값 | Byte | EncoderParameter 객체에 저장된 값을 지정하는 8비트 부호 없는 정수. |

### See Also

* class [Encoder](../../encoder/)
* class [EncoderParameter](../)
* namespace [Aspose.Drawing.Imaging](../../encoderparameter/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EncoderParameter(Encoder, byte, bool) {#constructor_1}

지정된 Encoder 객체와 하나의 8비트 값을 사용하여 [`EncoderParameter`](../) 클래스의 새 인스턴스를 초기화합니다. ValueType 속성을 ValueTypeUndefined 또는 ValueTypeByte로 설정하고, NumberOfValues 속성을 1로 설정합니다.

```csharp
public EncoderParameter(Encoder encoder, byte value, bool undefined)
```

| Parameter | Type | 설명 |
| --- | --- | --- |
| encoder | Encoder | 파라미터 카테고리의 전역 고유 식별자를 캡슐화하는 Encoder 객체. |
| 값 | Byte | EncoderParameter 객체에 저장된 값을 지정하는 바이트. |
| 정의되지 않음 | Boolean | true이면 ValueType 속성을 ValueTypeUndefined로 설정하고, 그렇지 않으면 ValueType 속성을 ValueTypeByte로 설정합니다. |

### See Also

* class [Encoder](../../encoder/)
* class [EncoderParameter](../)
* namespace [Aspose.Drawing.Imaging](../../encoderparameter/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EncoderParameter(Encoder, short) {#constructor_4}

지정된 Encoder 객체와 하나의 16비트 정수를 사용하여 [`EncoderParameter`](../) 클래스의 새 인스턴스를 초기화합니다. ValueType 속성을 ValueTypeShort로 설정하고, NumberOfValues 속성을 1로 설정합니다.

```csharp
public EncoderParameter(Encoder encoder, short value)
```

| Parameter | Type | 설명 |
| --- | --- | --- |
| encoder | Encoder | 파라미터 카테고리의 전역 고유 식별자를 캡슐화하는 Encoder 객체. |
| 값 | Int16 | EncoderParameter 객체에 저장된 값을 지정하는 16비트 정수입니다. 음수가 아니어야 합니다. |

### See Also

* class [Encoder](../../encoder/)
* class [EncoderParameter](../)
* namespace [Aspose.Drawing.Imaging](../../encoderparameter/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EncoderParameter(Encoder, long) {#constructor_11}

지정된 Encoder 객체와 하나의 64비트 정수를 사용하여 [`EncoderParameter`](../) 클래스의 새 인스턴스를 초기화합니다. ValueType 속성을 ValueTypeLong(32비트)으로 설정하고, NumberOfValues 속성을 1로 설정합니다.

```csharp
public EncoderParameter(Encoder encoder, long value)
```

| Parameter | Type | 설명 |
| --- | --- | --- |
| encoder | Encoder | 파라미터 카테고리의 전역 고유 식별자를 캡슐화하는 Encoder 객체. |
| 값 | Int64 | EncoderParameter 객체에 저장된 값을 지정하는 64비트 정수입니다. 음수가 아니어야 합니다. 이 매개변수는 EncoderParameter 객체에 저장되기 전에 32비트 정수로 변환됩니다. |

### See Also

* class [Encoder](../../encoder/)
* class [EncoderParameter](../)
* namespace [Aspose.Drawing.Imaging](../../encoderparameter/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EncoderParameter(Encoder, int, int) {#constructor_6}

지정된 Encoder 객체와 32비트 정수 쌍을 사용하여 [`EncoderParameter`](../) 클래스의 새 인스턴스를 초기화합니다. 정수 쌍은 분수를 나타내며, 첫 번째 정수가 분자이고 두 번째 정수가 분모입니다. ValueType 속성을 ValueTypeRational로 설정하고, NumberOfValues 속성을 1로 설정합니다.

```csharp
public EncoderParameter(Encoder encoder, int numerator, int denominator)
```

| Parameter | Type | 설명 |
| --- | --- | --- |
| encoder | Encoder | 파라미터 카테고리의 전역 고유 식별자를 캡슐화하는 Encoder 객체. |
| 분자 | Int32 | 분수를 구성하는 분자를 나타내는 32비트 정수입니다. 음수가 아니어야 합니다. |
| 분모 | Int32 | 분수를 구성하는 분모를 나타내는 32비트 정수입니다. 음수가 아니어야 합니다. |

### See Also

* class [Encoder](../../encoder/)
* class [EncoderParameter](../)
* namespace [Aspose.Drawing.Imaging](../../encoderparameter/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EncoderParameter(Encoder, long, long) {#constructor_12}

지정된 Encoder 객체와 64비트 정수 쌍을 사용하여 [`EncoderParameter`](../) 클래스의 새 인스턴스를 초기화합니다. 정수 쌍은 정수 범위를 나타내며, 첫 번째 정수가 범위 내 가장 작은 수이고 두 번째 정수가 가장 큰 수입니다. ValueType 속성을 ValueTypeLongRange으로 설정하고, NumberOfValues 속성을 1로 설정합니다.

```csharp
public EncoderParameter(Encoder encoder, long rangebegin, long rangeend)
```

| Parameter | Type | 설명 |
| --- | --- | --- |
| encoder | Encoder | 파라미터 카테고리의 전역 고유 식별자를 캡슐화하는 Encoder 객체. |
| rangebegin | Int64 | 정수 범위에서 가장 작은 수를 나타내는 64비트 정수입니다. 음수가 아니어야 합니다. 이 매개변수는 EncoderParameter 객체에 저장되기 전에 32비트 정수로 변환됩니다. |
| rangeend | Int64 | 정수 범위에서 가장 큰 수를 나타내는 64비트 정수입니다. 음수가 아니어야 합니다. 이 매개변수는 EncoderParameter 객체에 저장되기 전에 32비트 정수로 변환됩니다. |

### See Also

* class [Encoder](../../encoder/)
* class [EncoderParameter](../)
* namespace [Aspose.Drawing.Imaging](../../encoderparameter/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EncoderParameter(Encoder, int, int, int, int) {#constructor_8}

지정된 Encoder 객체와 네 개의 32비트 정수를 사용하여 [`EncoderParameter`](../) 클래스의 새 인스턴스를 초기화합니다. 네 개의 정수는 분수 범위를 나타내며, 처음 두 정수가 범위 내 가장 작은 분수를, 나머지 두 정수가 가장 큰 분수를 나타냅니다. ValueType 속성을 ValueTypeRationalRange으로 설정하고, NumberOfValues 속성을 1로 설정합니다.

```csharp
public EncoderParameter(Encoder encoder, int numerator1, int demoninator1, int numerator2, 
    int demoninator2)
```

| Parameter | Type | 설명 |
| --- | --- | --- |
| encoder | Encoder | 파라미터 카테고리의 전역 고유 식별자를 캡슐화하는 Encoder 객체. |
| 분자1 | Int32 | 범위 내 가장 작은 분수를 나타내는 분자를 표현하는 32비트 정수입니다. 음수가 아니어야 합니다. |
| demoninator1 | Int32 | 범위 내 가장 작은 분수의 분모를 나타내는 32비트 정수입니다. 음수가 아니어야 합니다. |
| numerator2 | Int32 | 범위 내 가장 큰 분수의 분자를 나타내는 32비트 정수입니다. 음수가 아니어야 합니다. |
| demoninator2 | Int32 | 범위 내 가장 큰 분수의 분모를 나타내는 32비트 정수입니다. 음수가 아니어야 합니다. |

### See Also

* class [Encoder](../../encoder/)
* class [EncoderParameter](../)
* namespace [Aspose.Drawing.Imaging](../../encoderparameter/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EncoderParameter(Encoder, string) {#constructor_15}

지정된 Encoder 객체와 문자 문자열을 사용하여 [`EncoderParameter`](../) 클래스의 새 인스턴스를 초기화합니다. 문자열은 EncoderParameter 객체에 저장되기 전에 널 종료 ASCII 문자열로 변환됩니다. ValueType 속성을 ValueTypeAscii로 설정하고, NumberOfValues 속성을 NULL 종료 문자를 포함한 ASCII 문자열의 길이로 설정합니다.

```csharp
public EncoderParameter(Encoder encoder, string value)
```

| Parameter | Type | 설명 |
| --- | --- | --- |
| encoder | Encoder | 파라미터 카테고리의 전역 고유 식별자를 캡슐화하는 Encoder 객체. |
| 값 | String | EncoderParameter 객체에 저장된 값을 지정하는 문자열입니다. |

### See Also

* class [Encoder](../../encoder/)
* class [EncoderParameter](../)
* namespace [Aspose.Drawing.Imaging](../../encoderparameter/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EncoderParameter(Encoder, byte[]) {#constructor_2}

지정된 Encoder 객체와 부호 없는 8비트 정수 배열을 사용하여 [`EncoderParameter`](../) 클래스의 새 인스턴스를 초기화합니다. ValueType 속성을 ValueTypeByte로 설정하고, NumberOfValues 속성을 배열의 요소 개수로 설정합니다.

```csharp
public EncoderParameter(Encoder encoder, byte[] value)
```

| Parameter | Type | 설명 |
| --- | --- | --- |
| encoder | Encoder | 파라미터 카테고리의 전역 고유 식별자를 캡슐화하는 Encoder 객체. |
| 값 | Byte[] | EncoderParameter 객체에 저장된 값을 지정하는 8비트 부호 없는 정수 배열입니다. |

### See Also

* class [Encoder](../../encoder/)
* class [EncoderParameter](../)
* namespace [Aspose.Drawing.Imaging](../../encoderparameter/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EncoderParameter(Encoder, byte[], bool) {#constructor_3}

지정된 Encoder 객체와 바이트 배열을 사용하여 [`EncoderParameter`](../) 클래스의 새 인스턴스를 초기화합니다. ValueType 속성을 ValueTypeUndefined 또는 ValueTypeByte로 설정하고, NumberOfValues 속성을 배열의 요소 개수로 설정합니다.

```csharp
public EncoderParameter(Encoder encoder, byte[] value, bool undefined)
```

| Parameter | Type | 설명 |
| --- | --- | --- |
| encoder | Encoder | 파라미터 카테고리의 전역 고유 식별자를 캡슐화하는 Encoder 객체. |
| 값 | Byte[] | EncoderParameter 객체에 저장된 값을 지정하는 바이트 배열입니다. |
| 정의되지 않음 | Boolean | true이면 ValueType 속성을 ValueTypeUndefined로 설정하고, 그렇지 않으면 ValueType 속성을 ValueTypeByte로 설정합니다. |

### See Also

* class [Encoder](../../encoder/)
* class [EncoderParameter](../)
* namespace [Aspose.Drawing.Imaging](../../encoderparameter/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EncoderParameter(Encoder, short[]) {#constructor_5}

지정된 Encoder 객체와 16비트 정수 배열을 사용하여 [`EncoderParameter`](../) 클래스의 새 인스턴스를 초기화합니다. ValueType 속성을 ValueTypeShort로 설정하고, NumberOfValues 속성을 배열의 요소 개수로 설정합니다.

```csharp
public EncoderParameter(Encoder encoder, short[] value)
```

| Parameter | Type | 설명 |
| --- | --- | --- |
| encoder | Encoder | 파라미터 카테고리의 전역 고유 식별자를 캡슐화하는 Encoder 객체. |
| 값 | Int16[] | EncoderParameter 객체에 저장된 값을 지정하는 16비트 정수 배열입니다. 배열의 정수는 음수가 아니어야 합니다. |

### See Also

* class [Encoder](../../encoder/)
* class [EncoderParameter](../)
* namespace [Aspose.Drawing.Imaging](../../encoderparameter/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EncoderParameter(Encoder, long[]) {#constructor_13}

지정된 Encoder 객체와 64비트 정수 배열을 사용하여 [`EncoderParameter`](../) 클래스의 새 인스턴스를 초기화합니다. ValueType 속성을 ValueTypeLong (32비트)으로 설정하고, NumberOfValues 속성을 배열의 요소 개수로 설정합니다.

```csharp
public EncoderParameter(Encoder encoder, long[] value)
```

| Parameter | Type | 설명 |
| --- | --- | --- |
| encoder | Encoder | 파라미터 카테고리의 전역 고유 식별자를 캡슐화하는 Encoder 객체. |
| 값 | Int64[] | EncoderParameter 객체에 저장된 값을 지정하는 64비트 정수 배열입니다. 배열의 정수는 음수가 아니어야 합니다. 64비트 정수는 EncoderParameter 객체에 저장되기 전에 32비트 정수로 변환됩니다. |

### See Also

* class [Encoder](../../encoder/)
* class [EncoderParameter](../)
* namespace [Aspose.Drawing.Imaging](../../encoderparameter/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EncoderParameter(Encoder, int[], int[]) {#constructor_9}

지정된 Encoder 객체와 32비트 정수 두 배열을 사용하여 [`EncoderParameter`](../) 클래스의 새 인스턴스를 초기화합니다. 두 배열은 분수 배열을 나타냅니다. ValueType 속성을 ValueTypeRational로 설정하고, NumberOfValues 속성을 *numerator* 배열의 요소 개수로 설정합니다. 이 개수는 *denominator* 배열의 요소 개수와 동일해야 합니다.

```csharp
public EncoderParameter(Encoder encoder, int[] numerator, int[] denominator)
```

| Parameter | Type | 설명 |
| --- | --- | --- |
| encoder | Encoder | 파라미터 카테고리의 전역 고유 식별자를 캡슐화하는 Encoder 객체. |
| 분자 | Int32[] | 분수의 분자를 지정하는 32비트 정수 배열입니다. 배열의 정수는 음수가 아니어야 합니다. |
| 분모 | Int32[] | 분수의 분모를 지정하는 32비트 정수 배열입니다. 배열의 정수는 음수가 아니어야 합니다. 특정 인덱스의 분모는 같은 인덱스의 분자와 짝을 이룹니다. |

### See Also

* class [Encoder](../../encoder/)
* class [EncoderParameter](../)
* namespace [Aspose.Drawing.Imaging](../../encoderparameter/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EncoderParameter(Encoder, long[], long[]) {#constructor_14}

지정된 Encoder 객체와 64비트 정수 두 배열을 사용하여 [`EncoderParameter`](../) 클래스의 새 인스턴스를 초기화합니다. 두 배열은 정수 범위 배열을 나타냅니다. ValueType 속성을 ValueTypeLongRange로 설정하고, NumberOfValues 속성을 *rangebegin* 배열의 요소 개수로 설정합니다. 이 개수는 *rangeend* 배열의 요소 개수와 동일해야 합니다.

```csharp
public EncoderParameter(Encoder encoder, long[] rangebegin, long[] rangeend)
```

| Parameter | Type | 설명 |
| --- | --- | --- |
| encoder | Encoder | 파라미터 카테고리의 전역 고유 식별자를 캡슐화하는 Encoder 객체. |
| rangebegin | Int64[] | 정수 범위의 최소값을 지정하는 64비트 정수 배열입니다. 배열의 정수는 음수가 아니어야 합니다. 64비트 정수는 EncoderParameter 객체에 저장되기 전에 32비트 정수로 변환됩니다. |
| rangeend | Int64[] | 정수 범위의 최대값을 지정하는 64비트 정수 배열입니다. 배열의 정수는 음수가 아니어야 합니다. 64비트 정수는 EncoderParameters 객체에 저장되기 전에 32비트 정수로 변환됩니다. 특정 인덱스의 최대값은 같은 인덱스의 최소값과 짝을 이룹니다. |

### See Also

* class [Encoder](../../encoder/)
* class [EncoderParameter](../)
* namespace [Aspose.Drawing.Imaging](../../encoderparameter/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EncoderParameter(Encoder, int[], int[], int[], int[]) {#constructor_10}

지정된 Encoder 객체와 32비트 정수 네 배열을 사용하여 [`EncoderParameter`](../) 클래스의 새 인스턴스를 초기화합니다. 네 배열은 유리 범위 배열을 나타냅니다. 유리 범위는 최소 분수값부터 최대 분수값까지의 모든 분수 집합입니다. ValueType 속성을 ValueTypeRationalRange로 설정하고, NumberOfValues 속성을 *numerator1* 배열의 요소 개수로 설정합니다. 이 개수는 다른 세 배열의 요소 개수와 동일해야 합니다.

```csharp
public EncoderParameter(Encoder encoder, int[] numerator1, int[] denominator1, int[] numerator2, 
    int[] denominator2)
```

| Parameter | Type | 설명 |
| --- | --- | --- |
| encoder | Encoder | 파라미터 카테고리의 전역 고유 식별자를 캡슐화하는 Encoder 객체. |
| 분자1 | Int32[] | 범위의 최소값에 대한 분자를 지정하는 32비트 정수 배열입니다. 배열의 정수는 음수가 아니어야 합니다. |
| denominator1 | Int32[] | 범위의 최소값에 대한 분모를 지정하는 32비트 정수 배열입니다. 배열의 정수는 음수가 아니어야 합니다. |
| numerator2 | Int32[] | 범위의 최대값에 대한 분자를 지정하는 32비트 정수 배열입니다. 배열의 정수는 음수가 아니어야 합니다. |
| denominator2 | Int32[] | 범위의 최대값에 대한 분모를 지정하는 32비트 정수 배열입니다. 배열의 정수는 음수가 아니어야 합니다. |

### See Also

* class [Encoder](../../encoder/)
* class [EncoderParameter](../)
* namespace [Aspose.Drawing.Imaging](../../encoderparameter/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EncoderParameter(Encoder, int, int, int) {#constructor_7}

지정된 Encoder 객체와 값의 개수, 값의 데이터 형식, 그리고 EncoderParameter 객체에 저장된 값에 대한 포인터를 지정하는 세 정수를 사용하여 [`EncoderParameter`](../) 클래스의 새 인스턴스를 초기화합니다.

```csharp
public EncoderParameter(Encoder encoder, int numberOfValues, int type, int value)
```

| Parameter | Type | 설명 |
| --- | --- | --- |
| encoder | Encoder | 파라미터 카테고리의 전역 고유 식별자를 캡슐화하는 Encoder 객체. |
| numberOfValues | Int32 | EncoderParameter 객체에 저장된 값의 개수를 지정하는 정수입니다. NumberOfValues 속성이 이 값으로 설정됩니다. |
| type | Int32 | EncoderParameter 객체에 저장된 값의 데이터 형식을 지정하는 EncoderParameterValueType 열거형의 멤버입니다. Type 및 ValueType 속성이 이 값으로 설정됩니다. |
| 값 | Int32 | *type* 매개변수에 의해 지정된 유형의 값 배열에 대한 포인터입니다. |

### See Also

* class [Encoder](../../encoder/)
* class [EncoderParameter](../)
* namespace [Aspose.Drawing.Imaging](../../encoderparameter/)
* assembly [Aspose.Drawing.Common](../../../)


