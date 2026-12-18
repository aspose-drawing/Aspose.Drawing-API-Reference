---
title: "Clase PathGradientBrush"
second_title: "Referencia de API de Aspose.Drawing para .NET"
description: "Clase System.Drawing.Drawing2D.PathGradientBrush. Encapsula un objeto Brush que rellena el interior de un objeto GraphicsPath con un degradado. Esta clase no puede heredarse"
type: docs
weight: 390
url: /es/net/system.drawing.drawing2d/pathgradientbrush/
---
## PathGradientBrush class

Encapsula un objeto Brush que rellena el interior de un objeto GraphicsPath con un degradado. Esta clase no puede heredarse.

```csharp
public sealed class PathGradientBrush : Brush
```

## Constructores

| Nombre | Descripción |
| --- | --- |
| [PathGradientBrush](pathgradientbrush/#constructor)(GraphicsPath) | Inicializa una nueva instancia de la clase `PathGradientBrush` con la ruta especificada. |
| [PathGradientBrush](pathgradientbrush/#constructor_1)(PointF[]) | Inicializa una nueva instancia de la clase `PathGradientBrush` con los puntos especificados. |
| [PathGradientBrush](pathgradientbrush/#constructor_3)(Point[]) | Inicializa una nueva instancia de la clase `PathGradientBrush` con los puntos especificados. |
| [PathGradientBrush](pathgradientbrush/#constructor_2)(PointF[], WrapMode) | Inicializa una nueva instancia de la clase `PathGradientBrush` con los puntos y el modo de ajuste especificados. |
| [PathGradientBrush](pathgradientbrush/#constructor_4)(Point[], WrapMode) | Inicializa una nueva instancia de la clase `PathGradientBrush` con los puntos y el modo de ajuste especificados. |

## Propiedades

| Nombre | Descripción |
| --- | --- |
| [Blend](../../system.drawing.drawing2d/pathgradientbrush/blend/) { get; set; } | Obtiene o establece un Blend que especifica posiciones y factores que definen una caída personalizada para el degradado. |
| [CenterColor](../../system.drawing.drawing2d/pathgradientbrush/centercolor/) { get; set; } | Obtiene o establece el color en el centro del degradado de la ruta. |
| [CenterPoint](../../system.drawing.drawing2d/pathgradientbrush/centerpoint/) { get; set; } | Obtiene o establece el punto central del degradado de la ruta. |
| [FocusScales](../../system.drawing.drawing2d/pathgradientbrush/focusscales/) { get; set; } | Obtiene o establece el punto focal para la caída del degradado. |
| [InterpolationColors](../../system.drawing.drawing2d/pathgradientbrush/interpolationcolors/) { get; set; } | Obtiene o establece un ColorBlend que define un degradado lineal multicolor. |
| [Rectangle](../../system.drawing.drawing2d/pathgradientbrush/rectangle/) { get; } | Obtiene un rectángulo delimitador para este PathGradientBrush. |
| [SurroundColors](../../system.drawing.drawing2d/pathgradientbrush/surroundcolors/) { get; set; } | Obtiene o establece una matriz de colores que corresponde a los puntos en la ruta que rellena este PathGradientBrush. |
| [Transform](../../system.drawing.drawing2d/pathgradientbrush/transform/) { get; set; } | Obtiene o establece una copia de la Matrix que define una transformación geométrica local para este PathGradientBrush. |
| [WrapMode](../../system.drawing.drawing2d/pathgradientbrush/wrapmode/) { get; set; } | Obtiene o establece un WrapMode que indica el modo de ajuste para este PathGradientBrush. |

## Métodos

| Nombre | Descripción |
| --- | --- |
| override [Clone](../../system.drawing.drawing2d/pathgradientbrush/clone/)() | Crea una copia exacta de este PathGradientBrush. |
| [Dispose](../../system.drawing/brush/dispose/)() | Libera todos los recursos utilizados por este objeto Brush. |
| [MultiplyTransform](../../system.drawing.drawing2d/pathgradientbrush/multiplytransform/#multiplytransform)(Matrix) | Actualiza la matriz de transformación del pincel con el producto de la matriz de transformación del pincel multiplicada por otra matriz. |
| [MultiplyTransform](../../system.drawing.drawing2d/pathgradientbrush/multiplytransform/#multiplytransform_1)(Matrix, MatrixOrder) | Actualiza la matriz de transformación del pincel con el producto de la matriz de transformación del pincel multiplicada por otra matriz. |
| [ResetTransform](../../system.drawing.drawing2d/pathgradientbrush/resettransform/)() | Restablece la propiedad Transform a la identidad. |
| [RotateTransform](../../system.drawing.drawing2d/pathgradientbrush/rotatetransform/#rotatetransform)(float) | Rota la transformación geométrica local por la cantidad especificada. Este método antepone la rotación a la transformación. |
| [RotateTransform](../../system.drawing.drawing2d/pathgradientbrush/rotatetransform/#rotatetransform_1)(float, MatrixOrder) | Rota la transformación geométrica local por la cantidad especificada en el orden especificado. |
| [ScaleTransform](../../system.drawing.drawing2d/pathgradientbrush/scaletransform/#scaletransform)(float, float) | Escala la transformación geométrica local por las cantidades especificadas. Este método antepone la matriz de escala a la transformación. |
| [ScaleTransform](../../system.drawing.drawing2d/pathgradientbrush/scaletransform/#scaletransform_1)(float, float, MatrixOrder) | Escala la transformación geométrica local por las cantidades especificadas en el orden especificado. |
| [SetBlendTriangularShape](../../system.drawing.drawing2d/pathgradientbrush/setblendtriangularshape/#setblendtriangularshape)(float) | Crea un degradado con un color central y una caída lineal hacia un color circundante. |
| [SetBlendTriangularShape](../../system.drawing.drawing2d/pathgradientbrush/setblendtriangularshape/#setblendtriangularshape_1)(float, float) | Crea un degradado con un color central y una caída lineal hacia cada color circundante. |
| [SetSigmaBellShape](../../system.drawing.drawing2d/pathgradientbrush/setsigmabellshape/#setsigmabellshape)(float) | Crea un pincel de degradado que cambia de color comenzando desde el centro de la ruta hacia el límite de la ruta. La transición de un color a otro se basa en una curva en forma de campana. |
| [SetSigmaBellShape](../../system.drawing.drawing2d/pathgradientbrush/setsigmabellshape/#setsigmabellshape_1)(float, float) | Crea un pincel de degradado que cambia de color comenzando desde el centro de la ruta hacia el límite de la ruta. La transición de un color a otro se basa en una curva en forma de campana. |
| [TranslateTransform](../../system.drawing.drawing2d/pathgradientbrush/translatetransform/#translatetransform)(float, float) | Aplica la traslación especificada a la transformación geométrica local. Este método antepone la traslación a la transformación. |
| [TranslateTransform](../../system.drawing.drawing2d/pathgradientbrush/translatetransform/#translatetransform_1)(float, float, MatrixOrder) | Aplica la traslación especificada a la transformación geométrica local en el orden especificado. |

### Ver también

* class [Brush](../../system.drawing/brush/)
* namespace [System.Drawing.Drawing2D](../../system.drawing.drawing2d/)
* assembly [Aspose.Drawing](../../)


