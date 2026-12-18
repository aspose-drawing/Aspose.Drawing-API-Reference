---
title: "Clase LinearGradientBrush"
second_title: "Referencia de API de Aspose.Drawing para .NET"
description: "Clase System.Drawing.Drawing2D.LinearGradientBrush. Encapsula un Brush con un degradado lineal. Esta clase no puede heredarse."
type: docs
weight: 340
url: /es/net/system.drawing.drawing2d/lineargradientbrush/
---
## LinearGradientBrush class

Encapsula un Brush con un degradado lineal. Esta clase no puede heredarse.

```csharp
public sealed class LinearGradientBrush : Brush
```

## Constructores

| Nombre | Descripción |
| --- | --- |
| [LinearGradientBrush](lineargradientbrush/#constructor)(Point, Point, Color, Color) | Inicializa una nueva instancia de la clase `LinearGradientBrush` con los puntos y colores especificados. |
| [LinearGradientBrush](lineargradientbrush/#constructor_1)(PointF, PointF, Color, Color) | Inicializa una nueva instancia de la clase `LinearGradientBrush` con los puntos y colores especificados. |
| [LinearGradientBrush](lineargradientbrush/#constructor_2)(Rectangle, Color, Color, float) | Inicializa una nueva instancia de la clase `LinearGradientBrush` basada en un rectángulo, colores de inicio y fin, y un ángulo de orientación. |
| [LinearGradientBrush](lineargradientbrush/#constructor_4)(Rectangle, Color, Color, LinearGradientMode) | Inicializa una nueva instancia de la clase `LinearGradientBrush` basada en un rectángulo, colores de inicio y fin, y orientación. |
| [LinearGradientBrush](lineargradientbrush/#constructor_5)(RectangleF, Color, Color, float) | Inicializa una nueva instancia de la clase `LinearGradientBrush` basada en un rectángulo, colores de inicio y fin, y un ángulo de orientación. |
| [LinearGradientBrush](lineargradientbrush/#constructor_7)(RectangleF, Color, Color, LinearGradientMode) | Inicializa una nueva instancia de la clase `LinearGradientBrush` basada en un rectángulo, colores de inicio y fin, y un modo de orientación. |
| [LinearGradientBrush](lineargradientbrush/#constructor_3)(Rectangle, Color, Color, float, bool) | Inicializa una nueva instancia de la clase `LinearGradientBrush` basada en un rectángulo, colores de inicio y fin, y un ángulo de orientación. |
| [LinearGradientBrush](lineargradientbrush/#constructor_6)(RectangleF, Color, Color, float, bool) | Inicializa una nueva instancia de la clase `LinearGradientBrush` basada en un rectángulo, colores de inicio y fin, y un ángulo de orientación. |

## Propiedades

| Nombre | Descripción |
| --- | --- |
| [Blend](../../system.drawing.drawing2d/lineargradientbrush/blend/) { get; set; } | Obtiene o establece un Blend que especifica posiciones y factores que definen una caída personalizada para el degradado. |
| [GammaCorrection](../../system.drawing.drawing2d/lineargradientbrush/gammacorrection/) { get; set; } | Obtiene o establece un valor que indica si la corrección gamma está habilitada para este LinearGradientBrush. |
| [InterpolationColors](../../system.drawing.drawing2d/lineargradientbrush/interpolationcolors/) { get; set; } | Obtiene o establece un ColorBlend que define un degradado lineal multicolor. |
| [LinearColors](../../system.drawing.drawing2d/lineargradientbrush/linearcolors/) { get; set; } | Obtiene o establece los colores de inicio y fin del degradado. |
| [Rectangle](../../system.drawing.drawing2d/lineargradientbrush/rectangle/) { get; } | Obtiene una región rectangular que define los puntos de inicio y fin del degradado. |
| [Transform](../../system.drawing.drawing2d/lineargradientbrush/transform/) { get; set; } | Obtiene o establece una copia de Matrix que define una transformación geométrica local para este LinearGradientBrush. |
| [WrapMode](../../system.drawing.drawing2d/lineargradientbrush/wrapmode/) { get; set; } | Obtiene o establece una enumeración WrapMode que indica el modo de ajuste para este LinearGradientBrush. |

## Métodos

| Nombre | Descripción |
| --- | --- |
| override [Clone](../../system.drawing.drawing2d/lineargradientbrush/clone/)() | Crea una copia exacta de este LinearGradientBrush. |
| [Dispose](../../system.drawing/brush/dispose/)() | Libera todos los recursos utilizados por este objeto Brush. |
| [MultiplyTransform](../../system.drawing.drawing2d/lineargradientbrush/multiplytransform/#multiplytransform)(Matrix) | Multiplica la Matrix que representa la transformación geométrica local de este LinearGradientBrush por la Matrix especificada, anteponiendo la Matrix especificada. |
| [MultiplyTransform](../../system.drawing.drawing2d/lineargradientbrush/multiplytransform/#multiplytransform_1)(Matrix, MatrixOrder) | Multiplica la Matrix que representa la transformación geométrica local de este LinearGradientBrush por la Matrix especificada en el orden especificado. |
| [ResetTransform](../../system.drawing.drawing2d/lineargradientbrush/resettransform/)() | Restablece la propiedad Transform a la identidad. |
| [RotateTransform](../../system.drawing.drawing2d/lineargradientbrush/rotatetransform/#rotatetransform)(float) | Rota la transformación geométrica local por la cantidad especificada. Este método antepone la rotación a la transformación. |
| [RotateTransform](../../system.drawing.drawing2d/lineargradientbrush/rotatetransform/#rotatetransform_1)(float, MatrixOrder) | Rota la transformación geométrica local por la cantidad especificada en el orden especificado. |
| [ScaleTransform](../../system.drawing.drawing2d/lineargradientbrush/scaletransform/#scaletransform)(float, float) | Escala la transformación geométrica local por las cantidades especificadas. Este método antepone la matriz de escala a la transformación. |
| [ScaleTransform](../../system.drawing.drawing2d/lineargradientbrush/scaletransform/#scaletransform_1)(float, float, MatrixOrder) | Escala la transformación geométrica local por las cantidades especificadas en el orden especificado. |
| [SetBlendTriangularShape](../../system.drawing.drawing2d/lineargradientbrush/setblendtriangularshape/#setblendtriangularshape)(float) | Crea un degradado lineal con un color central y una disminución lineal a un solo color en ambos extremos. |
| [SetBlendTriangularShape](../../system.drawing.drawing2d/lineargradientbrush/setblendtriangularshape/#setblendtriangularshape_1)(float, float) | Crea un degradado lineal con un color central y una disminución lineal a un solo color en ambos extremos. |
| [SetSigmaBellShape](../../system.drawing.drawing2d/lineargradientbrush/setsigmabellshape/#setsigmabellshape)(float) | Crea una disminución de degradado basada en una curva en forma de campana. |
| [SetSigmaBellShape](../../system.drawing.drawing2d/lineargradientbrush/setsigmabellshape/#setsigmabellshape_1)(float, float) | Crea una disminución de degradado basada en una curva en forma de campana. |
| [TranslateTransform](../../system.drawing.drawing2d/lineargradientbrush/translatetransform/#translatetransform)(float, float) | Traslada la transformación geométrica local por las dimensiones especificadas. Este método antepone la traslación a la transformación. |
| [TranslateTransform](../../system.drawing.drawing2d/lineargradientbrush/translatetransform/#translatetransform_1)(float, float, MatrixOrder) | Traslada la transformación geométrica local por las dimensiones especificadas en el orden especificado. |

### Ver también

* class [Brush](../../system.drawing/brush/)
* namespace [System.Drawing.Drawing2D](../../system.drawing.drawing2d/)
* assembly [Aspose.Drawing](../../)


