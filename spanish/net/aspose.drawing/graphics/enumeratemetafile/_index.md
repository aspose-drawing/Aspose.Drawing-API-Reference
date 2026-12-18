---
title: "Graphics.EnumerateMetafile"
second_title: "Referencia de API de Aspose.Drawing para .NET"
description: "Método Graphics. Envía los registros del Metafile especificado uno a la vez a un método de devolución de llamada para mostrarlos en un punto especificado usando atributos de imagen especificados."
type: docs
weight: 460
url: /es/net/aspose.drawing/graphics/enumeratemetafile/
---
## EnumerateMetafile(Metafile, PointF, EnumerateMetafileProc, IntPtr, ImageAttributes) {#enumeratemetafile_11}

Envía los registros del [`Metafile`](../../../aspose.drawing.imaging/metafile/) especificado, uno a la vez, a un método de devolución de llamada para mostrarlos en un punto especificado usando los atributos de imagen especificados.

```csharp
public void EnumerateMetafile(Metafile metafile, PointF destPoint, EnumerateMetafileProc callback, 
    IntPtr callbackData, ImageAttributes imageAttr)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) para enumerar. |
| destPoint | PointF | [`PointF`](../../pointf/) estructura que especifica la ubicación de la esquina superior izquierda del metafile dibujado. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) delegado que especifica el método al que se envían los registros del metafile. |
| callbackData | IntPtr | Puntero interno que es requerido, pero se ignora. Puede pasar Zero para este parámetro. |
| imageAttr | ImageAttributes | [`ImageAttributes`](../../../aspose.drawing.imaging/imageattributes/) que especifica la información de atributos de imagen para la imagen dibujada. |

### Ver también

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [PointF](../../pointf/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [ImageAttributes](../../../aspose.drawing.imaging/imageattributes/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, PointF, EnumerateMetafileProc, IntPtr) {#enumeratemetafile_10}

Envía los registros del [`Metafile`](../../../aspose.drawing.imaging/metafile/) especificado, uno a la vez, a un método de devolución de llamada para mostrarlos en un punto especificado.

```csharp
public void EnumerateMetafile(Metafile metafile, PointF destPoint, EnumerateMetafileProc callback, 
    IntPtr callbackData)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) para enumerar. |
| destPoint | PointF | [`PointF`](../../pointf/) estructura que especifica la ubicación de la esquina superior izquierda del metafile dibujado. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) delegado que especifica el método al que se envían los registros del metafile. |
| callbackData | IntPtr | Puntero interno que es requerido, pero se ignora. Puede pasar Zero para este parámetro. |

### Ver también

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [PointF](../../pointf/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, PointF[], EnumerateMetafileProc) {#enumeratemetafile_15}

Envía los registros del [`Metafile`](../../../aspose.drawing.imaging/metafile/) especificado, uno a la vez, a un método de devolución de llamada para mostrarlos en un paralelogramo especificado.

```csharp
public void EnumerateMetafile(Metafile metafile, PointF[] destPoints, 
    EnumerateMetafileProc callback)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) para enumerar. |
| destPoints | PointF[] | Matriz de tres estructuras [`PointF`](../../pointf/) que definen un paralelogramo que determina el tamaño y la ubicación del metafile dibujado. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) delegado que especifica el método al que se envían los registros del metafile. |

### Ver también

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [PointF](../../pointf/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, Point, EnumerateMetafileProc) {#enumeratemetafile_3}

Envía los registros del [`Metafile`](../../../aspose.drawing.imaging/metafile/) especificado, uno a la vez, a un método de devolución de llamada para mostrarlos en un punto especificado.

```csharp
public void EnumerateMetafile(Metafile metafile, Point destPoint, EnumerateMetafileProc callback)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) para enumerar. |
| destPoint | Point | [`Point`](../../point/) estructura que especifica la ubicación de la esquina superior izquierda del metafile dibujado. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) delegado que especifica el método al que se envían los registros del metafile. |

### Ver también

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [Point](../../point/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, Point, EnumerateMetafileProc, IntPtr) {#enumeratemetafile_4}

Envía los registros del [`Metafile`](../../../aspose.drawing.imaging/metafile/) especificado, uno a la vez, a un método de devolución de llamada para mostrarlos en un punto especificado.

```csharp
public void EnumerateMetafile(Metafile metafile, Point destPoint, EnumerateMetafileProc callback, 
    IntPtr callbackData)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) para enumerar. |
| destPoint | Point | [`Point`](../../point/) estructura que especifica la ubicación de la esquina superior izquierda del metafile dibujado. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) delegado que especifica el método al que se envían los registros del metafile. |
| callbackData | IntPtr | Puntero interno que es requerido, pero se ignora. Puede pasar Zero para este parámetro. |

### Ver también

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [Point](../../point/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, Point, EnumerateMetafileProc, IntPtr, ImageAttributes) {#enumeratemetafile_5}

Envía los registros del [`Metafile`](../../../aspose.drawing.imaging/metafile/) especificado, uno a la vez, a un método de devolución de llamada para mostrarlos en un punto especificado usando los atributos de imagen especificados.

```csharp
public void EnumerateMetafile(Metafile metafile, Point destPoint, EnumerateMetafileProc callback, 
    IntPtr callbackData, ImageAttributes imageAttr)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) para enumerar. |
