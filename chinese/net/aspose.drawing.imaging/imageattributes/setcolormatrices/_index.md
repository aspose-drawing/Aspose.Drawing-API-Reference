---
title: "ImageAttributes.SetColorMatrices"
second_title: "Aspose.Drawing 适用于 .NET API 参考"
description: "ImageAttributes 方法。设置默认类别的 coloradjustment 矩阵和 grayscaleadjustment 矩阵。"
type: docs
weight: 160
url: /zh/net/aspose.drawing.imaging/imageattributes/setcolormatrices/
---
## SetColorMatrices(ColorMatrix, ColorMatrix) {#setcolormatrices}

为默认类别设置颜色调整矩阵和灰度调整矩阵。

```csharp
public void SetColorMatrices(ColorMatrix newColorMatrix, ColorMatrix grayMatrix)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| newColorMatrix | ColorMatrix | color-adjustment 矩阵。 |
| grayMatrix | ColorMatrix | grayscale-adjustment 矩阵。 |

### 另请参阅

* class [ColorMatrix](../../colormatrix/)
* class [ImageAttributes](../)
* namespace [Aspose.Drawing.Imaging](../../imageattributes/)
* assembly [Aspose.Drawing.Common](../../../)

---

## SetColorMatrices(ColorMatrix, ColorMatrix, ColorMatrixFlag) {#setcolormatrices_1}

为默认类别设置颜色调整矩阵和灰度调整矩阵。

```csharp
public void SetColorMatrices(ColorMatrix newColorMatrix, ColorMatrix grayMatrix, 
    ColorMatrixFlag flags)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| newColorMatrix | ColorMatrix | color-adjustment 矩阵。 |
| grayMatrix | ColorMatrix | grayscale-adjustment 矩阵。 |
| 标志 | ColorMatrixFlag | ColorMatrixFlag 的一个元素，指定将受到 color-adjustment 和 grayscale-adjustment 矩阵影响的图像和颜色类型。 |

### 另请参阅

* class [ColorMatrix](../../colormatrix/)
* enum [ColorMatrixFlag](../../colormatrixflag/)
* class [ImageAttributes](../)
* namespace [Aspose.Drawing.Imaging](../../imageattributes/)
* assembly [Aspose.Drawing.Common](../../../)

---

## SetColorMatrices(ColorMatrix, ColorMatrix, ColorMatrixFlag, ColorAdjustType) {#setcolormatrices_2}

为指定类别设置颜色调整矩阵和灰度调整矩阵。

```csharp
public void SetColorMatrices(ColorMatrix newColorMatrix, ColorMatrix grayMatrix, 
    ColorMatrixFlag mode, ColorAdjustType type)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| newColorMatrix | ColorMatrix | color-adjustment 矩阵。 |
| grayMatrix | ColorMatrix | grayscale-adjustment 矩阵。 |
| 模式 | ColorMatrixFlag | ColorMatrixFlag 的一个元素，指定将受到 color-adjustment 和 grayscale-adjustment 矩阵影响的图像和颜色类型。 |
| 类型 | ColorAdjustType | ColorAdjustType 的一个元素，指定设置 color-adjustment 和 grayscale-adjustment 矩阵的类别。 |

### 另请参阅

* class [ColorMatrix](../../colormatrix/)
* enum [ColorMatrixFlag](../../colormatrixflag/)
* enum [ColorAdjustType](../../coloradjusttype/)
* class [ImageAttributes](../)
* namespace [Aspose.Drawing.Imaging](../../imageattributes/)
* assembly [Aspose.Drawing.Common](../../../)


