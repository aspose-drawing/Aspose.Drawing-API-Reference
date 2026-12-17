---
title: "Delegat Graphics.EnumerateMetafileProc"
second_title: "Aspose.Drawing für .NET API-Referenz"
description: "Stellt eine Rückruffunktion für die EnumerateMetafile‑Methode bereit."
type: docs
weight: 520
url: /de/net/aspose.drawing/graphics.enumeratemetafileproc/
---
## Graphics.EnumerateMetafileProc delegate

Stellt eine Rückruffunktion für die [`EnumerateMetafile`](../graphics/enumeratemetafile/)‑Methode bereit.

```csharp
public delegate bool EnumerateMetafileProc(EmfPlusRecordType recordType, int flags, int dataSize, 
    IntPtr data, PlayRecordCallback callbackData);
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| recordType | EmfPlusRecordType | Element der [`EmfPlusRecordType`](../../aspose.drawing.imaging/emfplusrecordtype/)‑Aufzählung, die den Typ des Metadatei‑Eintrags angibt. |
| flags | Int32 | Menge von Flags, die Attribute des Eintrags festlegen. |
| dataSize | Int32 | Anzahl der Bytes in den Aufzeichnungsdaten. |
| Daten | IntPtr | Zeiger auf einen Puffer, der die Aufzeichnungsdaten enthält. |
| callbackData | PlayRecordCallback | Das Argument wird nicht verwendet. |

### Rückgabewert

Gibt true zurück, wenn Sie die Auflistung der Einträge fortsetzen möchten; andernfalls false.

### Siehe auch

* enum [EmfPlusRecordType](../../aspose.drawing.imaging/emfplusrecordtype/)
* delegate [PlayRecordCallback](../../aspose.drawing.imaging/playrecordcallback/)
* class [Graphics](../graphics/)
* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


