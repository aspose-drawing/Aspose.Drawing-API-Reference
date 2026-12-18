---
title: "Pen 클래스"
second_title: "Aspose.Drawing for .NET API 참조"
description: "Aspose.Drawing.Pen 클래스. 선과 곡선을 그리는 데 사용되는 객체를 정의합니다"
type: docs
weight: 880
url: /ko/net/aspose.drawing/pen/
---
## Pen class

선과 곡선을 그리는 데 사용되는 객체를 정의합니다.

```csharp
public class Pen : IDisposable
```

## Constructors

| Name | 설명 |
| --- | --- |
| [Pen](pen/#constructor)(Brush) | 지정된 Brush를 사용하여 `Pen` 클래스의 새 인스턴스를 초기화합니다. |
| [Pen](pen/#constructor_2)(Color) | 지정된 Color를 사용하여 `Pen` 클래스의 새 인스턴스를 초기화합니다. |
| [Pen](pen/#constructor_1)(Brush, float) | 지정된 Brush와 Width를 사용하여 Pen 클래스의 새 인스턴스를 초기화합니다. |
| [Pen](pen/#constructor_3)(Color, float) | 지정된 Color와 Width 속성을 사용하여 Pen 클래스의 새 인스턴스를 초기화합니다. |

## Properties

| Name | 설명 |
| --- | --- |
| [Alignment](../../aspose.drawing/pen/alignment/) { get; set; } | 이 Pen의 정렬을 가져오거나 설정합니다. |
| [Brush](../../aspose.drawing/pen/brush/) { get; set; } | 이 펜의 속성을 결정하는 브러시를 가져오거나 설정합니다. |
| [Color](../../aspose.drawing/pen/color/) { get; set; } | 이 펜의 색상을 가져오거나 설정합니다. |
| [CompoundArray](../../aspose.drawing/pen/compoundarray/) { get; set; } | 복합 펜을 지정하는 값 배열을 가져오거나 설정합니다. 복합 펜은 평행선과 공백으로 구성된 복합 라인을 그립니다. |
| [CustomEndCap](../../aspose.drawing/pen/customendcap/) { get; set; } | 이 펜으로 그린 선의 끝에 사용할 사용자 지정 캡을 가져오거나 설정합니다. |
| [CustomStartCap](../../aspose.drawing/pen/customstartcap/) { get; set; } | 이 펜으로 그린 선의 시작에 사용할 사용자 지정 캡을 가져오거나 설정합니다. |
| [DashCap](../../aspose.drawing/pen/dashcap/) { get; set; } | 이 펜으로 그린 점선의 대시 끝에 사용되는 캡 스타일을 가져오거나 설정합니다. |
| [DashOffset](../../aspose.drawing/pen/dashoffset/) { get; set; } | 선의 시작점부터 대시 패턴 시작까지의 거리를 가져오거나 설정합니다. |
| [DashPattern](../../aspose.drawing/pen/dashpattern/) { get; set; } | 사용자 지정 대시 및 공백 배열을 가져오거나 설정합니다. |
| [DashStyle](../../aspose.drawing/pen/dashstyle/) { get; set; } | 이 펜으로 그린 점선에 사용되는 스타일을 가져오거나 설정합니다. |
| [EndCap](../../aspose.drawing/pen/endcap/) { get; set; } | 이 펜으로 그린 선의 끝에 사용되는 캡 스타일을 가져오거나 설정합니다. |
| [LineJoin](../../aspose.drawing/pen/linejoin/) { get; set; } | 이 펜으로 그린 연속된 두 선의 끝에 대한 연결 스타일을 가져오거나 설정합니다. |
| [MiterLimit](../../aspose.drawing/pen/miterlimit/) { get; set; } | 각진 모서리에서 연결부의 두께 제한을 가져오거나 설정합니다. |
| [PenType](../../aspose.drawing/pen/pentype/) { get; } | 이 펜으로 그린 선의 스타일을 가져옵니다. |
| [StartCap](../../aspose.drawing/pen/startcap/) { get; set; } | 이 펜으로 그린 선의 시작에 사용되는 캡 스타일을 가져오거나 설정합니다. |
| [Transform](../../aspose.drawing/pen/transform/) { get; set; } | 이 펜에 대한 기하학적 변환 복사본을 가져오거나 설정합니다. |
| [Width](../../aspose.drawing/pen/width/) { get; set; } | 그리기에 사용되는 Graphics 객체의 단위로 이 펜의 너비를 가져오거나 설정합니다. |

## 메서드

| Name | 설명 |
| --- | --- |
| [Clone](../../aspose.drawing/pen/clone/)() | 이 펜의 정확한 복사본을 생성합니다. |
| [Dispose](../../aspose.drawing/pen/dispose/)() | 이 펜이 사용한 모든 리소스를 해제합니다. |
| [MultiplyTransform](../../aspose.drawing/pen/multiplytransform/#multiplytransform)(Matrix) | 지정된 매트릭스로 이 펜의 변환 매트릭스를 곱합니다. |
| [MultiplyTransform](../../aspose.drawing/pen/multiplytransform/#multiplytransform_1)(Matrix, MatrixOrder) | 지정된 순서대로 지정된 매트릭스로 이 펜의 변환 매트릭스를 곱합니다. |
| [ResetTransform](../../aspose.drawing/pen/resettransform/)() | 이 펜의 기하학적 변환 매트릭스를 단위 행렬로 재설정합니다. |
| [RotateTransform](../../aspose.drawing/pen/rotatetransform/#rotatetransform)(float) | 지정된 각도만큼 로컬 기하학적 변환을 회전합니다. 이 메서드는 회전을 변환 앞에 추가합니다. |
| [RotateTransform](../../aspose.drawing/pen/rotatetransform/#rotatetransform_1)(float, MatrixOrder) | 지정된 순서대로 지정된 각도만큼 로컬 기하학적 변환을 회전합니다. |
| [ScaleTransform](../../aspose.drawing/pen/scaletransform/#scaletransform)(float, float) | 지정된 배율만큼 로컬 기하학적 변환을 스케일링합니다. 이 메서드는 스케일링 매트릭스를 변환 앞에 추가합니다. |
| [ScaleTransform](../../aspose.drawing/pen/scaletransform/#scaletransform_1)(float, float, MatrixOrder) | 지정된 순서대로 지정된 배율만큼 로컬 기하학적 변환을 스케일링합니다. |
| [SetLineCap](../../aspose.drawing/pen/setlinecap/)(LineCap, LineCap, DashCap) | 이 `Pen`이 그린 선을 끝내는 캡 스타일을 결정하는 값을 설정합니다. |
| [TranslateTransform](../../aspose.drawing/pen/translatetransform/#translatetransform)(float, float) | 지정된 차원만큼 로컬 기하 변환을 평행 이동합니다. 이 메서드는 변환 앞에 평행 이동을 추가합니다. |
| [TranslateTransform](../../aspose.drawing/pen/translatetransform/#translatetransform_1)(float, float, MatrixOrder) | 지정된 순서대로 지정된 차원만큼 로컬 기하 변환을 평행 이동합니다. |

### See Also

* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


