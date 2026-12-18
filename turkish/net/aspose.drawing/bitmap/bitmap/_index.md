---
title: "Bitmap.Bitmap"
second_title: "Aspose.Drawing .NET API Referansı"
description: "Bitmap yapıcı. Belirtilen boyutla Bitmap sınıfının yeni bir örneğini başlatır."
type: docs
weight: 10
url: /tr/net/aspose.drawing/bitmap/bitmap/
---
## Bitmap(int, int) {#constructor_3}

Belirtilen boyutla [`Bitmap`](../) sınıfının yeni bir örneğini başlatır.

```csharp
public Bitmap(int width, int height)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| genişlik | Int32 | Yeni Bitmap'in piksel cinsinden genişliği. |
| yükseklik | Int32 | Yeni Bitmap'in piksel cinsinden yüksekliği. |

## Açıklamalar

Şu anda desteklenen tek iç bitmap formatı, `PixelFormat.Format32bppPArgb` ile eşdeğerdir.

### Ayrıca Bakınız

* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Bitmap(string) {#constructor_8}

Belirtilen dosyadan [`Bitmap`](../) sınıfının yeni bir örneğini başlatır.

```csharp
public Bitmap(string filename)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| filename | String | Bitmap dosyasının adı. |

### Ayrıca Bakınız

* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Bitmap(string, bool) {#constructor_9}

Belirtilen dosyadan [`Bitmap`](../) sınıfının yeni bir örneğini başlatır.

```csharp
public Bitmap(string filename, bool useIcm)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| filename | String | Bitmap dosyasının adı. |
| useIcm | Boolean | Bu Bitmap için renk düzeltmesi kullanılacaksa true; aksi takdirde false. |

### Ayrıca Bakınız

* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Bitmap(Stream) {#constructor_6}

Belirtilen veri akışından [`Bitmap`](../) sınıfının yeni bir örneğini başlatır.

```csharp
public Bitmap(Stream stream)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| stream | Stream | Görüntüyü yüklemek için kullanılan veri akışı. |

### Ayrıca Bakınız

* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Bitmap(Stream, bool) {#constructor_7}

Belirtilen veri akışından [`Bitmap`](../) sınıfının yeni bir örneğini başlatır.

```csharp
public Bitmap(Stream stream, bool useIcm)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| stream | Stream | Görüntüyü yüklemek için kullanılan veri akışı. |
| useIcm | Boolean | `true` bu Bitmap için renk düzeltmesi kullanılacaksa; aksi takdirde `false`. |

### Ayrıca Bakınız

* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Bitmap(int, int, PixelFormat) {#constructor_4}

Belirtilen boyut ve format ile [`Bitmap`](../) sınıfının yeni bir örneğini başlatır.

```csharp
public Bitmap(int width, int height, PixelFormat format)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| genişlik | Int32 | Yeni Bitmap'in piksel cinsinden genişliği. |
| yükseklik | Int32 | Yeni Bitmap'in piksel cinsinden yüksekliği. |
| biçim | PixelFormat | Yeni Bitmap için PixelFormat numaralandırması. |

### Ayrıca Bakınız

* enum [PixelFormat](../../../aspose.drawing.imaging/pixelformat/)
* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Bitmap(int, int, int, PixelFormat, int[]) {#constructor_5}

Belirtilen boyut ve piksel verisi ile [`Bitmap`](../) sınıfının yeni bir örneğini başlatır.

```csharp
public Bitmap(int width, int height, int stride, PixelFormat format, int[] data)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| genişlik | Int32 | Yeni Bitmap'in piksel cinsinden genişliği. |
| yükseklik | Int32 | Yeni Bitmap'in piksel cinsinden yüksekliği. |
| stride | Int32 | Bir tarama satırının başlangıcı ile bir sonraki satır arasındaki bayt ofseti, dörtün katı olmalıdır. |
| biçim | PixelFormat | Yeni Bitmap için PixelFormat numaralandırması. |
| data | Int32[] | Piksel verisi. |

### Ayrıca Bakınız

* enum [PixelFormat](../../../aspose.drawing.imaging/pixelformat/)
* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Bitmap(Image) {#constructor}

Belirtilen mevcut görüntüden [`Bitmap`](../) sınıfının yeni bir örneğini başlatır.

```csharp
public Bitmap(Image original)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| original | Image | Yeni Bitmap'in oluşturulacağı Image. |

### Ayrıca Bakınız

* class [Image](../../image/)
* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Bitmap(Image, Size) {#constructor_1}

Belirtilen mevcut görüntüden, belirtilen boyuta ölçeklendirilmiş şekilde [`Bitmap`](../) sınıfının yeni bir örneğini başlatır.

```csharp
public Bitmap(Image original, Size newSize)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| original | Image | Yeni Bitmap'in oluşturulacağı Image |
| newSize | Boyut | Yeni Bitmap'in boyutunu temsil eden Size yapısı. |

### Ayrıca Bakınız

* class [Image](../../image/)
* struct [Size](../../size/)
* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Bitmap(Image, int, int) {#constructor_2}

Belirtilen mevcut görüntüden, belirtilen boyuta ölçeklendirilmiş şekilde [`Bitmap`](../) sınıfının yeni bir örneğini başlatır.

```csharp
public Bitmap(Image original, int width, int height)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| original | Image | Yeni Bitmap'in oluşturulacağı Image. |
| genişlik | Int32 | Yeni Bitmap'in piksel cinsinden genişliği. |
| yükseklik | Int32 | Yeni Bitmap'in piksel cinsinden yüksekliği. |

### Ayrıca Bakınız

* class [Image](../../image/)
* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)


