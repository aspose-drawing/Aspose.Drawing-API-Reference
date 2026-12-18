---
title: "Delegate Graphics.EnumerateMetafileProc"
second_title: "Aspose.Drawing för .NET API-referens"
description: "Tillhandahåller en återuppringningsmetod för EnumerateMetafile-metoden"
type: docs
weight: 540
url: /sv/net/system.drawing/graphics.enumeratemetafileproc/
---
## Graphics.EnumerateMetafileProc delegate

Tillhandahåller en återuppringningsmetod för [`EnumerateMetafile`](../graphics/enumeratemetafile/)‑metoden.

```csharp
public delegate bool EnumerateMetafileProc(EmfPlusRecordType recordType, int flags, int dataSize, 
    IntPtr data, PlayRecordCallback callbackData);
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| recordType | EmfPlusRecordType | Medlem av enumen [`EmfPlusRecordType`](../../system.drawing.imaging/emfplusrecordtype/) som specificerar typen av metafilpost. |
| flags | Int32 | Uppsättning av flaggor som specificerar attribut för posten. |
| dataSize | Int32 | Antal byte i postens data. |
| data | IntPtr | Pekare till en buffert som innehåller postens data. |
| callbackData | PlayRecordCallback | Argumentet används inte. |

### Returvärde

Return true om du vill fortsätta att enumerera poster; annars false.

### Se även

* enum [EmfPlusRecordType](../../system.drawing.imaging/emfplusrecordtype/)
* delegate [PlayRecordCallback](../../system.drawing.imaging/playrecordcallback/)
* class [Graphics](../graphics/)
* namespace [System.Drawing](../../system.drawing/)
* assembly [Aspose.Drawing](../../)


