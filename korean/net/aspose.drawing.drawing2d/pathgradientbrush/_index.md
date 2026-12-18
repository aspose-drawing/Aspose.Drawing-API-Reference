---
title: "클래스 PathGradientBrush"
second_title: "Aspose.Drawing for .NET API 참조"
description: "Aspose.Drawing.Drawing2D.PathGradientBrush 클래스. 그래디언트로 GraphicsPath 객체의 내부를 채우는 Brush 객체를 캡슐화합니다. 이 클래스는 상속할 수 없습니다."
type: docs
weight: 360
url: /ko/net/aspose.drawing.drawing2d/pathgradientbrush/
---
## PathGradientBrush class

GraphicsPath 객체의 내부를 그라디언트로 채우는 Brush 객체를 캡슐화합니다. 이 클래스는 상속될 수 없습니다.

```csharp
public sealed class PathGradientBrush : Brush
```

## Constructors

| Name | 설명 |
| --- | --- |
| [PathGradientBrush](pathgradientbrush/#constructor)(GraphicsPath) | 지정된 경로를 사용하여 `PathGradientBrush` 클래스의 새 인스턴스를 초기화합니다. |
| [PathGradientBrush](pathgradientbrush/#constructor_1)(PointF[]) | 지정된 점을 사용하여 `PathGradientBrush` 클래스의 새 인스턴스를 초기화합니다. |
| [PathGradientBrush](pathgradientbrush/#constructor_3)(Point[]) | 지정된 점을 사용하여 `PathGradientBrush` 클래스의 새 인스턴스를 초기화합니다. |
| [PathGradientBrush](pathgradientbrush/#constructor_2)(PointF[], WrapMode) | 지정된 점과 랩 모드를 사용하여 `PathGradientBrush` 클래스의 새 인스턴스를 초기화합니다. |
| [PathGradientBrush](pathgradientbrush/#constructor_4)(Point[], WrapMode) | 지정된 점과 랩 모드를 사용하여 `PathGradientBrush` 클래스의 새 인스턴스를 초기화합니다. |

## Properties

| Name | 설명 |
| --- | --- |
| [Blend](../../aspose.drawing.drawing2d/pathgradientbrush/blend/) { get; set; } | 그라디언트에 대한 사용자 정의 감쇠를 정의하는 위치와 계수를 지정하는 Blend를 가져오거나 설정합니다. |
| [CenterColor](../../aspose.drawing.drawing2d/pathgradientbrush/centercolor/) { get; set; } | 경로 그라디언트 중심의 색상을 가져오거나 설정합니다. |
| [CenterPoint](../../aspose.drawing.drawing2d/pathgradientbrush/centerpoint/) { get; set; } | 경로 그라디언트의 중심점을 가져오거나 설정합니다. |
| [FocusScales](../../aspose.drawing.drawing2d/pathgradientbrush/focusscales/) { get; set; } | 그라디언트 감소에 대한 초점점을 가져오거나 설정합니다. |
| [InterpolationColors](../../aspose.drawing.drawing2d/pathgradientbrush/interpolationcolors/) { get; set; } | 다중 색상 선형 그라디언트를 정의하는 ColorBlend를 가져오거나 설정합니다. |
| [Rectangle](../../aspose.drawing.drawing2d/pathgradientbrush/rectangle/) { get; } | 이 PathGradientBrush에 대한 경계 사각형을 가져옵니다. |
| [SurroundColors](../../aspose.drawing.drawing2d/pathgradientbrush/surroundcolors/) { get; set; } | 이 PathGradientBrush가 채우는 경로의 점에 해당하는 색상 배열을 가져오거나 설정합니다. |
| [Transform](../../aspose.drawing.drawing2d/pathgradientbrush/transform/) { get; set; } | 이 PathGradientBrush에 대한 로컬 기하 변환을 정의하는 Matrix의 복사본을 가져오거나 설정합니다. |
| [WrapMode](../../aspose.drawing.drawing2d/pathgradientbrush/wrapmode/) { get; set; } | 이 PathGradientBrush에 대한 랩 모드를 나타내는 WrapMode를 가져오거나 설정합니다. |

## 메서드

| Name | 설명 |
| --- | --- |
| override [Clone](../../aspose.drawing.drawing2d/pathgradientbrush/clone/)() | 이 PathGradientBrush의 정확한 복사본을 생성합니다. |
| [Dispose](../../aspose.drawing/brush/dispose/)() | 이 Brush 객체가 사용한 모든 리소스를 해제합니다. |
| [MultiplyTransform](../../aspose.drawing.drawing2d/pathgradientbrush/multiplytransform/#multiplytransform)(Matrix) | 브러시의 변환 행렬에 다른 행렬과 곱한 결과를 적용하여 업데이트합니다. |
| [MultiplyTransform](../../aspose.drawing.drawing2d/pathgradientbrush/multiplytransform/#multiplytransform_1)(Matrix, MatrixOrder) | 브러시의 변환 행렬에 다른 행렬과 곱한 결과를 적용하여 업데이트합니다. |
| [ResetTransform](../../aspose.drawing.drawing2d/pathgradientbrush/resettransform/)() | Transform 속성을 항등 행렬로 재설정합니다. |
| [RotateTransform](../../aspose.drawing.drawing2d/pathgradientbrush/rotatetransform/#rotatetransform)(float) | 지정된 양만큼 로컬 기하 변환을 회전합니다. 이 메서드는 회전을 변환 앞에 추가합니다. |
| [RotateTransform](../../aspose.drawing.drawing2d/pathgradientbrush/rotatetransform/#rotatetransform_1)(float, MatrixOrder) | 지정된 순서대로 지정된 양만큼 로컬 기하 변환을 회전합니다. |
| [ScaleTransform](../../aspose.drawing.drawing2d/pathgradientbrush/scaletransform/#scaletransform)(float, float) | 지정된 양만큼 로컬 기하 변환을 스케일링합니다. 이 메서드는 스케일링 행렬을 변환 앞에 추가합니다. |
| [ScaleTransform](../../aspose.drawing.drawing2d/pathgradientbrush/scaletransform/#scaletransform_1)(float, float, MatrixOrder) | 지정된 순서대로 지정된 양만큼 로컬 기하 변환을 스케일링합니다. |
| [SetBlendTriangularShape](../../aspose.drawing.drawing2d/pathgradientbrush/setblendtriangularshape/#setblendtriangularshape)(float) | 중심 색상과 하나의 주변 색상으로 선형 감소하는 그라디언트를 생성합니다. |
| [SetBlendTriangularShape](../../aspose.drawing.drawing2d/pathgradientbrush/setblendtriangularshape/#setblendtriangularshape_1)(float, float) | 중심 색상과 각 주변 색상으로 선형 감소하는 그라디언트를 생성합니다. |
| [SetSigmaBellShape](../../aspose.drawing.drawing2d/pathgradientbrush/setsigmabellshape/#setsigmabellshape)(float) | 경로의 중심에서 경로 경계까지 색상이 변하는 그라디언트 브러시를 생성합니다. 색상 간 전환은 종 모양 곡선을 기반으로 합니다. |
| [SetSigmaBellShape](../../aspose.drawing.drawing2d/pathgradientbrush/setsigmabellshape/#setsigmabellshape_1)(float, float) | 경로의 중심에서 경로 경계까지 색상이 변하는 그라디언트 브러시를 생성합니다. 색상 간 전환은 종 모양 곡선을 기반으로 합니다. |
| [TranslateTransform](../../aspose.drawing.drawing2d/pathgradientbrush/translatetransform/#translatetransform)(float, float) | 지정된 변환을 로컬 기하 변환에 적용합니다. 이 메서드는 변환 앞에 이동을 앞에 삽입합니다. |
| [TranslateTransform](../../aspose.drawing.drawing2d/pathgradientbrush/translatetransform/#translatetransform_1)(float, float, MatrixOrder) | 지정된 순서대로 지정된 이동을 로컬 기하 변환에 적용합니다. |

### See Also

* class [Brush](../../aspose.drawing/brush/)
* namespace [Aspose.Drawing.Drawing2D](../../aspose.drawing.drawing2d/)
* assembly [Aspose.Drawing.Common](../../)


