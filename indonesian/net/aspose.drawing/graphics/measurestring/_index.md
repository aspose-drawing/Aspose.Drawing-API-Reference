---
title: "Graphics.MeasureString"
second_title: "Referensi API Aspose.Drawing untuk .NET"
description: "Metode Graphics. Mengukur string yang ditentukan saat digambar dengan Font yang ditentukan."
type: docs
weight: 620
url: /id/net/aspose.drawing/graphics/measurestring/
---
## MeasureString(string, Font) {#measurestring}

Mengukur string yang ditentukan ketika digambar dengan Font yang ditentukan.

```csharp
public SizeF MeasureString(string text, Font font)
```

| Parameter | Tipe | Description |
| --- | --- | --- |
| text | String | String yang akan diukur. |
| font | Font | Font yang menentukan format teks dari string. |

### Nilai Kembalian

Metode ini mengembalikan struktur SizeF yang mewakili ukuran, dalam satuan yang ditentukan oleh properti PageUnit, dari string yang ditentukan oleh parameter *text* saat digambar dengan parameter *font*.

### Lihat Juga

* struct [SizeF](../../sizef/)
* class [Font](../../font/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## MeasureString(string, Font, SizeF) {#measurestring_2}

Mengukur string yang ditentukan ketika digambar dengan Font yang ditentukan.

```csharp
public SizeF MeasureString(string text, Font font, SizeF layoutArea)
```

| Parameter | Tipe | Description |
| --- | --- | --- |
| text | String | String yang akan diukur. |
| font | Font | Font yang menentukan format teks dari string. |
| layoutArea | SizeF | Struktur SizeF yang menentukan area tata letak maksimum untuk teks. |

### Nilai Kembalian

Metode ini mengembalikan struktur SizeF yang mewakili ukuran, dalam satuan yang ditentukan oleh properti PageUnit, dari string yang ditentukan oleh parameter *text* saat digambar dengan parameter *font*.

### Lihat Juga

* struct [SizeF](../../sizef/)
* class [Font](../../font/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## MeasureString(string, Font, int) {#measurestring_5}

Mengukur string yang ditentukan ketika digambar dengan Font yang ditentukan.

```csharp
public SizeF MeasureString(string text, Font font, int width)
```

| Parameter | Tipe | Description |
| --- | --- | --- |
| text | String | String yang akan diukur. |
| font | Font | Font yang menentukan format teks dari string. |
| lebar | Int32 | Lebar maksimum string dalam piksel. |

### Nilai Kembalian

Metode ini mengembalikan struktur SizeF yang mewakili ukuran, dalam satuan yang ditentukan oleh properti PageUnit, dari string yang ditentukan oleh parameter *text* saat digambar dengan parameter *font*.

### Lihat Juga

* struct [SizeF](../../sizef/)
* class [Font](../../font/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## MeasureString(string, Font, PointF, StringFormat) {#measurestring_1}

Mengukur string yang ditentukan ketika digambar dengan Font yang ditentukan dan diformat dengan StringFormat yang ditentukan.

```csharp
public SizeF MeasureString(string text, Font font, PointF origin, StringFormat stringFormat)
```

| Parameter | Tipe | Description |
| --- | --- | --- |
| text | String | String yang akan diukur. |
| font | Font | Font menentukan format teks dari string. |
| origin | PointF | Struktur PointF yang mewakili sudut kiri atas dari string. |
| stringFormat | StringFormat | StringFormat yang mewakili informasi pemformatan, seperti spasi baris, untuk string. |

### Nilai Kembalian

Metode ini mengembalikan struktur SizeF yang mewakili ukuran, dalam satuan yang ditentukan oleh properti PageUnit, dari string yang ditentukan oleh parameter *text* sebagaimana digambar dengan parameter *font* dan parameter *stringFormat*.

### Lihat Juga

* struct [SizeF](../../sizef/)
* class [Font](../../font/)
* struct [PointF](../../pointf/)
* class [StringFormat](../../stringformat/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## MeasureString(string, Font, int, StringFormat) {#measurestring_6}

Mengukur string yang ditentukan ketika digambar dengan Font yang ditentukan dan diformat dengan StringFormat yang ditentukan.

```csharp
public SizeF MeasureString(string text, Font font, int width, StringFormat format)
```

| Parameter | Tipe | Description |
| --- | --- | --- |
| text | String | String yang akan diukur. |
| font | Font | Font yang menentukan format teks dari string. |
| lebar | Int32 | Lebar maksimum string. |
| format | StringFormat | StringFormat yang mewakili informasi pemformatan, seperti spasi baris, untuk string. |

### Nilai Kembalian

Metode ini mengembalikan struktur SizeF yang mewakili ukuran, dalam satuan yang ditentukan oleh properti PageUnit, dari string yang ditentukan dalam parameter *text* sebagaimana digambar dengan parameter *font* dan parameter *format*.

### Lihat Juga

* struct [SizeF](../../sizef/)
* class [Font](../../font/)
* class [StringFormat](../../stringformat/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## MeasureString(string, Font, SizeF, StringFormat) {#measurestring_3}

Mengukur string yang ditentukan ketika digambar dengan Font yang ditentukan dan diformat dengan StringFormat yang ditentukan.

```csharp
public SizeF MeasureString(string text, Font font, SizeF layoutArea, StringFormat stringFormat)
```

| Parameter | Tipe | Description |
| --- | --- | --- |
| text | String | String yang akan diukur. |
| font | Font | Font menentukan format teks dari string. |
| layoutArea | SizeF | Struktur SizeF yang menentukan area tata letak maksimum untuk teks. |
| stringFormat | StringFormat | StringFormat yang mewakili informasi pemformatan, seperti spasi baris, untuk string. |

### Nilai Kembalian

Metode ini mengembalikan struktur SizeF yang mewakili ukuran, dalam satuan yang ditentukan oleh properti PageUnit, dari string yang ditentukan dalam parameter *text* sebagaimana digambar dengan parameter *font* dan parameter *stringFormat*.

### Lihat Juga

* struct [SizeF](../../sizef/)
* class [Font](../../font/)
* class [StringFormat](../../stringformat/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## MeasureString(string, Font, SizeF, StringFormat, out int, out int) {#measurestring_4}

Mengukur string yang ditentukan ketika digambar dengan Font yang ditentukan dan diformat dengan StringFormat yang ditentukan.

```csharp
public SizeF MeasureString(string text, Font font, SizeF layoutArea, StringFormat stringFormat, 
    out int charactersFitted, out int linesFilled)
```

| Parameter | Tipe | Description |
| --- | --- | --- |
| text | String | String yang akan diukur. |
| font | Font | Font menentukan format teks dari string. |
| layoutArea | SizeF | Struktur SizeF yang menentukan area tata letak maksimum untuk teks. |
| stringFormat | StringFormat | StringFormat yang mewakili informasi pemformatan, seperti spasi baris, untuk string. |
| charactersFitted | Int32& | Jumlah karakter dalam string. |
| linesFilled | Int32& | Jumlah baris teks dalam string. |

### Nilai Kembalian

Metode ini mengembalikan struktur SizeF yang mewakili ukuran, dalam satuan yang ditentukan oleh properti PageUnit, dari string yang ditentukan dalam parameter *text* sebagaimana digambar dengan parameter *font* dan parameter *stringFormat*.

### Lihat Juga

* struct [SizeF](../../sizef/)
* class [Font](../../font/)
* class [StringFormat](../../stringformat/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)


