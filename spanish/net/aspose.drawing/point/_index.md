---
title: "Estructura Point"
second_title: "Referencia de API de Aspose.Drawing para .NET"
description: "Estructura Aspose.Drawing.Point. Representa un par ordenado de coordenadas enteras x e y que define un punto en un plano bidimensional"
type: docs
weight: 900
url: /es/net/aspose.drawing/point/
---
## Point structure

Representa un par ordenado de coordenadas x e y enteras que define un punto en un plano bidimensional.

```csharp
public struct Point : IEquatable<Point>
```

## Constructores

| Nombre | Descripción |
| --- | --- |
| [Point](point/#constructor_1)(int) | Inicializa una nueva instancia de la estructura `Point` usando coordenadas especificadas por un valor entero. |
| [Point](point/#constructor)(Size) | Inicializa una nueva instancia de la estructura `Point` a partir de un [`Size`](../size/). |
| [Point](point/#constructor_2)(int, int) | Inicializa una nueva instancia de la estructura `Point` con las coordenadas especificadas. |

## Propiedades

| Nombre | Descripción |
| --- | --- |
| [IsEmpty](../../aspose.drawing/point/isempty/) { get; } | Obtiene un valor que indica si este Point está vacío. |
| [X](../../aspose.drawing/point/x/) { get; set; } | Obtiene o establece la coordenada x de este Point. |
| [Y](../../aspose.drawing/point/y/) { get; set; } | Obtiene o establece la coordenada y de este Point. |

## Métodos

| Nombre | Descripción |
| --- | --- |
| static [Add](../../aspose.drawing/point/add/)(Point, Size) | Añade el Size especificado al Point especificado. |
| static [Ceiling](../../aspose.drawing/point/ceiling/)(PointF) | Convierte un [`PointF`](../pointf/) a un `Point` realizando una operación de techo en todas las coordenadas. |
| static [Round](../../aspose.drawing/point/round/)(PointF) | Convierte el PointF especificado a un objeto Point redondeando los valores del Point al entero más cercano. |
| static [Subtract](../../aspose.drawing/point/subtract/)(Point, Size) | Traslada un `Point` por el negativo de un [`Size`](../size/) dado. |
| static [Truncate](../../aspose.drawing/point/truncate/)(PointF) | Convierte un PointF a un Point realizando una operación de truncamiento en todas las coordenadas. |
| override [Equals](../../aspose.drawing/point/equals/#equals_1)(object) | Especifica si este Point contiene las mismas coordenadas que el Object especificado. |
| [Equals](../../aspose.drawing/point/equals/#equals)(Point) | Prueba si otra estructura `Point` tiene la misma ubicación que esta estructura `Point`. |
| override [GetHashCode](../../aspose.drawing/point/gethashcode/)() | Devuelve un código hash para este Point. |
| [Offset](../../aspose.drawing/point/offset/#offset)(Point) | Traslada este Point por el Point especificado. |
| [Offset](../../aspose.drawing/point/offset/#offset_1)(int, int) | Traslada este Point por la cantidad especificada. |
| override [ToString](../../aspose.drawing/point/tostring/)() | Convierte los atributos de este `Point` a una cadena legible por humanos. |
| [operator +](../../aspose.drawing/point/op_addition/) | Traslada un `Point` por un [`Size`](../size/) dado. |
| [operator ==](../../aspose.drawing/point/op_equality/) | Compara dos objetos Point. El resultado especifica si los valores de las propiedades X e Y de los dos objetos Point son iguales. |
| [explicit operator](../../aspose.drawing/point/op_explicit/) | Crea un [`Size`](../size/) con las coordenadas del `Point` especificado. |
| [implicit operator](../../aspose.drawing/point/op_implicit/) | Convierte la estructura Point especificada a una estructura PointF. |
| [operator !=](../../aspose.drawing/point/op_inequality/) | Compara dos objetos Point. El resultado especifica si los valores de las propiedades X o Y de los dos objetos Point son diferentes. |
| [operator -](../../aspose.drawing/point/op_subtraction/) | Traslada un `Point` por el negativo de un [`Size`](../size/) dado. |

## Campos

| Nombre | Descripción |
| --- | --- |
| static readonly [Empty](../../aspose.drawing/point/empty/) | Representa un Point que tiene los valores X e Y establecidos en cero. |

### Ver también

* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


