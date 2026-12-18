---
title: "Estructura RectangleF"
second_title: "Referencia de API de Aspose.Drawing para .NET"
description: "Aspose.Drawing.RectangleF struct. Almacena un conjunto de cuatro números de punto flotante que representan la ubicación y el tamaño de un rectángulo. Para funciones de región más avanzadas, use un objeto Region."
type: docs
weight: 1010
url: /es/net/aspose.drawing/rectanglef/
---
## RectangleF structure

Almacena un conjunto de cuatro números de punto flotante que representan la ubicación y el tamaño de un rectángulo. Para funciones de región más avanzadas, use un objeto Region.

```csharp
public struct RectangleF : IEquatable<RectangleF>
```

## Constructores

| Nombre | Descripción |
| --- | --- |
| [RectangleF](rectanglef/#constructor)(PointF, SizeF) | Inicializa una nueva instancia de la estructura RectangleF con la ubicación y el tamaño especificados. |
| [RectangleF](rectanglef/#constructor_1)(float, float, float, float) | Inicializa una nueva instancia de la estructura RectangleF con la ubicación y el tamaño especificados. |

## Propiedades

| Nombre | Descripción |
| --- | --- |
| [Bottom](../../aspose.drawing/rectanglef/bottom/) { get; } | Obtiene la coordenada y que es la suma de Y y Height de esta estructura RectangleF. |
| [Height](../../aspose.drawing/rectanglef/height/) { get; set; } | Obtiene o establece la altura de esta estructura RectangleF. |
| [IsEmpty](../../aspose.drawing/rectanglef/isempty/) { get; } | Obtiene un valor que indica si la propiedad Width o Height de este RectangleF tiene un valor de cero. |
| [Left](../../aspose.drawing/rectanglef/left/) { get; } | Obtiene la coordenada x del borde izquierdo de esta estructura RectangleF. |
| [Location](../../aspose.drawing/rectanglef/location/) { get; set; } | Obtiene o establece las coordenadas de la esquina superior izquierda de esta estructura RectangleF. |
| [Right](../../aspose.drawing/rectanglef/right/) { get; } | Obtiene la coordenada x que es la suma de X y Width de esta estructura RectangleF. |
| [Size](../../aspose.drawing/rectanglef/size/) { get; set; } | Obtiene o establece el tamaño de este RectangleF. |
| [Top](../../aspose.drawing/rectanglef/top/) { get; } | Obtiene la coordenada y del borde superior de esta estructura RectangleF. |
| [Width](../../aspose.drawing/rectanglef/width/) { get; set; } | Obtiene o establece el ancho de esta estructura RectangleF. |
| [X](../../aspose.drawing/rectanglef/x/) { get; set; } | Obtiene o establece la coordenada x de la esquina superior izquierda de esta estructura RectangleF. |
| [Y](../../aspose.drawing/rectanglef/y/) { get; set; } | Obtiene o establece la coordenada x de la esquina superior izquierda de esta estructura RectangleF. |

## Métodos

| Nombre | Descripción |
| --- | --- |
| static [FromLTRB](../../aspose.drawing/rectanglef/fromltrb/)(float, float, float, float) | Crea una estructura RectangleF con la esquina superior izquierda y la esquina inferior derecha en las ubicaciones especificadas. |
| static [Inflate](../../aspose.drawing/rectanglef/inflate/)(RectangleF, float, float) | Crea y devuelve una copia inflada de la estructura RectangleF especificada. La copia se infla en la cantidad especificada. El rectángulo original permanece sin modificar. |
| static [Intersect](../../aspose.drawing/rectanglef/intersect/)(RectangleF, RectangleF) | Devuelve una estructura RectangleF que representa la intersección de dos rectángulos. Si no hay intersección, se devuelve un RectangleF vacío. |
| static [Union](../../aspose.drawing/rectanglef/union/)(RectangleF, RectangleF) | Crea el tercer rectángulo más pequeño posible que pueda contener ambos rectángulos que forman una unión. |
| [Contains](../../aspose.drawing/rectanglef/contains/#contains)(PointF) | Determina si el punto especificado está contenido dentro de esta estructura RectangleF. |
| [Contains](../../aspose.drawing/rectanglef/contains/#contains_1)(RectangleF) | Determina si la región rectangular representada por *rect* está completamente contenida dentro de esta estructura RectangleF. |
| [Contains](../../aspose.drawing/rectanglef/contains/#contains_2)(float, float) | Determina si el punto especificado está contenido dentro de esta estructura RectangleF. |
| override [Equals](../../aspose.drawing/rectanglef/equals/#equals_1)(object) | Determina si el Object especificado es igual a esta instancia. |
| [Equals](../../aspose.drawing/rectanglef/equals/#equals)(RectangleF) | Prueba si otra estructura `RectangleF` tiene la misma ubicación y tamaño que esta estructura `RectangleF`. |
| override [GetHashCode](../../aspose.drawing/rectanglef/gethashcode/)() | Devuelve un código hash para esta instancia. |
| [Inflate](../../aspose.drawing/rectanglef/inflate/#inflate)(SizeF) | Infla este RectangleF en la cantidad especificada. |
| [Inflate](../../aspose.drawing/rectanglef/inflate/#inflate_1)(float, float) | Infla esta estructura RectangleF en la cantidad especificada. |
| [Intersect](../../aspose.drawing/rectanglef/intersect/)(RectangleF) | Reemplaza esta estructura RectangleF con la intersección de ella misma y la estructura RectangleF especificada. |
| [IntersectsWith](../../aspose.drawing/rectanglef/intersectswith/)(RectangleF) | Determina si este rectángulo intersecta con *rect*. |
| [Offset](../../aspose.drawing/rectanglef/offset/#offset)(PointF) | Ajusta la ubicación de este rectángulo en la cantidad especificada. |
| [Offset](../../aspose.drawing/rectanglef/offset/#offset_1)(float, float) | Ajusta la ubicación de este rectángulo en la cantidad especificada. |
| override [ToString](../../aspose.drawing/rectanglef/tostring/)() | Convierte los atributos de este [`Rectangle`](../rectangle/) a una cadena legible por humanos. |
| [operator ==](../../aspose.drawing/rectanglef/op_equality/) | Prueba si dos estructuras RectangleF tienen la misma ubicación y tamaño. |
| [implicit operator](../../aspose.drawing/rectanglef/op_implicit/) | Convierte la estructura Rectangle especificada a una estructura RectangleF. |
| [operator !=](../../aspose.drawing/rectanglef/op_inequality/) | Prueba si dos estructuras RectangleF difieren en ubicación o tamaño. |

## Campos

| Nombre | Descripción |
| --- | --- |
| static readonly [Empty](../../aspose.drawing/rectanglef/empty/) | Representa una instancia de la clase RectangleF con sus miembros sin inicializar. |

### Ver también

* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


