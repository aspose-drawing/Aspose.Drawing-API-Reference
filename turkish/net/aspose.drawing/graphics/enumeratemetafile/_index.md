---
title: "Graphics.EnumerateMetafile"
second_title: "Aspose.Drawing .NET API Referansı"
description: "Graphics yöntemi. Belirtilen Metafile içindeki kayıtları, belirtilen görüntü öznitelikleri kullanılarak, bir seferde bir kayıt olacak şekilde, belirtilen bir noktada görüntülemek için bir geri arama yöntemine gönderir"
type: docs
weight: 460
url: /tr/net/aspose.drawing/graphics/enumeratemetafile/
---
## EnumerateMetafile(Metafile, PointF, EnumerateMetafileProc, IntPtr, ImageAttributes) {#enumeratemetafile_11}

Belirtilen [`Metafile`](../../../aspose.drawing.imaging/metafile/) içindeki kayıtları, tek tek, belirtilen görüntü özniteliklerini kullanarak belirli bir noktada görüntülemek için bir geri çağırma yöntemine gönderir.

```csharp
public void EnumerateMetafile(Metafile metafile, PointF destPoint, EnumerateMetafileProc callback, 
    IntPtr callbackData, ImageAttributes imageAttr)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| metafile | Metafile | Enumerasyon için kullanılacak [`Metafile`](../../../aspose.drawing.imaging/metafile/). |
| destPoint | PointF | [`PointF`](../../pointf/) yapısı, çizilen metafilenin sol üst köşesinin konumunu belirtir. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) temsilcisi, metafile kayıtlarının gönderildiği yöntemi belirtir. |
| callbackData | IntPtr | Gerekli ancak göz ardı edilen dahili işaretçi. Bu parametre için Sıfır geçebilirsiniz. |
| imageAttr | ImageAttributes | Çizilen görüntü için görüntü öznitelik bilgilerini belirten [`ImageAttributes`](../../../aspose.drawing.imaging/imageattributes/). |

### Ayrıca Bakınız

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [PointF](../../pointf/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [ImageAttributes](../../../aspose.drawing.imaging/imageattributes/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, PointF, EnumerateMetafileProc, IntPtr) {#enumeratemetafile_10}

Belirtilen [`Metafile`](../../../aspose.drawing.imaging/metafile/) içindeki kayıtları, tek tek, belirli bir noktada görüntülemek için bir geri çağırma yöntemine gönderir.

```csharp
public void EnumerateMetafile(Metafile metafile, PointF destPoint, EnumerateMetafileProc callback, 
    IntPtr callbackData)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| metafile | Metafile | Enumerasyon için kullanılacak [`Metafile`](../../../aspose.drawing.imaging/metafile/). |
| destPoint | PointF | [`PointF`](../../pointf/) yapısı, çizilen metafilenin sol üst köşesinin konumunu belirtir. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) temsilcisi, metafile kayıtlarının gönderildiği yöntemi belirtir. |
| callbackData | IntPtr | Gerekli ancak göz ardı edilen dahili işaretçi. Bu parametre için Sıfır geçebilirsiniz. |

### Ayrıca Bakınız

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [PointF](../../pointf/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, PointF[], EnumerateMetafileProc) {#enumeratemetafile_15}

Belirtilen [`Metafile`](../../../aspose.drawing.imaging/metafile/) içindeki kayıtları, tek tek, belirli bir paralelograma görüntülemek için bir geri çağırma yöntemine gönderir.

```csharp
public void EnumerateMetafile(Metafile metafile, PointF[] destPoints, 
    EnumerateMetafileProc callback)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| metafile | Metafile | Enumerasyon için kullanılacak [`Metafile`](../../../aspose.drawing.imaging/metafile/). |
| destPoints | PointF[] | Çizilen metafilenin boyut ve konumunu belirleyen bir paralelkenar tanımlayan üç [`PointF`](../../pointf/) yapısından oluşan dizi. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) temsilcisi, metafile kayıtlarının gönderildiği yöntemi belirtir. |

### Ayrıca Bakınız

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [PointF](../../pointf/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, Point, EnumerateMetafileProc) {#enumeratemetafile_3}

Belirtilen [`Metafile`](../../../aspose.drawing.imaging/metafile/) içindeki kayıtları, tek tek, belirli bir noktada görüntülemek için bir geri çağırma yöntemine gönderir.

```csharp
public void EnumerateMetafile(Metafile metafile, Point destPoint, EnumerateMetafileProc callback)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| metafile | Metafile | Enumerasyon için kullanılacak [`Metafile`](../../../aspose.drawing.imaging/metafile/). |
| destPoint | Point | [`Point`](../../point/) yapısı, çizilen metafilenin sol üst köşesinin konumunu belirtir. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) temsilcisi, metafile kayıtlarının gönderildiği yöntemi belirtir. |

