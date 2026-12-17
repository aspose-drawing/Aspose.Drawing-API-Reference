---
title: "Graphics.EnumerateMetafile"
second_title: "Aspose.Drawing 适用于 .NET API 参考"
description: "Graphics 方法。将指定 Metafile 中的记录逐个发送到回调方法，以在指定点使用指定的图像属性进行显示。"
type: docs
weight: 460
url: /zh/net/aspose.drawing/graphics/enumeratemetafile/
---
## EnumerateMetafile(Metafile, PointF, EnumerateMetafileProc, IntPtr, ImageAttributes) {#enumeratemetafile_11}

将指定的 [`Metafile`](../../../aspose.drawing.imaging/metafile/) 中的记录逐个发送到回调方法，以使用指定的图像属性在指定点显示。

```csharp
public void EnumerateMetafile(Metafile metafile, PointF destPoint, EnumerateMetafileProc callback, 
    IntPtr callbackData, ImageAttributes imageAttr)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| metafile | Metafile | 要枚举的 [`Metafile`](../../../aspose.drawing.imaging/metafile/)。 |
| destPoint | PointF | [`PointF`](../../pointf/) 结构，指定绘制的 metafile 左上角的位置。 |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) 委托，指定接收 metafile 记录的方法。 |
| callbackData | IntPtr | 内部指针是必需的，但会被忽略。您可以为此参数传递 Zero。 |
| imageAttr | ImageAttributes | 指定绘制图像的图像属性信息的 [`ImageAttributes`](../../../aspose.drawing.imaging/imageattributes/)。 |

### 另请参阅

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [PointF](../../pointf/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [ImageAttributes](../../../aspose.drawing.imaging/imageattributes/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, PointF, EnumerateMetafileProc, IntPtr) {#enumeratemetafile_10}

将指定的 [`Metafile`](../../../aspose.drawing.imaging/metafile/) 中的记录逐个发送到回调方法，以在指定点显示。

```csharp
public void EnumerateMetafile(Metafile metafile, PointF destPoint, EnumerateMetafileProc callback, 
    IntPtr callbackData)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| metafile | Metafile | 要枚举的 [`Metafile`](../../../aspose.drawing.imaging/metafile/)。 |
| destPoint | PointF | [`PointF`](../../pointf/) 结构，指定绘制的 metafile 左上角的位置。 |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) 委托，指定接收 metafile 记录的方法。 |
| callbackData | IntPtr | 内部指针是必需的，但会被忽略。您可以为此参数传递 Zero。 |

### 另请参阅

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [PointF](../../pointf/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, PointF[], EnumerateMetafileProc) {#enumeratemetafile_15}

将指定的 [`Metafile`](../../../aspose.drawing.imaging/metafile/) 中的记录逐个发送到回调方法，以在指定的平行四边形中显示。

```csharp
public void EnumerateMetafile(Metafile metafile, PointF[] destPoints, 
    EnumerateMetafileProc callback)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| metafile | Metafile | 要枚举的 [`Metafile`](../../../aspose.drawing.imaging/metafile/)。 |
| destPoints | PointF[] | 由三个 [`PointF`](../../pointf/) 结构组成的数组，定义一个平行四边形，以确定绘制的 metafile 的大小和位置。 |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) 委托，指定接收 metafile 记录的方法。 |

### 另请参阅

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [PointF](../../pointf/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, Point, EnumerateMetafileProc) {#enumeratemetafile_3}

将指定的 [`Metafile`](../../../aspose.drawing.imaging/metafile/) 中的记录逐个发送到回调方法，以在指定点显示。

```csharp
public void EnumerateMetafile(Metafile metafile, Point destPoint, EnumerateMetafileProc callback)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| metafile | Metafile | 要枚举的 [`Metafile`](../../../aspose.drawing.imaging/metafile/)。 |
| destPoint | Point | [`Point`](../../point/) 结构，指定绘制的 metafile 左上角的位置。 |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) 委托，指定接收 metafile 记录的方法。 |

### 另请参阅

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [Point](../../point/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, Point, EnumerateMetafileProc, IntPtr) {#enumeratemetafile_4}

将指定的 [`Metafile`](../../../aspose.drawing.imaging/metafile/) 中的记录逐个发送到回调方法，以在指定点显示。

```csharp
public void EnumerateMetafile(Metafile metafile, Point destPoint, EnumerateMetafileProc callback, 
    IntPtr callbackData)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| metafile | Metafile | 要枚举的 [`Metafile`](../../../aspose.drawing.imaging/metafile/)。 |
| destPoint | Point | [`Point`](../../point/) 结构，指定绘制的 metafile 左上角的位置。 |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) 委托，指定接收 metafile 记录的方法。 |
| callbackData | IntPtr | 内部指针是必需的，但会被忽略。您可以为此参数传递 Zero。 |

### 另请参阅

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [Point](../../point/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, Point, EnumerateMetafileProc, IntPtr, ImageAttributes) {#enumeratemetafile_5}

将指定的 [`Metafile`](../../../aspose.drawing.imaging/metafile/) 中的记录逐个发送到回调方法，以使用指定的图像属性在指定点显示。

```csharp
public void EnumerateMetafile(Metafile metafile, Point destPoint, EnumerateMetafileProc callback, 
    IntPtr callbackData, ImageAttributes imageAttr)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| metafile | Metafile | 要枚举的 [`Metafile`](../../../aspose.drawing.imaging/metafile/)。 |
| destPoint | Point | [`Point`](../../point/) 结构，指定绘制的 metafile 左上角的位置。 |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) 委托，指定接收 metafile 记录的方法。 |
| callbackData | IntPtr | 内部指针是必需的，但会被忽略。您可以为此参数传递 Zero。 |
| imageAttr | ImageAttributes | 指定绘制图像的图像属性信息的 [`ImageAttributes`](../../../aspose.drawing.imaging/imageattributes/)。 |

