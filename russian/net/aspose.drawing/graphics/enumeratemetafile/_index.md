---
title: "Graphics.EnumerateMetafile"
second_title: "Aspose.Drawing для .NET Справочник API"
description: "Метод Graphics. Отправляет записи из указанного Metafile по одной в метод обратного вызова для отображения в заданной точке с использованием указанных атрибутов изображения."
type: docs
weight: 460
url: /ru/net/aspose.drawing/graphics/enumeratemetafile/
---
## EnumerateMetafile(Metafile, PointF, EnumerateMetafileProc, IntPtr, ImageAttributes) {#enumeratemetafile_11}

Отправляет записи из указанного [`Metafile`](../../../aspose.drawing.imaging/metafile/) по одной в метод обратного вызова для отображения в заданной точке с использованием указанных атрибутов изображения.

```csharp
public void EnumerateMetafile(Metafile metafile, PointF destPoint, EnumerateMetafileProc callback, 
    IntPtr callbackData, ImageAttributes imageAttr)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) для перечисления. |
| destPoint | PointF | [`PointF`](../../pointf/) структура, указывающая расположение верхнего левого угла нарисованного метафайла. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) делегат, указывающий метод, в который отправляются записи метафайла. |
| callbackData | IntPtr | Внутренний указатель, который требуется, но игнорируется. Вы можете передать Zero для этого параметра. |
| imageAttr | ImageAttributes | [`ImageAttributes`](../../../aspose.drawing.imaging/imageattributes/) которые указывают информацию об атрибутах изображения для отрисованного изображения. |

### См. также

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [PointF](../../pointf/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [ImageAttributes](../../../aspose.drawing.imaging/imageattributes/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, PointF, EnumerateMetafileProc, IntPtr) {#enumeratemetafile_10}

Отправляет записи из указанного [`Metafile`](../../../aspose.drawing.imaging/metafile/) по одной в метод обратного вызова для отображения в заданной точке.

```csharp
public void EnumerateMetafile(Metafile metafile, PointF destPoint, EnumerateMetafileProc callback, 
    IntPtr callbackData)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) для перечисления. |
| destPoint | PointF | [`PointF`](../../pointf/) структура, указывающая расположение верхнего левого угла нарисованного метафайла. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) делегат, указывающий метод, в который отправляются записи метафайла. |
| callbackData | IntPtr | Внутренний указатель, который требуется, но игнорируется. Вы можете передать Zero для этого параметра. |

### См. также

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [PointF](../../pointf/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, PointF[], EnumerateMetafileProc) {#enumeratemetafile_15}

Отправляет записи из указанного [`Metafile`](../../../aspose.drawing.imaging/metafile/) по одной в метод обратного вызова для отображения в указанном параллелограмме.

```csharp
public void EnumerateMetafile(Metafile metafile, PointF[] destPoints, 
    EnumerateMetafileProc callback)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) для перечисления. |
| destPoints | PointF[] | Массив из трёх структур [`PointF`](../../pointf/) определяющих параллелограмм, задающий размер и расположение отрисованного метафайла. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) делегат, указывающий метод, в который отправляются записи метафайла. |

### См. также

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [PointF](../../pointf/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, Point, EnumerateMetafileProc) {#enumeratemetafile_3}

Отправляет записи из указанного [`Metafile`](../../../aspose.drawing.imaging/metafile/) по одной в метод обратного вызова для отображения в заданной точке.

```csharp
public void EnumerateMetafile(Metafile metafile, Point destPoint, EnumerateMetafileProc callback)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) для перечисления. |
| destPoint | Point | [`Point`](../../point/) структура, указывающая расположение верхнего левого угла отрисованного метафайла. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) делегат, указывающий метод, в который отправляются записи метафайла. |

### См. также

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [Point](../../point/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, Point, EnumerateMetafileProc, IntPtr) {#enumeratemetafile_4}

Отправляет записи из указанного [`Metafile`](../../../aspose.drawing.imaging/metafile/) по одной в метод обратного вызова для отображения в заданной точке.

```csharp
public void EnumerateMetafile(Metafile metafile, Point destPoint, EnumerateMetafileProc callback, 
    IntPtr callbackData)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) для перечисления. |
| destPoint | Point | [`Point`](../../point/) структура, указывающая расположение верхнего левого угла отрисованного метафайла. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) делегат, указывающий метод, в который отправляются записи метафайла. |
| callbackData | IntPtr | Внутренний указатель, который требуется, но игнорируется. Вы можете передать Zero для этого параметра. |

### См. также

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [Point](../../point/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, Point, EnumerateMetafileProc, IntPtr, ImageAttributes) {#enumeratemetafile_5}

Отправляет записи из указанного [`Metafile`](../../../aspose.drawing.imaging/metafile/) по одной в метод обратного вызова для отображения в заданной точке с использованием указанных атрибутов изображения.

```csharp
public void EnumerateMetafile(Metafile metafile, Point destPoint, EnumerateMetafileProc callback, 
    IntPtr callbackData, ImageAttributes imageAttr)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) для перечисления. |
