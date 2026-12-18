---
title: "Graphics.EnumerateMetafile"
second_title: "Aspose.Drawing .NET API Referansı"
description: "Graphics yöntemi. Belirtilen Metafile içindeki kayıtları, belirtilen görüntü öznitelikleri kullanılarak, bir seferde bir kayıt olacak şekilde, belirtilen bir noktada görüntülemek için bir geri arama yöntemine gönderir"
type: docs
weight: 460
url: /tr/net/system.drawing/graphics/enumeratemetafile/
---
## EnumerateMetafile(Metafile, PointF, EnumerateMetafileProc, IntPtr, ImageAttributes) {#enumeratemetafile_8}

Belirtilen [`Metafile`](../../../system.drawing.imaging/metafile/), içindeki kayıtları, bir seferde bir kayıt olacak şekilde, belirtilen bir noktada görüntülemek için belirtilen görüntü özniteliklerini kullanarak bir geri arama yöntemine gönderir.

```csharp
public void EnumerateMetafile(Metafile metafile, PointF destPoint, EnumerateMetafileProc callback, 
    IntPtr callbackData, ImageAttributes imageAttr)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../system.drawing.imaging/metafile/) numaralandırmak için. |
| destPoint | PointF | [`PointF`](../../pointf/) yapısı, çizilen metafilenin sol üst köşesinin konumunu belirtir. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) temsilcisi, metafile kayıtlarının gönderildiği yöntemi belirtir. |
| callbackData | IntPtr | Gerekli ancak göz ardı edilen dahili işaretçi. Bu parametre için Sıfır geçebilirsiniz. |
| imageAttr | ImageAttributes | [`ImageAttributes`](../../../system.drawing.imaging/imageattributes/) çizilen görüntü için görüntü öznitelik bilgilerini belirtir. |

### Ayrıca Bakınız

* class [Metafile](../../../system.drawing.imaging/metafile/)
* struct [PointF](../../pointf/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [ImageAttributes](../../../system.drawing.imaging/imageattributes/)
* class [Graphics](../)
* namespace [System.Drawing](../../graphics/)
* assembly [Aspose.Drawing](../../../)

---

## EnumerateMetafile(Metafile, PointF, EnumerateMetafileProc, IntPtr) {#enumeratemetafile_7}

Belirtilen [`Metafile`](../../../system.drawing.imaging/metafile/), içindeki kayıtları, bir seferde bir kayıt olacak şekilde, belirtilen bir noktada görüntülemek için bir geri arama yöntemine gönderir.

```csharp
public void EnumerateMetafile(Metafile metafile, PointF destPoint, EnumerateMetafileProc callback, 
    IntPtr callbackData)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../system.drawing.imaging/metafile/) numaralandırmak için. |
| destPoint | PointF | [`PointF`](../../pointf/) yapısı, çizilen metafilenin sol üst köşesinin konumunu belirtir. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) temsilcisi, metafile kayıtlarının gönderildiği yöntemi belirtir. |
| callbackData | IntPtr | Gerekli ancak göz ardı edilen dahili işaretçi. Bu parametre için Sıfır geçebilirsiniz. |

### Ayrıca Bakınız

* class [Metafile](../../../system.drawing.imaging/metafile/)
* struct [PointF](../../pointf/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [System.Drawing](../../graphics/)
* assembly [Aspose.Drawing](../../../)

---

## EnumerateMetafile(Metafile, PointF[], EnumerateMetafileProc) {#enumeratemetafile_12}

Belirtilen [`Metafile`](../../../system.drawing.imaging/metafile/), içindeki kayıtları, bir seferde bir kayıt olacak şekilde, belirtilen bir paralelkenarda görüntülemek için bir geri arama yöntemine gönderir.

```csharp
public void EnumerateMetafile(Metafile metafile, PointF[] destPoints, 
    EnumerateMetafileProc callback)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../system.drawing.imaging/metafile/) numaralandırmak için. |
| destPoints | PointF[] | Çizilen metafilenin boyut ve konumunu belirleyen bir paralelkenar tanımlayan üç [`PointF`](../../pointf/) yapısından oluşan dizi. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) temsilcisi, metafile kayıtlarının gönderildiği yöntemi belirtir. |

### Ayrıca Bakınız

* class [Metafile](../../../system.drawing.imaging/metafile/)
* struct [PointF](../../pointf/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [System.Drawing](../../graphics/)
* assembly [Aspose.Drawing](../../../)

---

## EnumerateMetafile(Metafile, Point, EnumerateMetafileProc) {#enumeratemetafile}

Belirtilen [`Metafile`](../../../system.drawing.imaging/metafile/), içindeki kayıtları, bir seferde bir kayıt olacak şekilde, belirtilen bir noktada görüntülemek için bir geri arama yöntemine gönderir.

```csharp
public void EnumerateMetafile(Metafile metafile, Point destPoint, EnumerateMetafileProc callback)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../system.drawing.imaging/metafile/) numaralandırmak için. |
| destPoint | Point | [`Point`](../../point/) yapısı, çizilen metafilenin sol üst köşesinin konumunu belirtir. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) temsilcisi, metafile kayıtlarının gönderildiği yöntemi belirtir. |

### Ayrıca Bakınız

* class [Metafile](../../../system.drawing.imaging/metafile/)
* struct [Point](../../point/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [System.Drawing](../../graphics/)
* assembly [Aspose.Drawing](../../../)

---

## EnumerateMetafile(Metafile, Point, EnumerateMetafileProc, IntPtr) {#enumeratemetafile_1}

Belirtilen [`Metafile`](../../../system.drawing.imaging/metafile/), içindeki kayıtları, bir seferde bir kayıt olacak şekilde, belirtilen bir noktada görüntülemek için bir geri arama yöntemine gönderir.

```csharp
public void EnumerateMetafile(Metafile metafile, Point destPoint, EnumerateMetafileProc callback, 
    IntPtr callbackData)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../system.drawing.imaging/metafile/) numaralandırmak için. |
| destPoint | Point | [`Point`](../../point/) yapısı, çizilen metafilenin sol üst köşesinin konumunu belirtir. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) temsilcisi, metafile kayıtlarının gönderildiği yöntemi belirtir. |
| callbackData | IntPtr | Gerekli ancak göz ardı edilen dahili işaretçi. Bu parametre için Sıfır geçebilirsiniz. |

### Ayrıca Bakınız

* class [Metafile](../../../system.drawing.imaging/metafile/)
* struct [Point](../../point/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [System.Drawing](../../graphics/)
* assembly [Aspose.Drawing](../../../)

---

## EnumerateMetafile(Metafile, Point, EnumerateMetafileProc, IntPtr, ImageAttributes) {#enumeratemetafile_2}

Belirtilen [`Metafile`](../../../system.drawing.imaging/metafile/), içindeki kayıtları, bir seferde bir kayıt olacak şekilde, belirtilen bir noktada görüntülemek için belirtilen görüntü özniteliklerini kullanarak bir geri arama yöntemine gönderir.

```csharp
public void EnumerateMetafile(Metafile metafile, Point destPoint, EnumerateMetafileProc callback, 
    IntPtr callbackData, ImageAttributes imageAttr)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../system.drawing.imaging/metafile/) numaralandırmak için. |
