---
title: "GraphicsPathIterator.NextPathType"
second_title: "Referencia de API de Aspose.Drawing para .NET"
description: "Método GraphicsPathIterator. Obtiene el índice inicial y el índice final del siguiente grupo de puntos de datos que comparten el mismo tipo"
type: docs
weight: 90
url: /es/net/aspose.drawing.drawing2d/graphicspathiterator/nextpathtype/
---
## GraphicsPathIterator.NextPathType method

Obtiene el índice de inicio y el índice de fin del siguiente grupo de puntos de datos que todos tienen el mismo tipo.

```csharp
public int NextPathType(out byte pathType, out int startIndex, out int endIndex)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| pathType | Byte& | [out] Recibe el tipo de punto compartido por todos los puntos del grupo. Los tipos posibles pueden obtenerse de la enumeración PathPointType. |
| startIndex | Int32& | [out] Recibe el índice inicial del grupo de puntos. |
| endIndex | Int32& | [out] Recibe el índice final del grupo de puntos. |

### Valor de retorno

Este método devuelve el número de puntos de datos en el grupo. Si no hay más grupos en la ruta, este método devuelve 0.

### Ver también

* class [GraphicsPathIterator](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspathiterator/)
* assembly [Aspose.Drawing.Common](../../../)


