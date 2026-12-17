---
title: "Image.GetThumbnailImage"
second_title: "مرجع API لـ Aspose.Drawing لـ .NET"
description: "طريقة Image. تُرجع صورة مصغرة لهذا Image"
type: docs
weight: 230
url: /ar/net/aspose.drawing/image/getthumbnailimage/
---
## Image.GetThumbnailImage method

يعيد صورة مصغرة لهذه Image.

```csharp
public Image GetThumbnailImage(int thumbWidth, int thumbHeight, GetThumbnailImageAbort callback, 
    IntPtr callbackData)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| thumbWidth | Int32 | العرض، بوحدات البكسل، لصورة المصغرة المطلوبة. |
| thumbHeight | Int32 | الارتفاع، بوحدات البكسل، لصورة المصغرة المطلوبة. |
| callback | GetThumbnailImageAbort | مُفَوَّض [`GetThumbnailImageAbort`](../../image.getthumbnailimageabort/). ملاحظة: يجب عليك إنشاء مُفَوَّض وتمرير مرجع إلى المُفَوَّد كمعامل *callback*، لكن المُفَوَّد غير مستخدم. |
| callbackData | IntPtr | يجب أن تكون صفر. |

### قيمة الإرجاع

Image تمثل الصورة المصغرة.

### انظر أيضًا

* delegate [GetThumbnailImageAbort](../../image.getthumbnailimageabort/)
* class [Image](../)
* namespace [Aspose.Drawing](../../image/)
* assembly [Aspose.Drawing.Common](../../../)


