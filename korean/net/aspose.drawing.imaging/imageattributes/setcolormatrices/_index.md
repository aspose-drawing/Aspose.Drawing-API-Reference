---
title: "ImageAttributes.SetColorMatrices"
second_title: "Aspose.Drawing for .NET API 참조"
description: "ImageAttributes 메서드. 기본 범주에 대한 색 보정 행렬과 그레이스케일 보정 행렬을 설정합니다."
type: docs
weight: 160
url: /ko/net/aspose.drawing.imaging/imageattributes/setcolormatrices/
---
## SetColorMatrices(ColorMatrix, ColorMatrix) {#setcolormatrices}

기본 카테고리에 대한 색상 조정 행렬 및 그레이스케일 조정 행렬을 설정합니다.

```csharp
public void SetColorMatrices(ColorMatrix newColorMatrix, ColorMatrix grayMatrix)
```

| Parameter | Type | 설명 |
| --- | --- | --- |
| newColorMatrix | ColorMatrix | 색 보정 행렬입니다. |
| grayMatrix | ColorMatrix | 그레이스케일 보정 행렬입니다. |

### See Also

* class [ColorMatrix](../../colormatrix/)
* class [ImageAttributes](../)
* namespace [Aspose.Drawing.Imaging](../../imageattributes/)
* assembly [Aspose.Drawing.Common](../../../)

---

## SetColorMatrices(ColorMatrix, ColorMatrix, ColorMatrixFlag) {#setcolormatrices_1}

기본 카테고리에 대한 색상 조정 행렬 및 그레이스케일 조정 행렬을 설정합니다.

```csharp
public void SetColorMatrices(ColorMatrix newColorMatrix, ColorMatrix grayMatrix, 
    ColorMatrixFlag flags)
```

| Parameter | Type | 설명 |
| --- | --- | --- |
| newColorMatrix | ColorMatrix | 색 보정 행렬입니다. |
| grayMatrix | ColorMatrix | 그레이스케일 보정 행렬입니다. |
| 플래그 | ColorMatrixFlag | 색 보정 및 그레이스케일 보정 행렬에 의해 영향을 받는 이미지 및 색상의 유형을 지정하는 ColorMatrixFlag의 요소입니다. |

### See Also

* class [ColorMatrix](../../colormatrix/)
* enum [ColorMatrixFlag](../../colormatrixflag/)
* class [ImageAttributes](../)
* namespace [Aspose.Drawing.Imaging](../../imageattributes/)
* assembly [Aspose.Drawing.Common](../../../)

---

## SetColorMatrices(ColorMatrix, ColorMatrix, ColorMatrixFlag, ColorAdjustType) {#setcolormatrices_2}

지정된 카테고리에 대한 색상 조정 행렬 및 그레이스케일 조정 행렬을 설정합니다.

```csharp
public void SetColorMatrices(ColorMatrix newColorMatrix, ColorMatrix grayMatrix, 
    ColorMatrixFlag mode, ColorAdjustType type)
```

| Parameter | Type | 설명 |
| --- | --- | --- |
| newColorMatrix | ColorMatrix | 색 보정 행렬입니다. |
| grayMatrix | ColorMatrix | 그레이스케일 보정 행렬입니다. |
| 모드 | ColorMatrixFlag | 색 보정 및 그레이스케일 보정 행렬에 의해 영향을 받는 이미지 및 색상의 유형을 지정하는 ColorMatrixFlag의 요소입니다. |
| type | ColorAdjustType | 색 보정 및 그레이스케일 보정 행렬이 설정되는 범주를 지정하는 ColorAdjustType의 요소입니다. |

### See Also

* class [ColorMatrix](../../colormatrix/)
* enum [ColorMatrixFlag](../../colormatrixflag/)
* enum [ColorAdjustType](../../coloradjusttype/)
* class [ImageAttributes](../)
* namespace [Aspose.Drawing.Imaging](../../imageattributes/)
* assembly [Aspose.Drawing.Common](../../../)


