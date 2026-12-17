---
title: "Graphics.EnumerateMetafile"
second_title: "Aspose.Drawing für .NET API-Referenz"
description: "Graphics-Methode. Sendet die Datensätze der angegebenen Metafile einzeln an eine Callback‑Methode, um sie an einem angegebenen Punkt unter Verwendung der angegebenen Bildattribute darzustellen."
type: docs
weight: 460
url: /de/net/aspose.drawing/graphics/enumeratemetafile/
---
## EnumerateMetafile(Metafile, PointF, EnumerateMetafileProc, IntPtr, ImageAttributes) {#enumeratemetafile_11}

Sendet die Datensätze der angegebenen [`Metafile`](../../../aspose.drawing.imaging/metafile/), einzeln, an eine Callback‑Methode zur Anzeige an einem angegebenen Punkt unter Verwendung der angegebenen Bildattribute.

```csharp
public void EnumerateMetafile(Metafile metafile, PointF destPoint, EnumerateMetafileProc callback, 
    IntPtr callbackData, ImageAttributes imageAttr)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) zum Aufzählen. |
| destPoint | PointF | [`PointF`](../../pointf/) Struktur, die den Ort der oberen linken Ecke der gezeichneten Metafile angibt. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) Delegat, der die Methode angibt, an die die Metafile‑Datensätze gesendet werden. |
| callbackData | IntPtr | Interner Zeiger, der erforderlich, aber ignoriert wird. Sie können für diesen Parameter Null übergeben. |
| imageAttr | ImageAttributes | [`ImageAttributes`](../../../aspose.drawing.imaging/imageattributes/) gibt Bildattributinformationen für das gezeichnete Bild an. |

### Siehe auch

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [PointF](../../pointf/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [ImageAttributes](../../../aspose.drawing.imaging/imageattributes/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, PointF, EnumerateMetafileProc, IntPtr) {#enumeratemetafile_10}

Sendet die Datensätze der angegebenen [`Metafile`](../../../aspose.drawing.imaging/metafile/), einzeln, an eine Callback‑Methode zur Anzeige an einem angegebenen Punkt.

```csharp
public void EnumerateMetafile(Metafile metafile, PointF destPoint, EnumerateMetafileProc callback, 
    IntPtr callbackData)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) zum Aufzählen. |
| destPoint | PointF | [`PointF`](../../pointf/) Struktur, die den Ort der oberen linken Ecke der gezeichneten Metafile angibt. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) Delegat, der die Methode angibt, an die die Metafile‑Datensätze gesendet werden. |
| callbackData | IntPtr | Interner Zeiger, der erforderlich, aber ignoriert wird. Sie können für diesen Parameter Null übergeben. |

### Siehe auch

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [PointF](../../pointf/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, PointF[], EnumerateMetafileProc) {#enumeratemetafile_15}

Sendet die Datensätze der angegebenen [`Metafile`](../../../aspose.drawing.imaging/metafile/), einzeln, an eine Callback‑Methode zur Anzeige in einem angegebenen Parallelogramm.

```csharp
public void EnumerateMetafile(Metafile metafile, PointF[] destPoints, 
    EnumerateMetafileProc callback)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) zum Aufzählen. |
| destPoints | PointF[] | Array von drei [`PointF`](../../pointf/) Strukturen, die ein Parallelogramm definieren, das Größe und Position der gezeichneten Metafile bestimmt. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) Delegat, der die Methode angibt, an die die Metafile‑Datensätze gesendet werden. |

### Siehe auch

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [PointF](../../pointf/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, Point, EnumerateMetafileProc) {#enumeratemetafile_3}

Sendet die Datensätze der angegebenen [`Metafile`](../../../aspose.drawing.imaging/metafile/), einzeln, an eine Callback‑Methode zur Anzeige an einem angegebenen Punkt.

```csharp
public void EnumerateMetafile(Metafile metafile, Point destPoint, EnumerateMetafileProc callback)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) zum Aufzählen. |
| destPoint | Point | [`Point`](../../point/) Struktur, die den Ort der oberen linken Ecke der gezeichneten Metafile angibt. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) Delegat, der die Methode angibt, an die die Metafile‑Datensätze gesendet werden. |

### Siehe auch

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [Point](../../point/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, Point, EnumerateMetafileProc, IntPtr) {#enumeratemetafile_4}

Sendet die Datensätze der angegebenen [`Metafile`](../../../aspose.drawing.imaging/metafile/), einzeln, an eine Callback‑Methode zur Anzeige an einem angegebenen Punkt.

```csharp
public void EnumerateMetafile(Metafile metafile, Point destPoint, EnumerateMetafileProc callback, 
    IntPtr callbackData)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) zum Aufzählen. |
| destPoint | Point | [`Point`](../../point/) Struktur, die den Ort der oberen linken Ecke der gezeichneten Metafile angibt. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) Delegat, der die Methode angibt, an die die Metafile‑Datensätze gesendet werden. |
| callbackData | IntPtr | Interner Zeiger, der erforderlich, aber ignoriert wird. Sie können für diesen Parameter Null übergeben. |

### Siehe auch

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [Point](../../point/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, Point, EnumerateMetafileProc, IntPtr, ImageAttributes) {#enumeratemetafile_5}

Sendet die Datensätze der angegebenen [`Metafile`](../../../aspose.drawing.imaging/metafile/), einzeln, an eine Callback‑Methode zur Anzeige an einem angegebenen Punkt unter Verwendung der angegebenen Bildattribute.

```csharp
public void EnumerateMetafile(Metafile metafile, Point destPoint, EnumerateMetafileProc callback, 
    IntPtr callbackData, ImageAttributes imageAttr)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) zum Aufzählen. |
