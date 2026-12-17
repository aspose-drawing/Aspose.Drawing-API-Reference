---
title: "GraphicsPathIterator.NextSubpath"
second_title: "Aspose.Drawing für .NET API-Referenz"
description: "GraphicsPathIterator-Methode. Verschiebt den GraphicsPathIterator zum nächsten Teilpfad im Pfad. Der Start- und Endindex des nächsten Teilpfads sind in den out-Parametern enthalten."
type: docs
weight: 100
url: /de/net/aspose.drawing.drawing2d/graphicspathiterator/nextsubpath/
---
## NextSubpath(out int, out int, out bool) {#nextsubpath_1}

Verschiebt den [`GraphicsPathIterator`](../) zum nächsten Teilpfad im Pfad. Der Start- und Endindex des nächsten Teilpfads sind in den [out]-Parametern enthalten.

```csharp
public int NextSubpath(out int startIndex, out int endIndex, out bool isClosed)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| startIndex | Int32& | [out] Empfängt den Startindex des nächsten Teilpfads. |
| endIndex | Int32& | [out] Empfängt den Endindex des nächsten Teilpfads. |
| isClosed | Boolean& | [out] Gibt an, ob der Teilpfad geschlossen ist. |

### Rückgabewert

Die Anzahl der Datenpunkte in der abgerufenen Figur (Teilpfad). Wenn keine weiteren Figuren mehr abgerufen werden können, wird 0 zurückgegeben.

### Siehe auch

* class [GraphicsPathIterator](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspathiterator/)
* assembly [Aspose.Drawing.Common](../../../)

---

## NextSubpath(GraphicsPath, out bool) {#nextsubpath}

Ruft die nächste Figur (Teilpfad) aus dem zugehörigen Pfad dieses [`GraphicsPathIterator`](../) ab.

```csharp
public int NextSubpath(GraphicsPath path, out bool isClosed)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| path | GraphicsPath | Ein [`GraphicsPath`](../../graphicspath/), dessen Datenpunkte so gesetzt werden, dass sie den Datenpunkten der abgerufenen Figur (Teilpfad) für diesen Iterator entsprechen. |
| isClosed | Boolean& | [out] Gibt an, ob der aktuelle Teilpfad geschlossen ist. Er ist true, wenn die Figur geschlossen ist, andernfalls false. |

### Rückgabewert

Die Anzahl der Datenpunkte in der abgerufenen Figur (Teilpfad). Wenn keine weiteren Figuren mehr abgerufen werden können, wird 0 zurückgegeben.

### Siehe auch

* class [GraphicsPath](../../graphicspath/)
* class [GraphicsPathIterator](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspathiterator/)
* assembly [Aspose.Drawing.Common](../../../)