| destPoint | Point | [`Point`](../../point/) структура, указывающая расположение верхнего левого угла отрисованного метафайла. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) делегат, указывающий метод, в который отправляются записи метафайла. |
| callbackData | IntPtr | Внутренний указатель, который требуется, но игнорируется. Вы можете передать Zero для этого параметра. |
| imageAttr | ImageAttributes | [`ImageAttributes`](../../../aspose.drawing.imaging/imageattributes/) которые указывают информацию об атрибутах изображения для отрисованного изображения. |

### См. также

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [Point](../../point/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [ImageAttributes](../../../aspose.drawing.imaging/imageattributes/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, RectangleF, EnumerateMetafileProc) {#enumeratemetafile_33}

Отправляет записи указанного [`Metafile`](../../../aspose.drawing.imaging/metafile/) по одной в метод обратного вызова для отображения в указанном прямоугольнике.

```csharp
public void EnumerateMetafile(Metafile metafile, RectangleF destRect, 
    EnumerateMetafileProc callback)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) для перечисления. |
| destRect | RectangleF | [`RectangleF`](../../rectanglef/) структура, указывающая расположение и размер отрисованного метафайла. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) делегат, указывающий метод, в который отправляются записи метафайла. |

### См. также

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [RectangleF](../../rectanglef/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, RectangleF, EnumerateMetafileProc, IntPtr) {#enumeratemetafile_34}

Отправляет записи указанного [`Metafile`](../../../aspose.drawing.imaging/metafile/) по одной в метод обратного вызова для отображения в указанном прямоугольнике.

```csharp
public void EnumerateMetafile(Metafile metafile, RectangleF destRect, 
    EnumerateMetafileProc callback, IntPtr callbackData)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) для перечисления. |
| destRect | RectangleF | [`RectangleF`](../../rectanglef/) структура, указывающая расположение и размер отрисованного метафайла. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) делегат, указывающий метод, в который отправляются записи метафайла. |
| callbackData | IntPtr | Внутренний указатель, который требуется, но игнорируется. Вы можете передать Zero для этого параметра. |

### См. также

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [RectangleF](../../rectanglef/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, RectangleF, EnumerateMetafileProc, IntPtr, ImageAttributes) {#enumeratemetafile_35}

Отправляет записи указанного [`Metafile`](../../../aspose.drawing.imaging/metafile/) по одной в метод обратного вызова для отображения в указанном прямоугольнике с использованием указанных атрибутов изображения.

```csharp
public void EnumerateMetafile(Metafile metafile, RectangleF destRect, 
    EnumerateMetafileProc callback, IntPtr callbackData, ImageAttributes imageAttr)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) для перечисления. |
| destRect | RectangleF | [`RectangleF`](../../rectanglef/) структура, указывающая расположение и размер отрисованного метафайла. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) делегат, указывающий метод, в который отправляются записи метафайла. |
| callbackData | IntPtr | Внутренний указатель, который требуется, но игнорируется. Вы можете передать Zero для этого параметра. |
| imageAttr | ImageAttributes | [`ImageAttributes`](../../../aspose.drawing.imaging/imageattributes/) которые указывают информацию об атрибутах изображения для отрисованного изображения. |

### См. также

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [RectangleF](../../rectanglef/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [ImageAttributes](../../../aspose.drawing.imaging/imageattributes/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, Rectangle, EnumerateMetafileProc) {#enumeratemetafile_27}

Отправляет записи указанного [`Metafile`](../../../aspose.drawing.imaging/metafile/) по одной в метод обратного вызова для отображения в указанном прямоугольнике.

```csharp
public void EnumerateMetafile(Metafile metafile, Rectangle destRect, EnumerateMetafileProc callback)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) для перечисления. |
| destRect | Rectangle | [`Rectangle`](../../rectangle/) структура, указывающая расположение и размер отрисованного метафайла. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) делегат, указывающий метод, в который отправляются записи метафайла. |

### См. также

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [Rectangle](../../rectangle/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, PointF, EnumerateMetafileProc) {#enumeratemetafile_9}

Отправляет записи из указанного [`Metafile`](../../../aspose.drawing.imaging/metafile/) по одной в метод обратного вызова для отображения в заданной точке.

```csharp
public void EnumerateMetafile(Metafile metafile, PointF destPoint, EnumerateMetafileProc callback)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) для перечисления. |
| destPoint | PointF | [`PointF`](../../pointf/) структура, указывающая расположение верхнего левого угла нарисованного метафайла. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) делегат, указывающий метод, в который отправляются записи метафайла. |

### См. также

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [PointF](../../pointf/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, PointF[], EnumerateMetafileProc, IntPtr) {#enumeratemetafile_16}

Отправляет записи из указанного [`Metafile`](../../../aspose.drawing.imaging/metafile/) по одной в метод обратного вызова для отображения в указанном параллелограмме.

```csharp
public void EnumerateMetafile(Metafile metafile, PointF[] destPoints, 
    EnumerateMetafileProc callback, IntPtr callbackData)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) для перечисления. |
| destPoints | PointF[] | Массив из трёх структур [`PointF`](../../pointf/) определяющих параллелограмм, задающий размер и расположение отрисованного метафайла. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) делегат, указывающий метод, в который отправляются записи метафайла. |
| callbackData | IntPtr | Внутренний указатель, который требуется, но игнорируется. Вы можете передать Zero для этого параметра. |

