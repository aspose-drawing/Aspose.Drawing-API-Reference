---
title: "الفئة GraphicsPath"
second_title: "مرجع API لـ Aspose.Drawing لـ .NET"
description: "الفئة Aspose.Drawing.Drawing2D.GraphicsPath. تمثل سلسلة من الخطوط والمنحنيات المتصلة"
type: docs
weight: 230
url: /ar/net/aspose.drawing.drawing2d/graphicspath/
---
## GraphicsPath class

يمثل سلسلة من الخطوط والمنحنيات المتصلة.

```csharp
public class GraphicsPath : IDisposable
```

## المنشئات

| الاسم | الوصف |
| --- | --- |
| [GraphicsPath](graphicspath/#constructor)() | يُنشئ مثيلاً جديدًا للفئة GraphicsPath مع قيمة FillMode من Alternate. |
| [GraphicsPath](graphicspath/#constructor_1)(FillMode) | يُنشئ مثيلاً جديدًا للفئة `GraphicsPath` مع تعداد FillMode المحدد. |
| [GraphicsPath](graphicspath/#constructor_2)(PointF[], byte[]) | يُنشئ مثيلاً جديدًا للفئة `GraphicsPath` مع [`PathPointType`](../pathpointtype/) المحدد ومصفوفات PointF. |
| [GraphicsPath](graphicspath/#constructor_4)(Point[], byte[]) | يُنشئ مثيلاً جديدًا للفئة `GraphicsPath` مع [`PathPointType`](../pathpointtype/) المحدد ومصفوفات Point. |
| [GraphicsPath](graphicspath/#constructor_3)(PointF[], byte[], FillMode) | يُنشئ مثيلاً جديدًا للفئة `GraphicsPath` مع PathPointType المحدد ومصفوفات PointF ومع عنصر تعداد FillMode المحدد.. |
| [GraphicsPath](graphicspath/#constructor_5)(Point[], byte[], FillMode) | يُنشئ مثيلاً جديدًا للفئة `GraphicsPath` مع PathPointType المحدد ومصفوفات Point ومع عنصر تعداد FillMode المحدد.. |

## الخصائص

| الاسم | الوصف |
| --- | --- |
| [FillMode](../../aspose.drawing.drawing2d/graphicspath/fillmode/) { get; set; } | يسترجع أو يعيّن تعداد FillMode الذي يحدد كيفية ملء داخل الأشكال في هذا GraphicsPath. |
| [PathData](../../aspose.drawing.drawing2d/graphicspath/pathdata/) { get; } | يسترجع PathData الذي يضم مصفوفات من النقاط والأنواع لهذا GraphicsPath |
| [PathPoints](../../aspose.drawing.drawing2d/graphicspath/pathpoints/) { get; } | يسترجع النقاط في المسار. |
| [PathTypes](../../aspose.drawing.drawing2d/graphicspath/pathtypes/) { get; } | يسترجع أنواع النقاط المقابلة في مصفوفة PathPoints. |
| [PointCount](../../aspose.drawing.drawing2d/graphicspath/pointcount/) { get; } | يسترجع عدد العناصر في مصفوفة PathPoints أو مصفوفة PathTypes. |

## الطرق

| الاسم | الوصف |
| --- | --- |
| [AddArc](../../aspose.drawing.drawing2d/graphicspath/addarc/#addarc)(RectangleF, float, float) | يضيف قوسًا إهليلجيًا إلى الشكل الحالي. |
| [AddArc](../../aspose.drawing.drawing2d/graphicspath/addarc/#addarc_1)(float, float, float, float, float, float) | يضيف قوسًا إهليلجيًا إلى الشكل الحالي. |
| [AddBezier](../../aspose.drawing.drawing2d/graphicspath/addbezier/#addbezier)(PointF, PointF, PointF, PointF) | يضيف منحنى بيزير مكعب إلى الشكل الحالي. |
| [AddBezier](../../aspose.drawing.drawing2d/graphicspath/addbezier/#addbezier_1)(float, float, float, float, float, float, float, float) | يضيف منحنى بيزير مكعب إلى الشكل الحالي. |
| [AddBeziers](../../aspose.drawing.drawing2d/graphicspath/addbeziers/#addbeziers)(PointF[]) | يضيف تسلسلًا من منحنيات بيزير مكعبة متصلة إلى الشكل الحالي. |
| [AddBeziers](../../aspose.drawing.drawing2d/graphicspath/addbeziers/#addbeziers_1)(Point[]) | يضيف تسلسلًا من منحنيات بيزير مكعبة متصلة إلى الشكل الحالي. |
| [AddClosedCurve](../../aspose.drawing.drawing2d/graphicspath/addclosedcurve/#addclosedcurve)(PointF[]) | يضيف منحنى مغلق إلى هذا المسار. يُستخدم منحنى سبلين كاردينال لأن المنحنى يمر عبر كل نقطة في المصفوفة. |
| [AddClosedCurve](../../aspose.drawing.drawing2d/graphicspath/addclosedcurve/#addclosedcurve_1)(PointF[], float) | يضيف منحنى مغلق إلى هذا المسار. يُستخدم منحنى سبلين كاردينال لأن المنحنى يمر عبر كل نقطة في المصفوفة. |
| [AddCurve](../../aspose.drawing.drawing2d/graphicspath/addcurve/#addcurve)(PointF[]) | يضيف منحنى سبلين إلى الشكل الحالي. يُستخدم منحنى سبلين كاردينال لأن المنحنى يمر عبر كل نقطة في المصفوفة. |
| [AddCurve](../../aspose.drawing.drawing2d/graphicspath/addcurve/#addcurve_3)(Point[]) | يضيف منحنى سبلين إلى الشكل الحالي. يُستخدم منحنى سبلين كاردينال لأن المنحنى يمر عبر كل نقطة في المصفوفة. |
| [AddCurve](../../aspose.drawing.drawing2d/graphicspath/addcurve/#addcurve_2)(PointF[], float) | يضيف منحنى سبلين إلى الشكل الحالي. |
| [AddCurve](../../aspose.drawing.drawing2d/graphicspath/addcurve/#addcurve_1)(PointF[], int, int, float) | يضيف منحنى سبلين إلى الشكل الحالي. |
| [AddEllipse](../../aspose.drawing.drawing2d/graphicspath/addellipse/#addellipse)(RectangleF) | يضيف بيضاويًا إلى المسار الحالي. |
| [AddEllipse](../../aspose.drawing.drawing2d/graphicspath/addellipse/#addellipse_1)(float, float, float, float) | يضيف بيضاويًا إلى المسار الحالي. |
| [AddLine](../../aspose.drawing.drawing2d/graphicspath/addline/#addline)(PointF, PointF) | يضيف مقطع خط إلى هذا `GraphicsPath`. |
| [AddLine](../../aspose.drawing.drawing2d/graphicspath/addline/#addline_1)(float, float, float, float) | يضيف مقطع خط إلى هذا `GraphicsPath`. |
| [AddLines](../../aspose.drawing.drawing2d/graphicspath/addlines/#addlines)(PointF[]) | يضيف سلسلة من مقاطع الخط المتصلة إلى نهاية هذا `GraphicsPath`. |
| [AddLines](../../aspose.drawing.drawing2d/graphicspath/addlines/#addlines_1)(Point[]) | يضيف سلسلة من مقاطع الخط المتصلة إلى نهاية هذا `GraphicsPath`. |
| [AddPath](../../aspose.drawing.drawing2d/graphicspath/addpath/)(GraphicsPath, bool) | يضيف `GraphicsPath` المحدد إلى هذا المسار. |
| [AddPie](../../aspose.drawing.drawing2d/graphicspath/addpie/#addpie)(Rectangle, float, float) | يضيف حدود شكل فطيرة إلى هذا المسار. |
| [AddPie](../../aspose.drawing.drawing2d/graphicspath/addpie/#addpie_1)(float, float, float, float, float, float) | يضيف حدود شكل فطيرة إلى هذا المسار. |
| [AddPolygon](../../aspose.drawing.drawing2d/graphicspath/addpolygon/#addpolygon)(PointF[]) | يضيف مضلعًا إلى هذا المسار. |
| [AddPolygon](../../aspose.drawing.drawing2d/graphicspath/addpolygon/#addpolygon_1)(Point[]) | يضيف مضلعًا إلى هذا المسار. |
| [AddRectangle](../../aspose.drawing.drawing2d/graphicspath/addrectangle/#addrectangle)(Rectangle) | يضيف مستطيلًا إلى هذا المسار. |
| [AddRectangle](../../aspose.drawing.drawing2d/graphicspath/addrectangle/#addrectangle_1)(RectangleF) | يضيف مستطيلًا إلى هذا المسار. |
| [AddRectangles](../../aspose.drawing.drawing2d/graphicspath/addrectangles/#addrectangles)(RectangleF[]) | يضيف سلسلة من المستطيلات إلى هذا المسار. |
| [AddRectangles](../../aspose.drawing.drawing2d/graphicspath/addrectangles/#addrectangles_1)(Rectangle[]) | يضيف سلسلة من المستطيلات إلى هذا المسار. |
| [AddString](../../aspose.drawing.drawing2d/graphicspath/addstring/#addstring)(string, FontFamily, int, float, Point, StringFormat) | يضيف سلسلة نصية إلى هذا المسار. |
| [AddString](../../aspose.drawing.drawing2d/graphicspath/addstring/#addstring_1)(string, FontFamily, int, float, PointF, StringFormat) | يضيف سلسلة نصية إلى هذا المسار. |
| [AddString](../../aspose.drawing.drawing2d/graphicspath/addstring/#addstring_2)(string, FontFamily, int, float, Rectangle, StringFormat) | يضيف سلسلة نصية إلى هذا المسار. |
| [AddString](../../aspose.drawing.drawing2d/graphicspath/addstring/#addstring_3)(string, FontFamily, int, float, RectangleF, StringFormat) | يضيف سلسلة نصية إلى هذا المسار. |
| [Clone](../../aspose.drawing.drawing2d/graphicspath/clone/)() | إنشاء نسخة من كائن المسار الحالي. |
| [CloseAllFigures](../../aspose.drawing.drawing2d/graphicspath/closeallfigures/)() | يغلق جميع الأشكال المفتوحة في هذا المسار ويبدأ شكلًا جديدًا. يغلق كل شكل مفتوح بربط خط من نقطته النهائية إلى نقطته البداية. |
| [CloseFigure](../../aspose.drawing.drawing2d/graphicspath/closefigure/)() | يغلق الشكل الحالي ويبدأ شكلًا جديدًا. إذا كان الشكل الحالي يحتوي على سلسلة من الخطوط والمنحنيات المتصلة، فإن الطريقة تغلق الحلقة بربط خط من النقطة النهائية إلى النقطة البداية. |
| [Dispose](../../aspose.drawing.drawing2d/graphicspath/dispose/)() | يطلق جميع الموارد المستخدمة بواسطة هذا `GraphicsPath`. |
| [Flatten](../../aspose.drawing.drawing2d/graphicspath/flatten/#flatten)() | يحوّل كل منحنى في هذا المسار إلى سلسلة من مقاطع الخط المتصلة. |
| [Flatten](../../aspose.drawing.drawing2d/graphicspath/flatten/#flatten_1)(Matrix) | يطبق التحويل المحدد ثم يحوّل كل منحنى في هذا `GraphicsPath`. |
| [Flatten](../../aspose.drawing.drawing2d/graphicspath/flatten/#flatten_2)(Matrix, float) | يحوّل كل منحنى في هذا `GraphicsPath` إلى سلسلة من مقاطع الخط المتصلة. |
| [GetBounds](../../aspose.drawing.drawing2d/graphicspath/getbounds/#getbounds)() | يرجع مستطيلًا يحد هذا `GraphicsPath`. |
| [GetBounds](../../aspose.drawing.drawing2d/graphicspath/getbounds/#getbounds_1)(Matrix) | يرجع مستطيلًا يحد هذا `GraphicsPath` عندما يتم تحويل هذا المسار بالمصفوفة المحددة `Matrix`. |
| [GetBounds](../../aspose.drawing.drawing2d/graphicspath/getbounds/#getbounds_2)(Matrix, Pen) | يرجع مستطيلًا يحد هذا `GraphicsPath` عندما يتم تحويل المسار الحالي بالمصفوفة المحددة `Matrix` ورسمه بالقلم المحدد `Pen`. |
| [GetLastPoint](../../aspose.drawing.drawing2d/graphicspath/getlastpoint/)() | يحصل على النقطة الأخيرة في مصفوفة `PathPoints` لهذا `GraphicsPath`. |
| [IsOutlineVisible](../../aspose.drawing.drawing2d/graphicspath/isoutlinevisible/)(PointF, Pen) | يشير إلى ما إذا كانت النقطة المحددة موجودة داخل (تحت) حدود هذا `GraphicsPath` عند رسمه بالقلم المحدد `Pen`. |
| [IsVisible](../../aspose.drawing.drawing2d/graphicspath/isvisible/#isvisible)(Point) | يشير إلى ما إذا كانت النقطة المحددة موجودة داخل هذا `GraphicsPath`. |
| [IsVisible](../../aspose.drawing.drawing2d/graphicspath/isvisible/#isvisible_2)(PointF) | يشير إلى ما إذا كانت النقطة المحددة موجودة داخل هذا `GraphicsPath`. |
| [IsVisible](../../aspose.drawing.drawing2d/graphicspath/isvisible/#isvisible_6)(float, float) | يشير إلى ما إذا كانت النقطة المحددة موجودة داخل هذا `GraphicsPath`. |
| [IsVisible](../../aspose.drawing.drawing2d/graphicspath/isvisible/#isvisible_4)(int, int) | يشير إلى ما إذا كانت النقطة المحددة موجودة داخل هذا `GraphicsPath`. |
| [IsVisible](../../aspose.drawing.drawing2d/graphicspath/isvisible/#isvisible_1)(Point, Graphics) | يشير إلى ما إذا كانت النقطة المحددة موجودة داخل هذا `GraphicsPath` باستخدام `Graphics` المحدد. |
| [IsVisible](../../aspose.drawing.drawing2d/graphicspath/isvisible/#isvisible_3)(PointF, Graphics) | يشير إلى ما إذا كانت النقطة المحددة موجودة داخل هذا `GraphicsPath` باستخدام `Graphics` المحدد. |
| [IsVisible](../../aspose.drawing.drawing2d/graphicspath/isvisible/#isvisible_7)(float, float, Graphics) | يشير إلى ما إذا كانت النقطة المحددة موجودة داخل هذا `GraphicsPath` باستخدام `Graphics` المحدد. |
| [IsVisible](../../aspose.drawing.drawing2d/graphicspath/isvisible/#isvisible_5)(int, int, Graphics) | يشير إلى ما إذا كانت النقطة المحددة موجودة داخل هذا `GraphicsPath` باستخدام `Graphics` المحدد. |
| [Reset](../../aspose.drawing.drawing2d/graphicspath/reset/)() | يفرغ مصفوفات [`PathPoints`](./pathpoints/) و[`PathTypes`](./pathtypes/) ويضبط [`FillMode`](../fillmode/) إلى Alternate. |
| [Reverse](../../aspose.drawing.drawing2d/graphicspath/reverse/)() | يعكس ترتيب النقاط في مصفوفة [`PathPoints`](./pathpoints/) لهذا `GraphicsPath`. |
| [SetMarkers](../../aspose.drawing.drawing2d/graphicspath/setmarkers/)() | يضع علامة على هذا `GraphicsPath`. |
| [StartFigure](../../aspose.drawing.drawing2d/graphicspath/startfigure/)() | يبدأ شكلاً جديدًا دون إغلاق الشكل الحالي. تُضاف جميع النقاط اللاحقة إلى المسار إلى هذا الشكل الجديد. |
| [Transform](../../aspose.drawing.drawing2d/graphicspath/transform/)(Matrix) | يطبق مصفوفة تحويل على هذا GraphicsPath. |
| [Warp](../../aspose.drawing.drawing2d/graphicspath/warp/#warp)(PointF[], RectangleF) | يطبق تحويل تشويه، يُعرّف بواسطة مستطيل ومتوازي أضلاع، على هذا `GraphicsPath`. |
| [Warp](../../aspose.drawing.drawing2d/graphicspath/warp/#warp_1)(PointF[], RectangleF, Matrix) | يطبق تحويل تشويه، يُعرّف بواسطة مستطيل ومتوازي أضلاع، على هذا `GraphicsPath`. |
| [Warp](../../aspose.drawing.drawing2d/graphicspath/warp/#warp_2)(PointF[], RectangleF, Matrix, WarpMode) | يطبق تحويل تشويه، يُعرّف بواسطة مستطيل ومتوازي أضلاع، على هذا `GraphicsPath`. |
| [Warp](../../aspose.drawing.drawing2d/graphicspath/warp/#warp_3)(PointF[], RectangleF, Matrix, WarpMode, float) | يطبق تحويل تشويه، يُعرّف بواسطة مستطيل ومتوازي أضلاع، على هذا `GraphicsPath`. |
| [Widen](../../aspose.drawing.drawing2d/graphicspath/widen/#widen)(Pen) | يضيف مخططًا إضافيًا إلى المسار. |
| [Widen](../../aspose.drawing.drawing2d/graphicspath/widen/#widen_1)(Pen, Matrix) | يضيف مخططًا إضافيًا إلى GraphicsPath. |
| [Widen](../../aspose.drawing.drawing2d/graphicspath/widen/#widen_2)(Pen, Matrix, float) | يستبدل هذا GraphicsPath بمنحنيات تحيط بالمنطقة التي تُملأ عندما يُرسم هذا المسار بالقلم المحدد. |

### انظر أيضًا

* namespace [Aspose.Drawing.Drawing2D](../../aspose.drawing.drawing2d/)
* assembly [Aspose.Drawing.Common](../../)


