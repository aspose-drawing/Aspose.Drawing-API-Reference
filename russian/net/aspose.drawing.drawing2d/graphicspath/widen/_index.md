---
title: "GraphicsPath.Widen"
second_title: "Aspose.Drawing для .NET Справочник API"
description: "Метод GraphicsPath. Добавляет дополнительный контур к пути."
type: docs
weight: 360
url: /ru/net/aspose.drawing.drawing2d/graphicspath/widen/
---
## Widen(Pen) {#widen}

Добавляет дополнительный контур к пути.

```csharp
public void Widen(Pen pen)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| pen | Pen | Карандаш (Pen), определяющий ширину между оригинальным контуром пути и новым контуром, создаваемым этим методом. |

### Исключения

| исключение | условие |
| --- | --- |
| NotImplementedException | Метод не реализован. |

### См. также

* class [Pen](../../../aspose.drawing/pen/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Widen(Pen, Matrix) {#widen_1}

Добавляет дополнительный контур к GraphicsPath.

```csharp
public void Widen(Pen pen, Matrix matrix)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| pen | Pen | Карандаш (Pen), определяющий ширину между оригинальным контуром пути и новым контуром, создаваемым этим методом. |
| матрица | Matrix | Матрица, задающая преобразование, применяемое к пути перед расширением. |

### См. также

* class [Pen](../../../aspose.drawing/pen/)
* class [Matrix](../../matrix/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Widen(Pen, Matrix, float) {#widen_2}

Заменяет этот GraphicsPath кривыми, которые охватывают область, заполняемую при рисовании этого пути указанным pen.

```csharp
public void Widen(Pen pen, Matrix matrix, float flatness)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| pen | Pen | Карандаш (Pen), определяющий ширину между оригинальным контуром пути и новым контуром, создаваемым этим методом. |
| матрица | Matrix | Матрица, задающая преобразование, применяемое к пути перед расширением. |
| плоскость | Single | Значение, определяющее плоскость кривых. |

## Примечания

Реализация MS System.Drawing вызывает Flatten() внутри Widen() или использует тот же алгоритм. Реализация Aspose.Drawing использует алгоритм Skia без замены кривых на линейные сегменты. Она игнорирует параметр `flatness`.

### См. также

* class [Pen](../../../aspose.drawing/pen/)
* class [Matrix](../../matrix/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)