### См. также

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [PointF](../../pointf/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, Point[], EnumerateMetafileProc, IntPtr) {#enumeratemetafile_22}

Отправляет записи из указанного [`Metafile`](../../../aspose.drawing.imaging/metafile/) по одной в метод обратного вызова для отображения в указанном параллелограмме.

```csharp
public void EnumerateMetafile(Metafile metafile, Point[] destPoints, 
    EnumerateMetafileProc callback, IntPtr callbackData)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) для перечисления. |
| destPoints | Point[] | Массив из трёх структур [`Point`](../../point/) определяющих параллелограмм, задающий размер и расположение отрисованного метафайла. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) делегат, указывающий метод, в который отправляются записи метафайла. |
| callbackData | IntPtr | Внутренний указатель, который требуется, но игнорируется. Вы можете передать Zero для этого параметра. |

### См. также

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [Point](../../point/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, Point[], EnumerateMetafileProc) {#enumeratemetafile_21}

Отправляет записи из указанного [`Metafile`](../../../aspose.drawing.imaging/metafile/) по одной в метод обратного вызова для отображения в указанном параллелограмме.

```csharp
public void EnumerateMetafile(Metafile metafile, Point[] destPoints, EnumerateMetafileProc callback)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) для перечисления. |
| destPoints | Point[] | Массив из трёх структур [`Point`](../../point/) определяющих параллелограмм, задающий размер и расположение отрисованного метафайла. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) делегат, указывающий метод, в который отправляются записи метафайла. |

### См. также

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [Point](../../point/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, Point[], Rectangle, GraphicsUnit, EnumerateMetafileProc, IntPtr, ImageAttributes) {#enumeratemetafile_20}

Отправляет записи из выбранного прямоугольника [`Metafile`](../../../aspose.drawing.imaging/metafile/) по одной в метод обратного вызова для отображения в указанном параллелограмме с использованием указанных атрибутов изображения.

```csharp
public void EnumerateMetafile(Metafile metafile, Point[] destPoints, Rectangle srcRect, 
    GraphicsUnit unit, EnumerateMetafileProc callback, IntPtr callbackData, 
    ImageAttributes imageAttr)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) для перечисления. |
| destPoints | Point[] | Массив из трёх структур [`Point`](../../point/) определяющих параллелограмм, задающий размер и расположение отрисованного метафайла. |
| srcRect | Rectangle | [`Rectangle`](../../rectangle/) структура, указывающая часть метафайла, относительно его верхнего левого угла, которую следует отрисовать. |
| unit | GraphicsUnit | Элемент перечисления [`GraphicsUnit`](../../graphicsunit/) , указывающий единицу измерения, используемую для определения части метафайла, содержащейся в прямоугольнике, указанном параметром *srcRect*. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) делегат, указывающий метод, в который отправляются записи метафайла. |
| callbackData | IntPtr | Внутренний указатель, который требуется, но игнорируется. Вы можете передать Zero для этого параметра. |
| imageAttr | ImageAttributes | [`ImageAttributes`](../../../aspose.drawing.imaging/imageattributes/) которые указывают информацию об атрибутах изображения для отрисованного изображения. |

### См. также

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [Point](../../point/)
* struct [Rectangle](../../rectangle/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [ImageAttributes](../../../aspose.drawing.imaging/imageattributes/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, Point[], Rectangle, GraphicsUnit, EnumerateMetafileProc, IntPtr) {#enumeratemetafile_19}

Отправляет записи из выбранного прямоугольника [`Metafile`](../../../aspose.drawing.imaging/metafile/) по одной в метод обратного вызова для отображения в указанном параллелограмме.

```csharp
public void EnumerateMetafile(Metafile metafile, Point[] destPoints, Rectangle srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback, IntPtr callbackData)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) для перечисления. |
| destPoints | Point[] | Массив из трёх структур [`Point`](../../point/) определяющих параллелограмм, задающий размер и расположение отрисованного метафайла. |
| srcRect | Rectangle | [`Rectangle`](../../rectangle/) структура, указывающая часть метафайла, относительно его верхнего левого угла, которую следует отрисовать. |
| srcUnit | GraphicsUnit | Элемент перечисления [`GraphicsUnit`](../../graphicsunit/) , указывающий единицу измерения, используемую для определения части метафайла, содержащейся в прямоугольнике, указанном параметром *srcRect*. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) делегат, указывающий метод, в который отправляются записи метафайла. |
| callbackData | IntPtr | Внутренний указатель, который требуется, но игнорируется. Вы можете передать Zero для этого параметра. |