| destPoint | Point | [`Point`](../../point/) estructura que especifica la ubicación de la esquina superior izquierda del metafile dibujado. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) delegado que especifica el método al que se envían los registros del metafile. |
| callbackData | IntPtr | Puntero interno que es requerido, pero se ignora. Puede pasar Zero para este parámetro. |
| imageAttr | ImageAttributes | [`ImageAttributes`](../../../aspose.drawing.imaging/imageattributes/) que especifica la información de atributos de imagen para la imagen dibujada. |

### Ver también

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [Point](../../point/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [ImageAttributes](../../../aspose.drawing.imaging/imageattributes/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, RectangleF, EnumerateMetafileProc) {#enumeratemetafile_33}

Envía los registros del [`Metafile`](../../../aspose.drawing.imaging/metafile/) especificado, uno a la vez, a un método de devolución de llamada para mostrarlos en un rectángulo especificado.

```csharp
public void EnumerateMetafile(Metafile metafile, RectangleF destRect, 
    EnumerateMetafileProc callback)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) para enumerar. |
| destRect | RectangleF | [`RectangleF`](../../rectanglef/) estructura que especifica la ubicación y el tamaño del metafile dibujado. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) delegado que especifica el método al que se envían los registros del metafile. |

### Ver también

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [RectangleF](../../rectanglef/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, RectangleF, EnumerateMetafileProc, IntPtr) {#enumeratemetafile_34}

Envía los registros del [`Metafile`](../../../aspose.drawing.imaging/metafile/) especificado, uno a la vez, a un método de devolución de llamada para mostrarlos en un rectángulo especificado.

```csharp
public void EnumerateMetafile(Metafile metafile, RectangleF destRect, 
    EnumerateMetafileProc callback, IntPtr callbackData)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) para enumerar. |
| destRect | RectangleF | [`RectangleF`](../../rectanglef/) estructura que especifica la ubicación y el tamaño del metafile dibujado. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) delegado que especifica el método al que se envían los registros del metafile. |
| callbackData | IntPtr | Puntero interno que es requerido, pero se ignora. Puede pasar Zero para este parámetro. |

### Ver también

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [RectangleF](../../rectanglef/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, RectangleF, EnumerateMetafileProc, IntPtr, ImageAttributes) {#enumeratemetafile_35}

Envía los registros del [`Metafile`](../../../aspose.drawing.imaging/metafile/) especificado, uno a la vez, a un método de devolución de llamada para mostrarlos en un rectángulo especificado usando los atributos de imagen especificados.

```csharp
public void EnumerateMetafile(Metafile metafile, RectangleF destRect, 
    EnumerateMetafileProc callback, IntPtr callbackData, ImageAttributes imageAttr)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) para enumerar. |
| destRect | RectangleF | [`RectangleF`](../../rectanglef/) estructura que especifica la ubicación y el tamaño del metafile dibujado. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) delegado que especifica el método al que se envían los registros del metafile. |
| callbackData | IntPtr | Puntero interno que es requerido, pero se ignora. Puede pasar Zero para este parámetro. |
| imageAttr | ImageAttributes | [`ImageAttributes`](../../../aspose.drawing.imaging/imageattributes/) que especifica la información de atributos de imagen para la imagen dibujada. |

### Ver también

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [RectangleF](../../rectanglef/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [ImageAttributes](../../../aspose.drawing.imaging/imageattributes/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, Rectangle, EnumerateMetafileProc) {#enumeratemetafile_27}

Envía los registros del [`Metafile`](../../../aspose.drawing.imaging/metafile/) especificado, uno a la vez, a un método de devolución de llamada para mostrarlos en un rectángulo especificado.

```csharp
public void EnumerateMetafile(Metafile metafile, Rectangle destRect, EnumerateMetafileProc callback)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) para enumerar. |
| destRect | Rectangle | [`Rectangle`](../../rectangle/) estructura que especifica la ubicación y el tamaño del metafile dibujado. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) delegado que especifica el método al que se envían los registros del metafile. |