| destPoint | Point | [`Point`](../../point/) Struktur, die den Ort der oberen linken Ecke der gezeichneten Metafile angibt. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) Delegat, der die Methode angibt, an die die Metafile‑Datensätze gesendet werden. |
| callbackData | IntPtr | Interner Zeiger, der erforderlich, aber ignoriert wird. Sie können für diesen Parameter Null übergeben. |
| imageAttr | ImageAttributes | [`ImageAttributes`](../../../aspose.drawing.imaging/imageattributes/) gibt Bildattributinformationen für das gezeichnete Bild an. |

### Siehe auch

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [Point](../../point/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [ImageAttributes](../../../aspose.drawing.imaging/imageattributes/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, RectangleF, EnumerateMetafileProc) {#enumeratemetafile_33}

Sendet die Datensätze der angegebenen [`Metafile`](../../../aspose.drawing.imaging/metafile/), einzeln, an eine Callback-Methode zur Anzeige in einem angegebenen Rechteck.

```csharp
public void EnumerateMetafile(Metafile metafile, RectangleF destRect, 
    EnumerateMetafileProc callback)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) zum Aufzählen. |
| destRect | RectangleF | [`RectangleF`](../../rectanglef/) Struktur, die den Ort und die Größe des gezeichneten Metafiles angibt. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) Delegat, der die Methode angibt, an die die Metafile‑Datensätze gesendet werden. |

### Siehe auch

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [RectangleF](../../rectanglef/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, RectangleF, EnumerateMetafileProc, IntPtr) {#enumeratemetafile_34}

Sendet die Datensätze der angegebenen [`Metafile`](../../../aspose.drawing.imaging/metafile/), einzeln, an eine Callback-Methode zur Anzeige in einem angegebenen Rechteck.

```csharp
public void EnumerateMetafile(Metafile metafile, RectangleF destRect, 
    EnumerateMetafileProc callback, IntPtr callbackData)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) zum Aufzählen. |
| destRect | RectangleF | [`RectangleF`](../../rectanglef/) Struktur, die den Ort und die Größe des gezeichneten Metafiles angibt. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) Delegat, der die Methode angibt, an die die Metafile‑Datensätze gesendet werden. |
| callbackData | IntPtr | Interner Zeiger, der erforderlich, aber ignoriert wird. Sie können für diesen Parameter Null übergeben. |

### Siehe auch

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [RectangleF](../../rectanglef/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, RectangleF, EnumerateMetafileProc, IntPtr, ImageAttributes) {#enumeratemetafile_35}

Sendet die Datensätze des angegebenen [`Metafile`](../../../aspose.drawing.imaging/metafile/), einzeln, an eine Callback-Methode zur Anzeige in einem angegebenen Rechteck unter Verwendung der angegebenen Bildattribute.

```csharp
public void EnumerateMetafile(Metafile metafile, RectangleF destRect, 
    EnumerateMetafileProc callback, IntPtr callbackData, ImageAttributes imageAttr)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) zum Aufzählen. |
| destRect | RectangleF | [`RectangleF`](../../rectanglef/) Struktur, die den Ort und die Größe des gezeichneten Metafiles angibt. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) Delegat, der die Methode angibt, an die die Metafile‑Datensätze gesendet werden. |
| callbackData | IntPtr | Interner Zeiger, der erforderlich, aber ignoriert wird. Sie können für diesen Parameter Null übergeben. |
| imageAttr | ImageAttributes | [`ImageAttributes`](../../../aspose.drawing.imaging/imageattributes/) gibt Bildattributinformationen für das gezeichnete Bild an. |

### Siehe auch

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [RectangleF](../../rectanglef/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [ImageAttributes](../../../aspose.drawing.imaging/imageattributes/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, Rectangle, EnumerateMetafileProc) {#enumeratemetafile_27}

Sendet die Datensätze der angegebenen [`Metafile`](../../../aspose.drawing.imaging/metafile/), einzeln, an eine Callback-Methode zur Anzeige in einem angegebenen Rechteck.

```csharp
public void EnumerateMetafile(Metafile metafile, Rectangle destRect, EnumerateMetafileProc callback)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) zum Aufzählen. |
| destRect | Rectangle | [`Rectangle`](../../rectangle/) Struktur, die den Ort und die Größe des gezeichneten Metafiles angibt. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) Delegat, der die Methode angibt, an die die Metafile‑Datensätze gesendet werden. |

### Siehe auch

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [Rectangle](../../rectangle/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, PointF, EnumerateMetafileProc) {#enumeratemetafile_9}

Sendet die Datensätze der angegebenen [`Metafile`](../../../aspose.drawing.imaging/metafile/), einzeln, an eine Callback‑Methode zur Anzeige an einem angegebenen Punkt.

```csharp
public void EnumerateMetafile(Metafile metafile, PointF destPoint, EnumerateMetafileProc callback)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) zum Aufzählen. |
| destPoint | PointF | [`PointF`](../../pointf/) Struktur, die den Ort der oberen linken Ecke der gezeichneten Metafile angibt. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) Delegat, der die Methode angibt, an die die Metafile‑Datensätze gesendet werden. |

### Siehe auch

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [PointF](../../pointf/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, PointF[], EnumerateMetafileProc, IntPtr) {#enumeratemetafile_16}

Sendet die Datensätze der angegebenen [`Metafile`](../../../aspose.drawing.imaging/metafile/), einzeln, an eine Callback‑Methode zur Anzeige in einem angegebenen Parallelogramm.

```csharp
public void EnumerateMetafile(Metafile metafile, PointF[] destPoints, 
    EnumerateMetafileProc callback, IntPtr callbackData)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) zum Aufzählen. |
