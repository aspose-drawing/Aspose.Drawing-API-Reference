---
title: "Enum CopyPixelOperation"
second_title: "Aspose.Drawing für .NET API-Referenz"
description: "Aspose.Drawing.CopyPixelOperation‑Enum. Bestimmt, wie die Quellfarbe in einer Copy‑Pixel‑Operation mit der Ziel­farbe kombiniert wird, um eine endgültige Farbe zu erhalten."
type: docs
weight: 90
url: /de/net/aspose.drawing/copypixeloperation/
---
## CopyPixelOperation enumeration

Bestimmt, wie die Quellfarbe in einer Copy‑Pixel‑Operation mit der Ziel­farbe kombiniert wird, um eine endgültige Farbe zu erhalten.

```csharp
public enum CopyPixelOperation
```

### Werte

| Name | Wert | Beschreibung |
| --- | --- | --- |
| NoMirrorBitmap | `-2147483648` | Das Bitmap ist nicht gespiegelt. |
| Blackness | `66` | Der Zielbereich wird mit der Farbe gefüllt, die dem Index 0 in der physischen Palette zugeordnet ist. (Diese Farbe ist Schwarz für die Standard‑physische Palette.) |
| NotSourceErase | `1114278` | Die Quell‑ und Ziel­farben werden mit dem Booleschen `OR`‑Operator kombiniert, und die resultierende Farbe wird anschließend invertiert. |
| NotSourceCopy | `3342344` | Der invertierte Quellbereich wird in das Ziel kopiert. |
| SourceErase | `4457256` | Die invertierten Farben des Zielbereichs werden mit den Farben des Quellbereichs mittels des Booleschen `AND`‑Operators kombiniert. |
| DestinationInvert | `5570569` | Der Zielbereich wird invertiert. |
| PatInvert | `5898313` | Die Farben des aktuell im Ziel‑Device‑Context ausgewählten Pinsels werden mit den Farben des Zielbereichs mittels des Booleschen `XOR`‑Operators kombiniert. |
| SourceInvert | `6684742` | Die Farben der Quell‑ und Zielbereiche werden mittels des Booleschen `XOR`‑Operators kombiniert. |
| SourceAnd | `8913094` | Die Farben der Quell‑ und Zielbereiche werden mittels des Booleschen `AND`‑Operators kombiniert. |
| MergePaint | `12255782` | Die Farben des invertierten Quellbereichs werden mit den Farben des Zielbereichs mittels des Booleschen `OR`‑Operators zusammengeführt. |
| MergeCopy | `12583114` | Die Farben des Quellbereichs werden mit den Farben des im Ziel‑Device‑Context ausgewählten Pinsels mittels des Booleschen `AND`‑Operators zusammengeführt. |
| SourceCopy | `13369376` | Der Quellbereich wird direkt in den Zielbereich kopiert. |
| SourcePaint | `15597702` | Die Farben der Quell‑ und Zielbereiche werden mittels des Booleschen `OR`‑Operators kombiniert. |
| PatCopy | `15728673` | Der im Ziel‑Device‑Context aktuell ausgewählte Pinsel wird in das Ziel‑Bitmap kopiert. |
| PatPaint | `16452105` | Die Farben des im Ziel‑Device‑Context aktuell ausgewählten Pinsels werden mit den Farben des invertierten Quellbereichs mittels des Booleschen `OR`‑Operators kombiniert. Das Ergebnis dieser Operation wird mit den Farben des Zielbereichs mittels des Booleschen `OR`‑Operators kombiniert. |
| Whiteness | `16711778` | Der Zielbereich wird gefüllt, indem die mit Index 1 in der physischen Palette verbundene Farbe verwendet wird. (Diese Farbe ist für die Standard‑physische Palette weiß.) |
| CaptureBlt | `1073741824` | Fenster, die über Ihrem Fenster geschichtet sind, werden in das resultierende Bild einbezogen. Standardmäßig enthält das Bild nur Ihr Fenster. Beachten Sie, dass dies im Allgemeinen nicht für das Drucken von Geräte‑Kontexten verwendet werden kann. |

### Siehe auch

* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


