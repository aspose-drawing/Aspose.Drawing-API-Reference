---
title: "Enum StringFormatFlags"
second_title: "Referensi API Aspose.Drawing untuk .NET"
description: "Aspose.Drawing.StringFormatFlags enum. Menentukan informasi tampilan dan tata letak untuk string teks"
type: docs
weight: 1100
url: /id/net/aspose.drawing/stringformatflags/
---
## StringFormatFlags enumeration

Menentukan informasi tampilan dan tata letak untuk string teks.

```csharp
[Flags]
public enum StringFormatFlags
```

### Nilai

| Nama | Nilai | Description |
| --- | --- | --- |
| DirectionRightToLeft | `1` | Teks ditampilkan dari kanan ke kiri. |
| DirectionVertical | `2` | Teks disejajarkan secara vertikal. |
| FitBlackBox | `4` | Bagian-bagian karakter diizinkan melampaui persegi panjang tata letak string. Secara default, karakter diposisikan ulang untuk menghindari melampaui. |
| DisplayFormatControl | `20` | Karakter kontrol seperti tanda kiri-ke-kanan ditampilkan dalam output dengan glif representatif. |
| NoFontFallback | `400` | Fallback ke font alternatif untuk karakter yang tidak didukung dalam font yang diminta dinonaktifkan. Karakter yang hilang ditampilkan dengan glif font yang hilang, biasanya berupa kotak terbuka. |
| MeasureTrailingSpaces | `800` | Menyertakan spasi trailing di akhir setiap baris. Secara default, persegi panjang batas yang dikembalikan oleh metode MeasureString mengecualikan spasi di akhir setiap baris. Atur flag ini untuk menyertakan spasi tersebut dalam pengukuran. |
| NoWrap | `1000` | Pembungkusan teks antar baris saat memformat dalam persegi panjang dinonaktifkan. Flag ini diasumsikan ketika sebuah titik diberikan alih-alih persegi panjang, atau ketika persegi panjang yang ditentukan memiliki panjang baris nol. |
| LineLimit | `2000` | Hanya baris lengkap yang diatur dalam persegi panjang pemformatan. Secara default, tata letak berlanjut hingga akhir teks, atau hingga tidak ada lagi baris yang terlihat sebagai hasil pemotongan, mana yang lebih dulu terjadi. Perhatikan bahwa pengaturan default memungkinkan baris terakhir sebagian tertutup oleh persegi panjang pemformatan yang bukan kelipatan penuh tinggi baris. Untuk memastikan hanya baris penuh yang terlihat, tentukan nilai ini dan hati-hati menyediakan persegi panjang pemformatan setidaknya setinggi satu baris. |
| NoClip | `4000` | Bagian glyph yang melampaui, dan teks yang tidak dibungkus yang mencapai di luar persegi panjang pemformatan diizinkan untuk ditampilkan. Secara default semua teks dan bagian glyph yang mencapai di luar persegi panjang pemformatan dipotong. |

### Lihat Juga

* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