### Ver también

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [Rectangle](../../rectangle/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, PointF, EnumerateMetafileProc) {#enumeratemetafile_9}

Envía los registros del [`Metafile`](../../../aspose.drawing.imaging/metafile/) especificado, uno a la vez, a un método de devolución de llamada para mostrarlos en un punto especificado.

```csharp
public void EnumerateMetafile(Metafile metafile, PointF destPoint, EnumerateMetafileProc callback)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) para enumerar. |
| destPoint | PointF | [`PointF`](../../pointf/) estructura que especifica la ubicación de la esquina superior izquierda del metafile dibujado. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) delegado que especifica el método al que se envían los registros del metafile. |

### Ver también

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [PointF](../../pointf/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, PointF[], EnumerateMetafileProc, IntPtr) {#enumeratemetafile_16}

Envía los registros del [`Metafile`](../../../aspose.drawing.imaging/metafile/) especificado, uno a la vez, a un método de devolución de llamada para mostrarlos en un paralelogramo especificado.

```csharp
public void EnumerateMetafile(Metafile metafile, PointF[] destPoints, 
    EnumerateMetafileProc callback, IntPtr callbackData)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) para enumerar. |
| destPoints | PointF[] | Matriz de tres estructuras [`PointF`](../../pointf/) que definen un paralelogramo que determina el tamaño y la ubicación del metafile dibujado. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) delegado que especifica el método al que se envían los registros del metafile. |
| callbackData | IntPtr | Puntero interno que es requerido, pero se ignora. Puede pasar Zero para este parámetro. |

### Ver también

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [PointF](../../pointf/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, Point[], EnumerateMetafileProc, IntPtr) {#enumeratemetafile_22}

Envía los registros del [`Metafile`](../../../aspose.drawing.imaging/metafile/) especificado, uno a la vez, a un método de devolución de llamada para mostrarlos en un paralelogramo especificado.

```csharp
public void EnumerateMetafile(Metafile metafile, Point[] destPoints, 
    EnumerateMetafileProc callback, IntPtr callbackData)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) para enumerar. |
| destPoints | Point[] | Matriz de tres estructuras [`Point`](../../point/) que definen un paralelogramo que determina el tamaño y la ubicación del metafile dibujado. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) delegado que especifica el método al que se envían los registros del metafile. |
| callbackData | IntPtr | Puntero interno que es requerido, pero se ignora. Puede pasar Zero para este parámetro. |

### Ver también

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [Point](../../point/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, Point[], EnumerateMetafileProc) {#enumeratemetafile_21}

Envía los registros del [`Metafile`](../../../aspose.drawing.imaging/metafile/) especificado, uno a la vez, a un método de devolución de llamada para mostrarlos en un paralelogramo especificado.

```csharp
public void EnumerateMetafile(Metafile metafile, Point[] destPoints, EnumerateMetafileProc callback)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) para enumerar. |
| destPoints | Point[] | Matriz de tres estructuras [`Point`](../../point/) que definen un paralelogramo que determina el tamaño y la ubicación del metafile dibujado. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) delegado que especifica el método al que se envían los registros del metafile. |

### Ver también

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [Point](../../point/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, Point[], Rectangle, GraphicsUnit, EnumerateMetafileProc, IntPtr, ImageAttributes) {#enumeratemetafile_20}

Envía los registros en un rectángulo seleccionado de un [`Metafile`](../../../aspose.drawing.imaging/metafile/), uno a la vez, a un método de devolución de llamada para mostrarlos en un paralelogramo especificado usando los atributos de imagen especificados.

```csharp
public void EnumerateMetafile(Metafile metafile, Point[] destPoints, Rectangle srcRect, 
    GraphicsUnit unit, EnumerateMetafileProc callback, IntPtr callbackData, 
    ImageAttributes imageAttr)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) para enumerar. |
| destPoints | Point[] | Matriz de tres estructuras [`Point`](../../point/) que definen un paralelogramo que determina el tamaño y la ubicación del metafile dibujado. |
| srcRect | Rectangle | [`Rectangle`](../../rectangle/) estructura que especifica la porción del metafile, relativa a su esquina superior izquierda, para dibujar. |
| unit | GraphicsUnit | Miembro de la enumeración [`GraphicsUnit`](../../graphicsunit/) que especifica la unidad de medida utilizada para determinar la porción del metafile que contiene el rectángulo especificado por el parámetro *srcRect*. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) delegado que especifica el método al que se envían los registros del metafile. |
| callbackData | IntPtr | Puntero interno que es requerido, pero se ignora. Puede pasar Zero para este parámetro. |
| imageAttr | ImageAttributes | [`ImageAttributes`](../../../aspose.drawing.imaging/imageattributes/) que especifica la información de atributos de imagen para la imagen dibujada. |

### Ver también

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

Envía los registros en un rectángulo seleccionado de un [`Metafile`](../../../aspose.drawing.imaging/metafile/), uno a la vez, a un método de devolución de llamada para mostrarlos en un paralelogramo especificado.

```csharp
public void EnumerateMetafile(Metafile metafile, Point[] destPoints, Rectangle srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback, IntPtr callbackData)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) para enumerar. |
| destPoints | Point[] | Matriz de tres estructuras [`Point`](../../point/) que definen un paralelogramo que determina el tamaño y la ubicación del metafile dibujado. |
| srcRect | Rectangle | [`Rectangle`](../../rectangle/) estructura que especifica la porción del metafile, relativa a su esquina superior izquierda, para dibujar. |
| srcUnit | GraphicsUnit | Miembro de la enumeración [`GraphicsUnit`](../../graphicsunit/) que especifica la unidad de medida utilizada para determinar la porción del metafile que contiene el rectángulo especificado por el parámetro *srcRect*. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) delegado que especifica el método al que se envían los registros del metafile. |
| callbackData | IntPtr | Puntero interno que es requerido, pero se ignora. Puede pasar Zero para este parámetro. |