### 另请参阅

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [Point](../../point/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [ImageAttributes](../../../aspose.drawing.imaging/imageattributes/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, RectangleF, EnumerateMetafileProc) {#enumeratemetafile_33}

将指定的 [`Metafile`](../../../aspose.drawing.imaging/metafile/) 的记录逐个发送到回调方法，以在指定的矩形中显示。

```csharp
public void EnumerateMetafile(Metafile metafile, RectangleF destRect, 
    EnumerateMetafileProc callback)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| metafile | Metafile | 要枚举的 [`Metafile`](../../../aspose.drawing.imaging/metafile/)。 |
| destRect | RectangleF | [`RectangleF`](../../rectanglef/) 结构，指定绘制的 metafile 的位置和大小。 |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) 委托，指定接收 metafile 记录的方法。 |

### 另请参阅

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [RectangleF](../../rectanglef/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, RectangleF, EnumerateMetafileProc, IntPtr) {#enumeratemetafile_34}

将指定的 [`Metafile`](../../../aspose.drawing.imaging/metafile/) 的记录逐个发送到回调方法，以在指定的矩形中显示。

```csharp
public void EnumerateMetafile(Metafile metafile, RectangleF destRect, 
    EnumerateMetafileProc callback, IntPtr callbackData)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| metafile | Metafile | 要枚举的 [`Metafile`](../../../aspose.drawing.imaging/metafile/)。 |
| destRect | RectangleF | [`RectangleF`](../../rectanglef/) 结构，指定绘制的 metafile 的位置和大小。 |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) 委托，指定接收 metafile 记录的方法。 |
| callbackData | IntPtr | 内部指针是必需的，但会被忽略。您可以为此参数传递 Zero。 |

### 另请参阅

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [RectangleF](../../rectanglef/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, RectangleF, EnumerateMetafileProc, IntPtr, ImageAttributes) {#enumeratemetafile_35}

将指定的 [`Metafile`](../../../aspose.drawing.imaging/metafile/) 的记录逐个发送到回调方法，以使用指定的图像属性在指定的矩形中显示。

```csharp
public void EnumerateMetafile(Metafile metafile, RectangleF destRect, 
    EnumerateMetafileProc callback, IntPtr callbackData, ImageAttributes imageAttr)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| metafile | Metafile | 要枚举的 [`Metafile`](../../../aspose.drawing.imaging/metafile/)。 |
| destRect | RectangleF | [`RectangleF`](../../rectanglef/) 结构，指定绘制的 metafile 的位置和大小。 |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) 委托，指定接收 metafile 记录的方法。 |
| callbackData | IntPtr | 内部指针是必需的，但会被忽略。您可以为此参数传递 Zero。 |
| imageAttr | ImageAttributes | 指定绘制图像的图像属性信息的 [`ImageAttributes`](../../../aspose.drawing.imaging/imageattributes/)。 |

### 另请参阅

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [RectangleF](../../rectanglef/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [ImageAttributes](../../../aspose.drawing.imaging/imageattributes/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, Rectangle, EnumerateMetafileProc) {#enumeratemetafile_27}

将指定的 [`Metafile`](../../../aspose.drawing.imaging/metafile/) 的记录逐个发送到回调方法，以在指定的矩形中显示。

```csharp
public void EnumerateMetafile(Metafile metafile, Rectangle destRect, EnumerateMetafileProc callback)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| metafile | Metafile | 要枚举的 [`Metafile`](../../../aspose.drawing.imaging/metafile/)。 |
| destRect | Rectangle | [`Rectangle`](../../rectangle/) 结构，指定绘制的 metafile 的位置和大小。 |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) 委托，指定接收 metafile 记录的方法。 |

### 另请参阅

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [Rectangle](../../rectangle/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, PointF, EnumerateMetafileProc) {#enumeratemetafile_9}

将指定的 [`Metafile`](../../../aspose.drawing.imaging/metafile/) 中的记录逐个发送到回调方法，以在指定点显示。

```csharp
public void EnumerateMetafile(Metafile metafile, PointF destPoint, EnumerateMetafileProc callback)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| metafile | Metafile | 要枚举的 [`Metafile`](../../../aspose.drawing.imaging/metafile/)。 |
| destPoint | PointF | [`PointF`](../../pointf/) 结构，指定绘制的 metafile 左上角的位置。 |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) 委托，指定接收 metafile 记录的方法。 |

### 另请参阅

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [PointF](../../pointf/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, PointF[], EnumerateMetafileProc, IntPtr) {#enumeratemetafile_16}

将指定的 [`Metafile`](../../../aspose.drawing.imaging/metafile/) 中的记录逐个发送到回调方法，以在指定的平行四边形中显示。

```csharp
public void EnumerateMetafile(Metafile metafile, PointF[] destPoints, 
    EnumerateMetafileProc callback, IntPtr callbackData)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| metafile | Metafile | 要枚举的 [`Metafile`](../../../aspose.drawing.imaging/metafile/)。 |
| destPoints | PointF[] | 由三个 [`PointF`](../../pointf/) 结构组成的数组，定义一个平行四边形，以确定绘制的 metafile 的大小和位置。 |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) 委托，指定接收 metafile 记录的方法。 |
| callbackData | IntPtr | 内部指针是必需的，但会被忽略。您可以为此参数传递 Zero。 |

### 另请参阅

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [PointF](../../pointf/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, Point[], EnumerateMetafileProc, IntPtr) {#enumeratemetafile_22}

将指定的 [`Metafile`](../../../aspose.drawing.imaging/metafile/) 中的记录逐个发送到回调方法，以在指定的平行四边形中显示。

```csharp
public void EnumerateMetafile(Metafile metafile, Point[] destPoints, 
    EnumerateMetafileProc callback, IntPtr callbackData)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| metafile | Metafile | 要枚举的 [`Metafile`](../../../aspose.drawing.imaging/metafile/)。 |
| destPoints | Point[] | 由三个 [`Point`](../../point/) 结构组成的数组，定义一个平行四边形，以确定绘制的 metafile 的大小和位置。 |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) 委托，指定接收 metafile 记录的方法。 |
| callbackData | IntPtr | 内部指针是必需的，但会被忽略。您可以为此参数传递 Zero。 |

### 另请参阅

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [Point](../../point/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, Point[], EnumerateMetafileProc) {#enumeratemetafile_21}

将指定的 [`Metafile`](../../../aspose.drawing.imaging/metafile/) 中的记录逐个发送到回调方法，以在指定的平行四边形中显示。

```csharp
public void EnumerateMetafile(Metafile metafile, Point[] destPoints, EnumerateMetafileProc callback)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| metafile | Metafile | 要枚举的 [`Metafile`](../../../aspose.drawing.imaging/metafile/)。 |
| destPoints | Point[] | 由三个 [`Point`](../../point/) 结构组成的数组，定义一个平行四边形，以确定绘制的 metafile 的大小和位置。 |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) 委托，指定接收 metafile 记录的方法。 |

### 另请参阅

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [Point](../../point/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, Point[], Rectangle, GraphicsUnit, EnumerateMetafileProc, IntPtr, ImageAttributes) {#enumeratemetafile_20}

将来自 [`Metafile`](../../../aspose.drawing.imaging/metafile/) 的选定矩形中的记录逐个发送到回调方法，以使用指定的图像属性在指定的平行四边形中显示。

```csharp
public void EnumerateMetafile(Metafile metafile, Point[] destPoints, Rectangle srcRect, 
    GraphicsUnit unit, EnumerateMetafileProc callback, IntPtr callbackData, 
    ImageAttributes imageAttr)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| metafile | Metafile | 要枚举的 [`Metafile`](../../../aspose.drawing.imaging/metafile/)。 |
| destPoints | Point[] | 由三个 [`Point`](../../point/) 结构组成的数组，定义一个平行四边形，以确定绘制的 metafile 的大小和位置。 |
| srcRect | Rectangle | [`Rectangle`](../../rectangle/) 结构，指定相对于 metafile 左上角的要绘制的部分。 |
| unit | GraphicsUnit | [`GraphicsUnit`](../../graphicsunit/) 枚举的成员，指定用于确定矩形（由 *srcRect* 参数指定）所包含的 metafile 部分的度量单位。 |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) 委托，指定接收 metafile 记录的方法。 |
| callbackData | IntPtr | 内部指针是必需的，但会被忽略。您可以为此参数传递 Zero。 |
| imageAttr | ImageAttributes | 指定绘制图像的图像属性信息的 [`ImageAttributes`](../../../aspose.drawing.imaging/imageattributes/)。 |

### 另请参阅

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

将来自 [`Metafile`](../../../aspose.drawing.imaging/metafile/) 的选定矩形中的记录逐个发送到回调方法，以在指定的平行四边形中显示。

```csharp
public void EnumerateMetafile(Metafile metafile, Point[] destPoints, Rectangle srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback, IntPtr callbackData)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| metafile | Metafile | 要枚举的 [`Metafile`](../../../aspose.drawing.imaging/metafile/)。 |
| destPoints | Point[] | 由三个 [`Point`](../../point/) 结构组成的数组，定义一个平行四边形，以确定绘制的 metafile 的大小和位置。 |
| srcRect | Rectangle | [`Rectangle`](../../rectangle/) 结构，指定相对于 metafile 左上角的要绘制的部分。 |
| srcUnit | GraphicsUnit | [`GraphicsUnit`](../../graphicsunit/) 枚举的成员，指定用于确定矩形（由 *srcRect* 参数指定）所包含的 metafile 部分的度量单位。 |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) 委托，指定接收 metafile 记录的方法。 |
| callbackData | IntPtr | 内部指针是必需的，但会被忽略。您可以为此参数传递 Zero。 |

### 另请参阅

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

将来自 [`Metafile`](../../../aspose.drawing.imaging/metafile/) 的选定矩形中的记录逐个发送到回调方法，以在指定的平行四边形中显示。

```csharp
public void EnumerateMetafile(Metafile metafile, Point[] destPoints, Rectangle srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| metafile | Metafile | 要枚举的 [`Metafile`](../../../aspose.drawing.imaging/metafile/)。 |
| destPoints | Point[] | 由三个 [`Point`](../../point/) 结构组成的数组，定义一个平行四边形，以确定绘制的 metafile 的大小和位置。 |
| srcRect | Rectangle | [`Rectangle`](../../rectangle/) 结构，指定相对于 metafile 左上角的要绘制的部分。 |
| srcUnit | GraphicsUnit | [`GraphicsUnit`](../../graphicsunit/) 枚举的成员，指定用于确定矩形（由 *srcRect* 参数指定）所包含的 metafile 部分的度量单位。 |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) 委托，指定接收 metafile 记录的方法。 |

### 另请参阅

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

将来自 [`Metafile`](../../../aspose.drawing.imaging/metafile/) 的选定矩形中的记录逐个发送到回调方法，以使用指定的图像属性在指定的平行四边形中显示。

```csharp
public void EnumerateMetafile(Metafile metafile, PointF[] destPoints, RectangleF srcRect, 
    GraphicsUnit unit, EnumerateMetafileProc callback, IntPtr callbackData, 
    ImageAttributes imageAttr)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| metafile | Metafile | 要枚举的 [`Metafile`](../../../aspose.drawing.imaging/metafile/)。 |
| destPoints | PointF[] | 由三个 [`PointF`](../../pointf/) 结构组成的数组，定义一个平行四边形，以确定绘制的 metafile 的大小和位置。 |
| srcRect | RectangleF | [`RectangleF`](../../rectanglef/) 结构，指定相对于 metafile 左上角的要绘制的部分。 |
| unit | GraphicsUnit | [`GraphicsUnit`](../../graphicsunit/) 枚举的成员，指定用于确定矩形（由 *srcRect* 参数指定）所包含的 metafile 部分的度量单位。 |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) 委托，指定接收 metafile 记录的方法。 |
| callbackData | IntPtr | 内部指针是必需的，但会被忽略。您可以为此参数传递 Zero。 |
| imageAttr | ImageAttributes | 指定绘制图像的图像属性信息的 [`ImageAttributes`](../../../aspose.drawing.imaging/imageattributes/)。 |

