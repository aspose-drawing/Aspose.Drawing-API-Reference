---
title: "Delegate Graphics.EnumerateMetafileProc"
second_title: "Aspose.Drawing för .NET API-referens"
description: "Tillhandahåller en återuppringningsmetod för EnumerateMetafile-metoden"
type: docs
weight: 520
url: /sv/net/aspose.drawing/graphics.enumeratemetafileproc/
---
## Graphics.EnumerateMetafileProc delegate

Tillhandahåller en återuppringningsmetod för [`EnumerateMetafile`](../graphics/enumeratemetafile/)‑metoden.

```csharp
public delegate bool EnumerateMetafileProc(EmfPlusRecordType recordType, int flags, int dataSize, 
    IntPtr data, PlayRecordCallback callbackData);
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| recordType | EmfPlusRecordType | Medlem av enumerationen [`EmfPlusRecordType`](../../aspose.drawing.imaging/emfplusrecordtype/) som specificerar typen av metafilpost. |
| flags | Int32 | Uppsättning av flaggor som specificerar attribut för posten. |
| dataSize | Int32 | Antal byte i postens data. |
| data | IntPtr | Pekare till en buffert som innehåller postens data. |
| callbackData | PlayRecordCallback | Argumentet används inte. |

### Returvärde

Return true om du vill fortsätta att enumerera poster; annars false.

### Se även

* enum [EmfPlusRecordType](../../aspose.drawing.imaging/emfplusrecordtype/)
* delegate [PlayRecordCallback](../../aspose.drawing.imaging/playrecordcallback/)
* class [Graphics](../graphics/)
* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