### Ayrıca Bakınız

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [Point](../../point/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, Point, EnumerateMetafileProc, IntPtr) {#enumeratemetafile_4}

Belirtilen [`Metafile`](../../../aspose.drawing.imaging/metafile/) içindeki kayıtları, tek tek, belirli bir noktada görüntülemek için bir geri çağırma yöntemine gönderir.

```csharp
public void EnumerateMetafile(Metafile metafile, Point destPoint, EnumerateMetafileProc callback, 
    IntPtr callbackData)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| metafile | Metafile | Enumerasyon için kullanılacak [`Metafile`](../../../aspose.drawing.imaging/metafile/). |
| destPoint | Point | [`Point`](../../point/) yapısı, çizilen metafilenin sol üst köşesinin konumunu belirtir. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) temsilcisi, metafile kayıtlarının gönderildiği yöntemi belirtir. |
| callbackData | IntPtr | Gerekli ancak göz ardı edilen dahili işaretçi. Bu parametre için Sıfır geçebilirsiniz. |

### Ayrıca Bakınız

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [Point](../../point/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, Point, EnumerateMetafileProc, IntPtr, ImageAttributes) {#enumeratemetafile_5}

Belirtilen [`Metafile`](../../../aspose.drawing.imaging/metafile/) içindeki kayıtları, tek tek, belirtilen görüntü özniteliklerini kullanarak belirli bir noktada görüntülemek için bir geri çağırma yöntemine gönderir.

```csharp
public void EnumerateMetafile(Metafile metafile, Point destPoint, EnumerateMetafileProc callback, 
    IntPtr callbackData, ImageAttributes imageAttr)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| metafile | Metafile | Enumerasyon için kullanılacak [`Metafile`](../../../aspose.drawing.imaging/metafile/). |
| destPoint | Point | [`Point`](../../point/) yapısı, çizilen metafilenin sol üst köşesinin konumunu belirtir. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) temsilcisi, metafile kayıtlarının gönderildiği yöntemi belirtir. |
| callbackData | IntPtr | Gerekli ancak göz ardı edilen dahili işaretçi. Bu parametre için Sıfır geçebilirsiniz. |
| imageAttr | ImageAttributes | Çizilen görüntü için görüntü öznitelik bilgilerini belirten [`ImageAttributes`](../../../aspose.drawing.imaging/imageattributes/). |