### 另请参阅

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

将来自 [`Metafile`](../../../aspose.drawing.imaging/metafile/) 的选定矩形中的记录逐个发送到回调方法，以在指定的平行四边形中显示。

```csharp
public void EnumerateMetafile(Metafile metafile, PointF[] destPoints, RectangleF srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback, IntPtr callbackData)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| metafile | Metafile | 要枚举的 [`Metafile`](../../../aspose.drawing.imaging/metafile/)。 |
| destPoints | PointF[] | 由三个 [`PointF`](../../pointf/) 结构组成的数组，定义一个平行四边形，以确定绘制的 metafile 的大小和位置。 |
| srcRect | RectangleF | [`RectangleF`](../../rectanglef/) 结构，指定相对于 metafile 左上角的要绘制的部分。 |
| srcUnit | GraphicsUnit | [`GraphicsUnit`](../../graphicsunit/) 枚举的成员，指定用于确定矩形（由 *srcRect* 参数指定）所包含的 metafile 部分的度量单位。 |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) 委托，指定接收 metafile 记录的方法。 |
| callbackData | IntPtr | 内部指针是必需的，但会被忽略。您可以为此参数传递 Zero。 |

### 另请参阅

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

将来自 S[`Metafile`](../../../aspose.drawing.imaging/metafile/) 的选定矩形中的记录逐个发送到回调方法，以在指定的平行四边形中显示。

```csharp
public void EnumerateMetafile(Metafile metafile, PointF[] destPoints, RectangleF srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| metafile | Metafile | 要枚举的 [`Metafile`](../../../aspose.drawing.imaging/metafile/)。 |
| destPoints | PointF[] | 由三个 [`PointF`](../../pointf/) 结构组成的数组，定义一个平行四边形，以确定绘制的 metafile 的大小和位置。 |
| srcRect | RectangleF | [`RectangleF`](../../rectanglef/) 结构，指定相对于 metafile 左上角的要绘制的部分。 |
| srcUnit | GraphicsUnit | [`GraphicsUnit`](../../graphicsunit/) 枚举的成员，指定用于确定矩形（由 *srcRect* 参数指定）所包含的 metafile 部分的度量单位。 |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) 委托，指定接收 metafile 记录的方法。 |