| destPoints | PointF[] | Array von drei [`PointF`](../../pointf/) Strukturen, die ein Parallelogramm definieren, das Größe und Position der gezeichneten Metafile bestimmt. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) Delegat, der die Methode angibt, an die die Metafile‑Datensätze gesendet werden. |
| callbackData | IntPtr | Interner Zeiger, der erforderlich, aber ignoriert wird. Sie können für diesen Parameter Null übergeben. |

### Siehe auch

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [PointF](../../pointf/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, Point[], EnumerateMetafileProc, IntPtr) {#enumeratemetafile_22}

Sendet die Datensätze der angegebenen [`Metafile`](../../../aspose.drawing.imaging/metafile/), einzeln, an eine Callback‑Methode zur Anzeige in einem angegebenen Parallelogramm.

```csharp
public void EnumerateMetafile(Metafile metafile, Point[] destPoints, 
    EnumerateMetafileProc callback, IntPtr callbackData)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) zum Aufzählen. |
| destPoints | Point[] | Array von drei [`Point`](../../point/) Strukturen, die ein Parallelogramm definieren, das die Größe und Position des gezeichneten Metafiles bestimmt. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) Delegat, der die Methode angibt, an die die Metafile‑Datensätze gesendet werden. |
| callbackData | IntPtr | Interner Zeiger, der erforderlich, aber ignoriert wird. Sie können für diesen Parameter Null übergeben. |

### Siehe auch

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [Point](../../point/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, Point[], EnumerateMetafileProc) {#enumeratemetafile_21}

Sendet die Datensätze der angegebenen [`Metafile`](../../../aspose.drawing.imaging/metafile/), einzeln, an eine Callback‑Methode zur Anzeige in einem angegebenen Parallelogramm.

```csharp
public void EnumerateMetafile(Metafile metafile, Point[] destPoints, EnumerateMetafileProc callback)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) zum Aufzählen. |
| destPoints | Point[] | Array von drei [`Point`](../../point/) Strukturen, die ein Parallelogramm definieren, das die Größe und Position des gezeichneten Metafiles bestimmt. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) Delegat, der die Methode angibt, an die die Metafile‑Datensätze gesendet werden. |

### Siehe auch

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [Point](../../point/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, Point[], Rectangle, GraphicsUnit, EnumerateMetafileProc, IntPtr, ImageAttributes) {#enumeratemetafile_20}

Sendet die Datensätze in einem ausgewählten Rechteck aus einem [`Metafile`](../../../aspose.drawing.imaging/metafile/), einzeln, an eine Callback-Methode zur Anzeige in einem angegebenen Parallelogramm unter Verwendung der angegebenen Bildattribute.

```csharp
public void EnumerateMetafile(Metafile metafile, Point[] destPoints, Rectangle srcRect, 
    GraphicsUnit unit, EnumerateMetafileProc callback, IntPtr callbackData, 
    ImageAttributes imageAttr)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) zum Aufzählen. |
| destPoints | Point[] | Array von drei [`Point`](../../point/) Strukturen, die ein Parallelogramm definieren, das die Größe und Position des gezeichneten Metafiles bestimmt. |
| srcRect | Rectangle | [`Rectangle`](../../rectangle/) Struktur, die den Teil des Metafiles angibt, relativ zu seiner oberen linken Ecke, der gezeichnet werden soll. |
| unit | GraphicsUnit | Mitglied der[`GraphicsUnit`](../../graphicsunit/) Aufzählung, das die Maßeinheit angibt, die zur Bestimmung des Teils des Metafiles verwendet wird, den das durch den Parameter *srcRect* angegebene Rechteck enthält. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) Delegat, der die Methode angibt, an die die Metafile‑Datensätze gesendet werden. |
| callbackData | IntPtr | Interner Zeiger, der erforderlich, aber ignoriert wird. Sie können für diesen Parameter Null übergeben. |
| imageAttr | ImageAttributes | [`ImageAttributes`](../../../aspose.drawing.imaging/imageattributes/) gibt Bildattributinformationen für das gezeichnete Bild an. |

### Siehe auch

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

Sendet die Datensätze in einem ausgewählten Rechteck aus einem [`Metafile`](../../../aspose.drawing.imaging/metafile/), einzeln, an eine Callback-Methode zur Anzeige in einem angegebenen Parallelogramm.

```csharp
public void EnumerateMetafile(Metafile metafile, Point[] destPoints, Rectangle srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback, IntPtr callbackData)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) zum Aufzählen. |
| destPoints | Point[] | Array von drei [`Point`](../../point/) Strukturen, die ein Parallelogramm definieren, das die Größe und Position des gezeichneten Metafiles bestimmt. |
| srcRect | Rectangle | [`Rectangle`](../../rectangle/) Struktur, die den Teil des Metafiles angibt, relativ zu seiner oberen linken Ecke, der gezeichnet werden soll. |
| srcUnit | GraphicsUnit | Mitglied der[`GraphicsUnit`](../../graphicsunit/) Aufzählung, das die Maßeinheit angibt, die zur Bestimmung des Teils des Metafiles verwendet wird, den das durch den Parameter *srcRect* angegebene Rechteck enthält. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) Delegat, der die Methode angibt, an die die Metafile‑Datensätze gesendet werden. |
| callbackData | IntPtr | Interner Zeiger, der erforderlich, aber ignoriert wird. Sie können für diesen Parameter Null übergeben. |

