---
title: "Image.GetThumbnailImage"
second_title: "Aspose.Drawing for .NET API 참조"
description: "Image 메서드. 이 Image에 대한 썸네일을 반환합니다."
type: docs
weight: 230
url: /ko/net/aspose.drawing/image/getthumbnailimage/
---
## Image.GetThumbnailImage method

이 Image에 대한 썸네일을 반환합니다.

```csharp
public Image GetThumbnailImage(int thumbWidth, int thumbHeight, GetThumbnailImageAbort callback, 
    IntPtr callbackData)
```

| Parameter | Type | 설명 |
| --- | --- | --- |
| thumbWidth | Int32 | 요청된 썸네일 이미지의 너비(픽셀 단위)입니다. |
| thumbHeight | Int32 | 요청된 썸네일 이미지의 높이(픽셀 단위)입니다. |
| callback | GetThumbnailImageAbort | A [`GetThumbnailImageAbort`](../../image.getthumbnailimageabort/) 대리자입니다. 참고: 대리자를 생성하고 해당 대리자에 대한 참조를 *callback* 매개변수로 전달해야 하지만, 이 대리자는 사용되지 않습니다. |
| callbackData | IntPtr | 0이어야 합니다. |

### Return Value

썸네일을 나타내는 Image입니다.

### See Also

* delegate [GetThumbnailImageAbort](../../image.getthumbnailimageabort/)
* class [Image](../)
* namespace [Aspose.Drawing](../../image/)
* assembly [Aspose.Drawing.Common](../../../)


