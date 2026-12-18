---
title: "Перечисление ColorMatrixFlag"
second_title: "Aspose.Drawing для .NET Справочник API"
description: "System.Drawing.Imaging.ColorMatrixFlag перечисление. Указывает типы изображений и цветов, которые будут затронуты настройками коррекции цвета и оттенков серого в ImageAttributes."
type: docs
weight: 640
url: /ru/net/system.drawing.imaging/colormatrixflag/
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

* namespace [System.Drawing.Imaging](../../system.drawing.imaging/)
* assembly [Aspose.Drawing](../../)


