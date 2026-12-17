---
title: "Αντιπρόσωπος Graphics.EnumerateMetafileProc"
second_title: "Aspose.Drawing για .NET Αναφορά API"
description: "Παρέχει μια μέθοδο επανάκλησης για τη μέθοδο EnumerateMetafile"
type: docs
weight: 540
url: /el/net/system.drawing/graphics.enumeratemetafileproc/
---
## Graphics.EnumerateMetafileProc delegate

Παρέχει μια μέθοδο επανάκλησης για τη μέθοδο [`EnumerateMetafile`](../graphics/enumeratemetafile/).

```csharp
public delegate bool EnumerateMetafileProc(EmfPlusRecordType recordType, int flags, int dataSize, 
    IntPtr data, PlayRecordCallback callbackData);
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| recordType | EmfPlusRecordType | Μέλος της απαρίθμησης [`EmfPlusRecordType`](../../system.drawing.imaging/emfplusrecordtype/) που καθορίζει τον τύπο της εγγραφής metafile. |
| flags | Int32 | Σύνολο σημαιών που καθορίζουν τα χαρακτηριστικά της εγγραφής. |
| dataSize | Int32 | Αριθμός byte στα δεδομένα της εγγραφής. |
| δεδομένα | IntPtr | Δείκτης σε μια ενδιάμεση μνήμη που περιέχει τα δεδομένα της εγγραφής. |
| callbackData | PlayRecordCallback | Το όρισμα δεν χρησιμοποιείται. |

### Τιμή Επιστροφής

Επιστρέψτε true εάν θέλετε να συνεχίσετε την απαρίθμηση των εγγραφών· διαφορετικά, false.

### Δείτε επίσης

* enum [EmfPlusRecordType](../../system.drawing.imaging/emfplusrecordtype/)
* delegate [PlayRecordCallback](../../system.drawing.imaging/playrecordcallback/)
* class [Graphics](../graphics/)
* namespace [System.Drawing](../../system.drawing/)
* assembly [Aspose.Drawing](../../)