### Ver también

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

Envía los registros en un rectángulo seleccionado de un [`Metafile`](../../../aspose.drawing.imaging/metafile/), uno a la vez, a un método de devolución de llamada para mostrarlos en un paralelogramo especificado.

```csharp
public void EnumerateMetafile(Metafile metafile, Point[] destPoints, Rectangle srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) para enumerar. |
| destPoints | Point[] | Matriz de tres estructuras [`Point`](../../point/) que definen un paralelogramo que determina el tamaño y la ubicación del metafile dibujado. |
| srcRect | Rectangle | [`Rectangle`](../../rectangle/) estructura que especifica la porción del metafile, relativa a su esquina superior izquierda, para dibujar. |
| srcUnit | GraphicsUnit | Miembro de la enumeración [`GraphicsUnit`](../../graphicsunit/) que especifica la unidad de medida utilizada para determinar la porción del metafile que contiene el rectángulo especificado por el parámetro *srcRect*. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) delegado que especifica el método al que se envían los registros del metafile. |

### Ver también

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

Envía los registros en un rectángulo seleccionado de un [`Metafile`](../../../aspose.drawing.imaging/metafile/), uno a la vez, a un método de devolución de llamada para mostrarlos en un paralelogramo especificado usando los atributos de imagen especificados.

```csharp
public void EnumerateMetafile(Metafile metafile, PointF[] destPoints, RectangleF srcRect, 
    GraphicsUnit unit, EnumerateMetafileProc callback, IntPtr callbackData, 
    ImageAttributes imageAttr)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) para enumerar. |
| destPoints | PointF[] | Matriz de tres estructuras [`PointF`](../../pointf/) que definen un paralelogramo que determina el tamaño y la ubicación del metafile dibujado. |
| srcRect | RectangleF | [`RectangleF`](../../rectanglef/) estructura que especifica la porción del metafile, relativa a su esquina superior izquierda, para dibujar. |
| unit | GraphicsUnit | Miembro de la enumeración [`GraphicsUnit`](../../graphicsunit/) que especifica la unidad de medida utilizada para determinar la porción del metafile que contiene el rectángulo especificado por el parámetro *srcRect*. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) delegado que especifica el método al que se envían los registros del metafile. |
| callbackData | IntPtr | Puntero interno que es requerido, pero se ignora. Puede pasar Zero para este parámetro. |
| imageAttr | ImageAttributes | [`ImageAttributes`](../../../aspose.drawing.imaging/imageattributes/) que especifica la información de atributos de imagen para la imagen dibujada. |

### Ver también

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

Envía los registros en un rectángulo seleccionado de un [`Metafile`](../../../aspose.drawing.imaging/metafile/), uno a la vez, a un método de devolución de llamada para mostrarlos en un paralelogramo especificado.

```csharp
public void EnumerateMetafile(Metafile metafile, PointF[] destPoints, RectangleF srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback, IntPtr callbackData)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) para enumerar. |
| destPoints | PointF[] | Matriz de tres estructuras [`PointF`](../../pointf/) que definen un paralelogramo que determina el tamaño y la ubicación del metafile dibujado. |
| srcRect | RectangleF | [`RectangleF`](../../rectanglef/) estructura que especifica la porción del metafile, relativa a su esquina superior izquierda, para dibujar. |
| srcUnit | GraphicsUnit | Miembro de la enumeración [`GraphicsUnit`](../../graphicsunit/) que especifica la unidad de medida utilizada para determinar la porción del metafile que contiene el rectángulo especificado por el parámetro *srcRect*. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) delegado que especifica el método al que se envían los registros del metafile. |
| callbackData | IntPtr | Puntero interno que es requerido, pero se ignora. Puede pasar Zero para este parámetro. |

### Ver también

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

Envía los registros en un rectángulo seleccionado de un S[`Metafile`](../../../aspose.drawing.imaging/metafile/), uno a la vez, a un método de devolución de llamada para mostrarlos en un paralelogramo especificado.

```csharp
public void EnumerateMetafile(Metafile metafile, PointF[] destPoints, RectangleF srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) para enumerar. |
| destPoints | PointF[] | Matriz de tres estructuras [`PointF`](../../pointf/) que definen un paralelogramo que determina el tamaño y la ubicación del metafile dibujado. |
| srcRect | RectangleF | [`RectangleF`](../../rectanglef/) estructura que especifica la porción del metafile, relativa a su esquina superior izquierda, para dibujar. |
| srcUnit | GraphicsUnit | Miembro de la enumeración [`GraphicsUnit`](../../graphicsunit/) que especifica la unidad de medida utilizada para determinar la porción del metafile que contiene el rectángulo especificado por el parámetro *srcRect*. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) delegado que especifica el método al que se envían los registros del metafile. |

