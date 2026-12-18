---
title: "Estructura Rectangle"
second_title: "Referencia de API de Aspose.Drawing para .NET"
description: "Aspose.Drawing.Rectangle struct. Almacena un conjunto de cuatro enteros que representan la ubicación y el tamaño de un rectángulo"
type: docs
weight: 1000
url: /es/net/aspose.drawing/rectangle/
---
## Rectangle structure

Almacena un conjunto de cuatro enteros que representan la ubicación y el tamaño de un rectángulo.

```csharp
public struct Rectangle : IEquatable<Rectangle>
```

## Constructores

| Nombre | Descripción |
| --- | --- |
| [Rectangle](rectangle/#constructor)(Point, Size) | Inicializa una nueva instancia de la estructura `Rectangle` con la ubicación y el tamaño especificados. |
| [Rectangle](rectangle/#constructor_1)(int, int, int, int) | Inicializa una nueva instancia de la estructura Rectangle con la ubicación y el tamaño especificados. |

## Propiedades

| Nombre | Descripción |
| --- | --- |
| [Bottom](../../aspose.drawing/rectangle/bottom/) { get; } | Obtiene la coordenada y que es la suma de los valores de las propiedades Y y Height de esta estructura Rectangle. |
| [Height](../../aspose.drawing/rectangle/height/) { get; set; } | Obtiene o establece la altura de esta estructura Rectangle. |
| [IsEmpty](../../aspose.drawing/rectangle/isempty/) { get; } | Obtiene un valor que indica si todas las propiedades numéricas de este `Rectangle` tienen valores cero. |
| [Left](../../aspose.drawing/rectangle/left/) { get; } | Obtiene la coordenada x del borde izquierdo de esta estructura Rectangle. |
| [Location](../../aspose.drawing/rectangle/location/) { get; set; } | Obtiene o establece las coordenadas de la esquina superior izquierda de esta estructura Rectangle. |
| [Right](../../aspose.drawing/rectangle/right/) { get; } | Obtiene la coordenada x que es la suma de los valores de las propiedades X y Width de esta estructura Rectangle. |
| [Size](../../aspose.drawing/rectangle/size/) { get; set; } | Obtiene o establece el tamaño de este Rectangle. |
| [Top](../../aspose.drawing/rectangle/top/) { get; } | Obtiene la coordenada y del borde superior de esta estructura Rectangle. |
| [Width](../../aspose.drawing/rectangle/width/) { get; set; } | Obtiene o establece el ancho de esta estructura Rectangle. |
| [X](../../aspose.drawing/rectangle/x/) { get; set; } | Obtiene o establece la coordenada x de la esquina superior izquierda de esta estructura Rectangle. |
| [Y](../../aspose.drawing/rectangle/y/) { get; set; } | Obtiene o establece la coordenada y de la esquina superior izquierda de esta estructura Rectangle. |

## Métodos

| Nombre | Descripción |
| --- | --- |
| static [Ceiling](../../aspose.drawing/rectangle/ceiling/)(RectangleF) | Convierte la estructura RectangleF especificada a una estructura Rectangle redondeando los valores de RectangleF al siguiente entero mayor. |
| static [FromLTRB](../../aspose.drawing/rectangle/fromltrb/)(int, int, int, int) | Crea una estructura Rectangle con las ubicaciones de borde especificadas. |
| static [Inflate](../../aspose.drawing/rectangle/inflate/)(Rectangle, int, int) | Crea un `Rectangle` que se infla en la cantidad especificada. |
| static [Intersect](../../aspose.drawing/rectangle/intersect/)(Rectangle, Rectangle) | Devuelve una tercera estructura Rectangle que representa la intersección de dos estructuras Rectangle adicionales. Si no hay intersección, se devuelve un Rectangle vacío. |
| static [Round](../../aspose.drawing/rectangle/round/)(RectangleF) | Convierte el RectangleF especificado a un Rectangle redondeando los valores de RectangleF al entero más cercano. |
| static [Truncate](../../aspose.drawing/rectangle/truncate/)(RectangleF) | Convierte el RectangleF especificado a un Rectangle truncando los valores de RectangleF. |
| static [Union](../../aspose.drawing/rectangle/union/)(Rectangle, Rectangle) | Obtiene una estructura Rectangle que contiene la unión de dos estructuras Rectangle. |
| [Contains](../../aspose.drawing/rectangle/contains/#contains)(Point) | Determina si el punto especificado está contenido dentro de esta estructura Rectangle. |
| [Contains](../../aspose.drawing/rectangle/contains/#contains_1)(Rectangle) | Determina si la región rectangular representada por *rect* está completamente contenida dentro de la región rectangular representada por este `Rectangle`. |
| [Contains](../../aspose.drawing/rectangle/contains/#contains_2)(int, int) | Determina si el punto especificado está contenido dentro de esta estructura Rectangle. |
| override [Equals](../../aspose.drawing/rectangle/equals/#equals_1)(object) | Comprueba si obj es una estructura Rectangle con la misma ubicación y tamaño que esta estructura Rectangle. |
| [Equals](../../aspose.drawing/rectangle/equals/#equals)(Rectangle) | Comprueba si otra estructura `Rectangle` tiene la misma ubicación y tamaño que esta estructura `Rectangle`. |
| override [GetHashCode](../../aspose.drawing/rectangle/gethashcode/)() | Devuelve el código hash de esta estructura Rectangle. Para obtener información sobre el uso de códigos hash, consulte GetHashCode. |
| [Inflate](../../aspose.drawing/rectangle/inflate/#inflate)(Size) | Amplía este Rectangle en la cantidad especificada. |
| [Inflate](../../aspose.drawing/rectangle/inflate/#inflate_1)(int, int) | Amplía este Rectangle en la cantidad especificada. |
| [Intersect](../../aspose.drawing/rectangle/intersect/)(Rectangle) | Reemplaza este Rectangle con la intersección de sí mismo y el Rectangle especificado. |
| [IntersectsWith](../../aspose.drawing/rectangle/intersectswith/)(Rectangle) | Determina si este rectángulo intersecta con *rect*. |
| [Offset](../../aspose.drawing/rectangle/offset/#offset)(Point) | Ajusta la ubicación de este rectángulo en la cantidad especificada. |
| [Offset](../../aspose.drawing/rectangle/offset/#offset_1)(int, int) | Ajusta la ubicación de este rectángulo en la cantidad especificada. |
| override [ToString](../../aspose.drawing/rectangle/tostring/)() | Convierte los atributos de este `Rectangle` a una cadena legible por humanos. |
| [operator ==](../../aspose.drawing/rectangle/op_equality/) | Comprueba si dos estructuras Rectangle tienen la misma ubicación y tamaño. |
| [operator !=](../../aspose.drawing/rectangle/op_inequality/) | Comprueba si dos estructuras Rectangle difieren en ubicación o tamaño. |

## Campos

| Nombre | Descripción |
| --- | --- |
| static readonly [Empty](../../aspose.drawing/rectangle/empty/) | Representa una estructura Rectangle con sus propiedades sin inicializar. |

### Ver también

* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