### 另请参阅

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

将来自 [`Metafile`](../../../aspose.drawing.imaging/metafile/) 的选定矩形的记录逐个发送到回调方法，以使用指定的图像属性在指定的矩形中显示。

```csharp
public void EnumerateMetafile(Metafile metafile, Rectangle destRect, Rectangle srcRect, 
    GraphicsUnit unit, EnumerateMetafileProc callback, IntPtr callbackData, 
    ImageAttributes imageAttr)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| metafile | Metafile | 要枚举的 [`Metafile`](../../../aspose.drawing.imaging/metafile/)。 |
| destRect | Rectangle | [`Rectangle`](../../rectangle/) 结构，指定绘制的 metafile 的位置和大小。 |
| srcRect | Rectangle | [`Rectangle`](../../rectangle/) 结构，指定相对于 metafile 左上角的要绘制的部分。 |
| unit | GraphicsUnit | [`GraphicsUnit`](../../graphicsunit/) 枚举的成员，指定用于确定矩形（由 *srcRect* 参数指定）所包含的 metafile 部分的度量单位。 |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) 委托，指定接收 metafile 记录的方法。 |
| callbackData | IntPtr | 内部指针是必需的，但会被忽略。您可以为此参数传递 Zero。 |
| imageAttr | ImageAttributes | 指定绘制图像的图像属性信息的 [`ImageAttributes`](../../../aspose.drawing.imaging/imageattributes/)。 |

### 另请参阅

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

将来自 [`Metafile`](../../../aspose.drawing.imaging/metafile/) 的选定矩形的记录逐个发送到回调方法，以在指定的矩形中显示。

```csharp
public void EnumerateMetafile(Metafile metafile, Rectangle destRect, Rectangle srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback, IntPtr callbackData)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| metafile | Metafile | 要枚举的 [`Metafile`](../../../aspose.drawing.imaging/metafile/)。 |
| destRect | Rectangle | [`Rectangle`](../../rectangle/) 结构，指定绘制的 metafile 的位置和大小。 |
| srcRect | Rectangle | [`Rectangle`](../../rectangle/) 结构，指定相对于 metafile 左上角的要绘制的部分。 |
| srcUnit | GraphicsUnit | [`GraphicsUnit`](../../graphicsunit/) 枚举的成员，指定用于确定矩形（由 *srcRect* 参数指定）所包含的 metafile 部分的度量单位。 |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) 委托，指定接收 metafile 记录的方法。 |
| callbackData | IntPtr | 内部指针是必需的，但会被忽略。您可以为此参数传递 Zero。 |

