---
title: "StringFormat.SetDigitSubstitution"
second_title: "Referensi API Aspose.Drawing untuk .NET"
description: "Metode StringFormat. Menentukan bahasa dan metode yang akan digunakan ketika digit lokal digantikan dengan digit barat."
type: docs
weight: 140
url: /id/net/aspose.drawing/stringformat/setdigitsubstitution/
---
## StringFormat.SetDigitSubstitution method

Menentukan bahasa dan metode yang akan digunakan ketika digit lokal digantikan dengan digit barat.

```csharp
public void SetDigitSubstitution(int language, StringDigitSubstitute substitute)
```

| Parameter | Tipe | Description |
| --- | --- | --- |
| bahasa | Int32 | Pengidentifikasi bahasa National Language Support (NLS) yang mengidentifikasi bahasa yang akan digunakan ketika digit lokal digantikan dengan digit barat. Anda dapat memberikan properti LCID dari objek CultureInfo sebagai pengidentifikasi bahasa NLS. Misalnya, anggap Anda membuat objek CultureInfo dengan memberikan string `\"ar-EG\"` ke konstruktor CultureInfo. Jika Anda memberikan properti LCID dari objek CultureInfo tersebut bersama dengan Traditional ke metode Int32,StringDigitSubstitute) , maka digit Arab-Indic akan digantikan dengan digit barat pada saat tampilan. |
| substitusi | StringDigitSubstitute | Elemen dari enumerasi StringDigitSubstitute yang menentukan bagaimana digit ditampilkan. |

### Lihat Juga

* enum [StringDigitSubstitute](../../stringdigitsubstitute/)
* class [StringFormat](../)
* namespace [Aspose.Drawing](../../stringformat/)
* assembly [Aspose.Drawing.Common](../../../)


