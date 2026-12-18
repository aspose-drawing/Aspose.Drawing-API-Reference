---
title: "GraphicsPathIterator.NextMarker"
second_title: "Referencia de API de Aspose.Drawing para .NET"
description: "Método GraphicsPathIterator. Incrementa el GraphicsPathIterator al siguiente marcador en la ruta y devuelve los índices de inicio y fin mediante los parámetros de salida."
type: docs
weight: 80
url: /es/net/aspose.drawing.drawing2d/graphicspathiterator/nextmarker/
---
## NextMarker(out int, out int) {#nextmarker_1}

Incrementa el [`GraphicsPathIterator`](../) al siguiente marcador en la ruta y devuelve los índices de inicio y fin mediante los parámetros [out].

```csharp
public int NextMarker(out int startIndex, out int endIndex)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| startIndex | Int32& | [out] La referencia entera suministrada a este parámetro recibe el índice del punto que inicia una subruta. |
| endIndex | Int32& | [out] La referencia entera suministrada a este parámetro recibe el índice del punto que termina la subruta a la que apunta startIndex. |

### Valor de retorno

El número de puntos entre este marcador y el siguiente.

### Ver también

* class [GraphicsPathIterator](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspathiterator/)
* assembly [Aspose.Drawing.Common](../../../)

---

## NextMarker(GraphicsPath) {#nextmarker}

Este objeto [`GraphicsPathIterator`](../) tiene un objeto [`GraphicsPath`](../../graphicspath/) asociado. Este método incrementa el [`GraphicsPath`](../../graphicspath/) asociado al siguiente marcador en su ruta y copia todos los puntos contenidos entre el marcador actual y el siguiente marcador (o el final de la ruta) a un segundo objeto [`GraphicsPath`](../../graphicspath/) pasado como parámetro.

```csharp
public int NextMarker(GraphicsPath path)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| path | GraphicsPath | El objeto [`GraphicsPath`](../../graphicspath/) al que se copiarán los puntos. |

### Valor de retorno

El número de puntos entre este marcador y el siguiente.

### Ver también

* class [GraphicsPath](../../graphicspath/)
* class [GraphicsPathIterator](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspathiterator/)
* assembly [Aspose.Drawing.Common](../../../)