### См. также

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [Point](../../point/)
* struct [Rectangle](../../rectangle/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, Point[], Rectangle, GraphicsUnit, EnumerateMetafileProc) {#enumeratemetafile_18}

Отправляет записи из выбранного прямоугольника [`Metafile`](../../../aspose.drawing.imaging/metafile/) по одной в метод обратного вызова для отображения в указанном параллелограмме.

```csharp
public void EnumerateMetafile(Metafile metafile, Point[] destPoints, Rectangle srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) для перечисления. |
| destPoints | Point[] | Массив из трёх структур [`Point`](../../point/) определяющих параллелограмм, задающий размер и расположение отрисованного метафайла. |
| srcRect | Rectangle | [`Rectangle`](../../rectangle/) структура, указывающая часть метафайла, относительно его верхнего левого угла, которую следует отрисовать. |
| srcUnit | GraphicsUnit | Элемент перечисления [`GraphicsUnit`](../../graphicsunit/) , указывающий единицу измерения, используемую для определения части метафайла, содержащейся в прямоугольнике, указанном параметром *srcRect*. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) делегат, указывающий метод, в который отправляются записи метафайла. |

### См. также

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [Point](../../point/)
* struct [Rectangle](../../rectangle/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, PointF[], RectangleF, GraphicsUnit, EnumerateMetafileProc, IntPtr, ImageAttributes) {#enumeratemetafile_14}

Отправляет записи из выбранного прямоугольника [`Metafile`](../../../aspose.drawing.imaging/metafile/) по одной в метод обратного вызова для отображения в указанном параллелограмме с использованием указанных атрибутов изображения.

```csharp
public void EnumerateMetafile(Metafile metafile, PointF[] destPoints, RectangleF srcRect, 
    GraphicsUnit unit, EnumerateMetafileProc callback, IntPtr callbackData, 
    ImageAttributes imageAttr)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) для перечисления. |
| destPoints | PointF[] | Массив из трёх структур [`PointF`](../../pointf/) определяющих параллелограмм, задающий размер и расположение отрисованного метафайла. |
| srcRect | RectangleF | [`RectangleF`](../../rectanglef/) структура, указывающая часть метафайла, относительно его верхнего левого угла, которую следует отрисовать. |
| unit | GraphicsUnit | Элемент перечисления [`GraphicsUnit`](../../graphicsunit/) , указывающий единицу измерения, используемую для определения части метафайла, содержащейся в прямоугольнике, указанном параметром *srcRect*. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) делегат, указывающий метод, в который отправляются записи метафайла. |
| callbackData | IntPtr | Внутренний указатель, который требуется, но игнорируется. Вы можете передать Zero для этого параметра. |
| imageAttr | ImageAttributes | [`ImageAttributes`](../../../aspose.drawing.imaging/imageattributes/) которые указывают информацию об атрибутах изображения для отрисованного изображения. |

### См. также

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [PointF](../../pointf/)
* struct [RectangleF](../../rectanglef/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [ImageAttributes](../../../aspose.drawing.imaging/imageattributes/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, PointF[], RectangleF, GraphicsUnit, EnumerateMetafileProc, IntPtr) {#enumeratemetafile_13}

Отправляет записи из выбранного прямоугольника [`Metafile`](../../../aspose.drawing.imaging/metafile/) по одной в метод обратного вызова для отображения в указанном параллелограмме.

```csharp
public void EnumerateMetafile(Metafile metafile, PointF[] destPoints, RectangleF srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback, IntPtr callbackData)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) для перечисления. |
| destPoints | PointF[] | Массив из трёх структур [`PointF`](../../pointf/) определяющих параллелограмм, задающий размер и расположение отрисованного метафайла. |
| srcRect | RectangleF | [`RectangleF`](../../rectanglef/) структура, указывающая часть метафайла, относительно его верхнего левого угла, которую следует отрисовать. |
| srcUnit | GraphicsUnit | Элемент перечисления [`GraphicsUnit`](../../graphicsunit/) , указывающий единицу измерения, используемую для определения части метафайла, содержащейся в прямоугольнике, указанном параметром *srcRect*. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) делегат, указывающий метод, в который отправляются записи метафайла. |
| callbackData | IntPtr | Внутренний указатель, который требуется, но игнорируется. Вы можете передать Zero для этого параметра. |

### См. также

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [PointF](../../pointf/)
* struct [RectangleF](../../rectanglef/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, PointF[], RectangleF, GraphicsUnit, EnumerateMetafileProc) {#enumeratemetafile_12}

Отправляет записи из выбранного прямоугольника из S[`Metafile`](../../../aspose.drawing.imaging/metafile/) по одной в метод обратного вызова для отображения в указанном параллелограмме.

```csharp
public void EnumerateMetafile(Metafile metafile, PointF[] destPoints, RectangleF srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) для перечисления. |
| destPoints | PointF[] | Массив из трёх структур [`PointF`](../../pointf/) определяющих параллелограмм, задающий размер и расположение отрисованного метафайла. |
| srcRect | RectangleF | [`RectangleF`](../../rectanglef/) структура, указывающая часть метафайла, относительно его верхнего левого угла, которую следует отрисовать. |
| srcUnit | GraphicsUnit | Элемент перечисления [`GraphicsUnit`](../../graphicsunit/) , указывающий единицу измерения, используемую для определения части метафайла, содержащейся в прямоугольнике, указанном параметром *srcRect*. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) делегат, указывающий метод, в который отправляются записи метафайла. |

### См. также

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [PointF](../../pointf/)
* struct [RectangleF](../../rectanglef/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, Rectangle, Rectangle, GraphicsUnit, EnumerateMetafileProc, IntPtr, ImageAttributes) {#enumeratemetafile_26}

Отправляет записи выбранного прямоугольника из [`Metafile`](../../../aspose.drawing.imaging/metafile/) по одной в метод обратного вызова для отображения в указанном прямоугольнике с использованием указанных атрибутов изображения.

```csharp
public void EnumerateMetafile(Metafile metafile, Rectangle destRect, Rectangle srcRect, 
    GraphicsUnit unit, EnumerateMetafileProc callback, IntPtr callbackData, 
    ImageAttributes imageAttr)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) для перечисления. |
| destRect | Rectangle | [`Rectangle`](../../rectangle/) структура, указывающая расположение и размер отрисованного метафайла. |
| srcRect | Rectangle | [`Rectangle`](../../rectangle/) структура, указывающая часть метафайла, относительно его верхнего левого угла, которую следует отрисовать. |
| unit | GraphicsUnit | Элемент перечисления [`GraphicsUnit`](../../graphicsunit/) , указывающий единицу измерения, используемую для определения части метафайла, содержащейся в прямоугольнике, указанном параметром *srcRect*. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) делегат, указывающий метод, в который отправляются записи метафайла. |
| callbackData | IntPtr | Внутренний указатель, который требуется, но игнорируется. Вы можете передать Zero для этого параметра. |
| imageAttr | ImageAttributes | [`ImageAttributes`](../../../aspose.drawing.imaging/imageattributes/) которые указывают информацию об атрибутах изображения для отрисованного изображения. |

### См. также

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [Rectangle](../../rectangle/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [ImageAttributes](../../../aspose.drawing.imaging/imageattributes/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, Rectangle, Rectangle, GraphicsUnit, EnumerateMetafileProc, IntPtr) {#enumeratemetafile_25}

Отправляет записи выбранного прямоугольника из [`Metafile`](../../../aspose.drawing.imaging/metafile/) по одной в метод обратного вызова для отображения в указанном прямоугольнике.

```csharp
public void EnumerateMetafile(Metafile metafile, Rectangle destRect, Rectangle srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback, IntPtr callbackData)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) для перечисления. |
| destRect | Rectangle | [`Rectangle`](../../rectangle/) структура, указывающая расположение и размер отрисованного метафайла. |
| srcRect | Rectangle | [`Rectangle`](../../rectangle/) структура, указывающая часть метафайла, относительно его верхнего левого угла, которую следует отрисовать. |
| srcUnit | GraphicsUnit | Элемент перечисления [`GraphicsUnit`](../../graphicsunit/) , указывающий единицу измерения, используемую для определения части метафайла, содержащейся в прямоугольнике, указанном параметром *srcRect*. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) делегат, указывающий метод, в который отправляются записи метафайла. |
| callbackData | IntPtr | Внутренний указатель, который требуется, но игнорируется. Вы можете передать Zero для этого параметра. |

