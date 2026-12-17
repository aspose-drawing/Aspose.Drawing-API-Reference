---
title: "委托 Graphics.EnumerateMetafileProc"
second_title: "Aspose.Drawing 适用于 .NET API 参考"
description: "提供 EnumerateMetafile 方法的回调函数。"
type: docs
weight: 520
url: /zh/net/aspose.drawing/graphics.enumeratemetafileproc/
---
## Graphics.EnumerateMetafileProc delegate

提供一个用于 [`EnumerateMetafile`](../graphics/enumeratemetafile/) 方法的回调函数。

```csharp
public delegate bool EnumerateMetafileProc(EmfPlusRecordType recordType, int flags, int dataSize, 
    IntPtr data, PlayRecordCallback callbackData);
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| recordType | EmfPlusRecordType | [`EmfPlusRecordType`](../../aspose.drawing.imaging/emfplusrecordtype/) 枚举的成员，指定元文件记录的类型。 |
| 标志 | Int32 | 指定记录属性的标志集合。 |
| dataSize | Int32 | 记录数据的字节数。 |
| data | IntPtr | 指向包含记录数据的缓冲区的指针。 |
| callbackData | PlayRecordCallback | 此参数未被使用。 |

### 返回值

如果想继续枚举记录则返回 true；否则返回 false。

### 另请参阅

* enum [EmfPlusRecordType](../../aspose.drawing.imaging/emfplusrecordtype/)
* delegate [PlayRecordCallback](../../aspose.drawing.imaging/playrecordcallback/)
* class [Graphics](../graphics/)
* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


