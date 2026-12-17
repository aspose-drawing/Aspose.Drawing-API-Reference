---
title: "ImageAttributes.SetWrapMode"
second_title: "Referensi API Aspose.Drawing untuk .NET"
description: "Metode ImageAttributes. Menetapkan mode pembungkus yang digunakan untuk memutuskan cara menata ubin tekstur di seluruh bentuk atau pada batas bentuk. Sebuah tekstur ditata ubin di seluruh bentuk untuk mengisinya ketika tekstur lebih kecil daripada bentuk yang diisi."
type: docs
weight: 240
url: /id/net/aspose.drawing.imaging/imageattributes/setwrapmode/
---
## SetWrapMode(WrapMode) {#setwrapmode}

Mengatur mode pembungkus yang digunakan untuk menentukan cara menempelkan tekstur pada sebuah bentuk, atau pada batas bentuk. Tekstur ditempelkan pada bentuk untuk mengisinya ketika tekstur lebih kecil daripada bentuk yang diisi.

```csharp
public void SetWrapMode(WrapMode mode)
```

| Parameter | Tipe | Description |
| --- | --- | --- |
| mode | WrapMode | Elemen WrapMode yang menentukan bagaimana salinan berulang dari sebuah gambar digunakan untuk menata ubin pada suatu area. |

### Lihat Juga

* enum [WrapMode](../../../aspose.drawing.drawing2d/wrapmode/)
* class [ImageAttributes](../)
* namespace [Aspose.Drawing.Imaging](../../imageattributes/)
* assembly [Aspose.Drawing.Common](../../../)

---

## SetWrapMode(WrapMode, Color) {#setwrapmode_1}

Mengatur mode pembungkus dan warna yang digunakan untuk menentukan cara menata tekstur di seluruh bentuk, atau pada batas bentuk. Tekstur ditata di seluruh bentuk untuk mengisinya ketika tekstur lebih kecil daripada bentuk yang diisi.

```csharp
public void SetWrapMode(WrapMode mode, Color color)
```

| Parameter | Tipe | Description |
| --- | --- | --- |
| mode | WrapMode | Elemen WrapMode yang menentukan bagaimana salinan berulang dari sebuah gambar digunakan untuk menata ubin pada suatu area. |
| color | Color | Objek Color yang menentukan warna piksel di luar gambar yang dirender. Warna ini terlihat jika parameter mode diatur ke Clamp dan persegi panjang sumber yang diberikan ke [`DrawImage`](../../../aspose.drawing/graphics/drawimage/) lebih besar daripada gambar itu sendiri. |

### Lihat Juga

* enum [WrapMode](../../../aspose.drawing.drawing2d/wrapmode/)
* struct [Color](../../../aspose.drawing/color/)
* class [ImageAttributes](../)
* namespace [Aspose.Drawing.Imaging](../../imageattributes/)
* assembly [Aspose.Drawing.Common](../../../)

---

## SetWrapMode(WrapMode, Color, bool) {#setwrapmode_2}

Mengatur mode pembungkus dan warna yang digunakan untuk menentukan cara menata tekstur di seluruh bentuk, atau pada batas bentuk. Tekstur ditata di seluruh bentuk untuk mengisinya ketika tekstur lebih kecil daripada bentuk yang diisi.

```csharp
public void SetWrapMode(WrapMode mode, Color color, bool clamp)
```

| Parameter | Tipe | Description |
| --- | --- | --- |
| mode | WrapMode | Elemen WrapMode yang menentukan bagaimana salinan berulang dari sebuah gambar digunakan untuk menata ubin pada suatu area. |
| color | Color | Objek warna yang menentukan warna piksel di luar gambar yang dirender. Warna ini terlihat jika parameter mode diatur ke Clamp dan persegi panjang sumber yang diberikan ke [`DrawImage`](../../../aspose.drawing/graphics/drawimage/) lebih besar daripada gambar itu sendiri. |
| clamp | Boolean | Parameter ini tidak berpengaruh. Atur ke false. |

### Lihat Juga

* enum [WrapMode](../../../aspose.drawing.drawing2d/wrapmode/)
* struct [Color](../../../aspose.drawing/color/)
* class [ImageAttributes](../)
* namespace [Aspose.Drawing.Imaging](../../imageattributes/)
* assembly [Aspose.Drawing.Common](../../../)


