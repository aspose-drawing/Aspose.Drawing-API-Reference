---
title: "Estructura Rectangle"
second_title: "Referencia de API de Aspose.Drawing para .NET"
description: "Estructura System.Drawing.Rectangle. Almacena un conjunto de cuatro enteros que representan la ubicación y el tamaño de un rectángulo."
type: docs
weight: 1000
url: /es/net/system.drawing/rectangle/
---
## Rectangle structure

Almacena un conjunto de cuatro enteros que representan la ubicación y el tamaño de un rectángulo.

```csharp
public struct Rectangle : IEquatable<Rectangle>
```

## Constructores

| Nombre | Descripción |
| --- | --- |
| [Rectangle](rectangle/#constructor_1)(Point, Size) | Inicializa una nueva instancia de la estructura `Rectangle` con la ubicación y el tamaño especificados. |
| [Rectangle](rectangle/#constructor)(int, int, int, int) | Inicializa una nueva instancia de la estructura Rectangle con la ubicación y el tamaño especificados. |

## Propiedades

| Nombre | Descripción |
| --- | --- |
| [Bottom](../../system.drawing/rectangle/bottom/) { get; } | Obtiene la coordenada y que es la suma de los valores de las propiedades Y y Height de esta estructura Rectangle. |
| [Height](../../system.drawing/rectangle/height/) { get; set; } | Obtiene o establece la altura de esta estructura Rectangle. |
| [IsEmpty](../../system.drawing/rectangle/isempty/) { get; } | Obtiene un valor que indica si todas las propiedades numéricas de este `Rectangle` tienen valores cero. |
| [Left](../../system.drawing/rectangle/left/) { get; } | Obtiene la coordenada x del borde izquierdo de esta estructura Rectangle. |
| [Location](../../system.drawing/rectangle/location/) { get; set; } | Obtiene o establece las coordenadas de la esquina superior izquierda de esta estructura Rectangle. |
| [Right](../../system.drawing/rectangle/right/) { get; } | Obtiene la coordenada x que es la suma de los valores de las propiedades X y Width de esta estructura Rectangle. |
| [Size](../../system.drawing/rectangle/size/) { get; set; } | Obtiene o establece el tamaño de este Rectangle. |
| [Top](../../system.drawing/rectangle/top/) { get; } | Obtiene la coordenada y del borde superior de esta estructura Rectangle. |
| [Width](../../system.drawing/rectangle/width/) { get; set; } | Obtiene o establece el ancho de esta estructura Rectangle. |
| [X](../../system.drawing/rectangle/x/) { get; set; } | Obtiene o establece la coordenada x de la esquina superior izquierda de esta estructura Rectangle. |
| [Y](../../system.drawing/rectangle/y/) { get; set; } | Obtiene o establece la coordenada y de la esquina superior izquierda de esta estructura Rectangle. |

## Métodos

| Nombre | Descripción |
| --- | --- |
| static [Ceiling](../../system.drawing/rectangle/ceiling/)(RectangleF) | Convierte la estructura RectangleF especificada a una estructura Rectangle redondeando los valores de RectangleF al siguiente entero mayor. |
| static [FromLTRB](../../system.drawing/rectangle/fromltrb/)(int, int, int, int) | Crea una estructura Rectangle con las ubicaciones de borde especificadas. |
| static [Inflate](../../system.drawing/rectangle/inflate/)(Rectangle, int, int) | Crea un `Rectangle` que se infla en la cantidad especificada. |
| static [Intersect](../../system.drawing/rectangle/intersect/)(Rectangle, Rectangle) | Devuelve una tercera estructura Rectangle que representa la intersección de dos estructuras Rectangle adicionales. Si no hay intersección, se devuelve un Rectangle vacío. |
| static [Round](../../system.drawing/rectangle/round/)(RectangleF) | Convierte el RectangleF especificado a un Rectangle redondeando los valores de RectangleF al entero más cercano. |
| static [Truncate](../../system.drawing/rectangle/truncate/)(RectangleF) | Convierte el RectangleF especificado a un Rectangle truncando los valores de RectangleF. |
| static [Union](../../system.drawing/rectangle/union/)(Rectangle, Rectangle) | Obtiene una estructura Rectangle que contiene la unión de dos estructuras Rectangle. |
| [Contains](../../system.drawing/rectangle/contains/#contains_1)(Point) | Determina si el punto especificado está contenido dentro de esta estructura Rectangle. |
| [Contains](../../system.drawing/rectangle/contains/#contains_2)(Rectangle) | Determina si la región rectangular representada por *rect* está completamente contenida dentro de la región rectangular representada por este `Rectangle`. |
| [Contains](../../system.drawing/rectangle/contains/#contains)(int, int) | Determina si el punto especificado está contenido dentro de esta estructura Rectangle. |
| override [Equals](../../system.drawing/rectangle/equals/#equals_1)(object) | Comprueba si obj es una estructura Rectangle con la misma ubicación y tamaño que esta estructura Rectangle. |
| [Equals](../../system.drawing/rectangle/equals/#equals)(Rectangle) | Comprueba si otra estructura `Rectangle` tiene la misma ubicación y tamaño que esta estructura `Rectangle`. |
| override [GetHashCode](../../system.drawing/rectangle/gethashcode/)() | Devuelve el código hash de esta estructura Rectangle. Para obtener información sobre el uso de códigos hash, consulte GetHashCode. |
| [Inflate](../../system.drawing/rectangle/inflate/#inflate_1)(Size) | Amplía este Rectangle en la cantidad especificada. |
| [Inflate](../../system.drawing/rectangle/inflate/#inflate)(int, int) | Amplía este Rectangle en la cantidad especificada. |
| [Intersect](../../system.drawing/rectangle/intersect/)(Rectangle) | Reemplaza este Rectangle con la intersección de sí mismo y el Rectangle especificado. |
| [IntersectsWith](../../system.drawing/rectangle/intersectswith/)(Rectangle) | Determina si este rectángulo intersecta con *rect*. |
| [Offset](../../system.drawing/rectangle/offset/#offset_1)(Point) | Ajusta la ubicación de este rectángulo en la cantidad especificada. |
| [Offset](../../system.drawing/rectangle/offset/#offset)(int, int) | Ajusta la ubicación de este rectángulo en la cantidad especificada. |
| override [ToString](../../system.drawing/rectangle/tostring/)() | Convierte los atributos de este `Rectangle` a una cadena legible por humanos. |
| [operator ==](../../system.drawing/rectangle/op_equality/) | Comprueba si dos estructuras Rectangle tienen la misma ubicación y tamaño. |
| [operator !=](../../system.drawing/rectangle/op_inequality/) | Comprueba si dos estructuras Rectangle difieren en ubicación o tamaño. |

## Campos

| Nombre | Descripción |
| --- | --- |
| static readonly [Empty](../../system.drawing/rectangle/empty/) | Representa una estructura Rectangle con sus propiedades sin inicializar. |

### Ver también

* namespace [System.Drawing](../../system.drawing/)
* assembly [Aspose.Drawing](../../)


