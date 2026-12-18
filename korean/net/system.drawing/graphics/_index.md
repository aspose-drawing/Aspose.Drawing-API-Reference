---
title: "클래스 Graphics"
second_title: "Aspose.Drawing for .NET API 참조"
description: "System.Drawing.Graphics 클래스. 드로잉 표면을 캡슐화합니다."
type: docs
weight: 520
url: /ko/net/system.drawing/graphics/
---
## Graphics class

그리기 표면을 캡슐화합니다.

```csharp
public class Graphics : IDisposable
```

## Properties

| Name | 설명 |
| --- | --- |
| [Clip](../../system.drawing/graphics/clip/) { get; set; } | 이 Graphics의 드로잉 영역을 제한하는 Region을 가져오거나 설정합니다. |
| [ClipBounds](../../system.drawing/graphics/clipbounds/) { get; } | 이 `Graphics`의 클리핑 영역을 경계하는 [`RectangleF`](../rectanglef/) 구조체를 가져옵니다. |
| [CompositingMode](../../system.drawing/graphics/compositingmode/) { get; set; } | 합성된 이미지가 이 Graphics에 그려지는 방식을 지정하는 값을 가져오거나 설정합니다. |
| [CompositingQuality](../../system.drawing/graphics/compositingquality/) { get; set; } | 이 Graphics에 그려지는 합성 이미지의 렌더링 품질을 가져오거나 설정합니다. |
| [DpiX](../../system.drawing/graphics/dpix/) { get; } | 이 Graphics의 수평 해상도를 가져옵니다. |
| [DpiY](../../system.drawing/graphics/dpiy/) { get; } | 이 Graphics의 수직 해상도를 가져옵니다. |
| [InterpolationMode](../../system.drawing/graphics/interpolationmode/) { get; set; } | 이 Graphics와 연결된 보간 모드를 가져오거나 설정합니다. |
| [IsClipEmpty](../../system.drawing/graphics/isclipempty/) { get; } | 이 Graphics의 클리핑 영역이 비어 있는지 여부를 나타내는 값을 가져옵니다. |
| [IsVisibleClipEmpty](../../system.drawing/graphics/isvisibleclipempty/) { get; } | 이 Graphics의 표시 가능한 클리핑 영역이 비어 있는지 여부를 나타내는 값을 가져옵니다. |
| [PageScale](../../system.drawing/graphics/pagescale/) { get; set; } | 이 Graphics에 대한 월드 단위와 페이지 단위 사이의 스케일링을 가져오거나 설정합니다. |
| [PageUnit](../../system.drawing/graphics/pageunit/) { get; set; } | 이 Graphics에서 페이지 좌표에 사용되는 측정 단위를 가져오거나 설정합니다. |
| [PixelOffsetMode](../../system.drawing/graphics/pixeloffsetmode/) { get; set; } | 이 Graphics를 렌더링하는 동안 픽셀 오프셋이 어떻게 적용되는지를 지정하는 값을 가져오거나 설정합니다. |
| [RenderingOrigin](../../system.drawing/graphics/renderingorigin/) { get; set; } | 이 Graphics의 디더링 및 해치 브러시용 렌더링 원점을 가져오거나 설정합니다. |
| [SmoothingMode](../../system.drawing/graphics/smoothingmode/) { get; set; } | 이 Graphics의 렌더링 품질을 가져오거나 설정합니다. |
| [TextContrast](../../system.drawing/graphics/textcontrast/) { get; set; } | 텍스트 렌더링을 위한 감마 보정 값을 가져오거나 설정합니다. |
| [TextRenderingHint](../../system.drawing/graphics/textrenderinghint/) { get; set; } | 이 Graphics와 연결된 텍스트의 렌더링 모드를 가져오거나 설정합니다. |
| [Transform](../../system.drawing/graphics/transform/) { get; set; } | 이 Graphics의 기하학적 세계 변환 복사본을 가져오거나 설정합니다. |
| [VisibleClipBounds](../../system.drawing/graphics/visibleclipbounds/) { get; } | 이 Graphics의 보이는 클리핑 영역의 경계 사각형을 가져옵니다. |

## 메서드