| destPoint | Point | [`Point`](../../point/) yapısı, çizilen metafilenin sol üst köşesinin konumunu belirtir. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) temsilcisi, metafile kayıtlarının gönderildiği yöntemi belirtir. |
| callbackData | IntPtr | Gerekli ancak göz ardı edilen dahili işaretçi. Bu parametre için Sıfır geçebilirsiniz. |
| imageAttr | ImageAttributes | [`ImageAttributes`](../../../system.drawing.imaging/imageattributes/) çizilen görüntü için görüntü öznitelik bilgilerini belirtir. |

### Ayrıca Bakınız

* class [Metafile](../../../system.drawing.imaging/metafile/)
* struct [Point](../../point/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [ImageAttributes](../../../system.drawing.imaging/imageattributes/)
* class [Graphics](../)
* namespace [System.Drawing](../../graphics/)
* assembly [Aspose.Drawing](../../../)

---

## EnumerateMetafile(Metafile, RectangleF, EnumerateMetafileProc) {#enumeratemetafile_30}

Belirtilen [`Metafile`](../../../system.drawing.imaging/metafile/), içindeki kayıtları, bir seferde bir kayıt olacak şekilde, belirtilen bir dikdörtgende görüntülemek için bir geri arama yöntemine gönderir.

```csharp
public void EnumerateMetafile(Metafile metafile, RectangleF destRect, 
    EnumerateMetafileProc callback)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../system.drawing.imaging/metafile/) numaralandırmak için. |
| destRect | RectangleF | [`RectangleF`](../../rectanglef/) yapısı, çizilen metafilenin konum ve boyutunu belirtir. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) temsilcisi, metafile kayıtlarının gönderildiği yöntemi belirtir. |

### Ayrıca Bakınız

* class [Metafile](../../../system.drawing.imaging/metafile/)
* struct [RectangleF](../../rectanglef/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [System.Drawing](../../graphics/)
* assembly [Aspose.Drawing](../../../)

---

## EnumerateMetafile(Metafile, RectangleF, EnumerateMetafileProc, IntPtr) {#enumeratemetafile_31}

Belirtilen [`Metafile`](../../../system.drawing.imaging/metafile/), içindeki kayıtları, bir seferde bir kayıt olacak şekilde, belirtilen bir dikdörtgende görüntülemek için bir geri arama yöntemine gönderir.

```csharp
public void EnumerateMetafile(Metafile metafile, RectangleF destRect, 
    EnumerateMetafileProc callback, IntPtr callbackData)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../system.drawing.imaging/metafile/) numaralandırmak için. |
| destRect | RectangleF | [`RectangleF`](../../rectanglef/) yapısı, çizilen metafilenin konum ve boyutunu belirtir. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) temsilcisi, metafile kayıtlarının gönderildiği yöntemi belirtir. |
| callbackData | IntPtr | Gerekli ancak göz ardı edilen dahili işaretçi. Bu parametre için Sıfır geçebilirsiniz. |

### Ayrıca Bakınız

* class [Metafile](../../../system.drawing.imaging/metafile/)
* struct [RectangleF](../../rectanglef/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [System.Drawing](../../graphics/)
* assembly [Aspose.Drawing](../../../)

---

## EnumerateMetafile(Metafile, RectangleF, EnumerateMetafileProc, IntPtr, ImageAttributes) {#enumeratemetafile_32}

Belirtilen [`Metafile`](../../../system.drawing.imaging/metafile/), içindeki kayıtları, bir seferde bir kayıt olacak şekilde, belirtilen bir dikdörtgende görüntülemek için belirtilen görüntü özniteliklerini kullanarak bir geri arama yöntemine gönderir.

```csharp
public void EnumerateMetafile(Metafile metafile, RectangleF destRect, 
    EnumerateMetafileProc callback, IntPtr callbackData, ImageAttributes imageAttr)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../system.drawing.imaging/metafile/) numaralandırmak için. |
| destRect | RectangleF | [`RectangleF`](../../rectanglef/) yapısı, çizilen metafilenin konum ve boyutunu belirtir. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) temsilcisi, metafile kayıtlarının gönderildiği yöntemi belirtir. |
| callbackData | IntPtr | Gerekli ancak göz ardı edilen dahili işaretçi. Bu parametre için Sıfır geçebilirsiniz. |
| imageAttr | ImageAttributes | [`ImageAttributes`](../../../system.drawing.imaging/imageattributes/) çizilen görüntü için görüntü öznitelik bilgilerini belirtir. |

### Ayrıca Bakınız

* class [Metafile](../../../system.drawing.imaging/metafile/)
* struct [RectangleF](../../rectanglef/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [ImageAttributes](../../../system.drawing.imaging/imageattributes/)
* class [Graphics](../)
* namespace [System.Drawing](../../graphics/)
* assembly [Aspose.Drawing](../../../)

---

## EnumerateMetafile(Metafile, Rectangle, EnumerateMetafileProc) {#enumeratemetafile_24}

Belirtilen [`Metafile`](../../../system.drawing.imaging/metafile/), içindeki kayıtları, bir seferde bir kayıt olacak şekilde, belirtilen bir dikdörtgende görüntülemek için bir geri arama yöntemine gönderir.

```csharp
public void EnumerateMetafile(Metafile metafile, Rectangle destRect, EnumerateMetafileProc callback)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../system.drawing.imaging/metafile/) numaralandırmak için. |
| destRect | Rectangle | [`Rectangle`](../../rectangle/) yapısı, çizilen metafilenin konum ve boyutunu belirtir. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) temsilcisi, metafile kayıtlarının gönderildiği yöntemi belirtir. |

### Ayrıca Bakınız

* class [Metafile](../../../system.drawing.imaging/metafile/)
* struct [Rectangle](../../rectangle/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [System.Drawing](../../graphics/)
* assembly [Aspose.Drawing](../../../)

---

## EnumerateMetafile(Metafile, PointF, EnumerateMetafileProc) {#enumeratemetafile_6}

Belirtilen [`Metafile`](../../../system.drawing.imaging/metafile/), içindeki kayıtları, bir seferde bir kayıt olacak şekilde, belirtilen bir noktada görüntülemek için bir geri arama yöntemine gönderir.

```csharp
public void EnumerateMetafile(Metafile metafile, PointF destPoint, EnumerateMetafileProc callback)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../system.drawing.imaging/metafile/) numaralandırmak için. |
| destPoint | PointF | [`PointF`](../../pointf/) yapısı, çizilen metafilenin sol üst köşesinin konumunu belirtir. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) temsilcisi, metafile kayıtlarının gönderildiği yöntemi belirtir. |

### Ayrıca Bakınız

* class [Metafile](../../../system.drawing.imaging/metafile/)
* struct [PointF](../../pointf/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [System.Drawing](../../graphics/)
* assembly [Aspose.Drawing](../../../)

---

## EnumerateMetafile(Metafile, PointF[], EnumerateMetafileProc, IntPtr) {#enumeratemetafile_13}

Belirtilen [`Metafile`](../../../system.drawing.imaging/metafile/), içindeki kayıtları, bir seferde bir kayıt olacak şekilde, belirtilen bir paralelkenarda görüntülemek için bir geri arama yöntemine gönderir.

```csharp
public void EnumerateMetafile(Metafile metafile, PointF[] destPoints, 
    EnumerateMetafileProc callback, IntPtr callbackData)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../system.drawing.imaging/metafile/) numaralandırmak için. |
