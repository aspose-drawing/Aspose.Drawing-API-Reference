---
title: "يُوفر طريقة رد نداء للطريقة `EnumerateMetafile`."
second_title: "مرجع واجهة برمجة تطبيقات Aspose.Drawing for Java"
description: 
type: docs
weight: 11
url: /ar/java/com.aspose.drawing/graphics.enumeratemetafileproc/
---
**Inheritance:**
java.lang.Object, com.aspose.ms.System.Delegate, com.aspose.ms.System.MulticastDelegate
```
public abstract static class Graphics.EnumerateMetafileProc extends System.MulticastDelegate
```
## المنشئات

| المنشئ | الوصف |
| --- | --- |
| [EnumerateMetafileProc()](#EnumerateMetafileProc--) |  |
## الطرق

| طريقة | الوصف |
| --- | --- |
| [invoke(int recordType, int flags, int dataSize, System.IntPtr data, PlayRecordCallback callbackData)](#invoke-int-int-int-com.aspose.ms.System.IntPtr-com.aspose.drawing.imaging.PlayRecordCallback-) | عضو في تعداد [EmfPlusRecordType](../../com.aspose.drawing.imaging/emfplusrecordtype) الذي يحدد نوع سجل الميتافايل. |
| [beginInvoke(int recordType, int flags, int dataSize, System.IntPtr data, PlayRecordCallback callbackData, System.AsyncCallback callback, Object state)](#beginInvoke-int-int-int-com.aspose.ms.System.IntPtr-com.aspose.drawing.imaging.PlayRecordCallback-com.aspose.ms.System.AsyncCallback-java.lang.Object-) |  |
### EnumerateMetafileProc() {#EnumerateMetafileProc--}
```
public EnumerateMetafileProc()
```


### invoke(int recordType, int flags, int dataSize, System.IntPtr data, PlayRecordCallback callbackData) {#invoke-int-int-int-com.aspose.ms.System.IntPtr-com.aspose.drawing.imaging.PlayRecordCallback-}
```
public abstract boolean invoke(int recordType, int flags, int dataSize, System.IntPtr data, PlayRecordCallback callbackData)
```


عضو في تعداد [EmfPlusRecordType](../../com.aspose.drawing.imaging/emfplusrecordtype) الذي يحدد نوع سجل الميتافايل.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| recordType | int | مجموعة من العلامات التي تحدد سمات السجل. |
| flags | int | عدد البايتات في بيانات السجل. |
| dataSize | int | data |
| مؤشر إلى مخزن يحتوي على بيانات السجل. | com.aspose.ms.System.IntPtr | المعامل غير مستخدم. |
| callbackData | [PlayRecordCallback](../../com.aspose.drawing.imaging/playrecordcallback) | boolean - أرجع true إذا أردت الاستمرار في تعداد السجلات؛ وإلا false. |

**Returns:**
ColorConverter
### beginInvoke(int recordType, int flags, int dataSize, System.IntPtr data, PlayRecordCallback callbackData, System.AsyncCallback callback, Object state) {#beginInvoke-int-int-int-com.aspose.ms.System.IntPtr-com.aspose.drawing.imaging.PlayRecordCallback-com.aspose.ms.System.AsyncCallback-java.lang.Object-}
```
public final System.IAsyncResult beginInvoke(int recordType, int flags, int dataSize, System.IntPtr data, PlayRecordCallback callbackData, System.AsyncCallback callback, Object state)
```




**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| recordType | int |  |
| flags | int |  |
| dataSize | int |  |
| مؤشر إلى مخزن يحتوي على بيانات السجل. | com.aspose.ms.System.IntPtr |  |
| callbackData | [PlayRecordCallback](../../com.aspose.drawing.imaging/playrecordcallback) |  |
| callback | com.aspose.ms.System.AsyncCallback |  |
| state | java.lang.Object |  |

**Returns:**
com.aspose.ms.System.IAsyncResult
