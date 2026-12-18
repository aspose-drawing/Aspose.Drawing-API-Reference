---
title: "Estructura SizeF"
second_title: "Referencia de API de Aspose.Drawing para .NET"
description: "Estructura System.Drawing.SizeF. Almacena un par ordenado de números de punto flotante, típicamente el ancho y la altura de un rectángulo."
type: docs
weight: 1050
url: /es/net/system.drawing/sizef/
---
## SizeF structure

Almacena un par ordenado de números de punto flotante, típicamente el ancho y la altura de un rectángulo.

```csharp
public struct SizeF : IEquatable<SizeF>
```

## Constructores

| Nombre | Descripción |
| --- | --- |
| [SizeF](sizef/#constructor_1)(PointF) | Inicializa una nueva instancia de la estructura `SizeF`. |
| [SizeF](sizef/#constructor_2)(SizeF) | Inicializa una nueva instancia de la estructura `SizeF`. |
| [SizeF](sizef/#constructor)(float, float) | Inicializa una nueva instancia de la estructura SizeF a partir de las dimensiones especificadas. |

## Propiedades

| Nombre | Descripción |
| --- | --- |
| [Height](../../system.drawing/sizef/height/) { get; set; } | Obtiene o establece el componente vertical de esta estructura SizeF. |
| [IsEmpty](../../system.drawing/sizef/isempty/) { get; } | Obtiene un valor que indica si esta estructura SizeF tiene ancho y alto cero. |
| [Width](../../system.drawing/sizef/width/) { get; set; } | Obtiene o establece el componente horizontal de esta estructura SizeF. |

## Métodos

| Nombre | Descripción |
| --- | --- |
| static [Add](../../system.drawing/sizef/add/)(SizeF, SizeF) | Suma el ancho y alto de una estructura SizeF al ancho y alto de otra estructura SizeF. |
| static [Subtract](../../system.drawing/sizef/subtract/)(SizeF, SizeF) | Resta el ancho y alto de una estructura SizeF del ancho y alto de otra estructura SizeF. |
| override [Equals](../../system.drawing/sizef/equals/#equals_1)(object) | Comprueba si el objeto especificado es una estructura SizeF con las mismas dimensiones que esta estructura SizeF. |
| [Equals](../../system.drawing/sizef/equals/#equals)(SizeF) | Comprueba si otra estructura `SizeF` tiene el mismo tamaño que esta estructura `SizeF`. |
| override [GetHashCode](../../system.drawing/sizef/gethashcode/)() | Devuelve un código hash para esta estructura SizeF. |
| [ToPointF](../../system.drawing/sizef/topointf/)() | Convierte una estructura SizeF a una estructura PointF. |
| [ToSize](../../system.drawing/sizef/tosize/)() | Convierte una estructura SizeF a una estructura Size. |
| override [ToString](../../system.drawing/sizef/tostring/)() | Convierte los atributos de este `SizeF` a una cadena legible por humanos. |
| [operator +](../../system.drawing/sizef/op_addition/) | Suma el ancho y alto de una estructura SizeF al ancho y alto de otra estructura SizeF. |
| [operator /](../../system.drawing/sizef/op_division/) | Divide `SizeF` por un Single produciendo `SizeF`. |
| [operator ==](../../system.drawing/sizef/op_equality/) | Comprueba si dos estructuras SizeF son iguales. |
| [explicit operator](../../system.drawing/sizef/op_explicit/) | Convierte el `SizeF` especificado a un [`PointF`](../pointf/). |
| [operator !=](../../system.drawing/sizef/op_inequality/) | Comprueba si dos estructuras SizeF son diferentes. |
| [operator *](../../system.drawing/sizef/op_multiply/#op_multiply) | Multiplica `SizeF` por un Single produciendo `SizeF`. (2 operadores) |
| [operator -](../../system.drawing/sizef/op_subtraction/) | Resta el ancho y alto de una estructura SizeF del ancho y alto de otra estructura SizeF. |

## Campos

| Nombre | Descripción |
| --- | --- |
| static readonly [Empty](../../system.drawing/sizef/empty/) | Obtiene una estructura SizeF que tiene valores de altura y ancho de 0. |

### Ver también

* namespace [System.Drawing](../../system.drawing/)
* assembly [Aspose.Drawing](../../)


