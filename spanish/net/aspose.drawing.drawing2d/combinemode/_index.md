---
title: "Enumeración CombineMode"
second_title: "Referencia de API de Aspose.Drawing para .NET"
description: "Enumeración Aspose.Drawing.Drawing2D.CombineMode. Especifica cómo se pueden combinar diferentes regiones de recorte"
type: docs
weight: 130
url: /es/net/aspose.drawing.drawing2d/combinemode/
---
## CombineMode enumeration

Especifica cómo se pueden combinar diferentes regiones de recorte.

```csharp
public enum CombineMode
```

### Valores

| Nombre | Valor | Descripción |
| --- | --- | --- |
| Replace | `0` | Una región de recorte es reemplazada por otra. |
| Intersect | `1` | Dos regiones de recorte se combinan tomando su intersección. |
| Union | `2` | Dos regiones de recorte se combinan tomando la unión de ambas. |
| Xor | `3` | Dos regiones de recorte se combinan tomando solo las áreas encerradas por una u otra región, pero no ambas. |
| Exclude | `4` | Especifica que la región existente es reemplazada por el resultado de la nueva región siendo eliminada de la región existente. Dicho de otro modo, la nueva región se excluye de la región existente. |
| Complement | `5` | Especifica que la región existente se reemplaza por el resultado de eliminar la región existente de la nueva región. Dicho de otro modo, la región existente se excluye de la nueva región. |

### Ver también

* namespace [Aspose.Drawing.Drawing2D](../../aspose.drawing.drawing2d/)
* assembly [Aspose.Drawing.Common](../../)


