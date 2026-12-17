---
title: "Enum CombineMode"
second_title: "Aspose.Drawing für .NET API-Referenz"
description: "Aspose.Drawing.Drawing2D.CombineMode Enum. Gibt an, wie verschiedene Clipping-Regionen kombiniert werden können."
type: docs
weight: 130
url: /de/net/aspose.drawing.drawing2d/combinemode/
---
## CombineMode enumeration

Gibt an, wie verschiedene Clipping‑Regionen kombiniert werden können.

```csharp
public enum CombineMode
```

### Werte

| Name | Wert | Beschreibung |
| --- | --- | --- |
| Replace | `0` | Eine Clipping-Region wird durch eine andere ersetzt. |
| Intersect | `1` | Zwei Clipping-Regionen werden durch Bilden ihrer Schnittmenge kombiniert. |
| Union | `2` | Zwei Clipping-Regionen werden durch Bilden ihrer Vereinigung kombiniert. |
| Xor | `3` | Zwei Clipping-Regionen werden kombiniert, indem nur die Flächen genommen werden, die von einer der beiden Regionen eingeschlossen sind, jedoch nicht von beiden. |
| Exclude | `4` | Gibt an, dass die vorhandene Region durch das Ergebnis ersetzt wird, das entsteht, wenn die neue Region von der vorhandenen Region entfernt wird. Anders ausgedrückt, die neue Region wird von der vorhandenen Region ausgeschlossen. |
| Complement | `5` | Gibt an, dass die vorhandene Region durch das Ergebnis ersetzt wird, das entsteht, wenn die vorhandene Region von der neuen Region entfernt wird. Anders ausgedrückt, die vorhandene Region wird von der neuen Region ausgeschlossen. |

### Siehe auch

* namespace [Aspose.Drawing.Drawing2D](../../aspose.drawing.drawing2d/)
* assembly [Aspose.Drawing.Common](../../)


