---
title: "Struktur Size"
second_title: "Referensi API Aspose.Drawing untuk .NET"
description: "Struktur System.Drawing.Size. Menyimpan pasangan terurut dari integer yang biasanya merupakan lebar dan tinggi sebuah persegi panjang."
type: docs
weight: 1040
url: /id/net/system.drawing/size/
---
## Size structure

Menyimpan pasangan terurut integer, biasanya lebar dan tinggi sebuah persegi panjang.

```csharp
public struct Size : IEquatable<Size>
```

## Konstruktor

| Nama | Description |
| --- | --- |
| [Size](size/#constructor_1)(Point) | Menginisialisasi instance baru dari struktur `Size` dari Point yang ditentukan. |
| [Size](size/#constructor)(int, int) | Menginisialisasi instance baru dari struktur `Size` dari dimensi yang ditentukan. |

## Properti

| Nama | Description |
| --- | --- |
| [Height](../../system.drawing/size/height/) { get; set; } | Mengambil atau mengatur komponen vertikal dari Size ini. |
| [IsEmpty](../../system.drawing/size/isempty/) { get; } | Mengambil nilai yang menunjukkan apakah Size ini memiliki lebar dan tinggi 0. |
| [Width](../../system.drawing/size/width/) { get; set; } | Mengambil atau mengatur komponen horizontal dari Size ini. |

## Metode

| Nama | Description |
| --- | --- |
| static [Add](../../system.drawing/size/add/)(Size, Size) | Menambahkan lebar dan tinggi dari satu struktur Size ke lebar dan tinggi struktur Size lainnya. |
| static [Ceiling](../../system.drawing/size/ceiling/)(SizeF) | Mengonversi struktur SizeF yang ditentukan menjadi struktur Size dengan membulatkan nilai-nilai struktur Size ke nilai integer berikutnya yang lebih tinggi. |
| static [Round](../../system.drawing/size/round/)(SizeF) | Mengonversi struktur SizeF yang ditentukan menjadi struktur Size dengan membulatkan nilai-nilai struktur SizeF ke nilai integer terdekat. |
| static [Subtract](../../system.drawing/size/subtract/)(Size, Size) | Mengurangi lebar dan tinggi satu struktur Size dari lebar dan tinggi struktur Size lainnya. |
| static [Truncate](../../system.drawing/size/truncate/)(SizeF) | Mengonversi struktur SizeF yang ditentukan menjadi struktur Size dengan memotong nilai-nilai struktur SizeF ke nilai integer terdekat yang lebih rendah. |
| override [Equals](../../system.drawing/size/equals/#equals_1)(object) | Menguji apakah objek yang ditentukan adalah Size dengan dimensi yang sama dengan Size ini. |
| [Equals](../../system.drawing/size/equals/#equals)(Size) | Menguji apakah struktur `Size` lain memiliki ukuran yang sama dengan struktur `Size` ini. |
| override [GetHashCode](../../system.drawing/size/gethashcode/)() | Mengembalikan kode hash untuk struktur Size ini. |
| override [ToString](../../system.drawing/size/tostring/)() | Mengonversi atribut `Size` ini menjadi string yang dapat dibaca manusia. |
| [operator +](../../system.drawing/size/op_addition/) | Menambahkan lebar dan tinggi dari satu struktur Size ke lebar dan tinggi struktur Size lainnya. |
| [operator /](../../system.drawing/size/op_division/#op_division) | Membagi `Size` dengan Int32 menghasilkan `Size`. (2 operator) |
| [operator ==](../../system.drawing/size/op_equality/) | Menguji apakah dua struktur Size sama. |
| [explicit operator](../../system.drawing/size/op_explicit/) | Mengonversi Size yang ditentukan menjadi Point. |
| [implicit operator](../../system.drawing/size/op_implicit/) | Mengonversi Size yang ditentukan menjadi SizeF. |
| [operator !=](../../system.drawing/size/op_inequality/) | Menguji apakah dua struktur Size berbeda. |
| [operator *](../../system.drawing/size/op_multiply/#op_multiply) | Mengalikan `Size` dengan Int32 menghasilkan `Size`. (4 operator) |
| [operator -](../../system.drawing/size/op_subtraction/) | Mengurangi lebar dan tinggi satu struktur Size dari lebar dan tinggi struktur Size lainnya. |

## Bidang

| Nama | Description |
| --- | --- |
| static readonly [Empty](../../system.drawing/size/empty/) | Mendapatkan struktur Size yang memiliki nilai Height dan Width sebesar 0. |

### Lihat Juga

* namespace [System.Drawing](../../system.drawing/)
* assembly [Aspose.Drawing](../../)


