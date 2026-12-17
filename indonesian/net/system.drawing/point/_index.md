---
title: "Struktur Point"
second_title: "Referensi API Aspose.Drawing untuk .NET"
description: "Struktur System.Drawing.Point. Mewakili pasangan terurut dari x dan y integer yang mendefinisikan sebuah titik dalam bidang dua dimensi."
type: docs
weight: 900
url: /id/net/system.drawing/point/
---
## Point structure

Mewakili pasangan terurut koordinat x dan y integer yang mendefinisikan sebuah titik dalam bidang dua dimensi.

```csharp
public struct Point : IEquatable<Point>
```

## Konstruktor

| Nama | Description |
| --- | --- |
| [Point](point/#constructor)(int) | Menginisialisasi instance baru dari struktur `Point` menggunakan koordinat yang ditentukan oleh nilai integer. |
| [Point](point/#constructor_2)(Size) | Menginisialisasi instance baru dari struktur `Point` dari sebuah [`Size`](../size/). |
| [Point](point/#constructor_1)(int, int) | Menginisialisasi instance baru dari struktur `Point` dengan koordinat yang ditentukan. |

## Properti

| Nama | Description |
| --- | --- |
| [IsEmpty](../../system.drawing/point/isempty/) { get; } | Mendapatkan nilai yang menunjukkan apakah Point ini kosong. |
| [X](../../system.drawing/point/x/) { get; set; } | Mendapatkan atau mengatur koordinat x dari Point ini. |
| [Y](../../system.drawing/point/y/) { get; set; } | Mendapatkan atau mengatur koordinat y dari Point ini. |

## Metode

| Nama | Description |
| --- | --- |
| static [Add](../../system.drawing/point/add/)(Point, Size) | Menambahkan Size yang ditentukan ke Point yang ditentukan. |
| static [Ceiling](../../system.drawing/point/ceiling/)(PointF) | Mengonversi sebuah [`PointF`](../pointf/) menjadi `Point` dengan melakukan operasi pembulatan ke atas pada semua koordinat. |
| static [Round](../../system.drawing/point/round/)(PointF) | Mengonversi PointF yang ditentukan menjadi objek Point dengan membulatkan nilai Point ke bilangan bulat terdekat. |
| static [Subtract](../../system.drawing/point/subtract/)(Point, Size) | Mentranslasi sebuah `Point` dengan nilai negatif dari [`Size`](../size/) yang diberikan. |
| static [Truncate](../../system.drawing/point/truncate/)(PointF) | Mengonversi sebuah PointF menjadi Point dengan melakukan operasi pemotongan pada semua koordinat. |
| override [Equals](../../system.drawing/point/equals/#equals_1)(object) | Menentukan apakah Point ini berisi koordinat yang sama dengan Object yang ditentukan. |
| [Equals](../../system.drawing/point/equals/#equals)(Point) | Menguji apakah struktur `Point` lain memiliki lokasi yang sama dengan struktur `Point` ini. |
| override [GetHashCode](../../system.drawing/point/gethashcode/)() | Mengembalikan kode hash untuk Point ini. |
| [Offset](../../system.drawing/point/offset/#offset_1)(Point) | Mentranslasi Point ini dengan Point yang ditentukan. |
| [Offset](../../system.drawing/point/offset/#offset)(int, int) | Mentranslasi Point ini dengan jumlah yang ditentukan. |
| override [ToString](../../system.drawing/point/tostring/)() | Mengonversi atribut `Point` ini menjadi string yang dapat dibaca manusia. |
| [operator +](../../system.drawing/point/op_addition/) | Mentranslasi sebuah `Point` dengan [`Size`](../size/) yang diberikan. |
| [operator ==](../../system.drawing/point/op_equality/) | Membandingkan dua objek Point. Hasilnya menentukan apakah nilai properti X dan Y dari kedua objek Point tersebut sama. |
| [explicit operator](../../system.drawing/point/op_explicit/) | Membuat sebuah [`Size`](../size/) dengan koordinat `Point` yang ditentukan. |
| [implicit operator](../../system.drawing/point/op_implicit/) | Mengonversi struktur Point yang ditentukan menjadi struktur PointF. |
| [operator !=](../../system.drawing/point/op_inequality/) | Membandingkan dua objek Point. Hasilnya menentukan apakah nilai properti X atau Y dari kedua objek Point tersebut tidak sama. |
| [operator -](../../system.drawing/point/op_subtraction/) | Mentranslasi sebuah `Point` dengan nilai negatif dari [`Size`](../size/) yang diberikan. |

## Bidang

| Nama | Description |
| --- | --- |
| static readonly [Empty](../../system.drawing/point/empty/) | Mewakili sebuah Point yang memiliki nilai X dan Y diatur ke nol. |

### Lihat Juga

* namespace [System.Drawing](../../system.drawing/)
* assembly [Aspose.Drawing](../../)


