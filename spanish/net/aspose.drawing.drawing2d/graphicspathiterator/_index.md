---
title: "Clase GraphicsPathIterator"
second_title: "Referencia de API de Aspose.Drawing para .NET"
description: "Clase Aspose.Drawing.Drawing2D.GraphicsPathIterator. Proporciona la capacidad de iterar a través de subrutas en un GraphicsPath y probar los tipos de formas contenidas en cada subruta. Esta clase no puede heredarse"
type: docs
weight: 240
url: /es/net/aspose.drawing.drawing2d/graphicspathiterator/
---
## GraphicsPathIterator class

Proporciona la capacidad de iterar a través de subrutas en un GraphicsPath y probar los tipos de formas contenidas en cada subruta. Esta clase no puede heredarse.

```csharp
public sealed class GraphicsPathIterator : IDisposable
```

## Constructores

| Nombre | Descripción |
| --- | --- |
| [GraphicsPathIterator](graphicspathiterator/)(GraphicsPath) | Inicializa una nueva instancia de la clase `GraphicsPathIterator`. |

## Propiedades

| Nombre | Descripción |
| --- | --- |
| [Count](../../aspose.drawing.drawing2d/graphicspathiterator/count/) { get; } | Obtiene el número de puntos en la ruta. |
| [SubpathCount](../../aspose.drawing.drawing2d/graphicspathiterator/subpathcount/) { get; } | Obtiene el número de subrutas en la ruta. |

## Métodos

| Nombre | Descripción |
| --- | --- |
| [CopyData](../../aspose.drawing.drawing2d/graphicspathiterator/copydata/)(ref PointF[], ref byte[], int, int) | Copia la propiedad GraphicsPath.PathPoints y los arreglos de la propiedad GraphicsPath.PathTypes del [`GraphicsPath`](../graphicspath/) asociado en los dos arreglos especificados. |
| [Dispose](../../aspose.drawing.drawing2d/graphicspathiterator/dispose/)() | Ejecuta tareas definidas por la aplicación asociadas con liberar, liberar o restablecer recursos no administrados. |
| [Enumerate](../../aspose.drawing.drawing2d/graphicspathiterator/enumerate/)(ref PointF[], ref byte[]) | Copia la propiedad GraphicsPath.PathPoints y los arreglos de la propiedad GraphicsPath.PathTypes del [`GraphicsPath`](../graphicspath/) asociado en los dos arreglos especificados. |
| [HasCurve](../../aspose.drawing.drawing2d/graphicspathiterator/hascurve/)() | Indica si la ruta asociada con este `GraphicsPathIterator` contiene una curva. |
| [NextMarker](../../aspose.drawing.drawing2d/graphicspathiterator/nextmarker/#nextmarker)(GraphicsPath) | Este objeto `GraphicsPathIterator` tiene un objeto [`GraphicsPath`](../graphicspath/) asociado. Este método avanza el [`GraphicsPath`](../graphicspath/) asociado al siguiente marcador en su ruta y copia todos los puntos contenidos entre el marcador actual y el siguiente marcador (o el final de la ruta) a un segundo objeto [`GraphicsPath`](../graphicspath/) pasado como parámetro. |
| [NextMarker](../../aspose.drawing.drawing2d/graphicspathiterator/nextmarker/#nextmarker_1)(out int, out int) | Avanza el `GraphicsPathIterator` al siguiente marcador en la ruta y devuelve los índices de inicio y fin mediante los parámetros [out]. |
| [NextPathType](../../aspose.drawing.drawing2d/graphicspathiterator/nextpathtype/)(out byte, out int, out int) | Obtiene el índice de inicio y el índice de fin del siguiente grupo de puntos de datos que todos tienen el mismo tipo. |
| [NextSubpath](../../aspose.drawing.drawing2d/graphicspathiterator/nextsubpath/#nextsubpath)(GraphicsPath, out bool) | Obtiene la siguiente figura (subruta) de la ruta asociada de este `GraphicsPathIterator`. |
| [NextSubpath](../../aspose.drawing.drawing2d/graphicspathiterator/nextsubpath/#nextsubpath_1)(out int, out int, out bool) | Mueve el `GraphicsPathIterator` a la siguiente subruta en la ruta. Los índices de inicio y fin de la siguiente subruta se encuentran en los parámetros [out]. |
| [Rewind](../../aspose.drawing.drawing2d/graphicspathiterator/rewind/)() | Rebobina este `GraphicsPathIterator` al comienzo de su ruta asociada. |

### Ver también

* namespace [Aspose.Drawing.Drawing2D](../../aspose.drawing.drawing2d/)
* assembly [Aspose.Drawing.Common](../../)


