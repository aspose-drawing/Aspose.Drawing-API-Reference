---
title: "Kelas License"
second_title: "Referensi API Aspose.Drawing untuk .NET"
description: "Kelas System.Drawing.AsposeDrawing.License. Menyediakan metode untuk melisensikan komponen."
type: docs
weight: 20
url: /id/net/system.drawing.asposedrawing/license/
---
## License class

Menyediakan metode untuk melisensikan komponen.

```csharp
public class License
```

## Konstruktor

| Nama | Description |
| --- | --- |
| [License](license/)() | Konstruktor default. |

## Metode

| Nama | Description |
| --- | --- |
| [SetLicense](../../system.drawing.asposedrawing/license/setlicense/#setlicense)(Stream) | Melisensikan komponen. |
| [SetLicense](../../system.drawing.asposedrawing/license/setlicense/#setlicense_1)(string) | Melisensikan komponen. |

## Contoh

Dalam contoh ini, akan dicoba untuk menemukan file lisensi bernama MyLicense.lic di folder yang berisi komponen, di folder yang berisi assembly pemanggil, di folder assembly entri, dan kemudian di sumber daya tersemat dari assembly pemanggil.

```csharp
[C#]

License license = new License();
license.SetLicense("MyLicense.lic");

```

### Lihat Juga

* namespace [System.Drawing.AsposeDrawing](../../system.drawing.asposedrawing/)
* assembly [Aspose.Drawing](../../)