### Siehe auch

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

Sendet die Datensätze in einem ausgewählten Rechteck aus einem [`Metafile`](../../../aspose.drawing.imaging/metafile/), einzeln, an eine Callback-Methode zur Anzeige in einem angegebenen Parallelogramm.

```csharp
public void EnumerateMetafile(Metafile metafile, Point[] destPoints, Rectangle srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) zum Aufzählen. |
| destPoints | Point[] | Array von drei [`Point`](../../point/) Strukturen, die ein Parallelogramm definieren, das die Größe und Position des gezeichneten Metafiles bestimmt. |
| srcRect | Rectangle | [`Rectangle`](../../rectangle/) Struktur, die den Teil des Metafiles angibt, relativ zu seiner oberen linken Ecke, der gezeichnet werden soll. |
| srcUnit | GraphicsUnit | Mitglied der[`GraphicsUnit`](../../graphicsunit/) Aufzählung, das die Maßeinheit angibt, die zur Bestimmung des Teils des Metafiles verwendet wird, den das durch den Parameter *srcRect* angegebene Rechteck enthält. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) Delegat, der die Methode angibt, an die die Metafile‑Datensätze gesendet werden. |

### Siehe auch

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

Sendet die Datensätze in einem ausgewählten Rechteck aus einem [`Metafile`](../../../aspose.drawing.imaging/metafile/), einzeln, an eine Callback-Methode zur Anzeige in einem angegebenen Parallelogramm unter Verwendung der angegebenen Bildattribute.

```csharp
public void EnumerateMetafile(Metafile metafile, PointF[] destPoints, RectangleF srcRect, 
    GraphicsUnit unit, EnumerateMetafileProc callback, IntPtr callbackData, 
    ImageAttributes imageAttr)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) zum Aufzählen. |
| destPoints | PointF[] | Array von drei [`PointF`](../../pointf/) Strukturen, die ein Parallelogramm definieren, das Größe und Position der gezeichneten Metafile bestimmt. |
| srcRect | RectangleF | [`RectangleF`](../../rectanglef/) Struktur, die den Teil des Metafiles angibt, relativ zu seiner oberen linken Ecke, der gezeichnet werden soll. |
| unit | GraphicsUnit | Mitglied der[`GraphicsUnit`](../../graphicsunit/) Aufzählung, das die Maßeinheit angibt, die zur Bestimmung des Teils des Metafiles verwendet wird, den das durch den Parameter *srcRect* angegebene Rechteck enthält. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) Delegat, der die Methode angibt, an die die Metafile‑Datensätze gesendet werden. |
| callbackData | IntPtr | Interner Zeiger, der erforderlich, aber ignoriert wird. Sie können für diesen Parameter Null übergeben. |
| imageAttr | ImageAttributes | [`ImageAttributes`](../../../aspose.drawing.imaging/imageattributes/) gibt Bildattributinformationen für das gezeichnete Bild an. |

### Siehe auch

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

Sendet die Datensätze in einem ausgewählten Rechteck aus einem [`Metafile`](../../../aspose.drawing.imaging/metafile/), einzeln, an eine Callback-Methode zur Anzeige in einem angegebenen Parallelogramm.

```csharp
public void EnumerateMetafile(Metafile metafile, PointF[] destPoints, RectangleF srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback, IntPtr callbackData)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) zum Aufzählen. |
| destPoints | PointF[] | Array von drei [`PointF`](../../pointf/) Strukturen, die ein Parallelogramm definieren, das Größe und Position der gezeichneten Metafile bestimmt. |
| srcRect | RectangleF | [`RectangleF`](../../rectanglef/) Struktur, die den Teil des Metafiles angibt, relativ zu seiner oberen linken Ecke, der gezeichnet werden soll. |
| srcUnit | GraphicsUnit | Mitglied der[`GraphicsUnit`](../../graphicsunit/) Aufzählung, das die Maßeinheit angibt, die zur Bestimmung des Teils des Metafiles verwendet wird, den das durch den Parameter *srcRect* angegebene Rechteck enthält. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) Delegat, der die Methode angibt, an die die Metafile‑Datensätze gesendet werden. |
| callbackData | IntPtr | Interner Zeiger, der erforderlich, aber ignoriert wird. Sie können für diesen Parameter Null übergeben. |

### Siehe auch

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

Sendet die Datensätze in einem ausgewählten Rechteck aus einem S[`Metafile`](../../../aspose.drawing.imaging/metafile/), einzeln, an eine Callback-Methode zur Anzeige in einem angegebenen Parallelogramm.

```csharp
public void EnumerateMetafile(Metafile metafile, PointF[] destPoints, RectangleF srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) zum Aufzählen. |
| destPoints | PointF[] | Array von drei [`PointF`](../../pointf/) Strukturen, die ein Parallelogramm definieren, das Größe und Position der gezeichneten Metafile bestimmt. |
| srcRect | RectangleF | [`RectangleF`](../../rectanglef/) Struktur, die den Teil des Metafiles angibt, relativ zu seiner oberen linken Ecke, der gezeichnet werden soll. |
| srcUnit | GraphicsUnit | Mitglied der[`GraphicsUnit`](../../graphicsunit/) Aufzählung, das die Maßeinheit angibt, die zur Bestimmung des Teils des Metafiles verwendet wird, den das durch den Parameter *srcRect* angegebene Rechteck enthält. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) Delegat, der die Methode angibt, an die die Metafile‑Datensätze gesendet werden. |