| Name | 설명 |
| --- | --- |
| static [FromHwnd](../../system.drawing/graphics/fromhwnd/)(IntPtr) | 지정된 창 핸들에서 새 Graphics를 생성합니다. |
| static [FromImage](../../system.drawing/graphics/fromimage/)(Image) | 지정된 Image에서 새 Graphics를 생성합니다. |
| [AddMetafileComment](../../system.drawing/graphics/addmetafilecomment/)(byte[]) | 현재 Metafile에 주석을 추가합니다. |
| [BeginContainer](../../system.drawing/graphics/begincontainer/#begincontainer)() | 이 Graphics의 현재 상태를 포함한 그래픽 컨테이너를 저장하고 새 그래픽 컨테이너를 열어 사용합니다. |
| [BeginContainer](../../system.drawing/graphics/begincontainer/#begincontainer_1)(Rectangle, Rectangle, GraphicsUnit) | 이 Graphics의 현재 상태를 포함한 그래픽 컨테이너를 저장하고 지정된 스케일 변환이 적용된 새 그래픽 컨테이너를 열어 사용합니다. |
| [BeginContainer](../../system.drawing/graphics/begincontainer/#begincontainer_2)(RectangleF, RectangleF, GraphicsUnit) | 이 Graphics의 현재 상태를 포함한 그래픽 컨테이너를 저장하고 지정된 스케일 변환이 적용된 새 그래픽 컨테이너를 열어 사용합니다. |
| [Clear](../../system.drawing/graphics/clear/)(Color) | 전체 그리기 표면을 지우고 지정된 배경색으로 채웁니다. |
| [CopyFromScreen](../../system.drawing/graphics/copyfromscreen/#copyfromscreen_1)(Point, Point, Size) | 화면에서 Graphics의 그리기 표면으로 픽셀 사각형에 해당하는 색상 데이터를 비트 블록 전송합니다. |
| [CopyFromScreen](../../system.drawing/graphics/copyfromscreen/#copyfromscreen_2)(Point, Point, Size, CopyPixelOperation) | 화면에서 Graphics의 그리기 표면으로 픽셀 사각형에 해당하는 색상 데이터를 비트 블록 전송합니다. |
| [CopyFromScreen](../../system.drawing/graphics/copyfromscreen/#copyfromscreen)(int, int, int, int, Size, CopyPixelOperation) | 화면에서 Graphics의 그리기 표면으로 픽셀 사각형에 해당하는 색상 데이터를 비트 블록 전송합니다. |
| [Dispose](../../system.drawing/graphics/dispose/)() | 이 Graphics가 사용한 모든 리소스를 해제합니다. |
| [DrawArc](../../system.drawing/graphics/drawarc/#drawarc_1)(Pen, RectangleF, float, float) | RectangleF 구조체로 지정된 타원의 일부를 나타내는 호를 그립니다. |
| [DrawArc](../../system.drawing/graphics/drawarc/#drawarc)(Pen, float, float, float, float, float, float) | 좌표 쌍, 너비 및 높이로 지정된 타원의 일부를 나타내는 호를 그립니다. |
| [DrawBezier](../../system.drawing/graphics/drawbezier/#drawbezier_1)(Pen, PointF, PointF, PointF, PointF) | 네 개의 PointF 구조체로 정의된 베지어 스플라인을 그립니다. |
| [DrawBezier](../../system.drawing/graphics/drawbezier/#drawbezier)(Pen, float, float, float, float, float, float, float, float) | 점을 나타내는 네 개의 순서쌍 좌표로 정의된 베지어 스플라인을 그립니다. |
| [DrawBeziers](../../system.drawing/graphics/drawbeziers/#drawbeziers)(Pen, PointF[]) | Point 구조체 배열에서 베지어 스플라인 시리즈를 그립니다. |
| [DrawBeziers](../../system.drawing/graphics/drawbeziers/#drawbeziers_1)(Pen, Point[]) | PointF 구조체 배열에서 베지어 스플라인 시리즈를 그립니다. |
| [DrawClosedCurve](../../system.drawing/graphics/drawclosedcurve/#drawclosedcurve)(Pen, PointF[]) | PointF 구조체 배열로 정의된 폐쇄형 카디널 스플라인을 그립니다. |
| [DrawClosedCurve](../../system.drawing/graphics/drawclosedcurve/#drawclosedcurve_2)(Pen, Point[]) | Point 구조체 배열로 정의된 폐쇄형 카디널 스플라인을 그립니다. |
| [DrawClosedCurve](../../system.drawing/graphics/drawclosedcurve/#drawclosedcurve_1)(Pen, PointF[], float, FillMode) | 지정된 텐션을 사용하여 PointF 구조체 배열로 정의된 폐쇄형 카디널 스플라인을 그립니다. |
| [DrawClosedCurve](../../system.drawing/graphics/drawclosedcurve/#drawclosedcurve_3)(Pen, Point[], float, FillMode) | 지정된 텐션을 사용하여 Point 구조체 배열로 정의된 폐쇄형 카디널 스플라인을 그립니다. |
| [DrawCurve](../../system.drawing/graphics/drawcurve/#drawcurve)(Pen, PointF[]) | 지정된 PointF 구조 배열을 통해 카디널 스플라인을 그립니다. |
| [DrawCurve](../../system.drawing/graphics/drawcurve/#drawcurve_4)(Pen, Point[]) | 지정된 Point 구조 배열을 통해 카디널 스플라인을 그립니다. |
| [DrawCurve](../../system.drawing/graphics/drawcurve/#drawcurve_3)(Pen, PointF[], float) | 지정된 장력을 사용하여 지정된 PointF 구조 배열을 통해 카디널 스플라인을 그립니다. |
| [DrawCurve](../../system.drawing/graphics/drawcurve/#drawcurve_6)(Pen, Point[], float) | 지정된 장력을 사용하여 지정된 Point 구조 배열을 통해 카디널 스플라인을 그립니다. |
| [DrawCurve](../../system.drawing/graphics/drawcurve/#drawcurve_1)(Pen, PointF[], int, int) | 지정된 장력을 사용하여 지정된 PointF 구조 배열을 통해 카디널 스플라인을 그립니다. 그리기는 배열 시작점에서 오프셋을 두고 시작합니다. |
| [DrawCurve](../../system.drawing/graphics/drawcurve/#drawcurve_2)(Pen, PointF[], int, int, float) | 지정된 장력을 사용하여 지정된 PointF 구조 배열을 통해 카디널 스플라인을 그립니다. 그리기는 배열 시작점에서 오프셋을 두고 시작합니다. |
| [DrawCurve](../../system.drawing/graphics/drawcurve/#drawcurve_5)(Pen, Point[], int, int, float) | 지정된 장력을 사용하여 지정된 Point 구조 배열을 통해 카디널 스플라인을 그립니다. 그리기는 배열 시작점에서 오프셋을 두고 시작합니다. |
| [DrawEllipse](../../system.drawing/graphics/drawellipse/#drawellipse_1)(Pen, RectangleF) | 경계 RectangleF 로 정의된 타원을 그립니다. |
| [DrawEllipse](../../system.drawing/graphics/drawellipse/#drawellipse)(Pen, float, float, float, float) | 좌표 쌍, 높이 및 너비로 지정된 경계 사각형에 의해 정의된 타원을 그립니다. |
| [DrawIcon](../../system.drawing/graphics/drawicon/#drawicon_1)(Icon, Rectangle) | 지정된 Rectangle 구조가 지정한 영역 내에 지정된 Icon이 나타내는 이미지를 그립니다. |
| [DrawIcon](../../system.drawing/graphics/drawicon/#drawicon)(Icon, int, int) | 지정된 좌표에 지정된 Icon이 나타내는 이미지를 그립니다. |
| [DrawIconUnstretched](../../system.drawing/graphics/drawiconunstretched/)(Icon, Rectangle) | 이미지를 스케일링하지 않고 지정된 Icon이 나타내는 이미지를 그립니다. |
| [DrawImage](../../system.drawing/graphics/drawimage/#drawimage_6)(Image, Point) | 지정된 위치에 원래 물리적 크기를 사용하여 지정된 Image를 그립니다. |
| [DrawImage](../../system.drawing/graphics/drawimage/#drawimage_7)(Image, PointF) | 지정된 위치에 원래 물리적 크기를 사용하여 지정된 Image를 그립니다. |
| [DrawImage](../../system.drawing/graphics/drawimage/#drawimage_8)(Image, PointF[]) | 지정된 위치와 지정된 형태 및 크기로 지정된 Image를 그립니다. |
| [DrawImage](../../system.drawing/graphics/drawimage/#drawimage_11)(Image, Point[]) | 지정된 위치와 지정된 형태 및 크기로 지정된 Е:Image를 그립니다. |
| [DrawImage](../../system.drawing/graphics/drawimage/#drawimage_14)(Image, Rectangle) | 지정된 위치와 지정된 크기로 지정된 Image를 그립니다. |
| [DrawImage](../../system.drawing/graphics/drawimage/#drawimage_20)(Image, RectangleF) | 지정된 위치와 지정된 크기로 지정된 Image를 그립니다. |
| [DrawImage](../../system.drawing/graphics/drawimage/#drawimage_3)(Image, float, float) | 지정된 위치에 원래 물리적 크기를 사용하여 지정된 Image를 그립니다. |
| [DrawImage](../../system.drawing/graphics/drawimage/#drawimage)(Image, int, int) | 좌표 쌍이 지정한 위치에 원래 물리적 크기를 사용하여 지정된 이미지를 그립니다. |
| [DrawImage](../../system.drawing/graphics/drawimage/#drawimage_9)(Image, PointF[], RectangleF, GraphicsUnit) | 지정된 위치와 지정된 크기로 지정된 Image의 지정된 부분을 그립니다. |
| [DrawImage](../../system.drawing/graphics/drawimage/#drawimage_12)(Image, Point[], Rectangle, GraphicsUnit) | 지정된 위치와 지정된 크기로 지정된 Image의 지정된 부분을 그립니다. |
| [DrawImage](../../system.drawing/graphics/drawimage/#drawimage_19)(Image, Rectangle, Rectangle, GraphicsUnit) | 지정된 위치와 지정된 크기로 지정된 Image의 지정된 부분을 그립니다. |
| [DrawImage](../../system.drawing/graphics/drawimage/#drawimage_21)(Image, RectangleF, RectangleF, GraphicsUnit) | 지정된 위치와 지정된 크기로 지정된 Image의 지정된 부분을 그립니다. |
| [DrawImage](../../system.drawing/graphics/drawimage/#drawimage_4)(Image, float, float, float, float) | 지정된 위치와 지정된 크기로 원래 물리적 크기를 사용하여 지정된 Image를 그립니다. |
| [DrawImage](../../system.drawing/graphics/drawimage/#drawimage_5)(Image, float, float, RectangleF, GraphicsUnit) | 지정된 위치에 이미지의 일부를 그립니다. |
| [DrawImage](../../system.drawing/graphics/drawimage/#drawimage_1)(Image, int, int, int, int) | 지정된 위치와 지정된 크기로 지정된 Image를 그립니다. |
| [DrawImage](../../system.drawing/graphics/drawimage/#drawimage_2)(Image, int, int, Rectangle, GraphicsUnit) | 지정된 위치에 이미지의 일부를 그립니다. |
| [DrawImage](../../system.drawing/graphics/drawimage/#drawimage_10)(Image, PointF[], RectangleF, GraphicsUnit, ImageAttributes) | 지정된 위치와 지정된 크기로 지정된 Image의 지정된 부분을 그립니다. |
| [DrawImage](../../system.drawing/graphics/drawimage/#drawimage_13)(Image, Point[], Rectangle, GraphicsUnit, ImageAttributes) | 지정된 위치와 지정된 크기로 지정된 Image의 지정된 부분을 그립니다. |
| [DrawImage](../../system.drawing/graphics/drawimage/#drawimage_17)(Image, Rectangle, float, float, float, float, GraphicsUnit) | 지정된 위치와 지정된 크기로 지정된 Image의 지정된 부분을 그립니다. |
| [DrawImage](../../system.drawing/graphics/drawimage/#drawimage_15)(Image, Rectangle, int, int, int, int, GraphicsUnit) | 지정된 위치와 지정된 크기로 지정된 Image의 지정된 부분을 그립니다. |
| [DrawImage](../../system.drawing/graphics/drawimage/#drawimage_18)(Image, Rectangle, float, float, float, float, GraphicsUnit, ImageAttributes) | 지정된 위치와 지정된 크기로 지정된 Image의 지정된 부분을 그립니다. |
| [DrawImage](../../system.drawing/graphics/drawimage/#drawimage_16)(Image, Rectangle, int, int, int, int, GraphicsUnit, ImageAttributes) | 지정된 위치와 지정된 크기로 지정된 Image의 지정된 부분을 그립니다. |
| [DrawImageUnscaled](../../system.drawing/graphics/drawimageunscaled/#drawimageunscaled_2)(Image, Point) | 지정된 위치에 원래 물리적 크기를 사용하여 지정된 이미지를 그립니다. |
| [DrawImageUnscaled](../../system.drawing/graphics/drawimageunscaled/#drawimageunscaled_3)(Image, Rectangle) | 지정된 위치에 원래 물리적 크기를 사용하여 지정된 이미지를 그립니다. |
| [DrawImageUnscaled](../../system.drawing/graphics/drawimageunscaled/#drawimageunscaled)(Image, int, int) | 좌표 쌍이 지정한 위치에 원래 물리적 크기를 사용하여 지정된 이미지를 그립니다. |
| [DrawImageUnscaled](../../system.drawing/graphics/drawimageunscaled/#drawimageunscaled_1)(Image, int, int, int, int) | 좌표 쌍이 지정한 위치에 원래 물리적 크기를 사용하여 지정된 이미지를 그립니다. |
| [DrawImageUnscaledAndClipped](../../system.drawing/graphics/drawimageunscaledandclipped/)(Image, Rectangle) | 스케일링 없이 지정된 이미지를 그리며, 필요에 따라 지정된 사각형에 맞게 클립합니다. |
| [DrawLine](../../system.drawing/graphics/drawline/#drawline_2)(Pen, Point, Point) | 두 Point 구조를 연결하는 선을 그립니다. |
| [DrawLine](../../system.drawing/graphics/drawline/#drawline_3)(Pen, PointF, PointF) | 두 PointF 구조를 연결하는 선을 그립니다. |
| [DrawLine](../../system.drawing/graphics/drawline/#drawline_1)(Pen, float, float, float, float) | 좌표 쌍이 지정한 두 점을 연결하는 선을 그립니다. |
| [DrawLine](../../system.drawing/graphics/drawline/#drawline)(Pen, int, int, int, int) | 좌표 쌍이 지정한 두 점을 연결하는 선을 그립니다. |
| [DrawLines](../../system.drawing/graphics/drawlines/#drawlines)(Pen, PointF[]) | PointF 구조체 배열을 연결하는 일련의 선분을 그립니다. |
| [DrawLines](../../system.drawing/graphics/drawlines/#drawlines_1)(Pen, Point[]) | Point 구조체 배열을 연결하는 일련의 선분을 그립니다. |
| [DrawPath](../../system.drawing/graphics/drawpath/)(Pen, GraphicsPath) | GraphicsPath를 그립니다. |
| [DrawPie](../../system.drawing/graphics/drawpie/#drawpie_1)(Pen, RectangleF, float, float) | RectangleF 구조체와 두 개의 방사선으로 지정된 타원에 의해 정의된 파이 모양을 그립니다. |
| [DrawPie](../../system.drawing/graphics/drawpie/#drawpie)(Pen, float, float, float, float, float, float) | 좌표 쌍, 너비, 높이 및 두 개의 방사선으로 지정된 타원에 의해 정의된 파이 모양을 그립니다. |
| [DrawPolygon](../../system.drawing/graphics/drawpolygon/#drawpolygon)(Pen, PointF[]) | PointF 구조체 배열에 의해 정의된 다각형을 그립니다. |
| [DrawPolygon](../../system.drawing/graphics/drawpolygon/#drawpolygon_1)(Pen, Point[]) | Point 구조체 배열에 의해 정의된 다각형을 그립니다. |
| [DrawRectangle](../../system.drawing/graphics/drawrectangle/#drawrectangle_2)(Pen, Rectangle) | Rectangle 구조체로 지정된 사각형을 그립니다. |
| [DrawRectangle](../../system.drawing/graphics/drawrectangle/#drawrectangle_1)(Pen, float, float, float, float) | 좌표 쌍, 너비 및 높이로 지정된 사각형을 그립니다. |
| [DrawRectangle](../../system.drawing/graphics/drawrectangle/#drawrectangle)(Pen, int, int, int, int) | 좌표 쌍, 너비 및 높이로 지정된 사각형을 그립니다. |
| [DrawRectangles](../../system.drawing/graphics/drawrectangles/#drawrectangles)(Pen, RectangleF[]) | RectangleF 구조체로 지정된 일련의 사각형을 그립니다. |
| [DrawRectangles](../../system.drawing/graphics/drawrectangles/#drawrectangles_1)(Pen, Rectangle[]) | Rectangle 구조체로 지정된 일련의 사각형을 그립니다. |
| [DrawString](../../system.drawing/graphics/drawstring/#drawstring_2)(string, Font, Brush, PointF) | 지정된 Brush와 Font 객체를 사용하여 지정된 위치에 지정된 텍스트 문자열을 그립니다. |
| [DrawString](../../system.drawing/graphics/drawstring/#drawstring_4)(string, Font, Brush, RectangleF) | 지정된 StringFormat의 서식 속성을 사용하여 지정된 Brush와 Font 객체로 지정된 사각형 안에 지정된 텍스트 문자열을 그립니다. |
| [DrawString](../../system.drawing/graphics/drawstring/#drawstring)(string, Font, Brush, float, float) | 지정된 Brush와 Font 객체를 사용하여 지정된 위치에 지정된 텍스트 문자열을 그립니다. |
| [DrawString](../../system.drawing/graphics/drawstring/#drawstring_3)(string, Font, Brush, PointF, StringFormat) | 지정된 StringFormat의 서식 속성을 사용하여 지정된 Brush와 Font 객체로 지정된 위치에 지정된 텍스트 문자열을 그립니다. |
| [DrawString](../../system.drawing/graphics/drawstring/#drawstring_5)(string, Font, Brush, RectangleF, StringFormat) | 지정된 StringFormat의 서식 속성을 사용하여 지정된 Brush와 Font 객체로 지정된 사각형 안에 지정된 텍스트 문자열을 그립니다. |
| [DrawString](../../system.drawing/graphics/drawstring/#drawstring_1)(string, Font, Brush, float, float, StringFormat) | 지정된 StringFormat의 서식 속성을 사용하여 지정된 Brush와 Font 객체로 지정된 위치에 지정된 텍스트 문자열을 그립니다. |
| [EndContainer](../../system.drawing/graphics/endcontainer/)(GraphicsContainer) | 현재 그래픽 컨테이너를 닫고 BeginContainer 메서드 호출로 저장된 상태로 이 Graphics의 상태를 복원합니다. |
| [EnumerateMetafile](../../system.drawing/graphics/enumeratemetafile/#enumeratemetafile)(Metafile, Point, EnumerateMetafileProc) | 지정된 [`Metafile`](../../system.drawing.imaging/metafile/)의 레코드를 하나씩 지정된 지점에 표시하기 위해 콜백 메서드로 보냅니다. |
| [EnumerateMetafile](../../system.drawing/graphics/enumeratemetafile/#enumeratemetafile_6)(Metafile, PointF, EnumerateMetafileProc) | 지정된 [`Metafile`](../../system.drawing.imaging/metafile/)의 레코드를 하나씩 지정된 지점에 표시하기 위해 콜백 메서드로 보냅니다. |
| [EnumerateMetafile](../../system.drawing/graphics/enumeratemetafile/#enumeratemetafile_12)(Metafile, PointF[], EnumerateMetafileProc) | 지정된 [`Metafile`](../../system.drawing.imaging/metafile/)의 레코드를 하나씩 지정된 평행사변형에 표시하기 위해 콜백 메서드로 보냅니다. |
| [EnumerateMetafile](../../system.drawing/graphics/enumeratemetafile/#enumeratemetafile_18)(Metafile, Point[], EnumerateMetafileProc) | 지정된 [`Metafile`](../../system.drawing.imaging/metafile/)의 레코드를 하나씩 지정된 평행사변형에 표시하기 위해 콜백 메서드로 보냅니다. |
| [EnumerateMetafile](../../system.drawing/graphics/enumeratemetafile/#enumeratemetafile_24)(Metafile, Rectangle, EnumerateMetafileProc) | 지정된 [`Metafile`](../../system.drawing.imaging/metafile/)의 레코드를 하나씩 지정된 사각형에 표시하기 위해 콜백 메서드로 보냅니다. |
| [EnumerateMetafile](../../system.drawing/graphics/enumeratemetafile/#enumeratemetafile_30)(Metafile, RectangleF, EnumerateMetafileProc) | 지정된 [`Metafile`](../../system.drawing.imaging/metafile/)의 레코드를 하나씩 지정된 사각형에 표시하기 위해 콜백 메서드로 보냅니다. |
| [EnumerateMetafile](../../system.drawing/graphics/enumeratemetafile/#enumeratemetafile_1)(Metafile, Point, EnumerateMetafileProc, IntPtr) | 지정된 [`Metafile`](../../system.drawing.imaging/metafile/)의 레코드를 하나씩 지정된 지점에 표시하기 위해 콜백 메서드로 보냅니다. |
| [EnumerateMetafile](../../system.drawing/graphics/enumeratemetafile/#enumeratemetafile_7)(Metafile, PointF, EnumerateMetafileProc, IntPtr) | 지정된 [`Metafile`](../../system.drawing.imaging/metafile/)의 레코드를 하나씩 지정된 지점에 표시하기 위해 콜백 메서드로 보냅니다. |
| [EnumerateMetafile](../../system.drawing/graphics/enumeratemetafile/#enumeratemetafile_13)(Metafile, PointF[], EnumerateMetafileProc, IntPtr) | 지정된 [`Metafile`](../../system.drawing.imaging/metafile/)의 레코드를 하나씩 지정된 평행사변형에 표시하기 위해 콜백 메서드로 보냅니다. |
| [EnumerateMetafile](../../system.drawing/graphics/enumeratemetafile/#enumeratemetafile_19)(Metafile, Point[], EnumerateMetafileProc, IntPtr) | 지정된 [`Metafile`](../../system.drawing.imaging/metafile/)의 레코드를 하나씩 지정된 평행사변형에 표시하기 위해 콜백 메서드로 보냅니다. |
| [EnumerateMetafile](../../system.drawing/graphics/enumeratemetafile/#enumeratemetafile_25)(Metafile, Rectangle, EnumerateMetafileProc, IntPtr) | 지정된 [`Metafile`](../../system.drawing.imaging/metafile/)의 레코드를 하나씩 지정된 사각형에 표시하기 위해 콜백 메서드로 보냅니다. |
| [EnumerateMetafile](../../system.drawing/graphics/enumeratemetafile/#enumeratemetafile_31)(Metafile, RectangleF, EnumerateMetafileProc, IntPtr) | 지정된 [`Metafile`](../../system.drawing.imaging/metafile/)의 레코드를 하나씩 지정된 사각형에 표시하기 위해 콜백 메서드로 보냅니다. |
| [EnumerateMetafile](../../system.drawing/graphics/enumeratemetafile/#enumeratemetafile_2)(Metafile, Point, EnumerateMetafileProc, IntPtr, ImageAttributes) | 지정된 이미지 속성을 사용하여 지정된 [`Metafile`](../../system.drawing.imaging/metafile/)의 레코드를 하나씩 지정된 지점에 표시하기 위해 콜백 메서드로 보냅니다. |
| [EnumerateMetafile](../../system.drawing/graphics/enumeratemetafile/#enumeratemetafile_3)(Metafile, Point, Rectangle, GraphicsUnit, EnumerateMetafileProc) | [`Metafile`](../../system.drawing.imaging/metafile/)에서 선택된 사각형의 레코드를 하나씩 지정된 지점에 표시하기 위해 콜백 메서드로 보냅니다. |
| [EnumerateMetafile](../../system.drawing/graphics/enumeratemetafile/#enumeratemetafile_8)(Metafile, PointF, EnumerateMetafileProc, IntPtr, ImageAttributes) | 지정된 이미지 속성을 사용하여 지정된 [`Metafile`](../../system.drawing.imaging/metafile/)의 레코드를 하나씩 지정된 지점에 표시하기 위해 콜백 메서드로 보냅니다. |
| [EnumerateMetafile](../../system.drawing/graphics/enumeratemetafile/#enumeratemetafile_9)(Metafile, PointF, RectangleF, GraphicsUnit, EnumerateMetafileProc) | [`Metafile`](../../system.drawing.imaging/metafile/)에서 선택된 사각형의 레코드를 하나씩 지정된 지점에 표시하기 위해 콜백 메서드로 보냅니다. |
| [EnumerateMetafile](../../system.drawing/graphics/enumeratemetafile/#enumeratemetafile_14)(Metafile, PointF[], EnumerateMetafileProc, IntPtr, ImageAttributes) | 지정된 이미지 속성을 사용하여 지정된 [`Metafile`](../../system.drawing.imaging/metafile/)의 레코드를 하나씩 지정된 평행사변형에 표시하기 위해 콜백 메서드로 보냅니다. |
| [EnumerateMetafile](../../system.drawing/graphics/enumeratemetafile/#enumeratemetafile_15)(Metafile, PointF[], RectangleF, GraphicsUnit, EnumerateMetafileProc) | S[`Metafile`](../../system.drawing.imaging/metafile/)에서 선택된 사각형의 레코드를 하나씩 지정된 평행사변형에 표시하기 위해 콜백 메서드로 보냅니다. |
| [EnumerateMetafile](../../system.drawing/graphics/enumeratemetafile/#enumeratemetafile_20)(Metafile, Point[], EnumerateMetafileProc, IntPtr, ImageAttributes) | 지정된 이미지 속성을 사용하여 지정된 [`Metafile`](../../system.drawing.imaging/metafile/)의 레코드를 하나씩 지정된 평행사변형에 표시하기 위해 콜백 메서드로 보냅니다. |
| [EnumerateMetafile](../../system.drawing/graphics/enumeratemetafile/#enumeratemetafile_21)(Metafile, Point[], Rectangle, GraphicsUnit, EnumerateMetafileProc) | [`Metafile`](../../system.drawing.imaging/metafile/)에서 선택된 사각형의 레코드를 하나씩 지정된 평행사변형에 표시하기 위해 콜백 메서드로 보냅니다. |
| [EnumerateMetafile](../../system.drawing/graphics/enumeratemetafile/#enumeratemetafile_26)(Metafile, Rectangle, EnumerateMetafileProc, IntPtr, ImageAttributes) | 지정된 이미지 속성을 사용하여 지정된 [`Metafile`](../../system.drawing.imaging/metafile/)의 레코드를 하나씩 지정된 사각형에 표시하기 위해 콜백 메서드로 보냅니다. |
| [EnumerateMetafile](../../system.drawing/graphics/enumeratemetafile/#enumeratemetafile_27)(Metafile, Rectangle, Rectangle, GraphicsUnit, EnumerateMetafileProc) | [`Metafile`](../../system.drawing.imaging/metafile/)에서 선택된 사각형의 레코드를 하나씩 지정된 사각형에 표시하기 위해 콜백 메서드로 보냅니다. |
| [EnumerateMetafile](../../system.drawing/graphics/enumeratemetafile/#enumeratemetafile_32)(Metafile, RectangleF, EnumerateMetafileProc, IntPtr, ImageAttributes) | 지정된 이미지 속성을 사용하여 지정된 [`Metafile`](../../system.drawing.imaging/metafile/)의 레코드를 하나씩 지정된 사각형에 표시하기 위해 콜백 메서드로 보냅니다. |
| [EnumerateMetafile](../../system.drawing/graphics/enumeratemetafile/#enumeratemetafile_33)(Metafile, RectangleF, RectangleF, GraphicsUnit, EnumerateMetafileProc) | [`Metafile`](../../system.drawing.imaging/metafile/)에서 선택된 사각형의 레코드를 하나씩 지정된 사각형에 표시하기 위해 콜백 메서드로 보냅니다. |
| [EnumerateMetafile](../../system.drawing/graphics/enumeratemetafile/#enumeratemetafile_4)(Metafile, Point, Rectangle, GraphicsUnit, EnumerateMetafileProc, IntPtr) | [`Metafile`](../../system.drawing.imaging/metafile/)에서 선택된 사각형의 레코드를 하나씩 지정된 지점에 표시하기 위해 콜백 메서드로 보냅니다. |
| [EnumerateMetafile](../../system.drawing/graphics/enumeratemetafile/#enumeratemetafile_10)(Metafile, PointF, RectangleF, GraphicsUnit, EnumerateMetafileProc, IntPtr) | [`Metafile`](../../system.drawing.imaging/metafile/)에서 선택된 사각형의 레코드를 하나씩 지정된 지점에 표시하기 위해 콜백 메서드로 보냅니다. |
| [EnumerateMetafile](../../system.drawing/graphics/enumeratemetafile/#enumeratemetafile_16)(Metafile, PointF[], RectangleF, GraphicsUnit, EnumerateMetafileProc, IntPtr) | [`Metafile`](../../system.drawing.imaging/metafile/)에서 선택된 사각형의 레코드를 하나씩 지정된 평행사변형에 표시하기 위해 콜백 메서드로 보냅니다. |
| [EnumerateMetafile](../../system.drawing/graphics/enumeratemetafile/#enumeratemetafile_22)(Metafile, Point[], Rectangle, GraphicsUnit, EnumerateMetafileProc, IntPtr) | [`Metafile`](../../system.drawing.imaging/metafile/)에서 선택된 사각형의 레코드를 하나씩 지정된 평행사변형에 표시하기 위해 콜백 메서드로 보냅니다. |
| [EnumerateMetafile](../../system.drawing/graphics/enumeratemetafile/#enumeratemetafile_28)(Metafile, Rectangle, Rectangle, GraphicsUnit, EnumerateMetafileProc, IntPtr) | [`Metafile`](../../system.drawing.imaging/metafile/)에서 선택된 사각형의 레코드를 하나씩 지정된 사각형에 표시하기 위해 콜백 메서드로 보냅니다. |
| [EnumerateMetafile](../../system.drawing/graphics/enumeratemetafile/#enumeratemetafile_34)(Metafile, RectangleF, RectangleF, GraphicsUnit, EnumerateMetafileProc, IntPtr) | [`Metafile`](../../system.drawing.imaging/metafile/)에서 선택된 사각형의 레코드를 하나씩 지정된 사각형에 표시하기 위해 콜백 메서드로 보냅니다. |
| [EnumerateMetafile](../../system.drawing/graphics/enumeratemetafile/#enumeratemetafile_5)(Metafile, Point, Rectangle, GraphicsUnit, EnumerateMetafileProc, IntPtr, ImageAttributes) | 선택된 사각형에 있는 레코드를 [`Metafile`](../../system.drawing.imaging/metafile/)에서 하나씩 콜백 메서드에 보내어 지정된 점에 지정된 이미지 속성을 사용하여 표시합니다. |
| [EnumerateMetafile](../../system.drawing/graphics/enumeratemetafile/#enumeratemetafile_11)(Metafile, PointF, RectangleF, GraphicsUnit, EnumerateMetafileProc, IntPtr, ImageAttributes) | 선택된 사각형에 있는 레코드를 [`Metafile`](../../system.drawing.imaging/metafile/)에서 하나씩 콜백 메서드에 보내어 지정된 점에 지정된 이미지 속성을 사용하여 표시합니다. |
| [EnumerateMetafile](../../system.drawing/graphics/enumeratemetafile/#enumeratemetafile_17)(Metafile, PointF[], RectangleF, GraphicsUnit, EnumerateMetafileProc, IntPtr, ImageAttributes) | 선택된 사각형에 있는 레코드를 [`Metafile`](../../system.drawing.imaging/metafile/)에서 하나씩 콜백 메서드에 보내어 지정된 평행사변형에 지정된 이미지 속성을 사용하여 표시합니다. |
| [EnumerateMetafile](../../system.drawing/graphics/enumeratemetafile/#enumeratemetafile_23)(Metafile, Point[], Rectangle, GraphicsUnit, EnumerateMetafileProc, IntPtr, ImageAttributes) | 선택된 사각형에 있는 레코드를 [`Metafile`](../../system.drawing.imaging/metafile/)에서 하나씩 콜백 메서드에 보내어 지정된 평행사변형에 지정된 이미지 속성을 사용하여 표시합니다. |
| [EnumerateMetafile](../../system.drawing/graphics/enumeratemetafile/#enumeratemetafile_29)(Metafile, Rectangle, Rectangle, GraphicsUnit, EnumerateMetafileProc, IntPtr, ImageAttributes) | 선택된 사각형에 있는 레코드를 [`Metafile`](../../system.drawing.imaging/metafile/)에서 하나씩 콜백 메서드에 보내어 지정된 사각형에 지정된 이미지 속성을 사용하여 표시합니다. |
| [EnumerateMetafile](../../system.drawing/graphics/enumeratemetafile/#enumeratemetafile_35)(Metafile, RectangleF, RectangleF, GraphicsUnit, EnumerateMetafileProc, IntPtr, ImageAttributes) | 선택된 사각형에 있는 레코드를 [`Metafile`](../../system.drawing.imaging/metafile/)에서 하나씩 콜백 메서드에 보내어 지정된 사각형에 지정된 이미지 속성을 사용하여 표시합니다. |
| [ExcludeClip](../../system.drawing/graphics/excludeclip/#excludeclip)(Rectangle) | 이 Graphics의 클립 영역을 Rectangle로 지정된 영역을 제외하도록 업데이트합니다. |
| [ExcludeClip](../../system.drawing/graphics/excludeclip/#excludeclip_1)(Region) | 이 Graphics의 클립 영역을 Region으로 지정된 영역을 제외하도록 업데이트합니다. |
| [FillClosedCurve](../../system.drawing/graphics/fillclosedcurve/#fillclosedcurve)(Brush, PointF[]) | PointF 구조체 배열로 정의된 닫힌 카디널 스플라인 곡선의 내부를 채웁니다. |
| [FillClosedCurve](../../system.drawing/graphics/fillclosedcurve/#fillclosedcurve_3)(Brush, Point[]) | Point 구조체 배열로 정의된 닫힌 카디널 스플라인 곡선의 내부를 채웁니다. |
| [FillClosedCurve](../../system.drawing/graphics/fillclosedcurve/#fillclosedcurve_1)(Brush, PointF[], FillMode) | PointF 구조체 배열로 정의된 닫힌 카디널 스플라인 곡선의 내부를 지정된 채우기 모드를 사용하여 채웁니다. |
| [FillClosedCurve](../../system.drawing/graphics/fillclosedcurve/#fillclosedcurve_4)(Brush, Point[], FillMode) | Point 구조체 배열로 정의된 닫힌 카디널 스플라인 곡선의 내부를 지정된 채우기 모드를 사용하여 채웁니다. |
| [FillClosedCurve](../../system.drawing/graphics/fillclosedcurve/#fillclosedcurve_2)(Brush, PointF[], FillMode, float) | PointF 구조체 배열로 정의된 닫힌 카디널 스플라인 곡선의 내부를 지정된 채우기 모드와 장력을 사용하여 채웁니다. |
| [FillClosedCurve](../../system.drawing/graphics/fillclosedcurve/#fillclosedcurve_5)(Brush, Point[], FillMode, float) | Point 구조체 배열로 정의된 닫힌 카디널 스플라인 곡선의 내부를 지정된 채우기 모드를 사용하여 채웁니다. |
| [FillEllipse](../../system.drawing/graphics/fillellipse/#fillellipse_1)(Brush, RectangleF) | RectangleF 구조체로 지정된 경계 사각형에 의해 정의된 타원의 내부를 채웁니다. |
| [FillEllipse](../../system.drawing/graphics/fillellipse/#fillellipse)(Brush, float, float, float, float) | 좌표 쌍, 너비 및 높이로 지정된 경계 사각형에 의해 정의된 타원의 내부를 채웁니다. |
| [FillPath](../../system.drawing/graphics/fillpath/)(Brush, GraphicsPath) | GraphicsPath의 내부를 채웁니다. |
| [FillPie](../../system.drawing/graphics/fillpie/#fillpie_2)(Brush, Rectangle, float, float) | Rectangle 구조체와 두 개의 방사선으로 지정된 타원에 의해 정의된 파이 조각의 내부를 채웁니다. |
| [FillPie](../../system.drawing/graphics/fillpie/#fillpie_1)(Brush, float, float, float, float, float, float) | 좌표 쌍, 너비, 높이 및 두 개의 방사선으로 지정된 타원에 의해 정의된 파이 조각의 내부를 채웁니다. |
| [FillPie](../../system.drawing/graphics/fillpie/#fillpie)(Brush, int, int, int, int, int, int) | 좌표 쌍, 너비, 높이 및 두 개의 방사선으로 지정된 타원에 의해 정의된 파이 조각의 내부를 채웁니다. |
| [FillPolygon](../../system.drawing/graphics/fillpolygon/#fillpolygon)(Brush, PointF[]) | PointF 구조체로 지정된 점 배열에 의해 정의된 다각형의 내부를 채웁니다. |
| [FillPolygon](../../system.drawing/graphics/fillpolygon/#fillpolygon_2)(Brush, Point[]) | Point 구조체로 지정된 점 배열에 의해 정의된 다각형의 내부를 채웁니다. |
| [FillPolygon](../../system.drawing/graphics/fillpolygon/#fillpolygon_1)(Brush, PointF[], FillMode) | PointF 구조체로 지정된 점 배열에 의해 정의된 다각형의 내부를 지정된 채우기 모드를 사용하여 채웁니다. |
| [FillPolygon](../../system.drawing/graphics/fillpolygon/#fillpolygon_3)(Brush, Point[], FillMode) | Point 구조체로 지정된 점 배열에 의해 정의된 다각형의 내부를 지정된 채우기 모드를 사용하여 채웁니다. |
| [FillRectangle](../../system.drawing/graphics/fillrectangle/#fillrectangle_1)(Brush, RectangleF) | RectangleF 구조체로 지정된 사각형의 내부를 채웁니다. |
| [FillRectangle](../../system.drawing/graphics/fillrectangle/#fillrectangle)(Brush, float, float, float, float) | 좌표 쌍, 너비 및 높이로 지정된 사각형의 내부를 채웁니다. |
| [FillRectangles](../../system.drawing/graphics/fillrectangles/#fillrectangles)(Brush, RectangleF[]) | RectangleF 구조체로 지정된 일련의 사각형들의 내부를 채웁니다. |
| [FillRectangles](../../system.drawing/graphics/fillrectangles/#fillrectangles_1)(Brush, Rectangle[]) | Rectangle 구조체로 지정된 일련의 사각형들의 내부를 채웁니다. |
| [FillRegion](../../system.drawing/graphics/fillregion/)(Brush, Region) | Region의 내부를 채웁니다. |
| [Flush](../../system.drawing/graphics/flush/#flush)() | 보류 중인 모든 그래픽 작업을 강제로 실행하고 작업이 완료될 때까지 기다리지 않고 즉시 반환합니다. |
| [Flush](../../system.drawing/graphics/flush/#flush_1)(FlushIntention) | 지정된 대로 대기하거나 대기하지 않는 방법으로 모든 보류 중인 그래픽 작업의 실행을 강제하고, 작업이 완료되기 전에 반환합니다. |
| [GetHdc](../../system.drawing/graphics/gethdc/)() | 이 `Graphics`와 연결된 장치 컨텍스트의 핸들을 가져옵니다. |
| [GetNearestColor](../../system.drawing/graphics/getnearestcolor/)(Color) | 지정된 Color 구조에 가장 가까운 색상을 가져옵니다. |
| [IntersectClip](../../system.drawing/graphics/intersectclip/#intersectclip)(Rectangle) | 이 `Graphics`의 클립 영역을 현재 클립 영역과 지정된 Rectangle 구조의 교차점으로 업데이트합니다. |
| [IntersectClip](../../system.drawing/graphics/intersectclip/#intersectclip_1)(RectangleF) | 이 `Graphics`의 클립 영역을 현재 클립 영역과 지정된 RectangleF 구조의 교차점으로 업데이트합니다. |
| [IntersectClip](../../system.drawing/graphics/intersectclip/#intersectclip_2)(Region) | 이 `Graphics`의 클립 영역을 현재 클립 영역과 지정된 Region의 교차점으로 업데이트합니다. |
| [IsVisible](../../system.drawing/graphics/isvisible/#isvisible_4)(Point) | 지정된 Point 구조가 이 `Graphics`의 보이는 클립 영역에 포함되는지 여부를 나타냅니다. |
| [IsVisible](../../system.drawing/graphics/isvisible/#isvisible_5)(PointF) | 지정된 PointF 구조가 이 `Graphics`의 보이는 클립 영역에 포함되는지 여부를 나타냅니다. |
| [IsVisible](../../system.drawing/graphics/isvisible/#isvisible_6)(Rectangle) | Rectangle 구조로 지정된 사각형이 이 `Graphics`의 보이는 클립 영역에 포함되는지 여부를 나타냅니다. |
| [IsVisible](../../system.drawing/graphics/isvisible/#isvisible_7)(RectangleF) | RectangleF 구조로 지정된 사각형이 이 `Graphics`의 보이는 클립 영역에 포함되는지 여부를 나타냅니다. |
| [IsVisible](../../system.drawing/graphics/isvisible/#isvisible_2)(float, float) | 좌표 쌍으로 지정된 점이 이 `Graphics`의 보이는 클립 영역에 포함되는지 여부를 나타냅니다. |
| [IsVisible](../../system.drawing/graphics/isvisible/#isvisible)(int, int) | 좌표 쌍으로 지정된 점이 이 `Graphics`의 보이는 클립 영역에 포함되는지 여부를 나타냅니다. |
| [IsVisible](../../system.drawing/graphics/isvisible/#isvisible_3)(float, float, float, float) | 좌표 쌍과 너비, 높이로 지정된 사각형이 이 `Graphics`의 보이는 클립 영역에 포함되는지 여부를 나타냅니다. |
| [IsVisible](../../system.drawing/graphics/isvisible/#isvisible_1)(int, int, int, int) | 좌표 쌍과 너비, 높이로 지정된 사각형이 이 `Graphics`의 보이는 클립 영역에 포함되는지 여부를 나타냅니다. |
| [MeasureCharacterRanges](../../system.drawing/graphics/measurecharacterranges/)(string, Font, RectangleF, StringFormat) | 지정된 문자열 내에서 문자 위치 범위를 제한하는 각 Region 객체의 배열을 가져옵니다. |
| [MeasureString](../../system.drawing/graphics/measurestring/#measurestring)(string, Font) | 지정된 Font로 그려질 때 지정된 문자열을 측정합니다. |
| [MeasureString](../../system.drawing/graphics/measurestring/#measurestring_1)(string, Font, int) | 지정된 Font로 그려질 때 지정된 문자열을 측정합니다. |
| [MeasureString](../../system.drawing/graphics/measurestring/#measurestring_4)(string, Font, SizeF) | 지정된 Font로 그려질 때 지정된 문자열을 측정합니다. |
| [MeasureString](../../system.drawing/graphics/measurestring/#measurestring_2)(string, Font, int, StringFormat) | 지정된 Font와 지정된 StringFormat으로 서식이 적용된 경우 지정된 문자열을 측정합니다. |
| [MeasureString](../../system.drawing/graphics/measurestring/#measurestring_3)(string, Font, PointF, StringFormat) | 지정된 Font와 지정된 StringFormat으로 서식이 적용된 경우 지정된 문자열을 측정합니다. |
| [MeasureString](../../system.drawing/graphics/measurestring/#measurestring_5)(string, Font, SizeF, StringFormat) | 지정된 Font와 지정된 StringFormat으로 서식이 적용된 경우 지정된 문자열을 측정합니다. |
| [MeasureString](../../system.drawing/graphics/measurestring/#measurestring_6)(string, Font, SizeF, StringFormat, out int, out int) | 지정된 Font와 지정된 StringFormat으로 서식이 적용된 경우 지정된 문자열을 측정합니다. |
| [MultiplyTransform](../../system.drawing/graphics/multiplytransform/#multiplytransform)(Matrix) | 이 `Graphics`의 세계 변환에 지정된 Matrix를 곱합니다. |
| [MultiplyTransform](../../system.drawing/graphics/multiplytransform/#multiplytransform_1)(Matrix, MatrixOrder) | 이 `Graphics`의 세계 변환에 지정된 Matrix를 지정된 순서대로 곱합니다. |
| [ReleaseHdc](../../system.drawing/graphics/releasehdc/#releasehdc)() | 이 `Graphics`의 GetHdc 메서드를 이전에 호출하여 얻은 장치 컨텍스트 핸들을 해제합니다. |
| [ReleaseHdc](../../system.drawing/graphics/releasehdc/#releasehdc_1)(IntPtr) | 이 `Graphics`의 GetHdc 메서드를 이전에 호출하여 얻은 장치 컨텍스트 핸들을 해제합니다. |
| [ResetClip](../../system.drawing/graphics/resetclip/)() | 이 `Graphics`의 클립 영역을 무한 영역으로 재설정합니다. |
| [ResetTransform](../../system.drawing/graphics/resettransform/)() | 이 `Graphics`의 세계 변환 행렬을 단위 행렬로 재설정합니다. |
| [Restore](../../system.drawing/graphics/restore/)(GraphicsState) | 이 `Graphics`의 상태를 [`GraphicsState`](../../system.drawing.drawing2d/graphicsstate/)가 나타내는 상태로 복원합니다. |
| [RotateTransform](../../system.drawing/graphics/rotatetransform/#rotatetransform)(float) | 지정된 회전을 이 `Graphics`의 변환 행렬에 적용합니다. |
| [RotateTransform](../../system.drawing/graphics/rotatetransform/#rotatetransform_1)(float, MatrixOrder) | 지정된 회전을 지정된 순서대로 이 `Graphics`의 변환 행렬에 적용합니다. |
| [Save](../../system.drawing/graphics/save/)() | 이 `Graphics`의 현재 상태를 저장하고 저장된 상태를 [`GraphicsState`](../../system.drawing.drawing2d/graphicsstate/)로 식별합니다. |
| [ScaleTransform](../../system.drawing/graphics/scaletransform/#scaletransform)(float, float) | 지정된 스케일링 작업을 객체의 변환 행렬 앞에 추가하여 이 `Graphics`의 변환 행렬에 적용합니다. |
| [ScaleTransform](../../system.drawing/graphics/scaletransform/#scaletransform_1)(float, float, MatrixOrder) | 지정된 순서대로 이 Graphics의 변환 행렬에 지정된 스케일링 작업을 적용합니다. |
| [SetClip](../../system.drawing/graphics/setclip/#setclip_2)(Graphics) | 이 `Graphics`의 클리핑 영역을 지정된 `Graphics`의 Clip 속성으로 설정합니다. |
| [SetClip](../../system.drawing/graphics/setclip/#setclip)(GraphicsPath) | 이 `Graphics`의 클리핑 영역을 지정된 [`GraphicsPath`](../../system.drawing.drawing2d/graphicspath/) 로 설정합니다. |
| [SetClip](../../system.drawing/graphics/setclip/#setclip_4)(Rectangle) | 이 `Graphics`의 클리핑 영역을 현재 클립 영역과 [`Rectangle`](../rectangle/) 구조체가 지정한 사각형을 결합하는 지정된 작업의 결과로 설정합니다. |
| [SetClip](../../system.drawing/graphics/setclip/#setclip_6)(RectangleF) | 이 `Graphics`의 클리핑 영역을 현재 클립 영역과 [`RectangleF`](../rectanglef/) 구조체가 지정한 사각형을 결합하는 지정된 작업의 결과로 설정합니다. |
| [SetClip](../../system.drawing/graphics/setclip/#setclip_3)(Graphics, CombineMode) | 이 `Graphics`의 클리핑 영역을 현재 클립 영역과 지정된 `Graphics`의 Clip 속성을 결합하는 지정된 연산의 결과로 설정합니다. |
| [SetClip](../../system.drawing/graphics/setclip/#setclip_1)(GraphicsPath, CombineMode) | 이 `Graphics`의 클리핑 영역을 현재 클립 영역과 지정된 [`GraphicsPath`](../../system.drawing.drawing2d/graphicspath/) 를 결합하는 지정된 작업의 결과로 설정합니다. |
| [SetClip](../../system.drawing/graphics/setclip/#setclip_5)(Rectangle, CombineMode) | 이 `Graphics`의 클리핑 영역을 현재 클립 영역과 [`Rectangle`](../rectangle/) 구조체가 지정한 사각형을 결합하는 지정된 작업의 결과로 설정합니다. |
| [SetClip](../../system.drawing/graphics/setclip/#setclip_7)(RectangleF, CombineMode) | 이 `Graphics`의 클리핑 영역을 현재 클립 영역과 [`RectangleF`](../rectanglef/) 구조체가 지정한 사각형을 결합하는 지정된 작업의 결과로 설정합니다. |
| [SetClip](../../system.drawing/graphics/setclip/#setclip_8)(Region, CombineMode) | 이 Graphics의 클리핑 영역을 현재 클립 영역과 지정된 Region을 결합하는 지정된 작업의 결과로 설정합니다. |
| [TransformPoints](../../system.drawing/graphics/transformpoints/#transformpoints)(CoordinateSpace, CoordinateSpace, PointF[]) | 이 Graphics의 현재 세계 및 페이지 변환을 사용하여 점 배열을 한 좌표 공간에서 다른 좌표 공간으로 변환합니다. |
| [TransformPoints](../../system.drawing/graphics/transformpoints/#transformpoints_1)(CoordinateSpace, CoordinateSpace, Point[]) | 이 Graphics의 현재 세계 및 페이지 변환을 사용하여 점 배열을 한 좌표 공간에서 다른 좌표 공간으로 변환합니다. |
| [TranslateClip](../../system.drawing/graphics/translateclip/#translateclip_1)(float, float) | 이 Graphics의 클리핑 영역을 수평 및 수직 방향으로 지정된 양만큼 이동합니다. |
| [TranslateClip](../../system.drawing/graphics/translateclip/#translateclip)(int, int) | 이 Graphics의 클리핑 영역을 수평 및 수직 방향으로 지정된 양만큼 이동합니다. |
| [TranslateTransform](../../system.drawing/graphics/translatetransform/#translatetransform)(float, float) | 이 Graphics의 변환 행렬 앞에 지정된 변환을 추가하여 좌표계의 원점을 변경합니다. |
| [TranslateTransform](../../system.drawing/graphics/translatetransform/#translatetransform_1)(float, float, MatrixOrder) | 이 Graphics의 변환 행렬에 지정된 순서대로 지정된 변환을 적용하여 좌표계의 원점을 변경합니다. |

## 기타 멤버

| Name | 설명 |
| --- | --- |
| delegate [DrawImageAbort](../../system.drawing/graphics.drawimageabort) | 이미지 그리기를 중단하고 실행을 조기에 취소해야 하는 시점을 결정하기 위한 콜백 메서드를 [`DrawImage`](./drawimage/) 메서드에 제공합니다. |
| delegate [EnumerateMetafileProc](../../system.drawing/graphics.enumeratemetafileproc) | [`EnumerateMetafile`](./enumeratemetafile/) 메서드에 대한 콜백 메서드를 제공합니다. |

### See Also

* namespace [System.Drawing](../../system.drawing/)
* assembly [Aspose.Drawing](../../)


