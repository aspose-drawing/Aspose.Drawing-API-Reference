---
title: "类 GraphicsPath"
second_title: "Aspose.Drawing 适用于 .NET API 参考"
description: "System.Drawing.Drawing2D.GraphicsPath 类。表示一系列相连的直线和曲线"
type: docs
weight: 260
url: /zh/net/system.drawing.drawing2d/graphicspath/
---
## GraphicsPath class

表示一系列相连的线段和曲线。

```csharp
public class GraphicsPath : IDisposable
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [GraphicsPath](graphicspath/#constructor)() | 使用 Alternate 的 FillMode 值初始化 GraphicsPath 类的新实例。 |
| [GraphicsPath](graphicspath/#constructor_1)(FillMode) | 使用指定的 FillMode 枚举初始化 `GraphicsPath` 类的新实例。 |
| [GraphicsPath](graphicspath/#constructor_2)(PointF[], byte[]) | 使用指定的 [`PathPointType`](../pathpointtype/) 和 PointF 数组初始化 `GraphicsPath` 类的新实例。 |
| [GraphicsPath](graphicspath/#constructor_4)(Point[], byte[]) | 使用指定的 [`PathPointType`](../pathpointtype/) 和 Point 数组初始化 `GraphicsPath` 类的新实例。 |
| [GraphicsPath](graphicspath/#constructor_3)(PointF[], byte[], FillMode) | 使用指定的 PathPointType 和 PointF 数组以及指定的 FillMode 枚举元素初始化 `GraphicsPath` 类的新实例。 |
| [GraphicsPath](graphicspath/#constructor_5)(Point[], byte[], FillMode) | 使用指定的 PathPointType 和 Point 数组以及指定的 FillMode 枚举元素初始化 `GraphicsPath` 类的新实例。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [FillMode](../../system.drawing.drawing2d/graphicspath/fillmode/) { get; set; } | 获取或设置一个 FillMode 枚举，用于确定此 GraphicsPath 中形状内部的填充方式。 |
| [PathData](../../system.drawing.drawing2d/graphicspath/pathdata/) { get; } | 获取一个封装此 GraphicsPath 的点和类型数组的 PathData。 |
| [PathPoints](../../system.drawing.drawing2d/graphicspath/pathpoints/) { get; } | 获取路径中的点。 |
| [PathTypes](../../system.drawing.drawing2d/graphicspath/pathtypes/) { get; } | 获取 PathPoints 数组中相应点的类型。 |
| [PointCount](../../system.drawing.drawing2d/graphicspath/pointcount/) { get; } | 获取 PathPoints 或 PathTypes 数组中的元素数量。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| [AddArc](../../system.drawing.drawing2d/graphicspath/addarc/#addarc_1)(RectangleF, float, float) | 向当前图形追加一个椭圆弧。 |
| [AddArc](../../system.drawing.drawing2d/graphicspath/addarc/#addarc)(float, float, float, float, float, float) | 向当前图形追加一个椭圆弧。 |
| [AddBezier](../../system.drawing.drawing2d/graphicspath/addbezier/#addbezier_1)(PointF, PointF, PointF, PointF) | 向当前图形添加一个三次 Bézier 曲线。 |
| [AddBezier](../../system.drawing.drawing2d/graphicspath/addbezier/#addbezier)(float, float, float, float, float, float, float, float) | 向当前图形添加一个三次 Bézier 曲线。 |
| [AddBeziers](../../system.drawing.drawing2d/graphicspath/addbeziers/#addbeziers)(PointF[]) | 向当前图形添加一系列相连的三次 Bézier 曲线。 |
| [AddBeziers](../../system.drawing.drawing2d/graphicspath/addbeziers/#addbeziers_1)(Point[]) | 向当前图形添加一系列相连的三次 Bézier 曲线。 |
| [AddClosedCurve](../../system.drawing.drawing2d/graphicspath/addclosedcurve/#addclosedcurve)(PointF[]) | 向此路径添加一个闭合曲线。使用基数样条曲线，因为该曲线会经过数组中的每个点。 |
| [AddClosedCurve](../../system.drawing.drawing2d/graphicspath/addclosedcurve/#addclosedcurve_1)(PointF[], float) | 向此路径添加一个闭合曲线。使用基数样条曲线，因为该曲线会经过数组中的每个点。 |
| [AddCurve](../../system.drawing.drawing2d/graphicspath/addcurve/#addcurve)(PointF[]) | 向当前图形添加一个样条曲线。使用基数样条曲线，因为该曲线会经过数组中的每个点。 |
| [AddCurve](../../system.drawing.drawing2d/graphicspath/addcurve/#addcurve_3)(Point[]) | 向当前图形添加一个样条曲线。使用基数样条曲线，因为该曲线会经过数组中的每个点。 |
| [AddCurve](../../system.drawing.drawing2d/graphicspath/addcurve/#addcurve_2)(PointF[], float) | 向当前图形添加一个样条曲线。 |
| [AddCurve](../../system.drawing.drawing2d/graphicspath/addcurve/#addcurve_1)(PointF[], int, int, float) | 向当前图形添加一个样条曲线。 |
| [AddEllipse](../../system.drawing.drawing2d/graphicspath/addellipse/#addellipse_1)(RectangleF) | 向当前路径添加一个椭圆。 |
| [AddEllipse](../../system.drawing.drawing2d/graphicspath/addellipse/#addellipse)(float, float, float, float) | 向当前路径添加一个椭圆。 |
| [AddLine](../../system.drawing.drawing2d/graphicspath/addline/#addline_1)(PointF, PointF) | 向此 GraphicsPath 追加一条线段。 |
| [AddLine](../../system.drawing.drawing2d/graphicspath/addline/#addline)(float, float, float, float) | 向此 GraphicsPath 追加一条线段。 |
| [AddLines](../../system.drawing.drawing2d/graphicspath/addlines/#addlines)(PointF[]) | 在此 GraphicsPath 的末尾追加一系列相连的线段。 |
| [AddLines](../../system.drawing.drawing2d/graphicspath/addlines/#addlines_1)(Point[]) | 在此 GraphicsPath 的末尾追加一系列相连的线段。 |
| [AddPath](../../system.drawing.drawing2d/graphicspath/addpath/)(GraphicsPath, bool) | 将指定的 GraphicsPath 追加到此路径。 |
| [AddPie](../../system.drawing.drawing2d/graphicspath/addpie/#addpie_1)(Rectangle, float, float) | 向此路径添加饼形的轮廓。 |
| [AddPie](../../system.drawing.drawing2d/graphicspath/addpie/#addpie)(float, float, float, float, float, float) | 向此路径添加饼形的轮廓。 |
| [AddPolygon](../../system.drawing.drawing2d/graphicspath/addpolygon/#addpolygon)(PointF[]) | 向此路径添加多边形。 |
| [AddPolygon](../../system.drawing.drawing2d/graphicspath/addpolygon/#addpolygon_1)(Point[]) | 向此路径添加多边形。 |
| [AddRectangle](../../system.drawing.drawing2d/graphicspath/addrectangle/#addrectangle)(Rectangle) | 向此路径添加矩形。 |
| [AddRectangle](../../system.drawing.drawing2d/graphicspath/addrectangle/#addrectangle_1)(RectangleF) | 向此路径添加矩形。 |
| [AddRectangles](../../system.drawing.drawing2d/graphicspath/addrectangles/#addrectangles)(RectangleF[]) | 向此路径添加一系列矩形。 |
| [AddRectangles](../../system.drawing.drawing2d/graphicspath/addrectangles/#addrectangles_1)(Rectangle[]) | 向此路径添加一系列矩形。 |
| [AddString](../../system.drawing.drawing2d/graphicspath/addstring/#addstring)(string, FontFamily, int, float, Point, StringFormat) | 向此路径添加文本字符串。 |
| [AddString](../../system.drawing.drawing2d/graphicspath/addstring/#addstring_1)(string, FontFamily, int, float, PointF, StringFormat) | 向此路径添加文本字符串。 |
| [AddString](../../system.drawing.drawing2d/graphicspath/addstring/#addstring_2)(string, FontFamily, int, float, Rectangle, StringFormat) | 向此路径添加文本字符串。 |
| [AddString](../../system.drawing.drawing2d/graphicspath/addstring/#addstring_3)(string, FontFamily, int, float, RectangleF, StringFormat) | 向此路径添加文本字符串。 |
| [Clone](../../system.drawing.drawing2d/graphicspath/clone/)() | 创建当前路径对象的副本。 |
| [CloseAllFigures](../../system.drawing.drawing2d/graphicspath/closeallfigures/)() | 关闭此路径中所有未闭合的图形并开始一个新图形。它通过从端点连接一条线到起始点来闭合每个未闭合的图形。 |
| [CloseFigure](../../system.drawing.drawing2d/graphicspath/closefigure/)() | 关闭当前图形并开始一个新图形。如果当前图形包含一系列相连的直线和曲线，方法会通过从端点连接一条线到起始点来闭合环路。 |
| [Dispose](../../system.drawing.drawing2d/graphicspath/dispose/)() | 释放此 GraphicsPath 使用的所有资源。 |
| [Flatten](../../system.drawing.drawing2d/graphicspath/flatten/#flatten)() | 将此路径中的每条曲线转换为一系列相连的线段。 |
| [Flatten](../../system.drawing.drawing2d/graphicspath/flatten/#flatten_1)(Matrix) | 应用指定的变换，然后将此 GraphicsPath 中的每条曲线转换。 |
| [Flatten](../../system.drawing.drawing2d/graphicspath/flatten/#flatten_2)(Matrix, float) | 将此 GraphicsPath 中的每条曲线转换为一系列相连的线段。 |
| [GetBounds](../../system.drawing.drawing2d/graphicspath/getbounds/#getbounds)() | 返回一个包围此 GraphicsPath 的矩形。 |
| [GetBounds](../../system.drawing.drawing2d/graphicspath/getbounds/#getbounds_1)(Matrix) | 当此路径被指定的矩阵变换时，返回一个包围此 GraphicsPath 的矩形。 |
| [GetBounds](../../system.drawing.drawing2d/graphicspath/getbounds/#getbounds_2)(Matrix, Pen) | 当当前路径被指定的矩阵变换并使用指定的 Pen 绘制时，返回一个包围此 GraphicsPath 的矩形。 |
| [GetLastPoint](../../system.drawing.drawing2d/graphicspath/getlastpoint/)() | 获取此 `GraphicsPath` 的 PathPoints 数组中的最后一点。 |
| [IsOutlineVisible](../../system.drawing.drawing2d/graphicspath/isoutlinevisible/)(PointF, Pen) | 指示在使用指定的 Pen 绘制时，指定的点是否位于此 GraphicsPath 的轮廓内部（下方）。 |
| [IsVisible](../../system.drawing.drawing2d/graphicspath/isvisible/#isvisible_4)(Point) | 指示指定的点是否位于此 GraphicsPath 内部。 |
| [IsVisible](../../system.drawing.drawing2d/graphicspath/isvisible/#isvisible_6)(PointF) | 指示指定的点是否位于此 GraphicsPath 内部。 |
| [IsVisible](../../system.drawing.drawing2d/graphicspath/isvisible/#isvisible_2)(float, float) | 指示指定的点是否位于此 GraphicsPath 内部。 |
| [IsVisible](../../system.drawing.drawing2d/graphicspath/isvisible/#isvisible)(int, int) | 指示指定的点是否位于此 GraphicsPath 内部。 |
| [IsVisible](../../system.drawing.drawing2d/graphicspath/isvisible/#isvisible_5)(Point, Graphics) | 指示使用指定的 Graphics 时，指定的点是否位于此 GraphicsPath 内部。 |
| [IsVisible](../../system.drawing.drawing2d/graphicspath/isvisible/#isvisible_7)(PointF, Graphics) | 指示使用指定的 Graphics 时，指定的点是否位于此 GraphicsPath 内部。 |
| [IsVisible](../../system.drawing.drawing2d/graphicspath/isvisible/#isvisible_3)(float, float, Graphics) | 指示使用指定的 Graphics 时，指定的点是否位于此 GraphicsPath 内部。 |
| [IsVisible](../../system.drawing.drawing2d/graphicspath/isvisible/#isvisible_1)(int, int, Graphics) | 指示使用指定的 Graphics 时，指定的点是否位于此 GraphicsPath 内部。 |
| [Reset](../../system.drawing.drawing2d/graphicspath/reset/)() | 清空 [`PathPoints`](./pathpoints/) 和 [`PathTypes`](./pathtypes/) 数组，并将 [`FillMode`](../fillmode/) 设置为 Alternate。 |
| [Reverse](../../system.drawing.drawing2d/graphicspath/reverse/)() | 反转此 `GraphicsPath` 的 [`PathPoints`](./pathpoints/) 数组中的点顺序。 |
| [SetMarkers](../../system.drawing.drawing2d/graphicspath/setmarkers/)() | 在此 `GraphicsPath` 上设置标记。 |
| [StartFigure](../../system.drawing.drawing2d/graphicspath/startfigure/)() | 在不关闭当前图形的情况下开始一个新图形。随后添加到路径的所有点都将添加到此新图形中。 |
| [Transform](../../system.drawing.drawing2d/graphicspath/transform/)(Matrix) | 对该 GraphicsPath 应用变换矩阵。 |
| [Warp](../../system.drawing.drawing2d/graphicspath/warp/#warp)(PointF[], RectangleF) | 对该 `GraphicsPath` 应用由矩形和平行四边形定义的扭曲变换。 |
| [Warp](../../system.drawing.drawing2d/graphicspath/warp/#warp_1)(PointF[], RectangleF, Matrix) | 对该 `GraphicsPath` 应用由矩形和平行四边形定义的扭曲变换。 |
| [Warp](../../system.drawing.drawing2d/graphicspath/warp/#warp_2)(PointF[], RectangleF, Matrix, WarpMode) | 对该 `GraphicsPath` 应用由矩形和平行四边形定义的扭曲变换。 |
| [Warp](../../system.drawing.drawing2d/graphicspath/warp/#warp_3)(PointF[], RectangleF, Matrix, WarpMode, float) | 对该 `GraphicsPath` 应用由矩形和平行四边形定义的扭曲变换。 |
| [Widen](../../system.drawing.drawing2d/graphicspath/widen/#widen)(Pen) | 向路径添加额外的轮廓。 |
| [Widen](../../system.drawing.drawing2d/graphicspath/widen/#widen_1)(Pen, Matrix) | 向 GraphicsPath 添加额外的轮廓。 |
| [Widen](../../system.drawing.drawing2d/graphicspath/widen/#widen_2)(Pen, Matrix, float) | 用在使用指定的 pen 绘制此路径时填充的区域所包围的曲线替换此 GraphicsPath。 |

### 另请参阅

* namespace [System.Drawing.Drawing2D](../../system.drawing.drawing2d/)
* assembly [Aspose.Drawing](../../)


