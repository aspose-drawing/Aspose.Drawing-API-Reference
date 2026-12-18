---
title: "클래스 GraphicsPath"
second_title: "Aspose.Drawing for .NET API 참조"
description: "System.Drawing.Drawing2D.GraphicsPath 클래스. 연결된 선과 곡선의 시리즈를 나타냅니다."
type: docs
weight: 260
url: /ko/net/system.drawing.drawing2d/graphicspath/
---
## GraphicsPath class

연결된 선과 곡선의 시리즈를 나타냅니다.

```csharp
public class GraphicsPath : IDisposable
```

## Constructors

| Name | 설명 |
| --- | --- |
| [GraphicsPath](graphicspath/#constructor)() | GraphicsPath 클래스의 새 인스턴스를 FillMode 값 Alternate로 초기화합니다. |
| [GraphicsPath](graphicspath/#constructor_1)(FillMode) | `GraphicsPath` 클래스의 새 인스턴스를 지정된 FillMode 열거형으로 초기화합니다. |
| [GraphicsPath](graphicspath/#constructor_2)(PointF[], byte[]) | `GraphicsPath` 클래스의 새 인스턴스를 지정된 [`PathPointType`](../pathpointtype/) 및 PointF 배열로 초기화합니다. |
| [GraphicsPath](graphicspath/#constructor_4)(Point[], byte[]) | `GraphicsPath` 클래스의 새 인스턴스를 지정된 [`PathPointType`](../pathpointtype/) 및 Point 배열로 초기화합니다. |
| [GraphicsPath](graphicspath/#constructor_3)(PointF[], byte[], FillMode) | `GraphicsPath` 클래스의 새 인스턴스를 지정된 PathPointType 및 PointF 배열과 지정된 FillMode 열거형 요소로 초기화합니다.. |
| [GraphicsPath](graphicspath/#constructor_5)(Point[], byte[], FillMode) | `GraphicsPath` 클래스의 새 인스턴스를 지정된 PathPointType 및 Point 배열과 지정된 FillMode 열거형 요소로 초기화합니다.. |

## Properties

| Name | 설명 |
| --- | --- |
| [FillMode](../../system.drawing.drawing2d/graphicspath/fillmode/) { get; set; } | 이 GraphicsPath의 도형 내부가 채워지는 방식을 결정하는 FillMode 열거형을 가져오거나 설정합니다. |
| [PathData](../../system.drawing.drawing2d/graphicspath/pathdata/) { get; } | 이 GraphicsPath에 대한 점 및 유형 배열을 캡슐화하는 PathData를 가져옵니다. |
| [PathPoints](../../system.drawing.drawing2d/graphicspath/pathpoints/) { get; } | 경로의 점들을 가져옵니다. |
| [PathTypes](../../system.drawing.drawing2d/graphicspath/pathtypes/) { get; } | PathPoints 배열에서 해당 점들의 유형을 가져옵니다. |
| [PointCount](../../system.drawing.drawing2d/graphicspath/pointcount/) { get; } | PathPoints 또는 PathTypes 배열의 요소 개수를 가져옵니다. |

## 메서드

| Name | 설명 |
| --- | --- |
| [AddArc](../../system.drawing.drawing2d/graphicspath/addarc/#addarc_1)(RectangleF, float, float) | 현재 도형에 타원형 호를 추가합니다. |
| [AddArc](../../system.drawing.drawing2d/graphicspath/addarc/#addarc)(float, float, float, float, float, float) | 현재 도형에 타원형 호를 추가합니다. |
| [AddBezier](../../system.drawing.drawing2d/graphicspath/addbezier/#addbezier_1)(PointF, PointF, PointF, PointF) | 현재 도형에 3차 베지어 곡선을 추가합니다. |
| [AddBezier](../../system.drawing.drawing2d/graphicspath/addbezier/#addbezier)(float, float, float, float, float, float, float, float) | 현재 도형에 3차 베지어 곡선을 추가합니다. |
| [AddBeziers](../../system.drawing.drawing2d/graphicspath/addbeziers/#addbeziers)(PointF[]) | 현재 도형에 연결된 3차 베지어 곡선 시퀀스를 추가합니다. |
| [AddBeziers](../../system.drawing.drawing2d/graphicspath/addbeziers/#addbeziers_1)(Point[]) | 현재 도형에 연결된 3차 베지어 곡선 시퀀스를 추가합니다. |
| [AddClosedCurve](../../system.drawing.drawing2d/graphicspath/addclosedcurve/#addclosedcurve)(PointF[]) | 이 경로에 닫힌 곡선을 추가합니다. 곡선이 배열의 각 점을 통과하기 때문에 카디널 스플라인 곡선을 사용합니다. |
| [AddClosedCurve](../../system.drawing.drawing2d/graphicspath/addclosedcurve/#addclosedcurve_1)(PointF[], float) | 이 경로에 닫힌 곡선을 추가합니다. 곡선이 배열의 각 점을 통과하기 때문에 카디널 스플라인 곡선을 사용합니다. |
| [AddCurve](../../system.drawing.drawing2d/graphicspath/addcurve/#addcurve)(PointF[]) | 현재 도형에 스플라인 곡선을 추가합니다. 곡선이 배열의 각 점을 통과하도록 카디널 스플라인 곡선을 사용합니다. |
| [AddCurve](../../system.drawing.drawing2d/graphicspath/addcurve/#addcurve_3)(Point[]) | 현재 도형에 스플라인 곡선을 추가합니다. 곡선이 배열의 각 점을 통과하도록 카디널 스플라인 곡선을 사용합니다. |
| [AddCurve](../../system.drawing.drawing2d/graphicspath/addcurve/#addcurve_2)(PointF[], float) | 현재 도형에 스플라인 곡선을 추가합니다. |
| [AddCurve](../../system.drawing.drawing2d/graphicspath/addcurve/#addcurve_1)(PointF[], int, int, float) | 현재 도형에 스플라인 곡선을 추가합니다. |
| [AddEllipse](../../system.drawing.drawing2d/graphicspath/addellipse/#addellipse_1)(RectangleF) | 현재 경로에 타원을 추가합니다. |
| [AddEllipse](../../system.drawing.drawing2d/graphicspath/addellipse/#addellipse)(float, float, float, float) | 현재 경로에 타원을 추가합니다. |
| [AddLine](../../system.drawing.drawing2d/graphicspath/addline/#addline_1)(PointF, PointF) | 이 GraphicsPath에 선분을 추가합니다. |
| [AddLine](../../system.drawing.drawing2d/graphicspath/addline/#addline)(float, float, float, float) | 이 GraphicsPath에 선분을 추가합니다. |
| [AddLines](../../system.drawing.drawing2d/graphicspath/addlines/#addlines)(PointF[]) | 이 GraphicsPath 끝에 연결된 선분들의 시리즈를 추가합니다. |
| [AddLines](../../system.drawing.drawing2d/graphicspath/addlines/#addlines_1)(Point[]) | 이 GraphicsPath 끝에 연결된 선분들의 시리즈를 추가합니다. |
| [AddPath](../../system.drawing.drawing2d/graphicspath/addpath/)(GraphicsPath, bool) | 지정된 GraphicsPath를 이 경로에 추가합니다. |
| [AddPie](../../system.drawing.drawing2d/graphicspath/addpie/#addpie_1)(Rectangle, float, float) | 이 경로에 파이 모양의 외곽선을 추가합니다. |
| [AddPie](../../system.drawing.drawing2d/graphicspath/addpie/#addpie)(float, float, float, float, float, float) | 이 경로에 파이 모양의 외곽선을 추가합니다. |
| [AddPolygon](../../system.drawing.drawing2d/graphicspath/addpolygon/#addpolygon)(PointF[]) | 이 경로에 다각형을 추가합니다. |
| [AddPolygon](../../system.drawing.drawing2d/graphicspath/addpolygon/#addpolygon_1)(Point[]) | 이 경로에 다각형을 추가합니다. |
| [AddRectangle](../../system.drawing.drawing2d/graphicspath/addrectangle/#addrectangle)(Rectangle) | 이 경로에 사각형을 추가합니다. |
| [AddRectangle](../../system.drawing.drawing2d/graphicspath/addrectangle/#addrectangle_1)(RectangleF) | 이 경로에 사각형을 추가합니다. |
| [AddRectangles](../../system.drawing.drawing2d/graphicspath/addrectangles/#addrectangles)(RectangleF[]) | 이 경로에 사각형들의 시리즈를 추가합니다. |
| [AddRectangles](../../system.drawing.drawing2d/graphicspath/addrectangles/#addrectangles_1)(Rectangle[]) | 이 경로에 사각형들의 시리즈를 추가합니다. |
| [AddString](../../system.drawing.drawing2d/graphicspath/addstring/#addstring)(string, FontFamily, int, float, Point, StringFormat) | 이 경로에 텍스트 문자열을 추가합니다. |
| [AddString](../../system.drawing.drawing2d/graphicspath/addstring/#addstring_1)(string, FontFamily, int, float, PointF, StringFormat) | 이 경로에 텍스트 문자열을 추가합니다. |
| [AddString](../../system.drawing.drawing2d/graphicspath/addstring/#addstring_2)(string, FontFamily, int, float, Rectangle, StringFormat) | 이 경로에 텍스트 문자열을 추가합니다. |
| [AddString](../../system.drawing.drawing2d/graphicspath/addstring/#addstring_3)(string, FontFamily, int, float, RectangleF, StringFormat) | 이 경로에 텍스트 문자열을 추가합니다. |
| [Clone](../../system.drawing.drawing2d/graphicspath/clone/)() | 현재 경로 객체의 복사본을 만듭니다. |
| [CloseAllFigures](../../system.drawing.drawing2d/graphicspath/closeallfigures/)() | 이 경로의 모든 열린 도형을 닫고 새 도형을 시작합니다. 각 열린 도형을 끝점에서 시작점으로 선을 연결하여 닫습니다. |
| [CloseFigure](../../system.drawing.drawing2d/graphicspath/closefigure/)() | 현재 도형을 닫고 새 도형을 시작합니다. 현재 도형에 연결된 선과 곡선의 시퀀스가 포함되어 있으면, 메서드는 끝점에서 시작점으로 선을 연결하여 루프를 닫습니다. |
| [Dispose](../../system.drawing.drawing2d/graphicspath/dispose/)() | 이 GraphicsPath가 사용한 모든 리소스를 해제합니다. |
| [Flatten](../../system.drawing.drawing2d/graphicspath/flatten/#flatten)() | 이 경로의 각 곡선을 연결된 선분들의 시퀀스로 변환합니다. |
| [Flatten](../../system.drawing.drawing2d/graphicspath/flatten/#flatten_1)(Matrix) | 지정된 변환을 적용한 다음 이 GraphicsPath의 각 곡선을 연결된 선분 시퀀스로 변환합니다. |
| [Flatten](../../system.drawing.drawing2d/graphicspath/flatten/#flatten_2)(Matrix, float) | 이 GraphicsPath의 각 곡선을 연결된 선분들의 시퀀스로 변환합니다. |
| [GetBounds](../../system.drawing.drawing2d/graphicspath/getbounds/#getbounds)() | 이 GraphicsPath를 둘러싼 사각형을 반환합니다. |
| [GetBounds](../../system.drawing.drawing2d/graphicspath/getbounds/#getbounds_1)(Matrix) | 지정된 매트릭스로 이 경로가 변환될 때 이 GraphicsPath를 둘러싼 사각형을 반환합니다. |
| [GetBounds](../../system.drawing.drawing2d/graphicspath/getbounds/#getbounds_2)(Matrix, Pen) | 지정된 매트릭스로 현재 경로가 변환되고 지정된 펜으로 그려질 때 이 GraphicsPath를 둘러싼 사각형을 반환합니다. |
| [GetLastPoint](../../system.drawing.drawing2d/graphicspath/getlastpoint/)() | `GraphicsPath`의 PathPoints 배열에서 마지막 점을 가져옵니다. |
| [IsOutlineVisible](../../system.drawing.drawing2d/graphicspath/isoutlinevisible/)(PointF, Pen) | 지정된 펜으로 그릴 때 이 GraphicsPath의 외곽선(아래)에 지정된 점이 포함되는지 여부를 나타냅니다. |
| [IsVisible](../../system.drawing.drawing2d/graphicspath/isvisible/#isvisible_4)(Point) | 지정된 점이 이 GraphicsPath 내부에 포함되는지 여부를 나타냅니다. |
| [IsVisible](../../system.drawing.drawing2d/graphicspath/isvisible/#isvisible_6)(PointF) | 지정된 점이 이 GraphicsPath 내부에 포함되는지 여부를 나타냅니다. |
| [IsVisible](../../system.drawing.drawing2d/graphicspath/isvisible/#isvisible_2)(float, float) | 지정된 점이 이 GraphicsPath 내부에 포함되는지 여부를 나타냅니다. |
| [IsVisible](../../system.drawing.drawing2d/graphicspath/isvisible/#isvisible)(int, int) | 지정된 점이 이 GraphicsPath 내부에 포함되는지 여부를 나타냅니다. |
| [IsVisible](../../system.drawing.drawing2d/graphicspath/isvisible/#isvisible_5)(Point, Graphics) | 지정된 그래픽을 사용하여 지정된 점이 이 GraphicsPath 내부에 포함되는지 여부를 나타냅니다. |
| [IsVisible](../../system.drawing.drawing2d/graphicspath/isvisible/#isvisible_7)(PointF, Graphics) | 지정된 그래픽을 사용하여 지정된 점이 이 GraphicsPath 내부에 포함되는지 여부를 나타냅니다. |
| [IsVisible](../../system.drawing.drawing2d/graphicspath/isvisible/#isvisible_3)(float, float, Graphics) | 지정된 그래픽을 사용하여 지정된 점이 이 GraphicsPath 내부에 포함되는지 여부를 나타냅니다. |
| [IsVisible](../../system.drawing.drawing2d/graphicspath/isvisible/#isvisible_1)(int, int, Graphics) | 지정된 그래픽을 사용하여 지정된 점이 이 GraphicsPath 내부에 포함되는지 여부를 나타냅니다. |
| [Reset](../../system.drawing.drawing2d/graphicspath/reset/)() | `[`PathPoints`](./pathpoints/)`와 `[`PathTypes`](./pathtypes/)` 배열을 비우고 `[`FillMode`](../fillmode/)`을 Alternate로 설정합니다. |
| [Reverse](../../system.drawing.drawing2d/graphicspath/reverse/)() | 이 `GraphicsPath`의 `[`PathPoints`](./pathpoints/)` 배열에 있는 점들의 순서를 반전시킵니다. |
| [SetMarkers](../../system.drawing.drawing2d/graphicspath/setmarkers/)() | 이 `GraphicsPath`에 마커를 설정합니다. |
| [StartFigure](../../system.drawing.drawing2d/graphicspath/startfigure/)() | 현재 도형을 닫지 않고 새 도형을 시작합니다. 이후 경로에 추가되는 모든 점은 이 새 도형에 추가됩니다. |
| [Transform](../../system.drawing.drawing2d/graphicspath/transform/)(Matrix) | 이 GraphicsPath에 변환 행렬을 적용합니다. |
| [Warp](../../system.drawing.drawing2d/graphicspath/warp/#warp)(PointF[], RectangleF) | 사각형과 평행사변형으로 정의된 워프 변환을 이 `GraphicsPath`에 적용합니다. |
| [Warp](../../system.drawing.drawing2d/graphicspath/warp/#warp_1)(PointF[], RectangleF, Matrix) | 사각형과 평행사변형으로 정의된 워프 변환을 이 `GraphicsPath`에 적용합니다. |
| [Warp](../../system.drawing.drawing2d/graphicspath/warp/#warp_2)(PointF[], RectangleF, Matrix, WarpMode) | 사각형과 평행사변형으로 정의된 워프 변환을 이 `GraphicsPath`에 적용합니다. |
| [Warp](../../system.drawing.drawing2d/graphicspath/warp/#warp_3)(PointF[], RectangleF, Matrix, WarpMode, float) | 사각형과 평행사변형으로 정의된 워프 변환을 이 `GraphicsPath`에 적용합니다. |
| [Widen](../../system.drawing.drawing2d/graphicspath/widen/#widen)(Pen) | 경로에 추가 외곽선을 추가합니다. |
| [Widen](../../system.drawing.drawing2d/graphicspath/widen/#widen_1)(Pen, Matrix) | GraphicsPath에 추가 외곽선을 추가합니다. |
| [Widen](../../system.drawing.drawing2d/graphicspath/widen/#widen_2)(Pen, Matrix, float) | 이 GraphicsPath를 지정된 펜으로 그릴 때 채워지는 영역을 둘러싸는 곡선으로 교체합니다. |

### See Also

* namespace [System.Drawing.Drawing2D](../../system.drawing.drawing2d/)
* assembly [Aspose.Drawing](../../)


