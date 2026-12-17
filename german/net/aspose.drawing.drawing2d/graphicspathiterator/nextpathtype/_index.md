---
title: "GraphicsPathIterator.NextPathType"
second_title: "Aspose.Drawing für .NET API-Referenz"
description: "GraphicsPathIterator-Methode. Gibt den Startindex und den Endindex der nächsten Gruppe von Datenpunkten zurück, die alle denselben Typ haben."
type: docs
weight: 90
url: /de/net/aspose.drawing.drawing2d/graphicspathiterator/nextpathtype/
---
## GraphicsPathIterator.NextPathType method

Ermittelt den Startindex und den Endindex der nächsten Gruppe von Datenpunkten, die alle denselben Typ haben.

```csharp
public int NextPathType(out byte pathType, out int startIndex, out int endIndex)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| pathType | Byte& | [out] Empfängt den Punkttyp, der von allen Punkten in der Gruppe gemeinsam verwendet wird. Mögliche Typen können aus der PathPointType‑Aufzählung abgerufen werden. |
| startIndex | Int32& | [out] Empfängt den Startindex der Punktgruppe. |
| endIndex | Int32& | [out] Empfängt den Endindex der Punktgruppe. |

### Rückgabewert

Diese Methode gibt die Anzahl der Datenpunkte in der Gruppe zurück. Wenn im Pfad keine weiteren Gruppen mehr vorhanden sind, gibt diese Methode 0 zurück.

### Siehe auch

* class [GraphicsPathIterator](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspathiterator/)
* assembly [Aspose.Drawing.Common](../../../)


