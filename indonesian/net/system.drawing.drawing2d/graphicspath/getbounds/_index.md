---
title: "GraphicsPath.GetBounds"
second_title: "Referensi API Aspose.Drawing untuk .NET"
description: "Metode GraphicsPath. Mengembalikan sebuah persegi panjang yang membatasi GraphicsPath ini."
type: docs
weight: 260
url: /id/net/system.drawing.drawing2d/graphicspath/getbounds/
---
## GetBounds() {#getbounds}

Mengembalikan sebuah persegi panjang yang membatasi GraphicsPath ini.

```csharp
public RectangleF GetBounds()
```

### Nilai Kembalian

RectangleF yang mewakili persegi panjang yang membatasi GraphicsPath ini.

### Lihat Juga

* struct [RectangleF](../../../system.drawing/rectanglef/)
* class [GraphicsPath](../)
* namespace [System.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing](../../../)

---

## GetBounds(Matrix) {#getbounds_1}

Mengembalikan sebuah persegi panjang yang membatasi GraphicsPath ini ketika jalur ini ditransformasikan oleh Matrix yang ditentukan.

```csharp
public RectangleF GetBounds(Matrix matrix)
```

| Parameter | Tipe | Description |
| --- | --- | --- |
| matrix | Matrix | Matrix yang menentukan transformasi yang akan diterapkan pada jalur ini sebelum persegi panjang pembatas dihitung. Jalur ini tidak diubah secara permanen; transformasi hanya digunakan selama proses perhitungan persegi panjang pembatas. |

### Nilai Kembalian

RectangleF yang mewakili persegi panjang yang membatasi GraphicsPath ini.

### Lihat Juga

* struct [RectangleF](../../../system.drawing/rectanglef/)
* class [Matrix](../../matrix/)
* class [GraphicsPath](../)
* namespace [System.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing](../../../)

---

## GetBounds(Matrix, Pen) {#getbounds_2}

Mengembalikan sebuah persegi panjang yang membatasi GraphicsPath ini ketika jalur saat ini ditransformasikan oleh Matrix yang ditentukan dan digambar dengan Pen yang ditentukan.

```csharp
public RectangleF GetBounds(Matrix matrix, Pen pen)
```

| Parameter | Tipe | Description |
| --- | --- | --- |
| matrix | Matrix | Matrix yang menentukan transformasi yang akan diterapkan pada jalur ini sebelum persegi panjang pembatas dihitung. Jalur ini tidak diubah secara permanen; transformasi hanya digunakan selama proses perhitungan persegi panjang pembatas. |
| pen | Pen | Pen yang digunakan untuk menggambar GraphicsPath. |

### Nilai Kembalian

RectangleF yang mewakili persegi panjang yang membatasi GraphicsPath ini.

### Lihat Juga

* struct [RectangleF](../../../system.drawing/rectanglef/)
* class [Matrix](../../matrix/)
* class [Pen](../../../system.drawing/pen/)
* class [GraphicsPath](../)
* namespace [System.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing](../../../)


