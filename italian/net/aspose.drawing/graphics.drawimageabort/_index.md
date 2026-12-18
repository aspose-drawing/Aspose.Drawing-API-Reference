---
title: "Delegate Graphics.DrawImageAbort"
second_title: "Riferimento API di Aspose.Drawing per .NET"
description: "Fornisce un metodo di callback per decidere quando il metodo DrawImage dovrebbe annullare prematuramente l'esecuzione e interrompere il disegno di un'immagine"
type: docs
weight: 510
url: /it/net/aspose.drawing/graphics.drawimageabort/
---
## Graphics.DrawImageAbort delegate

Fornisce un metodo di callback per decidere quando il metodo [`DrawImage`](../graphics/drawimage/) dovrebbe annullare prematuramente l'esecuzione e interrompere il disegno di un'immagine.

```csharp
public delegate bool DrawImageAbort(IntPtr callbackdata);
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| callbackdata | IntPtr | Puntatore interno che specifica i dati per il metodo di callback. Questo parametro non è passato da tutte le sovraccariche del metodo [`DrawImage`](../graphics/drawimage/). È possibile verificare la sua assenza controllando il valore Zero. |

### Valore di ritorno

Questo metodo restituisce true se decide che il metodo [`DrawImage`](../graphics/drawimage/) dovrebbe interrompere prematuramente l'esecuzione. Altrimenti restituisce false per indicare che il metodo [`DrawImage`](../graphics/drawimage/) dovrebbe continuare l'esecuzione.

### Vedi anche

* class [Graphics](../graphics/)
* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


