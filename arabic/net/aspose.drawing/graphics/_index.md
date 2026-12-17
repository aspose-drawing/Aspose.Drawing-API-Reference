---
title: "فئة Graphics"
second_title: "مرجع API لـ Aspose.Drawing لـ .NET"
description: "فئة Aspose.Drawing.Graphics. تغلف سطح الرسم"
type: docs
weight: 500
url: /ar/net/aspose.drawing/graphics/
---
## Graphics class

يغلف سطح الرسم.

```csharp
public class Graphics : IDisposable
```

## الخصائص

| الاسم | الوصف |
| --- | --- |
| [Clip](../../aspose.drawing/graphics/clip/) { get; set; } | يحصل أو يعيّن منطقة (Region) تحدّ حدود منطقة الرسم لهذه Graphics. |
| [ClipBounds](../../aspose.drawing/graphics/clipbounds/) { get; } | يحصل على بنية [`RectangleF`](../rectanglef/) التي تحدّد منطقة القص لهذه `Graphics`. |
| [CompositingMode](../../aspose.drawing/graphics/compositingmode/) { get; set; } | يحصل أو يعيّن قيمة تحدد كيفية رسم الصور المركبة إلى هذه Graphics. |
| [CompositingQuality](../../aspose.drawing/graphics/compositingquality/) { get; set; } | يحصل أو يعيّن جودة العرض للصور المركبة المرسومة إلى هذه Graphics. |
| [DpiX](../../aspose.drawing/graphics/dpix/) { get; } | يحصل على الدقة الأفقية لهذا Graphics. |
| [DpiY](../../aspose.drawing/graphics/dpiy/) { get; } | يحصل على الدقة العمودية لهذا Graphics. |
| [InterpolationMode](../../aspose.drawing/graphics/interpolationmode/) { get; set; } | يحصل أو يضبط وضع الاستيفاء المرتبط بهذا Graphics. |
| [IsClipEmpty](../../aspose.drawing/graphics/isclipempty/) { get; } | يحصل على قيمة تشير إلى ما إذا كانت منطقة القص لهذا Graphics فارغة. |
| [IsVisibleClipEmpty](../../aspose.drawing/graphics/isvisibleclipempty/) { get; } | يحصل على قيمة تشير إلى ما إذا كانت منطقة القص المرئية لهذا Graphics فارغة. |
| [PageScale](../../aspose.drawing/graphics/pagescale/) { get; set; } | يحصل أو يضبط مقياس التحويل بين وحدات العالم ووحدات الصفحة لهذا Graphics. |
| [PageUnit](../../aspose.drawing/graphics/pageunit/) { get; set; } | يحصل أو يضبط وحدة القياس المستخدمة لإحداثيات الصفحة في هذا Graphics. |
| [PixelOffsetMode](../../aspose.drawing/graphics/pixeloffsetmode/) { get; set; } | يحصل أو يضبط قيمة تحدد كيفية إزاحة البكسلات أثناء عرض هذا Graphics. |
| [RenderingOrigin](../../aspose.drawing/graphics/renderingorigin/) { get; set; } | يحصل أو يضبط أصل العرض لهذا Graphics للتدرج اللوني وللفُرش المتقاطع. |
| [SmoothingMode](../../aspose.drawing/graphics/smoothingmode/) { get; set; } | يحصل أو يضبط جودة العرض لهذا Graphics. |
| [TextContrast](../../aspose.drawing/graphics/textcontrast/) { get; set; } | يحصل أو يضبط قيمة تصحيح جاما لعرض النص. |
| [TextRenderingHint](../../aspose.drawing/graphics/textrenderinghint/) { get; set; } | يحصل أو يضبط وضع العرض للنص المرتبط بهذا Graphics. |
| [Transform](../../aspose.drawing/graphics/transform/) { get; set; } | يحصل أو يضبط نسخة من التحويل الهندسي العالمي لهذا Graphics. |
| [VisibleClipBounds](../../aspose.drawing/graphics/visibleclipbounds/) { get; } | يحصل على المستطيل المحيط بمنطقة القص المرئية لهذا Graphics. |

## الطرق