| destPoints | PointF[] | Çizilen metafilenin boyut ve konumunu belirleyen bir paralelkenar tanımlayan üç [`PointF`](../../pointf/) yapısından oluşan dizi. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) temsilcisi, metafile kayıtlarının gönderildiği yöntemi belirtir. |
| callbackData | IntPtr | Gerekli ancak göz ardı edilen dahili işaretçi. Bu parametre için Sıfır geçebilirsiniz. |

### Ayrıca Bakınız

* class [Metafile](../../../system.drawing.imaging/metafile/)
* struct [PointF](../../pointf/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [System.Drawing](../../graphics/)
* assembly [Aspose.Drawing](../../../)

---

## EnumerateMetafile(Metafile, Point[], EnumerateMetafileProc, IntPtr) {#enumeratemetafile_19}

Belirtilen [`Metafile`](../../../system.drawing.imaging/metafile/), içindeki kayıtları, bir seferde bir kayıt olacak şekilde, belirtilen bir paralelkenarda görüntülemek için bir geri arama yöntemine gönderir.

```csharp
public void EnumerateMetafile(Metafile metafile, Point[] destPoints, 
    EnumerateMetafileProc callback, IntPtr callbackData)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../system.drawing.imaging/metafile/) numaralandırmak için. |
| destPoints | Point[] | Çizilen metafilenin boyut ve konumunu belirleyen bir paralelkenar tanımlayan üç [`Point`](../../point/) yapısından oluşan dizi. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) temsilcisi, metafile kayıtlarının gönderildiği yöntemi belirtir. |
| callbackData | IntPtr | Gerekli ancak göz ardı edilen dahili işaretçi. Bu parametre için Sıfır geçebilirsiniz. |

### Ayrıca Bakınız

* class [Metafile](../../../system.drawing.imaging/metafile/)
* struct [Point](../../point/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [System.Drawing](../../graphics/)
* assembly [Aspose.Drawing](../../../)

---

## EnumerateMetafile(Metafile, Point[], EnumerateMetafileProc) {#enumeratemetafile_18}

Belirtilen [`Metafile`](../../../system.drawing.imaging/metafile/), içindeki kayıtları, bir seferde bir kayıt olacak şekilde, belirtilen bir paralelkenarda görüntülemek için bir geri arama yöntemine gönderir.

```csharp
public void EnumerateMetafile(Metafile metafile, Point[] destPoints, EnumerateMetafileProc callback)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../system.drawing.imaging/metafile/) numaralandırmak için. |
| destPoints | Point[] | Çizilen metafilenin boyut ve konumunu belirleyen bir paralelkenar tanımlayan üç [`Point`](../../point/) yapısından oluşan dizi. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) temsilcisi, metafile kayıtlarının gönderildiği yöntemi belirtir. |

### Ayrıca Bakınız

* class [Metafile](../../../system.drawing.imaging/metafile/)
* struct [Point](../../point/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [System.Drawing](../../graphics/)
* assembly [Aspose.Drawing](../../../)

---

## EnumerateMetafile(Metafile, Point[], Rectangle, GraphicsUnit, EnumerateMetafileProc, IntPtr, ImageAttributes) {#enumeratemetafile_23}

Bir [`Metafile`](../../../system.drawing.imaging/metafile/), içinden seçilen bir dikdörtgende bulunan kayıtları, bir seferde bir kayıt olacak şekilde, belirtilen bir paralelkenarda görüntülemek için belirtilen görüntü özniteliklerini kullanarak bir geri arama yöntemine gönderir.

```csharp
public void EnumerateMetafile(Metafile metafile, Point[] destPoints, Rectangle srcRect, 
    GraphicsUnit unit, EnumerateMetafileProc callback, IntPtr callbackData, 
    ImageAttributes imageAttr)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../system.drawing.imaging/metafile/) numaralandırmak için. |
| destPoints | Point[] | Çizilen metafilenin boyut ve konumunu belirleyen bir paralelkenar tanımlayan üç [`Point`](../../point/) yapısından oluşan dizi. |
| srcRect | Rectangle | [`Rectangle`](../../rectangle/) yapısı, metafilenin sol üst köşesine göre çizilecek kısmını belirtir. |
| unit | GraphicsUnit | the[`GraphicsUnit`](../../graphicsunit/) sayımının üyesi, *srcRect* parametresiyle belirtilen dikdörtgenin içerdiği metafile bölümünü belirlemek için kullanılan ölçü birimini tanımlar. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) temsilcisi, metafile kayıtlarının gönderildiği yöntemi belirtir. |
| callbackData | IntPtr | Gerekli ancak göz ardı edilen dahili işaretçi. Bu parametre için Sıfır geçebilirsiniz. |
| imageAttr | ImageAttributes | [`ImageAttributes`](../../../system.drawing.imaging/imageattributes/) çizilen görüntü için görüntü öznitelik bilgilerini belirtir. |

### Ayrıca Bakınız

* class [Metafile](../../../system.drawing.imaging/metafile/)
* struct [Point](../../point/)
* struct [Rectangle](../../rectangle/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [ImageAttributes](../../../system.drawing.imaging/imageattributes/)
* class [Graphics](../)
* namespace [System.Drawing](../../graphics/)
* assembly [Aspose.Drawing](../../../)

---

## EnumerateMetafile(Metafile, Point[], Rectangle, GraphicsUnit, EnumerateMetafileProc, IntPtr) {#enumeratemetafile_22}

Bir [`Metafile`](../../../system.drawing.imaging/metafile/), içinden seçilen bir dikdörtgende bulunan kayıtları, bir seferde bir kayıt olacak şekilde, belirtilen bir paralelkenarda görüntülemek için bir geri arama yöntemine gönderir.

```csharp
public void EnumerateMetafile(Metafile metafile, Point[] destPoints, Rectangle srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback, IntPtr callbackData)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../system.drawing.imaging/metafile/) numaralandırmak için. |
| destPoints | Point[] | Çizilen metafilenin boyut ve konumunu belirleyen bir paralelkenar tanımlayan üç [`Point`](../../point/) yapısından oluşan dizi. |
| srcRect | Rectangle | [`Rectangle`](../../rectangle/) yapısı, metafilenin sol üst köşesine göre çizilecek kısmını belirtir. |
| srcUnit | GraphicsUnit | the[`GraphicsUnit`](../../graphicsunit/) sayımının üyesi, *srcRect* parametresiyle belirtilen dikdörtgenin içerdiği metafile bölümünü belirlemek için kullanılan ölçü birimini tanımlar. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) temsilcisi, metafile kayıtlarının gönderildiği yöntemi belirtir. |
| callbackData | IntPtr | Gerekli ancak göz ardı edilen dahili işaretçi. Bu parametre için Sıfır geçebilirsiniz. |