### Ayrıca Bakınız

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [Point](../../point/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [ImageAttributes](../../../aspose.drawing.imaging/imageattributes/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, RectangleF, EnumerateMetafileProc) {#enumeratemetafile_33}

Belirtilen [`Metafile`](../../../aspose.drawing.imaging/metafile/) içindeki kayıtları, tek tek, belirli bir dikdörtgende görüntülemek için bir geri çağırma yöntemine gönderir.

```csharp
public void EnumerateMetafile(Metafile metafile, RectangleF destRect, 
    EnumerateMetafileProc callback)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| metafile | Metafile | Enumerasyon için kullanılacak [`Metafile`](../../../aspose.drawing.imaging/metafile/). |
| destRect | RectangleF | [`RectangleF`](../../rectanglef/) yapısı, çizilen metafilenin konum ve boyutunu belirtir. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) temsilcisi, metafile kayıtlarının gönderildiği yöntemi belirtir. |

### Ayrıca Bakınız

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [RectangleF](../../rectanglef/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, RectangleF, EnumerateMetafileProc, IntPtr) {#enumeratemetafile_34}

Belirtilen [`Metafile`](../../../aspose.drawing.imaging/metafile/) içindeki kayıtları, tek tek, belirli bir dikdörtgende görüntülemek için bir geri çağırma yöntemine gönderir.

```csharp
public void EnumerateMetafile(Metafile metafile, RectangleF destRect, 
    EnumerateMetafileProc callback, IntPtr callbackData)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| metafile | Metafile | Enumerasyon için kullanılacak [`Metafile`](../../../aspose.drawing.imaging/metafile/). |
| destRect | RectangleF | [`RectangleF`](../../rectanglef/) yapısı, çizilen metafilenin konum ve boyutunu belirtir. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) temsilcisi, metafile kayıtlarının gönderildiği yöntemi belirtir. |
| callbackData | IntPtr | Gerekli ancak göz ardı edilen dahili işaretçi. Bu parametre için Sıfır geçebilirsiniz. |

### Ayrıca Bakınız

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [RectangleF](../../rectanglef/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, RectangleF, EnumerateMetafileProc, IntPtr, ImageAttributes) {#enumeratemetafile_35}

Belirtilen [`Metafile`](../../../aspose.drawing.imaging/metafile/) içindeki kayıtları, tek tek, belirtilen görüntü özniteliklerini kullanarak belirli bir dikdörtgende görüntülemek için bir geri çağırma yöntemine gönderir.

```csharp
public void EnumerateMetafile(Metafile metafile, RectangleF destRect, 
    EnumerateMetafileProc callback, IntPtr callbackData, ImageAttributes imageAttr)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| metafile | Metafile | Enumerasyon için kullanılacak [`Metafile`](../../../aspose.drawing.imaging/metafile/). |
| destRect | RectangleF | [`RectangleF`](../../rectanglef/) yapısı, çizilen metafilenin konum ve boyutunu belirtir. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) temsilcisi, metafile kayıtlarının gönderildiği yöntemi belirtir. |
| callbackData | IntPtr | Gerekli ancak göz ardı edilen dahili işaretçi. Bu parametre için Sıfır geçebilirsiniz. |
| imageAttr | ImageAttributes | Çizilen görüntü için görüntü öznitelik bilgilerini belirten [`ImageAttributes`](../../../aspose.drawing.imaging/imageattributes/). |

### Ayrıca Bakınız

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [RectangleF](../../rectanglef/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [ImageAttributes](../../../aspose.drawing.imaging/imageattributes/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, Rectangle, EnumerateMetafileProc) {#enumeratemetafile_27}

Belirtilen [`Metafile`](../../../aspose.drawing.imaging/metafile/) içindeki kayıtları, tek tek, belirli bir dikdörtgende görüntülemek için bir geri çağırma yöntemine gönderir.

```csharp
public void EnumerateMetafile(Metafile metafile, Rectangle destRect, EnumerateMetafileProc callback)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| metafile | Metafile | Enumerasyon için kullanılacak [`Metafile`](../../../aspose.drawing.imaging/metafile/). |
| destRect | Rectangle | [`Rectangle`](../../rectangle/) yapısı, çizilen metafilenin konum ve boyutunu belirtir. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) temsilcisi, metafile kayıtlarının gönderildiği yöntemi belirtir. |

### Ayrıca Bakınız

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [Rectangle](../../rectangle/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, PointF, EnumerateMetafileProc) {#enumeratemetafile_9}

Belirtilen [`Metafile`](../../../aspose.drawing.imaging/metafile/) içindeki kayıtları, tek tek, belirli bir noktada görüntülemek için bir geri çağırma yöntemine gönderir.

```csharp
public void EnumerateMetafile(Metafile metafile, PointF destPoint, EnumerateMetafileProc callback)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| metafile | Metafile | Enumerasyon için kullanılacak [`Metafile`](../../../aspose.drawing.imaging/metafile/). |
| destPoint | PointF | [`PointF`](../../pointf/) yapısı, çizilen metafilenin sol üst köşesinin konumunu belirtir. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) temsilcisi, metafile kayıtlarının gönderildiği yöntemi belirtir. |

### Ayrıca Bakınız

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [PointF](../../pointf/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, PointF[], EnumerateMetafileProc, IntPtr) {#enumeratemetafile_16}

Belirtilen [`Metafile`](../../../aspose.drawing.imaging/metafile/) içindeki kayıtları, tek tek, belirli bir paralelograma görüntülemek için bir geri çağırma yöntemine gönderir.

```csharp
public void EnumerateMetafile(Metafile metafile, PointF[] destPoints, 
    EnumerateMetafileProc callback, IntPtr callbackData)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| metafile | Metafile | Enumerasyon için kullanılacak [`Metafile`](../../../aspose.drawing.imaging/metafile/). |
| destPoints | PointF[] | Çizilen metafilenin boyut ve konumunu belirleyen bir paralelkenar tanımlayan üç [`PointF`](../../pointf/) yapısından oluşan dizi. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) temsilcisi, metafile kayıtlarının gönderildiği yöntemi belirtir. |
| callbackData | IntPtr | Gerekli ancak göz ardı edilen dahili işaretçi. Bu parametre için Sıfır geçebilirsiniz. |

### Ayrıca Bakınız

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [PointF](../../pointf/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, Point[], EnumerateMetafileProc, IntPtr) {#enumeratemetafile_22}

Belirtilen [`Metafile`](../../../aspose.drawing.imaging/metafile/) içindeki kayıtları, tek tek, belirli bir paralelograma görüntülemek için bir geri çağırma yöntemine gönderir.

```csharp
public void EnumerateMetafile(Metafile metafile, Point[] destPoints, 
    EnumerateMetafileProc callback, IntPtr callbackData)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| metafile | Metafile | Enumerasyon için kullanılacak [`Metafile`](../../../aspose.drawing.imaging/metafile/). |
| destPoints | Point[] | Çizilen metafilenin boyut ve konumunu belirleyen bir paralelkenar tanımlayan üç [`Point`](../../point/) yapısından oluşan dizi. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) temsilcisi, metafile kayıtlarının gönderildiği yöntemi belirtir. |
| callbackData | IntPtr | Gerekli ancak göz ardı edilen dahili işaretçi. Bu parametre için Sıfır geçebilirsiniz. |

### Ayrıca Bakınız

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [Point](../../point/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, Point[], EnumerateMetafileProc) {#enumeratemetafile_21}

Belirtilen [`Metafile`](../../../aspose.drawing.imaging/metafile/) içindeki kayıtları, tek tek, belirli bir paralelograma görüntülemek için bir geri çağırma yöntemine gönderir.

```csharp
public void EnumerateMetafile(Metafile metafile, Point[] destPoints, EnumerateMetafileProc callback)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| metafile | Metafile | Enumerasyon için kullanılacak [`Metafile`](../../../aspose.drawing.imaging/metafile/). |
| destPoints | Point[] | Çizilen metafilenin boyut ve konumunu belirleyen bir paralelkenar tanımlayan üç [`Point`](../../point/) yapısından oluşan dizi. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) temsilcisi, metafile kayıtlarının gönderildiği yöntemi belirtir. |

### Ayrıca Bakınız

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [Point](../../point/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, Point[], Rectangle, GraphicsUnit, EnumerateMetafileProc, IntPtr, ImageAttributes) {#enumeratemetafile_20}

Bir [`Metafile`](../../../aspose.drawing.imaging/metafile/) içindeki seçili dikdörtgenin kayıtlarını, tek tek, belirtilen görüntü özniteliklerini kullanarak belirli bir paralelograma görüntülemek için bir geri çağırma yöntemine gönderir.

```csharp
public void EnumerateMetafile(Metafile metafile, Point[] destPoints, Rectangle srcRect, 
    GraphicsUnit unit, EnumerateMetafileProc callback, IntPtr callbackData, 
    ImageAttributes imageAttr)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| metafile | Metafile | Enumerasyon için kullanılacak [`Metafile`](../../../aspose.drawing.imaging/metafile/). |
| destPoints | Point[] | Çizilen metafilenin boyut ve konumunu belirleyen bir paralelkenar tanımlayan üç [`Point`](../../point/) yapısından oluşan dizi. |
| srcRect | Rectangle | [`Rectangle`](../../rectangle/) yapısı, metafilenin sol üst köşesine göre çizilecek kısmını belirtir. |
| unit | GraphicsUnit | the[`GraphicsUnit`](../../graphicsunit/) sayımının üyesi, *srcRect* parametresiyle belirtilen dikdörtgenin içerdiği metafile bölümünü belirlemek için kullanılan ölçü birimini tanımlar. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) temsilcisi, metafile kayıtlarının gönderildiği yöntemi belirtir. |
| callbackData | IntPtr | Gerekli ancak göz ardı edilen dahili işaretçi. Bu parametre için Sıfır geçebilirsiniz. |
| imageAttr | ImageAttributes | Çizilen görüntü için görüntü öznitelik bilgilerini belirten [`ImageAttributes`](../../../aspose.drawing.imaging/imageattributes/). |

### Ayrıca Bakınız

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

Bir [`Metafile`](../../../aspose.drawing.imaging/metafile/) içindeki seçili dikdörtgenin kayıtlarını, tek tek, belirli bir paralelograma görüntülemek için bir geri çağırma yöntemine gönderir.

```csharp
public void EnumerateMetafile(Metafile metafile, Point[] destPoints, Rectangle srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback, IntPtr callbackData)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| metafile | Metafile | Enumerasyon için kullanılacak [`Metafile`](../../../aspose.drawing.imaging/metafile/). |
| destPoints | Point[] | Çizilen metafilenin boyut ve konumunu belirleyen bir paralelkenar tanımlayan üç [`Point`](../../point/) yapısından oluşan dizi. |
| srcRect | Rectangle | [`Rectangle`](../../rectangle/) yapısı, metafilenin sol üst köşesine göre çizilecek kısmını belirtir. |
| srcUnit | GraphicsUnit | the[`GraphicsUnit`](../../graphicsunit/) sayımının üyesi, *srcRect* parametresiyle belirtilen dikdörtgenin içerdiği metafile bölümünü belirlemek için kullanılan ölçü birimini tanımlar. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) temsilcisi, metafile kayıtlarının gönderildiği yöntemi belirtir. |
| callbackData | IntPtr | Gerekli ancak göz ardı edilen dahili işaretçi. Bu parametre için Sıfır geçebilirsiniz. |

### Ayrıca Bakınız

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

Bir [`Metafile`](../../../aspose.drawing.imaging/metafile/) içindeki seçili dikdörtgenin kayıtlarını, tek tek, belirli bir paralelograma görüntülemek için bir geri çağırma yöntemine gönderir.

```csharp
public void EnumerateMetafile(Metafile metafile, Point[] destPoints, Rectangle srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| metafile | Metafile | Enumerasyon için kullanılacak [`Metafile`](../../../aspose.drawing.imaging/metafile/). |
| destPoints | Point[] | Çizilen metafilenin boyut ve konumunu belirleyen bir paralelkenar tanımlayan üç [`Point`](../../point/) yapısından oluşan dizi. |
| srcRect | Rectangle | [`Rectangle`](../../rectangle/) yapısı, metafilenin sol üst köşesine göre çizilecek kısmını belirtir. |
| srcUnit | GraphicsUnit | the[`GraphicsUnit`](../../graphicsunit/) sayımının üyesi, *srcRect* parametresiyle belirtilen dikdörtgenin içerdiği metafile bölümünü belirlemek için kullanılan ölçü birimini tanımlar. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) temsilcisi, metafile kayıtlarının gönderildiği yöntemi belirtir. |

### Ayrıca Bakınız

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

Bir [`Metafile`](../../../aspose.drawing.imaging/metafile/) içindeki seçili dikdörtgenin kayıtlarını, tek tek, belirtilen görüntü özniteliklerini kullanarak belirli bir paralelograma görüntülemek için bir geri çağırma yöntemine gönderir.

```csharp
public void EnumerateMetafile(Metafile metafile, PointF[] destPoints, RectangleF srcRect, 
    GraphicsUnit unit, EnumerateMetafileProc callback, IntPtr callbackData, 
    ImageAttributes imageAttr)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| metafile | Metafile | Enumerasyon için kullanılacak [`Metafile`](../../../aspose.drawing.imaging/metafile/). |
| destPoints | PointF[] | Çizilen metafilenin boyut ve konumunu belirleyen bir paralelkenar tanımlayan üç [`PointF`](../../pointf/) yapısından oluşan dizi. |
| srcRect | RectangleF | [`RectangleF`](../../rectanglef/) yapısı, metafilenin sol üst köşesine göre çizilecek kısmını belirtir. |
| unit | GraphicsUnit | the[`GraphicsUnit`](../../graphicsunit/) sayımının üyesi, *srcRect* parametresiyle belirtilen dikdörtgenin içerdiği metafile bölümünü belirlemek için kullanılan ölçü birimini tanımlar. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) temsilcisi, metafile kayıtlarının gönderildiği yöntemi belirtir. |
| callbackData | IntPtr | Gerekli ancak göz ardı edilen dahili işaretçi. Bu parametre için Sıfır geçebilirsiniz. |
| imageAttr | ImageAttributes | Çizilen görüntü için görüntü öznitelik bilgilerini belirten [`ImageAttributes`](../../../aspose.drawing.imaging/imageattributes/). |

