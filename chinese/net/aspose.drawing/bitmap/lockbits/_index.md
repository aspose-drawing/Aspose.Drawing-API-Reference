---
title: "Bitmap.LockBits"
second_title: "Aspose.Drawing 适用于 .NET API 参考"
description: "Bitmap 方法。将 Bitmap 锁定到系统内存中。"
type: docs
weight: 130
url: /zh/net/aspose.drawing/bitmap/lockbits/
---
## Bitmap.LockBits method

将 Bitmap 锁定到系统内存中。

```csharp
public BitmapData LockBits(Rectangle rect, ImageLockMode flags, PixelFormat format)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| rect | Rectangle | 指定要锁定的 Bitmap 部分的 Rectangle 结构。 |
| 标志 | ImageLockMode | 指定 Bitmap 访问级别（读/写）的 ImageLockMode 枚举。 |
| 格式 | PixelFormat | 指定此 Bitmap 数据格式的 PixelFormat 枚举。 |

### 返回值

包含此锁定操作信息的 BitmapData。

### 另请参阅

* class [BitmapData](../../../aspose.drawing.imaging/bitmapdata/)
* struct [Rectangle](../../rectangle/)
* enum [ImageLockMode](../../../aspose.drawing.imaging/imagelockmode/)
* enum [PixelFormat](../../../aspose.drawing.imaging/pixelformat/)
* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)


