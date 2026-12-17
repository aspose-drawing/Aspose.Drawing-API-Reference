---
title: "StringFormat.DigitSubstitutionLanguage"
second_title: "Referensi API Aspose.Drawing untuk .NET"
description: "Properti StringFormat. Mendapatkan bahasa yang digunakan ketika digit lokal digantikan dengan digit barat"
type: docs
weight: 50
url: /id/net/aspose.drawing/stringformat/digitsubstitutionlanguage/
---
## StringFormat.DigitSubstitutionLanguage property

Mendapatkan bahasa yang digunakan ketika digit lokal digantikan dengan digit barat.

```csharp
public int DigitSubstitutionLanguage { get; }
```

### Nilai Kembalian

Pengidentifikasi bahasa National Language Support (NLS) yang mengidentifikasi bahasa yang akan digunakan ketika digit lokal digantikan dengan digit barat. Anda dapat meneruskan properti LCID dari objek CultureInfo sebagai pengidentifikasi bahasa NLS. Misalnya, anggap Anda membuat objek CultureInfo dengan meneruskan string "ar-EG" ke konstruktor CultureInfo. Jika Anda meneruskan properti LCID dari objek CultureInfo tersebut bersama dengan .Traditional ke metode [`SetDigitSubstitution`](../setdigitsubstitution/), maka digit Arab-Indic akan digantikan dengan digit barat pada saat tampilan.

### Lihat Juga

* class [StringFormat](../)
* namespace [Aspose.Drawing](../../stringformat/)
* assembly [Aspose.Drawing.Common](../../../)


