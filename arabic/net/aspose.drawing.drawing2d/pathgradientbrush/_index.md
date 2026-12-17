---
title: "الفئة PathGradientBrush"
second_title: "مرجع API لـ Aspose.Drawing لـ .NET"
description: "فئة Aspose.Drawing.Drawing2D.PathGradientBrush. تغلف كائن Brush الذي يملأ داخل كائن GraphicsPath بمتدرج. لا يمكن وراثة هذه الفئة."
type: docs
weight: 360
url: /ar/net/aspose.drawing.drawing2d/pathgradientbrush/
---
## PathGradientBrush class

يحتوي على كائن Brush يملأ داخل كائن GraphicsPath بتدرج. لا يمكن وراثة هذه الفئة.

```csharp
public sealed class PathGradientBrush : Brush
```

## المنشئات

| الاسم | الوصف |
| --- | --- |
| [PathGradientBrush](pathgradientbrush/#constructor)(GraphicsPath) | ينشئ مثيلاً جديداً من الفئة `PathGradientBrush` بالمسار المحدد. |
| [PathGradientBrush](pathgradientbrush/#constructor_1)(PointF[]) | ينشئ مثيلاً جديداً من الفئة `PathGradientBrush` بالنقاط المحددة. |
| [PathGradientBrush](pathgradientbrush/#constructor_3)(Point[]) | ينشئ مثيلاً جديداً من الفئة `PathGradientBrush` بالنقاط المحددة. |
| [PathGradientBrush](pathgradientbrush/#constructor_2)(PointF[], WrapMode) | ينشئ مثيلاً جديداً من الفئة `PathGradientBrush` بالنقاط المحددة ووضع الالتفاف. |
| [PathGradientBrush](pathgradientbrush/#constructor_4)(Point[], WrapMode) | ينشئ مثيلاً جديداً من الفئة `PathGradientBrush` بالنقاط المحددة ووضع الالتفاف. |

## الخصائص

| الاسم | الوصف |
| --- | --- |
| [Blend](../../aspose.drawing.drawing2d/pathgradientbrush/blend/) { get; set; } | يحصل أو يعيّن كائن Blend يحدد المواضع والعوامل التي تُعرّف انخفاضًا مخصصًا للتدرج. |
| [CenterColor](../../aspose.drawing.drawing2d/pathgradientbrush/centercolor/) { get; set; } | يحصل أو يضبط اللون في مركز تدرج المسار. |
| [CenterPoint](../../aspose.drawing.drawing2d/pathgradientbrush/centerpoint/) { get; set; } | يحصل أو يضبط نقطة المركز لتدرج المسار. |
| [FocusScales](../../aspose.drawing.drawing2d/pathgradientbrush/focusscales/) { get; set; } | يحصل أو يضبط نقطة التركيز لتقليل التدرج. |
| [InterpolationColors](../../aspose.drawing.drawing2d/pathgradientbrush/interpolationcolors/) { get; set; } | يحصل أو يعيّن كائن ColorBlend يحدد تدرجًا خطيًا متعدد الألوان. |
| [Rectangle](../../aspose.drawing.drawing2d/pathgradientbrush/rectangle/) { get; } | يحصل على مستطيل الحد لهذا PathGradientBrush. |
| [SurroundColors](../../aspose.drawing.drawing2d/pathgradientbrush/surroundcolors/) { get; set; } | يحصل أو يضبط مصفوفة من الألوان التي تتطابق مع النقاط في المسار الذي يملأه هذا PathGradientBrush. |
| [Transform](../../aspose.drawing.drawing2d/pathgradientbrush/transform/) { get; set; } | يحصل أو يضبط نسخة من الـ Matrix التي تحدد تحويلًا هندسيًا محليًا لهذا PathGradientBrush. |
| [WrapMode](../../aspose.drawing.drawing2d/pathgradientbrush/wrapmode/) { get; set; } | يحصل أو يضبط WrapMode الذي يشير إلى وضع الالتفاف لهذا PathGradientBrush. |

## الطرق

| الاسم | الوصف |
| --- | --- |
| override [Clone](../../aspose.drawing.drawing2d/pathgradientbrush/clone/)() | ينشئ نسخة مطابقة تمامًا من هذا PathGradientBrush. |
| [Dispose](../../aspose.drawing/brush/dispose/)() | يطلق جميع الموارد المستخدمة بواسطة هذا الكائن Brush. |
| [MultiplyTransform](../../aspose.drawing.drawing2d/pathgradientbrush/multiplytransform/#multiplytransform)(Matrix) | يقوم بتحديث مصفوفة التحويل للفرشاة بالنتيجة الناتجة عن ضرب مصفوفة التحويل للفرشاة في مصفوفة أخرى. |
| [MultiplyTransform](../../aspose.drawing.drawing2d/pathgradientbrush/multiplytransform/#multiplytransform_1)(Matrix, MatrixOrder) | يقوم بتحديث مصفوفة التحويل للفرشاة بالنتيجة الناتجة عن ضرب مصفوفة التحويل للفرشاة في مصفوفة أخرى. |
| [ResetTransform](../../aspose.drawing.drawing2d/pathgradientbrush/resettransform/)() | يعيد تعيين خاصية Transform إلى الهوية. |
| [RotateTransform](../../aspose.drawing.drawing2d/pathgradientbrush/rotatetransform/#rotatetransform)(float) | يدور التحويل الهندسي المحلي بالمقدار المحدد. تُلحق هذه الطريقة الدوران إلى التحويل. |
| [RotateTransform](../../aspose.drawing.drawing2d/pathgradientbrush/rotatetransform/#rotatetransform_1)(float, MatrixOrder) | يدور التحويل الهندسي المحلي بالمقدار المحدد بالترتيب المحدد. |
| [ScaleTransform](../../aspose.drawing.drawing2d/pathgradientbrush/scaletransform/#scaletransform)(float, float) | يقوم بتكبير التحويل الهندسي المحلي بالمقادير المحددة. تُلحق هذه الطريقة مصفوفة التكبير إلى التحويل. |
| [ScaleTransform](../../aspose.drawing.drawing2d/pathgradientbrush/scaletransform/#scaletransform_1)(float, float, MatrixOrder) | يقوم بتكبير التحويل الهندسي المحلي بالمقادير المحددة بالترتيب المحدد. |
| [SetBlendTriangularShape](../../aspose.drawing.drawing2d/pathgradientbrush/setblendtriangularshape/#setblendtriangularshape)(float) | ينشئ تدرجًا بلون مركزي وتناقصًا خطيًا إلى لون محيط واحد. |
| [SetBlendTriangularShape](../../aspose.drawing.drawing2d/pathgradientbrush/setblendtriangularshape/#setblendtriangularshape_1)(float, float) | ينشئ تدرجًا بلون مركزي وتناقصًا خطيًا إلى كل لون محيط. |
| [SetSigmaBellShape](../../aspose.drawing.drawing2d/pathgradientbrush/setsigmabellshape/#setsigmabellshape)(float) | ينشئ فرشاة تدرج تغير اللون بدءًا من مركز المسار إلى حدوده الخارجية. الانتقال من لون إلى آخر يعتمد على منحنى على شكل جرس. |
| [SetSigmaBellShape](../../aspose.drawing.drawing2d/pathgradientbrush/setsigmabellshape/#setsigmabellshape_1)(float, float) | ينشئ فرشاة تدرج تغير اللون بدءًا من مركز المسار إلى حدوده الخارجية. الانتقال من لون إلى آخر يعتمد على منحنى على شكل جرس. |
| [TranslateTransform](../../aspose.drawing.drawing2d/pathgradientbrush/translatetransform/#translatetransform)(float, float) | يطبق الترجمة المحددة على التحويل الهندسي المحلي. هذه الطريقة تسبق الترجمة إلى التحويل. |
| [TranslateTransform](../../aspose.drawing.drawing2d/pathgradientbrush/translatetransform/#translatetransform_1)(float, float, MatrixOrder) | يطبق الترجمة المحددة على التحويل الهندسي المحلي بالترتيب المحدد. |

### انظر أيضًا

* class [Brush](../../aspose.drawing/brush/)
* namespace [Aspose.Drawing.Drawing2D](../../aspose.drawing.drawing2d/)
* assembly [Aspose.Drawing.Common](../../)