### Ayrıca Bakınız

* class [Metafile](../../../system.drawing.imaging/metafile/)
* struct [Point](../../point/)
* struct [Rectangle](../../rectangle/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [System.Drawing](../../graphics/)
* assembly [Aspose.Drawing](../../../)

---

## EnumerateMetafile(Metafile, Point[], Rectangle, GraphicsUnit, EnumerateMetafileProc) {#enumeratemetafile_21}

Bir [`Metafile`](../../../system.drawing.imaging/metafile/), içinden seçilen bir dikdörtgende bulunan kayıtları, bir seferde bir kayıt olacak şekilde, belirtilen bir paralelkenarda görüntülemek için bir geri arama yöntemine gönderir.

```csharp
public void EnumerateMetafile(Metafile metafile, Point[] destPoints, Rectangle srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../system.drawing.imaging/metafile/) numaralandırmak için. |
| destPoints | Point[] | Çizilen metafilenin boyut ve konumunu belirleyen bir paralelkenar tanımlayan üç [`Point`](../../point/) yapısından oluşan dizi. |
| srcRect | Rectangle | [`Rectangle`](../../rectangle/) yapısı, metafilenin sol üst köşesine göre çizilecek kısmını belirtir. |
| srcUnit | GraphicsUnit | the[`GraphicsUnit`](../../graphicsunit/) sayımının üyesi, *srcRect* parametresiyle belirtilen dikdörtgenin içerdiği metafile bölümünü belirlemek için kullanılan ölçü birimini tanımlar. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) temsilcisi, metafile kayıtlarının gönderildiği yöntemi belirtir. |

### Ayrıca Bakınız

* class [Metafile](../../../system.drawing.imaging/metafile/)
* struct [Point](../../point/)
* struct [Rectangle](../../rectangle/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [System.Drawing](../../graphics/)
* assembly [Aspose.Drawing](../../../)

---

## EnumerateMetafile(Metafile, PointF[], RectangleF, GraphicsUnit, EnumerateMetafileProc, IntPtr, ImageAttributes) {#enumeratemetafile_17}

Bir [`Metafile`](../../../system.drawing.imaging/metafile/), içinden seçilen bir dikdörtgende bulunan kayıtları, bir seferde bir kayıt olacak şekilde, belirtilen bir paralelkenarda görüntülemek için belirtilen görüntü özniteliklerini kullanarak bir geri arama yöntemine gönderir.

```csharp
public void EnumerateMetafile(Metafile metafile, PointF[] destPoints, RectangleF srcRect, 
    GraphicsUnit unit, EnumerateMetafileProc callback, IntPtr callbackData, 
    ImageAttributes imageAttr)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../system.drawing.imaging/metafile/) numaralandırmak için. |
| destPoints | PointF[] | Çizilen metafilenin boyut ve konumunu belirleyen bir paralelkenar tanımlayan üç [`PointF`](../../pointf/) yapısından oluşan dizi. |
| srcRect | RectangleF | [`RectangleF`](../../rectanglef/) yapısı, metafilenin sol üst köşesine göre çizilecek kısmını belirtir. |
| unit | GraphicsUnit | the[`GraphicsUnit`](../../graphicsunit/) sayımının üyesi, *srcRect* parametresiyle belirtilen dikdörtgenin içerdiği metafile bölümünü belirlemek için kullanılan ölçü birimini tanımlar. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) temsilcisi, metafile kayıtlarının gönderildiği yöntemi belirtir. |
| callbackData | IntPtr | Gerekli ancak göz ardı edilen dahili işaretçi. Bu parametre için Sıfır geçebilirsiniz. |
| imageAttr | ImageAttributes | [`ImageAttributes`](../../../system.drawing.imaging/imageattributes/) çizilen görüntü için görüntü öznitelik bilgilerini belirtir. |

### Ayrıca Bakınız

* class [Metafile](../../../system.drawing.imaging/metafile/)
* struct [PointF](../../pointf/)
* struct [RectangleF](../../rectanglef/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [ImageAttributes](../../../system.drawing.imaging/imageattributes/)
* class [Graphics](../)
* namespace [System.Drawing](../../graphics/)
* assembly [Aspose.Drawing](../../../)

---

## EnumerateMetafile(Metafile, PointF[], RectangleF, GraphicsUnit, EnumerateMetafileProc, IntPtr) {#enumeratemetafile_16}

Bir [`Metafile`](../../../system.drawing.imaging/metafile/), içinden seçilen bir dikdörtgende bulunan kayıtları, bir seferde bir kayıt olacak şekilde, belirtilen bir paralelkenarda görüntülemek için bir geri arama yöntemine gönderir.

```csharp
public void EnumerateMetafile(Metafile metafile, PointF[] destPoints, RectangleF srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback, IntPtr callbackData)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../system.drawing.imaging/metafile/) numaralandırmak için. |
| destPoints | PointF[] | Çizilen metafilenin boyut ve konumunu belirleyen bir paralelkenar tanımlayan üç [`PointF`](../../pointf/) yapısından oluşan dizi. |
| srcRect | RectangleF | [`RectangleF`](../../rectanglef/) yapısı, metafilenin sol üst köşesine göre çizilecek kısmını belirtir. |
| srcUnit | GraphicsUnit | the[`GraphicsUnit`](../../graphicsunit/) sayımının üyesi, *srcRect* parametresiyle belirtilen dikdörtgenin içerdiği metafile bölümünü belirlemek için kullanılan ölçü birimini tanımlar. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) temsilcisi, metafile kayıtlarının gönderildiği yöntemi belirtir. |
| callbackData | IntPtr | Gerekli ancak göz ardı edilen dahili işaretçi. Bu parametre için Sıfır geçebilirsiniz. |

### Ayrıca Bakınız

* class [Metafile](../../../system.drawing.imaging/metafile/)
* struct [PointF](../../pointf/)
* struct [RectangleF](../../rectanglef/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [System.Drawing](../../graphics/)
* assembly [Aspose.Drawing](../../../)

---

## EnumerateMetafile(Metafile, PointF[], RectangleF, GraphicsUnit, EnumerateMetafileProc) {#enumeratemetafile_15}

Seçilen bir dikdörtmeden bir S[`Metafile`](../../../system.drawing.imaging/metafile/), içindeki kayıtları, bir seferde bir kayıt olacak şekilde, belirtilen bir paralelkenarda görüntülemek için bir geri arama yöntemine gönderir.

```csharp
public void EnumerateMetafile(Metafile metafile, PointF[] destPoints, RectangleF srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../system.drawing.imaging/metafile/) numaralandırmak için. |
| destPoints | PointF[] | Çizilen metafilenin boyut ve konumunu belirleyen bir paralelkenar tanımlayan üç [`PointF`](../../pointf/) yapısından oluşan dizi. |
| srcRect | RectangleF | [`RectangleF`](../../rectanglef/) yapısı, metafilenin sol üst köşesine göre çizilecek kısmını belirtir. |
| srcUnit | GraphicsUnit | the[`GraphicsUnit`](../../graphicsunit/) sayımının üyesi, *srcRect* parametresiyle belirtilen dikdörtgenin içerdiği metafile bölümünü belirlemek için kullanılan ölçü birimini tanımlar. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) temsilcisi, metafile kayıtlarının gönderildiği yöntemi belirtir. |