### Ver también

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

Envía los registros de un rectángulo seleccionado de un [`Metafile`](../../../aspose.drawing.imaging/metafile/), uno a la vez, a un método de devolución de llamada para mostrarlos en un rectángulo especificado usando los atributos de imagen especificados.

```csharp
public void EnumerateMetafile(Metafile metafile, Rectangle destRect, Rectangle srcRect, 
    GraphicsUnit unit, EnumerateMetafileProc callback, IntPtr callbackData, 
    ImageAttributes imageAttr)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) para enumerar. |
| destRect | Rectangle | [`Rectangle`](../../rectangle/) estructura que especifica la ubicación y el tamaño del metafile dibujado. |
| srcRect | Rectangle | [`Rectangle`](../../rectangle/) estructura que especifica la porción del metafile, relativa a su esquina superior izquierda, para dibujar. |
| unit | GraphicsUnit | Miembro de la enumeración [`GraphicsUnit`](../../graphicsunit/) que especifica la unidad de medida utilizada para determinar la porción del metafile que contiene el rectángulo especificado por el parámetro *srcRect*. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) delegado que especifica el método al que se envían los registros del metafile. |
| callbackData | IntPtr | Puntero interno que es requerido, pero se ignora. Puede pasar Zero para este parámetro. |
| imageAttr | ImageAttributes | [`ImageAttributes`](../../../aspose.drawing.imaging/imageattributes/) que especifica la información de atributos de imagen para la imagen dibujada. |

### Ver también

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

Envía los registros de un rectángulo seleccionado de un [`Metafile`](../../../aspose.drawing.imaging/metafile/), uno a la vez, a un método de devolución de llamada para mostrarlos en un rectángulo especificado.

```csharp
public void EnumerateMetafile(Metafile metafile, Rectangle destRect, Rectangle srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback, IntPtr callbackData)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) para enumerar. |
| destRect | Rectangle | [`Rectangle`](../../rectangle/) estructura que especifica la ubicación y el tamaño del metafile dibujado. |
| srcRect | Rectangle | [`Rectangle`](../../rectangle/) estructura que especifica la porción del metafile, relativa a su esquina superior izquierda, para dibujar. |
| srcUnit | GraphicsUnit | Miembro de la enumeración [`GraphicsUnit`](../../graphicsunit/) que especifica la unidad de medida utilizada para determinar la porción del metafile que contiene el rectángulo especificado por el parámetro *srcRect*. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) delegado que especifica el método al que se envían los registros del metafile. |
| callbackData | IntPtr | Puntero interno que es requerido, pero se ignora. Puede pasar Zero para este parámetro. |

### Ver también

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [Rectangle](../../rectangle/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, Rectangle, Rectangle, GraphicsUnit, EnumerateMetafileProc) {#enumeratemetafile_24}

Envía los registros de un rectángulo seleccionado de un [`Metafile`](../../../aspose.drawing.imaging/metafile/), uno a la vez, a un método de devolución de llamada para mostrarlos en un rectángulo especificado.

```csharp
public void EnumerateMetafile(Metafile metafile, Rectangle destRect, Rectangle srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) para enumerar. |
| destRect | Rectangle | [`Rectangle`](../../rectangle/) estructura que especifica la ubicación y el tamaño del metafile dibujado. |
| srcRect | Rectangle | [`Rectangle`](../../rectangle/) estructura que especifica la porción del metafile, relativa a su esquina superior izquierda, para dibujar. |
| srcUnit | GraphicsUnit | Miembro de la enumeración [`GraphicsUnit`](../../graphicsunit/) que especifica la unidad de medida utilizada para determinar la porción del metafile que contiene el rectángulo especificado por el parámetro *srcRect*. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) delegado que especifica el método al que se envían los registros del metafile. |

### Ver también

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [Rectangle](../../rectangle/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, PointF[], EnumerateMetafileProc, IntPtr, ImageAttributes) {#enumeratemetafile_17}

Envía los registros del [`Metafile`](../../../aspose.drawing.imaging/metafile/) especificado, uno a la vez, a un método de devolución de llamada para mostrarlos en un paralelogramo especificado usando los atributos de imagen especificados.

```csharp
public void EnumerateMetafile(Metafile metafile, PointF[] destPoints, 
    EnumerateMetafileProc callback, IntPtr callbackData, ImageAttributes imageAttr)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) para enumerar. |
| destPoints | PointF[] | Matriz de tres estructuras [`PointF`](../../pointf/) que definen un paralelogramo que determina el tamaño y la ubicación del metafile dibujado. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) delegado que especifica el método al que se envían los registros del metafile. |
| callbackData | IntPtr | Puntero interno que es requerido, pero se ignora. Puede pasar Zero para este parámetro. |
| imageAttr | ImageAttributes | [`ImageAttributes`](../../../aspose.drawing.imaging/imageattributes/) que especifica la información de atributos de imagen para la imagen dibujada. |

