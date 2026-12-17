---
title: "ImageAttributes.SetWrapMode"
second_title: "Aspose.Drawing 适用于 .NET API 参考"
description: "ImageAttributes 方法。设置用于决定如何在形状或形状边界上平铺纹理的包装模式。当纹理小于要填充的形状时，纹理会在形状上平铺以填充。"
type: docs
weight: 240
url: /zh/net/aspose.drawing.imaging/imageattributes/setwrapmode/
---
## SetWrapMode(WrapMode) {#setwrapmode}

设置用于决定如何在形状上或形状边界处平铺纹理的包装模式。当纹理小于要填充的形状时，纹理会在形状上平铺以填充它。

```csharp
public void SetWrapMode(WrapMode mode)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 模式 | WrapMode | WrapMode 的一个元素，指定如何使用图像的重复副本来平铺区域。 |

### 另请参阅

* enum [WrapMode](../../../aspose.drawing.drawing2d/wrapmode/)
* class [ImageAttributes](../)
* namespace [Aspose.Drawing.Imaging](../../imageattributes/)
* assembly [Aspose.Drawing.Common](../../../)

---

## SetWrapMode(WrapMode, Color) {#setwrapmode_1}

设置用于决定如何在形状上或形状边界处平铺纹理的包装模式和颜色。当纹理小于要填充的形状时，纹理会在形状上平铺以填充它。

```csharp
public void SetWrapMode(WrapMode mode, Color color)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 模式 | WrapMode | WrapMode 的一个元素，指定如何使用图像的重复副本来平铺区域。 |
| color | Color | 一个 Color 对象，指定渲染图像之外像素的颜色。如果 mode 参数设置为 Clamp 并且传递给 [`DrawImage`](../../../aspose.drawing/graphics/drawimage/) 的源矩形大于图像本身，则此颜色可见。 |

### 另请参阅

* enum [WrapMode](../../../aspose.drawing.drawing2d/wrapmode/)
* struct [Color](../../../aspose.drawing/color/)
* class [ImageAttributes](../)
* namespace [Aspose.Drawing.Imaging](../../imageattributes/)
* assembly [Aspose.Drawing.Common](../../../)

---

## SetWrapMode(WrapMode, Color, bool) {#setwrapmode_2}

设置用于决定如何在形状上或形状边界处平铺纹理的包装模式和颜色。当纹理小于要填充的形状时，纹理会在形状上平铺以填充它。

```csharp
public void SetWrapMode(WrapMode mode, Color color, bool clamp)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 模式 | WrapMode | WrapMode 的一个元素，指定如何使用图像的重复副本来平铺区域。 |
| color | Color | 一个颜色对象，指定渲染图像之外像素的颜色。如果 mode 参数设置为 Clamp 并且传递给 [`DrawImage`](../../../aspose.drawing/graphics/drawimage/) 的源矩形大于图像本身，则此颜色可见。 |
| clamp | Boolean | 此参数无效。将其设为 false。 |

### 另请参阅

* enum [WrapMode](../../../aspose.drawing.drawing2d/wrapmode/)
* struct [Color](../../../aspose.drawing/color/)
* class [ImageAttributes](../)
* namespace [Aspose.Drawing.Imaging](../../imageattributes/)
* assembly [Aspose.Drawing.Common](../../../)