### Ayrıca Bakınız

* class [Metafile](../../../system.drawing.imaging/metafile/)
* struct [PointF](../../pointf/)
* struct [RectangleF](../../rectanglef/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [System.Drawing](../../graphics/)
* assembly [Aspose.Drawing](../../../)

---

## EnumerateMetafile(Metafile, Rectangle, Rectangle, GraphicsUnit, EnumerateMetafileProc, IntPtr, ImageAttributes) {#enumeratemetafile_29}

Bir [`Metafile`](../../../system.drawing.imaging/metafile/), içinden seçilen bir dikdörtgenin kayıtlarını, bir seferde bir kayıt olacak şekilde, belirtilen bir dikdörtgende görüntülemek için belirtilen görüntü özniteliklerini kullanarak bir geri arama yöntemine gönderir.

```csharp
public void EnumerateMetafile(Metafile metafile, Rectangle destRect, Rectangle srcRect, 
    GraphicsUnit unit, EnumerateMetafileProc callback, IntPtr callbackData, 
    ImageAttributes imageAttr)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../system.drawing.imaging/metafile/) numaralandırmak için. |
| destRect | Rectangle | [`Rectangle`](../../rectangle/) yapısı, çizilen metafilenin konum ve boyutunu belirtir. |
| srcRect | Rectangle | [`Rectangle`](../../rectangle/) yapısı, metafilenin sol üst köşesine göre çizilecek kısmını belirtir. |
| unit | GraphicsUnit | the[`GraphicsUnit`](../../graphicsunit/) sayımının üyesi, *srcRect* parametresiyle belirtilen dikdörtgenin içerdiği metafile bölümünü belirlemek için kullanılan ölçü birimini tanımlar. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) temsilcisi, metafile kayıtlarının gönderildiği yöntemi belirtir. |
| callbackData | IntPtr | Gerekli ancak göz ardı edilen dahili işaretçi. Bu parametre için Sıfır geçebilirsiniz. |
| imageAttr | ImageAttributes | [`ImageAttributes`](../../../system.drawing.imaging/imageattributes/) çizilen görüntü için görüntü öznitelik bilgilerini belirtir. |

### Ayrıca Bakınız

* class [Metafile](../../../system.drawing.imaging/metafile/)
* struct [Rectangle](../../rectangle/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [ImageAttributes](../../../system.drawing.imaging/imageattributes/)
* class [Graphics](../)
* namespace [System.Drawing](../../graphics/)
* assembly [Aspose.Drawing](../../../)

---

## EnumerateMetafile(Metafile, Rectangle, Rectangle, GraphicsUnit, EnumerateMetafileProc, IntPtr) {#enumeratemetafile_28}

Bir [`Metafile`](../../../system.drawing.imaging/metafile/), içinden seçilen bir dikdörtgenin kayıtlarını, bir seferde bir kayıt olacak şekilde, belirtilen bir dikdörtgende görüntülemek için bir geri arama yöntemine gönderir.

```csharp
public void EnumerateMetafile(Metafile metafile, Rectangle destRect, Rectangle srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback, IntPtr callbackData)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../system.drawing.imaging/metafile/) numaralandırmak için. |
| destRect | Rectangle | [`Rectangle`](../../rectangle/) yapısı, çizilen metafilenin konum ve boyutunu belirtir. |
| srcRect | Rectangle | [`Rectangle`](../../rectangle/) yapısı, metafilenin sol üst köşesine göre çizilecek kısmını belirtir. |
| srcUnit | GraphicsUnit | the[`GraphicsUnit`](../../graphicsunit/) sayımının üyesi, *srcRect* parametresiyle belirtilen dikdörtgenin içerdiği metafile bölümünü belirlemek için kullanılan ölçü birimini tanımlar. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) temsilcisi, metafile kayıtlarının gönderildiği yöntemi belirtir. |
| callbackData | IntPtr | Gerekli ancak göz ardı edilen dahili işaretçi. Bu parametre için Sıfır geçebilirsiniz. |

### Ayrıca Bakınız

* class [Metafile](../../../system.drawing.imaging/metafile/)
* struct [Rectangle](../../rectangle/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [System.Drawing](../../graphics/)
* assembly [Aspose.Drawing](../../../)

---

## EnumerateMetafile(Metafile, Rectangle, Rectangle, GraphicsUnit, EnumerateMetafileProc) {#enumeratemetafile_27}

Bir [`Metafile`](../../../system.drawing.imaging/metafile/), içinden seçilen bir dikdörtgenin kayıtlarını, bir seferde bir kayıt olacak şekilde, belirtilen bir dikdörtgende görüntülemek için bir geri arama yöntemine gönderir.

```csharp
public void EnumerateMetafile(Metafile metafile, Rectangle destRect, Rectangle srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../system.drawing.imaging/metafile/) numaralandırmak için. |
| destRect | Rectangle | [`Rectangle`](../../rectangle/) yapısı, çizilen metafilenin konum ve boyutunu belirtir. |
| srcRect | Rectangle | [`Rectangle`](../../rectangle/) yapısı, metafilenin sol üst köşesine göre çizilecek kısmını belirtir. |
| srcUnit | GraphicsUnit | the[`GraphicsUnit`](../../graphicsunit/) sayımının üyesi, *srcRect* parametresiyle belirtilen dikdörtgenin içerdiği metafile bölümünü belirlemek için kullanılan ölçü birimini tanımlar. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) temsilcisi, metafile kayıtlarının gönderildiği yöntemi belirtir. |

### Ayrıca Bakınız

* class [Metafile](../../../system.drawing.imaging/metafile/)
* struct [Rectangle](../../rectangle/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [System.Drawing](../../graphics/)
* assembly [Aspose.Drawing](../../../)

---

## EnumerateMetafile(Metafile, PointF[], EnumerateMetafileProc, IntPtr, ImageAttributes) {#enumeratemetafile_14}

Belirtilen [`Metafile`](../../../system.drawing.imaging/metafile/) içindeki kayıtları tek tek bir geri çağırma metoduna gönderir ve belirtilen paralelkenarda, belirtilen görüntü öznitelikleri kullanılarak görüntülenir.

```csharp
public void EnumerateMetafile(Metafile metafile, PointF[] destPoints, 
    EnumerateMetafileProc callback, IntPtr callbackData, ImageAttributes imageAttr)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../system.drawing.imaging/metafile/) numaralandırmak için. |