### Ver también

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [PointF](../../pointf/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [ImageAttributes](../../../aspose.drawing.imaging/imageattributes/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, RectangleF, RectangleF, GraphicsUnit, EnumerateMetafileProc, IntPtr, ImageAttributes) {#enumeratemetafile_32}

Envía los registros de un rectángulo seleccionado de un [`Metafile`](../../../aspose.drawing.imaging/metafile/), uno a la vez, a un método de devolución de llamada para mostrarlos en un rectángulo especificado usando los atributos de imagen especificados.

```csharp
public void EnumerateMetafile(Metafile metafile, RectangleF destRect, RectangleF srcRect, 
    GraphicsUnit unit, EnumerateMetafileProc callback, IntPtr callbackData, 
    ImageAttributes imageAttr)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) para enumerar. |
| destRect | RectangleF | [`RectangleF`](../../rectanglef/) estructura que especifica la ubicación y el tamaño del metafile dibujado. |
| srcRect | RectangleF | [`RectangleF`](../../rectanglef/) estructura que especifica la porción del metafile, relativa a su esquina superior izquierda, para dibujar. |
| unit | GraphicsUnit | Miembro de la enumeración [`GraphicsUnit`](../../graphicsunit/) que especifica la unidad de medida utilizada para determinar la porción del metafile que contiene el rectángulo especificado por el parámetro *srcRect*. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) delegado que especifica el método al que se envían los registros del metafile. |
| callbackData | IntPtr | Puntero interno que es requerido, pero se ignora. Puede pasar Zero para este parámetro. |
| imageAttr | ImageAttributes | [`ImageAttributes`](../../../aspose.drawing.imaging/imageattributes/) que especifica la información de atributos de imagen para la imagen dibujada. |

### Ver también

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

Envía los registros de un rectángulo seleccionado de un [`Metafile`](../../../aspose.drawing.imaging/metafile/), uno a la vez, a un método de devolución de llamada para mostrarlos en un rectángulo especificado.

```csharp
public void EnumerateMetafile(Metafile metafile, RectangleF destRect, RectangleF srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) para enumerar. |
| destRect | RectangleF | [`RectangleF`](../../rectanglef/) estructura que especifica la ubicación y el tamaño del metafile dibujado. |
| srcRect | RectangleF | [`RectangleF`](../../rectanglef/) estructura que especifica la porción del metafile, relativa a su esquina superior izquierda, para dibujar. |
| srcUnit | GraphicsUnit | Miembro de la enumeración [`GraphicsUnit`](../../graphicsunit/) que especifica la unidad de medida utilizada para determinar la porción del metafile que contiene el rectángulo especificado por el parámetro *srcRect*. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) delegado que especifica el método al que se envían los registros del metafile. |

### Ver también

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [RectangleF](../../rectanglef/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, Point, Rectangle, GraphicsUnit, EnumerateMetafileProc, IntPtr, ImageAttributes) {#enumeratemetafile_2}

Envía los registros en un rectángulo seleccionado de un [`Metafile`](../../../aspose.drawing.imaging/metafile/), uno a la vez, a un método de devolución de llamada para mostrarlos en un punto especificado usando los atributos de imagen especificados.

```csharp
public void EnumerateMetafile(Metafile metafile, Point destPoint, Rectangle srcRect, 
    GraphicsUnit unit, EnumerateMetafileProc callback, IntPtr callbackData, 
    ImageAttributes imageAttr)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) para enumerar. |
| destPoint | Point | [`Point`](../../point/) estructura que especifica la ubicación de la esquina superior izquierda del metafile dibujado. |
| srcRect | Rectangle | [`Rectangle`](../../rectangle/) estructura que especifica la porción del metafile, relativa a su esquina superior izquierda, para dibujar. |
| unit | GraphicsUnit | Miembro de la enumeración [`GraphicsUnit`](../../graphicsunit/) que especifica la unidad de medida utilizada para determinar la porción del metafile que contiene el rectángulo especificado por el parámetro *srcRect*. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) delegado que especifica el método al que se envían los registros del metafile. |
| callbackData | IntPtr | Puntero interno que es requerido, pero se ignora. Puede pasar Zero para este parámetro. |
| imageAttr | ImageAttributes | [`ImageAttributes`](../../../aspose.drawing.imaging/imageattributes/) que especifica la información de atributos de imagen para la imagen dibujada. |

### Ver también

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

Envía los registros en un rectángulo seleccionado de un [`Metafile`](../../../aspose.drawing.imaging/metafile/), uno a la vez, a un método de devolución de llamada para mostrarlos en un punto especificado.

```csharp
public void EnumerateMetafile(Metafile metafile, Point destPoint, Rectangle srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback, IntPtr callbackData)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) para enumerar. |
| destPoint | Point | [`Point`](../../point/) estructura que especifica la ubicación de la esquina superior izquierda del metafile dibujado. |
| srcRect | Rectangle | [`Rectangle`](../../rectangle/) estructura que especifica la porción del metafile, relativa a su esquina superior izquierda, para dibujar. |
| srcUnit | GraphicsUnit | Miembro de la enumeración [`GraphicsUnit`](../../graphicsunit/) que especifica la unidad de medida utilizada para determinar la porción del metafile que contiene el rectángulo especificado por el parámetro *srcRect*. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) delegado que especifica el método al que se envían los registros del metafile. |
| callbackData | IntPtr | Puntero interno que es requerido, pero se ignora. Puede pasar Zero para este parámetro. |

