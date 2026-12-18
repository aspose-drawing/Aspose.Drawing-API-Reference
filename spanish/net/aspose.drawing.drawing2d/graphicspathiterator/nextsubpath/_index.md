---
title: "GraphicsPathIterator.NextSubpath"
second_title: "Referencia de API de Aspose.Drawing para .NET"
description: "Método GraphicsPathIterator. Mueve el GraphicsPathIterator al siguiente subruta en la ruta. El índice de inicio y el índice de fin del siguiente subruta se encuentran en los parámetros out"
type: docs
weight: 100
url: /es/net/aspose.drawing.drawing2d/graphicspathiterator/nextsubpath/
---
## NextSubpath(out int, out int, out bool) {#nextsubpath_1}

Mueve el [`GraphicsPathIterator`](../) al siguiente subruta en la ruta. El índice de inicio y el índice de fin del siguiente subruta están contenidos en los parámetros [out].

```csharp
public int NextSubpath(out int startIndex, out int endIndex, out bool isClosed)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| startIndex | Int32& | [out] Recibe el índice de inicio del siguiente subruta. |
| endIndex | Int32& | [out] Recibe el índice de fin del siguiente subruta. |
| isClosed | Boolean& | [out] Indica si la subruta está cerrada. |

### Valor de retorno

El número de puntos de datos en la figura (subruta) recuperada. Si no hay más figuras que recuperar, se devuelve cero.

### Ver también

* class [GraphicsPathIterator](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspathiterator/)
* assembly [Aspose.Drawing.Common](../../../)

---

## NextSubpath(GraphicsPath, out bool) {#nextsubpath}

Obtiene la siguiente figura (subruta) de la ruta asociada a este [`GraphicsPathIterator`](../).

```csharp
public int NextSubpath(GraphicsPath path, out bool isClosed)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| path | GraphicsPath | Un [`GraphicsPath`](../../graphicspath/) que debe tener sus puntos de datos configurados para coincidir con los puntos de datos de la figura (subruta) recuperada para este iterador. |
| isClosed | Boolean& | [out] Indica si la subruta actual está cerrada. Es verdadero si la figura está cerrada, de lo contrario es falso. |

### Valor de retorno

El número de puntos de datos en la figura (subruta) recuperada. Si no hay más figuras que recuperar, se devuelve cero.

### Ver también

* class [GraphicsPath](../../graphicspath/)
* class [GraphicsPathIterator](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspathiterator/)
* assembly [Aspose.Drawing.Common](../../../)