| الاسم | الوصف |
| --- | --- |
| static [FromHwnd](../../aspose.drawing/graphics/fromhwnd/)(IntPtr) | ينشئ Graphics جديدًا من المقبض المحدد للنافذة. |
| static [FromImage](../../aspose.drawing/graphics/fromimage/)(Image) | ينشئ Graphics جديدًا من الصورة المحددة. |
| [AddMetafileComment](../../aspose.drawing/graphics/addmetafilecomment/)(byte[]) | يضيف تعليقًا إلى ملف Metafile الحالي. |
| [BeginContainer](../../aspose.drawing/graphics/begincontainer/#begincontainer)() | يحفظ حاوية رسومات بالحالة الحالية لهذا Graphics ويفتح ويستخدم حاوية رسومات جديدة. |
| [BeginContainer](../../aspose.drawing/graphics/begincontainer/#begincontainer_1)(Rectangle, Rectangle, GraphicsUnit) | يحفظ حاوية رسومات بالحالة الحالية لهذا Graphics ويفتح ويستخدم حاوية رسومات جديدة مع التحويل المقياسي المحدد. |
| [BeginContainer](../../aspose.drawing/graphics/begincontainer/#begincontainer_2)(RectangleF, RectangleF, GraphicsUnit) | يحفظ حاوية رسومات بالحالة الحالية لهذا Graphics ويفتح ويستخدم حاوية رسومات جديدة مع التحويل المقياسي المحدد. |
| [Clear](../../aspose.drawing/graphics/clear/)(Color) | يمسح سطح الرسم بالكامل ويملأه بلون الخلفية المحدد. |
| [CopyFromScreen](../../aspose.drawing/graphics/copyfromscreen/#copyfromscreen)(Point, Point, Size) | يؤدي نقل كتلة بت من بيانات اللون، المقابلة لمستطيل من البكسلات، من الشاشة إلى سطح رسم الـGraphics. |
| [CopyFromScreen](../../aspose.drawing/graphics/copyfromscreen/#copyfromscreen_1)(Point, Point, Size, CopyPixelOperation) | يؤدي نقل كتلة بت من بيانات اللون، المقابلة لمستطيل من البكسلات، من الشاشة إلى سطح رسم الـGraphics. |
| [CopyFromScreen](../../aspose.drawing/graphics/copyfromscreen/#copyfromscreen_2)(int, int, int, int, Size, CopyPixelOperation) | يؤدي نقل كتلة بت لبيانات اللون، المقابلة لمستطيل من البكسلات، من الشاشة إلى سطح رسم الـGraphics. |
| [Dispose](../../aspose.drawing/graphics/dispose/)() | يطلق جميع الموارد المستخدمة من قبل هذا Graphics. |
| [DrawArc](../../aspose.drawing/graphics/drawarc/#drawarc)(Pen, RectangleF, float, float) | يرسم قوسًا يمثل جزءًا من إهليلج محدد بواسطة بنية RectangleF. |
| [DrawArc](../../aspose.drawing/graphics/drawarc/#drawarc_1)(Pen, float, float, float, float, float, float) | يرسم قوسًا يمثل جزءًا من إهليلج محدد بواسطة زوج من الإحداثيات وعرض وارتفاع. |
| [DrawBezier](../../aspose.drawing/graphics/drawbezier/#drawbezier)(Pen, PointF, PointF, PointF, PointF) | يرسم منحنى بيزيه معرف بأربع هياكل PointF. |
| [DrawBezier](../../aspose.drawing/graphics/drawbezier/#drawbezier_1)(Pen, float, float, float, float, float, float, float, float) | يرسم منحنى بيزيه معرف بأربع أزواج مرتبة من الإحداثيات تمثل نقاطًا. |
| [DrawBeziers](../../aspose.drawing/graphics/drawbeziers/#drawbeziers)(Pen, PointF[]) | يرسم سلسلة من منحنيات بيزيه من مصفوفة من هياكل Point. |
| [DrawBeziers](../../aspose.drawing/graphics/drawbeziers/#drawbeziers_1)(Pen, Point[]) | يرسم سلسلة من منحنيات بيزيه من مصفوفة من هياكل PointF. |
| [DrawClosedCurve](../../aspose.drawing/graphics/drawclosedcurve/#drawclosedcurve)(Pen, PointF[]) | يرسم منحنى كاردينال مغلق معرف بمصفوفة من هياكل PointF. |
| [DrawClosedCurve](../../aspose.drawing/graphics/drawclosedcurve/#drawclosedcurve_2)(Pen, Point[]) | يرسم منحنى كاردينال مغلق معرف بمصفوفة من هياكل Point. |
| [DrawClosedCurve](../../aspose.drawing/graphics/drawclosedcurve/#drawclosedcurve_1)(Pen, PointF[], float, FillMode) | يرسم منحنى كاردينال مغلق معرف بمصفوفة من هياكل PointF باستخدام توتر محدد. |
| [DrawClosedCurve](../../aspose.drawing/graphics/drawclosedcurve/#drawclosedcurve_3)(Pen, Point[], float, FillMode) | يرسم منحنى كاردينال مغلق معرف بمصفوفة من هياكل Point باستخدام توتر محدد. |
| [DrawCurve](../../aspose.drawing/graphics/drawcurve/#drawcurve)(Pen, PointF[]) | يرسم منحنى كاردينال عبر مصفوفة محددة من هياكل PointF. |
| [DrawCurve](../../aspose.drawing/graphics/drawcurve/#drawcurve_4)(Pen, Point[]) | يرسم منحنى كاردينال عبر مصفوفة محددة من هياكل Point. |
| [DrawCurve](../../aspose.drawing/graphics/drawcurve/#drawcurve_3)(Pen, PointF[], float) | يرسم منحنى كاردينال عبر مصفوفة محددة من هياكل PointF باستخدام توتر محدد. |
| [DrawCurve](../../aspose.drawing/graphics/drawcurve/#drawcurve_6)(Pen, Point[], float) | يرسم منحنى كاردينال عبر مصفوفة محددة من هياكل Point باستخدام توتر محدد. |
| [DrawCurve](../../aspose.drawing/graphics/drawcurve/#drawcurve_1)(Pen, PointF[], int, int) | يرسم منحنى كاردينال عبر مصفوفة محددة من هياكل PointF باستخدام توتر محدد. يبدأ الرسم مع إزاحة عن بداية المصفوفة. |
| [DrawCurve](../../aspose.drawing/graphics/drawcurve/#drawcurve_2)(Pen, PointF[], int, int, float) | يرسم منحنى كاردينال عبر مصفوفة محددة من هياكل PointF باستخدام توتر محدد. يبدأ الرسم مع إزاحة عن بداية المصفوفة. |
| [DrawCurve](../../aspose.drawing/graphics/drawcurve/#drawcurve_5)(Pen, Point[], int, int, float) | يرسم منحنى كاردينال عبر مصفوفة محددة من هياكل Point باستخدام توتر محدد. يبدأ الرسم مع إزاحة عن بداية المصفوفة. |
| [DrawEllipse](../../aspose.drawing/graphics/drawellipse/#drawellipse)(Pen, RectangleF) | يرسم إهليلجًا معرفًا بمستطيل محيط من نوع RectangleF. |
| [DrawEllipse](../../aspose.drawing/graphics/drawellipse/#drawellipse_1)(Pen, float, float, float, float) | يرسم إهليلجًا معرفًا بمستطيل محيط محدد بأزواج من الإحداثيات، والارتفاع، والعرض. |
| [DrawIcon](../../aspose.drawing/graphics/drawicon/#drawicon)(Icon, Rectangle) | يرسم الصورة الممثلة بالأيقونة المحددة داخل المنطقة المحددة بهيكل Rectangle. |
| [DrawIcon](../../aspose.drawing/graphics/drawicon/#drawicon_1)(Icon, int, int) | يرسم الصورة الممثلة بالأيقونة المحددة عند الإحداثيات المحددة. |
| [DrawIconUnstretched](../../aspose.drawing/graphics/drawiconunstretched/)(Icon, Rectangle) | يرسم الصورة الممثلة بالأيقونة المحددة دون تحجيم الصورة. |
| [DrawImage](../../aspose.drawing/graphics/drawimage/#drawimage)(Image, Point) | يرسم الصورة المحددة، باستخدام حجمها الفيزيائي الأصلي، في الموقع المحدد. |
| [DrawImage](../../aspose.drawing/graphics/drawimage/#drawimage_1)(Image, PointF) | يرسم الصورة المحددة، باستخدام حجمها الفيزيائي الأصلي، في الموقع المحدد. |
| [DrawImage](../../aspose.drawing/graphics/drawimage/#drawimage_2)(Image, PointF[]) | يرسم الصورة المحددة في الموقع المحدد وبالشكل والحجم المحددين. |
| [DrawImage](../../aspose.drawing/graphics/drawimage/#drawimage_5)(Image, Point[]) | يرسم الصورة المحددة Е:Image في الموقع المحدد وبالشكل والحجم المحددين. |
| [DrawImage](../../aspose.drawing/graphics/drawimage/#drawimage_8)(Image, Rectangle) | يرسم الصورة المحددة في الموقع المحدد وبالحجم المحدد. |
| [DrawImage](../../aspose.drawing/graphics/drawimage/#drawimage_14)(Image, RectangleF) | يرسم الصورة المحددة في الموقع المحدد وبالحجم المحدد. |
| [DrawImage](../../aspose.drawing/graphics/drawimage/#drawimage_19)(Image, float, float) | يرسم الصورة المحددة، باستخدام حجمها الفيزيائي الأصلي، في الموقع المحدد. |
| [DrawImage](../../aspose.drawing/graphics/drawimage/#drawimage_16)(Image, int, int) | يرسم الصورة المحددة، باستخدام حجمها الفيزيائي الأصلي، في الموقع المحدد بأزواج الإحداثيات. |
| [DrawImage](../../aspose.drawing/graphics/drawimage/#drawimage_3)(Image, PointF[], RectangleF, GraphicsUnit) | يرسم الجزء المحدد من الصورة المحددة في الموقع المحدد وبالحجم المحدد. |
| [DrawImage](../../aspose.drawing/graphics/drawimage/#drawimage_6)(Image, Point[], Rectangle, GraphicsUnit) | يرسم الجزء المحدد من الصورة المحددة في الموقع المحدد وبالحجم المحدد. |
| [DrawImage](../../aspose.drawing/graphics/drawimage/#drawimage_9)(Image, Rectangle, Rectangle, GraphicsUnit) | يرسم الجزء المحدد من الصورة المحددة في الموقع المحدد وبالحجم المحدد. |
| [DrawImage](../../aspose.drawing/graphics/drawimage/#drawimage_15)(Image, RectangleF, RectangleF, GraphicsUnit) | يرسم الجزء المحدد من الصورة المحددة في الموقع المحدد وبالحجم المحدد. |
| [DrawImage](../../aspose.drawing/graphics/drawimage/#drawimage_21)(Image, float, float, float, float) | يرسم الـImage المحدد، باستخدام حجمه الفعلي الأصلي، في الموقع المحدد وبالحجم المحدد. |
| [DrawImage](../../aspose.drawing/graphics/drawimage/#drawimage_20)(Image, float, float, RectangleF, GraphicsUnit) | يرسم جزءًا من صورة في موقع محدد. |
| [DrawImage](../../aspose.drawing/graphics/drawimage/#drawimage_18)(Image, int, int, int, int) | يرسم الصورة المحددة في الموقع المحدد وبالحجم المحدد. |
| [DrawImage](../../aspose.drawing/graphics/drawimage/#drawimage_17)(Image, int, int, Rectangle, GraphicsUnit) | يرسم جزءًا من صورة في موقع محدد. |
| [DrawImage](../../aspose.drawing/graphics/drawimage/#drawimage_4)(Image, PointF[], RectangleF, GraphicsUnit, ImageAttributes) | يرسم الجزء المحدد من الصورة المحددة في الموقع المحدد وبالحجم المحدد. |
| [DrawImage](../../aspose.drawing/graphics/drawimage/#drawimage_7)(Image, Point[], Rectangle, GraphicsUnit, ImageAttributes) | يرسم الجزء المحدد من الصورة المحددة في الموقع المحدد وبالحجم المحدد. |
| [DrawImage](../../aspose.drawing/graphics/drawimage/#drawimage_12)(Image, Rectangle, float, float, float, float, GraphicsUnit) | يرسم الجزء المحدد من الصورة المحددة في الموقع المحدد وبالحجم المحدد. |
| [DrawImage](../../aspose.drawing/graphics/drawimage/#drawimage_10)(Image, Rectangle, int, int, int, int, GraphicsUnit) | يرسم الجزء المحدد من الصورة المحددة في الموقع المحدد وبالحجم المحدد. |
| [DrawImage](../../aspose.drawing/graphics/drawimage/#drawimage_13)(Image, Rectangle, float, float, float, float, GraphicsUnit, ImageAttributes) | يرسم الجزء المحدد من الصورة المحددة في الموقع المحدد وبالحجم المحدد. |
| [DrawImage](../../aspose.drawing/graphics/drawimage/#drawimage_11)(Image, Rectangle, int, int, int, int, GraphicsUnit, ImageAttributes) | يرسم الجزء المحدد من الصورة المحددة في الموقع المحدد وبالحجم المحدد. |
| [DrawImageUnscaled](../../aspose.drawing/graphics/drawimageunscaled/#drawimageunscaled)(Image, Point) | يرسم صورة محددة باستخدام حجمها الفعلي الأصلي في موقع محدد. |
| [DrawImageUnscaled](../../aspose.drawing/graphics/drawimageunscaled/#drawimageunscaled_1)(Image, Rectangle) | يرسم صورة محددة باستخدام حجمها الفعلي الأصلي في موقع محدد. |
| [DrawImageUnscaled](../../aspose.drawing/graphics/drawimageunscaled/#drawimageunscaled_2)(Image, int, int) | يرسم الصورة المحددة باستخدام حجمها الفعلي الأصلي في الموقع المحدد بواسطة زوج إحداثيات. |
| [DrawImageUnscaled](../../aspose.drawing/graphics/drawimageunscaled/#drawimageunscaled_3)(Image, int, int, int, int) | يرسم الصورة المحددة باستخدام حجمها الفعلي الأصلي في الموقع المحدد بواسطة زوج إحداثيات. |
| [DrawImageUnscaledAndClipped](../../aspose.drawing/graphics/drawimageunscaledandclipped/)(Image, Rectangle) | يرسم الصورة المحددة دون تحجيم ويقصها، إذا لزم الأمر، لتناسب المستطيل المحدد. |
| [DrawLine](../../aspose.drawing/graphics/drawline/#drawline)(Pen, Point, Point) | يرسم خطًا يربط بين هيكلي Point. |
| [DrawLine](../../aspose.drawing/graphics/drawline/#drawline_1)(Pen, PointF, PointF) | يرسم خطًا يربط بين هيكلي PointF. |
| [DrawLine](../../aspose.drawing/graphics/drawline/#drawline_3)(Pen, float, float, float, float) | يرسم خطًا يربط النقطتين المحددتين بواسطة أزواج الإحداثيات. |
| [DrawLine](../../aspose.drawing/graphics/drawline/#drawline_2)(Pen, int, int, int, int) | يرسم خطًا يربط النقطتين المحددتين بواسطة أزواج الإحداثيات. |
| [DrawLines](../../aspose.drawing/graphics/drawlines/#drawlines)(Pen, PointF[]) | يرسم سلسلة من مقاطع الخط التي تربط مصفوفة من هيكلي PointF. |
| [DrawLines](../../aspose.drawing/graphics/drawlines/#drawlines_1)(Pen, Point[]) | يرسم سلسلة من مقاطع الخط التي تربط مصفوفة من هيكلي Point. |
| [DrawPath](../../aspose.drawing/graphics/drawpath/)(Pen, GraphicsPath) | يرسم GraphicsPath. |
| [DrawPie](../../aspose.drawing/graphics/drawpie/#drawpie)(Pen, RectangleF, float, float) | يرسم شكل فطيرة معرفًا بواسطة إهليلج محدد بهيكل RectangleF وخطين شعاعيين. |
| [DrawPie](../../aspose.drawing/graphics/drawpie/#drawpie_1)(Pen, float, float, float, float, float, float) | يرسم شكل فطيرة معرفًا بواسطة إهليلج محدد بواسطة زوج إحداثيات، عرض، ارتفاع، وخطين شعاعيين. |
| [DrawPolygon](../../aspose.drawing/graphics/drawpolygon/#drawpolygon)(Pen, PointF[]) | يرسم مضلعًا معرفًا بواسطة مصفوفة من هيكلي PointF. |
| [DrawPolygon](../../aspose.drawing/graphics/drawpolygon/#drawpolygon_1)(Pen, Point[]) | يرسم مضلعًا معرفًا بواسطة مصفوفة من هيكلي Point. |
| [DrawRectangle](../../aspose.drawing/graphics/drawrectangle/#drawrectangle)(Pen, Rectangle) | يرسم مستطيلًا محددًا بهيكل Rectangle. |
| [DrawRectangle](../../aspose.drawing/graphics/drawrectangle/#drawrectangle_2)(Pen, float, float, float, float) | يرسم مستطيلًا محددًا بواسطة زوج إحداثيات، عرض، وارتفاع. |
| [DrawRectangle](../../aspose.drawing/graphics/drawrectangle/#drawrectangle_1)(Pen, int, int, int, int) | يرسم مستطيلًا محددًا بواسطة زوج إحداثيات، عرض، وارتفاع. |
| [DrawRectangles](../../aspose.drawing/graphics/drawrectangles/#drawrectangles)(Pen, RectangleF[]) | يرسم سلسلة من المستطيلات المحددة بهياكل RectangleF. |
| [DrawRectangles](../../aspose.drawing/graphics/drawrectangles/#drawrectangles_1)(Pen, Rectangle[]) | يرسم سلسلة من المستطيلات المحددة بهياكل Rectangle. |
| [DrawString](../../aspose.drawing/graphics/drawstring/#drawstring)(string, Font, Brush, PointF) | يرسم سلسلة النص المحددة في الموقع المحدد باستخدام كائنات Brush و Font المحددة. |
| [DrawString](../../aspose.drawing/graphics/drawstring/#drawstring_2)(string, Font, Brush, RectangleF) | يرسم سلسلة النص المحددة في المستطيل المحدد باستخدام كائنات Brush و Font ومع خصائص التنسيق الخاصة بـ StringFormat المحدد. |
| [DrawString](../../aspose.drawing/graphics/drawstring/#drawstring_4)(string, Font, Brush, float, float) | يرسم سلسلة النص المحددة في الموقع المحدد باستخدام كائنات Brush و Font المحددة. |
| [DrawString](../../aspose.drawing/graphics/drawstring/#drawstring_1)(string, Font, Brush, PointF, StringFormat) | يرسم سلسلة النص المحددة في الموقع المحدد باستخدام كائنات Brush و Font ومع خصائص التنسيق الخاصة بـ StringFormat المحدد. |
| [DrawString](../../aspose.drawing/graphics/drawstring/#drawstring_3)(string, Font, Brush, RectangleF, StringFormat) | يرسم سلسلة النص المحددة في المستطيل المحدد باستخدام كائنات Brush و Font ومع خصائص التنسيق الخاصة بـ StringFormat المحدد. |
| [DrawString](../../aspose.drawing/graphics/drawstring/#drawstring_5)(string, Font, Brush, float, float, StringFormat) | يرسم سلسلة النص المحددة في الموقع المحدد باستخدام كائنات Brush و Font ومع خصائص التنسيق الخاصة بـ StringFormat المحدد. |
| [EndContainer](../../aspose.drawing/graphics/endcontainer/)(GraphicsContainer) | يغلق حاوية الرسومات الحالية ويستعيد حالة هذا Graphics إلى الحالة التي تم حفظها باستدعاء طريقة BeginContainer. |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_3)(Metafile, Point, EnumerateMetafileProc) | يرسل السجلات في [`Metafile`](../../aspose.drawing.imaging/metafile/)، واحدةً تلو الأخرى، إلى طريقة رد نداء لعرضها عند نقطة محددة. |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_9)(Metafile, PointF, EnumerateMetafileProc) | يرسل السجلات في [`Metafile`](../../aspose.drawing.imaging/metafile/)، واحدةً تلو الأخرى، إلى طريقة رد نداء لعرضها عند نقطة محددة. |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_15)(Metafile, PointF[], EnumerateMetafileProc) | يرسل السجلات في [`Metafile`](../../aspose.drawing.imaging/metafile/)، واحدةً تلو الأخرى، إلى طريقة رد نداء لعرضها في متوازي أضلاع محدد. |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_21)(Metafile, Point[], EnumerateMetafileProc) | يرسل السجلات في [`Metafile`](../../aspose.drawing.imaging/metafile/)، واحدةً تلو الأخرى، إلى طريقة رد نداء لعرضها في متوازي أضلاع محدد. |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_27)(Metafile, Rectangle, EnumerateMetafileProc) | يرسل سجلات الـ[`Metafile`](../../aspose.drawing.imaging/metafile/) المحدد، سجلًا واحدًا في كل مرة، إلى طريقة رد نداء لعرضها في مستطيل محدد. |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_33)(Metafile, RectangleF, EnumerateMetafileProc) | يرسل سجلات الـ[`Metafile`](../../aspose.drawing.imaging/metafile/) المحدد، سجلًا واحدًا في كل مرة، إلى طريقة رد نداء لعرضها في مستطيل محدد. |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_4)(Metafile, Point, EnumerateMetafileProc, IntPtr) | يرسل السجلات في [`Metafile`](../../aspose.drawing.imaging/metafile/)، واحدةً تلو الأخرى، إلى طريقة رد نداء لعرضها عند نقطة محددة. |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_10)(Metafile, PointF, EnumerateMetafileProc, IntPtr) | يرسل السجلات في [`Metafile`](../../aspose.drawing.imaging/metafile/)، واحدةً تلو الأخرى، إلى طريقة رد نداء لعرضها عند نقطة محددة. |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_16)(Metafile, PointF[], EnumerateMetafileProc, IntPtr) | يرسل السجلات في [`Metafile`](../../aspose.drawing.imaging/metafile/)، واحدةً تلو الأخرى، إلى طريقة رد نداء لعرضها في متوازي أضلاع محدد. |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_22)(Metafile, Point[], EnumerateMetafileProc, IntPtr) | يرسل السجلات في [`Metafile`](../../aspose.drawing.imaging/metafile/)، واحدةً تلو الأخرى، إلى طريقة رد نداء لعرضها في متوازي أضلاع محدد. |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_28)(Metafile, Rectangle, EnumerateMetafileProc, IntPtr) | يرسل سجلات الـ[`Metafile`](../../aspose.drawing.imaging/metafile/) المحدد، سجلًا واحدًا في كل مرة، إلى طريقة رد نداء لعرضها في مستطيل محدد. |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_34)(Metafile, RectangleF, EnumerateMetafileProc, IntPtr) | يرسل سجلات الـ[`Metafile`](../../aspose.drawing.imaging/metafile/) المحدد، سجلًا واحدًا في كل مرة، إلى طريقة رد نداء لعرضها في مستطيل محدد. |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_5)(Metafile, Point, EnumerateMetafileProc, IntPtr, ImageAttributes) | يرسل سجلات الـ[`Metafile`](../../aspose.drawing.imaging/metafile/) المحدد، سجلًا واحدًا في كل مرة، إلى طريقة رد نداء لعرضها عند نقطة محددة باستخدام سمات الصورة المحددة. |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile)(Metafile, Point, Rectangle, GraphicsUnit, EnumerateMetafileProc) | يرسل سجلات في مستطيل مختار من الـ[`Metafile`](../../aspose.drawing.imaging/metafile/)، سجلًا واحدًا في كل مرة، إلى طريقة رد نداء لعرضها عند نقطة محددة. |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_11)(Metafile, PointF, EnumerateMetafileProc, IntPtr, ImageAttributes) | يرسل سجلات الـ[`Metafile`](../../aspose.drawing.imaging/metafile/) المحدد، سجلًا واحدًا في كل مرة، إلى طريقة رد نداء لعرضها عند نقطة محددة باستخدام سمات الصورة المحددة. |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_6)(Metafile, PointF, RectangleF, GraphicsUnit, EnumerateMetafileProc) | يرسل سجلات في مستطيل مختار من الـ[`Metafile`](../../aspose.drawing.imaging/metafile/)، سجلًا واحدًا في كل مرة، إلى طريقة رد نداء لعرضها عند نقطة محددة. |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_17)(Metafile, PointF[], EnumerateMetafileProc, IntPtr, ImageAttributes) | يرسل سجلات الـ[`Metafile`](../../aspose.drawing.imaging/metafile/) المحدد، سجلًا واحدًا في كل مرة، إلى طريقة رد نداء لعرضها في متوازي أضلاع محدد باستخدام سمات الصورة المحددة. |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_12)(Metafile, PointF[], RectangleF, GraphicsUnit, EnumerateMetafileProc) | يرسل سجلات في مستطيل مختار من الـS[`Metafile`](../../aspose.drawing.imaging/metafile/)، سجلًا واحدًا في كل مرة، إلى طريقة رد نداء لعرضها في متوازي أضلاع محدد. |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_23)(Metafile, Point[], EnumerateMetafileProc, IntPtr, ImageAttributes) | يرسل سجلات الـ[`Metafile`](../../aspose.drawing.imaging/metafile/) المحدد، سجلًا واحدًا في كل مرة، إلى طريقة رد نداء لعرضها في متوازي أضلاع محدد باستخدام سمات الصورة المحددة. |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_18)(Metafile, Point[], Rectangle, GraphicsUnit, EnumerateMetafileProc) | يرسل سجلات في مستطيل مختار من الـ[`Metafile`](../../aspose.drawing.imaging/metafile/)، سجلًا واحدًا في كل مرة، إلى طريقة رد نداء لعرضها في متوازي أضلاع محدد. |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_29)(Metafile, Rectangle, EnumerateMetafileProc, IntPtr, ImageAttributes) | يرسل سجلات الـ[`Metafile`](../../aspose.drawing.imaging/metafile/) المحدد، سجلًا واحدًا في كل مرة، إلى طريقة رد نداء لعرضها في مستطيل محدد باستخدام سمات الصورة المحددة. |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_24)(Metafile, Rectangle, Rectangle, GraphicsUnit, EnumerateMetafileProc) | يرسل سجلات في مستطيل مختار من الـ[`Metafile`](../../aspose.drawing.imaging/metafile/)، سجلًا واحدًا في كل مرة، إلى طريقة رد نداء لعرضها في مستطيل محدد. |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_35)(Metafile, RectangleF, EnumerateMetafileProc, IntPtr, ImageAttributes) | يرسل سجلات الـ[`Metafile`](../../aspose.drawing.imaging/metafile/) المحدد، سجلًا واحدًا في كل مرة، إلى طريقة رد نداء لعرضها في مستطيل محدد باستخدام سمات الصورة المحددة. |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_30)(Metafile, RectangleF, RectangleF, GraphicsUnit, EnumerateMetafileProc) | يرسل سجلات في مستطيل مختار من الـ[`Metafile`](../../aspose.drawing.imaging/metafile/)، سجلًا واحدًا في كل مرة، إلى طريقة رد نداء لعرضها في مستطيل محدد. |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_1)(Metafile, Point, Rectangle, GraphicsUnit, EnumerateMetafileProc, IntPtr) | يرسل سجلات في مستطيل مختار من الـ[`Metafile`](../../aspose.drawing.imaging/metafile/)، سجلًا واحدًا في كل مرة، إلى طريقة رد نداء لعرضها عند نقطة محددة. |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_7)(Metafile, PointF, RectangleF, GraphicsUnit, EnumerateMetafileProc, IntPtr) | يرسل سجلات في مستطيل مختار من الـ[`Metafile`](../../aspose.drawing.imaging/metafile/)، سجلًا واحدًا في كل مرة، إلى طريقة رد نداء لعرضها عند نقطة محددة. |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_13)(Metafile, PointF[], RectangleF, GraphicsUnit, EnumerateMetafileProc, IntPtr) | يرسل سجلات في مستطيل مختار من الـ[`Metafile`](../../aspose.drawing.imaging/metafile/)، سجلًا واحدًا في كل مرة، إلى طريقة رد نداء لعرضها في متوازي أضلاع محدد. |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_19)(Metafile, Point[], Rectangle, GraphicsUnit, EnumerateMetafileProc, IntPtr) | يرسل سجلات في مستطيل مختار من الـ[`Metafile`](../../aspose.drawing.imaging/metafile/)، سجلًا واحدًا في كل مرة، إلى طريقة رد نداء لعرضها في متوازي أضلاع محدد. |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_25)(Metafile, Rectangle, Rectangle, GraphicsUnit, EnumerateMetafileProc, IntPtr) | يرسل سجلات في مستطيل مختار من الـ[`Metafile`](../../aspose.drawing.imaging/metafile/)، سجلًا واحدًا في كل مرة، إلى طريقة رد نداء لعرضها في مستطيل محدد. |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_31)(Metafile, RectangleF, RectangleF, GraphicsUnit, EnumerateMetafileProc, IntPtr) | يرسل سجلات في مستطيل مختار من الـ[`Metafile`](../../aspose.drawing.imaging/metafile/)، سجلًا واحدًا في كل مرة، إلى طريقة رد نداء لعرضها في مستطيل محدد. |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_2)(Metafile, Point, Rectangle, GraphicsUnit, EnumerateMetafileProc, IntPtr, ImageAttributes) | يرسل سجلات في مستطيل مختار من الـ[`Metafile`](../../aspose.drawing.imaging/metafile/)، سجلًا واحدًا في كل مرة، إلى طريقة رد نداء لعرضها عند نقطة محددة باستخدام سمات الصورة المحددة. |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_8)(Metafile, PointF, RectangleF, GraphicsUnit, EnumerateMetafileProc, IntPtr, ImageAttributes) | يرسل سجلات في مستطيل مختار من الـ[`Metafile`](../../aspose.drawing.imaging/metafile/)، سجلًا واحدًا في كل مرة، إلى طريقة رد نداء لعرضها عند نقطة محددة باستخدام سمات الصورة المحددة. |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_14)(Metafile, PointF[], RectangleF, GraphicsUnit, EnumerateMetafileProc, IntPtr, ImageAttributes) | يرسل سجلات في مستطيل مختار من الـ[`Metafile`](../../aspose.drawing.imaging/metafile/)، سجلًا واحدًا في كل مرة، إلى طريقة رد نداء لعرضها في متوازي أضلاع محدد باستخدام سمات الصورة المحددة. |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_20)(Metafile, Point[], Rectangle, GraphicsUnit, EnumerateMetafileProc, IntPtr, ImageAttributes) | يرسل سجلات في مستطيل مختار من الـ[`Metafile`](../../aspose.drawing.imaging/metafile/)، سجلًا واحدًا في كل مرة، إلى طريقة رد نداء لعرضها في متوازي أضلاع محدد باستخدام سمات الصورة المحددة. |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_26)(Metafile, Rectangle, Rectangle, GraphicsUnit, EnumerateMetafileProc, IntPtr, ImageAttributes) | يرسل سجلات في مستطيل مختار من الـ[`Metafile`](../../aspose.drawing.imaging/metafile/)، سجلًا واحدًا في كل مرة، إلى طريقة رد نداء لعرضها في مستطيل محدد باستخدام سمات الصورة المحددة. |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_32)(Metafile, RectangleF, RectangleF, GraphicsUnit, EnumerateMetafileProc, IntPtr, ImageAttributes) | يرسل سجلات في مستطيل مختار من الـ[`Metafile`](../../aspose.drawing.imaging/metafile/)، سجلًا واحدًا في كل مرة، إلى طريقة رد نداء لعرضها في مستطيل محدد باستخدام سمات الصورة المحددة. |
| [ExcludeClip](../../aspose.drawing/graphics/excludeclip/#excludeclip)(Rectangle) | يحدّث منطقة القص لهذا الـGraphics لاستبعاد المنطقة المحددة بواسطة مستطيل. |
| [ExcludeClip](../../aspose.drawing/graphics/excludeclip/#excludeclip_1)(Region) | يحدّث منطقة القص لهذا الـGraphics لاستبعاد المنطقة المحددة بواسطة منطقة. |
| [FillClosedCurve](../../aspose.drawing/graphics/fillclosedcurve/#fillclosedcurve)(Brush, PointF[]) | يملىء داخل منحنى السبلينغ الكاردينال المغلق المحدد بمصفوفة من هياكل PointF. |
| [FillClosedCurve](../../aspose.drawing/graphics/fillclosedcurve/#fillclosedcurve_3)(Brush, Point[]) | يملىء داخل منحنى السبلينغ الكاردينال المغلق المحدد بمصفوفة من هياكل Point. |
| [FillClosedCurve](../../aspose.drawing/graphics/fillclosedcurve/#fillclosedcurve_1)(Brush, PointF[], FillMode) | يملىء داخل منحنى السبلينغ الكاردينال المغلق المحدد بمصفوفة من هياكل PointF باستخدام وضع التعبئة المحدد. |
| [FillClosedCurve](../../aspose.drawing/graphics/fillclosedcurve/#fillclosedcurve_4)(Brush, Point[], FillMode) | يملىء داخل منحنى السبلينغ الكاردينال المغلق المحدد بمصفوفة من هياكل Point باستخدام وضع التعبئة المحدد. |
| [FillClosedCurve](../../aspose.drawing/graphics/fillclosedcurve/#fillclosedcurve_2)(Brush, PointF[], FillMode, float) | يملىء داخل منحنى السبلينغ الكاردينال المغلق المحدد بمصفوفة من هياكل PointF باستخدام وضع التعبئة المحدد والتوتر. |
| [FillClosedCurve](../../aspose.drawing/graphics/fillclosedcurve/#fillclosedcurve_5)(Brush, Point[], FillMode, float) | يملىء داخل منحنى السبلينغ الكاردينال المغلق المحدد بمصفوفة من هياكل Point باستخدام وضع التعبئة المحدد. |
| [FillEllipse](../../aspose.drawing/graphics/fillellipse/#fillellipse)(Brush, RectangleF) | يملىء داخل إهليلج محدد بواسطة مستطيل محيط محدد بهيكل RectangleF. |
| [FillEllipse](../../aspose.drawing/graphics/fillellipse/#fillellipse_1)(Brush, float, float, float, float) | يملىء داخل إهليلج محدد بواسطة مستطيل محيط يحدده زوج من الإحداثيات، العرض، والارتفاع. |
| [FillPath](../../aspose.drawing/graphics/fillpath/)(Brush, GraphicsPath) | يملىء داخل الـGraphicsPath. |
| [FillPie](../../aspose.drawing/graphics/fillpie/#fillpie)(Brush, Rectangle, float, float) | يملىء داخل قطاع فطيرة محدد بإهليلج يحدده هيكل Rectangle وخطين شعاعيين. |
| [FillPie](../../aspose.drawing/graphics/fillpie/#fillpie_2)(Brush, float, float, float, float, float, float) | يملىء داخل قطاع فطيرة محدد بإهليلج يحدده زوج من الإحداثيات، العرض، الارتفاع، وخطين شعاعيين. |
| [FillPie](../../aspose.drawing/graphics/fillpie/#fillpie_1)(Brush, int, int, int, int, int, int) | يملىء داخل قطاع فطيرة محدد بإهليلج يحدده زوج من الإحداثيات، العرض، الارتفاع، وخطين شعاعيين. |
| [FillPolygon](../../aspose.drawing/graphics/fillpolygon/#fillpolygon)(Brush, PointF[]) | يملىء داخل مضلع محدد بمصفوفة من النقاط المحددة بهياكل PointF. |
| [FillPolygon](../../aspose.drawing/graphics/fillpolygon/#fillpolygon_2)(Brush, Point[]) | يملىء داخل مضلع محدد بمصفوفة من النقاط المحددة بهياكل Point. |
| [FillPolygon](../../aspose.drawing/graphics/fillpolygon/#fillpolygon_1)(Brush, PointF[], FillMode) | يملأ داخل مضلع معرف بمصفوفة من النقاط المحددة بواسطة هياكل PointF باستخدام وضع التعبئة المحدد. |
| [FillPolygon](../../aspose.drawing/graphics/fillpolygon/#fillpolygon_3)(Brush, Point[], FillMode) | يملأ داخل مضلع معرف بمصفوفة من النقاط المحددة بواسطة هياكل Point باستخدام وضع التعبئة المحدد. |
| [FillRectangle](../../aspose.drawing/graphics/fillrectangle/#fillrectangle)(Brush, RectangleF) | يملأ داخل مستطيل محدد بواسطة هيكل RectangleF. |
| [FillRectangle](../../aspose.drawing/graphics/fillrectangle/#fillrectangle_1)(Brush, float, float, float, float) | يملأ داخل مستطيل محدد بواسطة زوج من الإحداثيات، وعرض، وارتفاع. |
| [FillRectangles](../../aspose.drawing/graphics/fillrectangles/#fillrectangles)(Brush, RectangleF[]) | يملأ داخل مجموعة من المستطيلات المحددة بواسطة هياكل RectangleF. |
| [FillRectangles](../../aspose.drawing/graphics/fillrectangles/#fillrectangles_1)(Brush, Rectangle[]) | يملأ داخل مجموعة من المستطيلات المحددة بواسطة هياكل Rectangle. |
| [FillRegion](../../aspose.drawing/graphics/fillregion/)(Brush, Region) | يملأ داخل منطقة. |
| [Flush](../../aspose.drawing/graphics/flush/#flush)() | يفرض تنفيذ جميع عمليات الرسومات المعلقة ويعود فورًا دون الانتظار لانتهاء العمليات. |
| [Flush](../../aspose.drawing/graphics/flush/#flush_1)(FlushIntention) | يفرض تنفيذ جميع عمليات الرسومات المعلقة مع تحديد ما إذا كانت الطريقة تنتظر أو لا تنتظر، كما هو محدد، للعودة قبل انتهاء العمليات. |
| [GetHdc](../../aspose.drawing/graphics/gethdc/)() | يحصل على مقبض سياق الجهاز المرتبط بهذا الكائن Graphics. |
| [GetNearestColor](../../aspose.drawing/graphics/getnearestcolor/)(Color) | يحصل على أقرب لون إلى هيكل Color المحدد. |
| [IntersectClip](../../aspose.drawing/graphics/intersectclip/#intersectclip)(Rectangle) | يقوم بتحديث منطقة القص لهذا الكائن Graphics إلى تقاطع منطقة القص الحالية والهيكل Rectangle المحدد. |
| [IntersectClip](../../aspose.drawing/graphics/intersectclip/#intersectclip_1)(RectangleF) | يقوم بتحديث منطقة القص لهذا الكائن Graphics إلى تقاطع منطقة القص الحالية والهيكل RectangleF المحدد. |
| [IntersectClip](../../aspose.drawing/graphics/intersectclip/#intersectclip_2)(Region) | يقوم بتحديث منطقة القص لهذا الكائن Graphics إلى تقاطع منطقة القص الحالية والمنطقة المحددة. |
| [IsVisible](../../aspose.drawing/graphics/isvisible/#isvisible)(Point) | يشير إلى ما إذا كان هيكل Point المحدد موجودًا داخل منطقة القص المرئية لهذا الكائن Graphics. |
| [IsVisible](../../aspose.drawing/graphics/isvisible/#isvisible_1)(PointF) | يشير إلى ما إذا كان هيكل PointF المحدد موجودًا داخل منطقة القص المرئية لهذا الكائن Graphics. |
| [IsVisible](../../aspose.drawing/graphics/isvisible/#isvisible_2)(Rectangle) | يشير إلى ما إذا كان المستطيل المحدد بواسطة هيكل Rectangle موجودًا داخل منطقة القص المرئية لهذا الكائن Graphics. |
| [IsVisible](../../aspose.drawing/graphics/isvisible/#isvisible_3)(RectangleF) | يشير إلى ما إذا كان المستطيل المحدد بواسطة هيكل RectangleF موجودًا داخل منطقة القص المرئية لهذا الكائن Graphics. |
| [IsVisible](../../aspose.drawing/graphics/isvisible/#isvisible_6)(float, float) | يشير إلى ما إذا كانت النقطة المحددة بواسطة زوج من الإحداثيات موجودة داخل منطقة القص المرئية لهذا الكائن Graphics. |
| [IsVisible](../../aspose.drawing/graphics/isvisible/#isvisible_4)(int, int) | يشير إلى ما إذا كانت النقطة المحددة بواسطة زوج من الإحداثيات موجودة داخل منطقة القص المرئية لهذا الكائن Graphics. |
| [IsVisible](../../aspose.drawing/graphics/isvisible/#isvisible_7)(float, float, float, float) | يشير إلى ما إذا كان المستطيل المحدد بواسطة زوج من الإحداثيات وعرض وارتفاع موجودًا داخل منطقة القص المرئية لهذا الكائن Graphics. |
| [IsVisible](../../aspose.drawing/graphics/isvisible/#isvisible_5)(int, int, int, int) | يشير إلى ما إذا كان المستطيل المحدد بواسطة زوج من الإحداثيات وعرض وارتفاع موجودًا داخل منطقة القص المرئية لهذا الكائن Graphics. |
| [MeasureCharacterRanges](../../aspose.drawing/graphics/measurecharacterranges/)(string, Font, RectangleF, StringFormat) | يحصل على مصفوفة من كائنات Region، كل منها يحد نطاقًا من مواضع الأحرف داخل السلسلة المحددة. |
| [MeasureString](../../aspose.drawing/graphics/measurestring/#measurestring)(string, Font) | يقيس السلسلة المحددة عند رسمها باستخدام الخط المحدد. |
| [MeasureString](../../aspose.drawing/graphics/measurestring/#measurestring_5)(string, Font, int) | يقيس السلسلة المحددة عند رسمها باستخدام الخط المحدد. |
| [MeasureString](../../aspose.drawing/graphics/measurestring/#measurestring_2)(string, Font, SizeF) | يقيس السلسلة المحددة عند رسمها باستخدام الخط المحدد. |
| [MeasureString](../../aspose.drawing/graphics/measurestring/#measurestring_6)(string, Font, int, StringFormat) | يقيس السلسلة المحددة عند رسمها باستخدام الخط المحدد وتنسيقها باستخدام StringFormat المحدد. |
| [MeasureString](../../aspose.drawing/graphics/measurestring/#measurestring_1)(string, Font, PointF, StringFormat) | يقيس السلسلة المحددة عند رسمها باستخدام الخط المحدد وتنسيقها باستخدام StringFormat المحدد. |
| [MeasureString](../../aspose.drawing/graphics/measurestring/#measurestring_3)(string, Font, SizeF, StringFormat) | يقيس السلسلة المحددة عند رسمها باستخدام الخط المحدد وتنسيقها باستخدام StringFormat المحدد. |
| [MeasureString](../../aspose.drawing/graphics/measurestring/#measurestring_4)(string, Font, SizeF, StringFormat, out int, out int) | يقيس السلسلة المحددة عند رسمها باستخدام الخط المحدد وتنسيقها باستخدام StringFormat المحدد. |
| [MultiplyTransform](../../aspose.drawing/graphics/multiplytransform/#multiplytransform)(Matrix) | يضرب التحويل العالمي لهذا الكائن Graphics بالمصفوفة المحددة. |
| [MultiplyTransform](../../aspose.drawing/graphics/multiplytransform/#multiplytransform_1)(Matrix, MatrixOrder) | يضرب التحويل العالمي لهذا الكائن Graphics بالمصفوفة المحددة بالترتيب المحدد. |
| [ReleaseHdc](../../aspose.drawing/graphics/releasehdc/#releasehdc)() | يطلق مقبض سياق الجهاز الذي تم الحصول عليه من استدعاء سابق لطريقة GetHdc لهذا Graphics. |
| [ReleaseHdc](../../aspose.drawing/graphics/releasehdc/#releasehdc_1)(IntPtr) | يطلق مقبض سياق الجهاز الذي تم الحصول عليه من استدعاء سابق لطريقة GetHdc لهذا Graphics. |
| [ResetClip](../../aspose.drawing/graphics/resetclip/)() | يعيد تعيين منطقة القص لهذا Graphics إلى منطقة لا نهائية. |
| [ResetTransform](../../aspose.drawing/graphics/resettransform/)() | يعيد تعيين مصفوفة التحويل العالمية لهذا Graphics إلى مصفوفة الهوية. |
| [Restore](../../aspose.drawing/graphics/restore/)(GraphicsState) | يعيد الحالة لهذا `Graphics` إلى الحالة التي يمثلها [`GraphicsState`](../../aspose.drawing.drawing2d/graphicsstate/). |
| [RotateTransform](../../aspose.drawing/graphics/rotatetransform/#rotatetransform)(float) | يطبق الدوران المحدد على مصفوفة التحويل لهذا Graphics. |
| [RotateTransform](../../aspose.drawing/graphics/rotatetransform/#rotatetransform_1)(float, MatrixOrder) | يطبق الدوران المحدد على مصفوفة التحويل لهذا Graphics بالترتيب المحدد. |
| [Save](../../aspose.drawing/graphics/save/)() | يحفظ الحالة الحالية لهذا `Graphics` ويحدد الحالة المحفوظة باستخدام [`GraphicsState`](../../aspose.drawing.drawing2d/graphicsstate/). |
| [ScaleTransform](../../aspose.drawing/graphics/scaletransform/#scaletransform)(float, float) | يطبق عملية التحجيم المحددة على مصفوفة التحويل لهذا Graphics عن طريق إضافتها مسبقًا إلى مصفوفة تحويل الكائن. |
| [ScaleTransform](../../aspose.drawing/graphics/scaletransform/#scaletransform_1)(float, float, MatrixOrder) | يطبق عملية التحجيم المحددة على مصفوفة التحويل لهذا Graphics بالترتيب المحدد. |
| [SetClip](../../aspose.drawing/graphics/setclip/#setclip_2)(Graphics) | يضبط منطقة القص لهذا `Graphics` إلى خاصية Clip للـ `Graphics` المحدد. |
| [SetClip](../../aspose.drawing/graphics/setclip/#setclip)(GraphicsPath) | يضبط منطقة القص لهذا `Graphics` إلى [`GraphicsPath`](../../aspose.drawing.drawing2d/graphicspath/) المحدد. |
| [SetClip](../../aspose.drawing/graphics/setclip/#setclip_4)(Rectangle) | يضبط منطقة القص لهذا `Graphics` إلى نتيجة العملية المحددة التي تجمع بين منطقة القص الحالية والمستطيل المحدد بواسطة بنية [`Rectangle`](../rectangle/). |
| [SetClip](../../aspose.drawing/graphics/setclip/#setclip_6)(RectangleF) | يضبط منطقة القص لهذا `Graphics` إلى نتيجة العملية المحددة التي تجمع بين منطقة القص الحالية والمستطيل المحدد بواسطة بنية [`RectangleF`](../rectanglef/). |
| [SetClip](../../aspose.drawing/graphics/setclip/#setclip_3)(Graphics, CombineMode) | يضبط منطقة القص لهذا `Graphics` إلى نتيجة عملية الجمع المحددة بين منطقة القص الحالية وخاصية Clip للـ `Graphics` المحدد. |
| [SetClip](../../aspose.drawing/graphics/setclip/#setclip_1)(GraphicsPath, CombineMode) | يضبط منطقة القص لهذا `Graphics` إلى نتيجة العملية المحددة التي تجمع بين منطقة القص الحالية و[`GraphicsPath`](../../aspose.drawing.drawing2d/graphicspath/) المحدد. |
| [SetClip](../../aspose.drawing/graphics/setclip/#setclip_5)(Rectangle, CombineMode) | يضبط منطقة القص لهذا `Graphics` إلى نتيجة العملية المحددة التي تجمع بين منطقة القص الحالية والمستطيل المحدد بواسطة بنية [`Rectangle`](../rectangle/). |
| [SetClip](../../aspose.drawing/graphics/setclip/#setclip_7)(RectangleF, CombineMode) | يضبط منطقة القص لهذا `Graphics` إلى نتيجة العملية المحددة التي تجمع بين منطقة القص الحالية والمستطيل المحدد بواسطة بنية [`RectangleF`](../rectanglef/). |
| [SetClip](../../aspose.drawing/graphics/setclip/#setclip_8)(Region, CombineMode) | يضبط منطقة القص لهذا Graphics إلى نتيجة العملية المحددة التي تجمع بين منطقة القص الحالية والمنطقة المحددة. |
| [TransformPoints](../../aspose.drawing/graphics/transformpoints/#transformpoints)(CoordinateSpace, CoordinateSpace, PointF[]) | يحوّل مصفوفة من النقاط من مساحة إحداثيات إلى أخرى باستخدام التحويلات العالمية والصفحية الحالية لهذا Graphics. |
| [TransformPoints](../../aspose.drawing/graphics/transformpoints/#transformpoints_1)(CoordinateSpace, CoordinateSpace, Point[]) | يحوّل مصفوفة من النقاط من مساحة إحداثيات إلى أخرى باستخدام التحويلات العالمية والصفحية الحالية لهذا Graphics. |
| [TranslateClip](../../aspose.drawing/graphics/translateclip/#translateclip_1)(float, float) | ينقل منطقة القص لهذا Graphics بمقدارات محددة في الاتجاهين الأفقي والرأسي. |
| [TranslateClip](../../aspose.drawing/graphics/translateclip/#translateclip)(int, int) | ينقل منطقة القص لهذا Graphics بمقدارات محددة في الاتجاهين الأفقي والرأسي. |
| [TranslateTransform](../../aspose.drawing/graphics/translatetransform/#translatetransform)(float, float) | يغيّر أصل نظام الإحداثيات عن طريق إضافة الترجمة المحددة مسبقًا إلى مصفوفة التحويل لهذا Graphics. |
| [TranslateTransform](../../aspose.drawing/graphics/translatetransform/#translatetransform_1)(float, float, MatrixOrder) | يغيّر أصل نظام الإحداثيات عن طريق تطبيق الترجمة المحددة على مصفوفة التحويل لهذا Graphics بالترتيب المحدد. |

## الأعضاء الأخرى

| الاسم | الوصف |
| --- | --- |
| delegate [DrawImageAbort](../../aspose.drawing/graphics.drawimageabort) | يوفر طريقة رد نداء لتحديد متى يجب أن تُلغي طريقة [`DrawImage`](./drawimage/) التنفيذ مبكرًا وتوقف رسم الصورة. |
| delegate [EnumerateMetafileProc](../../aspose.drawing/graphics.enumeratemetafileproc) | يوفر طريقة رد نداء للطريقة [`EnumerateMetafile`](./enumeratemetafile/). |

### انظر أيضًا

* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