### Ver también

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

Envía los registros en un rectángulo seleccionado de un [`Metafile`](../../../aspose.drawing.imaging/metafile/), uno a la vez, a un método de devolución de llamada para mostrarlos en un punto especificado.

```csharp
public void EnumerateMetafile(Metafile metafile, Point destPoint, Rectangle srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) para enumerar. |
| destPoint | Point | [`Point`](../../point/) estructura que especifica la ubicación de la esquina superior izquierda del metafile dibujado. |
| srcRect | Rectangle | [`Rectangle`](../../rectangle/) estructura que especifica la porción del metafile, relativa a su esquina superior izquierda, para dibujar. |
| srcUnit | GraphicsUnit | Miembro de la enumeración [`GraphicsUnit`](../../graphicsunit/) que especifica la unidad de medida utilizada para determinar la porción del metafile que contiene el rectángulo especificado por el parámetro *srcRect*. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) delegado que especifica el método al que se envían los registros del metafile. |

### Ver también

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

Envía los registros del [`Metafile`](../../../aspose.drawing.imaging/metafile/) especificado, uno a la vez, a un método de devolución de llamada para mostrarlos en un rectángulo especificado.

```csharp
public void EnumerateMetafile(Metafile metafile, Rectangle destRect, 
    EnumerateMetafileProc callback, IntPtr callbackData)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) para enumerar. |
| destRect | Rectangle | [`RectangleF`](../../rectanglef/) estructura que especifica la ubicación y el tamaño del metafile dibujado. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) delegado que especifica el método al que se envían los registros del metafile. |
| callbackData | IntPtr | Puntero interno que es requerido, pero se ignora. Puede pasar Zero para este parámetro. |

### Ver también

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [Rectangle](../../rectangle/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, PointF, RectangleF, GraphicsUnit, EnumerateMetafileProc, IntPtr, ImageAttributes) {#enumeratemetafile_8}

Envía los registros en un rectángulo seleccionado de un [`Metafile`](../../../aspose.drawing.imaging/metafile/), uno a la vez, a un método de devolución de llamada para mostrarlos en un punto especificado usando los atributos de imagen especificados.

```csharp
public void EnumerateMetafile(Metafile metafile, PointF destPoint, RectangleF srcRect, 
    GraphicsUnit unit, EnumerateMetafileProc callback, IntPtr callbackData, 
    ImageAttributes imageAttr)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) para enumerar. |
| destPoint | PointF | [`PointF`](../../pointf/) estructura que especifica la ubicación de la esquina superior izquierda del metafile dibujado. |
| srcRect | RectangleF | [`RectangleF`](../../rectanglef/) estructura que especifica la porción del metafile, relativa a su esquina superior izquierda, para dibujar. |
| unit | GraphicsUnit | Miembro de la enumeración [`GraphicsUnit`](../../graphicsunit/) que especifica la unidad de medida utilizada para determinar la porción del metafile que contiene el rectángulo especificado por el parámetro *srcRect*. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) delegado que especifica el método al que se envían los registros del metafile. |
| callbackData | IntPtr | Puntero interno que es requerido, pero se ignora. Puede pasar Zero para este parámetro. |
| imageAttr | ImageAttributes | [`ImageAttributes`](../../../aspose.drawing.imaging/imageattributes/) que especifica la información de atributos de imagen para la imagen dibujada. |

### Ver también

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

Envía los registros en un rectángulo seleccionado de un [`Metafile`](../../../aspose.drawing.imaging/metafile/), uno a la vez, a un método de devolución de llamada para mostrarlos en un punto especificado.

```csharp
public void EnumerateMetafile(Metafile metafile, PointF destPoint, RectangleF srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback, IntPtr callbackData)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) para enumerar. |
| destPoint | PointF | [`PointF`](../../pointf/) estructura que especifica la ubicación de la esquina superior izquierda del metafile dibujado. |
| srcRect | RectangleF | [`RectangleF`](../../rectanglef/) estructura que especifica la porción del metafile, relativa a su esquina superior izquierda, para dibujar. |
| srcUnit | GraphicsUnit | Miembro de la enumeración [`GraphicsUnit`](../../graphicsunit/) que especifica la unidad de medida utilizada para determinar la porción del metafile que contiene el rectángulo especificado por el parámetro *srcRect*. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) delegado que especifica el método al que se envían los registros del metafile. |
| callbackData | IntPtr | Puntero interno que es requerido, pero se ignora. Puede pasar Zero para este parámetro. |

