---
title: "Delegate Graphics.DrawImageAbort"
second_title: "Referencia de API de Aspose.Drawing para .NET"
description: "Proporciona un método de devolución de llamada para decidir cuándo el método DrawImage debe cancelar prematuramente la ejecución y detener el dibujo de una imagen"
type: docs
weight: 510
url: /es/net/aspose.drawing/graphics.drawimageabort/
---
## Graphics.DrawImageAbort delegate

Proporciona un método de devolución de llamada para decidir cuándo el método [`DrawImage`](../graphics/drawimage/) debe cancelar prematuramente la ejecución y detener el dibujo de una imagen.

```csharp
public delegate bool DrawImageAbort(IntPtr callbackdata);
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| callbackdata | IntPtr | Puntero interno que especifica los datos para el método de devolución de llamada. Este parámetro no se pasa en todas las sobrecargas de [`DrawImage`](../graphics/drawimage/). Puede comprobar su ausencia verificando el valor Zero. |

### Valor de retorno

Este método devuelve true si decide que el método [`DrawImage`](../graphics/drawimage/) debe detener prematuramente la ejecución. De lo contrario, devuelve false para indicar que el método [`DrawImage`](../graphics/drawimage/) debe continuar la ejecución.

### Ver también

* class [Graphics](../graphics/)
* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