| destPoints | PointF[] | Çizilen metafilenin boyut ve konumunu belirleyen bir paralelkenar tanımlayan üç [`PointF`](../../pointf/) yapısından oluşan dizi. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) temsilcisi, metafile kayıtlarının gönderildiği yöntemi belirtir. |
| callbackData | IntPtr | Gerekli ancak göz ardı edilen dahili işaretçi. Bu parametre için Sıfır geçebilirsiniz. |
| imageAttr | ImageAttributes | [`ImageAttributes`](../../../system.drawing.imaging/imageattributes/) çizilen görüntü için görüntü öznitelik bilgilerini belirtir. |

### Ayrıca Bakınız

* class [Metafile](../../../system.drawing.imaging/metafile/)
* struct [PointF](../../pointf/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [ImageAttributes](../../../system.drawing.imaging/imageattributes/)
* class [Graphics](../)
* namespace [System.Drawing](../../graphics/)
* assembly [Aspose.Drawing](../../../)

---

## EnumerateMetafile(Metafile, RectangleF, RectangleF, GraphicsUnit, EnumerateMetafileProc, IntPtr, ImageAttributes) {#enumeratemetafile_35}

Bir [`Metafile`](../../../system.drawing.imaging/metafile/), içinden seçilen bir dikdörtgenin kayıtlarını, bir seferde bir kayıt olacak şekilde, belirtilen bir dikdörtgende görüntülemek için belirtilen görüntü özniteliklerini kullanarak bir geri arama yöntemine gönderir.

```csharp
public void EnumerateMetafile(Metafile metafile, RectangleF destRect, RectangleF srcRect, 
    GraphicsUnit unit, EnumerateMetafileProc callback, IntPtr callbackData, 
    ImageAttributes imageAttr)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../system.drawing.imaging/metafile/) numaralandırmak için. |
| destRect | RectangleF | [`RectangleF`](../../rectanglef/) yapısı, çizilen metafilenin konum ve boyutunu belirtir. |
| srcRect | RectangleF | [`RectangleF`](../../rectanglef/) yapısı, metafilenin sol üst köşesine göre çizilecek kısmını belirtir. |
| unit | GraphicsUnit | the[`GraphicsUnit`](../../graphicsunit/) sayımının üyesi, *srcRect* parametresiyle belirtilen dikdörtgenin içerdiği metafile bölümünü belirlemek için kullanılan ölçü birimini tanımlar. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) temsilcisi, metafile kayıtlarının gönderildiği yöntemi belirtir. |
| callbackData | IntPtr | Gerekli ancak göz ardı edilen dahili işaretçi. Bu parametre için Sıfır geçebilirsiniz. |
| imageAttr | ImageAttributes | [`ImageAttributes`](../../../system.drawing.imaging/imageattributes/) çizilen görüntü için görüntü öznitelik bilgilerini belirtir. |

### Ayrıca Bakınız

* class [Metafile](../../../system.drawing.imaging/metafile/)
* struct [RectangleF](../../rectanglef/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [ImageAttributes](../../../system.drawing.imaging/imageattributes/)
* class [Graphics](../)
* namespace [System.Drawing](../../graphics/)
* assembly [Aspose.Drawing](../../../)

---

## EnumerateMetafile(Metafile, RectangleF, RectangleF, GraphicsUnit, EnumerateMetafileProc) {#enumeratemetafile_33}

Bir [`Metafile`](../../../system.drawing.imaging/metafile/), içinden seçilen bir dikdörtgenin kayıtlarını, bir seferde bir kayıt olacak şekilde, belirtilen bir dikdörtgende görüntülemek için bir geri arama yöntemine gönderir.

```csharp
public void EnumerateMetafile(Metafile metafile, RectangleF destRect, RectangleF srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../system.drawing.imaging/metafile/) numaralandırmak için. |
| destRect | RectangleF | [`RectangleF`](../../rectanglef/) yapısı, çizilen metafilenin konum ve boyutunu belirtir. |
| srcRect | RectangleF | [`RectangleF`](../../rectanglef/) yapısı, metafilenin sol üst köşesine göre çizilecek kısmını belirtir. |
| srcUnit | GraphicsUnit | the[`GraphicsUnit`](../../graphicsunit/) sayımının üyesi, *srcRect* parametresiyle belirtilen dikdörtgenin içerdiği metafile bölümünü belirlemek için kullanılan ölçü birimini tanımlar. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) temsilcisi, metafile kayıtlarının gönderildiği yöntemi belirtir. |

### Ayrıca Bakınız

* class [Metafile](../../../system.drawing.imaging/metafile/)
* struct [RectangleF](../../rectanglef/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [System.Drawing](../../graphics/)
* assembly [Aspose.Drawing](../../../)

---

## EnumerateMetafile(Metafile, Point, Rectangle, GraphicsUnit, EnumerateMetafileProc, IntPtr, ImageAttributes) {#enumeratemetafile_5}

Seçili bir dikdörtgenden [`Metafile`](../../../system.drawing.imaging/metafile/) içindeki kayıtları tek tek bir geri çağırma metoduna gönderir ve belirtilen noktada, belirtilen görüntü öznitelikleri kullanılarak görüntülenir.

```csharp
public void EnumerateMetafile(Metafile metafile, Point destPoint, Rectangle srcRect, 
    GraphicsUnit unit, EnumerateMetafileProc callback, IntPtr callbackData, 
    ImageAttributes imageAttr)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../system.drawing.imaging/metafile/) numaralandırmak için. |
| destPoint | Point | [`Point`](../../point/) yapısı, çizilen metafilenin sol üst köşesinin konumunu belirtir. |
| srcRect | Rectangle | [`Rectangle`](../../rectangle/) yapısı, metafilenin sol üst köşesine göre çizilecek kısmını belirtir. |
| unit | GraphicsUnit | the[`GraphicsUnit`](../../graphicsunit/) sayımının üyesi, *srcRect* parametresiyle belirtilen dikdörtgenin içerdiği metafile bölümünü belirlemek için kullanılan ölçü birimini tanımlar. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) temsilcisi, metafile kayıtlarının gönderildiği yöntemi belirtir. |
| callbackData | IntPtr | Gerekli ancak göz ardı edilen dahili işaretçi. Bu parametre için Sıfır geçebilirsiniz. |
| imageAttr | ImageAttributes | [`ImageAttributes`](../../../system.drawing.imaging/imageattributes/) çizilen görüntü için görüntü öznitelik bilgilerini belirtir. |

### Ayrıca Bakınız

* class [Metafile](../../../system.drawing.imaging/metafile/)
* struct [Point](../../point/)
* struct [Rectangle](../../rectangle/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [ImageAttributes](../../../system.drawing.imaging/imageattributes/)
* class [Graphics](../)
* namespace [System.Drawing](../../graphics/)
* assembly [Aspose.Drawing](../../../)

---

## EnumerateMetafile(Metafile, Point, Rectangle, GraphicsUnit, EnumerateMetafileProc, IntPtr) {#enumeratemetafile_4}

Seçili bir dikdörtgenden [`Metafile`](../../../system.drawing.imaging/metafile/) içindeki kayıtları tek tek bir geri çağırma metoduna gönderir ve belirtilen noktada görüntülenir.

```csharp
public void EnumerateMetafile(Metafile metafile, Point destPoint, Rectangle srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback, IntPtr callbackData)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../system.drawing.imaging/metafile/) numaralandırmak için. |
| destPoint | Point | [`Point`](../../point/) yapısı, çizilen metafilenin sol üst köşesinin konumunu belirtir. |
| srcRect | Rectangle | [`Rectangle`](../../rectangle/) yapısı, metafilenin sol üst köşesine göre çizilecek kısmını belirtir. |
| srcUnit | GraphicsUnit | the[`GraphicsUnit`](../../graphicsunit/) sayımının üyesi, *srcRect* parametresiyle belirtilen dikdörtgenin içerdiği metafile bölümünü belirlemek için kullanılan ölçü birimini tanımlar. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) temsilcisi, metafile kayıtlarının gönderildiği yöntemi belirtir. |
| callbackData | IntPtr | Gerekli ancak göz ardı edilen dahili işaretçi. Bu parametre için Sıfır geçebilirsiniz. |