### Siehe auch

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

Sendet die Datensätze eines ausgewählten Rechtecks aus einem [`Metafile`](../../../aspose.drawing.imaging/metafile/), einzeln, an eine Callback-Methode zur Anzeige in einem angegebenen Rechteck unter Verwendung der angegebenen Bildattribute.

```csharp
public void EnumerateMetafile(Metafile metafile, Rectangle destRect, Rectangle srcRect, 
    GraphicsUnit unit, EnumerateMetafileProc callback, IntPtr callbackData, 
    ImageAttributes imageAttr)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) zum Aufzählen. |
| destRect | Rectangle | [`Rectangle`](../../rectangle/) Struktur, die den Ort und die Größe des gezeichneten Metafiles angibt. |
| srcRect | Rectangle | [`Rectangle`](../../rectangle/) Struktur, die den Teil des Metafiles angibt, relativ zu seiner oberen linken Ecke, der gezeichnet werden soll. |
| unit | GraphicsUnit | Mitglied der[`GraphicsUnit`](../../graphicsunit/) Aufzählung, das die Maßeinheit angibt, die zur Bestimmung des Teils des Metafiles verwendet wird, den das durch den Parameter *srcRect* angegebene Rechteck enthält. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) Delegat, der die Methode angibt, an die die Metafile‑Datensätze gesendet werden. |
| callbackData | IntPtr | Interner Zeiger, der erforderlich, aber ignoriert wird. Sie können für diesen Parameter Null übergeben. |
| imageAttr | ImageAttributes | [`ImageAttributes`](../../../aspose.drawing.imaging/imageattributes/) gibt Bildattributinformationen für das gezeichnete Bild an. |

### Siehe auch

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

Sendet die Datensätze eines ausgewählten Rechtecks aus einem [`Metafile`](../../../aspose.drawing.imaging/metafile/), einzeln, an eine Callback-Methode zur Anzeige in einem angegebenen Rechteck.

```csharp
public void EnumerateMetafile(Metafile metafile, Rectangle destRect, Rectangle srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback, IntPtr callbackData)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) zum Aufzählen. |
| destRect | Rectangle | [`Rectangle`](../../rectangle/) Struktur, die den Ort und die Größe des gezeichneten Metafiles angibt. |
| srcRect | Rectangle | [`Rectangle`](../../rectangle/) Struktur, die den Teil des Metafiles angibt, relativ zu seiner oberen linken Ecke, der gezeichnet werden soll. |
| srcUnit | GraphicsUnit | Mitglied der[`GraphicsUnit`](../../graphicsunit/) Aufzählung, das die Maßeinheit angibt, die zur Bestimmung des Teils des Metafiles verwendet wird, den das durch den Parameter *srcRect* angegebene Rechteck enthält. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) Delegat, der die Methode angibt, an die die Metafile‑Datensätze gesendet werden. |
| callbackData | IntPtr | Interner Zeiger, der erforderlich, aber ignoriert wird. Sie können für diesen Parameter Null übergeben. |

### Siehe auch

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [Rectangle](../../rectangle/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, Rectangle, Rectangle, GraphicsUnit, EnumerateMetafileProc) {#enumeratemetafile_24}

Sendet die Datensätze eines ausgewählten Rechtecks aus einem [`Metafile`](../../../aspose.drawing.imaging/metafile/), einzeln, an eine Callback-Methode zur Anzeige in einem angegebenen Rechteck.

```csharp
public void EnumerateMetafile(Metafile metafile, Rectangle destRect, Rectangle srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) zum Aufzählen. |
| destRect | Rectangle | [`Rectangle`](../../rectangle/) Struktur, die den Ort und die Größe des gezeichneten Metafiles angibt. |
| srcRect | Rectangle | [`Rectangle`](../../rectangle/) Struktur, die den Teil des Metafiles angibt, relativ zu seiner oberen linken Ecke, der gezeichnet werden soll. |
| srcUnit | GraphicsUnit | Mitglied der[`GraphicsUnit`](../../graphicsunit/) Aufzählung, das die Maßeinheit angibt, die zur Bestimmung des Teils des Metafiles verwendet wird, den das durch den Parameter *srcRect* angegebene Rechteck enthält. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) Delegat, der die Methode angibt, an die die Metafile‑Datensätze gesendet werden. |

### Siehe auch

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [Rectangle](../../rectangle/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, PointF[], EnumerateMetafileProc, IntPtr, ImageAttributes) {#enumeratemetafile_17}

Sendet die Datensätze im angegebenen [`Metafile`](../../../aspose.drawing.imaging/metafile/), einzeln, an eine Callback-Methode zur Anzeige in einem angegebenen Parallelogramm unter Verwendung der angegebenen Bildattribute.

```csharp
public void EnumerateMetafile(Metafile metafile, PointF[] destPoints, 
    EnumerateMetafileProc callback, IntPtr callbackData, ImageAttributes imageAttr)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) zum Aufzählen. |
| destPoints | PointF[] | Array von drei [`PointF`](../../pointf/) Strukturen, die ein Parallelogramm definieren, das Größe und Position der gezeichneten Metafile bestimmt. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) Delegat, der die Methode angibt, an die die Metafile‑Datensätze gesendet werden. |
| callbackData | IntPtr | Interner Zeiger, der erforderlich, aber ignoriert wird. Sie können für diesen Parameter Null übergeben. |
| imageAttr | ImageAttributes | [`ImageAttributes`](../../../aspose.drawing.imaging/imageattributes/) gibt Bildattributinformationen für das gezeichnete Bild an. |

