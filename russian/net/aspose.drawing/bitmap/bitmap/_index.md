---
title: "Bitmap.Bitmap"
second_title: "Aspose.Drawing для .NET Справочник API"
description: "Конструктор Bitmap. Инициализирует новый экземпляр класса Bitmap с указанным размером."
type: docs
weight: 10
url: /ru/net/aspose.drawing/bitmap/bitmap/
---
## Bitmap(int, int) {#constructor_3}

Инициализирует новый экземпляр класса [`Bitmap`](../) с указанным размером.

```csharp
public Bitmap(int width, int height)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| ширина | Int32 | Ширина нового Bitmap в пикселях. |
| высота | Int32 | Высота нового Bitmap в пикселях. |

## Примечания

Единственный поддерживаемый внутренний формат bitmap в данный момент эквивалентен `PixelFormat.Format32bppPArgb`.

### См. также

* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Bitmap(string) {#constructor_8}

Инициализирует новый экземпляр класса [`Bitmap`](../) из указанного файла.

```csharp
public Bitmap(string filename)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| filename | String | Имя файла bitmap. |

### См. также

* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Bitmap(string, bool) {#constructor_9}

Инициализирует новый экземпляр класса [`Bitmap`](../) из указанного файла.

```csharp
public Bitmap(string filename, bool useIcm)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| filename | String | Имя файла bitmap. |
| useIcm | Boolean | true для использования коррекции цвета для этого Bitmap; иначе false. |

### См. также

* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Bitmap(Stream) {#constructor_6}

Инициализирует новый экземпляр класса [`Bitmap`](../) из указанного потока данных.

```csharp
public Bitmap(Stream stream)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| stream | Stream | Поток данных, используемый для загрузки изображения. |

### См. также

* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Bitmap(Stream, bool) {#constructor_7}

Инициализирует новый экземпляр класса [`Bitmap`](../) из указанного потока данных.

```csharp
public Bitmap(Stream stream, bool useIcm)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| stream | Stream | Поток данных, используемый для загрузки изображения. |
| useIcm | Boolean | `true` — использовать коррекцию цвета для этого Bitmap; иначе `false`. |

### См. также

* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Bitmap(int, int, PixelFormat) {#constructor_4}

Инициализирует новый экземпляр класса [`Bitmap`](../) с указанным размером и форматом.

```csharp
public Bitmap(int width, int height, PixelFormat format)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| ширина | Int32 | Ширина нового Bitmap в пикселях. |
| высота | Int32 | Высота нового Bitmap в пикселях. |
| format | PixelFormat | Перечисление PixelFormat для нового Bitmap. |

### См. также

* enum [PixelFormat](../../../aspose.drawing.imaging/pixelformat/)
* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Bitmap(int, int, int, PixelFormat, int[]) {#constructor_5}

Инициализирует новый экземпляр класса [`Bitmap`](../) с указанным размером и пиксельными данными.

```csharp
public Bitmap(int width, int height, int stride, PixelFormat format, int[] data)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| ширина | Int32 | Ширина нового Bitmap в пикселях. |
| высота | Int32 | Высота нового Bitmap в пикселях. |
| шаг | Int32 | Смещение в байтах между началом одной строки сканирования и следующей, должно быть кратным четырём. |
| format | PixelFormat | Перечисление PixelFormat для нового Bitmap. |
| data | Int32[] | Пиксельные данные. |

### См. также

* enum [PixelFormat](../../../aspose.drawing.imaging/pixelformat/)
* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Bitmap(Image) {#constructor}

Инициализирует новый экземпляр класса [`Bitmap`](../) из указанного существующего изображения.

```csharp
public Bitmap(Image original)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| оригинал | Image | Изображение, из которого создаётся новый Bitmap. |

### См. также

* class [Image](../../image/)
* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Bitmap(Image, Size) {#constructor_1}

Инициализирует новый экземпляр класса [`Bitmap`](../) из указанного существующего изображения, масштабированного до указанного размера.

```csharp
public Bitmap(Image original, Size newSize)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| оригинал | Image | Изображение, из которого создаётся новый Bitmap |
| newSize | Size | Структура Size, представляющая размер нового Bitmap. |

### См. также

* class [Image](../../image/)
* struct [Size](../../size/)
* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Bitmap(Image, int, int) {#constructor_2}

Инициализирует новый экземпляр класса [`Bitmap`](../) из указанного существующего изображения, масштабированного до указанного размера.

```csharp
public Bitmap(Image original, int width, int height)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| оригинал | Image | Изображение, из которого создаётся новый Bitmap. |
| ширина | Int32 | Ширина нового Bitmap в пикселях. |
| высота | Int32 | Высота нового Bitmap в пикселях. |

### См. также

* class [Image](../../image/)
* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)


