---
title: "Delegate Graphics.DrawImageAbort"
second_title: "Aspose.Drawing for .NET API 참조"
description: "DrawImage 메서드가 실행을 조기에 취소하고 이미지를 그리는 것을 중단해야 하는 시점을 결정하는 콜백 메서드를 제공합니다."
type: docs
weight: 510
url: /ko/net/aspose.drawing/graphics.drawimageabort/
---
## Graphics.DrawImageAbort delegate

[`DrawImage`](../graphics/drawimage/) 메서드가 실행을 조기에 취소하고 이미지를 그리는 것을 중단해야 하는 시점을 결정하는 콜백 메서드를 제공합니다.

```csharp
public delegate bool DrawImageAbort(IntPtr callbackdata);
```

| Parameter | Type | 설명 |
| --- | --- | --- |
| callbackdata | IntPtr | 콜백 메서드에 대한 데이터를 지정하는 내부 포인터입니다. 이 매개변수는 모든 [`DrawImage`](../graphics/drawimage/) 오버로드에서 전달되지 않을 수 있습니다. 값이 Zero인지 확인하여 존재 여부를 테스트할 수 있습니다. |

### Return Value

이 메서드는 [`DrawImage`](../graphics/drawimage/) 메서드가 실행을 조기에 중단해야 한다고 판단하면 true를 반환합니다. 그렇지 않으면 [`DrawImage`](../graphics/drawimage/) 메서드가 계속 실행되어야 함을 나타내는 false를 반환합니다.

### See Also

* class [Graphics](../graphics/)
* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


