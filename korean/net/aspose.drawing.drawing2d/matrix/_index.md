---
title: "클래스 Matrix"
second_title: "Aspose.Drawing for .NET API 참조"
description: "Aspose.Drawing.Drawing2D.Matrix 클래스. 기하학적 변환을 나타내는 3by3 어파인 행렬을 캡슐화합니다. 이 클래스는 상속할 수 없습니다."
type: docs
weight: 330
url: /ko/net/aspose.drawing.drawing2d/matrix/
---
## Matrix class

기하학적 변환을 나타내는 3x3 어파인 행렬을 캡슐화합니다. 이 클래스는 상속될 수 없습니다.

```csharp
public sealed class Matrix : IDisposable
```

## Constructors

| Name | 설명 |
| --- | --- |
| [Matrix](matrix/#constructor)() | Matrix 클래스의 새 인스턴스를 단위 행렬로 초기화합니다. |
| [Matrix](matrix/#constructor_1)(Rectangle, Point[]) | `Matrix` 클래스의 새 인스턴스를 지정된 사각형과 점 배열에 의해 정의된 기하학적 변환으로 초기화합니다. |
| [Matrix](matrix/#constructor_2)(RectangleF, PointF[]) | `Matrix` 클래스의 새 인스턴스를 지정된 사각형과 점 배열에 의해 정의된 기하학적 변환으로 초기화합니다. |
| [Matrix](matrix/#constructor_3)(float, float, float, float, float, float) | 지정된 요소로 Matrix 클래스의 새 인스턴스를 초기화합니다. |

## Properties

| Name | 설명 |
| --- | --- |
| [Elements](../../aspose.drawing.drawing2d/matrix/elements/) { get; } | 이 Matrix의 요소를 나타내는 부동 소수점 값 배열을 가져옵니다. |
| [IsIdentity](../../aspose.drawing.drawing2d/matrix/isidentity/) { get; } | 이 Matrix가 단위 행렬인지 여부를 나타내는 값을 가져옵니다. |
| [IsInvertible](../../aspose.drawing.drawing2d/matrix/isinvertible/) { get; } | 이 Matrix가 역행 가능인지 여부를 나타내는 값을 가져옵니다. |
| [OffsetX](../../aspose.drawing.drawing2d/matrix/offsetx/) { get; } | 이 Matrix의 x 변환 값(dx 값 또는 3번째 행 1번째 열의 요소)을 가져옵니다. |
| [OffsetY](../../aspose.drawing.drawing2d/matrix/offsety/) { get; } | 이 Matrix의 y 변환 값(`dy` 값 또는 3번째 행 2번째 열의 요소)을 가져옵니다. |

## 메서드

| Name | 설명 |
| --- | --- |
| [Clone](../../aspose.drawing.drawing2d/matrix/clone/)() | 이 Matrix의 정확한 복사본을 생성합니다. |
| [Dispose](../../aspose.drawing.drawing2d/matrix/dispose/)() | 이 Matrix가 사용한 모든 리소스를 해제합니다. |
| [Invert](../../aspose.drawing.drawing2d/matrix/invert/)() | 이 Matrix가 역행 가능하면 역전시킵니다. |
| [Multiply](../../aspose.drawing.drawing2d/matrix/multiply/#multiply)(Matrix) | 지정된 *matrix* 매개변수의 행렬로 이 Matrix를 곱하고, 지정된 Matrix를 앞에 추가합니다. |
| [Multiply](../../aspose.drawing.drawing2d/matrix/multiply/#multiply_1)(Matrix, MatrixOrder) | 지정된 *matrix* 매개변수의 행렬로 이 Matrix를 곱하고, *order* 매개변수에 지정된 순서대로 수행합니다. |
| [Reset](../../aspose.drawing.drawing2d/matrix/reset/)() | 이 Matrix를 단위 행렬의 요소를 갖도록 재설정합니다. |
| [Rotate](../../aspose.drawing.drawing2d/matrix/rotate/#rotate)(float) | 원점을 중심으로 지정된 각도만큼 시계 방향 회전을 이 Matrix 앞에 추가합니다. |
| [Rotate](../../aspose.drawing.drawing2d/matrix/rotate/#rotate_1)(float, MatrixOrder) | 각도 매개변수에 지정된 양만큼 원점(좌표 x와 y가 0) 주위에서 시계 방향 회전을 이 Matrix에 적용합니다. |
| [RotateAt](../../aspose.drawing.drawing2d/matrix/rotateat/#rotateat)(float, PointF) | point 매개변수에 지정된 점을 중심으로 시계 방향 회전을 이 Matrix에 적용하고, 회전을 앞에 추가합니다. |
| [RotateAt](../../aspose.drawing.drawing2d/matrix/rotateat/#rotateat_1)(float, PointF, MatrixOrder) | 지정된 점을 중심으로 시계 방향 회전을 지정된 순서대로 이 Matrix에 적용합니다. |
| [Scale](../../aspose.drawing.drawing2d/matrix/scale/#scale)(float, float) | 지정된 스케일 벡터를 앞에 추가하여 이 Matrix에 적용합니다. |
| [Scale](../../aspose.drawing.drawing2d/matrix/scale/#scale_1)(float, float, MatrixOrder) | 지정된 스케일 벡터(scaleX 및 scaleY)를 지정된 순서를 사용하여 이 Matrix에 적용합니다. |
| [Shear](../../aspose.drawing.drawing2d/matrix/shear/#shear)(float, float) | 지정된 전단 벡터를 앞에 추가하여 전단 변환을 이 Matrix에 적용합니다. |
| [Shear](../../aspose.drawing.drawing2d/matrix/shear/#shear_1)(float, float, MatrixOrder) | 지정된 전단 벡터를 지정된 순서대로 이 Matrix에 적용합니다. |
| [TransformPoints](../../aspose.drawing.drawing2d/matrix/transformpoints/#transformpoints)(PointF[]) | 이 매트릭스가 나타내는 기하학적 변환을 지정된 점 배열에 적용합니다. |
| [TransformPoints](../../aspose.drawing.drawing2d/matrix/transformpoints/#transformpoints_1)(Point[]) | 이 매트릭스가 나타내는 기하학적 변환을 지정된 점 배열에 적용합니다. |
| [TransformVectors](../../aspose.drawing.drawing2d/matrix/transformvectors/)(PointF[]) | 배열의 각 벡터에 매트릭스를 곱합니다. 이 매트릭스의 변환 요소(세 번째 행)는 무시됩니다. |
| [Translate](../../aspose.drawing.drawing2d/matrix/translate/#translate)(float, float) | 지정된 변환 벡터(offsetX 및 offsetY)를 앞에 추가하여 이 매트릭스에 적용합니다. |
| [Translate](../../aspose.drawing.drawing2d/matrix/translate/#translate_1)(float, float, MatrixOrder) | 지정된 순서대로 지정된 변환 벡터를 이 매트릭스에 적용합니다. |

### See Also

* namespace [Aspose.Drawing.Drawing2D](../../aspose.drawing.drawing2d/)
* assembly [Aspose.Drawing.Common](../../)


