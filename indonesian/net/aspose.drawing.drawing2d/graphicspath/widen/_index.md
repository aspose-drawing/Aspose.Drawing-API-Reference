---
title: "GraphicsPath.Widen"
second_title: "Referensi API Aspose.Drawing untuk .NET"
description: "Metode GraphicsPath. Menambahkan kontur tambahan ke jalur."
type: docs
weight: 360
url: /id/net/aspose.drawing.drawing2d/graphicspath/widen/
---
## Widen(Pen) {#widen}

Menambahkan kontur tambahan ke jalur.

```csharp
public void Widen(Pen pen)
```

| Parameter | Tipe | Description |
| --- | --- | --- |
| pen | Pen | Sebuah Pen yang menentukan lebar antara kontur asli jalur dan kontur baru yang dibuat oleh metode ini. |

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| NotImplementedException | Metode tidak diimplementasikan. |

### Lihat Juga

* class [Pen](../../../aspose.drawing/pen/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Widen(Pen, Matrix) {#widen_1}

Menambahkan kontur tambahan ke GraphicsPath.

```csharp
public void Widen(Pen pen, Matrix matrix)
```

| Parameter | Tipe | Description |
| --- | --- | --- |
| pen | Pen | Sebuah Pen yang menentukan lebar antara kontur asli jalur dan kontur baru yang dibuat oleh metode ini. |
| matrix | Matrix | Sebuah Matrix yang menentukan transformasi yang diterapkan pada jalur sebelum diperlebar. |

### Lihat Juga

* class [Pen](../../../aspose.drawing/pen/)
* class [Matrix](../../matrix/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Widen(Pen, Matrix, float) {#widen_2}

Mengganti GraphicsPath ini dengan kurva yang melingkupi area yang diisi ketika jalur ini digambar dengan pen yang ditentukan.

```csharp
public void Widen(Pen pen, Matrix matrix, float flatness)
```

| Parameter | Tipe | Description |
| --- | --- | --- |
| pen | Pen | Sebuah Pen yang menentukan lebar antara kontur asli jalur dan kontur baru yang dibuat oleh metode ini. |
| matrix | Matrix | Sebuah Matrix yang menentukan transformasi yang diterapkan pada jalur sebelum diperlebar. |
| flatness | Single | Nilai yang menentukan flatness untuk kurva. |

## Catatan

Implementasi MS System.Drawing memanggil Flatten() di dalam Widen() atau menggunakan algoritma yang sama. Implementasi Aspose.Drawing menggunakan algoritma Skia tanpa mengganti kurva menjadi segmen garis. Itu mengabaikan parameter `flatness`.

### Lihat Juga

* class [Pen](../../../aspose.drawing/pen/)
* class [Matrix](../../matrix/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)


