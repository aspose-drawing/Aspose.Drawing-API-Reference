---
title: "تعداد ImageLockMode"
second_title: "مرجع API لـ Aspose.Drawing لـ .NET"
description: "تعداد Aspose.Drawing.Imaging.ImageLockMode. يحدد العلامات التي تُمرَّر إلى معلمة flags في طريقة LockBits. تقوم طريقة LockBits بقفل جزء من الصورة بحيث يمكنك قراءة أو كتابة بيانات البكسل."
type: docs
weight: 750
url: /ar/net/aspose.drawing.imaging/imagelockmode/
---
## ImageLockMode enumeration

يحدد العلامات التي تُمرَّر إلى معلمة flags في طريقة [`LockBits`](../../aspose.drawing/bitmap/lockbits/). تقوم طريقة [`LockBits`](../../aspose.drawing/bitmap/lockbits/) بقفل جزء من الصورة بحيث يمكنك قراءة أو كتابة بيانات البكسل.

```csharp
public enum ImageLockMode
```

### القيم

| الاسم | القيمة | الوصف |
| --- | --- | --- |
| ReadOnly | `1` | يحدد أن جزءًا من الصورة مقفل للقراءة. |
| WriteOnly | `2` | يحدد أن جزءًا من الصورة مقفل للكتابة. |
| ReadWrite | `3` | يحدد أن جزءًا من الصورة مقفل للقراءة أو الكتابة. |
| UserInputBuffer | `4` | يحدد أن الذاكرة المؤقتة المستخدمة لقراءة أو كتابة بيانات البكسل يتم تخصيصها من قبل المستخدم. إذا تم تعيين هذه العلامة، فإن معامل *flags* لطريقة [`LockBits`](../../aspose.drawing/bitmap/lockbits/) يعمل كمعامل إدخال (وربما كمعامل إخراج). إذا تم إلغاء تعيين هذه العلامة، فإن معامل *flags* يعمل فقط كمعامل إخراج. |

### انظر أيضًا

* namespace [Aspose.Drawing.Imaging](../../aspose.drawing.imaging/)
* assembly [Aspose.Drawing.Common](../../)


