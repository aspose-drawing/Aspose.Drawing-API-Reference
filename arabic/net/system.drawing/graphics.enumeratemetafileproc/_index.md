---
title: "المندوب Graphics.EnumerateMetafileProc"
second_title: "مرجع API لـ Aspose.Drawing لـ .NET"
description: "يوفر طريقة رد نداء لطريقة EnumerateMetafile"
type: docs
weight: 540
url: /ar/net/system.drawing/graphics.enumeratemetafileproc/
---
## Graphics.EnumerateMetafileProc delegate

يوفر طريقة رد نداء لطريقة [`EnumerateMetafile`](../graphics/enumeratemetafile/).

```csharp
public delegate bool EnumerateMetafileProc(EmfPlusRecordType recordType, int flags, int dataSize, 
    IntPtr data, PlayRecordCallback callbackData);
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| recordType | EmfPlusRecordType | عضو من تعداد [`EmfPlusRecordType`](../../system.drawing.imaging/emfplusrecordtype/) الذي يحدد نوع سجل ملف الميتا. |
| علامات | Int32 | مجموعة من العلامات التي تحدد خصائص السجل. |
| dataSize | Int32 | عدد البايتات في بيانات السجل. |
| البيانات | IntPtr | مؤشر إلى مخزن يحتوي على بيانات السجل. |
| callbackData | PlayRecordCallback | المعامل غير مستخدم. |

### قيمة الإرجاع

أرجع true إذا كنت تريد الاستمرار في تعداد السجلات؛ وإلا false.

### انظر أيضًا

* enum [EmfPlusRecordType](../../system.drawing.imaging/emfplusrecordtype/)
* delegate [PlayRecordCallback](../../system.drawing.imaging/playrecordcallback/)
* class [Graphics](../graphics/)
* namespace [System.Drawing](../../system.drawing/)
* assembly [Aspose.Drawing](../../)


