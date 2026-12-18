---
title: "Temsilci Graphics.EnumerateMetafileProc"
second_title: "Aspose.Drawing .NET API Referansı"
description: "EnumerateMetafile yöntemi için bir geri arama yöntemi sağlar."
type: docs
weight: 520
url: /tr/net/aspose.drawing/graphics.enumeratemetafileproc/
---
## Graphics.EnumerateMetafileProc delegate

[`EnumerateMetafile`](../graphics/enumeratemetafile/) yöntemi için bir geri arama yöntemi sağlar.

```csharp
public delegate bool EnumerateMetafileProc(EmfPlusRecordType recordType, int flags, int dataSize, 
    IntPtr data, PlayRecordCallback callbackData);
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| recordType | EmfPlusRecordType | `[`EmfPlusRecordType`](../../aspose.drawing.imaging/emfplusrecordtype/)` sayımının bir üyesi, metafile kaydının türünü belirtir. |
| flags | Int32 | Kaydın özniteliklerini belirten bayrak kümesi. |
| dataSize | Int32 | Kayıt verisindeki bayt sayısı. |
| data | IntPtr | Kayıt verisini içeren bir tamponun işaretçisi. |
| callbackData | PlayRecordCallback | Argüman kullanılmaz. |

### Dönüş Değeri

Kayıtları yinelemeye devam etmek istiyorsanız true döndürün; aksi takdirde false.

### Ayrıca Bakınız

* enum [EmfPlusRecordType](../../aspose.drawing.imaging/emfplusrecordtype/)
* delegate [PlayRecordCallback](../../aspose.drawing.imaging/playrecordcallback/)
* class [Graphics](../graphics/)
* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


