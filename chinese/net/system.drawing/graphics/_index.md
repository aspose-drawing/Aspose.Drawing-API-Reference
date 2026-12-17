---
title: "Graphics 类。"
second_title: "Aspose.Drawing 适用于 .NET API 参考"
description: "System.Drawing.Graphics 类。封装绘图表面。"
type: docs
weight: 520
url: /zh/net/system.drawing/graphics/
---
## Graphics class

封装绘图表面。

```csharp
public class Graphics : IDisposable
```

## 属性

| 名称 | 描述 |
| --- | --- |
| [Clip](../../system.drawing/graphics/clip/) { get; set; } | 获取或设置一个 Region，用于限制此 Graphics 的绘图区域。 |
| [ClipBounds](../../system.drawing/graphics/clipbounds/) { get; } | 获取一个 [`RectangleF`](../rectanglef/) 结构，该结构界定此 `Graphics` 的剪裁区域。 |
| [CompositingMode](../../system.drawing/graphics/compositingmode/) { get; set; } | 获取或设置一个值，指定复合图像如何绘制到此 Graphics。 |
| [CompositingQuality](../../system.drawing/graphics/compositingquality/) { get; set; } | 获取或设置绘制到此 Graphics 的复合图像的渲染质量。 |
| [DpiX](../../system.drawing/graphics/dpix/) { get; } | 获取此 Graphics 的水平分辨率。 |
| [DpiY](../../system.drawing/graphics/dpiy/) { get; } | 获取此 Graphics 的垂直分辨率。 |
| [InterpolationMode](../../system.drawing/graphics/interpolationmode/) { get; set; } | 获取或设置与此 Graphics 关联的插值模式。 |
| [IsClipEmpty](../../system.drawing/graphics/isclipempty/) { get; } | 获取一个值，指示此 Graphics 的剪裁区域是否为空。 |
| [IsVisibleClipEmpty](../../system.drawing/graphics/isvisibleclipempty/) { get; } | 获取一个值，指示此 Graphics 的可见剪裁区域是否为空。 |
| [PageScale](../../system.drawing/graphics/pagescale/) { get; set; } | 获取或设置此 Graphics 的世界单位与页面单位之间的缩放比例。 |
| [PageUnit](../../system.drawing/graphics/pageunit/) { get; set; } | 获取或设置此 Graphics 中页面坐标使用的计量单位。 |
| [PixelOffsetMode](../../system.drawing/graphics/pixeloffsetmode/) { get; set; } | 获取或设置一个值，指定在此 Graphics 渲染期间像素的偏移方式。 |
| [RenderingOrigin](../../system.drawing/graphics/renderingorigin/) { get; set; } | 获取或设置此 Graphics 的渲染原点，用于抖动和交叉线刷。 |
| [SmoothingMode](../../system.drawing/graphics/smoothingmode/) { get; set; } | 获取或设置此 Graphics 的渲染质量。 |
| [TextContrast](../../system.drawing/graphics/textcontrast/) { get; set; } | 获取或设置文本渲染的伽马校正值。 |
| [TextRenderingHint](../../system.drawing/graphics/textrenderinghint/) { get; set; } | 获取或设置与此 Graphics 关联的文本渲染模式。 |
| [Transform](../../system.drawing/graphics/transform/) { get; set; } | 获取或设置此 Graphics 的几何世界变换的副本。 |
| [VisibleClipBounds](../../system.drawing/graphics/visibleclipbounds/) { get; } | 获取此 Graphics 可见剪裁区域的边界矩形。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| static [FromHwnd](../../system.drawing/graphics/fromhwnd/)(IntPtr) | 从指定的窗口句柄创建一个新的 Graphics。 |
| static [FromImage](../../system.drawing/graphics/fromimage/)(Image) | 从指定的 Image 创建一个新的 Graphics。 |
| [AddMetafileComment](../../system.drawing/graphics/addmetafilecomment/)(byte[]) | 向当前 Metafile 添加注释。 |
| [BeginContainer](../../system.drawing/graphics/begincontainer/#begincontainer)() | 保存一个包含此 Graphics 当前状态的图形容器，并打开并使用一个新的图形容器。 |
| [BeginContainer](../../system.drawing/graphics/begincontainer/#begincontainer_1)(Rectangle, Rectangle, GraphicsUnit) | 保存一个包含此 Graphics 当前状态的图形容器，并打开并使用一个带有指定比例变换的新图形容器。 |
| [BeginContainer](../../system.drawing/graphics/begincontainer/#begincontainer_2)(RectangleF, RectangleF, GraphicsUnit) | 保存一个包含此 Graphics 当前状态的图形容器，并打开并使用一个带有指定比例变换的新图形容器。 |
| [Clear](../../system.drawing/graphics/clear/)(Color) | 清除整个绘图表面并用指定的背景颜色填充。 |
| [CopyFromScreen](../../system.drawing/graphics/copyfromscreen/#copyfromscreen_1)(Point, Point, Size) | 执行颜色数据的位块传输，将对应于像素矩形的数据从屏幕传输到 Graphics 的绘图表面。 |
| [CopyFromScreen](../../system.drawing/graphics/copyfromscreen/#copyfromscreen_2)(Point, Point, Size, CopyPixelOperation) | 执行颜色数据的位块传输，将对应于像素矩形的数据从屏幕传输到 Graphics 的绘图表面。 |
| [CopyFromScreen](../../system.drawing/graphics/copyfromscreen/#copyfromscreen)(int, int, int, int, Size, CopyPixelOperation) | 执行颜色数据的位块传输，将对应于像素矩形的数据从屏幕传输到 Graphics 的绘图表面。 |
| [Dispose](../../system.drawing/graphics/dispose/)() | 释放此 Graphics 使用的所有资源。 |
| [DrawArc](../../system.drawing/graphics/drawarc/#drawarc_1)(Pen, RectangleF, float, float) | 绘制由 RectangleF 结构指定的椭圆部分的弧线。 |
| [DrawArc](../../system.drawing/graphics/drawarc/#drawarc)(Pen, float, float, float, float, float, float) | 绘制由一对坐标、宽度和高度指定的椭圆部分的弧线。 |
| [DrawBezier](../../system.drawing/graphics/drawbezier/#drawbezier_1)(Pen, PointF, PointF, PointF, PointF) | 绘制由四个 PointF 结构定义的贝塞尔样条曲线。 |
| [DrawBezier](../../system.drawing/graphics/drawbezier/#drawbezier)(Pen, float, float, float, float, float, float, float, float) | 绘制由四个表示点的有序坐标对定义的贝塞尔样条曲线。 |
| [DrawBeziers](../../system.drawing/graphics/drawbeziers/#drawbeziers)(Pen, PointF[]) | 从 Point 结构数组绘制一系列贝塞尔样条曲线。 |
| [DrawBeziers](../../system.drawing/graphics/drawbeziers/#drawbeziers_1)(Pen, Point[]) | 从 PointF 结构数组绘制一系列贝塞尔样条曲线。 |
| [DrawClosedCurve](../../system.drawing/graphics/drawclosedcurve/#drawclosedcurve)(Pen, PointF[]) | 绘制由 PointF 结构数组定义的闭合基数样条曲线。 |
| [DrawClosedCurve](../../system.drawing/graphics/drawclosedcurve/#drawclosedcurve_2)(Pen, Point[]) | 绘制由 Point 结构数组定义的闭合基数样条曲线。 |
| [DrawClosedCurve](../../system.drawing/graphics/drawclosedcurve/#drawclosedcurve_1)(Pen, PointF[], float, FillMode) | 使用指定的张力，绘制由 PointF 结构数组定义的闭合基数样条曲线。 |
| [DrawClosedCurve](../../system.drawing/graphics/drawclosedcurve/#drawclosedcurve_3)(Pen, Point[], float, FillMode) | 使用指定的张力，绘制由 Point 结构数组定义的闭合基数样条曲线。 |
| [DrawCurve](../../system.drawing/graphics/drawcurve/#drawcurve)(Pen, PointF[]) | 通过指定的 PointF 结构数组绘制基数样条曲线。 |
| [DrawCurve](../../system.drawing/graphics/drawcurve/#drawcurve_4)(Pen, Point[]) | 通过指定的 Point 结构数组绘制基数样条曲线。 |
| [DrawCurve](../../system.drawing/graphics/drawcurve/#drawcurve_3)(Pen, PointF[], float) | 使用指定的张力，通过指定的 PointF 结构数组绘制基数样条曲线。 |
| [DrawCurve](../../system.drawing/graphics/drawcurve/#drawcurve_6)(Pen, Point[], float) | 使用指定的张力，通过指定的 Point 结构数组绘制基数样条曲线。 |
| [DrawCurve](../../system.drawing/graphics/drawcurve/#drawcurve_1)(Pen, PointF[], int, int) | 使用指定的张力，通过指定的 PointF 结构数组绘制基数样条曲线。绘制从数组起始位置偏移后开始。 |
| [DrawCurve](../../system.drawing/graphics/drawcurve/#drawcurve_2)(Pen, PointF[], int, int, float) | 使用指定的张力，通过指定的 PointF 结构数组绘制基数样条曲线。绘制从数组起始位置偏移后开始。 |
| [DrawCurve](../../system.drawing/graphics/drawcurve/#drawcurve_5)(Pen, Point[], int, int, float) | 使用指定的张力，通过指定的 Point 结构数组绘制基数样条曲线。绘制从数组起始位置偏移后开始。 |
| [DrawEllipse](../../system.drawing/graphics/drawellipse/#drawellipse_1)(Pen, RectangleF) | 绘制由边界 RectangleF 定义的椭圆。 |
| [DrawEllipse](../../system.drawing/graphics/drawellipse/#drawellipse)(Pen, float, float, float, float) | 绘制由一对坐标、宽度和高度指定的边界矩形定义的椭圆。 |
| [DrawIcon](../../system.drawing/graphics/drawicon/#drawicon_1)(Icon, Rectangle) | 在由 Rectangle 结构指定的区域内绘制指定 Icon 所表示的图像。 |
| [DrawIcon](../../system.drawing/graphics/drawicon/#drawicon)(Icon, int, int) | 在指定坐标处绘制由指定图标表示的图像。 |
| [DrawIconUnstretched](../../system.drawing/graphics/drawiconunstretched/)(Icon, Rectangle) | 在不缩放图像的情况下绘制由指定图标表示的图像。 |
| [DrawImage](../../system.drawing/graphics/drawimage/#drawimage_6)(Image, Point) | 在指定位置绘制指定的图像，使用其原始物理尺寸。 |
| [DrawImage](../../system.drawing/graphics/drawimage/#drawimage_7)(Image, PointF) | 在指定位置绘制指定的图像，使用其原始物理尺寸。 |
| [DrawImage](../../system.drawing/graphics/drawimage/#drawimage_8)(Image, PointF[]) | 在指定位置以及指定的形状和尺寸下绘制指定的图像。 |
| [DrawImage](../../system.drawing/graphics/drawimage/#drawimage_11)(Image, Point[]) | 在指定位置以及指定的形状和尺寸下绘制指定的 Е:Image。 |
| [DrawImage](../../system.drawing/graphics/drawimage/#drawimage_14)(Image, Rectangle) | 在指定位置以及指定的尺寸下绘制指定的图像。 |
| [DrawImage](../../system.drawing/graphics/drawimage/#drawimage_20)(Image, RectangleF) | 在指定位置以及指定的尺寸下绘制指定的图像。 |
| [DrawImage](../../system.drawing/graphics/drawimage/#drawimage_3)(Image, float, float) | 在指定位置绘制指定的图像，使用其原始物理尺寸。 |
| [DrawImage](../../system.drawing/graphics/drawimage/#drawimage)(Image, int, int) | 在由坐标对指定的位置，使用原始物理尺寸绘制指定的图像。 |
| [DrawImage](../../system.drawing/graphics/drawimage/#drawimage_9)(Image, PointF[], RectangleF, GraphicsUnit) | 在指定位置以及指定的尺寸下绘制指定图像的指定部分。 |
| [DrawImage](../../system.drawing/graphics/drawimage/#drawimage_12)(Image, Point[], Rectangle, GraphicsUnit) | 在指定位置以及指定的尺寸下绘制指定图像的指定部分。 |
| [DrawImage](../../system.drawing/graphics/drawimage/#drawimage_19)(Image, Rectangle, Rectangle, GraphicsUnit) | 在指定位置以及指定的尺寸下绘制指定图像的指定部分。 |
| [DrawImage](../../system.drawing/graphics/drawimage/#drawimage_21)(Image, RectangleF, RectangleF, GraphicsUnit) | 在指定位置以及指定的尺寸下绘制指定图像的指定部分。 |
| [DrawImage](../../system.drawing/graphics/drawimage/#drawimage_4)(Image, float, float, float, float) | 在指定位置以及指定的尺寸下，使用原始物理尺寸绘制指定的图像。 |
| [DrawImage](../../system.drawing/graphics/drawimage/#drawimage_5)(Image, float, float, RectangleF, GraphicsUnit) | 在指定位置绘制图像的一部分。 |
| [DrawImage](../../system.drawing/graphics/drawimage/#drawimage_1)(Image, int, int, int, int) | 在指定位置以及指定的尺寸下绘制指定的图像。 |
| [DrawImage](../../system.drawing/graphics/drawimage/#drawimage_2)(Image, int, int, Rectangle, GraphicsUnit) | 在指定位置绘制图像的一部分。 |
| [DrawImage](../../system.drawing/graphics/drawimage/#drawimage_10)(Image, PointF[], RectangleF, GraphicsUnit, ImageAttributes) | 在指定位置以及指定的尺寸下绘制指定图像的指定部分。 |
| [DrawImage](../../system.drawing/graphics/drawimage/#drawimage_13)(Image, Point[], Rectangle, GraphicsUnit, ImageAttributes) | 在指定位置以及指定的尺寸下绘制指定图像的指定部分。 |
| [DrawImage](../../system.drawing/graphics/drawimage/#drawimage_17)(Image, Rectangle, float, float, float, float, GraphicsUnit) | 在指定位置以及指定的尺寸下绘制指定图像的指定部分。 |
| [DrawImage](../../system.drawing/graphics/drawimage/#drawimage_15)(Image, Rectangle, int, int, int, int, GraphicsUnit) | 在指定位置以及指定的尺寸下绘制指定图像的指定部分。 |
| [DrawImage](../../system.drawing/graphics/drawimage/#drawimage_18)(Image, Rectangle, float, float, float, float, GraphicsUnit, ImageAttributes) | 在指定位置以及指定的尺寸下绘制指定图像的指定部分。 |
| [DrawImage](../../system.drawing/graphics/drawimage/#drawimage_16)(Image, Rectangle, int, int, int, int, GraphicsUnit, ImageAttributes) | 在指定位置以及指定的尺寸下绘制指定图像的指定部分。 |
| [DrawImageUnscaled](../../system.drawing/graphics/drawimageunscaled/#drawimageunscaled_2)(Image, Point) | 在指定位置使用原始物理尺寸绘制指定的图像。 |
| [DrawImageUnscaled](../../system.drawing/graphics/drawimageunscaled/#drawimageunscaled_3)(Image, Rectangle) | 在指定位置使用原始物理尺寸绘制指定的图像。 |
| [DrawImageUnscaled](../../system.drawing/graphics/drawimageunscaled/#drawimageunscaled)(Image, int, int) | 在由坐标对指定的位置，使用原始物理尺寸绘制指定的图像。 |
| [DrawImageUnscaled](../../system.drawing/graphics/drawimageunscaled/#drawimageunscaled_1)(Image, int, int, int, int) | 在由坐标对指定的位置，使用原始物理尺寸绘制指定的图像。 |
| [DrawImageUnscaledAndClipped](../../system.drawing/graphics/drawimageunscaledandclipped/)(Image, Rectangle) | 在不缩放的情况下绘制指定的图像，并在必要时裁剪以适应指定的矩形。 |
| [DrawLine](../../system.drawing/graphics/drawline/#drawline_2)(Pen, Point, Point) | 绘制连接两个 Point 结构的直线。 |
| [DrawLine](../../system.drawing/graphics/drawline/#drawline_3)(Pen, PointF, PointF) | 绘制连接两个 PointF 结构的直线。 |
| [DrawLine](../../system.drawing/graphics/drawline/#drawline_1)(Pen, float, float, float, float) | 绘制连接由坐标对指定的两点的直线。 |
| [DrawLine](../../system.drawing/graphics/drawline/#drawline)(Pen, int, int, int, int) | 绘制连接由坐标对指定的两点的直线。 |
| [DrawLines](../../system.drawing/graphics/drawlines/#drawlines)(Pen, PointF[]) | 绘制一系列连接 PointF 结构数组的线段。 |
| [DrawLines](../../system.drawing/graphics/drawlines/#drawlines_1)(Pen, Point[]) | 绘制一系列连接 Point 结构数组的线段。 |
| [DrawPath](../../system.drawing/graphics/drawpath/)(Pen, GraphicsPath) | 绘制一个 GraphicsPath。 |
| [DrawPie](../../system.drawing/graphics/drawpie/#drawpie_1)(Pen, RectangleF, float, float) | 绘制由 RectangleF 结构指定的椭圆和两条径向线定义的饼形。 |
| [DrawPie](../../system.drawing/graphics/drawpie/#drawpie)(Pen, float, float, float, float, float, float) | 绘制由坐标对、宽度、高度和两条径向线指定的椭圆定义的饼形。 |
| [DrawPolygon](../../system.drawing/graphics/drawpolygon/#drawpolygon)(Pen, PointF[]) | 绘制由 PointF 结构数组定义的多边形。 |
| [DrawPolygon](../../system.drawing/graphics/drawpolygon/#drawpolygon_1)(Pen, Point[]) | 绘制由 Point 结构数组定义的多边形。 |
| [DrawRectangle](../../system.drawing/graphics/drawrectangle/#drawrectangle_2)(Pen, Rectangle) | 绘制由 Rectangle 结构指定的矩形。 |
| [DrawRectangle](../../system.drawing/graphics/drawrectangle/#drawrectangle_1)(Pen, float, float, float, float) | 绘制由坐标对、宽度和高度指定的矩形。 |
| [DrawRectangle](../../system.drawing/graphics/drawrectangle/#drawrectangle)(Pen, int, int, int, int) | 绘制由坐标对、宽度和高度指定的矩形。 |
| [DrawRectangles](../../system.drawing/graphics/drawrectangles/#drawrectangles)(Pen, RectangleF[]) | 绘制一系列由 RectangleF 结构指定的矩形。 |
| [DrawRectangles](../../system.drawing/graphics/drawrectangles/#drawrectangles_1)(Pen, Rectangle[]) | 绘制一系列由 Rectangle 结构指定的矩形。 |
| [DrawString](../../system.drawing/graphics/drawstring/#drawstring_2)(string, Font, Brush, PointF) | 在指定位置使用指定的 Brush 和 Font 对象绘制指定的文本字符串。 |
| [DrawString](../../system.drawing/graphics/drawstring/#drawstring_4)(string, Font, Brush, RectangleF) | 使用指定 StringFormat 的格式属性，在指定的矩形内使用指定的 Brush 和 Font 对象绘制指定的文本字符串。 |
| [DrawString](../../system.drawing/graphics/drawstring/#drawstring)(string, Font, Brush, float, float) | 在指定位置使用指定的 Brush 和 Font 对象绘制指定的文本字符串。 |
| [DrawString](../../system.drawing/graphics/drawstring/#drawstring_3)(string, Font, Brush, PointF, StringFormat) | 使用指定 StringFormat 的格式属性，在指定位置使用指定的 Brush 和 Font 对象绘制指定的文本字符串。 |
| [DrawString](../../system.drawing/graphics/drawstring/#drawstring_5)(string, Font, Brush, RectangleF, StringFormat) | 使用指定 StringFormat 的格式属性，在指定的矩形内使用指定的 Brush 和 Font 对象绘制指定的文本字符串。 |
| [DrawString](../../system.drawing/graphics/drawstring/#drawstring_1)(string, Font, Brush, float, float, StringFormat) | 使用指定 StringFormat 的格式属性，在指定位置使用指定的 Brush 和 Font 对象绘制指定的文本字符串。 |
| [EndContainer](../../system.drawing/graphics/endcontainer/)(GraphicsContainer) | 关闭当前图形容器，并将此 Graphics 的状态恢复到通过调用 BeginContainer 方法保存的状态。 |
| [EnumerateMetafile](../../system.drawing/graphics/enumeratemetafile/#enumeratemetafile)(Metafile, Point, EnumerateMetafileProc) | 将指定的 [`Metafile`](../../system.drawing.imaging/metafile/) 中的记录逐个发送到回调方法，以在指定点显示。 |
| [EnumerateMetafile](../../system.drawing/graphics/enumeratemetafile/#enumeratemetafile_6)(Metafile, PointF, EnumerateMetafileProc) | 将指定的 [`Metafile`](../../system.drawing.imaging/metafile/) 中的记录逐个发送到回调方法，以在指定点显示。 |
| [EnumerateMetafile](../../system.drawing/graphics/enumeratemetafile/#enumeratemetafile_12)(Metafile, PointF[], EnumerateMetafileProc) | 将指定的 [`Metafile`](../../system.drawing.imaging/metafile/) 中的记录逐个发送到回调方法，以在指定的平行四边形中显示。 |
| [EnumerateMetafile](../../system.drawing/graphics/enumeratemetafile/#enumeratemetafile_18)(Metafile, Point[], EnumerateMetafileProc) | 将指定的 [`Metafile`](../../system.drawing.imaging/metafile/) 中的记录逐个发送到回调方法，以在指定的平行四边形中显示。 |
| [EnumerateMetafile](../../system.drawing/graphics/enumeratemetafile/#enumeratemetafile_24)(Metafile, Rectangle, EnumerateMetafileProc) | 将指定的 [`Metafile`](../../system.drawing.imaging/metafile/) 的记录逐个发送到回调方法，以在指定的矩形中显示。 |
| [EnumerateMetafile](../../system.drawing/graphics/enumeratemetafile/#enumeratemetafile_30)(Metafile, RectangleF, EnumerateMetafileProc) | 将指定的 [`Metafile`](../../system.drawing.imaging/metafile/) 的记录逐个发送到回调方法，以在指定的矩形中显示。 |
| [EnumerateMetafile](../../system.drawing/graphics/enumeratemetafile/#enumeratemetafile_1)(Metafile, Point, EnumerateMetafileProc, IntPtr) | 将指定的 [`Metafile`](../../system.drawing.imaging/metafile/) 中的记录逐个发送到回调方法，以在指定点显示。 |
| [EnumerateMetafile](../../system.drawing/graphics/enumeratemetafile/#enumeratemetafile_7)(Metafile, PointF, EnumerateMetafileProc, IntPtr) | 将指定的 [`Metafile`](../../system.drawing.imaging/metafile/) 中的记录逐个发送到回调方法，以在指定点显示。 |
| [EnumerateMetafile](../../system.drawing/graphics/enumeratemetafile/#enumeratemetafile_13)(Metafile, PointF[], EnumerateMetafileProc, IntPtr) | 将指定的 [`Metafile`](../../system.drawing.imaging/metafile/) 中的记录逐个发送到回调方法，以在指定的平行四边形中显示。 |
| [EnumerateMetafile](../../system.drawing/graphics/enumeratemetafile/#enumeratemetafile_19)(Metafile, Point[], EnumerateMetafileProc, IntPtr) | 将指定的 [`Metafile`](../../system.drawing.imaging/metafile/) 中的记录逐个发送到回调方法，以在指定的平行四边形中显示。 |
| [EnumerateMetafile](../../system.drawing/graphics/enumeratemetafile/#enumeratemetafile_25)(Metafile, Rectangle, EnumerateMetafileProc, IntPtr) | 将指定的 [`Metafile`](../../system.drawing.imaging/metafile/) 的记录逐个发送到回调方法，以在指定的矩形中显示。 |
| [EnumerateMetafile](../../system.drawing/graphics/enumeratemetafile/#enumeratemetafile_31)(Metafile, RectangleF, EnumerateMetafileProc, IntPtr) | 将指定的 [`Metafile`](../../system.drawing.imaging/metafile/) 的记录逐个发送到回调方法，以在指定的矩形中显示。 |
| [EnumerateMetafile](../../system.drawing/graphics/enumeratemetafile/#enumeratemetafile_2)(Metafile, Point, EnumerateMetafileProc, IntPtr, ImageAttributes) | 将指定的 [`Metafile`](../../system.drawing.imaging/metafile/) 中的记录逐个发送到回调方法，以在指定点显示，使用指定的图像属性。 |
| [EnumerateMetafile](../../system.drawing/graphics/enumeratemetafile/#enumeratemetafile_3)(Metafile, Point, Rectangle, GraphicsUnit, EnumerateMetafileProc) | 将来自 [`Metafile`](../../system.drawing.imaging/metafile/) 中选定矩形的记录逐个发送到回调方法，以在指定点显示。 |
| [EnumerateMetafile](../../system.drawing/graphics/enumeratemetafile/#enumeratemetafile_8)(Metafile, PointF, EnumerateMetafileProc, IntPtr, ImageAttributes) | 将指定的 [`Metafile`](../../system.drawing.imaging/metafile/) 中的记录逐个发送到回调方法，以在指定点显示，使用指定的图像属性。 |
| [EnumerateMetafile](../../system.drawing/graphics/enumeratemetafile/#enumeratemetafile_9)(Metafile, PointF, RectangleF, GraphicsUnit, EnumerateMetafileProc) | 将来自 [`Metafile`](../../system.drawing.imaging/metafile/) 中选定矩形的记录逐个发送到回调方法，以在指定点显示。 |
| [EnumerateMetafile](../../system.drawing/graphics/enumeratemetafile/#enumeratemetafile_14)(Metafile, PointF[], EnumerateMetafileProc, IntPtr, ImageAttributes) | 将指定的 [`Metafile`](../../system.drawing.imaging/metafile/) 中的记录逐个发送到回调方法，以在指定的平行四边形中显示，使用指定的图像属性。 |
| [EnumerateMetafile](../../system.drawing/graphics/enumeratemetafile/#enumeratemetafile_15)(Metafile, PointF[], RectangleF, GraphicsUnit, EnumerateMetafileProc) | 将来自 S[`Metafile`](../../system.drawing.imaging/metafile/) 中选定矩形的记录逐个发送到回调方法，以在指定的平行四边形中显示。 |
| [EnumerateMetafile](../../system.drawing/graphics/enumeratemetafile/#enumeratemetafile_20)(Metafile, Point[], EnumerateMetafileProc, IntPtr, ImageAttributes) | 将指定的 [`Metafile`](../../system.drawing.imaging/metafile/) 中的记录逐个发送到回调方法，以在指定的平行四边形中显示，使用指定的图像属性。 |
| [EnumerateMetafile](../../system.drawing/graphics/enumeratemetafile/#enumeratemetafile_21)(Metafile, Point[], Rectangle, GraphicsUnit, EnumerateMetafileProc) | 将来自 [`Metafile`](../../system.drawing.imaging/metafile/) 中选定矩形的记录逐个发送到回调方法，以在指定的平行四边形中显示。 |
| [EnumerateMetafile](../../system.drawing/graphics/enumeratemetafile/#enumeratemetafile_26)(Metafile, Rectangle, EnumerateMetafileProc, IntPtr, ImageAttributes) | 将指定的 [`Metafile`](../../system.drawing.imaging/metafile/) 的记录逐个发送到回调方法，以在指定的矩形中显示，使用指定的图像属性。 |
| [EnumerateMetafile](../../system.drawing/graphics/enumeratemetafile/#enumeratemetafile_27)(Metafile, Rectangle, Rectangle, GraphicsUnit, EnumerateMetafileProc) | 将来自 [`Metafile`](../../system.drawing.imaging/metafile/) 中选定矩形的记录逐个发送到回调方法，以在指定的矩形中显示。 |
| [EnumerateMetafile](../../system.drawing/graphics/enumeratemetafile/#enumeratemetafile_32)(Metafile, RectangleF, EnumerateMetafileProc, IntPtr, ImageAttributes) | 将指定的 [`Metafile`](../../system.drawing.imaging/metafile/) 的记录逐个发送到回调方法，以在指定的矩形中显示，使用指定的图像属性。 |
| [EnumerateMetafile](../../system.drawing/graphics/enumeratemetafile/#enumeratemetafile_33)(Metafile, RectangleF, RectangleF, GraphicsUnit, EnumerateMetafileProc) | 将来自 [`Metafile`](../../system.drawing.imaging/metafile/) 中选定矩形的记录逐个发送到回调方法，以在指定的矩形中显示。 |
| [EnumerateMetafile](../../system.drawing/graphics/enumeratemetafile/#enumeratemetafile_4)(Metafile, Point, Rectangle, GraphicsUnit, EnumerateMetafileProc, IntPtr) | 将来自 [`Metafile`](../../system.drawing.imaging/metafile/) 中选定矩形的记录逐个发送到回调方法，以在指定点显示。 |
| [EnumerateMetafile](../../system.drawing/graphics/enumeratemetafile/#enumeratemetafile_10)(Metafile, PointF, RectangleF, GraphicsUnit, EnumerateMetafileProc, IntPtr) | 将来自 [`Metafile`](../../system.drawing.imaging/metafile/) 中选定矩形的记录逐个发送到回调方法，以在指定点显示。 |
| [EnumerateMetafile](../../system.drawing/graphics/enumeratemetafile/#enumeratemetafile_16)(Metafile, PointF[], RectangleF, GraphicsUnit, EnumerateMetafileProc, IntPtr) | 将来自 [`Metafile`](../../system.drawing.imaging/metafile/) 中选定矩形的记录逐个发送到回调方法，以在指定的平行四边形中显示。 |
| [EnumerateMetafile](../../system.drawing/graphics/enumeratemetafile/#enumeratemetafile_22)(Metafile, Point[], Rectangle, GraphicsUnit, EnumerateMetafileProc, IntPtr) | 将来自 [`Metafile`](../../system.drawing.imaging/metafile/) 中选定矩形的记录逐个发送到回调方法，以在指定的平行四边形中显示。 |
| [EnumerateMetafile](../../system.drawing/graphics/enumeratemetafile/#enumeratemetafile_28)(Metafile, Rectangle, Rectangle, GraphicsUnit, EnumerateMetafileProc, IntPtr) | 将来自 [`Metafile`](../../system.drawing.imaging/metafile/) 中选定矩形的记录逐个发送到回调方法，以在指定的矩形中显示。 |
| [EnumerateMetafile](../../system.drawing/graphics/enumeratemetafile/#enumeratemetafile_34)(Metafile, RectangleF, RectangleF, GraphicsUnit, EnumerateMetafileProc, IntPtr) | 将来自 [`Metafile`](../../system.drawing.imaging/metafile/) 中选定矩形的记录逐个发送到回调方法，以在指定的矩形中显示。 |
| [EnumerateMetafile](../../system.drawing/graphics/enumeratemetafile/#enumeratemetafile_5)(Metafile, Point, Rectangle, GraphicsUnit, EnumerateMetafileProc, IntPtr, ImageAttributes) | 将来自 [`Metafile`](../../system.drawing.imaging/metafile/) 中选定矩形的记录逐个发送到回调方法，以在指定点显示，使用指定的图像属性。 |
| [EnumerateMetafile](../../system.drawing/graphics/enumeratemetafile/#enumeratemetafile_11)(Metafile, PointF, RectangleF, GraphicsUnit, EnumerateMetafileProc, IntPtr, ImageAttributes) | 将来自 [`Metafile`](../../system.drawing.imaging/metafile/) 中选定矩形的记录逐个发送到回调方法，以在指定点显示，使用指定的图像属性。 |
| [EnumerateMetafile](../../system.drawing/graphics/enumeratemetafile/#enumeratemetafile_17)(Metafile, PointF[], RectangleF, GraphicsUnit, EnumerateMetafileProc, IntPtr, ImageAttributes) | 将来自 [`Metafile`](../../system.drawing.imaging/metafile/) 中选定矩形的记录逐个发送到回调方法，以在指定的平行四边形中显示，使用指定的图像属性。 |
| [EnumerateMetafile](../../system.drawing/graphics/enumeratemetafile/#enumeratemetafile_23)(Metafile, Point[], Rectangle, GraphicsUnit, EnumerateMetafileProc, IntPtr, ImageAttributes) | 将来自 [`Metafile`](../../system.drawing.imaging/metafile/) 中选定矩形的记录逐个发送到回调方法，以在指定的平行四边形中显示，使用指定的图像属性。 |
| [EnumerateMetafile](../../system.drawing/graphics/enumeratemetafile/#enumeratemetafile_29)(Metafile, Rectangle, Rectangle, GraphicsUnit, EnumerateMetafileProc, IntPtr, ImageAttributes) | 将来自 [`Metafile`](../../system.drawing.imaging/metafile/) 中选定矩形的记录逐个发送到回调方法，以在指定的矩形中显示，使用指定的图像属性。 |
| [EnumerateMetafile](../../system.drawing/graphics/enumeratemetafile/#enumeratemetafile_35)(Metafile, RectangleF, RectangleF, GraphicsUnit, EnumerateMetafileProc, IntPtr, ImageAttributes) | 将来自 [`Metafile`](../../system.drawing.imaging/metafile/) 中选定矩形的记录逐个发送到回调方法，以在指定的矩形中显示，使用指定的图像属性。 |
| [ExcludeClip](../../system.drawing/graphics/excludeclip/#excludeclip)(Rectangle) | 更新此 Graphics 的剪裁区域，以排除由 Rectangle 指定的区域。 |
| [ExcludeClip](../../system.drawing/graphics/excludeclip/#excludeclip_1)(Region) | 更新此 Graphics 的剪裁区域，以排除由 Region 指定的区域。 |
| [FillClosedCurve](../../system.drawing/graphics/fillclosedcurve/#fillclosedcurve)(Brush, PointF[]) | 填充由 PointF 结构数组定义的闭合基数样条曲线的内部。 |
| [FillClosedCurve](../../system.drawing/graphics/fillclosedcurve/#fillclosedcurve_3)(Brush, Point[]) | 填充由 Point 结构数组定义的闭合基数样条曲线的内部。 |
| [FillClosedCurve](../../system.drawing/graphics/fillclosedcurve/#fillclosedcurve_1)(Brush, PointF[], FillMode) | 使用指定的填充模式，填充由 PointF 结构数组定义的闭合基数样条曲线的内部。 |
| [FillClosedCurve](../../system.drawing/graphics/fillclosedcurve/#fillclosedcurve_4)(Brush, Point[], FillMode) | 使用指定的填充模式，填充由 Point 结构数组定义的闭合基数样条曲线的内部。 |
| [FillClosedCurve](../../system.drawing/graphics/fillclosedcurve/#fillclosedcurve_2)(Brush, PointF[], FillMode, float) | 使用指定的填充模式和张力，填充由 PointF 结构数组定义的闭合基数样条曲线的内部。 |
| [FillClosedCurve](../../system.drawing/graphics/fillclosedcurve/#fillclosedcurve_5)(Brush, Point[], FillMode, float) | 使用指定的填充模式，填充由 Point 结构数组定义的闭合基数样条曲线的内部。 |
| [FillEllipse](../../system.drawing/graphics/fillellipse/#fillellipse_1)(Brush, RectangleF) | 填充由 RectangleF 结构指定的边界矩形定义的椭圆的内部。 |
| [FillEllipse](../../system.drawing/graphics/fillellipse/#fillellipse)(Brush, float, float, float, float) | 填充由一对坐标、宽度和高度指定的边界矩形定义的椭圆的内部。 |
| [FillPath](../../system.drawing/graphics/fillpath/)(Brush, GraphicsPath) | 填充 GraphicsPath 的内部。 |
| [FillPie](../../system.drawing/graphics/fillpie/#fillpie_2)(Brush, Rectangle, float, float) | 填充由 Rectangle 结构指定的椭圆和两条径向线定义的饼形区域的内部。 |
| [FillPie](../../system.drawing/graphics/fillpie/#fillpie_1)(Brush, float, float, float, float, float, float) | 填充由一对坐标、宽度、高度以及两条径向线指定的椭圆定义的饼形区域的内部。 |
| [FillPie](../../system.drawing/graphics/fillpie/#fillpie)(Brush, int, int, int, int, int, int) | 填充由一对坐标、宽度、高度以及两条径向线指定的椭圆定义的饼形区域的内部。 |
| [FillPolygon](../../system.drawing/graphics/fillpolygon/#fillpolygon)(Brush, PointF[]) | 填充由 PointF 结构指定的点数组定义的多边形的内部。 |
| [FillPolygon](../../system.drawing/graphics/fillpolygon/#fillpolygon_2)(Brush, Point[]) | 填充由 Point 结构指定的点数组定义的多边形的内部。 |
| [FillPolygon](../../system.drawing/graphics/fillpolygon/#fillpolygon_1)(Brush, PointF[], FillMode) | 使用指定的填充模式，填充由 PointF 结构指定的点数组定义的多边形的内部。 |
| [FillPolygon](../../system.drawing/graphics/fillpolygon/#fillpolygon_3)(Brush, Point[], FillMode) | 使用指定的填充模式，填充由 Point 结构指定的点数组定义的多边形的内部。 |
| [FillRectangle](../../system.drawing/graphics/fillrectangle/#fillrectangle_1)(Brush, RectangleF) | 填充由 RectangleF 结构指定的矩形的内部。 |
| [FillRectangle](../../system.drawing/graphics/fillrectangle/#fillrectangle)(Brush, float, float, float, float) | 填充由一对坐标、宽度和高度指定的矩形的内部。 |
| [FillRectangles](../../system.drawing/graphics/fillrectangles/#fillrectangles)(Brush, RectangleF[]) | 填充由 RectangleF 结构指定的一系列矩形的内部。 |
| [FillRectangles](../../system.drawing/graphics/fillrectangles/#fillrectangles_1)(Brush, Rectangle[]) | 填充由 Rectangle 结构指定的一系列矩形的内部。 |
| [FillRegion](../../system.drawing/graphics/fillregion/)(Brush, Region) | 填充 Region 的内部。 |
| [Flush](../../system.drawing/graphics/flush/#flush)() | 强制执行所有挂起的图形操作，并立即返回，而不等待操作完成。 |
| [Flush](../../system.drawing/graphics/flush/#flush_1)(FlushIntention) | 根据指定，强制执行所有挂起的图形操作，并在方法等待或不等待的情况下，在操作完成前返回。 |
| [GetHdc](../../system.drawing/graphics/gethdc/)() | 获取与此 Graphics 关联的设备上下文句柄。 |
| [GetNearestColor](../../system.drawing/graphics/getnearestcolor/)(Color) | 获取最接近指定 Color 结构的颜色。 |
| [IntersectClip](../../system.drawing/graphics/intersectclip/#intersectclip)(Rectangle) | 将此 Graphics 的剪裁区域更新为当前剪裁区域与指定 Rectangle 结构的交集。 |
| [IntersectClip](../../system.drawing/graphics/intersectclip/#intersectclip_1)(RectangleF) | 将此 Graphics 的剪裁区域更新为当前剪裁区域与指定 RectangleF 结构的交集。 |
| [IntersectClip](../../system.drawing/graphics/intersectclip/#intersectclip_2)(Region) | 将此 Graphics 的剪裁区域更新为当前剪裁区域与指定 Region 的交集。 |
| [IsVisible](../../system.drawing/graphics/isvisible/#isvisible_4)(Point) | 指示指定的 Point 结构是否包含在此 Graphics 的可见剪裁区域内。 |
| [IsVisible](../../system.drawing/graphics/isvisible/#isvisible_5)(PointF) | 指示指定的 PointF 结构是否包含在此 Graphics 的可见剪裁区域内。 |
| [IsVisible](../../system.drawing/graphics/isvisible/#isvisible_6)(Rectangle) | 指示由 Rectangle 结构指定的矩形是否包含在此 Graphics 的可见剪裁区域内。 |
| [IsVisible](../../system.drawing/graphics/isvisible/#isvisible_7)(RectangleF) | 指示由 RectangleF 结构指定的矩形是否包含在此 Graphics 的可见裁剪区域内。 |
| [IsVisible](../../system.drawing/graphics/isvisible/#isvisible_2)(float, float) | 指示由一对坐标指定的点是否包含在此 Graphics 的可见裁剪区域内。 |
| [IsVisible](../../system.drawing/graphics/isvisible/#isvisible)(int, int) | 指示由一对坐标指定的点是否包含在此 Graphics 的可见裁剪区域内。 |
| [IsVisible](../../system.drawing/graphics/isvisible/#isvisible_3)(float, float, float, float) | 指示由一对坐标、宽度和高度指定的矩形是否包含在此 Graphics 的可见裁剪区域内。 |
| [IsVisible](../../system.drawing/graphics/isvisible/#isvisible_1)(int, int, int, int) | 指示由一对坐标、宽度和高度指定的矩形是否包含在此 Graphics 的可见裁剪区域内。 |
| [MeasureCharacterRanges](../../system.drawing/graphics/measurecharacterranges/)(string, Font, RectangleF, StringFormat) | 获取 Region 对象数组，每个对象界定指定字符串中一段字符位置的范围。 |
| [MeasureString](../../system.drawing/graphics/measurestring/#measurestring)(string, Font) | 测量使用指定 Font 绘制时的指定字符串。 |
| [MeasureString](../../system.drawing/graphics/measurestring/#measurestring_1)(string, Font, int) | 测量使用指定 Font 绘制时的指定字符串。 |
| [MeasureString](../../system.drawing/graphics/measurestring/#measurestring_4)(string, Font, SizeF) | 测量使用指定 Font 绘制时的指定字符串。 |
| [MeasureString](../../system.drawing/graphics/measurestring/#measurestring_2)(string, Font, int, StringFormat) | 测量使用指定 Font 绘制并使用指定 StringFormat 格式化时的指定字符串。 |
| [MeasureString](../../system.drawing/graphics/measurestring/#measurestring_3)(string, Font, PointF, StringFormat) | 测量使用指定 Font 绘制并使用指定 StringFormat 格式化时的指定字符串。 |
| [MeasureString](../../system.drawing/graphics/measurestring/#measurestring_5)(string, Font, SizeF, StringFormat) | 测量使用指定 Font 绘制并使用指定 StringFormat 格式化时的指定字符串。 |
| [MeasureString](../../system.drawing/graphics/measurestring/#measurestring_6)(string, Font, SizeF, StringFormat, out int, out int) | 测量使用指定 Font 绘制并使用指定 StringFormat 格式化时的指定字符串。 |
| [MultiplyTransform](../../system.drawing/graphics/multiplytransform/#multiplytransform)(Matrix) | 将此 Graphics 的世界变换与指定的 Matrix 相乘。 |
| [MultiplyTransform](../../system.drawing/graphics/multiplytransform/#multiplytransform_1)(Matrix, MatrixOrder) | 按照指定顺序将此 Graphics 的世界变换与指定的 Matrix 相乘。 |
| [ReleaseHdc](../../system.drawing/graphics/releasehdc/#releasehdc)() | 释放先前对该 Graphics 调用 GetHdc 方法获得的设备上下文句柄。 |
| [ReleaseHdc](../../system.drawing/graphics/releasehdc/#releasehdc_1)(IntPtr) | 释放先前对该 Graphics 调用 GetHdc 方法获得的设备上下文句柄。 |
| [ResetClip](../../system.drawing/graphics/resetclip/)() | 将此 Graphics 的裁剪区域重置为无限区域。 |
| [ResetTransform](../../system.drawing/graphics/resettransform/)() | 将此 Graphics 的世界变换矩阵重置为单位矩阵。 |
| [Restore](../../system.drawing/graphics/restore/)(GraphicsState) | 将此 `Graphics` 的状态恢复到由 [`GraphicsState`](../../system.drawing.drawing2d/graphicsstate/) 表示的状态。 |
| [RotateTransform](../../system.drawing/graphics/rotatetransform/#rotatetransform)(float) | 将指定的旋转应用于此 Graphics 的变换矩阵。 |
| [RotateTransform](../../system.drawing/graphics/rotatetransform/#rotatetransform_1)(float, MatrixOrder) | 按照指定顺序将指定的旋转应用于此 Graphics 的变换矩阵。 |
| [Save](../../system.drawing/graphics/save/)() | 保存此 `Graphics` 的当前状态，并使用 [`GraphicsState`](../../system.drawing.drawing2d/graphicsstate/) 标识该保存的状态。 |
| [ScaleTransform](../../system.drawing/graphics/scaletransform/#scaletransform)(float, float) | 通过将指定的缩放操作前置到对象的变换矩阵，来将其应用于此 Graphics 的变换矩阵。 |
| [ScaleTransform](../../system.drawing/graphics/scaletransform/#scaletransform_1)(float, float, MatrixOrder) | 按照指定顺序将指定的缩放操作应用于此 Graphics 的变换矩阵。 |
| [SetClip](../../system.drawing/graphics/setclip/#setclip_2)(Graphics) | 将此 `Graphics` 的裁剪区域设置为指定 `Graphics` 的 Clip 属性 |
| [SetClip](../../system.drawing/graphics/setclip/#setclip)(GraphicsPath) | 将此 `Graphics` 的裁剪区域设置为指定的 [`GraphicsPath`](../../system.drawing.drawing2d/graphicspath/) 。 |
| [SetClip](../../system.drawing/graphics/setclip/#setclip_4)(Rectangle) | 将此 `Graphics` 的裁剪区域设置为指定操作的结果，该操作将当前裁剪区域与由 [`Rectangle`](../rectangle/) 结构指定的矩形组合。 |
| [SetClip](../../system.drawing/graphics/setclip/#setclip_6)(RectangleF) | 将此 `Graphics` 的裁剪区域设置为指定操作的结果，该操作将当前裁剪区域与由 [`RectangleF`](../rectanglef/) 结构指定的矩形组合。 |
| [SetClip](../../system.drawing/graphics/setclip/#setclip_3)(Graphics, CombineMode) | 将此 `Graphics` 的裁剪区域设置为指定的组合操作的结果，该操作将当前裁剪区域与指定 `Graphics` 的 Clip 属性组合。 |
| [SetClip](../../system.drawing/graphics/setclip/#setclip_1)(GraphicsPath, CombineMode) | 将此 `Graphics` 的裁剪区域设置为指定操作的结果，该操作将当前裁剪区域与指定的 [`GraphicsPath`](../../system.drawing.drawing2d/graphicspath/) 组合。 |
| [SetClip](../../system.drawing/graphics/setclip/#setclip_5)(Rectangle, CombineMode) | 将此 `Graphics` 的裁剪区域设置为指定操作的结果，该操作将当前裁剪区域与由 [`Rectangle`](../rectangle/) 结构指定的矩形组合。 |
| [SetClip](../../system.drawing/graphics/setclip/#setclip_7)(RectangleF, CombineMode) | 将此 `Graphics` 的裁剪区域设置为指定操作的结果，该操作将当前裁剪区域与由 [`RectangleF`](../rectanglef/) 结构指定的矩形组合。 |
| [SetClip](../../system.drawing/graphics/setclip/#setclip_8)(Region, CombineMode) | 将此 Graphics 的裁剪区域设置为指定操作的结果，该操作将当前裁剪区域与指定的 Region 组合。 |
| [TransformPoints](../../system.drawing/graphics/transformpoints/#transformpoints)(CoordinateSpace, CoordinateSpace, PointF[]) | 使用此 Graphics 的当前世界和页面变换，将点数组从一个坐标空间转换到另一个坐标空间。 |
| [TransformPoints](../../system.drawing/graphics/transformpoints/#transformpoints_1)(CoordinateSpace, CoordinateSpace, Point[]) | 使用此 Graphics 的当前世界和页面变换，将点数组从一个坐标空间转换到另一个坐标空间。 |
| [TranslateClip](../../system.drawing/graphics/translateclip/#translateclip_1)(float, float) | 按指定的水平和垂直方向的量平移此 Graphics 的裁剪区域。 |
| [TranslateClip](../../system.drawing/graphics/translateclip/#translateclip)(int, int) | 按指定的水平和垂直方向的量平移此 Graphics 的裁剪区域。 |
| [TranslateTransform](../../system.drawing/graphics/translatetransform/#translatetransform)(float, float) | 通过在此 Graphics 的变换矩阵前添加指定的平移来更改坐标系的原点。 |
| [TranslateTransform](../../system.drawing/graphics/translatetransform/#translatetransform_1)(float, float, MatrixOrder) | 按照指定顺序将指定的平移应用于此 Graphics 的变换矩阵，以更改坐标系的原点。 |

## 其他成员

| 名称 | 描述 |
| --- | --- |
| delegate [DrawImageAbort](../../system.drawing/graphics.drawimageabort) | 提供一个回调方法，用于决定何时应提前取消执行并停止绘制图像的 [`DrawImage`](./drawimage/) 方法。 |
| delegate [EnumerateMetafileProc](../../system.drawing/graphics.enumeratemetafileproc) | 提供一个回调方法用于 [`EnumerateMetafile`](./enumeratemetafile/) 方法。 |

### 另请参阅

* namespace [System.Drawing](../../system.drawing/)
* assembly [Aspose.Drawing](../../)


