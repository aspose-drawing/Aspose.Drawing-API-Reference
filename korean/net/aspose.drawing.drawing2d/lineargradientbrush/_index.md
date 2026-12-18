---
title: "클래스 LinearGradientBrush"
second_title: "Aspose.Drawing for .NET API 참조"
description: "Aspose.Drawing.Drawing2D.LinearGradientBrush 클래스. 선형 그라디언트를 가진 브러시를 캡슐화합니다. 이 클래스는 상속할 수 없습니다"
type: docs
weight: 310
url: /ko/net/aspose.drawing.drawing2d/lineargradientbrush/
---
## LinearGradientBrush class

선형 그라디언트를 가진 Brush를 캡슐화합니다. 이 클래스는 상속될 수 없습니다.

```csharp
public sealed class LinearGradientBrush : Brush
```

## Constructors

| Name | 설명 |
| --- | --- |
| [LinearGradientBrush](lineargradientbrush/#constructor)(Point, Point, Color, Color) | `LinearGradientBrush` 클래스의 새 인스턴스를 지정된 점과 색상으로 초기화합니다. |
| [LinearGradientBrush](lineargradientbrush/#constructor_1)(PointF, PointF, Color, Color) | `LinearGradientBrush` 클래스의 새 인스턴스를 지정된 점과 색상으로 초기화합니다. |
| [LinearGradientBrush](lineargradientbrush/#constructor_3)(Rectangle, Color, Color, float) | `LinearGradientBrush` 클래스의 새 인스턴스를 사각형, 시작 및 종료 색상, 그리고 방향 각도를 기반으로 초기화합니다. |
| [LinearGradientBrush](lineargradientbrush/#constructor_2)(Rectangle, Color, Color, LinearGradientMode) | `LinearGradientBrush` 클래스의 새 인스턴스를 사각형, 시작 및 종료 색상, 그리고 방향을 기반으로 초기화합니다. |
| [LinearGradientBrush](lineargradientbrush/#constructor_6)(RectangleF, Color, Color, float) | `LinearGradientBrush` 클래스의 새 인스턴스를 사각형, 시작 및 종료 색상, 그리고 방향 각도를 기반으로 초기화합니다. |
| [LinearGradientBrush](lineargradientbrush/#constructor_5)(RectangleF, Color, Color, LinearGradientMode) | `LinearGradientBrush` 클래스의 새 인스턴스를 사각형, 시작 및 종료 색상, 그리고 방향 모드를 기반으로 초기화합니다. |
| [LinearGradientBrush](lineargradientbrush/#constructor_4)(Rectangle, Color, Color, float, bool) | `LinearGradientBrush` 클래스의 새 인스턴스를 사각형, 시작 및 종료 색상, 그리고 방향 각도를 기반으로 초기화합니다. |
| [LinearGradientBrush](lineargradientbrush/#constructor_7)(RectangleF, Color, Color, float, bool) | `LinearGradientBrush` 클래스의 새 인스턴스를 사각형, 시작 및 종료 색상, 그리고 방향 각도를 기반으로 초기화합니다. |

## Properties

| Name | 설명 |
| --- | --- |
| [Blend](../../aspose.drawing.drawing2d/lineargradientbrush/blend/) { get; set; } | 그라디언트에 대한 사용자 정의 감쇠를 정의하는 위치와 계수를 지정하는 Blend를 가져오거나 설정합니다. |
| [GammaCorrection](../../aspose.drawing.drawing2d/lineargradientbrush/gammacorrection/) { get; set; } | 이 LinearGradientBrush에 대해 감마 보정이 활성화되어 있는지 여부를 나타내는 값을 가져오거나 설정합니다. |
| [InterpolationColors](../../aspose.drawing.drawing2d/lineargradientbrush/interpolationcolors/) { get; set; } | 다중 색상 선형 그라디언트를 정의하는 ColorBlend를 가져오거나 설정합니다. |
| [LinearColors](../../aspose.drawing.drawing2d/lineargradientbrush/linearcolors/) { get; set; } | 그라디언트의 시작 색상과 종료 색상을 가져오거나 설정합니다. |
| [Rectangle](../../aspose.drawing.drawing2d/lineargradientbrush/rectangle/) { get; } | 그라디언트의 시작점과 종료점을 정의하는 사각형 영역을 가져옵니다. |
| [Transform](../../aspose.drawing.drawing2d/lineargradientbrush/transform/) { get; set; } | 이 LinearGradientBrush에 대한 로컬 기하 변환을 정의하는 복사 Matrix를 가져오거나 설정합니다. |
| [WrapMode](../../aspose.drawing.drawing2d/lineargradientbrush/wrapmode/) { get; set; } | 이 LinearGradientBrush의 랩 모드를 나타내는 WrapMode 열거형을 가져오거나 설정합니다. |

## 메서드

| Name | 설명 |
| --- | --- |
| override [Clone](../../aspose.drawing.drawing2d/lineargradientbrush/clone/)() | 이 LinearGradientBrush의 정확한 복사본을 생성합니다. |
| [Dispose](../../aspose.drawing/brush/dispose/)() | 이 Brush 객체가 사용한 모든 리소스를 해제합니다. |
| [MultiplyTransform](../../aspose.drawing.drawing2d/lineargradientbrush/multiplytransform/#multiplytransform)(Matrix) | 지정된 Matrix를 앞에 추가하여 이 LinearGradientBrush의 로컬 기하 변환을 나타내는 Matrix에 지정된 Matrix를 곱합니다. |
| [MultiplyTransform](../../aspose.drawing.drawing2d/lineargradientbrush/multiplytransform/#multiplytransform_1)(Matrix, MatrixOrder) | 지정된 순서대로 지정된 Matrix를 사용하여 이 LinearGradientBrush의 로컬 기하 변환을 나타내는 Matrix에 곱합니다. |
| [ResetTransform](../../aspose.drawing.drawing2d/lineargradientbrush/resettransform/)() | Transform 속성을 항등 행렬로 재설정합니다. |
| [RotateTransform](../../aspose.drawing.drawing2d/lineargradientbrush/rotatetransform/#rotatetransform)(float) | 지정된 양만큼 로컬 기하 변환을 회전합니다. 이 메서드는 회전을 변환 앞에 추가합니다. |
| [RotateTransform](../../aspose.drawing.drawing2d/lineargradientbrush/rotatetransform/#rotatetransform_1)(float, MatrixOrder) | 지정된 순서대로 지정된 양만큼 로컬 기하 변환을 회전합니다. |
| [ScaleTransform](../../aspose.drawing.drawing2d/lineargradientbrush/scaletransform/#scaletransform)(float, float) | 지정된 양만큼 로컬 기하 변환을 스케일링합니다. 이 메서드는 스케일링 행렬을 변환 앞에 추가합니다. |
| [ScaleTransform](../../aspose.drawing.drawing2d/lineargradientbrush/scaletransform/#scaletransform_1)(float, float, MatrixOrder) | 지정된 순서대로 지정된 양만큼 로컬 기하 변환을 스케일링합니다. |
| [SetBlendTriangularShape](../../aspose.drawing.drawing2d/lineargradientbrush/setblendtriangularshape/#setblendtriangularshape)(float) | 중심 색상과 양쪽 끝에 단일 색상으로 선형 감쇠되는 선형 그라디언트를 생성합니다. |
| [SetBlendTriangularShape](../../aspose.drawing.drawing2d/lineargradientbrush/setblendtriangularshape/#setblendtriangularshape_1)(float, float) | 중심 색상과 양쪽 끝에 단일 색상으로 선형 감쇠되는 선형 그라디언트를 생성합니다. |
| [SetSigmaBellShape](../../aspose.drawing.drawing2d/lineargradientbrush/setsigmabellshape/#setsigmabellshape)(float) | 벨 모양 곡선을 기반으로 하는 그라디언트 감쇠를 생성합니다. |
| [SetSigmaBellShape](../../aspose.drawing.drawing2d/lineargradientbrush/setsigmabellshape/#setsigmabellshape_1)(float, float) | 벨 모양 곡선을 기반으로 하는 그라디언트 감쇠를 생성합니다. |
| [TranslateTransform](../../aspose.drawing.drawing2d/lineargradientbrush/translatetransform/#translatetransform)(float, float) | 지정된 치수만큼 로컬 기하 변환을 평행 이동합니다. 이 메서드는 평행 이동을 변환 앞에 추가합니다. |
| [TranslateTransform](../../aspose.drawing.drawing2d/lineargradientbrush/translatetransform/#translatetransform_1)(float, float, MatrixOrder) | 지정된 순서대로 지정된 치수만큼 로컬 기하 변환을 평행 이동합니다. |

### See Also

* class [Brush](../../aspose.drawing/brush/)
* namespace [Aspose.Drawing.Drawing2D](../../aspose.drawing.drawing2d/)
* assembly [Aspose.Drawing.Common](../../)


