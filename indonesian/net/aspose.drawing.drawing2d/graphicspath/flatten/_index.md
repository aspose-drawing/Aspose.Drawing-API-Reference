---
title: "GraphicsPath.Flatten"
second_title: "Referensi API Aspose.Drawing untuk .NET"
description: "Metode GraphicsPath. Mengonversi setiap kurva dalam jalur ini menjadi urutan segmen garis yang terhubung"
type: docs
weight: 250
url: /id/net/aspose.drawing.drawing2d/graphicspath/flatten/
---
## Flatten() {#flatten}

Mengonversi setiap kurva dalam jalur ini menjadi urutan segmen garis yang terhubung.

```csharp
public void Flatten()
```

### Lihat Juga

* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Flatten(Matrix) {#flatten_1}

Menerapkan transformasi yang ditentukan lalu mengonversi setiap kurva dalam GraphicsPath ini.

```csharp
public void Flatten(Matrix matrix)
```

| Parameter | Tipe | Description |
| --- | --- | --- |
| matrix | Matrix | Matriks yang digunakan untuk mentransformasi GraphicsPath ini sebelum diratakan. |

### Lihat Juga

* class [Matrix](../../matrix/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Flatten(Matrix, float) {#flatten_2}

Mengonversi setiap kurva dalam GraphicsPath ini menjadi urutan segmen garis yang terhubung.

```csharp
public void Flatten(Matrix matrix, float flatness)
```

| Parameter | Tipe | Description |
| --- | --- | --- |
| matrix | Matrix | Matriks yang digunakan untuk mentransformasi GraphicsPath ini sebelum diratakan. |
| flatness | Single | Menentukan kesalahan maksimum yang diizinkan antara kurva dan pendekatan yang diratakan. Nilai default adalah 0.25. Mengurangi nilai kelandutan akan meningkatkan jumlah segmen garis dalam pendekatan. |

### Lihat Juga

* class [Matrix](../../matrix/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)


