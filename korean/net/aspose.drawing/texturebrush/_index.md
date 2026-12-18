---
title: "TextureBrush 클래스"
second_title: "Aspose.Drawing for .NET API 참조"
description: "Aspose.Drawing.TextureBrush 클래스. TextureBrush 클래스의 각 속성은 이미지를 사용하여 도형 내부를 채우는 Brush 객체입니다. 이 클래스는 상속할 수 없습니다."
type: docs
weight: 1210
url: /ko/net/aspose.drawing/texturebrush/
---
## TextureBrush class

TextureBrush 클래스의 각 속성은 이미지를 사용하여 도형의 내부를 채우는 Brush 객체입니다. 이 클래스는 상속될 수 없습니다.

```csharp
public sealed class TextureBrush : Brush
```

## Constructors

| Name | 설명 |
| --- | --- |
| [TextureBrush](texturebrush/#constructor)(Image) | 지정된 이미지를 사용하는 `TextureBrush` 클래스의 새 인스턴스를 초기화합니다. |
| [TextureBrush](texturebrush/#constructor_3)(Image, RectangleF) | 지정된 이미지와 경계 사각형을 사용하는 `TextureBrush` 클래스의 새 인스턴스를 초기화합니다. |
| [TextureBrush](texturebrush/#constructor_1)(Image, WrapMode) | 지정된 이미지와 랩 모드를 사용하는 `TextureBrush` 클래스의 새 인스턴스를 초기화합니다. |
| [TextureBrush](texturebrush/#constructor_4)(Image, RectangleF, ImageAttributes) | 지정된 이미지, 경계 사각형 및 이미지 속성을 사용하는 `TextureBrush` 클래스의 새 인스턴스를 초기화합니다. |
| [TextureBrush](texturebrush/#constructor_2)(Image, WrapMode, RectangleF) | 지정된 이미지, 랩 모드 및 경계 사각형을 사용하는 `TextureBrush` 클래스의 새 인스턴스를 초기화합니다. |

## Properties

| Name | 설명 |
| --- | --- |
| [Image](../../aspose.drawing/texturebrush/image/) { get; } | 이 `TextureBrush` 객체와 연결된 Image 개체를 가져옵니다. |
| [Transform](../../aspose.drawing/texturebrush/transform/) { get; set; } | 이 `TextureBrush` 객체와 연결된 이미지에 대한 로컬 기하 변환을 정의하는 Matrix 객체의 복사본을 가져오거나 설정합니다. |
| [WrapMode](../../aspose.drawing/texturebrush/wrapmode/) { get; set; } | 이 `TextureBrush` 객체의 랩 모드를 나타내는 WrapMode 열거형을 가져오거나 설정합니다. |

## 메서드

| Name | 설명 |
| --- | --- |
| override [Clone](../../aspose.drawing/texturebrush/clone/)() | 이 `TextureBrush` 객체의 정확한 복사본을 생성합니다. |
| [Dispose](../../aspose.drawing/brush/dispose/)() | 이 Brush 객체가 사용한 모든 리소스를 해제합니다. |
| [MultiplyTransform](../../aspose.drawing/texturebrush/multiplytransform/#multiplytransform)(Matrix) | 지정된 Matrix 객체를 앞에 추가하여 이 `TextureBrush` 객체의 로컬 기하 변환을 나타내는 Matrix 객체에 곱합니다. |
| [MultiplyTransform](../../aspose.drawing/texturebrush/multiplytransform/#multiplytransform_1)(Matrix, MatrixOrder) | 지정된 순서대로 지정된 Matrix 객체와 곱하여 이 `TextureBrush` 객체의 로컬 기하 변환을 나타내는 Matrix 객체를 변환합니다. |
| [ResetTransform](../../aspose.drawing/texturebrush/resettransform/)() | 이 `TextureBrush` 객체의 Transform 속성을 단위 행렬로 재설정합니다. |
| [RotateTransform](../../aspose.drawing/texturebrush/rotatetransform/#rotatetransform)(float) | 지정된 각도만큼 이 `TextureBrush` 객체의 로컬 기하 변환을 회전시킵니다. 이 메서드는 회전을 변환 앞에 추가합니다. |
| [RotateTransform](../../aspose.drawing/texturebrush/rotatetransform/#rotatetransform_1)(float, MatrixOrder) | 지정된 순서대로 지정된 각도만큼 이 `TextureBrush` 객체의 로컬 기하 변환을 회전시킵니다. |
| [ScaleTransform](../../aspose.drawing/texturebrush/scaletransform/#scaletransform)(float, float) | 지정된 비율만큼 이 `TextureBrush` 객체의 로컬 기하 변환을 스케일링합니다. 이 메서드는 스케일링 행렬을 변환 앞에 추가합니다. |
| [ScaleTransform](../../aspose.drawing/texturebrush/scaletransform/#scaletransform_1)(float, float, MatrixOrder) | 지정된 순서대로 지정된 비율만큼 이 `TextureBrush` 객체의 로컬 기하 변환을 스케일링합니다. |
| [TranslateTransform](../../aspose.drawing/texturebrush/translatetransform/#translatetransform)(float, float) | 지정된 치수만큼 이 `TextureBrush` 객체의 로컬 기하 변환을 평행 이동합니다. 이 메서드는 변환 앞에 평행 이동을 추가합니다. |
| [TranslateTransform](../../aspose.drawing/texturebrush/translatetransform/#translatetransform_1)(float, float, MatrixOrder) | 지정된 순서대로 지정된 치수만큼 이 `TextureBrush` 객체의 로컬 기하 변환을 평행 이동합니다. |

### See Also

* class [Brush](../brush/)
* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


