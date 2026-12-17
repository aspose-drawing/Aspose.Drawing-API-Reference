---
title: "Enum ImageLockMode"
second_title: "Aspose.Drawing für .NET API-Referenz"
description: "Aspose.Drawing.Imaging.ImageLockMode enum. Gibt an, welche Flags an den flags-Parameter der LockBits-Methode übergeben werden. Die LockBits-Methode sperrt einen Teil eines Bildes, sodass Sie die Pixeldaten lesen oder schreiben können."
type: docs
weight: 750
url: /de/net/aspose.drawing.imaging/imagelockmode/
---
## ImageLockMode enumeration

Gibt an, welche Flags an den flags-Parameter der [`LockBits`](../../aspose.drawing/bitmap/lockbits/)‑Methode übergeben werden. Die [`LockBits`](../../aspose.drawing/bitmap/lockbits/)‑Methode sperrt einen Teil eines Bildes, sodass Sie die Pixeldaten lesen oder schreiben können.

```csharp
public enum ImageLockMode
```

### Werte

| Name | Wert | Beschreibung |
| --- | --- | --- |
| ReadOnly | `1` | Gibt an, dass ein Teil des Bildes zum Lesen gesperrt ist. |
| WriteOnly | `2` | Gibt an, dass ein Teil des Bildes zum Schreiben gesperrt ist. |
| ReadWrite | `3` | Gibt an, dass ein Teil des Bildes zum Lesen oder Schreiben gesperrt ist. |
| UserInputBuffer | `4` | Gibt an, dass der Puffer, der zum Lesen oder Schreiben von Pixeldaten verwendet wird, vom Benutzer zugewiesen wird. Wenn dieses Flag gesetzt ist, dient der *flags*-Parameter der [`LockBits`](../../aspose.drawing/bitmap/lockbits/)‑Methode als Eingabeparameter (und möglicherweise auch als Ausgabeparameter). Wenn dieses Flag gelöscht wird, dient der *flags*-Parameter nur als Ausgabeparameter. |

### Siehe auch

* namespace [Aspose.Drawing.Imaging](../../aspose.drawing.imaging/)
* assembly [Aspose.Drawing.Common](../../)