### Ver también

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

Envía los registros en un rectángulo seleccionado de un [`Metafile`](../../../aspose.drawing.imaging/metafile/), uno a la vez, a un método de devolución de llamada para mostrarlos en un punto especificado.

```csharp
public void EnumerateMetafile(Metafile metafile, PointF destPoint, RectangleF srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) para enumerar. |
| destPoint | PointF | [`PointF`](../../pointf/) estructura que especifica la ubicación de la esquina superior izquierda del metafile dibujado. |
| srcRect | RectangleF | Estructura System.Drawing.RectangleF que especifica la porción del metarchivo, relativa a su esquina superior izquierda, a dibujar. |
| srcUnit | GraphicsUnit | Miembro de la enumeración [`GraphicsUnit`](../../graphicsunit/) que especifica la unidad de medida utilizada para determinar la porción del metafile que contiene el rectángulo especificado por el parámetro *srcRect*. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) delegado que especifica el método al que se envían los registros del metafile. |

### Ver también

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

Envía los registros del [`Metafile`](../../../aspose.drawing.imaging/metafile/) especificado, uno a la vez, a un método de devolución de llamada para mostrarlos en un paralelogramo especificado usando los atributos de imagen especificados.

```csharp
public void EnumerateMetafile(Metafile metafile, Point[] destPoints, 
    EnumerateMetafileProc callback, IntPtr callbackData, ImageAttributes imageAttr)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) para enumerar. |
| destPoints | Point[] | Matriz de tres estructuras [`Point`](../../point/) que definen un paralelogramo que determina el tamaño y la ubicación del metafile dibujado. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) delegado que especifica el método al que se envían los registros del metafile. |
| callbackData | IntPtr | Puntero interno que es requerido, pero se ignora. Puede pasar Zero para este parámetro. |
| imageAttr | ImageAttributes | [`ImageAttributes`](../../../aspose.drawing.imaging/imageattributes/) que especifica la información de atributos de imagen para la imagen dibujada. |

### Ver también

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [Point](../../point/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [ImageAttributes](../../../aspose.drawing.imaging/imageattributes/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, RectangleF, RectangleF, GraphicsUnit, EnumerateMetafileProc, IntPtr) {#enumeratemetafile_31}

Envía los registros de un rectángulo seleccionado de un [`Metafile`](../../../aspose.drawing.imaging/metafile/), uno a la vez, a un método de devolución de llamada para mostrarlos en un rectángulo especificado.

```csharp
public void EnumerateMetafile(Metafile metafile, RectangleF destRect, RectangleF srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback, IntPtr callbackData)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) para enumerar. |
| destRect | RectangleF | [`RectangleF`](../../rectanglef/) estructura que especifica la ubicación y el tamaño del metafile dibujado. |
| srcRect | RectangleF | [`RectangleF`](../../rectanglef/) estructura que especifica la porción del metafile, relativa a su esquina superior izquierda, para dibujar. |
| srcUnit | GraphicsUnit | Miembro de la enumeración [`GraphicsUnit`](../../graphicsunit/) que especifica la unidad de medida utilizada para determinar la porción del metarchivo que contiene el rectángulo especificado por el parámetro *srcRect*. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) delegado que especifica el método al que se envían los registros del metafile. |
| callbackData | IntPtr | Puntero interno que es requerido, pero se ignora. Puede pasar Zero para este parámetro. |

### Ver también

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [RectangleF](../../rectanglef/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, Rectangle, EnumerateMetafileProc, IntPtr, ImageAttributes) {#enumeratemetafile_29}

Envía los registros del [`Metafile`](../../../aspose.drawing.imaging/metafile/) especificado, uno a la vez, a un método de devolución de llamada para mostrarlos en un rectángulo especificado usando los atributos de imagen especificados.

```csharp
public void EnumerateMetafile(Metafile metafile, Rectangle destRect, 
    EnumerateMetafileProc callback, IntPtr callbackData, ImageAttributes imageAttr)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) para enumerar. |
| destRect | Rectangle | [`Rectangle`](../../rectangle/) estructura que especifica la ubicación y el tamaño del metafile dibujado. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) delegado que especifica el método al que se envían los registros del metafile. |
| callbackData | IntPtr | Puntero interno que es requerido, pero se ignora. Puede pasar Zero para este parámetro. |
| imageAttr | ImageAttributes | [`ImageAttributes`](../../../aspose.drawing.imaging/imageattributes/) que especifica la información de atributos de imagen para la imagen dibujada. |

### Ver también

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [Rectangle](../../rectangle/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [ImageAttributes](../../../aspose.drawing.imaging/imageattributes/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)


