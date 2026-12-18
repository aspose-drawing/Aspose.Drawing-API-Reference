---
title: "Estructura Size"
second_title: "Referencia de API de Aspose.Drawing para .NET"
description: "Aspose.Drawing.Size struct. Almacena un par ordenado de enteros, típicamente el ancho y la altura de un rectángulo"
type: docs
weight: 1040
url: /es/net/aspose.drawing/size/
---
## Size structure

Almacena un par ordenado de enteros, típicamente el ancho y la altura de un rectángulo.

```csharp
public struct Size : IEquatable<Size>
```

## Constructores

| Nombre | Descripción |
| --- | --- |
| [Size](size/#constructor)(Point) | Inicializa una nueva instancia de la estructura `Size` a partir del Point especificado. |
| [Size](size/#constructor_1)(int, int) | Inicializa una nueva instancia de la estructura `Size` a partir de las dimensiones especificadas. |

## Propiedades

| Nombre | Descripción |
| --- | --- |
| [Height](../../aspose.drawing/size/height/) { get; set; } | Obtiene o establece el componente vertical de este Size. |
| [IsEmpty](../../aspose.drawing/size/isempty/) { get; } | Obtiene un valor que indica si este Size tiene ancho y alto de 0. |
| [Width](../../aspose.drawing/size/width/) { get; set; } | Obtiene o establece el componente horizontal de este Size. |

## Métodos

| Nombre | Descripción |
| --- | --- |
| static [Add](../../aspose.drawing/size/add/)(Size, Size) | Suma el ancho y alto de una estructura Size al ancho y alto de otra estructura Size. |
| static [Ceiling](../../aspose.drawing/size/ceiling/)(SizeF) | Convierte la estructura SizeF especificada a una estructura Size redondeando los valores de la estructura Size al siguiente entero mayor. |
| static [Round](../../aspose.drawing/size/round/)(SizeF) | Convierte la estructura SizeF especificada a una estructura Size redondeando los valores de la estructura SizeF al entero más cercano. |
| static [Subtract](../../aspose.drawing/size/subtract/)(Size, Size) | Resta el ancho y alto de una estructura Size del ancho y alto de otra estructura Size. |
| static [Truncate](../../aspose.drawing/size/truncate/)(SizeF) | Convierte la estructura SizeF especificada a una estructura Size truncando los valores de la estructura SizeF al siguiente entero inferior. |
| override [Equals](../../aspose.drawing/size/equals/#equals_1)(object) | Comprueba si el objeto especificado es un Size con las mismas dimensiones que este Size. |
| [Equals](../../aspose.drawing/size/equals/#equals)(Size) | Comprueba si otra estructura `Size` tiene el mismo tamaño que esta estructura `Size`. |
| override [GetHashCode](../../aspose.drawing/size/gethashcode/)() | Devuelve un código hash para esta estructura Size. |
| override [ToString](../../aspose.drawing/size/tostring/)() | Convierte los atributos de este `Size` a una cadena legible por humanos. |
| [operator +](../../aspose.drawing/size/op_addition/) | Suma el ancho y alto de una estructura Size al ancho y alto de otra estructura Size. |
| [operator /](../../aspose.drawing/size/op_division/#op_division) | Divide `Size` por un Int32 produciendo `Size`. (2 operadores) |
| [operator ==](../../aspose.drawing/size/op_equality/) | Comprueba si dos estructuras Size son iguales. |
| [explicit operator](../../aspose.drawing/size/op_explicit/) | Convierte el Size especificado a un Point. |
| [implicit operator](../../aspose.drawing/size/op_implicit/) | Convierte el Size especificado a un SizeF. |
| [operator !=](../../aspose.drawing/size/op_inequality/) | Comprueba si dos estructuras Size son diferentes. |
| [operator *](../../aspose.drawing/size/op_multiply/#op_multiply_1) | Multiplica un `Size` por un Int32 produciendo `Size`. (4 operadores) |
| [operator -](../../aspose.drawing/size/op_subtraction/) | Resta el ancho y alto de una estructura Size del ancho y alto de otra estructura Size. |

## Campos

| Nombre | Descripción |
| --- | --- |
| static readonly [Empty](../../aspose.drawing/size/empty/) | Obtiene una estructura Size que tiene un valor de Height y Width de 0. |

### Ver también

* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