### Ayrıca Bakınız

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

Bir [`Metafile`](../../../aspose.drawing.imaging/metafile/) içindeki seçili dikdörtgenin kayıtlarını, tek tek, belirli bir paralelograma görüntülemek için bir geri çağırma yöntemine gönderir.

```csharp
public void EnumerateMetafile(Metafile metafile, PointF[] destPoints, RectangleF srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback, IntPtr callbackData)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| metafile | Metafile | Enumerasyon için kullanılacak [`Metafile`](../../../aspose.drawing.imaging/metafile/). |
| destPoints | PointF[] | Çizilen metafilenin boyut ve konumunu belirleyen bir paralelkenar tanımlayan üç [`PointF`](../../pointf/) yapısından oluşan dizi. |
| srcRect | RectangleF | [`RectangleF`](../../rectanglef/) yapısı, metafilenin sol üst köşesine göre çizilecek kısmını belirtir. |
| srcUnit | GraphicsUnit | the[`GraphicsUnit`](../../graphicsunit/) sayımının üyesi, *srcRect* parametresiyle belirtilen dikdörtgenin içerdiği metafile bölümünü belirlemek için kullanılan ölçü birimini tanımlar. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) temsilcisi, metafile kayıtlarının gönderildiği yöntemi belirtir. |
| callbackData | IntPtr | Gerekli ancak göz ardı edilen dahili işaretçi. Bu parametre için Sıfır geçebilirsiniz. |

### Ayrıca Bakınız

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

Bir S[`Metafile`](../../../aspose.drawing.imaging/metafile/) içindeki seçili dikdörtgenin kayıtlarını, tek tek, belirli bir paralelograma görüntülemek için bir geri çağırma yöntemine gönderir.

```csharp
public void EnumerateMetafile(Metafile metafile, PointF[] destPoints, RectangleF srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| metafile | Metafile | Enumerasyon için kullanılacak [`Metafile`](../../../aspose.drawing.imaging/metafile/). |
| destPoints | PointF[] | Çizilen metafilenin boyut ve konumunu belirleyen bir paralelkenar tanımlayan üç [`PointF`](../../pointf/) yapısından oluşan dizi. |
| srcRect | RectangleF | [`RectangleF`](../../rectanglef/) yapısı, metafilenin sol üst köşesine göre çizilecek kısmını belirtir. |
| srcUnit | GraphicsUnit | the[`GraphicsUnit`](../../graphicsunit/) sayımının üyesi, *srcRect* parametresiyle belirtilen dikdörtgenin içerdiği metafile bölümünü belirlemek için kullanılan ölçü birimini tanımlar. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) temsilcisi, metafile kayıtlarının gönderildiği yöntemi belirtir. |