### См. также

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [Rectangle](../../rectangle/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, Rectangle, Rectangle, GraphicsUnit, EnumerateMetafileProc) {#enumeratemetafile_24}

Отправляет записи выбранного прямоугольника из [`Metafile`](../../../aspose.drawing.imaging/metafile/) по одной в метод обратного вызова для отображения в указанном прямоугольнике.

```csharp
public void EnumerateMetafile(Metafile metafile, Rectangle destRect, Rectangle srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) для перечисления. |
| destRect | Rectangle | [`Rectangle`](../../rectangle/) структура, указывающая расположение и размер отрисованного метафайла. |
| srcRect | Rectangle | [`Rectangle`](../../rectangle/) структура, указывающая часть метафайла, относительно его верхнего левого угла, которую следует отрисовать. |
| srcUnit | GraphicsUnit | Элемент перечисления [`GraphicsUnit`](../../graphicsunit/) , указывающий единицу измерения, используемую для определения части метафайла, содержащейся в прямоугольнике, указанном параметром *srcRect*. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) делегат, указывающий метод, в который отправляются записи метафайла. |

### См. также

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [Rectangle](../../rectangle/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, PointF[], EnumerateMetafileProc, IntPtr, ImageAttributes) {#enumeratemetafile_17}

Отправляет записи из указанного [`Metafile`](../../../aspose.drawing.imaging/metafile/) по одной в метод обратного вызова для отображения в указанном параллелограмме с использованием указанных атрибутов изображения.

```csharp
public void EnumerateMetafile(Metafile metafile, PointF[] destPoints, 
    EnumerateMetafileProc callback, IntPtr callbackData, ImageAttributes imageAttr)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) для перечисления. |
| destPoints | PointF[] | Массив из трёх структур [`PointF`](../../pointf/) определяющих параллелограмм, задающий размер и расположение отрисованного метафайла. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) делегат, указывающий метод, в который отправляются записи метафайла. |
| callbackData | IntPtr | Внутренний указатель, который требуется, но игнорируется. Вы можете передать Zero для этого параметра. |
| imageAttr | ImageAttributes | [`ImageAttributes`](../../../aspose.drawing.imaging/imageattributes/) которые указывают информацию об атрибутах изображения для отрисованного изображения. |