### 另请参阅

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [Rectangle](../../rectangle/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, Rectangle, Rectangle, GraphicsUnit, EnumerateMetafileProc) {#enumeratemetafile_24}

将来自 [`Metafile`](../../../aspose.drawing.imaging/metafile/) 的选定矩形的记录逐个发送到回调方法，以在指定的矩形中显示。

```csharp
public void EnumerateMetafile(Metafile metafile, Rectangle destRect, Rectangle srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| metafile | Metafile | 要枚举的 [`Metafile`](../../../aspose.drawing.imaging/metafile/)。 |
| destRect | Rectangle | [`Rectangle`](../../rectangle/) 结构，指定绘制的 metafile 的位置和大小。 |
| srcRect | Rectangle | [`Rectangle`](../../rectangle/) 结构，指定相对于 metafile 左上角的要绘制的部分。 |
| srcUnit | GraphicsUnit | [`GraphicsUnit`](../../graphicsunit/) 枚举的成员，指定用于确定矩形（由 *srcRect* 参数指定）所包含的 metafile 部分的度量单位。 |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) 委托，指定接收 metafile 记录的方法。 |

### 另请参阅

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [Rectangle](../../rectangle/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, PointF[], EnumerateMetafileProc, IntPtr, ImageAttributes) {#enumeratemetafile_17}

将指定的 [`Metafile`](../../../aspose.drawing.imaging/metafile/) 中的记录逐个发送到回调方法，以使用指定的图像属性在指定的平行四边形中显示。

```csharp
public void EnumerateMetafile(Metafile metafile, PointF[] destPoints, 
    EnumerateMetafileProc callback, IntPtr callbackData, ImageAttributes imageAttr)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| metafile | Metafile | 要枚举的 [`Metafile`](../../../aspose.drawing.imaging/metafile/)。 |
| destPoints | PointF[] | 由三个 [`PointF`](../../pointf/) 结构组成的数组，定义一个平行四边形，以确定绘制的 metafile 的大小和位置。 |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) 委托，指定接收 metafile 记录的方法。 |
| callbackData | IntPtr | 内部指针是必需的，但会被忽略。您可以为此参数传递 Zero。 |
| imageAttr | ImageAttributes | 指定绘制图像的图像属性信息的 [`ImageAttributes`](../../../aspose.drawing.imaging/imageattributes/)。 |

