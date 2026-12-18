---
title: "Bitmap.Clone"
second_title: "Aspose.Drawing for .NET API 참조"
description: "Bitmap method. Rectangle 구조로 정의되고 지정된 PixelFormat 열거형을 가진 이 비트맵의 일부를 복사합니다."
type: docs
weight: 100
url: /ko/net/aspose.drawing/bitmap/clone/
---
## Clone(Rectangle, PixelFormat) {#clone}

Rectangle 구조체로 정의되고 지정된 PixelFormat 열거형을 가진 이 Bitmap의 섹션 복사본을 생성합니다.

```csharp
public Bitmap Clone(Rectangle rect, PixelFormat format)
```

| Parameter | Type | 설명 |
| --- | --- | --- |
| rect | Rectangle | 복사할 이 비트맵의 영역을 정의합니다. 좌표는 이 비트맵을 기준으로 합니다. |
| 포맷 | PixelFormat | 대상 비트맵에 대한 PixelFormat 열거형을 지정합니다. |

### Return Value

이 메서드가 생성하는 새 비트맵입니다.

### See Also

* struct [Rectangle](../../rectangle/)
* enum [PixelFormat](../../../aspose.drawing.imaging/pixelformat/)
* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Clone(RectangleF, PixelFormat) {#clone_1}

지정된 PixelFormat 열거형으로 정의된 이 Bitmap 섹션의 복사본을 생성합니다.

```csharp
public Bitmap Clone(RectangleF rect, PixelFormat format)
```

| Parameter | Type | 설명 |
| --- | --- | --- |
| rect | RectangleF | 복사할 이 비트맵의 영역을 정의합니다. |
| 포맷 | PixelFormat | 대상 비트맵에 대한 PixelFormat 열거형을 지정합니다. |

### Return Value

이 메서드가 생성하는 비트맵입니다.

### 예외

| 예외 | 조건 |
| --- | --- |
| OutOfMemoryException | *rect* 은 소스 비트맵 경계 밖에 있습니다. |
| ArgumentException | *rect* 의 높이 또는 너비가 0입니다. |

### See Also

* struct [RectangleF](../../rectanglef/)
* enum [PixelFormat](../../../aspose.drawing.imaging/pixelformat/)
* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)