### См. также

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [PointF](../../pointf/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [ImageAttributes](../../../aspose.drawing.imaging/imageattributes/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, RectangleF, RectangleF, GraphicsUnit, EnumerateMetafileProc, IntPtr, ImageAttributes) {#enumeratemetafile_32}

Отправляет записи выбранного прямоугольника из [`Metafile`](../../../aspose.drawing.imaging/metafile/) по одной в метод обратного вызова для отображения в указанном прямоугольнике с использованием указанных атрибутов изображения.

```csharp
public void EnumerateMetafile(Metafile metafile, RectangleF destRect, RectangleF srcRect, 
    GraphicsUnit unit, EnumerateMetafileProc callback, IntPtr callbackData, 
    ImageAttributes imageAttr)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) для перечисления. |
| destRect | RectangleF | [`RectangleF`](../../rectanglef/) структура, указывающая расположение и размер отрисованного метафайла. |
| srcRect | RectangleF | [`RectangleF`](../../rectanglef/) структура, указывающая часть метафайла, относительно его верхнего левого угла, которую следует отрисовать. |
| unit | GraphicsUnit | Элемент перечисления [`GraphicsUnit`](../../graphicsunit/) , указывающий единицу измерения, используемую для определения части метафайла, содержащейся в прямоугольнике, указанном параметром *srcRect*. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) делегат, указывающий метод, в который отправляются записи метафайла. |
| callbackData | IntPtr | Внутренний указатель, который требуется, но игнорируется. Вы можете передать Zero для этого параметра. |
| imageAttr | ImageAttributes | [`ImageAttributes`](../../../aspose.drawing.imaging/imageattributes/) которые указывают информацию об атрибутах изображения для отрисованного изображения. |

### См. также

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [RectangleF](../../rectanglef/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [ImageAttributes](../../../aspose.drawing.imaging/imageattributes/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, RectangleF, RectangleF, GraphicsUnit, EnumerateMetafileProc) {#enumeratemetafile_30}

Отправляет записи выбранного прямоугольника из [`Metafile`](../../../aspose.drawing.imaging/metafile/) по одной в метод обратного вызова для отображения в указанном прямоугольнике.

```csharp
public void EnumerateMetafile(Metafile metafile, RectangleF destRect, RectangleF srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) для перечисления. |
| destRect | RectangleF | [`RectangleF`](../../rectanglef/) структура, указывающая расположение и размер отрисованного метафайла. |
| srcRect | RectangleF | [`RectangleF`](../../rectanglef/) структура, указывающая часть метафайла, относительно его верхнего левого угла, которую следует отрисовать. |
| srcUnit | GraphicsUnit | Элемент перечисления [`GraphicsUnit`](../../graphicsunit/) , указывающий единицу измерения, используемую для определения части метафайла, содержащейся в прямоугольнике, указанном параметром *srcRect*. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) делегат, указывающий метод, в который отправляются записи метафайла. |

### См. также

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [RectangleF](../../rectanglef/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, Point, Rectangle, GraphicsUnit, EnumerateMetafileProc, IntPtr, ImageAttributes) {#enumeratemetafile_2}

Отправляет записи из выбранного прямоугольника [`Metafile`](../../../aspose.drawing.imaging/metafile/) по одной в метод обратного вызова для отображения в указанной точке с использованием указанных атрибутов изображения.

```csharp
public void EnumerateMetafile(Metafile metafile, Point destPoint, Rectangle srcRect, 
    GraphicsUnit unit, EnumerateMetafileProc callback, IntPtr callbackData, 
    ImageAttributes imageAttr)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) для перечисления. |
| destPoint | Point | [`Point`](../../point/) структура, указывающая расположение верхнего левого угла отрисованного метафайла. |
| srcRect | Rectangle | [`Rectangle`](../../rectangle/) структура, указывающая часть метафайла, относительно его верхнего левого угла, которую следует отрисовать. |
| unit | GraphicsUnit | Элемент перечисления [`GraphicsUnit`](../../graphicsunit/) , указывающий единицу измерения, используемую для определения части метафайла, содержащейся в прямоугольнике, указанном параметром *srcRect*. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) делегат, указывающий метод, в который отправляются записи метафайла. |
| callbackData | IntPtr | Внутренний указатель, который требуется, но игнорируется. Вы можете передать Zero для этого параметра. |
| imageAttr | ImageAttributes | [`ImageAttributes`](../../../aspose.drawing.imaging/imageattributes/) которые указывают информацию об атрибутах изображения для отрисованного изображения. |

### См. также

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [Point](../../point/)
* struct [Rectangle](../../rectangle/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [ImageAttributes](../../../aspose.drawing.imaging/imageattributes/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, Point, Rectangle, GraphicsUnit, EnumerateMetafileProc, IntPtr) {#enumeratemetafile_1}

Отправляет записи из выбранного прямоугольника [`Metafile`](../../../aspose.drawing.imaging/metafile/) по одной в метод обратного вызова для отображения в указанной точке.

```csharp
public void EnumerateMetafile(Metafile metafile, Point destPoint, Rectangle srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback, IntPtr callbackData)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) для перечисления. |
| destPoint | Point | [`Point`](../../point/) структура, указывающая расположение верхнего левого угла отрисованного метафайла. |
| srcRect | Rectangle | [`Rectangle`](../../rectangle/) структура, указывающая часть метафайла, относительно его верхнего левого угла, которую следует отрисовать. |
| srcUnit | GraphicsUnit | Элемент перечисления [`GraphicsUnit`](../../graphicsunit/) , указывающий единицу измерения, используемую для определения части метафайла, содержащейся в прямоугольнике, указанном параметром *srcRect*. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) делегат, указывающий метод, в который отправляются записи метафайла. |
| callbackData | IntPtr | Внутренний указатель, который требуется, но игнорируется. Вы можете передать Zero для этого параметра. |

