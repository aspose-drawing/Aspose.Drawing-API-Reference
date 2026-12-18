---
title: "Bitmap.Clone"
second_title: "Riferimento API di Aspose.Drawing per .NET"
description: "Metodo Bitmap. Crea una copia della sezione di questo Bitmap definita dalla struttura Rectangle e con una enumerazione PixelFormat specificata."
type: docs
weight: 100
url: /it/net/aspose.drawing/bitmap/clone/
---
## Clone(Rectangle, PixelFormat) {#clone}

Crea una copia della sezione di questa Bitmap definita dalla struttura Rectangle e con una enumerazione PixelFormat specificata.

```csharp
public Bitmap Clone(Rectangle rect, PixelFormat format)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| rect | Rectangle | Definisce la porzione di questo Bitmap da copiare. Le coordinate sono relative a questo Bitmap. |
| formato | PixelFormat | Specifica l'enumerazione PixelFormat per il Bitmap di destinazione. |

### Valore di ritorno

Il nuovo Bitmap che questo metodo crea.

### Vedi anche

* struct [Rectangle](../../rectangle/)
* enum [PixelFormat](../../../aspose.drawing.imaging/pixelformat/)
* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Clone(RectangleF, PixelFormat) {#clone_1}

Crea una copia della sezione di questa Bitmap definita con una enumerazione PixelFormat specificata.

```csharp
public Bitmap Clone(RectangleF rect, PixelFormat format)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| rect | RectangleF | Definisce la porzione di questo Bitmap da copiare. |
| formato | PixelFormat | Specifica l'enumerazione PixelFormat per il Bitmap di destinazione. |

### Valore di ritorno

Il Bitmap che questo metodo crea.

### Eccezioni

| eccezione | condizione |
| --- | --- |
| OutOfMemoryException | *rect* è al di fuori dei limiti del bitmap sorgente. |
| ArgumentException | L'altezza o la larghezza di *rect* è 0. |

### Vedi anche

* struct [RectangleF](../../rectanglef/)
* enum [PixelFormat](../../../aspose.drawing.imaging/pixelformat/)
* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)


