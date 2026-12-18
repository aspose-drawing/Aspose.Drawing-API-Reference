---
title: "Перечисление ColorMatrixFlag"
second_title: "Aspose.Drawing для .NET Справочник API"
description: "Перечисление Aspose.Drawing.Imaging.ColorMatrixFlag. Указывает типы изображений и цветов, которые будут затронуты настройками коррекции цвета и градаций серого в ImageAttributes."
type: docs
weight: 620
url: /ru/net/aspose.drawing.imaging/colormatrixflag/
---
## ColorMatrixFlag enumeration

Указывает типы изображений и цветов, которые будут затронуты настройками коррекции цвета и градаций серого объекта ImageAttributes.

```csharp
public enum ColorMatrixFlag
```

### Значения

| Имя | Значение | Описание |
| --- | --- | --- |
| Default | `0` | Все значения цвета, включая серые оттенки, корректируются одной и той же матрицей коррекции цвета. |
| SkipGrays | `1` | Все цвета корректируются, но серые оттенки не корректируются. Серый оттенок — это любой цвет, у которого одинаковые значения компонентов красного, зелёного и синего. |
| AltGrays | `2` | Корректируются только серые оттенки. |

### См. также

* namespace [Aspose.Drawing.Imaging](../../aspose.drawing.imaging/)
* assembly [Aspose.Drawing.Common](../../)


