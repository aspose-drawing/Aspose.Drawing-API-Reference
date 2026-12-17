---
title: "الفئة PathGradientBrush"
second_title: "مرجع API لـ Aspose.Drawing لـ .NET"
description: "System.Drawing.Drawing2D.PathGradientBrush class. يضم كائن Brush يملأ داخل كائن GraphicsPath بتدرج. لا يمكن وراثة هذه الفئة"
type: docs
weight: 390
url: /ar/net/system.drawing.drawing2d/pathgradientbrush/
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
| [Blend](../../system.drawing.drawing2d/pathgradientbrush/blend/) { get; set; } | يحصل أو يعيّن كائن Blend يحدد المواضع والعوامل التي تُعرّف انخفاضًا مخصصًا للتدرج. |
| [CenterColor](../../system.drawing.drawing2d/pathgradientbrush/centercolor/) { get; set; } | يحصل أو يضبط اللون في مركز تدرج المسار. |
| [CenterPoint](../../system.drawing.drawing2d/pathgradientbrush/centerpoint/) { get; set; } | يحصل أو يضبط نقطة المركز لتدرج المسار. |
| [FocusScales](../../system.drawing.drawing2d/pathgradientbrush/focusscales/) { get; set; } | يحصل أو يضبط نقطة التركيز لتقليل التدرج. |
| [InterpolationColors](../../system.drawing.drawing2d/pathgradientbrush/interpolationcolors/) { get; set; } | يحصل أو يعيّن كائن ColorBlend يحدد تدرجًا خطيًا متعدد الألوان. |
| [Rectangle](../../system.drawing.drawing2d/pathgradientbrush/rectangle/) { get; } | يحصل على مستطيل الحد لهذا PathGradientBrush. |
| [SurroundColors](../../system.drawing.drawing2d/pathgradientbrush/surroundcolors/) { get; set; } | يحصل أو يضبط مصفوفة من الألوان التي تتطابق مع النقاط في المسار الذي يملأه هذا PathGradientBrush. |
| [Transform](../../system.drawing.drawing2d/pathgradientbrush/transform/) { get; set; } | يحصل أو يضبط نسخة من الـ Matrix التي تحدد تحويلًا هندسيًا محليًا لهذا PathGradientBrush. |
| [WrapMode](../../system.drawing.drawing2d/pathgradientbrush/wrapmode/) { get; set; } | يحصل أو يضبط WrapMode الذي يشير إلى وضع الالتفاف لهذا PathGradientBrush. |

## الطرق

| الاسم | الوصف |
| --- | --- |
| override [Clone](../../system.drawing.drawing2d/pathgradientbrush/clone/)() | ينشئ نسخة مطابقة تمامًا من هذا PathGradientBrush. |
| [Dispose](../../system.drawing/brush/dispose/)() | يطلق جميع الموارد المستخدمة بواسطة هذا الكائن Brush. |
| [MultiplyTransform](../../system.drawing.drawing2d/pathgradientbrush/multiplytransform/#multiplytransform)(Matrix) | يقوم بتحديث مصفوفة التحويل للفرشاة بالنتيجة الناتجة عن ضرب مصفوفة التحويل للفرشاة في مصفوفة أخرى. |
| [MultiplyTransform](../../system.drawing.drawing2d/pathgradientbrush/multiplytransform/#multiplytransform_1)(Matrix, MatrixOrder) | يقوم بتحديث مصفوفة التحويل للفرشاة بالنتيجة الناتجة عن ضرب مصفوفة التحويل للفرشاة في مصفوفة أخرى. |
| [ResetTransform](../../system.drawing.drawing2d/pathgradientbrush/resettransform/)() | يعيد تعيين خاصية Transform إلى الهوية. |
| [RotateTransform](../../system.drawing.drawing2d/pathgradientbrush/rotatetransform/#rotatetransform)(float) | يدور التحويل الهندسي المحلي بالمقدار المحدد. تُلحق هذه الطريقة الدوران إلى التحويل. |
| [RotateTransform](../../system.drawing.drawing2d/pathgradientbrush/rotatetransform/#rotatetransform_1)(float, MatrixOrder) | يدور التحويل الهندسي المحلي بالمقدار المحدد بالترتيب المحدد. |
| [ScaleTransform](../../system.drawing.drawing2d/pathgradientbrush/scaletransform/#scaletransform)(float, float) | يقوم بتكبير التحويل الهندسي المحلي بالمقادير المحددة. تُلحق هذه الطريقة مصفوفة التكبير إلى التحويل. |
| [ScaleTransform](../../system.drawing.drawing2d/pathgradientbrush/scaletransform/#scaletransform_1)(float, float, MatrixOrder) | يقوم بتكبير التحويل الهندسي المحلي بالمقادير المحددة بالترتيب المحدد. |
| [SetBlendTriangularShape](../../system.drawing.drawing2d/pathgradientbrush/setblendtriangularshape/#setblendtriangularshape)(float) | ينشئ تدرجًا بلون مركزي وتناقصًا خطيًا إلى لون محيط واحد. |
| [SetBlendTriangularShape](../../system.drawing.drawing2d/pathgradientbrush/setblendtriangularshape/#setblendtriangularshape_1)(float, float) | ينشئ تدرجًا بلون مركزي وتناقصًا خطيًا إلى كل لون محيط. |
| [SetSigmaBellShape](../../system.drawing.drawing2d/pathgradientbrush/setsigmabellshape/#setsigmabellshape)(float) | ينشئ فرشاة تدرج تغير اللون بدءًا من مركز المسار إلى حدوده الخارجية. الانتقال من لون إلى آخر يعتمد على منحنى على شكل جرس. |
| [SetSigmaBellShape](../../system.drawing.drawing2d/pathgradientbrush/setsigmabellshape/#setsigmabellshape_1)(float, float) | ينشئ فرشاة تدرج تغير اللون بدءًا من مركز المسار إلى حدوده الخارجية. الانتقال من لون إلى آخر يعتمد على منحنى على شكل جرس. |
| [TranslateTransform](../../system.drawing.drawing2d/pathgradientbrush/translatetransform/#translatetransform)(float, float) | يطبق الترجمة المحددة على التحويل الهندسي المحلي. هذه الطريقة تسبق الترجمة إلى التحويل. |
| [TranslateTransform](../../system.drawing.drawing2d/pathgradientbrush/translatetransform/#translatetransform_1)(float, float, MatrixOrder) | يطبق الترجمة المحددة على التحويل الهندسي المحلي بالترتيب المحدد. |

### انظر أيضًا

* class [Brush](../../system.drawing/brush/)
* namespace [System.Drawing.Drawing2D](../../system.drawing.drawing2d/)
* assembly [Aspose.Drawing](../../)


