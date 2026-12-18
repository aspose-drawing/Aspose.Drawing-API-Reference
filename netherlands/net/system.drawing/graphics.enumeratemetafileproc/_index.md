---
title: "Delegate Graphics.EnumerateMetafileProc"
second_title: "Aspose.Drawing voor .NET API-referentie"
description: "Biedt een callback-methode voor de EnumerateMetafile-methode"
type: docs
weight: 540
url: /nl/net/system.drawing/graphics.enumeratemetafileproc/
---
## Graphics.EnumerateMetafileProc delegate

Biedt een callback-methode voor de [`EnumerateMetafile`](../graphics/enumeratemetafile/) methode.

```csharp
public delegate bool EnumerateMetafileProc(EmfPlusRecordType recordType, int flags, int dataSize, 
    IntPtr data, PlayRecordCallback callbackData);
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| recordType | EmfPlusRecordType | Lid van de [`EmfPlusRecordType`](../../system.drawing.imaging/emfplusrecordtype/) enumeratie die het type metafile-record specificeert. |
| flags | Int32 | Set van vlaggen die attributen van het record specificeren. |
| dataSize | Int32 | Aantal bytes in de recordgegevens. |
| data | IntPtr | Pointer naar een buffer die de recordgegevens bevat. |
| callbackData | PlayRecordCallback | Het argument wordt niet gebruikt. |

### Retourwaarde

Retourneer true als u wilt doorgaan met het enumereren van records; anders false.

### Zie ook

* enum [EmfPlusRecordType](../../system.drawing.imaging/emfplusrecordtype/)
* delegate [PlayRecordCallback](../../system.drawing.imaging/playrecordcallback/)
* class [Graphics](../graphics/)
* namespace [System.Drawing](../../system.drawing/)
* assembly [Aspose.Drawing](../../)


