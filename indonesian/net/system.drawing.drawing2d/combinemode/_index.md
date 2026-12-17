---
title: "Enum CombineMode"
second_title: "Referensi API Aspose.Drawing untuk .NET"
description: "System.Drawing.Drawing2D.CombineMode enum. Menentukan bagaimana berbagai wilayah pemotongan dapat digabungkan"
type: docs
weight: 160
url: /id/net/system.drawing.drawing2d/combinemode/
---
## CombineMode enumeration

Menentukan bagaimana wilayah pemotongan yang berbeda dapat digabungkan.

```csharp
public enum CombineMode
```

### Nilai

| Nama | Nilai | Description |
| --- | --- | --- |
| Replace | `0` | Satu wilayah pemotongan digantikan oleh wilayah lain. |
| Intersect | `1` | Dua wilayah pemotongan digabungkan dengan mengambil irisan mereka. |
| Union | `2` | Dua wilayah pemotongan digabungkan dengan mengambil gabungan keduanya. |
| Xor | `3` | Dua wilayah pemotongan digabungkan dengan mengambil hanya area yang terkurung oleh satu wilayah atau wilayah lainnya, tetapi tidak keduanya. |
| Exclude | `4` | Menyatakan bahwa wilayah yang ada digantikan oleh hasil wilayah baru yang dihapus dari wilayah yang ada. Dengan kata lain, wilayah baru dikecualikan dari wilayah yang ada. |
| Complement | `5` | Menyatakan bahwa wilayah yang ada digantikan oleh hasil wilayah yang ada dihapus dari wilayah baru. Dengan kata lain, wilayah yang ada dikecualikan dari wilayah baru. |

### Lihat Juga

* namespace [System.Drawing.Drawing2D](../../system.drawing.drawing2d/)
* assembly [Aspose.Drawing](../../)


