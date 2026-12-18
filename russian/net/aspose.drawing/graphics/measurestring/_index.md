---
title: "Graphics.MeasureString"
second_title: "Aspose.Drawing для .NET Справочник API"
description: "Метод Graphics. Измеряет указанную строку при отрисовке с указанным шрифтом Font."
type: docs
weight: 620
url: /ru/net/aspose.drawing/graphics/measurestring/
---
## MeasureString(string, Font) {#measurestring}

Измеряет указанную строку при отрисовке с указанным шрифтом Font.

```csharp
public SizeF MeasureString(string text, Font font)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| text | String | Строка для измерения. |
| font | Font | Font, определяющий формат текста строки. |

### Возвращаемое значение

Этот метод возвращает структуру SizeF, представляющую размер, в единицах, указанных свойством PageUnit, строки, указанной параметром *text*, отрисованной с параметром *font*.

### См. также

* struct [SizeF](../../sizef/)
* class [Font](../../font/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## MeasureString(string, Font, SizeF) {#measurestring_2}

Измеряет указанную строку при отрисовке с указанным шрифтом Font.

```csharp
public SizeF MeasureString(string text, Font font, SizeF layoutArea)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| text | String | Строка для измерения. |
| font | Font | Font, определяющий формат текста строки. |
| layoutArea | SizeF | Структура SizeF, определяющая максимальную область размещения текста. |

### Возвращаемое значение

Этот метод возвращает структуру SizeF, представляющую размер, в единицах, указанных свойством PageUnit, строки, указанной параметром *text*, отрисованной с параметром *font*.

### См. также

* struct [SizeF](../../sizef/)
* class [Font](../../font/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## MeasureString(string, Font, int) {#measurestring_5}

Измеряет указанную строку при отрисовке с указанным шрифтом Font.

```csharp
public SizeF MeasureString(string text, Font font, int width)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| text | String | Строка для измерения. |
| font | Font | Font, определяющий формат текста строки. |
| ширина | Int32 | Максимальная ширина строки в пикселях. |

### Возвращаемое значение

Этот метод возвращает структуру SizeF, представляющую размер, в единицах, указанных свойством PageUnit, строки, указанной параметром *text*, отрисованной с параметром *font*.

### См. также

* struct [SizeF](../../sizef/)
* class [Font](../../font/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## MeasureString(string, Font, PointF, StringFormat) {#measurestring_1}

Измеряет указанную строку при отрисовке с указанным шрифтом Font и форматировании с указанным объектом StringFormat.

```csharp
public SizeF MeasureString(string text, Font font, PointF origin, StringFormat stringFormat)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| text | String | Строка для измерения. |
| font | Font | Font определяет формат текста строки. |
| origin | PointF | Структура PointF, представляющая левый верхний угол строки. |
| stringFormat | StringFormat | StringFormat, представляющий информацию о форматировании, такую как межстрочный интервал, для строки. |

### Возвращаемое значение

Этот метод возвращает структуру SizeF, представляющую размер, в единицах, указанных свойством PageUnit, строки, указанной параметром *text*, отрисованной с параметром *font* и параметром *stringFormat*.

### См. также

* struct [SizeF](../../sizef/)
* class [Font](../../font/)
* struct [PointF](../../pointf/)
* class [StringFormat](../../stringformat/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## MeasureString(string, Font, int, StringFormat) {#measurestring_6}

Измеряет указанную строку при отрисовке с указанным шрифтом Font и форматировании с указанным объектом StringFormat.

```csharp
public SizeF MeasureString(string text, Font font, int width, StringFormat format)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| text | String | Строка для измерения. |
| font | Font | Font, определяющий формат текста строки. |
| ширина | Int32 | Максимальная ширина строки. |
| format | StringFormat | StringFormat, представляющий информацию о форматировании, такую как межстрочный интервал, для строки. |

### Возвращаемое значение

Этот метод возвращает структуру SizeF, представляющую размер строки в единицах, указанных свойством PageUnit, строки, указанной в параметре *text*, отрисованной с параметром *font* и параметром *format*.

### См. также

* struct [SizeF](../../sizef/)
* class [Font](../../font/)
* class [StringFormat](../../stringformat/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## MeasureString(string, Font, SizeF, StringFormat) {#measurestring_3}

Измеряет указанную строку при отрисовке с указанным шрифтом Font и форматировании с указанным объектом StringFormat.

```csharp
public SizeF MeasureString(string text, Font font, SizeF layoutArea, StringFormat stringFormat)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| text | String | Строка для измерения. |
| font | Font | Font определяет формат текста строки. |
| layoutArea | SizeF | Структура SizeF, определяющая максимальную область размещения текста. |
| stringFormat | StringFormat | StringFormat, представляющий информацию о форматировании, такую как межстрочный интервал, для строки. |

### Возвращаемое значение

Этот метод возвращает структуру SizeF, представляющую размер строки в единицах, указанных свойством PageUnit, строки, указанной в параметре *text*, отрисованной с параметром *font* и параметром *stringFormat*.

### См. также

* struct [SizeF](../../sizef/)
* class [Font](../../font/)
* class [StringFormat](../../stringformat/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## MeasureString(string, Font, SizeF, StringFormat, out int, out int) {#measurestring_4}

Измеряет указанную строку при отрисовке с указанным шрифтом Font и форматировании с указанным объектом StringFormat.

```csharp
public SizeF MeasureString(string text, Font font, SizeF layoutArea, StringFormat stringFormat, 
    out int charactersFitted, out int linesFilled)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| text | String | Строка для измерения. |
| font | Font | Font определяет формат текста строки. |
| layoutArea | SizeF | Структура SizeF, определяющая максимальную область размещения текста. |
| stringFormat | StringFormat | StringFormat, представляющий информацию о форматировании, такую как межстрочный интервал, для строки. |
| charactersFitted | Int32& | Количество символов в строке. |
| linesFilled | Int32& | Количество строк текста в строке. |

### Возвращаемое значение

Этот метод возвращает структуру SizeF, представляющую размер строки в единицах, указанных свойством PageUnit, строки, указанной в параметре *text*, отрисованной с параметром *font* и параметром *stringFormat*.

### См. также

* struct [SizeF](../../sizef/)
* class [Font](../../font/)
* class [StringFormat](../../stringformat/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)