### 另请参阅

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [PointF](../../pointf/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [ImageAttributes](../../../aspose.drawing.imaging/imageattributes/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, RectangleF, RectangleF, GraphicsUnit, EnumerateMetafileProc, IntPtr, ImageAttributes) {#enumeratemetafile_32}

将来自 [`Metafile`](../../../aspose.drawing.imaging/metafile/) 的选定矩形的记录逐个发送到回调方法，以使用指定的图像属性在指定的矩形中显示。

```csharp
public void EnumerateMetafile(Metafile metafile, RectangleF destRect, RectangleF srcRect, 
    GraphicsUnit unit, EnumerateMetafileProc callback, IntPtr callbackData, 
    ImageAttributes imageAttr)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| metafile | Metafile | 要枚举的 [`Metafile`](../../../aspose.drawing.imaging/metafile/)。 |
| destRect | RectangleF | [`RectangleF`](../../rectanglef/) 结构，指定绘制的 metafile 的位置和大小。 |
| srcRect | RectangleF | [`RectangleF`](../../rectanglef/) 结构，指定相对于 metafile 左上角的要绘制的部分。 |
| unit | GraphicsUnit | [`GraphicsUnit`](../../graphicsunit/) 枚举的成员，指定用于确定矩形（由 *srcRect* 参数指定）所包含的 metafile 部分的度量单位。 |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) 委托，指定接收 metafile 记录的方法。 |
| callbackData | IntPtr | 内部指针是必需的，但会被忽略。您可以为此参数传递 Zero。 |
| imageAttr | ImageAttributes | 指定绘制图像的图像属性信息的 [`ImageAttributes`](../../../aspose.drawing.imaging/imageattributes/)。 |

### 另请参阅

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

将来自 [`Metafile`](../../../aspose.drawing.imaging/metafile/) 的选定矩形的记录逐个发送到回调方法，以在指定的矩形中显示。

```csharp
public void EnumerateMetafile(Metafile metafile, RectangleF destRect, RectangleF srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| metafile | Metafile | 要枚举的 [`Metafile`](../../../aspose.drawing.imaging/metafile/)。 |
| destRect | RectangleF | [`RectangleF`](../../rectanglef/) 结构，指定绘制的 metafile 的位置和大小。 |
| srcRect | RectangleF | [`RectangleF`](../../rectanglef/) 结构，指定相对于 metafile 左上角的要绘制的部分。 |
| srcUnit | GraphicsUnit | [`GraphicsUnit`](../../graphicsunit/) 枚举的成员，指定用于确定矩形（由 *srcRect* 参数指定）所包含的 metafile 部分的度量单位。 |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) 委托，指定接收 metafile 记录的方法。 |

### 另请参阅

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [RectangleF](../../rectanglef/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, Point, Rectangle, GraphicsUnit, EnumerateMetafileProc, IntPtr, ImageAttributes) {#enumeratemetafile_2}

将来自 [`Metafile`](../../../aspose.drawing.imaging/metafile/) 的选定矩形中的记录逐个发送到回调方法，以使用指定的图像属性在指定点显示。

```csharp
public void EnumerateMetafile(Metafile metafile, Point destPoint, Rectangle srcRect, 
    GraphicsUnit unit, EnumerateMetafileProc callback, IntPtr callbackData, 
    ImageAttributes imageAttr)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| metafile | Metafile | 要枚举的 [`Metafile`](../../../aspose.drawing.imaging/metafile/)。 |
| destPoint | Point | [`Point`](../../point/) 结构，指定绘制的 metafile 左上角的位置。 |
| srcRect | Rectangle | [`Rectangle`](../../rectangle/) 结构，指定相对于 metafile 左上角的要绘制的部分。 |
| unit | GraphicsUnit | [`GraphicsUnit`](../../graphicsunit/) 枚举的成员，指定用于确定矩形（由 *srcRect* 参数指定）所包含的 metafile 部分的度量单位。 |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) 委托，指定接收 metafile 记录的方法。 |
| callbackData | IntPtr | 内部指针是必需的，但会被忽略。您可以为此参数传递 Zero。 |
| imageAttr | ImageAttributes | 指定绘制图像的图像属性信息的 [`ImageAttributes`](../../../aspose.drawing.imaging/imageattributes/)。 |

### 另请参阅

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

将来自 [`Metafile`](../../../aspose.drawing.imaging/metafile/) 的选定矩形中的记录逐个发送到回调方法，以在指定点显示。

```csharp
public void EnumerateMetafile(Metafile metafile, Point destPoint, Rectangle srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback, IntPtr callbackData)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| metafile | Metafile | 要枚举的 [`Metafile`](../../../aspose.drawing.imaging/metafile/)。 |
| destPoint | Point | [`Point`](../../point/) 结构，指定绘制的 metafile 左上角的位置。 |
| srcRect | Rectangle | [`Rectangle`](../../rectangle/) 结构，指定相对于 metafile 左上角的要绘制的部分。 |
| srcUnit | GraphicsUnit | [`GraphicsUnit`](../../graphicsunit/) 枚举的成员，指定用于确定矩形（由 *srcRect* 参数指定）所包含的 metafile 部分的度量单位。 |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) 委托，指定接收 metafile 记录的方法。 |
| callbackData | IntPtr | 内部指针是必需的，但会被忽略。您可以为此参数传递 Zero。 |

### 另请参阅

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

将来自 [`Metafile`](../../../aspose.drawing.imaging/metafile/) 的选定矩形中的记录逐个发送到回调方法，以在指定点显示。

```csharp
public void EnumerateMetafile(Metafile metafile, Point destPoint, Rectangle srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| metafile | Metafile | 要枚举的 [`Metafile`](../../../aspose.drawing.imaging/metafile/)。 |
| destPoint | Point | [`Point`](../../point/) 结构，指定绘制的 metafile 左上角的位置。 |
| srcRect | Rectangle | [`Rectangle`](../../rectangle/) 结构，指定相对于 metafile 左上角的要绘制的部分。 |
| srcUnit | GraphicsUnit | [`GraphicsUnit`](../../graphicsunit/) 枚举的成员，指定用于确定矩形（由 *srcRect* 参数指定）所包含的 metafile 部分的度量单位。 |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) 委托，指定接收 metafile 记录的方法。 |

### 另请参阅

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

将指定的 [`Metafile`](../../../aspose.drawing.imaging/metafile/) 的记录逐个发送到回调方法，以在指定的矩形中显示。

```csharp
public void EnumerateMetafile(Metafile metafile, Rectangle destRect, 
    EnumerateMetafileProc callback, IntPtr callbackData)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| metafile | Metafile | 要枚举的 [`Metafile`](../../../aspose.drawing.imaging/metafile/)。 |
| destRect | Rectangle | [`RectangleF`](../../rectanglef/) 结构，指定绘制的 metafile 的位置和大小。 |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) 委托，指定接收 metafile 记录的方法。 |
| callbackData | IntPtr | 内部指针是必需的，但会被忽略。您可以为此参数传递 Zero。 |

### 另请参阅

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [Rectangle](../../rectangle/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, PointF, RectangleF, GraphicsUnit, EnumerateMetafileProc, IntPtr, ImageAttributes) {#enumeratemetafile_8}

将来自 [`Metafile`](../../../aspose.drawing.imaging/metafile/) 的选定矩形中的记录逐个发送到回调方法，以使用指定的图像属性在指定点显示。

```csharp
public void EnumerateMetafile(Metafile metafile, PointF destPoint, RectangleF srcRect, 
    GraphicsUnit unit, EnumerateMetafileProc callback, IntPtr callbackData, 
    ImageAttributes imageAttr)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| metafile | Metafile | 要枚举的 [`Metafile`](../../../aspose.drawing.imaging/metafile/)。 |
| destPoint | PointF | [`PointF`](../../pointf/) 结构，指定绘制的 metafile 左上角的位置。 |
| srcRect | RectangleF | [`RectangleF`](../../rectanglef/) 结构，指定相对于 metafile 左上角的要绘制的部分。 |
| unit | GraphicsUnit | [`GraphicsUnit`](../../graphicsunit/) 枚举的成员，指定用于确定矩形（由 *srcRect* 参数指定）所包含的 metafile 部分的度量单位。 |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) 委托，指定接收 metafile 记录的方法。 |
| callbackData | IntPtr | 内部指针是必需的，但会被忽略。您可以为此参数传递 Zero。 |
| imageAttr | ImageAttributes | 指定绘制图像的图像属性信息的 [`ImageAttributes`](../../../aspose.drawing.imaging/imageattributes/)。 |

### 另请参阅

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

将来自 [`Metafile`](../../../aspose.drawing.imaging/metafile/) 的选定矩形中的记录逐个发送到回调方法，以在指定点显示。

```csharp
public void EnumerateMetafile(Metafile metafile, PointF destPoint, RectangleF srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback, IntPtr callbackData)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| metafile | Metafile | 要枚举的 [`Metafile`](../../../aspose.drawing.imaging/metafile/)。 |
| destPoint | PointF | [`PointF`](../../pointf/) 结构，指定绘制的 metafile 左上角的位置。 |
| srcRect | RectangleF | [`RectangleF`](../../rectanglef/) 结构，指定相对于 metafile 左上角的要绘制的部分。 |
| srcUnit | GraphicsUnit | [`GraphicsUnit`](../../graphicsunit/) 枚举的成员，指定用于确定矩形（由 *srcRect* 参数指定）所包含的 metafile 部分的度量单位。 |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) 委托，指定接收 metafile 记录的方法。 |
| callbackData | IntPtr | 内部指针是必需的，但会被忽略。您可以为此参数传递 Zero。 |

### 另请参阅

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

将来自 [`Metafile`](../../../aspose.drawing.imaging/metafile/) 的选定矩形中的记录逐个发送到回调方法，以在指定点显示。

```csharp
public void EnumerateMetafile(Metafile metafile, PointF destPoint, RectangleF srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| metafile | Metafile | 要枚举的 [`Metafile`](../../../aspose.drawing.imaging/metafile/)。 |
| destPoint | PointF | [`PointF`](../../pointf/) 结构，指定绘制的 metafile 左上角的位置。 |
| srcRect | RectangleF | System.Drawing.RectangleF 结构，指定相对于左上角的元文件要绘制的部分。 |
| srcUnit | GraphicsUnit | [`GraphicsUnit`](../../graphicsunit/) 枚举的成员，指定用于确定矩形（由 *srcRect* 参数指定）所包含的 metafile 部分的度量单位。 |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) 委托，指定接收 metafile 记录的方法。 |

### 另请参阅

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

将指定的 [`Metafile`](../../../aspose.drawing.imaging/metafile/) 中的记录逐个发送到回调方法，以使用指定的图像属性在指定的平行四边形中显示。

```csharp
public void EnumerateMetafile(Metafile metafile, Point[] destPoints, 
    EnumerateMetafileProc callback, IntPtr callbackData, ImageAttributes imageAttr)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| metafile | Metafile | 要枚举的 [`Metafile`](../../../aspose.drawing.imaging/metafile/)。 |
| destPoints | Point[] | 由三个 [`Point`](../../point/) 结构组成的数组，定义一个平行四边形，以确定绘制的 metafile 的大小和位置。 |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) 委托，指定接收 metafile 记录的方法。 |
| callbackData | IntPtr | 内部指针是必需的，但会被忽略。您可以为此参数传递 Zero。 |
| imageAttr | ImageAttributes | 指定绘制图像的图像属性信息的 [`ImageAttributes`](../../../aspose.drawing.imaging/imageattributes/)。 |

