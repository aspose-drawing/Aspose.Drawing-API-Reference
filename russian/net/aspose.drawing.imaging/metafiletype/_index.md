---
title: "Перечисление MetafileType"
second_title: "Aspose.Drawing для .NET Справочник API"
description: "Перечисление Aspose.Drawing.Imaging.MetafileType. Указывает типы метафайлов"
type: docs
weight: 800
url: /ru/net/aspose.drawing.imaging/metafiletype/
---
## MetafileType enumeration

Указывает типы метафайлов.

```csharp
public enum MetafileType
```

### Значения

| Имя | Значение | Описание |
| --- | --- | --- |
| Invalid | `0` | Указывает формат метафайла, который не распознаётся в GDI+. |
| Wmf | `1` | Указывает файл WMF (Windows Metafile). Такой файл содержит только записи GDI. |
| WmfPlaceable | `2` | Указывает файл WMF (Windows Metafile), у которого в начале находится заголовок размещаемого метафайла. |
| Emf | `3` | Указывает файл Enhanced Metafile (EMF). Такой файл содержит только записи GDI. |
| EmfPlusOnly | `4` | Указывает файл EMF+. Такой файл содержит только записи GDI+ и должен отображаться с использованием GDI+. Отображение записей с помощью GDI может привести к непредсказуемым результатам. |
| EmfPlusDual | `5` | Указывает файл EMF+ Dual. Такой файл содержит записи GDI+ вместе с альтернативными записями GDI и может отображаться с использованием как GDI, так и GDI+. Отображение записей с помощью GDI может привести к некоторому ухудшению качества. |

### См. также

* namespace [Aspose.Drawing.Imaging](../../aspose.drawing.imaging/)
* assembly [Aspose.Drawing.Common](../../)


