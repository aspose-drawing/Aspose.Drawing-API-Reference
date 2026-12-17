---
title: "GraphicsPathIterator.NextMarker"
second_title: "Aspose.Drawing für .NET API-Referenz"
description: "GraphicsPathIterator-Methode. Erhöht den GraphicsPathIterator zum nächsten Marker im Pfad und gibt die Start- und Stoppindizes über die out-Parameter zurück."
type: docs
weight: 80
url: /de/net/aspose.drawing.drawing2d/graphicspathiterator/nextmarker/
---
## NextMarker(out int, out int) {#nextmarker_1}

Erhöht den [`GraphicsPathIterator`](../) zum nächsten Marker im Pfad und gibt die Start- und Stoppindizes über die [out]-Parameter zurück.

```csharp
public int NextMarker(out int startIndex, out int endIndex)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| startIndex | Int32& | [out] Die an diesen Parameter übergebene Ganzzahlreferenz erhält den Index des Punktes, der einen Teilpfad startet. |
| endIndex | Int32& | [out] Die an diesen Parameter übergebene Ganzzahlreferenz erhält den Index des Punktes, der den Teilpfad beendet, auf den startIndex zeigt. |

### Rückgabewert

Die Anzahl der Punkte zwischen diesem Marker und dem nächsten.

### Siehe auch

* class [GraphicsPathIterator](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspathiterator/)
* assembly [Aspose.Drawing.Common](../../../)

---

## NextMarker(GraphicsPath) {#nextmarker}

Dieses [`GraphicsPathIterator`](../)-Objekt hat ein mit ihm verknüpftes [`GraphicsPath`](../../graphicspath/)-Objekt. Diese Methode erhöht das verknüpfte [`GraphicsPath`](../../graphicspath/) zum nächsten Marker in seinem Pfad und kopiert alle zwischen dem aktuellen Marker und dem nächsten Marker (oder dem Pfadende) enthaltenen Punkte in ein zweites [`GraphicsPath`](../../graphicspath/)-Objekt, das als Parameter übergeben wird.

```csharp
public int NextMarker(GraphicsPath path)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| path | GraphicsPath | Das [`GraphicsPath`](../../graphicspath/)-Objekt, in das die Punkte kopiert werden. |

### Rückgabewert

Die Anzahl der Punkte zwischen diesem Marker und dem nächsten.

### Siehe auch

* class [GraphicsPath](../../graphicspath/)
* class [GraphicsPathIterator](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspathiterator/)
* assembly [Aspose.Drawing.Common](../../../)