### Ayrıca Bakınız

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

Bir [`Metafile`](../../../aspose.drawing.imaging/metafile/) içindeki seçili dikdörtgenin kayıtlarını, tek tek, belirtilen görüntü özniteliklerini kullanarak belirli bir dikdörtgende görüntülemek için bir geri çağırma yöntemine gönderir.

```csharp
public void EnumerateMetafile(Metafile metafile, Rectangle destRect, Rectangle srcRect, 
    GraphicsUnit unit, EnumerateMetafileProc callback, IntPtr callbackData, 
    ImageAttributes imageAttr)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| metafile | Metafile | Enumerasyon için kullanılacak [`Metafile`](../../../aspose.drawing.imaging/metafile/). |
| destRect | Rectangle | [`Rectangle`](../../rectangle/) yapısı, çizilen metafilenin konum ve boyutunu belirtir. |
| srcRect | Rectangle | [`Rectangle`](../../rectangle/) yapısı, metafilenin sol üst köşesine göre çizilecek kısmını belirtir. |
| unit | GraphicsUnit | the[`GraphicsUnit`](../../graphicsunit/) sayımının üyesi, *srcRect* parametresiyle belirtilen dikdörtgenin içerdiği metafile bölümünü belirlemek için kullanılan ölçü birimini tanımlar. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) temsilcisi, metafile kayıtlarının gönderildiği yöntemi belirtir. |
| callbackData | IntPtr | Gerekli ancak göz ardı edilen dahili işaretçi. Bu parametre için Sıfır geçebilirsiniz. |
| imageAttr | ImageAttributes | Çizilen görüntü için görüntü öznitelik bilgilerini belirten [`ImageAttributes`](../../../aspose.drawing.imaging/imageattributes/). |

### Ayrıca Bakınız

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

Bir [`Metafile`](../../../aspose.drawing.imaging/metafile/) içindeki seçili dikdörtgenin kayıtlarını, tek tek, belirli bir dikdörtgende görüntülemek için bir geri çağırma yöntemine gönderir.

```csharp
public void EnumerateMetafile(Metafile metafile, Rectangle destRect, Rectangle srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback, IntPtr callbackData)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| metafile | Metafile | Enumerasyon için kullanılacak [`Metafile`](../../../aspose.drawing.imaging/metafile/). |
| destRect | Rectangle | [`Rectangle`](../../rectangle/) yapısı, çizilen metafilenin konum ve boyutunu belirtir. |
| srcRect | Rectangle | [`Rectangle`](../../rectangle/) yapısı, metafilenin sol üst köşesine göre çizilecek kısmını belirtir. |
| srcUnit | GraphicsUnit | the[`GraphicsUnit`](../../graphicsunit/) sayımının üyesi, *srcRect* parametresiyle belirtilen dikdörtgenin içerdiği metafile bölümünü belirlemek için kullanılan ölçü birimini tanımlar. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) temsilcisi, metafile kayıtlarının gönderildiği yöntemi belirtir. |
| callbackData | IntPtr | Gerekli ancak göz ardı edilen dahili işaretçi. Bu parametre için Sıfır geçebilirsiniz. |

### Ayrıca Bakınız

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [Rectangle](../../rectangle/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, Rectangle, Rectangle, GraphicsUnit, EnumerateMetafileProc) {#enumeratemetafile_24}

Bir [`Metafile`](../../../aspose.drawing.imaging/metafile/) içindeki seçili dikdörtgenin kayıtlarını, tek tek, belirli bir dikdörtgende görüntülemek için bir geri çağırma yöntemine gönderir.

```csharp
public void EnumerateMetafile(Metafile metafile, Rectangle destRect, Rectangle srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| metafile | Metafile | Enumerasyon için kullanılacak [`Metafile`](../../../aspose.drawing.imaging/metafile/). |
| destRect | Rectangle | [`Rectangle`](../../rectangle/) yapısı, çizilen metafilenin konum ve boyutunu belirtir. |
| srcRect | Rectangle | [`Rectangle`](../../rectangle/) yapısı, metafilenin sol üst köşesine göre çizilecek kısmını belirtir. |
| srcUnit | GraphicsUnit | the[`GraphicsUnit`](../../graphicsunit/) sayımının üyesi, *srcRect* parametresiyle belirtilen dikdörtgenin içerdiği metafile bölümünü belirlemek için kullanılan ölçü birimini tanımlar. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) temsilcisi, metafile kayıtlarının gönderildiği yöntemi belirtir. |

### Ayrıca Bakınız

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [Rectangle](../../rectangle/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, PointF[], EnumerateMetafileProc, IntPtr, ImageAttributes) {#enumeratemetafile_17}

Belirtilen [`Metafile`](../../../aspose.drawing.imaging/metafile/) içindeki kayıtları, tek tek, belirtilen görüntü özniteliklerini kullanarak belirli bir paralelograma görüntülemek için bir geri çağırma yöntemine gönderir.

```csharp
public void EnumerateMetafile(Metafile metafile, PointF[] destPoints, 
    EnumerateMetafileProc callback, IntPtr callbackData, ImageAttributes imageAttr)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| metafile | Metafile | Enumerasyon için kullanılacak [`Metafile`](../../../aspose.drawing.imaging/metafile/). |
| destPoints | PointF[] | Çizilen metafilenin boyut ve konumunu belirleyen bir paralelkenar tanımlayan üç [`PointF`](../../pointf/) yapısından oluşan dizi. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) temsilcisi, metafile kayıtlarının gönderildiği yöntemi belirtir. |
| callbackData | IntPtr | Gerekli ancak göz ardı edilen dahili işaretçi. Bu parametre için Sıfır geçebilirsiniz. |
| imageAttr | ImageAttributes | Çizilen görüntü için görüntü öznitelik bilgilerini belirten [`ImageAttributes`](../../../aspose.drawing.imaging/imageattributes/). |

