---
title: "Delegate Graphics.EnumerateMetafileProc"
second_title: "Riferimento API di Aspose.Drawing per .NET"
description: "Fornisce un metodo di callback per il metodo EnumerateMetafile."
type: docs
weight: 520
url: /it/net/aspose.drawing/graphics.enumeratemetafileproc/
---
## Graphics.EnumerateMetafileProc delegate

Fornisce un metodo di callback per il metodo [`EnumerateMetafile`](../graphics/enumeratemetafile/).

```csharp
public delegate bool EnumerateMetafileProc(EmfPlusRecordType recordType, int flags, int dataSize, 
    IntPtr data, PlayRecordCallback callbackData);
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| recordType | EmfPlusRecordType | Membro dell'enumerazione [`EmfPlusRecordType`](../../aspose.drawing.imaging/emfplusrecordtype/) che specifica il tipo di record metafile. |
| flag | Int32 | Insieme di flag che specificano gli attributi del record. |
| dataSize | Int32 | Numero di byte nei dati del record. |
| dati | IntPtr | Puntatore a un buffer che contiene i dati del record. |
| callbackData | PlayRecordCallback | L'argomento non è utilizzato. |

### Valore di ritorno

Restituisci true se vuoi continuare a enumerare i record; altrimenti, false.

### Vedi anche

* enum [EmfPlusRecordType](../../aspose.drawing.imaging/emfplusrecordtype/)
* delegate [PlayRecordCallback](../../aspose.drawing.imaging/playrecordcallback/)
* class [Graphics](../graphics/)
* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