### Siehe auch

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [PointF](../../pointf/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [ImageAttributes](../../../aspose.drawing.imaging/imageattributes/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, RectangleF, RectangleF, GraphicsUnit, EnumerateMetafileProc, IntPtr, ImageAttributes) {#enumeratemetafile_32}

Sendet die Datensätze eines ausgewählten Rechtecks aus einem [`Metafile`](../../../aspose.drawing.imaging/metafile/), einzeln, an eine Callback-Methode zur Anzeige in einem angegebenen Rechteck unter Verwendung der angegebenen Bildattribute.

```csharp
public void EnumerateMetafile(Metafile metafile, RectangleF destRect, RectangleF srcRect, 
    GraphicsUnit unit, EnumerateMetafileProc callback, IntPtr callbackData, 
    ImageAttributes imageAttr)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) zum Aufzählen. |
| destRect | RectangleF | [`RectangleF`](../../rectanglef/) Struktur, die den Ort und die Größe des gezeichneten Metafiles angibt. |
| srcRect | RectangleF | [`RectangleF`](../../rectanglef/) Struktur, die den Teil des Metafiles angibt, relativ zu seiner oberen linken Ecke, der gezeichnet werden soll. |
| unit | GraphicsUnit | Mitglied der[`GraphicsUnit`](../../graphicsunit/) Aufzählung, das die Maßeinheit angibt, die zur Bestimmung des Teils des Metafiles verwendet wird, den das durch den Parameter *srcRect* angegebene Rechteck enthält. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) Delegat, der die Methode angibt, an die die Metafile‑Datensätze gesendet werden. |
| callbackData | IntPtr | Interner Zeiger, der erforderlich, aber ignoriert wird. Sie können für diesen Parameter Null übergeben. |
| imageAttr | ImageAttributes | [`ImageAttributes`](../../../aspose.drawing.imaging/imageattributes/) gibt Bildattributinformationen für das gezeichnete Bild an. |

### Siehe auch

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

Sendet die Datensätze eines ausgewählten Rechtecks aus einem [`Metafile`](../../../aspose.drawing.imaging/metafile/), einzeln, an eine Callback-Methode zur Anzeige in einem angegebenen Rechteck.

```csharp
public void EnumerateMetafile(Metafile metafile, RectangleF destRect, RectangleF srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) zum Aufzählen. |
| destRect | RectangleF | [`RectangleF`](../../rectanglef/) Struktur, die den Ort und die Größe des gezeichneten Metafiles angibt. |
| srcRect | RectangleF | [`RectangleF`](../../rectanglef/) Struktur, die den Teil des Metafiles angibt, relativ zu seiner oberen linken Ecke, der gezeichnet werden soll. |
| srcUnit | GraphicsUnit | Mitglied der[`GraphicsUnit`](../../graphicsunit/) Aufzählung, das die Maßeinheit angibt, die zur Bestimmung des Teils des Metafiles verwendet wird, den das durch den Parameter *srcRect* angegebene Rechteck enthält. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) Delegat, der die Methode angibt, an die die Metafile‑Datensätze gesendet werden. |

### Siehe auch

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [RectangleF](../../rectanglef/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, Point, Rectangle, GraphicsUnit, EnumerateMetafileProc, IntPtr, ImageAttributes) {#enumeratemetafile_2}

Sendet die Datensätze in einem ausgewählten Rechteck aus einem [`Metafile`](../../../aspose.drawing.imaging/metafile/), einzeln, an eine Callback-Methode zur Anzeige an einem angegebenen Punkt unter Verwendung der angegebenen Bildattribute.

```csharp
public void EnumerateMetafile(Metafile metafile, Point destPoint, Rectangle srcRect, 
    GraphicsUnit unit, EnumerateMetafileProc callback, IntPtr callbackData, 
    ImageAttributes imageAttr)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) zum Aufzählen. |
| destPoint | Point | [`Point`](../../point/) Struktur, die den Ort der oberen linken Ecke der gezeichneten Metafile angibt. |
| srcRect | Rectangle | [`Rectangle`](../../rectangle/) Struktur, die den Teil des Metafiles angibt, relativ zu seiner oberen linken Ecke, der gezeichnet werden soll. |
| unit | GraphicsUnit | Mitglied der[`GraphicsUnit`](../../graphicsunit/) Aufzählung, das die Maßeinheit angibt, die zur Bestimmung des Teils des Metafiles verwendet wird, den das durch den Parameter *srcRect* angegebene Rechteck enthält. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) Delegat, der die Methode angibt, an die die Metafile‑Datensätze gesendet werden. |
| callbackData | IntPtr | Interner Zeiger, der erforderlich, aber ignoriert wird. Sie können für diesen Parameter Null übergeben. |
| imageAttr | ImageAttributes | [`ImageAttributes`](../../../aspose.drawing.imaging/imageattributes/) gibt Bildattributinformationen für das gezeichnete Bild an. |

### Siehe auch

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

Sendet die Datensätze in einem ausgewählten Rechteck aus einem [`Metafile`](../../../aspose.drawing.imaging/metafile/), einzeln, an eine Callback-Methode zur Anzeige an einem angegebenen Punkt.

```csharp
public void EnumerateMetafile(Metafile metafile, Point destPoint, Rectangle srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback, IntPtr callbackData)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) zum Aufzählen. |
| destPoint | Point | [`Point`](../../point/) Struktur, die den Ort der oberen linken Ecke der gezeichneten Metafile angibt. |
| srcRect | Rectangle | [`Rectangle`](../../rectangle/) Struktur, die den Teil des Metafiles angibt, relativ zu seiner oberen linken Ecke, der gezeichnet werden soll. |
| srcUnit | GraphicsUnit | Mitglied der[`GraphicsUnit`](../../graphicsunit/) Aufzählung, das die Maßeinheit angibt, die zur Bestimmung des Teils des Metafiles verwendet wird, den das durch den Parameter *srcRect* angegebene Rechteck enthält. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) Delegat, der die Methode angibt, an die die Metafile‑Datensätze gesendet werden. |
| callbackData | IntPtr | Interner Zeiger, der erforderlich, aber ignoriert wird. Sie können für diesen Parameter Null übergeben. |