### Ayrıca Bakınız

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [PointF](../../pointf/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [ImageAttributes](../../../aspose.drawing.imaging/imageattributes/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, RectangleF, RectangleF, GraphicsUnit, EnumerateMetafileProc, IntPtr, ImageAttributes) {#enumeratemetafile_32}

Bir [`Metafile`](../../../aspose.drawing.imaging/metafile/) içindeki seçili dikdörtgenin kayıtlarını, tek tek, belirtilen görüntü özniteliklerini kullanarak belirli bir dikdörtgende görüntülemek için bir geri çağırma yöntemine gönderir.

```csharp
public void EnumerateMetafile(Metafile metafile, RectangleF destRect, RectangleF srcRect, 
    GraphicsUnit unit, EnumerateMetafileProc callback, IntPtr callbackData, 
    ImageAttributes imageAttr)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| metafile | Metafile | Enumerasyon için kullanılacak [`Metafile`](../../../aspose.drawing.imaging/metafile/). |
| destRect | RectangleF | [`RectangleF`](../../rectanglef/) yapısı, çizilen metafilenin konum ve boyutunu belirtir. |
| srcRect | RectangleF | [`RectangleF`](../../rectanglef/) yapısı, metafilenin sol üst köşesine göre çizilecek kısmını belirtir. |
| unit | GraphicsUnit | the[`GraphicsUnit`](../../graphicsunit/) sayımının üyesi, *srcRect* parametresiyle belirtilen dikdörtgenin içerdiği metafile bölümünü belirlemek için kullanılan ölçü birimini tanımlar. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) temsilcisi, metafile kayıtlarının gönderildiği yöntemi belirtir. |
| callbackData | IntPtr | Gerekli ancak göz ardı edilen dahili işaretçi. Bu parametre için Sıfır geçebilirsiniz. |
| imageAttr | ImageAttributes | Çizilen görüntü için görüntü öznitelik bilgilerini belirten [`ImageAttributes`](../../../aspose.drawing.imaging/imageattributes/). |

### Ayrıca Bakınız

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

Bir [`Metafile`](../../../aspose.drawing.imaging/metafile/) içindeki seçili dikdörtgenin kayıtlarını, tek tek, belirli bir dikdörtgende görüntülemek için bir geri çağırma yöntemine gönderir.

```csharp
public void EnumerateMetafile(Metafile metafile, RectangleF destRect, RectangleF srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| metafile | Metafile | Enumerasyon için kullanılacak [`Metafile`](../../../aspose.drawing.imaging/metafile/). |
| destRect | RectangleF | [`RectangleF`](../../rectanglef/) yapısı, çizilen metafilenin konum ve boyutunu belirtir. |
| srcRect | RectangleF | [`RectangleF`](../../rectanglef/) yapısı, metafilenin sol üst köşesine göre çizilecek kısmını belirtir. |
| srcUnit | GraphicsUnit | the[`GraphicsUnit`](../../graphicsunit/) sayımının üyesi, *srcRect* parametresiyle belirtilen dikdörtgenin içerdiği metafile bölümünü belirlemek için kullanılan ölçü birimini tanımlar. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) temsilcisi, metafile kayıtlarının gönderildiği yöntemi belirtir. |

### Ayrıca Bakınız

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [RectangleF](../../rectanglef/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, Point, Rectangle, GraphicsUnit, EnumerateMetafileProc, IntPtr, ImageAttributes) {#enumeratemetafile_2}

Bir [`Metafile`](../../../aspose.drawing.imaging/metafile/) içindeki seçili dikdörtgenin kayıtlarını, tek tek, belirtilen görüntü özniteliklerini kullanarak belirli bir noktada görüntülemek için bir geri çağırma yöntemine gönderir.

```csharp
public void EnumerateMetafile(Metafile metafile, Point destPoint, Rectangle srcRect, 
    GraphicsUnit unit, EnumerateMetafileProc callback, IntPtr callbackData, 
    ImageAttributes imageAttr)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| metafile | Metafile | Enumerasyon için kullanılacak [`Metafile`](../../../aspose.drawing.imaging/metafile/). |
| destPoint | Point | [`Point`](../../point/) yapısı, çizilen metafilenin sol üst köşesinin konumunu belirtir. |
| srcRect | Rectangle | [`Rectangle`](../../rectangle/) yapısı, metafilenin sol üst köşesine göre çizilecek kısmını belirtir. |
| unit | GraphicsUnit | the[`GraphicsUnit`](../../graphicsunit/) sayımının üyesi, *srcRect* parametresiyle belirtilen dikdörtgenin içerdiği metafile bölümünü belirlemek için kullanılan ölçü birimini tanımlar. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) temsilcisi, metafile kayıtlarının gönderildiği yöntemi belirtir. |
| callbackData | IntPtr | Gerekli ancak göz ardı edilen dahili işaretçi. Bu parametre için Sıfır geçebilirsiniz. |
| imageAttr | ImageAttributes | Çizilen görüntü için görüntü öznitelik bilgilerini belirten [`ImageAttributes`](../../../aspose.drawing.imaging/imageattributes/). |

### Ayrıca Bakınız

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

Bir [`Metafile`](../../../aspose.drawing.imaging/metafile/) içindeki seçili dikdörtgenin kayıtlarını, tek tek, belirli bir noktada görüntülemek için bir geri çağırma yöntemine gönderir.

```csharp
public void EnumerateMetafile(Metafile metafile, Point destPoint, Rectangle srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback, IntPtr callbackData)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| metafile | Metafile | Enumerasyon için kullanılacak [`Metafile`](../../../aspose.drawing.imaging/metafile/). |
| destPoint | Point | [`Point`](../../point/) yapısı, çizilen metafilenin sol üst köşesinin konumunu belirtir. |
| srcRect | Rectangle | [`Rectangle`](../../rectangle/) yapısı, metafilenin sol üst köşesine göre çizilecek kısmını belirtir. |
| srcUnit | GraphicsUnit | the[`GraphicsUnit`](../../graphicsunit/) sayımının üyesi, *srcRect* parametresiyle belirtilen dikdörtgenin içerdiği metafile bölümünü belirlemek için kullanılan ölçü birimini tanımlar. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) temsilcisi, metafile kayıtlarının gönderildiği yöntemi belirtir. |
| callbackData | IntPtr | Gerekli ancak göz ardı edilen dahili işaretçi. Bu parametre için Sıfır geçebilirsiniz. |

### Ayrıca Bakınız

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

Bir [`Metafile`](../../../aspose.drawing.imaging/metafile/) içindeki seçili dikdörtgenin kayıtlarını, tek tek, belirli bir noktada görüntülemek için bir geri çağırma yöntemine gönderir.

```csharp
public void EnumerateMetafile(Metafile metafile, Point destPoint, Rectangle srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| metafile | Metafile | Enumerasyon için kullanılacak [`Metafile`](../../../aspose.drawing.imaging/metafile/). |
| destPoint | Point | [`Point`](../../point/) yapısı, çizilen metafilenin sol üst köşesinin konumunu belirtir. |
| srcRect | Rectangle | [`Rectangle`](../../rectangle/) yapısı, metafilenin sol üst köşesine göre çizilecek kısmını belirtir. |
| srcUnit | GraphicsUnit | the[`GraphicsUnit`](../../graphicsunit/) sayımının üyesi, *srcRect* parametresiyle belirtilen dikdörtgenin içerdiği metafile bölümünü belirlemek için kullanılan ölçü birimini tanımlar. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) temsilcisi, metafile kayıtlarının gönderildiği yöntemi belirtir. |

### Ayrıca Bakınız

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

Belirtilen [`Metafile`](../../../aspose.drawing.imaging/metafile/) içindeki kayıtları, tek tek, belirli bir dikdörtgende görüntülemek için bir geri çağırma yöntemine gönderir.

```csharp
public void EnumerateMetafile(Metafile metafile, Rectangle destRect, 
    EnumerateMetafileProc callback, IntPtr callbackData)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| metafile | Metafile | Enumerasyon için kullanılacak [`Metafile`](../../../aspose.drawing.imaging/metafile/). |
| destRect | Rectangle | [`RectangleF`](../../rectanglef/) yapısı, çizilen metafilenin konum ve boyutunu belirtir. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) temsilcisi, metafile kayıtlarının gönderildiği yöntemi belirtir. |
| callbackData | IntPtr | Gerekli ancak göz ardı edilen dahili işaretçi. Bu parametre için Sıfır geçebilirsiniz. |

### Ayrıca Bakınız

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [Rectangle](../../rectangle/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, PointF, RectangleF, GraphicsUnit, EnumerateMetafileProc, IntPtr, ImageAttributes) {#enumeratemetafile_8}

Bir [`Metafile`](../../../aspose.drawing.imaging/metafile/) içindeki seçili dikdörtgenin kayıtlarını, tek tek, belirtilen görüntü özniteliklerini kullanarak belirli bir noktada görüntülemek için bir geri çağırma yöntemine gönderir.

```csharp
public void EnumerateMetafile(Metafile metafile, PointF destPoint, RectangleF srcRect, 
    GraphicsUnit unit, EnumerateMetafileProc callback, IntPtr callbackData, 
    ImageAttributes imageAttr)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| metafile | Metafile | Enumerasyon için kullanılacak [`Metafile`](../../../aspose.drawing.imaging/metafile/). |
| destPoint | PointF | [`PointF`](../../pointf/) yapısı, çizilen metafilenin sol üst köşesinin konumunu belirtir. |
| srcRect | RectangleF | [`RectangleF`](../../rectanglef/) yapısı, metafilenin sol üst köşesine göre çizilecek kısmını belirtir. |
| unit | GraphicsUnit | the[`GraphicsUnit`](../../graphicsunit/) sayımının üyesi, *srcRect* parametresiyle belirtilen dikdörtgenin içerdiği metafile bölümünü belirlemek için kullanılan ölçü birimini tanımlar. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) temsilcisi, metafile kayıtlarının gönderildiği yöntemi belirtir. |
| callbackData | IntPtr | Gerekli ancak göz ardı edilen dahili işaretçi. Bu parametre için Sıfır geçebilirsiniz. |
| imageAttr | ImageAttributes | Çizilen görüntü için görüntü öznitelik bilgilerini belirten [`ImageAttributes`](../../../aspose.drawing.imaging/imageattributes/). |

### Ayrıca Bakınız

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

Bir [`Metafile`](../../../aspose.drawing.imaging/metafile/) içindeki seçili dikdörtgenin kayıtlarını, tek tek, belirli bir noktada görüntülemek için bir geri çağırma yöntemine gönderir.

```csharp
public void EnumerateMetafile(Metafile metafile, PointF destPoint, RectangleF srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback, IntPtr callbackData)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| metafile | Metafile | Enumerasyon için kullanılacak [`Metafile`](../../../aspose.drawing.imaging/metafile/). |
| destPoint | PointF | [`PointF`](../../pointf/) yapısı, çizilen metafilenin sol üst köşesinin konumunu belirtir. |
| srcRect | RectangleF | [`RectangleF`](../../rectanglef/) yapısı, metafilenin sol üst köşesine göre çizilecek kısmını belirtir. |
| srcUnit | GraphicsUnit | the[`GraphicsUnit`](../../graphicsunit/) sayımının üyesi, *srcRect* parametresiyle belirtilen dikdörtgenin içerdiği metafile bölümünü belirlemek için kullanılan ölçü birimini tanımlar. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) temsilcisi, metafile kayıtlarının gönderildiği yöntemi belirtir. |
| callbackData | IntPtr | Gerekli ancak göz ardı edilen dahili işaretçi. Bu parametre için Sıfır geçebilirsiniz. |

### Ayrıca Bakınız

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

Bir [`Metafile`](../../../aspose.drawing.imaging/metafile/) içindeki seçili dikdörtgenin kayıtlarını, tek tek, belirli bir noktada görüntülemek için bir geri çağırma yöntemine gönderir.

```csharp
public void EnumerateMetafile(Metafile metafile, PointF destPoint, RectangleF srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| metafile | Metafile | Enumerasyon için kullanılacak [`Metafile`](../../../aspose.drawing.imaging/metafile/). |
| destPoint | PointF | [`PointF`](../../pointf/) yapısı, çizilen metafilenin sol üst köşesinin konumunu belirtir. |
| srcRect | RectangleF | Metafilenin, sol üst köşesine göre çizilecek kısmını belirten System.Drawing.RectangleF yapısı. |
| srcUnit | GraphicsUnit | the[`GraphicsUnit`](../../graphicsunit/) sayımının üyesi, *srcRect* parametresiyle belirtilen dikdörtgenin içerdiği metafile bölümünü belirlemek için kullanılan ölçü birimini tanımlar. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) temsilcisi, metafile kayıtlarının gönderildiği yöntemi belirtir. |

### Ayrıca Bakınız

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

Belirtilen [`Metafile`](../../../aspose.drawing.imaging/metafile/) içindeki kayıtları, tek tek, belirtilen görüntü özniteliklerini kullanarak belirli bir paralelograma görüntülemek için bir geri çağırma yöntemine gönderir.

```csharp
public void EnumerateMetafile(Metafile metafile, Point[] destPoints, 
    EnumerateMetafileProc callback, IntPtr callbackData, ImageAttributes imageAttr)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| metafile | Metafile | Enumerasyon için kullanılacak [`Metafile`](../../../aspose.drawing.imaging/metafile/). |
| destPoints | Point[] | Çizilen metafilenin boyut ve konumunu belirleyen bir paralelkenar tanımlayan üç [`Point`](../../point/) yapısından oluşan dizi. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) temsilcisi, metafile kayıtlarının gönderildiği yöntemi belirtir. |
| callbackData | IntPtr | Gerekli ancak göz ardı edilen dahili işaretçi. Bu parametre için Sıfır geçebilirsiniz. |
| imageAttr | ImageAttributes | Çizilen görüntü için görüntü öznitelik bilgilerini belirten [`ImageAttributes`](../../../aspose.drawing.imaging/imageattributes/). |

