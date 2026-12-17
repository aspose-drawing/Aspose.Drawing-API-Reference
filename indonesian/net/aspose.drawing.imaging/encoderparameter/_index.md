---
title: "Kelas EncoderParameter"
second_title: "Referensi API Aspose.Drawing untuk .NET"
description: "Kelas Aspose.Drawing.Imaging.EncoderParameter. Digunakan untuk mengirimkan nilai atau array nilai ke encoder gambar"
type: docs
weight: 670
url: /id/net/aspose.drawing.imaging/encoderparameter/
---
## EncoderParameter class

Digunakan untuk mengirimkan sebuah nilai, atau array nilai, ke encoder gambar.

```csharp
public sealed class EncoderParameter : IDisposable
```

## Konstruktor

| Nama | Description |
| --- | --- |
| [EncoderParameter](encoderparameter/#constructor)(Encoder, byte) | Menginisialisasi instance baru dari kelas `EncoderParameter` dengan objek Encoder yang ditentukan dan satu integer tak bertanda 8-bit. Menetapkan properti ValueType ke ValueTypeByte, dan menetapkan properti NumberOfValues ke 1. |
| [EncoderParameter](encoderparameter/#constructor_2)(Encoder, byte[]) | Menginisialisasi instance baru dari kelas `EncoderParameter` dengan objek Encoder yang ditentukan dan sebuah array integer tak bertanda 8-bit. Menetapkan properti ValueType ke ValueTypeByte, dan menetapkan properti NumberOfValues ke jumlah elemen dalam array. |
| [EncoderParameter](encoderparameter/#constructor_11)(Encoder, long) | Menginisialisasi instance baru dari kelas `EncoderParameter` dengan objek Encoder yang ditentukan dan satu integer 64-bit. Menetapkan properti ValueType ke ValueTypeLong (32 bit), dan menetapkan properti NumberOfValues ke 1. |
| [EncoderParameter](encoderparameter/#constructor_13)(Encoder, long[]) | Menginisialisasi instance baru dari kelas `EncoderParameter` dengan objek Encoder yang ditentukan dan sebuah array bilangan bulat 64-bit. Mengatur properti ValueType menjadi ValueTypeLong (32-bit), dan mengatur properti NumberOfValues ke jumlah elemen dalam array. |
| [EncoderParameter](encoderparameter/#constructor_4)(Encoder, short) | Menginisialisasi instance baru dari kelas `EncoderParameter` dengan objek Encoder yang ditentukan dan satu bilangan bulat 16-bit. Mengatur properti ValueType menjadi ValueTypeShort, dan mengatur properti NumberOfValues menjadi 1. |
| [EncoderParameter](encoderparameter/#constructor_5)(Encoder, short[]) | Menginisialisasi instance baru dari kelas `EncoderParameter` dengan objek Encoder yang ditentukan dan sebuah array bilangan bulat 16-bit. Mengatur properti ValueType menjadi ValueTypeShort, dan mengatur properti NumberOfValues ke jumlah elemen dalam array. |
| [EncoderParameter](encoderparameter/#constructor_15)(Encoder, string) | Menginisialisasi instance baru dari kelas `EncoderParameter` dengan objek Encoder yang ditentukan dan sebuah string karakter. String tersebut dikonversi menjadi string ASCII berakhiran null sebelum disimpan dalam objek EncoderParameter. Mengatur properti ValueType menjadi ValueTypeAscii, dan mengatur properti NumberOfValues ke panjang string ASCII termasuk terminator NULL. |
| [EncoderParameter](encoderparameter/#constructor_1)(Encoder, byte, bool) | Menginisialisasi instance baru dari kelas `EncoderParameter` dengan objek Encoder yang ditentukan dan satu nilai 8-bit. Mengatur properti ValueType menjadi ValueTypeUndefined atau ValueTypeByte, dan mengatur properti NumberOfValues menjadi 1. |
| [EncoderParameter](encoderparameter/#constructor_3)(Encoder, byte[], bool) | Menginisialisasi instance baru dari kelas `EncoderParameter` dengan objek Encoder yang ditentukan dan sebuah array byte. Mengatur properti ValueType menjadi ValueTypeUndefined atau ValueTypeByte, dan mengatur properti NumberOfValues ke jumlah elemen dalam array. |
| [EncoderParameter](encoderparameter/#constructor_6)(Encoder, int, int) | Menginisialisasi instance baru dari kelas `EncoderParameter` dengan objek Encoder yang ditentukan dan sepasang bilangan bulat 32-bit. Sepasang bilangan bulat tersebut mewakili sebuah pecahan, bilangan pertama sebagai pembilang, dan bilangan kedua sebagai penyebut. Mengatur properti ValueType menjadi ValueTypeRational, dan mengatur properti NumberOfValues menjadi 1. |
| [EncoderParameter](encoderparameter/#constructor_9)(Encoder, int[], int[]) | Menginisialisasi instance baru dari kelas `EncoderParameter` dengan objek Encoder yang ditentukan dan dua array bilangan bulat 32-bit. Kedua array tersebut mewakili sebuah array pecahan. Mengatur properti ValueType menjadi ValueTypeRational, dan mengatur properti NumberOfValues ke jumlah elemen dalam array *numerator*, yang harus sama dengan jumlah elemen dalam array *denominator*. |
| [EncoderParameter](encoderparameter/#constructor_12)(Encoder, long, long) | Menginisialisasi instance baru dari kelas `EncoderParameter` dengan objek Encoder yang ditentukan dan sepasang bilangan bulat 64-bit. Sepasang bilangan bulat tersebut mewakili rentang bilangan bulat, bilangan pertama sebagai angka terkecil dalam rentang, dan bilangan kedua sebagai angka terbesar dalam rentang. Mengatur properti ValueType menjadi ValueTypeLongRange, dan mengatur properti NumberOfValues menjadi 1. |
| [EncoderParameter](encoderparameter/#constructor_14)(Encoder, long[], long[]) | Menginisialisasi instance baru dari kelas `EncoderParameter` dengan objek Encoder yang ditentukan dan dua array bilangan bulat 64-bit. Kedua array tersebut mewakili sebuah array rentang bilangan bulat. Mengatur properti ValueType menjadi ValueTypeLongRange, dan mengatur properti NumberOfValues ke jumlah elemen dalam array *rangebegin*, yang harus sama dengan jumlah elemen dalam array *rangeend*. |
| [EncoderParameter](encoderparameter/#constructor_7)(Encoder, int, int, int) | Menginisialisasi instance baru dari kelas `EncoderParameter` dengan objek Encoder yang ditentukan dan tiga bilangan bulat yang menentukan jumlah nilai, tipe data nilai, dan sebuah pointer ke nilai-nilai yang disimpan dalam objek EncoderParameter. |
| [EncoderParameter](encoderparameter/#constructor_8)(Encoder, int, int, int, int) | Menginisialisasi instance baru dari kelas `EncoderParameter` dengan objek Encoder yang ditentukan dan empat bilangan bulat 32-bit. Empat bilangan bulat tersebut mewakili rentang pecahan. Dua bilangan pertama mewakili pecahan terkecil dalam rentang, dan dua bilangan sisanya mewakili pecahan terbesar dalam rentang. Mengatur properti ValueType menjadi ValueTypeRationalRange, dan mengatur properti NumberOfValues menjadi 1. |
| [EncoderParameter](encoderparameter/#constructor_10)(Encoder, int[], int[], int[], int[]) | Menginisialisasi instance baru dari kelas `EncoderParameter` dengan objek Encoder yang ditentukan dan empat array bilangan bulat 32-bit. Empat array tersebut mewakili rentang rasional. Rentang rasional adalah kumpulan semua pecahan dari nilai pecahan minimum hingga nilai pecahan maksimum. Mengatur properti ValueType menjadi ValueTypeRationalRange, dan mengatur properti NumberOfValues ke jumlah elemen dalam array *numerator1*, yang harus sama dengan jumlah elemen dalam tiga array lainnya. |

## Properti

| Nama | Description |
| --- | --- |
| [Encoder](../../aspose.drawing.imaging/encoderparameter/encoder/) { get; set; } | Mendapatkan atau mengatur objek Encoder yang terkait dengan objek EncoderParameter ini. Objek Encoder mengenkapsulasi pengidentifikasi unik global (GUID) yang menentukan kategori (misalnya Quality, ColorDepth, atau Compression) dari parameter yang disimpan dalam objek EncoderParameter ini. |
| [NumberOfValues](../../aspose.drawing.imaging/encoderparameter/numberofvalues/) { get; } | Mendapatkan jumlah elemen dalam array nilai yang disimpan dalam objek EncoderParameter ini. |

## Metode

| Nama | Description |
| --- | --- |
| [Dispose](../../aspose.drawing.imaging/encoderparameter/dispose/)() | Melepaskan semua sumber daya yang digunakan oleh objek EncoderParameter ini. |

### Lihat Juga

* namespace [Aspose.Drawing.Imaging](../../aspose.drawing.imaging/)
* assembly [Aspose.Drawing.Common](../../)