### См. также

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [Point](../../point/)
* struct [Rectangle](../../rectangle/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, Point, Rectangle, GraphicsUnit, EnumerateMetafileProc) {#enumeratemetafile}

Отправляет записи из выбранного прямоугольника [`Metafile`](../../../aspose.drawing.imaging/metafile/) по одной в метод обратного вызова для отображения в указанной точке.

```csharp
public void EnumerateMetafile(Metafile metafile, Point destPoint, Rectangle srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) для перечисления. |
| destPoint | Point | [`Point`](../../point/) структура, указывающая расположение верхнего левого угла отрисованного метафайла. |
| srcRect | Rectangle | [`Rectangle`](../../rectangle/) структура, указывающая часть метафайла, относительно его верхнего левого угла, которую следует отрисовать. |
| srcUnit | GraphicsUnit | Элемент перечисления [`GraphicsUnit`](../../graphicsunit/) , указывающий единицу измерения, используемую для определения части метафайла, содержащейся в прямоугольнике, указанном параметром *srcRect*. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) делегат, указывающий метод, в который отправляются записи метафайла. |

### См. также

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [Point](../../point/)
* struct [Rectangle](../../rectangle/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, Rectangle, EnumerateMetafileProc, IntPtr) {#enumeratemetafile_28}

Отправляет записи указанного [`Metafile`](../../../aspose.drawing.imaging/metafile/) по одной в метод обратного вызова для отображения в указанном прямоугольнике.

```csharp
public void EnumerateMetafile(Metafile metafile, Rectangle destRect, 
    EnumerateMetafileProc callback, IntPtr callbackData)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) для перечисления. |
| destRect | Rectangle | [`RectangleF`](../../rectanglef/) структура, указывающая расположение и размер отрисованного метафайла. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) делегат, указывающий метод, в который отправляются записи метафайла. |
| callbackData | IntPtr | Внутренний указатель, который требуется, но игнорируется. Вы можете передать Zero для этого параметра. |

### См. также

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [Rectangle](../../rectangle/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, PointF, RectangleF, GraphicsUnit, EnumerateMetafileProc, IntPtr, ImageAttributes) {#enumeratemetafile_8}

Отправляет записи из выбранного прямоугольника [`Metafile`](../../../aspose.drawing.imaging/metafile/) по одной в метод обратного вызова для отображения в указанной точке с использованием указанных атрибутов изображения.

```csharp
public void EnumerateMetafile(Metafile metafile, PointF destPoint, RectangleF srcRect, 
    GraphicsUnit unit, EnumerateMetafileProc callback, IntPtr callbackData, 
    ImageAttributes imageAttr)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) для перечисления. |
| destPoint | PointF | [`PointF`](../../pointf/) структура, указывающая расположение верхнего левого угла нарисованного метафайла. |
| srcRect | RectangleF | [`RectangleF`](../../rectanglef/) структура, указывающая часть метафайла, относительно его верхнего левого угла, которую следует отрисовать. |
| unit | GraphicsUnit | Элемент перечисления [`GraphicsUnit`](../../graphicsunit/) , указывающий единицу измерения, используемую для определения части метафайла, содержащейся в прямоугольнике, указанном параметром *srcRect*. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) делегат, указывающий метод, в который отправляются записи метафайла. |
| callbackData | IntPtr | Внутренний указатель, который требуется, но игнорируется. Вы можете передать Zero для этого параметра. |
| imageAttr | ImageAttributes | [`ImageAttributes`](../../../aspose.drawing.imaging/imageattributes/) которые указывают информацию об атрибутах изображения для отрисованного изображения. |

### См. также

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [PointF](../../pointf/)
* struct [RectangleF](../../rectanglef/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [ImageAttributes](../../../aspose.drawing.imaging/imageattributes/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, PointF, RectangleF, GraphicsUnit, EnumerateMetafileProc, IntPtr) {#enumeratemetafile_7}

Отправляет записи из выбранного прямоугольника [`Metafile`](../../../aspose.drawing.imaging/metafile/) по одной в метод обратного вызова для отображения в указанной точке.

```csharp
public void EnumerateMetafile(Metafile metafile, PointF destPoint, RectangleF srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback, IntPtr callbackData)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) для перечисления. |
| destPoint | PointF | [`PointF`](../../pointf/) структура, указывающая расположение верхнего левого угла нарисованного метафайла. |
| srcRect | RectangleF | [`RectangleF`](../../rectanglef/) структура, указывающая часть метафайла, относительно его верхнего левого угла, которую следует отрисовать. |
| srcUnit | GraphicsUnit | Элемент перечисления [`GraphicsUnit`](../../graphicsunit/) , указывающий единицу измерения, используемую для определения части метафайла, содержащейся в прямоугольнике, указанном параметром *srcRect*. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) делегат, указывающий метод, в который отправляются записи метафайла. |
| callbackData | IntPtr | Внутренний указатель, который требуется, но игнорируется. Вы можете передать Zero для этого параметра. |