### Ayrıca Bakınız

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [Point](../../point/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [ImageAttributes](../../../aspose.drawing.imaging/imageattributes/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, RectangleF, RectangleF, GraphicsUnit, EnumerateMetafileProc, IntPtr) {#enumeratemetafile_31}

Bir [`Metafile`](../../../aspose.drawing.imaging/metafile/) içindeki seçili dikdörtgenin kayıtlarını, tek tek, belirli bir dikdörtgende görüntülemek için bir geri çağırma yöntemine gönderir.

```csharp
public void EnumerateMetafile(Metafile metafile, RectangleF destRect, RectangleF srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback, IntPtr callbackData)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| metafile | Metafile | Enumerasyon için kullanılacak [`Metafile`](../../../aspose.drawing.imaging/metafile/). |
| destRect | RectangleF | [`RectangleF`](../../rectanglef/) yapısı, çizilen metafilenin konum ve boyutunu belirtir. |
| srcRect | RectangleF | [`RectangleF`](../../rectanglef/) yapısı, metafilenin sol üst köşesine göre çizilecek kısmını belirtir. |
| srcUnit | GraphicsUnit | Member of the [`GraphicsUnit`](../../graphicsunit/) enumeration that specifies the unit of measure used to determine the portion of the metafile that the rectangle specified by the *srcRect* parameter contains. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) temsilcisi, metafile kayıtlarının gönderildiği yöntemi belirtir. |
| callbackData | IntPtr | Gerekli ancak göz ardı edilen dahili işaretçi. Bu parametre için Sıfır geçebilirsiniz. |

### Ayrıca Bakınız

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [RectangleF](../../rectanglef/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, Rectangle, EnumerateMetafileProc, IntPtr, ImageAttributes) {#enumeratemetafile_29}

Belirtilen [`Metafile`](../../../aspose.drawing.imaging/metafile/) içindeki kayıtları, tek tek, belirtilen görüntü özniteliklerini kullanarak belirli bir dikdörtgende görüntülemek için bir geri çağırma yöntemine gönderir.

```csharp
public void EnumerateMetafile(Metafile metafile, Rectangle destRect, 
    EnumerateMetafileProc callback, IntPtr callbackData, ImageAttributes imageAttr)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| metafile | Metafile | Enumerasyon için kullanılacak [`Metafile`](../../../aspose.drawing.imaging/metafile/). |
| destRect | Rectangle | [`Rectangle`](../../rectangle/) yapısı, çizilen metafilenin konum ve boyutunu belirtir. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) temsilcisi, metafile kayıtlarının gönderildiği yöntemi belirtir. |
| callbackData | IntPtr | Gerekli ancak göz ardı edilen dahili işaretçi. Bu parametre için Sıfır geçebilirsiniz. |
| imageAttr | ImageAttributes | Çizilen görüntü için görüntü öznitelik bilgilerini belirten [`ImageAttributes`](../../../aspose.drawing.imaging/imageattributes/). |

### Ayrıca Bakınız

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [Rectangle](../../rectangle/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [ImageAttributes](../../../aspose.drawing.imaging/imageattributes/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)


