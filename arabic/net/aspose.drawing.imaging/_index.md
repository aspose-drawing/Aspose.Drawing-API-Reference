---
title: "Aspose.Drawing.Imaging"
second_title: "مرجع API لـ Aspose.Drawing لـ .NET"
description: 
type: docs
weight: 3
url: /ar/net/aspose.drawing.imaging/
---


## الفئات

| فئة | الوصف |
| --- | --- |
| [BitmapData](./bitmapdata/) | يحدد خصائص صورة bitmap. تُستخدم فئة BitmapData بواسطة طريقتي LockBits و UnlockBits في فئة Bitmap. غير قابل للوراثة. |
| [ColorMap](./colormap/) | يعرّف خريطة لتحويل الألوان. تعدّل عدة طرق في فئة ImageAttributes ألوان الصورة باستخدام جدول إعادة تعيين الألوان، وهو مصفوفة من هياكل ColorMap. غير قابل للوراثة. |
| [ColorMatrix](./colormatrix/) | يعرّف مصفوفة 5 × 5 تحتوي على إحداثيات مساحة RGBA. تعدّل عدة طرق في فئة ImageAttributes ألوان الصورة باستخدام مصفوفة ألوان. لا يمكن وراثة هذه الفئة. |
| [ColorPalette](./colorpalette/) | يعرّف مصفوفة من الألوان التي تشكّل لوحة ألوان. الألوان هي ألوان ARGB 32‑بت. غير قابل للوراثة. |
| [Encoder](./encoder/) | كائن Encoder يضم معرفًا فريدًا عالميًا (GUID) يحدد فئة معلمة مشفر الصورة. |
| [EncoderParameter](./encoderparameter/) | يُستخدم لتمرير قيمة أو مصفوفة من القيم إلى مشفر الصورة. |
| [EncoderParameters](./encoderparameters/) | يضم مصفوفة من كائنات EncoderParameter. |
| [FrameDimension](./framedimension/) | يوفر خصائص للحصول على أبعاد إطار الصورة. غير قابل للوراثة. |
| [ImageAttributes](./imageattributes/) | يحتوي على معلومات حول كيفية تعديل ألوان bitmap و metafile أثناء التصيير. |
| [ImageCodecInfo](./imagecodecinfo/) | توفر فئة ImageCodecInfo الأعضاء التخزينية الضرورية والطرق لاسترجاع جميع المعلومات ذات الصلة حول مشفّرات ومفكّكات الصور المثبتة (المعروفة باسم codecs). غير قابل للوراثة. |
| [ImageFormat](./imageformat/) | يحدد تنسيق ملف الصورة. غير قابل للوراثة. |
| [Metafile](./metafile/) | يعرّف ملف ميتافايل رسومي. يحتوي الميتافايل على سجلات تصف تسلسل عمليات الرسوم التي يمكن تسجيلها (إنشاؤها) وتشغيلها مرة أخرى (عرضها). هذه الفئة غير قابلة للوراثة. |
| [MetafileHeader](./metafileheader/) | يحتوي على خصائص ملف Metafile المرتبط. غير قابل للوراثة. |
| [MetaHeader](./metaheader/) | يحتوي على معلومات حول ملف ميتافايل بنسق ويندوز (WMF). |
| [PlayRecordCallback](./playrecordcallback/) | هذا delegate غير مستخدم. للحصول على مثال على تعداد سجلات الميتافايل، راجع [`EnumerateMetafile`](../aspose.drawing/graphics/enumeratemetafile/). |
| [PropertyItem](./propertyitem/) | يضم خاصية بيانات التعريف لتُدرج في ملف الصورة. غير قابل للوراثة. |
| [WmfPlaceableFileHeader](./wmfplaceablefileheader/) | يعرّف ملف ميتافايل قابل للنقل. غير قابل للوراثة. |
## تعداد

| تعداد | الوصف |
| --- | --- |
| [ColorAdjustType](./coloradjusttype/) | يحدد أي كائنات GDI+ تستخدم معلومات تعديل اللون. |
| [ColorChannelFlag](./colorchannelflag/) | يحدد القنوات الفردية في مساحة ألوان CMYK (سماوي، أرجواني، أصفر، أسود). تُستخدم هذه التعدادات بواسطة طرق [`SetOutputChannel`](../aspose.drawing.imaging/imageattributes/setoutputchannel/). |
| [ColorMatrixFlag](./colormatrixflag/) | يحدد أنواع الصور والألوان التي سيتأثر بها إعدادات تعديل اللون وتدرج الرمادي في ImageAttributes. |
| [EmfPlusRecordType](./emfplusrecordtype/) | يحدد الطرق المتاحة للاستخدام مع ملف ميتافايل لقراءة وكتابة أوامر الرسوم. |
| [EmfType](./emftype/) | يحدد طبيعة السجلات التي تُوضع في ملف Metafile المحسّن (EMF). تُستخدم هذه التعدادات بواسطة عدة مُنشئات في فئة Metafile. |
| [EncoderValue](./encodervalue/) | يُستخدم لتحديد قيمة المعامل التي يتم تمريرها إلى مشفر صورة JPEG أو TIFF عند استخدام طرق EncoderParameters) أو EncoderParameters). |
| [ImageFlags](./imageflags/) | يحدد خصائص بيانات البكسل الموجودة في كائن [`Image`](../aspose.drawing/image/). تُعيد الخاصية Flags أحد أعضاء هذا التعداد. يحتوي هذا التعداد على سمة FlagsAttribute التي تسمح بدمج قيم أعضائه بطريقة بتية. |
| [ImageLockMode](./imagelockmode/) | يحدد العلامات التي تُمرَّر إلى معامل flags في طريقة [`LockBits`](../aspose.drawing/bitmap/lockbits/). تقوم طريقة [`LockBits`](../aspose.drawing/bitmap/lockbits/) بقفل جزء من الصورة حتى تتمكن من قراءة أو كتابة بيانات البكسل. |
| [MetafileFrameUnit](./metafileframeunit/) | يحدد وحدة القياس للمستطيل المستخدم لتحديد حجم وموقع ملف الميتا. يتم تحديد ذلك أثناء إنشاء كائن Metafile. |
| [MetafileType](./metafiletype/) | يحدد أنواع ملفات الميتا. |
| [PixelFormat](./pixelformat/) | يحدد تنسيق بيانات اللون لكل بكسل في الصورة. |


