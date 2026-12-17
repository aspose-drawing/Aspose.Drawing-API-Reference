---
title: "المندوب Graphics.EnumerateMetafileProc"
second_title: "مرجع API لـ Aspose.Drawing لـ .NET"
description: "يوفر طريقة رد نداء لطريقة EnumerateMetafile"
type: docs
weight: 520
url: /ar/net/aspose.drawing/graphics.enumeratemetafileproc/
---
## Graphics.EnumerateMetafileProc delegate

يوفر طريقة رد نداء لطريقة [`EnumerateMetafile`](../graphics/enumeratemetafile/).

```csharp
public delegate bool EnumerateMetafileProc(EmfPlusRecordType recordType, int flags, int dataSize, 
    IntPtr data, PlayRecordCallback callbackData);
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| recordType | EmfPlusRecordType | عضو في تعداد [`EmfPlusRecordType`](../../aspose.drawing.imaging/emfplusrecordtype/) الذي يحدد نوع سجل الميتافايل. |
| علامات | Int32 | مجموعة من العلامات التي تحدد خصائص السجل. |
| dataSize | Int32 | عدد البايتات في بيانات السجل. |
| البيانات | IntPtr | مؤشر إلى مخزن يحتوي على بيانات السجل. |
| callbackData | PlayRecordCallback | المعامل غير مستخدم. |

### قيمة الإرجاع

أرجع true إذا كنت تريد الاستمرار في تعداد السجلات؛ وإلا false.

### انظر أيضًا

* enum [EmfPlusRecordType](../../aspose.drawing.imaging/emfplusrecordtype/)
* delegate [PlayRecordCallback](../../aspose.drawing.imaging/playrecordcallback/)
* class [Graphics](../graphics/)
* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


