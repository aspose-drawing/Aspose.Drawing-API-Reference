---
title: "Estructura PointF"
second_title: "Referencia de API de Aspose.Drawing para .NET"
description: "Estructura System.Drawing.PointF. Representa un par ordenado de coordenadas x e y de punto flotante que define un punto en un plano bidimensional."
type: docs
weight: 910
url: /es/net/system.drawing/pointf/
---
## PointF structure

Representa un par ordenado de coordenadas x e y de punto flotante que define un punto en un plano bidimensional.

```csharp
public struct PointF : IEquatable<PointF>
```

## Constructores

| Nombre | Descripción |
| --- | --- |
| [PointF](pointf/)(float, float) | Inicializa una nueva instancia de la estructura PointF con las coordenadas especificadas. |

## Propiedades

| Nombre | Descripción |
| --- | --- |
| [IsEmpty](../../system.drawing/pointf/isempty/) { get; } | Obtiene un valor que indica si este PointF está vacío. |
| [X](../../system.drawing/pointf/x/) { get; set; } | Obtiene o establece la coordenada x de este PointF. |
| [Y](../../system.drawing/pointf/y/) { get; set; } | Obtiene o establece la coordenada y de este PointF. |

## Métodos

| Nombre | Descripción |
| --- | --- |
| static [Add](../../system.drawing/pointf/add/#add)(PointF, Size) | Traslada un PointF dado por un SizeF especificado. |
| static [Add](../../system.drawing/pointf/add/#add_1)(PointF, SizeF) | Traslada un PointF dado por un SizeF especificado. |
| static [Subtract](../../system.drawing/pointf/subtract/#subtract)(PointF, Size) | Traslada un `PointF` por el negativo de un [`Size`](../size/) dado . |
| static [Subtract](../../system.drawing/pointf/subtract/#subtract_1)(PointF, SizeF) | Traslada un `PointF` por el negativo de un [`Size`](../size/) dado . |
| override [Equals](../../system.drawing/pointf/equals/#equals_1)(object) | Especifica si este PointF contiene las mismas coordenadas que el Object especificado. |
| [Equals](../../system.drawing/pointf/equals/#equals)(PointF) | Prueba si otra estructura `PointF` tiene la misma ubicación que esta estructura `PointF`. |
| override [GetHashCode](../../system.drawing/pointf/gethashcode/)() | Devuelve un código hash para esta instancia. |
| override [ToString](../../system.drawing/pointf/tostring/)() | Convierte los atributos de este `PointF` a una cadena legible por humanos. |
| [operator +](../../system.drawing/pointf/op_addition/#op_addition) | Traslada un `PointF` por un [`Size`](../size/) dado . (2 operadores) |
| [operator ==](../../system.drawing/pointf/op_equality/) | Compara dos estructuras PointF. El resultado especifica si los valores de las propiedades X y Y de las dos estructuras PointF son iguales. |
| [operator !=](../../system.drawing/pointf/op_inequality/) | Determina si las coordenadas de los puntos especificados no son iguales. |
| [operator -](../../system.drawing/pointf/op_subtraction/#op_subtraction) | Traslada un `PointF` por el negativo de un [`Size`](../size/) dado . (2 operadores) |

## Campos

| Nombre | Descripción |
| --- | --- |
| static readonly [Empty](../../system.drawing/pointf/empty/) | Representa una nueva instancia de la clase PointF con los datos de los miembros sin inicializar. |

### Ver también

* namespace [System.Drawing](../../system.drawing/)
* assembly [Aspose.Drawing](../../)


