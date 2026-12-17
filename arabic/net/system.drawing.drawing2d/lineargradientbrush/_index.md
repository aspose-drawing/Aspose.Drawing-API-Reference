---
title: "الفئة LinearGradientBrush"
second_title: "مرجع API لـ Aspose.Drawing لـ .NET"
description: "فئة System.Drawing.Drawing2D.LinearGradientBrush. تُغلف فرشاة ذات تدرج خطي. لا يمكن وراثة هذه الفئة."
type: docs
weight: 340
url: /ar/net/system.drawing.drawing2d/lineargradientbrush/
---
## LinearGradientBrush class

يحتوي على فرشاة ذات تدرج خطي. لا يمكن وراثة هذه الفئة.

```csharp
public sealed class LinearGradientBrush : Brush
```

## المنشئات

| الاسم | الوصف |
| --- | --- |
| [LinearGradientBrush](lineargradientbrush/#constructor)(Point, Point, Color, Color) | يُهيئ نسخة جديدة من الفئة `LinearGradientBrush` بالنقاط والألوان المحددة. |
| [LinearGradientBrush](lineargradientbrush/#constructor_1)(PointF, PointF, Color, Color) | يُهيئ نسخة جديدة من الفئة `LinearGradientBrush` بالنقاط والألوان المحددة. |
| [LinearGradientBrush](lineargradientbrush/#constructor_2)(Rectangle, Color, Color, float) | يُنشئ مثيلاً جديدًا لفئة `LinearGradientBrush` بناءً على مستطيل، وألوان البداية والنهاية، وزاوية الاتجاه. |
| [LinearGradientBrush](lineargradientbrush/#constructor_4)(Rectangle, Color, Color, LinearGradientMode) | يُنشئ مثيلاً جديدًا لفئة `LinearGradientBrush` بناءً على مستطيل، وألوان البداية والنهاية، والاتجاه. |
| [LinearGradientBrush](lineargradientbrush/#constructor_5)(RectangleF, Color, Color, float) | يُنشئ مثيلاً جديدًا لفئة `LinearGradientBrush` بناءً على مستطيل، وألوان البداية والنهاية، وزاوية الاتجاه. |
| [LinearGradientBrush](lineargradientbrush/#constructor_7)(RectangleF, Color, Color, LinearGradientMode) | يُنشئ مثيلاً جديدًا لفئة `LinearGradientBrush` بناءً على مستطيل، وألوان البداية والنهاية، ووضع الاتجاه. |
| [LinearGradientBrush](lineargradientbrush/#constructor_3)(Rectangle, Color, Color, float, bool) | يُنشئ مثيلاً جديدًا لفئة `LinearGradientBrush` بناءً على مستطيل، وألوان البداية والنهاية، وزاوية الاتجاه. |
| [LinearGradientBrush](lineargradientbrush/#constructor_6)(RectangleF, Color, Color, float, bool) | يُنشئ مثيلاً جديدًا لفئة `LinearGradientBrush` بناءً على مستطيل، وألوان البداية والنهاية، وزاوية الاتجاه. |

## الخصائص

| الاسم | الوصف |
| --- | --- |
| [Blend](../../system.drawing.drawing2d/lineargradientbrush/blend/) { get; set; } | يحصل أو يعيّن كائن Blend يحدد المواضع والعوامل التي تُعرّف انخفاضًا مخصصًا للتدرج. |
| [GammaCorrection](../../system.drawing.drawing2d/lineargradientbrush/gammacorrection/) { get; set; } | يحصل أو يعيّن قيمة تُظهر ما إذا كان تصحيح غاما مُفعَّلًا لهذا LinearGradientBrush. |
| [InterpolationColors](../../system.drawing.drawing2d/lineargradientbrush/interpolationcolors/) { get; set; } | يحصل أو يعيّن كائن ColorBlend يحدد تدرجًا خطيًا متعدد الألوان. |
| [LinearColors](../../system.drawing.drawing2d/lineargradientbrush/linearcolors/) { get; set; } | يحصل أو يعيّن ألوان البداية والنهاية للتدرج. |
| [Rectangle](../../system.drawing.drawing2d/lineargradientbrush/rectangle/) { get; } | يحصل على منطقة مستطيلة تُحدد نقطتي البداية والنهاية للتدرج. |
| [Transform](../../system.drawing.drawing2d/lineargradientbrush/transform/) { get; set; } | يحصل أو يعيّن نسخة من Matrix تُحدد تحويلًا هندسيًا محليًا لهذا LinearGradientBrush. |
| [WrapMode](../../system.drawing.drawing2d/lineargradientbrush/wrapmode/) { get; set; } | يحصل أو يعيّن تعداد WrapMode يُشير إلى وضع الالتفاف لهذا LinearGradientBrush. |

## الطرق

| الاسم | الوصف |
| --- | --- |
| override [Clone](../../system.drawing.drawing2d/lineargradientbrush/clone/)() | ينشئ نسخة مطابقة من هذا LinearGradientBrush. |
| [Dispose](../../system.drawing/brush/dispose/)() | يطلق جميع الموارد المستخدمة بواسطة هذا الكائن Brush. |
| [MultiplyTransform](../../system.drawing.drawing2d/lineargradientbrush/multiplytransform/#multiplytransform)(Matrix) | يضرب الـ Matrix الذي يمثل التحويل الهندسي المحلي لهذا LinearGradientBrush بالمصفوفة المحددة عن طريق إلحاق المصفوفة المحددة في البداية. |
| [MultiplyTransform](../../system.drawing.drawing2d/lineargradientbrush/multiplytransform/#multiplytransform_1)(Matrix, MatrixOrder) | يضرب الـ Matrix الذي يمثل التحويل الهندسي المحلي لهذا LinearGradientBrush بالمصفوفة المحددة بالترتيب المحدد. |
| [ResetTransform](../../system.drawing.drawing2d/lineargradientbrush/resettransform/)() | يعيد تعيين خاصية Transform إلى الهوية. |
| [RotateTransform](../../system.drawing.drawing2d/lineargradientbrush/rotatetransform/#rotatetransform)(float) | يدور التحويل الهندسي المحلي بالمقدار المحدد. تُلحق هذه الطريقة الدوران إلى التحويل. |
| [RotateTransform](../../system.drawing.drawing2d/lineargradientbrush/rotatetransform/#rotatetransform_1)(float, MatrixOrder) | يدور التحويل الهندسي المحلي بالمقدار المحدد بالترتيب المحدد. |
| [ScaleTransform](../../system.drawing.drawing2d/lineargradientbrush/scaletransform/#scaletransform)(float, float) | يقوم بتكبير التحويل الهندسي المحلي بالمقادير المحددة. تُلحق هذه الطريقة مصفوفة التكبير إلى التحويل. |
| [ScaleTransform](../../system.drawing.drawing2d/lineargradientbrush/scaletransform/#scaletransform_1)(float, float, MatrixOrder) | يقوم بتكبير التحويل الهندسي المحلي بالمقادير المحددة بالترتيب المحدد. |
| [SetBlendTriangularShape](../../system.drawing.drawing2d/lineargradientbrush/setblendtriangularshape/#setblendtriangularshape)(float) | ينشئ تدرجًا خطيًا بلون مركزي وانخفاضًا خطيًا إلى لون واحد في كلا الطرفين. |
| [SetBlendTriangularShape](../../system.drawing.drawing2d/lineargradientbrush/setblendtriangularshape/#setblendtriangularshape_1)(float, float) | ينشئ تدرجًا خطيًا بلون مركزي وانخفاضًا خطيًا إلى لون واحد في كلا الطرفين. |
| [SetSigmaBellShape](../../system.drawing.drawing2d/lineargradientbrush/setsigmabellshape/#setsigmabellshape)(float) | ينشئ انخفاضًا للتدرج يعتمد على منحنى على شكل جرس. |
| [SetSigmaBellShape](../../system.drawing.drawing2d/lineargradientbrush/setsigmabellshape/#setsigmabellshape_1)(float, float) | ينشئ انخفاضًا للتدرج يعتمد على منحنى على شكل جرس. |
| [TranslateTransform](../../system.drawing.drawing2d/lineargradientbrush/translatetransform/#translatetransform)(float, float) | يُترجم التحويل الهندسي المحلي بالأبعاد المحددة. تُلحق هذه الطريقة الإزاحة إلى التحويل. |
| [TranslateTransform](../../system.drawing.drawing2d/lineargradientbrush/translatetransform/#translatetransform_1)(float, float, MatrixOrder) | يُترجم التحويل الهندسي المحلي بالأبعاد المحددة بالترتيب المحدد. |

### انظر أيضًا

* class [Brush](../../system.drawing/brush/)
* namespace [System.Drawing.Drawing2D](../../system.drawing.drawing2d/)
* assembly [Aspose.Drawing](../../)


