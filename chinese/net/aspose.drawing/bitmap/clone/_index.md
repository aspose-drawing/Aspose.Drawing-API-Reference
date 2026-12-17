---
title: "Bitmap.Clone"
second_title: "Aspose.Drawing 适用于 .NET API 参考"
description: "Bitmap 方法。创建此 Bitmap 中由 Rectangle 结构定义的区域的副本，并使用指定的 PixelFormat 枚举。"
type: docs
weight: 100
url: /zh/net/aspose.drawing/bitmap/clone/
---
## Clone(Rectangle, PixelFormat) {#clone}

创建此 Bitmap 中由 Rectangle 结构定义且具有指定 PixelFormat 枚举的区域的副本。

```csharp
public Bitmap Clone(Rectangle rect, PixelFormat format)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| rect | Rectangle | 定义要复制的此 Bitmap 的部分。坐标相对于此 Bitmap。 |
| 格式 | PixelFormat | 指定目标 Bitmap 的 PixelFormat 枚举。 |

### 返回值

此方法创建的新 Bitmap。

### 另请参阅

* struct [Rectangle](../../rectangle/)
* enum [PixelFormat](../../../aspose.drawing.imaging/pixelformat/)
* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Clone(RectangleF, PixelFormat) {#clone_1}

创建此 Bitmap 中使用指定 PixelFormat 枚举定义的区域的副本。

```csharp
public Bitmap Clone(RectangleF rect, PixelFormat format)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| rect | RectangleF | 定义要复制的此 Bitmap 的部分。 |
| 格式 | PixelFormat | 指定目标 Bitmap 的 PixelFormat 枚举。 |

### 返回值

此方法创建的 Bitmap。

### 异常

| 异常 | 条件 |
| --- | --- |
| OutOfMemoryException | *rect* 超出源 bitmap 的边界。 |
| ArgumentException | *rect* 的高度或宽度为 0。 |

### 另请参阅

* struct [RectangleF](../../rectanglef/)
* enum [PixelFormat](../../../aspose.drawing.imaging/pixelformat/)
* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)