### 另请参阅

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [Point](../../point/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [ImageAttributes](../../../aspose.drawing.imaging/imageattributes/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, RectangleF, RectangleF, GraphicsUnit, EnumerateMetafileProc, IntPtr) {#enumeratemetafile_31}

将来自 [`Metafile`](../../../aspose.drawing.imaging/metafile/) 的选定矩形的记录逐个发送到回调方法，以在指定的矩形中显示。

```csharp
public void EnumerateMetafile(Metafile metafile, RectangleF destRect, RectangleF srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback, IntPtr callbackData)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| metafile | Metafile | 要枚举的 [`Metafile`](../../../aspose.drawing.imaging/metafile/)。 |
| destRect | RectangleF | [`RectangleF`](../../rectanglef/) 结构，指定绘制的 metafile 的位置和大小。 |
| srcRect | RectangleF | [`RectangleF`](../../rectanglef/) 结构，指定相对于 metafile 左上角的要绘制的部分。 |
| srcUnit | GraphicsUnit | [`GraphicsUnit`](../../graphicsunit/) 枚举的成员，指定用于确定元文件中由 *srcRect* 参数指定的矩形所包含部分的度量单位。 |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) 委托，指定接收 metafile 记录的方法。 |
| callbackData | IntPtr | 内部指针是必需的，但会被忽略。您可以为此参数传递 Zero。 |

### 另请参阅

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [RectangleF](../../rectanglef/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, Rectangle, EnumerateMetafileProc, IntPtr, ImageAttributes) {#enumeratemetafile_29}

将指定的 [`Metafile`](../../../aspose.drawing.imaging/metafile/) 的记录逐个发送到回调方法，以使用指定的图像属性在指定的矩形中显示。

```csharp
public void EnumerateMetafile(Metafile metafile, Rectangle destRect, 
    EnumerateMetafileProc callback, IntPtr callbackData, ImageAttributes imageAttr)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| metafile | Metafile | 要枚举的 [`Metafile`](../../../aspose.drawing.imaging/metafile/)。 |
| destRect | Rectangle | [`Rectangle`](../../rectangle/) 结构，指定绘制的 metafile 的位置和大小。 |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) 委托，指定接收 metafile 记录的方法。 |
| callbackData | IntPtr | 内部指针是必需的，但会被忽略。您可以为此参数传递 Zero。 |
| imageAttr | ImageAttributes | 指定绘制图像的图像属性信息的 [`ImageAttributes`](../../../aspose.drawing.imaging/imageattributes/)。 |

### 另请参阅

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [Rectangle](../../rectangle/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [ImageAttributes](../../../aspose.drawing.imaging/imageattributes/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)