### Ayrıca Bakınız

* class [Metafile](../../../system.drawing.imaging/metafile/)
* struct [Point](../../point/)
* struct [Rectangle](../../rectangle/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [System.Drawing](../../graphics/)
* assembly [Aspose.Drawing](../../../)

---

## EnumerateMetafile(Metafile, Point, Rectangle, GraphicsUnit, EnumerateMetafileProc) {#enumeratemetafile_3}

Seçili bir dikdörtgenden [`Metafile`](../../../system.drawing.imaging/metafile/) içindeki kayıtları tek tek bir geri çağırma metoduna gönderir ve belirtilen noktada görüntülenir.

```csharp
public void EnumerateMetafile(Metafile metafile, Point destPoint, Rectangle srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../system.drawing.imaging/metafile/) numaralandırmak için. |
| destPoint | Point | [`Point`](../../point/) yapısı, çizilen metafilenin sol üst köşesinin konumunu belirtir. |
| srcRect | Rectangle | [`Rectangle`](../../rectangle/) yapısı, metafilenin sol üst köşesine göre çizilecek kısmını belirtir. |
| srcUnit | GraphicsUnit | the[`GraphicsUnit`](../../graphicsunit/) sayımının üyesi, *srcRect* parametresiyle belirtilen dikdörtgenin içerdiği metafile bölümünü belirlemek için kullanılan ölçü birimini tanımlar. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) temsilcisi, metafile kayıtlarının gönderildiği yöntemi belirtir. |

### Ayrıca Bakınız

* class [Metafile](../../../system.drawing.imaging/metafile/)
* struct [Point](../../point/)
* struct [Rectangle](../../rectangle/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [System.Drawing](../../graphics/)
* assembly [Aspose.Drawing](../../../)

---

## EnumerateMetafile(Metafile, Rectangle, EnumerateMetafileProc, IntPtr) {#enumeratemetafile_25}

Belirtilen [`Metafile`](../../../system.drawing.imaging/metafile/), içindeki kayıtları, bir seferde bir kayıt olacak şekilde, belirtilen bir dikdörtgende görüntülemek için bir geri arama yöntemine gönderir.

```csharp
public void EnumerateMetafile(Metafile metafile, Rectangle destRect, 
    EnumerateMetafileProc callback, IntPtr callbackData)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../system.drawing.imaging/metafile/) numaralandırmak için. |
| destRect | Rectangle | [`RectangleF`](../../rectanglef/) yapısı, çizilen metafilenin konum ve boyutunu belirtir. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) temsilcisi, metafile kayıtlarının gönderildiği yöntemi belirtir. |
| callbackData | IntPtr | Gerekli ancak göz ardı edilen dahili işaretçi. Bu parametre için Sıfır geçebilirsiniz. |

### Ayrıca Bakınız

* class [Metafile](../../../system.drawing.imaging/metafile/)
* struct [Rectangle](../../rectangle/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [System.Drawing](../../graphics/)
* assembly [Aspose.Drawing](../../../)

---

## EnumerateMetafile(Metafile, PointF, RectangleF, GraphicsUnit, EnumerateMetafileProc, IntPtr, ImageAttributes) {#enumeratemetafile_11}

Seçili bir dikdörtgenden [`Metafile`](../../../system.drawing.imaging/metafile/) içindeki kayıtları tek tek bir geri çağırma metoduna gönderir ve belirtilen noktada, belirtilen görüntü öznitelikleri kullanılarak görüntülenir.

```csharp
public void EnumerateMetafile(Metafile metafile, PointF destPoint, RectangleF srcRect, 
    GraphicsUnit unit, EnumerateMetafileProc callback, IntPtr callbackData, 
    ImageAttributes imageAttr)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../system.drawing.imaging/metafile/) numaralandırmak için. |
| destPoint | PointF | [`PointF`](../../pointf/) yapısı, çizilen metafilenin sol üst köşesinin konumunu belirtir. |
| srcRect | RectangleF | [`RectangleF`](../../rectanglef/) yapısı, metafilenin sol üst köşesine göre çizilecek kısmını belirtir. |
| unit | GraphicsUnit | the[`GraphicsUnit`](../../graphicsunit/) sayımının üyesi, *srcRect* parametresiyle belirtilen dikdörtgenin içerdiği metafile bölümünü belirlemek için kullanılan ölçü birimini tanımlar. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) temsilcisi, metafile kayıtlarının gönderildiği yöntemi belirtir. |
| callbackData | IntPtr | Gerekli ancak göz ardı edilen dahili işaretçi. Bu parametre için Sıfır geçebilirsiniz. |
| imageAttr | ImageAttributes | [`ImageAttributes`](../../../system.drawing.imaging/imageattributes/) çizilen görüntü için görüntü öznitelik bilgilerini belirtir. |

### Ayrıca Bakınız

* class [Metafile](../../../system.drawing.imaging/metafile/)
* struct [PointF](../../pointf/)
* struct [RectangleF](../../rectanglef/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [ImageAttributes](../../../system.drawing.imaging/imageattributes/)
* class [Graphics](../)
* namespace [System.Drawing](../../graphics/)
* assembly [Aspose.Drawing](../../../)

---

## EnumerateMetafile(Metafile, PointF, RectangleF, GraphicsUnit, EnumerateMetafileProc, IntPtr) {#enumeratemetafile_10}

Seçili bir dikdörtgenden [`Metafile`](../../../system.drawing.imaging/metafile/) içindeki kayıtları tek tek bir geri çağırma metoduna gönderir ve belirtilen noktada görüntülenir.

```csharp
public void EnumerateMetafile(Metafile metafile, PointF destPoint, RectangleF srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback, IntPtr callbackData)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../system.drawing.imaging/metafile/) numaralandırmak için. |
| destPoint | PointF | [`PointF`](../../pointf/) yapısı, çizilen metafilenin sol üst köşesinin konumunu belirtir. |
| srcRect | RectangleF | [`RectangleF`](../../rectanglef/) yapısı, metafilenin sol üst köşesine göre çizilecek kısmını belirtir. |
| srcUnit | GraphicsUnit | the[`GraphicsUnit`](../../graphicsunit/) sayımının üyesi, *srcRect* parametresiyle belirtilen dikdörtgenin içerdiği metafile bölümünü belirlemek için kullanılan ölçü birimini tanımlar. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) temsilcisi, metafile kayıtlarının gönderildiği yöntemi belirtir. |
| callbackData | IntPtr | Gerekli ancak göz ardı edilen dahili işaretçi. Bu parametre için Sıfır geçebilirsiniz. |

