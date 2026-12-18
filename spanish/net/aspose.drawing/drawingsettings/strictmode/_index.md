---
title: "DrawingSettings.StrictMode"
second_title: "Referencia de API de Aspose.Drawing para .NET"
description: "Propiedad DrawingSettings. Obtiene o establece un valor que indica si la captura más estricta de características no implementadas está habilitada"
type: docs
weight: 10
url: /es/net/aspose.drawing/drawingsettings/strictmode/
---
## DrawingSettings.StrictMode property

Obtiene o establece un valor que indica si la captura más estricta de funciones no implementadas está habilitada.

```csharp
public static bool StrictMode { get; set; }
```

## Observaciones

Si se establece en true, en caso de usar características/parametros que no funcionan correctamente en la implementación actual, la biblioteca lanzará NotImplementedException. Si se establece en false, algunos parámetros pueden ser ignorados para permitir que el programa del usuario funcione. En ese caso, los resultados del dibujo pueden verse diferentes en comparación con GDI+.

### Ver también

* class [DrawingSettings](../)
* namespace [Aspose.Drawing](../../drawingsettings/)
* assembly [Aspose.Drawing.Common](../../../)