### См. также

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [PointF](../../pointf/)
* struct [RectangleF](../../rectanglef/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, PointF, RectangleF, GraphicsUnit, EnumerateMetafileProc) {#enumeratemetafile_6}

Отправляет записи из выбранного прямоугольника [`Metafile`](../../../aspose.drawing.imaging/metafile/) по одной в метод обратного вызова для отображения в указанной точке.

```csharp
public void EnumerateMetafile(Metafile metafile, PointF destPoint, RectangleF srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) для перечисления. |
| destPoint | PointF | [`PointF`](../../pointf/) структура, указывающая расположение верхнего левого угла нарисованного метафайла. |
| srcRect | RectangleF | Структура System.Drawing.RectangleF, определяющая часть метафайла, относительно её верхнего левого угла, которую следует отрисовать. |
| srcUnit | GraphicsUnit | Элемент перечисления [`GraphicsUnit`](../../graphicsunit/) , указывающий единицу измерения, используемую для определения части метафайла, содержащейся в прямоугольнике, указанном параметром *srcRect*. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) делегат, указывающий метод, в который отправляются записи метафайла. |

### См. также

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [PointF](../../pointf/)
* struct [RectangleF](../../rectanglef/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, Point[], EnumerateMetafileProc, IntPtr, ImageAttributes) {#enumeratemetafile_23}

Отправляет записи из указанного [`Metafile`](../../../aspose.drawing.imaging/metafile/) по одной в метод обратного вызова для отображения в указанном параллелограмме с использованием указанных атрибутов изображения.

```csharp
public void EnumerateMetafile(Metafile metafile, Point[] destPoints, 
    EnumerateMetafileProc callback, IntPtr callbackData, ImageAttributes imageAttr)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) для перечисления. |
| destPoints | Point[] | Массив из трёх структур [`Point`](../../point/) определяющих параллелограмм, задающий размер и расположение отрисованного метафайла. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) делегат, указывающий метод, в который отправляются записи метафайла. |
| callbackData | IntPtr | Внутренний указатель, который требуется, но игнорируется. Вы можете передать Zero для этого параметра. |
| imageAttr | ImageAttributes | [`ImageAttributes`](../../../aspose.drawing.imaging/imageattributes/) которые указывают информацию об атрибутах изображения для отрисованного изображения. |

### См. также

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [Point](../../point/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [ImageAttributes](../../../aspose.drawing.imaging/imageattributes/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, RectangleF, RectangleF, GraphicsUnit, EnumerateMetafileProc, IntPtr) {#enumeratemetafile_31}

Отправляет записи выбранного прямоугольника из [`Metafile`](../../../aspose.drawing.imaging/metafile/) по одной в метод обратного вызова для отображения в указанном прямоугольнике.

```csharp
public void EnumerateMetafile(Metafile metafile, RectangleF destRect, RectangleF srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback, IntPtr callbackData)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) для перечисления. |
| destRect | RectangleF | [`RectangleF`](../../rectanglef/) структура, указывающая расположение и размер отрисованного метафайла. |
| srcRect | RectangleF | [`RectangleF`](../../rectanglef/) структура, указывающая часть метафайла, относительно его верхнего левого угла, которую следует отрисовать. |
| srcUnit | GraphicsUnit | Элемент перечисления [`GraphicsUnit`](../../graphicsunit/), определяющий единицу измерения, используемую для определения части метафайла, содержащейся в прямоугольнике, указанном параметром *srcRect*. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) делегат, указывающий метод, в который отправляются записи метафайла. |
| callbackData | IntPtr | Внутренний указатель, который требуется, но игнорируется. Вы можете передать Zero для этого параметра. |

### См. также

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [RectangleF](../../rectanglef/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, Rectangle, EnumerateMetafileProc, IntPtr, ImageAttributes) {#enumeratemetafile_29}

Отправляет записи указанного [`Metafile`](../../../aspose.drawing.imaging/metafile/) по одной в метод обратного вызова для отображения в указанном прямоугольнике с использованием указанных атрибутов изображения.

```csharp
public void EnumerateMetafile(Metafile metafile, Rectangle destRect, 
    EnumerateMetafileProc callback, IntPtr callbackData, ImageAttributes imageAttr)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) для перечисления. |
| destRect | Rectangle | [`Rectangle`](../../rectangle/) структура, указывающая расположение и размер отрисованного метафайла. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) делегат, указывающий метод, в который отправляются записи метафайла. |
| callbackData | IntPtr | Внутренний указатель, который требуется, но игнорируется. Вы можете передать Zero для этого параметра. |
| imageAttr | ImageAttributes | [`ImageAttributes`](../../../aspose.drawing.imaging/imageattributes/) которые указывают информацию об атрибутах изображения для отрисованного изображения. |

### См. также

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [Rectangle](../../rectangle/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [ImageAttributes](../../../aspose.drawing.imaging/imageattributes/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)


