---
title: "ImageAttributes.SetWrapMode"
second_title: "Aspose.Drawing for .NET API 참조"
description: "ImageAttributes 메서드. 래핑 모드를 설정하여 텍스처를 도형 전체 또는 도형 경계에 어떻게 타일링할지 결정합니다. 텍스처가 도형보다 작을 경우 텍스처가 도형을 채우도록 타일링됩니다."
type: docs
weight: 240
url: /ko/net/aspose.drawing.imaging/imageattributes/setwrapmode/
---
## SetWrapMode(WrapMode) {#setwrapmode}

텍스처를 도형 전체 또는 도형 경계에 타일링하는 방식을 결정하는 랩 모드를 설정합니다. 텍스처가 도형보다 작을 경우, 텍스처가 도형을 채우도록 타일링됩니다.

```csharp
public void SetWrapMode(WrapMode mode)
```

| Parameter | Type | 설명 |
| --- | --- | --- |
| 모드 | WrapMode | WrapMode 요소로, 이미지의 반복 복사본이 영역을 타일링하는 방식을 지정합니다. |

### See Also

* enum [WrapMode](../../../aspose.drawing.drawing2d/wrapmode/)
* class [ImageAttributes](../)
* namespace [Aspose.Drawing.Imaging](../../imageattributes/)
* assembly [Aspose.Drawing.Common](../../../)

---

## SetWrapMode(WrapMode, Color) {#setwrapmode_1}

텍스처를 도형 전체 또는 도형 경계에 타일링하는 방식을 결정하는 랩 모드와 색상을 설정합니다. 텍스처가 도형보다 작을 경우, 텍스처가 도형을 채우도록 타일링됩니다.

```csharp
public void SetWrapMode(WrapMode mode, Color color)
```

| Parameter | Type | 설명 |
| --- | --- | --- |
| 모드 | WrapMode | WrapMode 요소로, 이미지의 반복 복사본이 영역을 타일링하는 방식을 지정합니다. |
| color | Color | 렌더링된 이미지 외부 픽셀의 색상을 지정하는 Color 객체입니다. mode 매개변수가 Clamp로 설정되고 [`DrawImage`](../../../aspose.drawing/graphics/drawimage/)에 전달된 소스 사각형이 이미지 자체보다 클 경우 이 색상이 표시됩니다. |

### See Also

* enum [WrapMode](../../../aspose.drawing.drawing2d/wrapmode/)
* struct [Color](../../../aspose.drawing/color/)
* class [ImageAttributes](../)
* namespace [Aspose.Drawing.Imaging](../../imageattributes/)
* assembly [Aspose.Drawing.Common](../../../)

---

## SetWrapMode(WrapMode, Color, bool) {#setwrapmode_2}

텍스처를 도형 전체 또는 도형 경계에 타일링하는 방식을 결정하는 랩 모드와 색상을 설정합니다. 텍스처가 도형보다 작을 경우, 텍스처가 도형을 채우도록 타일링됩니다.

```csharp
public void SetWrapMode(WrapMode mode, Color color, bool clamp)
```

| Parameter | Type | 설명 |
| --- | --- | --- |
| 모드 | WrapMode | WrapMode 요소로, 이미지의 반복 복사본이 영역을 타일링하는 방식을 지정합니다. |
| color | Color | 렌더링된 이미지 외부 픽셀의 색상을 지정하는 색상 객체입니다. mode 매개변수가 Clamp로 설정되고 [`DrawImage`](../../../aspose.drawing/graphics/drawimage/)에 전달된 소스 사각형이 이미지 자체보다 클 경우 이 색상이 표시됩니다. |
| clamp | Boolean | 이 매개변수는 효과가 없습니다. false 로 설정하십시오. |

### See Also

* enum [WrapMode](../../../aspose.drawing.drawing2d/wrapmode/)
* struct [Color](../../../aspose.drawing/color/)
* class [ImageAttributes](../)
* namespace [Aspose.Drawing.Imaging](../../imageattributes/)
* assembly [Aspose.Drawing.Common](../../../)