### Siehe auch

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

Sendet die Datensätze in einem ausgewählten Rechteck aus einem [`Metafile`](../../../aspose.drawing.imaging/metafile/), einzeln, an eine Callback-Methode zur Anzeige an einem angegebenen Punkt.

```csharp
public void EnumerateMetafile(Metafile metafile, Point destPoint, Rectangle srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) zum Aufzählen. |
| destPoint | Point | [`Point`](../../point/) Struktur, die den Ort der oberen linken Ecke der gezeichneten Metafile angibt. |
| srcRect | Rectangle | [`Rectangle`](../../rectangle/) Struktur, die den Teil des Metafiles angibt, relativ zu seiner oberen linken Ecke, der gezeichnet werden soll. |
| srcUnit | GraphicsUnit | Mitglied der[`GraphicsUnit`](../../graphicsunit/) Aufzählung, das die Maßeinheit angibt, die zur Bestimmung des Teils des Metafiles verwendet wird, den das durch den Parameter *srcRect* angegebene Rechteck enthält. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) Delegat, der die Methode angibt, an die die Metafile‑Datensätze gesendet werden. |

### Siehe auch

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

Sendet die Datensätze der angegebenen [`Metafile`](../../../aspose.drawing.imaging/metafile/), einzeln, an eine Callback-Methode zur Anzeige in einem angegebenen Rechteck.

```csharp
public void EnumerateMetafile(Metafile metafile, Rectangle destRect, 
    EnumerateMetafileProc callback, IntPtr callbackData)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) zum Aufzählen. |
| destRect | Rectangle | [`RectangleF`](../../rectanglef/) Struktur, die den Ort und die Größe des gezeichneten Metafiles angibt. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) Delegat, der die Methode angibt, an die die Metafile‑Datensätze gesendet werden. |
| callbackData | IntPtr | Interner Zeiger, der erforderlich, aber ignoriert wird. Sie können für diesen Parameter Null übergeben. |

### Siehe auch

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [Rectangle](../../rectangle/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, PointF, RectangleF, GraphicsUnit, EnumerateMetafileProc, IntPtr, ImageAttributes) {#enumeratemetafile_8}

Sendet die Datensätze in einem ausgewählten Rechteck aus einem [`Metafile`](../../../aspose.drawing.imaging/metafile/), einzeln, an eine Callback-Methode zur Anzeige an einem angegebenen Punkt unter Verwendung der angegebenen Bildattribute.

```csharp
public void EnumerateMetafile(Metafile metafile, PointF destPoint, RectangleF srcRect, 
    GraphicsUnit unit, EnumerateMetafileProc callback, IntPtr callbackData, 
    ImageAttributes imageAttr)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) zum Aufzählen. |
| destPoint | PointF | [`PointF`](../../pointf/) Struktur, die den Ort der oberen linken Ecke der gezeichneten Metafile angibt. |
| srcRect | RectangleF | [`RectangleF`](../../rectanglef/) Struktur, die den Teil des Metafiles angibt, relativ zu seiner oberen linken Ecke, der gezeichnet werden soll. |
| unit | GraphicsUnit | Mitglied der[`GraphicsUnit`](../../graphicsunit/) Aufzählung, das die Maßeinheit angibt, die zur Bestimmung des Teils des Metafiles verwendet wird, den das durch den Parameter *srcRect* angegebene Rechteck enthält. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) Delegat, der die Methode angibt, an die die Metafile‑Datensätze gesendet werden. |
| callbackData | IntPtr | Interner Zeiger, der erforderlich, aber ignoriert wird. Sie können für diesen Parameter Null übergeben. |
| imageAttr | ImageAttributes | [`ImageAttributes`](../../../aspose.drawing.imaging/imageattributes/) gibt Bildattributinformationen für das gezeichnete Bild an. |

### Siehe auch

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

Sendet die Datensätze in einem ausgewählten Rechteck aus einem [`Metafile`](../../../aspose.drawing.imaging/metafile/), einzeln, an eine Callback-Methode zur Anzeige an einem angegebenen Punkt.

```csharp
public void EnumerateMetafile(Metafile metafile, PointF destPoint, RectangleF srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback, IntPtr callbackData)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) zum Aufzählen. |
| destPoint | PointF | [`PointF`](../../pointf/) Struktur, die den Ort der oberen linken Ecke der gezeichneten Metafile angibt. |
| srcRect | RectangleF | [`RectangleF`](../../rectanglef/) Struktur, die den Teil des Metafiles angibt, relativ zu seiner oberen linken Ecke, der gezeichnet werden soll. |
| srcUnit | GraphicsUnit | Mitglied der[`GraphicsUnit`](../../graphicsunit/) Aufzählung, das die Maßeinheit angibt, die zur Bestimmung des Teils des Metafiles verwendet wird, den das durch den Parameter *srcRect* angegebene Rechteck enthält. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) Delegat, der die Methode angibt, an die die Metafile‑Datensätze gesendet werden. |
| callbackData | IntPtr | Interner Zeiger, der erforderlich, aber ignoriert wird. Sie können für diesen Parameter Null übergeben. |

