---
title: "الفئة ColorMatrix"
second_title: "مرجع API لـ Aspose.Drawing لـ .NET"
description: "فئة System.Drawing.Imaging.ColorMatrix. تُعرّف مصفوفة 5 × 5 تحتوي على إحداثيات مساحة RGBA. عدة طرق في فئة ImageAttributes تُعدل ألوان الصورة باستخدام مصفوفة ألوان. لا يمكن وراثة هذه الفئة."
type: docs
weight: 630
url: /ar/net/system.drawing.imaging/colormatrix/
---
## ColorMatrix class

يعرّف مصفوفة 5 × 5 تحتوي على إحداثيات مساحة RGBA. تعدّل عدة طرق في فئة ImageAttributes ألوان الصورة باستخدام مصفوفة ألوان. لا يمكن وراثة هذه الفئة.

```csharp
public sealed class ColorMatrix
```

## المنشئات

| الاسم | الوصف |
| --- | --- |
| [ColorMatrix](colormatrix/#constructor)() | ينشئ مثيلاً جديداً للفئة `ColorMatrix`. |
| [ColorMatrix](colormatrix/#constructor_1)(float[][]) | ينشئ مثيلاً جديداً للفئة `ColorMatrix` باستخدام العناصر في المصفوفة المحددة *newColorMatrix*. |

## الخصائص

| الاسم | الوصف |
| --- | --- |
| [Item](../../system.drawing.imaging/colormatrix/item/) { get; set; } | يحصل أو يعيّن العنصر في الصف والعمود المحددين في ColorMatrix. |
| [Matrix00](../../system.drawing.imaging/colormatrix/matrix00/) { get; set; } | يحصل أو يعيّن العنصر في الصف 0 (صفر) والعمود 0 في هذه ColorMatrix. |
| [Matrix01](../../system.drawing.imaging/colormatrix/matrix01/) { get; set; } | يحصل أو يعيّن العنصر في الصف 0 (صفر) والعمود الأول في هذه ColorMatrix. |
| [Matrix02](../../system.drawing.imaging/colormatrix/matrix02/) { get; set; } | يحصل أو يعيّن العنصر في الصف 0 (صفر) والعمود الثاني في هذه ColorMatrix. |
| [Matrix03](../../system.drawing.imaging/colormatrix/matrix03/) { get; set; } | يحصل أو يعيّن العنصر في الصف 0 (صفر) والعمود الثالث في هذه ColorMatrix. |
| [Matrix04](../../system.drawing.imaging/colormatrix/matrix04/) { get; set; } | يحصل أو يعيّن العنصر في الصف 0 (صفر) والعمود الرابع في هذه ColorMatrix. |
| [Matrix10](../../system.drawing.imaging/colormatrix/matrix10/) { get; set; } | يحصل أو يعيّن العنصر في الصف الأول والعمود 0 (صفر) في هذه ColorMatrix. |
| [Matrix11](../../system.drawing.imaging/colormatrix/matrix11/) { get; set; } | يحصل أو يعيّن العنصر في الصف الأول والعمود الأول في هذه ColorMatrix. |
| [Matrix12](../../system.drawing.imaging/colormatrix/matrix12/) { get; set; } | يحصل أو يعيّن العنصر في الصف الأول والعمود الثاني في هذه ColorMatrix. |
| [Matrix13](../../system.drawing.imaging/colormatrix/matrix13/) { get; set; } | يحصل أو يعيّن العنصر في الصف الأول والعمود الثالث في هذه ColorMatrix. |
| [Matrix14](../../system.drawing.imaging/colormatrix/matrix14/) { get; set; } | يحصل أو يعيّن العنصر في الصف الأول والعمود الرابع في هذه ColorMatrix. |
| [Matrix20](../../system.drawing.imaging/colormatrix/matrix20/) { get; set; } | يحصل أو يعيّن العنصر في الصف الثاني والعمود 0 (صفر) في هذه ColorMatrix. |
| [Matrix21](../../system.drawing.imaging/colormatrix/matrix21/) { get; set; } | يحصل أو يعيّن العنصر في الصف الثاني والعمود الأول في هذه ColorMatrix. |
| [Matrix22](../../system.drawing.imaging/colormatrix/matrix22/) { get; set; } | يحصل أو يعيّن العنصر في الصف الثاني والعمود الثاني في هذه ColorMatrix. |
| [Matrix23](../../system.drawing.imaging/colormatrix/matrix23/) { get; set; } | يحصل أو يعيّن العنصر في الصف الثاني والعمود الثالث في هذه ColorMatrix. |
| [Matrix24](../../system.drawing.imaging/colormatrix/matrix24/) { get; set; } | يحصل أو يعيّن العنصر في الصف الثاني والعمود الرابع في هذه ColorMatrix. |
| [Matrix30](../../system.drawing.imaging/colormatrix/matrix30/) { get; set; } | يحصل أو يعيّن العنصر في الصف الثالث والعمود 0 (صفر) في هذه ColorMatrix. |
| [Matrix31](../../system.drawing.imaging/colormatrix/matrix31/) { get; set; } | يحصل أو يعيّن العنصر في الصف الثالث والعمود الأول في هذه ColorMatrix. |
| [Matrix32](../../system.drawing.imaging/colormatrix/matrix32/) { get; set; } | يحصل أو يعيّن العنصر في الصف الثالث والعمود الثاني في هذه ColorMatrix. |
| [Matrix33](../../system.drawing.imaging/colormatrix/matrix33/) { get; set; } | يحصل أو يعيّن العنصر في الصف الثالث والعمود الثالث في هذه ColorMatrix. |
| [Matrix34](../../system.drawing.imaging/colormatrix/matrix34/) { get; set; } | يحصل أو يعيّن العنصر في الصف الثالث والعمود الرابع من هذه ColorMatrix. |
| [Matrix40](../../system.drawing.imaging/colormatrix/matrix40/) { get; set; } | يحصل أو يعيّن العنصر في الصف الرابع والعمود 0 (صفر) من هذه ColorMatrix. |
| [Matrix41](../../system.drawing.imaging/colormatrix/matrix41/) { get; set; } | يحصل أو يعيّن العنصر في الصف الرابع والعمود الأول من هذه T:.ColorMatrix. |
| [Matrix42](../../system.drawing.imaging/colormatrix/matrix42/) { get; set; } | يحصل أو يعيّن العنصر في الصف الرابع والعمود الثاني من هذه ColorMatrix. |
| [Matrix43](../../system.drawing.imaging/colormatrix/matrix43/) { get; set; } | يحصل أو يعيّن العنصر في الصف الرابع والعمود الثالث من هذه ColorMatrix. |
| [Matrix44](../../system.drawing.imaging/colormatrix/matrix44/) { get; set; } | يحصل أو يعيّن العنصر في الصف الرابع والعمود الرابع من هذه ColorMatrix. |

### انظر أيضًا

* namespace [System.Drawing.Imaging](../../system.drawing.imaging/)
* assembly [Aspose.Drawing](../../)