### Ayrıca Bakınız

* class [Metafile](../../../system.drawing.imaging/metafile/)
* struct [PointF](../../pointf/)
* struct [RectangleF](../../rectanglef/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [System.Drawing](../../graphics/)
* assembly [Aspose.Drawing](../../../)

---

## EnumerateMetafile(Metafile, PointF, RectangleF, GraphicsUnit, EnumerateMetafileProc) {#enumeratemetafile_9}

Seçili bir dikdörtgenden [`Metafile`](../../../system.drawing.imaging/metafile/) içindeki kayıtları tek tek bir geri çağırma metoduna gönderir ve belirtilen noktada görüntülenir.

```csharp
public void EnumerateMetafile(Metafile metafile, PointF destPoint, RectangleF srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../system.drawing.imaging/metafile/) numaralandırmak için. |
| destPoint | PointF | [`PointF`](../../pointf/) yapısı, çizilen metafilenin sol üst köşesinin konumunu belirtir. |
| srcRect | RectangleF | Metafilenin, sol üst köşesine göre çizilecek kısmını belirten System.Drawing.RectangleF yapısı. |
| srcUnit | GraphicsUnit | the[`GraphicsUnit`](../../graphicsunit/) sayımının üyesi, *srcRect* parametresiyle belirtilen dikdörtgenin içerdiği metafile bölümünü belirlemek için kullanılan ölçü birimini tanımlar. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) temsilcisi, metafile kayıtlarının gönderildiği yöntemi belirtir. |

### Ayrıca Bakınız

* class [Metafile](../../../system.drawing.imaging/metafile/)
* struct [PointF](../../pointf/)
* struct [RectangleF](../../rectanglef/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [System.Drawing](../../graphics/)
* assembly [Aspose.Drawing](../../../)

---

## EnumerateMetafile(Metafile, Point[], EnumerateMetafileProc, IntPtr, ImageAttributes) {#enumeratemetafile_20}

Belirtilen [`Metafile`](../../../system.drawing.imaging/metafile/) içindeki kayıtları tek tek bir geri çağırma metoduna gönderir ve belirtilen paralelkenarda, belirtilen görüntü öznitelikleri kullanılarak görüntülenir.

```csharp
public void EnumerateMetafile(Metafile metafile, Point[] destPoints, 
    EnumerateMetafileProc callback, IntPtr callbackData, ImageAttributes imageAttr)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../system.drawing.imaging/metafile/) numaralandırmak için. |
| destPoints | Point[] | Çizilen metafilenin boyut ve konumunu belirleyen bir paralelkenar tanımlayan üç [`Point`](../../point/) yapısından oluşan dizi. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) temsilcisi, metafile kayıtlarının gönderildiği yöntemi belirtir. |
| callbackData | IntPtr | Gerekli ancak göz ardı edilen dahili işaretçi. Bu parametre için Sıfır geçebilirsiniz. |
| imageAttr | ImageAttributes | [`ImageAttributes`](../../../system.drawing.imaging/imageattributes/) çizilen görüntü için görüntü öznitelik bilgilerini belirtir. |

### Ayrıca Bakınız

* class [Metafile](../../../system.drawing.imaging/metafile/)
* struct [Point](../../point/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [ImageAttributes](../../../system.drawing.imaging/imageattributes/)
* class [Graphics](../)
* namespace [System.Drawing](../../graphics/)
* assembly [Aspose.Drawing](../../../)

---

## EnumerateMetafile(Metafile, RectangleF, RectangleF, GraphicsUnit, EnumerateMetafileProc, IntPtr) {#enumeratemetafile_34}

Bir [`Metafile`](../../../system.drawing.imaging/metafile/), içinden seçilen bir dikdörtgenin kayıtlarını, bir seferde bir kayıt olacak şekilde, belirtilen bir dikdörtgende görüntülemek için bir geri arama yöntemine gönderir.

```csharp
public void EnumerateMetafile(Metafile metafile, RectangleF destRect, RectangleF srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback, IntPtr callbackData)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../system.drawing.imaging/metafile/) numaralandırmak için. |
| destRect | RectangleF | [`RectangleF`](../../rectanglef/) yapısı, çizilen metafilenin konum ve boyutunu belirtir. |
| srcRect | RectangleF | [`RectangleF`](../../rectanglef/) yapısı, metafilenin sol üst köşesine göre çizilecek kısmını belirtir. |
| srcUnit | GraphicsUnit | Member of the [`GraphicsUnit`](../../graphicsunit/) enumeration that specifies the unit of measure used to determine the portion of the metafile that the rectangle specified by the *srcRect* parameter contains. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) temsilcisi, metafile kayıtlarının gönderildiği yöntemi belirtir. |
| callbackData | IntPtr | Gerekli ancak göz ardı edilen dahili işaretçi. Bu parametre için Sıfır geçebilirsiniz. |

### Ayrıca Bakınız

* class [Metafile](../../../system.drawing.imaging/metafile/)
* struct [RectangleF](../../rectanglef/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [System.Drawing](../../graphics/)
* assembly [Aspose.Drawing](../../../)

---

## EnumerateMetafile(Metafile, Rectangle, EnumerateMetafileProc, IntPtr, ImageAttributes) {#enumeratemetafile_26}

Belirtilen [`Metafile`](../../../system.drawing.imaging/metafile/), içindeki kayıtları, bir seferde bir kayıt olacak şekilde, belirtilen bir dikdörtgende görüntülemek için belirtilen görüntü özniteliklerini kullanarak bir geri arama yöntemine gönderir.

```csharp
public void EnumerateMetafile(Metafile metafile, Rectangle destRect, 
    EnumerateMetafileProc callback, IntPtr callbackData, ImageAttributes imageAttr)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../system.drawing.imaging/metafile/) numaralandırmak için. |
| destRect | Rectangle | [`Rectangle`](../../rectangle/) yapısı, çizilen metafilenin konum ve boyutunu belirtir. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) temsilcisi, metafile kayıtlarının gönderildiği yöntemi belirtir. |
| callbackData | IntPtr | Gerekli ancak göz ardı edilen dahili işaretçi. Bu parametre için Sıfır geçebilirsiniz. |
| imageAttr | ImageAttributes | [`ImageAttributes`](../../../system.drawing.imaging/imageattributes/) çizilen görüntü için görüntü öznitelik bilgilerini belirtir. |

### Ayrıca Bakınız

* class [Metafile](../../../system.drawing.imaging/metafile/)
* struct [Rectangle](../../rectangle/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [ImageAttributes](../../../system.drawing.imaging/imageattributes/)
* class [Graphics](../)
* namespace [System.Drawing](../../graphics/)
* assembly [Aspose.Drawing](../../../)


