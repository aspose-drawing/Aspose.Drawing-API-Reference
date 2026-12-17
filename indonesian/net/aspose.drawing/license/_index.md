---
title: "Kelas License"
second_title: "Referensi API Aspose.Drawing untuk .NET"
description: "Kelas Aspose.Drawing.License. Menyediakan metode untuk melisensikan komponen."
type: docs
weight: 860
url: /id/net/aspose.drawing/license/
---
## License class

Menyediakan metode untuk melisensikan komponen.

```csharp
public class License
```

## Konstruktor

| Nama | Description |
| --- | --- |
| [License](license/)() | Menginisialisasi sebuah instance baru dari kelas ini. |

## Metode

| Nama | Description |
| --- | --- |
| [SetLicense](../../aspose.drawing/license/setlicense/#setlicense)(Stream) | Melisensikan komponen. |
| [SetLicense](../../aspose.drawing/license/setlicense/#setlicense_1)(string) | Melisensikan komponen. |

## Contoh

Dalam contoh ini, akan dicoba menemukan file lisensi bernama MyLicense.lic di folder yang berisi komponen, di folder yang berisi assembly pemanggil, di folder assembly entri, dan kemudian di sumber daya tersemat dari assembly pemanggil.

```csharp
[C#]

License license = new License();
license.SetLicense("MyLicense.lic");

```

### Lihat Juga

* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