### Siehe auch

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

Sendet die Datensätze in einem ausgewählten Rechteck aus einem [`Metafile`](../../../aspose.drawing.imaging/metafile/), einzeln, an eine Callback-Methode zur Anzeige an einem angegebenen Punkt.

```csharp
public void EnumerateMetafile(Metafile metafile, PointF destPoint, RectangleF srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) zum Aufzählen. |
| destPoint | PointF | [`PointF`](../../pointf/) Struktur, die den Ort der oberen linken Ecke der gezeichneten Metafile angibt. |
| srcRect | RectangleF | System.Drawing.RectangleF Struktur, die den Teil des Metafiles angibt, relativ zu seiner oberen linken Ecke, der gezeichnet werden soll. |
| srcUnit | GraphicsUnit | Mitglied der[`GraphicsUnit`](../../graphicsunit/) Aufzählung, das die Maßeinheit angibt, die zur Bestimmung des Teils des Metafiles verwendet wird, den das durch den Parameter *srcRect* angegebene Rechteck enthält. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) Delegat, der die Methode angibt, an die die Metafile‑Datensätze gesendet werden. |

### Siehe auch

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

Sendet die Datensätze im angegebenen [`Metafile`](../../../aspose.drawing.imaging/metafile/), einzeln, an eine Callback-Methode zur Anzeige in einem angegebenen Parallelogramm unter Verwendung der angegebenen Bildattribute.

```csharp
public void EnumerateMetafile(Metafile metafile, Point[] destPoints, 
    EnumerateMetafileProc callback, IntPtr callbackData, ImageAttributes imageAttr)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) zum Aufzählen. |
| destPoints | Point[] | Array von drei [`Point`](../../point/) Strukturen, die ein Parallelogramm definieren, das die Größe und Position des gezeichneten Metafiles bestimmt. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) Delegat, der die Methode angibt, an die die Metafile‑Datensätze gesendet werden. |
| callbackData | IntPtr | Interner Zeiger, der erforderlich, aber ignoriert wird. Sie können für diesen Parameter Null übergeben. |
| imageAttr | ImageAttributes | [`ImageAttributes`](../../../aspose.drawing.imaging/imageattributes/) gibt Bildattributinformationen für das gezeichnete Bild an. |

### Siehe auch

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [Point](../../point/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [ImageAttributes](../../../aspose.drawing.imaging/imageattributes/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, RectangleF, RectangleF, GraphicsUnit, EnumerateMetafileProc, IntPtr) {#enumeratemetafile_31}

Sendet die Datensätze eines ausgewählten Rechtecks aus einem [`Metafile`](../../../aspose.drawing.imaging/metafile/), einzeln, an eine Callback-Methode zur Anzeige in einem angegebenen Rechteck.

```csharp
public void EnumerateMetafile(Metafile metafile, RectangleF destRect, RectangleF srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback, IntPtr callbackData)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) zum Aufzählen. |
| destRect | RectangleF | [`RectangleF`](../../rectanglef/) Struktur, die den Ort und die Größe des gezeichneten Metafiles angibt. |
| srcRect | RectangleF | [`RectangleF`](../../rectanglef/) Struktur, die den Teil des Metafiles angibt, relativ zu seiner oberen linken Ecke, der gezeichnet werden soll. |
| srcUnit | GraphicsUnit | Mitglied der [`GraphicsUnit`](../../graphicsunit/) Aufzählung, die die Maßeinheit angibt, die zur Bestimmung des Teils der Metadatei verwendet wird, den das durch den Parameter *srcRect* angegebene Rechteck enthält. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) Delegat, der die Methode angibt, an die die Metafile‑Datensätze gesendet werden. |
| callbackData | IntPtr | Interner Zeiger, der erforderlich, aber ignoriert wird. Sie können für diesen Parameter Null übergeben. |

### Siehe auch

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [RectangleF](../../rectanglef/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, Rectangle, EnumerateMetafileProc, IntPtr, ImageAttributes) {#enumeratemetafile_29}

Sendet die Datensätze des angegebenen [`Metafile`](../../../aspose.drawing.imaging/metafile/), einzeln, an eine Callback-Methode zur Anzeige in einem angegebenen Rechteck unter Verwendung der angegebenen Bildattribute.

```csharp
public void EnumerateMetafile(Metafile metafile, Rectangle destRect, 
    EnumerateMetafileProc callback, IntPtr callbackData, ImageAttributes imageAttr)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) zum Aufzählen. |
| destRect | Rectangle | [`Rectangle`](../../rectangle/) Struktur, die den Ort und die Größe des gezeichneten Metafiles angibt. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) Delegat, der die Methode angibt, an die die Metafile‑Datensätze gesendet werden. |
| callbackData | IntPtr | Interner Zeiger, der erforderlich, aber ignoriert wird. Sie können für diesen Parameter Null übergeben. |
| imageAttr | ImageAttributes | [`ImageAttributes`](../../../aspose.drawing.imaging/imageattributes/) gibt Bildattributinformationen für das gezeichnete Bild an. |

### Siehe auch

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [Rectangle](../../rectangle/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [ImageAttributes](../../../aspose.drawing.imaging/imageattributes/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)


