---
title: "Color.FromArgb"
second_title: "Aspose.Drawing for .NET API 참조"
description: "Color 메서드. 32비트 ARGB 값으로부터 Color 구조체를 생성합니다."
type: docs
weight: 1430
url: /ko/net/aspose.drawing/color/fromargb/
---
## FromArgb(int) {#fromargb}

32비트 ARGB 값으로부터 Color 구조체를 생성합니다.

```csharp
public static Color FromArgb(int argb)
```

| Parameter | Type | 설명 |
| --- | --- | --- |
| argb | Int32 | 32비트 ARGB 값을 지정하는 값입니다. |

### Return Value

이 메서드가 생성하는 Color 구조체입니다.

### See Also

* struct [Color](../)
* namespace [Aspose.Drawing](../../color/)
* assembly [Aspose.Drawing.Common](../../../)

---

## FromArgb(int, Color) {#fromargb_1}

지정된 Color 구조체를 기반으로 새 알파 값을 지정하여 Color 구조체를 생성합니다. 이 메서드는 알파 값으로 32비트 값을 전달할 수 있지만, 해당 값은 8비트로 제한됩니다.

```csharp
public static Color FromArgb(int alpha, Color baseColor)
```

| Parameter | Type | 설명 |
| --- | --- | --- |
| alpha | Int32 | 새 Color의 알파 값입니다. 유효한 값은 0부터 255까지입니다. |
| baseColor | Color | 새 Color를 생성할 기반 Color입니다. |

### Return Value

이 메서드가 생성하는 Color입니다.

### See Also

* struct [Color](../)
* namespace [Aspose.Drawing](../../color/)
* assembly [Aspose.Drawing.Common](../../../)

---

## FromArgb(int, int, int) {#fromargb_2}

지정된 8비트 색상 값(빨강, 초록, 파랑)으로부터 Color 구조체를 생성합니다. 알파 값은 암시적으로 255(완전 불투명)입니다. 이 메서드는 각 색상 구성 요소에 32비트 값을 전달할 수 있지만, 각 구성 요소의 값은 8비트로 제한됩니다.

```csharp
public static Color FromArgb(int red, int green, int blue)
```

| Parameter | Type | 설명 |
| --- | --- | --- |
| red | Int32 | 새 Color의 빨간색 구성 요소 값입니다. 유효한 값은 0부터 255까지입니다. |
| green | Int32 | 새 Color의 초록색 구성 요소 값입니다. 유효한 값은 0부터 255까지입니다. |
| blue | Int32 | 새 Color의 파란색 구성 요소 값입니다. 유효한 값은 0부터 255까지입니다. |

### Return Value

이 메서드가 생성하는 Color입니다.

### See Also

* struct [Color](../)
* namespace [Aspose.Drawing](../../color/)
* assembly [Aspose.Drawing.Common](../../../)

---

## FromArgb(int, int, int, int) {#fromargb_3}

네 개의 ARGB 구성 요소(알파, 빨강, 초록, 파랑) 값으로부터 Color 구조체를 생성합니다. 이 메서드는 각 구성 요소에 32비트 값을 전달할 수 있지만, 각 구성 요소의 값은 8비트로 제한됩니다.

```csharp
public static Color FromArgb(int alpha, int red, int green, int blue)
```

| Parameter | Type | 설명 |
| --- | --- | --- |
| alpha | Int32 | 알파 구성 요소입니다. 유효한 값은 0부터 255까지입니다. |
| red | Int32 | 빨간색 구성 요소입니다. 유효한 값은 0부터 255까지입니다. |
| green | Int32 | 초록색 구성 요소입니다. 유효한 값은 0부터 255까지입니다. |
| blue | Int32 | 파란색 구성 요소입니다. 유효한 값은 0부터 255까지입니다. |

### Return Value

이 메서드가 생성하는 Color입니다.

### See Also

* struct [Color](../)
* namespace [Aspose.Drawing](../../color/)
* assembly [Aspose.Drawing.Common](../../../)


