---
title: "GraphicsPath.Flatten"
second_title: "Aspose.Drawing для .NET Справочник API"
description: "Метод GraphicsPath. Преобразует каждую кривую в этом пути в последовательность соединённых отрезков."
type: docs
weight: 250
url: /ru/net/aspose.drawing.drawing2d/graphicspath/flatten/
---
## Flatten() {#flatten}

Преобразует каждую кривую в этом пути в последовательность соединённых отрезков линий.

```csharp
public void Flatten()
```

### См. также

* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Flatten(Matrix) {#flatten_1}

Применяет указанное преобразование, а затем преобразует каждую кривую в этом GraphicsPath.

```csharp
public void Flatten(Matrix matrix)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| матрица | Matrix | Матрица Matrix, с помощью которой преобразовать этот GraphicsPath перед уплощением. |

### См. также

* class [Matrix](../../matrix/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Flatten(Matrix, float) {#flatten_2}

Преобразует каждую кривую в этом GraphicsPath в последовательность соединённых отрезков линий.

```csharp
public void Flatten(Matrix matrix, float flatness)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| матрица | Matrix | Матрица Matrix, с помощью которой преобразовать этот GraphicsPath перед уплощением. |
| плоскость | Single | Указывает максимальную допустимую ошибку между кривой и её уплощённым приближением. Значение по умолчанию — 0,25. Уменьшение значения flatness увеличит количество отрезков в приближении. |

### См. также

* class [Matrix](../../matrix/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)


