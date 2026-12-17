---
title: "الفئة ImageAttributes"
second_title: "مرجع API لـ Aspose.Drawing لـ .NET"
description: "الفئة System.Drawing.Imaging.ImageAttributes. تحتوي على معلومات حول كيفية تعديل ألوان bitmap و metafile أثناء العرض"
type: docs
weight: 730
url: /ar/net/system.drawing.imaging/imageattributes/
---
## ImageAttributes class

يحتوي على معلومات حول كيفية تعديل ألوان bitmap و metafile أثناء التصيير.

```csharp
public sealed class ImageAttributes : ICloneable, IDisposable
```

## المنشئات

| الاسم | الوصف |
| --- | --- |
| [ImageAttributes](imageattributes/)() | المنشئ الافتراضي. |

## الطرق

| الاسم | الوصف |
| --- | --- |
| [ClearBrushRemapTable](../../system.drawing.imaging/imageattributes/clearbrushremaptable/)() | يمسح جدول إعادة تعيين ألوان الفرش لهذا الكائن ImageAttributes. |
| [ClearColorKey](../../system.drawing.imaging/imageattributes/clearcolorkey/#clearcolorkey)() | يمسح مفتاح اللون (نطاق الشفافية) للفئة الافتراضية. |
| [ClearColorKey](../../system.drawing.imaging/imageattributes/clearcolorkey/#clearcolorkey_1)(ColorAdjustType) | يمسح مفتاح اللون (نطاق الشفافية) لفئة محددة. |
| [ClearColorMatrix](../../system.drawing.imaging/imageattributes/clearcolormatrix/#clearcolormatrix)() | يمسح مصفوفة تعديل اللون للفئة الافتراضية. |
| [ClearColorMatrix](../../system.drawing.imaging/imageattributes/clearcolormatrix/#clearcolormatrix_1)(ColorAdjustType) | يمسح مصفوفة تعديل اللون لفئة محددة. |
| [ClearGamma](../../system.drawing.imaging/imageattributes/cleargamma/#cleargamma)() | يعطل تصحيح غاما للفئة الافتراضية. |
| [ClearGamma](../../system.drawing.imaging/imageattributes/cleargamma/#cleargamma_1)(ColorAdjustType) | يعطل تصحيح غاما لفئة محددة. |
| [ClearNoOp](../../system.drawing.imaging/imageattributes/clearnoop/#clearnoop)() | يمسح إعداد NoOp للفئة الافتراضية. |
| [ClearNoOp](../../system.drawing.imaging/imageattributes/clearnoop/#clearnoop_1)(ColorAdjustType) | يمسح إعداد NoOp لفئة محددة. |
| [ClearOutputChannel](../../system.drawing.imaging/imageattributes/clearoutputchannel/#clearoutputchannel)() | يمسح إعداد قناة الإخراج CMYK (سماوي-ماجنتا-أصفر-أسود) للفئة الافتراضية. |
| [ClearOutputChannel](../../system.drawing.imaging/imageattributes/clearoutputchannel/#clearoutputchannel_1)(ColorAdjustType) | يمسح إعداد قناة الإخراج (سماوي-ماجنتا-أصفر-أسود) لفئة محددة. |
| [ClearOutputChannelColorProfile](../../system.drawing.imaging/imageattributes/clearoutputchannelcolorprofile/#clearoutputchannelcolorprofile)() | يمسح إعداد ملف تعريف لون قناة الإخراج للفئة الافتراضية. |
| [ClearOutputChannelColorProfile](../../system.drawing.imaging/imageattributes/clearoutputchannelcolorprofile/#clearoutputchannelcolorprofile_1)(ColorAdjustType) | يمسح إعداد ملف تعريف لون قناة الإخراج لفئة محددة. |
| [ClearRemapTable](../../system.drawing.imaging/imageattributes/clearremaptable/#clearremaptable)() | يمسح جدول إعادة تعيين اللون للفئة الافتراضية. |
| [ClearRemapTable](../../system.drawing.imaging/imageattributes/clearremaptable/#clearremaptable_1)(ColorAdjustType) | يمسح جدول إعادة تعيين اللون لفئة محددة. |
| [ClearThreshold](../../system.drawing.imaging/imageattributes/clearthreshold/#clearthreshold)() | يمسح قيمة العتبة للفئة الافتراضية. |
| [ClearThreshold](../../system.drawing.imaging/imageattributes/clearthreshold/#clearthreshold_1)(ColorAdjustType) | يمسح قيمة العتبة لفئة محددة. |
| [Clone](../../system.drawing.imaging/imageattributes/clone/)() | ينشئ نسخة مطابقة من كائن ImageAttributes هذا. |
| [Dispose](../../system.drawing.imaging/imageattributes/dispose/)() | يطلق جميع الموارد المستخدمة من قبل كائن ImageAttributes هذا. |
| [GetAdjustedPalette](../../system.drawing.imaging/imageattributes/getadjustedpalette/)(ColorPalette, ColorAdjustType) | يضبط الألوان في لوحة الألوان وفقًا لإعدادات الضبط لفئة محددة. |
| [SetBrushRemapTable](../../system.drawing.imaging/imageattributes/setbrushremaptable/)(ColorMap[]) | يضبط جدول إعادة تعيين الألوان لفئة الفرشاة. |
| [SetColorKey](../../system.drawing.imaging/imageattributes/setcolorkey/#setcolorkey)(Color, Color) | يضبط مفتاح اللون للفئة الافتراضية. |
| [SetColorKey](../../system.drawing.imaging/imageattributes/setcolorkey/#setcolorkey_1)(Color, Color, ColorAdjustType) | يضبط مفتاح اللون (نطاق الشفافية) لفئة محددة. |
| [SetColorMatrices](../../system.drawing.imaging/imageattributes/setcolormatrices/#setcolormatrices)(ColorMatrix, ColorMatrix) | يضبط مصفوفة تعديل اللون ومصفوفة تعديل التدرج الرمادي للفئة الافتراضية. |
| [SetColorMatrices](../../system.drawing.imaging/imageattributes/setcolormatrices/#setcolormatrices_1)(ColorMatrix, ColorMatrix, ColorMatrixFlag) | يضبط مصفوفة تعديل اللون ومصفوفة تعديل التدرج الرمادي للفئة الافتراضية. |
| [SetColorMatrices](../../system.drawing.imaging/imageattributes/setcolormatrices/#setcolormatrices_2)(ColorMatrix, ColorMatrix, ColorMatrixFlag, ColorAdjustType) | يضبط مصفوفة تعديل اللون ومصفوفة تعديل التدرج الرمادي لفئة محددة. |
| [SetColorMatrix](../../system.drawing.imaging/imageattributes/setcolormatrix/#setcolormatrix)(ColorMatrix) | يضبط مصفوفة تعديل اللون للفئة الافتراضية. |
| [SetColorMatrix](../../system.drawing.imaging/imageattributes/setcolormatrix/#setcolormatrix_1)(ColorMatrix, ColorMatrixFlag) | يضبط مصفوفة تعديل اللون للفئة الافتراضية. |
| [SetColorMatrix](../../system.drawing.imaging/imageattributes/setcolormatrix/#setcolormatrix_2)(ColorMatrix, ColorMatrixFlag, ColorAdjustType) | يضبط مصفوفة تعديل اللون لفئة محددة. |
| [SetGamma](../../system.drawing.imaging/imageattributes/setgamma/#setgamma)(float) | يضبط قيمة غاما للفئة الافتراضية. |
| [SetGamma](../../system.drawing.imaging/imageattributes/setgamma/#setgamma_1)(float, ColorAdjustType) | يضبط قيمة غاما لفئة محددة. |
| [SetNoOp](../../system.drawing.imaging/imageattributes/setnoop/#setnoop)() | يعطل تعديل اللون للفئة الافتراضية. يمكنك استدعاء طريقة [`ClearNoOp`](./clearnoop/) لإعادة تعيين إعدادات تعديل اللون التي كانت سارية قبل استدعاء طريقة [`SetNoOp`](./setnoop/). |
| [SetNoOp](../../system.drawing.imaging/imageattributes/setnoop/#setnoop_1)(ColorAdjustType) | يعطل تعديل اللون لفئة محددة. يمكنك استدعاء طريقة [`ClearNoOp`](./clearnoop/) لإعادة تعيين إعدادات تعديل اللون التي كانت سارية قبل استدعاء طريقة [`SetNoOp`](./setnoop/). |
| [SetOutputChannel](../../system.drawing.imaging/imageattributes/setoutputchannel/#setoutputchannel)(ColorChannelFlag) | يضبط قناة الإخراج CMYK (سماوي-ماجنتا-أصفر-أسود) للفئة الافتراضية. |
| [SetOutputChannel](../../system.drawing.imaging/imageattributes/setoutputchannel/#setoutputchannel_1)(ColorChannelFlag, ColorAdjustType) | يضبط قناة الإخراج CMYK (سماوي-ماجنتا-أصفر-أسود) لفئة محددة. |
| [SetOutputChannelColorProfile](../../system.drawing.imaging/imageattributes/setoutputchannelcolorprofile/#setoutputchannelcolorprofile)(string) | يضبط ملف تعريف ألوان قناة الإخراج للفئة الافتراضية. |
| [SetOutputChannelColorProfile](../../system.drawing.imaging/imageattributes/setoutputchannelcolorprofile/#setoutputchannelcolorprofile_1)(string, ColorAdjustType) | يضبط ملف تعريف ألوان قناة الإخراج لفئة محددة. |
| [SetRemapTable](../../system.drawing.imaging/imageattributes/setremaptable/#setremaptable)(ColorMap[]) | يضبط جدول إعادة تعيين الألوان للفئة الافتراضية. |
| [SetRemapTable](../../system.drawing.imaging/imageattributes/setremaptable/#setremaptable_1)(ColorMap[], ColorAdjustType) | يضبط جدول إعادة تعيين الألوان لفئة محددة. |
| [SetThreshold](../../system.drawing.imaging/imageattributes/setthreshold/#setthreshold)(float) | يضبط العتبة (نطاق الشفافية) للفئة الافتراضية. |
| [SetThreshold](../../system.drawing.imaging/imageattributes/setthreshold/#setthreshold_1)(float, ColorAdjustType) | يضبط العتبة (نطاق الشفافية) لفئة محددة. |
| [SetWrapMode](../../system.drawing.imaging/imageattributes/setwrapmode/#setwrapmode)(WrapMode) | يضبط وضع الالتفاف المستخدم لتحديد كيفية تكرار النسيج عبر شكل، أو عند حدود الشكل. يتم تكرار النسيج عبر الشكل لملئه عندما يكون النسيج أصغر من الشكل الذي يتم ملئه. |
| [SetWrapMode](../../system.drawing.imaging/imageattributes/setwrapmode/#setwrapmode_1)(WrapMode, Color) | يضبط وضع الالتفاف واللون المستخدم لتحديد كيفية تغطية القوام على شكل، أو عند حدود الشكل. يتم تغطية القوام على الشكل لملئه عندما يكون القوام أصغر من الشكل الذي يتم تعبئته. |
| [SetWrapMode](../../system.drawing.imaging/imageattributes/setwrapmode/#setwrapmode_2)(WrapMode, Color, bool) | يضبط وضع الالتفاف واللون المستخدم لتحديد كيفية تغطية القوام على شكل، أو عند حدود الشكل. يتم تغطية القوام على الشكل لملئه عندما يكون القوام أصغر من الشكل الذي يتم تعبئته. |

### انظر أيضًا

* namespace [System.Drawing.Imaging](../../system.drawing.imaging/)
* assembly [Aspose.Drawing](../../)


