---
title: "Delegasi Graphics.EnumerateMetafileProc"
second_title: "Referensi API Aspose.Drawing untuk .NET"
description: "Menyediakan metode callback untuk metode EnumerateMetafile"
type: docs
weight: 520
url: /id/net/aspose.drawing/graphics.enumeratemetafileproc/
---
## Graphics.EnumerateMetafileProc delegate

Menyediakan metode callback untuk metode [`EnumerateMetafile`](../graphics/enumeratemetafile/).

```csharp
public delegate bool EnumerateMetafileProc(EmfPlusRecordType recordType, int flags, int dataSize, 
    IntPtr data, PlayRecordCallback callbackData);
```

| Parameter | Tipe | Description |
| --- | --- | --- |
| recordType | EmfPlusRecordType | Anggota enumerasi [`EmfPlusRecordType`](../../aspose.drawing.imaging/emfplusrecordtype/) yang menentukan jenis rekaman metafile. |
| flags | Int32 | Sekumpulan flag yang menentukan atribut rekaman. |
| dataSize | Int32 | Jumlah byte dalam data rekaman. |
| data | IntPtr | Penunjuk ke buffer yang berisi data rekaman. |
| callbackData | PlayRecordCallback | Argumen ini tidak digunakan. |

### Nilai Kembalian

Kembalikan true jika Anda ingin melanjutkan enumerasi rekaman; jika tidak, false.

### Lihat Juga

* enum [EmfPlusRecordType](../../aspose.drawing.imaging/emfplusrecordtype/)
* delegate [PlayRecordCallback](../../aspose.drawing.imaging/playrecordcallback/)
* class [Graphics](../graphics/)
* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


