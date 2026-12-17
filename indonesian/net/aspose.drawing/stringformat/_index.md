---
title: "Kelas StringFormat"
second_title: "Referensi API Aspose.Drawing untuk .NET"
description: "Aspose.Drawing.StringFormat class. Mengenkapsulasi informasi tata letak teks seperti orientasi perataan dan tab stop, manipulasi tampilan seperti penyisipan elipsis dan substitusi digit nasional serta fitur OpenType. Kelas ini tidak dapat diwarisi"
type: docs
weight: 1090
url: /id/net/aspose.drawing/stringformat/
---
## StringFormat class

Mengkapsulkan informasi tata letak teks (seperti perataan, orientasi, dan tab stop) manipulasi tampilan (seperti penyisipan elipsis dan substitusi digit nasional) serta fitur OpenType. Kelas ini tidak dapat diwariskan.

```csharp
public sealed class StringFormat : IDisposable
```

## Konstruktor

| Nama | Description |
| --- | --- |
| [StringFormat](stringformat/#constructor)() | Menginisialisasi sebuah instance baru dari kelas `StringFormat`. |
| [StringFormat](stringformat/#constructor_1)(StringFormat) | Menginisialisasi sebuah instance baru dari kelas `StringFormat` dari objek StringFormat yang sudah ada yang ditentukan. |
| [StringFormat](stringformat/#constructor_2)(StringFormatFlags) | Menginisialisasi sebuah instance baru dari kelas `StringFormat` dengan enumerasi StringFormatFlags yang ditentukan. |
| [StringFormat](stringformat/#constructor_3)(StringFormatFlags, int) | Menginisialisasi sebuah instance baru dari kelas `StringFormat` dengan enumerasi [`StringFormatFlags`](../stringformatflags/) yang ditentukan dan bahasa. |

## Properti

| Nama | Description |
| --- | --- |
| static [GenericDefault](../../aspose.drawing/stringformat/genericdefault/) { get; } | Mendapatkan objek StringFormat default generik. |
| static [GenericTypographic](../../aspose.drawing/stringformat/generictypographic/) { get; } | Mendapatkan objek StringFormat tipografi generik. |
| [Alignment](../../aspose.drawing/stringformat/alignment/) { get; set; } | Mendapatkan atau mengatur informasi perataan teks pada bidang vertikal. |
| [DigitSubstitutionLanguage](../../aspose.drawing/stringformat/digitsubstitutionlanguage/) { get; } | Mendapatkan bahasa yang digunakan ketika digit lokal digantikan dengan digit barat. |
| [DigitSubstitutionMethod](../../aspose.drawing/stringformat/digitsubstitutionmethod/) { get; } | Mendapatkan metode yang akan digunakan untuk substitusi digit. |
| [FormatFlags](../../aspose.drawing/stringformat/formatflags/) { get; set; } | Mendapatkan atau mengatur enumerasi StringFormatFlags yang berisi informasi pemformatan. |
| [HotkeyPrefix](../../aspose.drawing/stringformat/hotkeyprefix/) { get; set; } | Mendapatkan atau mengatur objek HotkeyPrefix untuk objek StringFormat ini. |
| [LineAlignment](../../aspose.drawing/stringformat/linealignment/) { get; set; } | Mendapatkan atau mengatur perataan baris pada bidang horizontal. |
| [Trimming](../../aspose.drawing/stringformat/trimming/) { get; set; } | Mendapatkan atau mengatur enumerasi StringTrimming untuk objek StringFormat ini. |

## Metode

| Nama | Description |
| --- | --- |
| [Clone](../../aspose.drawing/stringformat/clone/)() | Membuat salinan tepat dari objek `StringFormat` ini. |
| [Dispose](../../aspose.drawing/stringformat/dispose/)() | Melepaskan semua sumber daya yang digunakan oleh objek StringFormat ini. |
| [GetTabStops](../../aspose.drawing/stringformat/gettabstops/)(out float) | Mendapatkan jeda tab untuk objek StringFormat ini. |
| [SetDigitSubstitution](../../aspose.drawing/stringformat/setdigitsubstitution/)(int, StringDigitSubstitute) | Menentukan bahasa dan metode yang akan digunakan ketika digit lokal digantikan dengan digit barat. |
| [SetMeasurableCharacterRanges](../../aspose.drawing/stringformat/setmeasurablecharacterranges/)(CharacterRange[]) | Menentukan array struktur CharacterRange yang mewakili rentang karakter yang diukur oleh pemanggilan metode MeasureCharacterRanges. |
| [SetTabStops](../../aspose.drawing/stringformat/settabstops/)(float, float[]) | Mengatur jeda tab untuk objek StringFormat ini. |

### Lihat Juga

* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


