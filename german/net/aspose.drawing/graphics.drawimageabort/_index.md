---
title: "Delegat Graphics.DrawImageAbort"
second_title: "Aspose.Drawing für .NET API-Referenz"
description: "Stellt eine Rückrufmethode bereit, um zu entscheiden, wann die DrawImage-Methode die Ausführung vorzeitig abbrechen und das Zeichnen eines Bildes stoppen soll."
type: docs
weight: 510
url: /de/net/aspose.drawing/graphics.drawimageabort/
---
## Graphics.DrawImageAbort delegate

Stellt eine Rückrufmethode bereit, um zu entscheiden, wann die [`DrawImage`](../graphics/drawimage/) Methode die Ausführung vorzeitig abbrechen und das Zeichnen eines Bildes stoppen soll.

```csharp
public delegate bool DrawImageAbort(IntPtr callbackdata);
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| callbackdata | IntPtr | Interner Zeiger, der Daten für die Rückrufmethode angibt. Dieser Parameter wird nicht von allen Überladungen der [`DrawImage`](../graphics/drawimage/) übergeben. Sie können auf seine Abwesenheit prüfen, indem Sie den Wert Null überprüfen. |

### Rückgabewert

Diese Methode gibt true zurück, wenn sie entscheidet, dass die [`DrawImage`](../graphics/drawimage/) Methode die Ausführung vorzeitig stoppen soll. Andernfalls gibt sie false zurück, um anzuzeigen, dass die [`DrawImage`](../graphics/drawimage/) Methode die Ausführung fortsetzen soll.

### Siehe auch

* class [Graphics](../graphics/)
* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


