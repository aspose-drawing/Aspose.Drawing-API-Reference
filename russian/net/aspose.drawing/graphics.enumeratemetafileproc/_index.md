---
title: "Делегат Graphics.EnumerateMetafileProc"
second_title: "Aspose.Drawing для .NET Справочник API"
description: "Предоставляет метод обратного вызова для метода EnumerateMetafile."
type: docs
weight: 520
url: /ru/net/aspose.drawing/graphics.enumeratemetafileproc/
---
## Graphics.EnumerateMetafileProc delegate

Предоставляет метод обратного вызова для метода [`EnumerateMetafile`](../graphics/enumeratemetafile/).

```csharp
public delegate bool EnumerateMetafileProc(EmfPlusRecordType recordType, int flags, int dataSize, 
    IntPtr data, PlayRecordCallback callbackData);
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| recordType | EmfPlusRecordType | Элемент перечисления [`EmfPlusRecordType`](../../aspose.drawing.imaging/emfplusrecordtype/), указывающий тип записи метафайла. |
| флаги | Int32 | Набор флагов, определяющих атрибуты записи. |
| dataSize | Int32 | Количество байтов в данных записи. |
| data | IntPtr | Указатель на буфер, содержащий данные записи. |
| callbackData | PlayRecordCallback | Аргумент не используется. |

### Возвращаемое значение

Верните true, если хотите продолжать перечисление записей; иначе — false.

### См. также

* enum [EmfPlusRecordType](../../aspose.drawing.imaging/emfplusrecordtype/)
* delegate [PlayRecordCallback](../../aspose.drawing.imaging/playrecordcallback/)
* class [Graphics](../graphics/)
* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


