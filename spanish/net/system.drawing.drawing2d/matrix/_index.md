---
title: "Clase Matrix"
second_title: "Referencia de API de Aspose.Drawing para .NET"
description: "Clase System.Drawing.Drawing2D.Matrix. Encapsula una matriz afín de 3x3 que representa una transformación geométrica. Esta clase no puede heredarse."
type: docs
weight: 360
url: /es/net/system.drawing.drawing2d/matrix/
---
## Matrix class

Encapsula una matriz afín de 3x3 que representa una transformación geométrica. Esta clase no puede heredarse.

```csharp
public sealed class Matrix : IDisposable
```

## Constructores

| Nombre | Descripción |
| --- | --- |
| [Matrix](matrix/#constructor)() | Inicializa una nueva instancia de la clase Matrix como la matriz identidad. |
| [Matrix](matrix/#constructor_2)(Rectangle, Point[]) | Inicializa una nueva instancia de la clase `Matrix` con la transformación geométrica definida por el rectángulo especificado y la matriz de puntos. |
| [Matrix](matrix/#constructor_3)(RectangleF, PointF[]) | Inicializa una nueva instancia de la clase `Matrix` con la transformación geométrica definida por el rectángulo especificado y la matriz de puntos. |
| [Matrix](matrix/#constructor_1)(float, float, float, float, float, float) | Inicializa una nueva instancia de la clase Matrix con los elementos especificados. |

## Propiedades

| Nombre | Descripción |
| --- | --- |
| [Elements](../../system.drawing.drawing2d/matrix/elements/) { get; } | Obtiene una matriz de valores de punto flotante que representa los elementos de esta Matrix. |
| [IsIdentity](../../system.drawing.drawing2d/matrix/isidentity/) { get; } | Obtiene un valor que indica si esta Matrix es la matriz identidad. |
| [IsInvertible](../../system.drawing.drawing2d/matrix/isinvertible/) { get; } | Obtiene un valor que indica si esta Matrix es invertible. |
| [OffsetX](../../system.drawing.drawing2d/matrix/offsetx/) { get; } | Obtiene el valor de traslación en x (el valor dx, o el elemento en la tercera fila y primera columna) de esta Matrix. |
| [OffsetY](../../system.drawing.drawing2d/matrix/offsety/) { get; } | Obtiene el valor de traslación en y (el valor `dy`, o el elemento en la tercera fila y segunda columna) de esta Matrix. |

## Métodos

| Nombre | Descripción |
| --- | --- |
| [Clone](../../system.drawing.drawing2d/matrix/clone/)() | Crea una copia exacta de esta Matrix. |
| [Dispose](../../system.drawing.drawing2d/matrix/dispose/)() | Libera todos los recursos utilizados por esta Matrix. |
| [Invert](../../system.drawing.drawing2d/matrix/invert/)() | Invierte esta Matrix, si es invertible. |
| [Multiply](../../system.drawing.drawing2d/matrix/multiply/#multiply)(Matrix) | Multiplica esta Matrix por la matriz especificada en el parámetro *matrix*, anteponiendo la Matrix especificada. |
| [Multiply](../../system.drawing.drawing2d/matrix/multiply/#multiply_1)(Matrix, MatrixOrder) | Multiplica esta Matrix por la matriz especificada en el parámetro *matrix*, y en el orden especificado en el parámetro *order*. |
| [Reset](../../system.drawing.drawing2d/matrix/reset/)() | Restablece esta Matrix para que tenga los elementos de la matriz identidad. |
| [Rotate](../../system.drawing.drawing2d/matrix/rotate/#rotate)(float) | Antepone a esta Matrix una rotación en sentido horario, alrededor del origen y por el ángulo especificado. |
| [Rotate](../../system.drawing.drawing2d/matrix/rotate/#rotate_1)(float, MatrixOrder) | Aplica una rotación en sentido horario de una cantidad especificada en el parámetro ángulo, alrededor del origen (coordenadas x e y cero) para esta Matrix. |
| [RotateAt](../../system.drawing.drawing2d/matrix/rotateat/#rotateat)(float, PointF) | Aplica una rotación en sentido horario a esta Matriz alrededor del punto especificado en el parámetro point, y al anteponer la rotación. |
| [RotateAt](../../system.drawing.drawing2d/matrix/rotateat/#rotateat_1)(float, PointF, MatrixOrder) | Aplica una rotación en sentido horario alrededor del punto especificado a esta Matriz en el orden especificado. |
| [Scale](../../system.drawing.drawing2d/matrix/scale/#scale)(float, float) | Aplica el vector de escala especificado a esta Matriz anteponiendo el vector de escala. |
| [Scale](../../system.drawing.drawing2d/matrix/scale/#scale_1)(float, float, MatrixOrder) | Aplica el vector de escala especificado (scaleX y scaleY) a esta Matriz usando el orden especificado. |
| [Shear](../../system.drawing.drawing2d/matrix/shear/#shear)(float, float) | Aplica el vector de cizallamiento especificado a esta Matriz anteponiendo la transformación de cizallamiento. |
| [Shear](../../system.drawing.drawing2d/matrix/shear/#shear_1)(float, float, MatrixOrder) | Aplica el vector de cizallamiento especificado a esta Matriz en el orden especificado. |
| [TransformPoints](../../system.drawing.drawing2d/matrix/transformpoints/#transformpoints)(PointF[]) | Aplica la transformación geométrica representada por esta Matriz a una matriz de puntos especificada. |
| [TransformPoints](../../system.drawing.drawing2d/matrix/transformpoints/#transformpoints_1)(Point[]) | Aplica la transformación geométrica representada por esta Matriz a una matriz de puntos especificada. |
| [TransformVectors](../../system.drawing.drawing2d/matrix/transformvectors/)(PointF[]) | Multiplica cada vector en una matriz por la matriz. Los elementos de traslación de esta matriz (tercera fila) se ignoran. |
| [Translate](../../system.drawing.drawing2d/matrix/translate/#translate)(float, float) | Aplica el vector de traslación especificado (offsetX y offsetY) a esta Matriz anteponiendo el vector de traslación. |
| [Translate](../../system.drawing.drawing2d/matrix/translate/#translate_1)(float, float, MatrixOrder) | Aplica el vector de traslación especificado a esta Matriz en el orden especificado. |

### Ver también

* namespace [System.Drawing.Drawing2D](../../system.drawing.drawing2d/)
* assembly [Aspose.Drawing](../../)


