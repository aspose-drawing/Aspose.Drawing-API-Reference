---
title: "Clase TextureBrush"
second_title: "Referencia de API de Aspose.Drawing para .NET"
description: "Aspose.Drawing.TextureBrush class. Cada propiedad de la clase TextureBrush es un objeto Brush que utiliza una imagen para rellenar el interior de una forma. Esta clase no puede heredarse"
type: docs
weight: 1210
url: /es/net/aspose.drawing/texturebrush/
---
## TextureBrush class

Cada propiedad de la clase TextureBrush es un objeto Brush que utiliza una imagen para rellenar el interior de una forma. Esta clase no puede heredarse.

```csharp
public sealed class TextureBrush : Brush
```

## Constructores

| Nombre | Descripción |
| --- | --- |
| [TextureBrush](texturebrush/#constructor)(Image) | Inicializa una nueva instancia de la clase `TextureBrush` que usa la imagen especificada. |
| [TextureBrush](texturebrush/#constructor_3)(Image, RectangleF) | Inicializa una nueva instancia de la clase `TextureBrush` que usa la imagen especificada y el rectángulo delimitador. |
| [TextureBrush](texturebrush/#constructor_1)(Image, WrapMode) | Inicializa una nueva instancia de la clase `TextureBrush` que usa la imagen especificada y el modo de ajuste. |
| [TextureBrush](texturebrush/#constructor_4)(Image, RectangleF, ImageAttributes) | Inicializa una nueva instancia de la clase `TextureBrush` que usa la imagen especificada, el rectángulo delimitador y los atributos de imagen. |
| [TextureBrush](texturebrush/#constructor_2)(Image, WrapMode, RectangleF) | Inicializa una nueva instancia de la clase `TextureBrush` que usa la imagen especificada, el modo de ajuste y el rectángulo delimitador. |

## Propiedades

| Nombre | Descripción |
| --- | --- |
| [Image](../../aspose.drawing/texturebrush/image/) { get; } | Obtiene el objeto Image asociado a este objeto TextureBrush. |
| [Transform](../../aspose.drawing/texturebrush/transform/) { get; set; } | Obtiene o establece una copia del objeto Matrix que define una transformación geométrica local para la imagen asociada a este objeto TextureBrush. |
| [WrapMode](../../aspose.drawing/texturebrush/wrapmode/) { get; set; } | Obtiene o establece una enumeración WrapMode que indica el modo de ajuste para este objeto TextureBrush. |

## Métodos

| Nombre | Descripción |
| --- | --- |
| override [Clone](../../aspose.drawing/texturebrush/clone/)() | Crea una copia exacta de este objeto TextureBrush. |
| [Dispose](../../aspose.drawing/brush/dispose/)() | Libera todos los recursos utilizados por este objeto Brush. |
| [MultiplyTransform](../../aspose.drawing/texturebrush/multiplytransform/#multiplytransform)(Matrix) | Multiplica el objeto Matrix que representa la transformación geométrica local de este objeto TextureBrush por el objeto Matrix especificado, anteponiendo el objeto Matrix especificado. |
| [MultiplyTransform](../../aspose.drawing/texturebrush/multiplytransform/#multiplytransform_1)(Matrix, MatrixOrder) | Multiplica el objeto Matrix que representa la transformación geométrica local de este objeto TextureBrush por el objeto Matrix especificado en el orden especificado. |
| [ResetTransform](../../aspose.drawing/texturebrush/resettransform/)() | Restablece la propiedad Transform de este objeto TextureBrush a la identidad. |
| [RotateTransform](../../aspose.drawing/texturebrush/rotatetransform/#rotatetransform)(float) | Rota la transformación geométrica local de este objeto TextureBrush por la cantidad especificada. Este método antepone la rotación a la transformación. |
| [RotateTransform](../../aspose.drawing/texturebrush/rotatetransform/#rotatetransform_1)(float, MatrixOrder) | Rota la transformación geométrica local de este objeto TextureBrush por la cantidad especificada en el orden especificado. |
| [ScaleTransform](../../aspose.drawing/texturebrush/scaletransform/#scaletransform)(float, float) | Escala la transformación geométrica local de este objeto TextureBrush por las cantidades especificadas. Este método antepone la matriz de escala a la transformación. |
| [ScaleTransform](../../aspose.drawing/texturebrush/scaletransform/#scaletransform_1)(float, float, MatrixOrder) | Escala la transformación geométrica local de este objeto TextureBrush por las cantidades especificadas en el orden especificado. |
| [TranslateTransform](../../aspose.drawing/texturebrush/translatetransform/#translatetransform)(float, float) | Traslada la transformación geométrica local de este objeto TextureBrush por las dimensiones especificadas. Este método antepone la traslación a la transformación. |
| [TranslateTransform](../../aspose.drawing/texturebrush/translatetransform/#translatetransform_1)(float, float, MatrixOrder) | Traslada la transformación geométrica local de este objeto TextureBrush por las dimensiones especificadas en el orden especificado. |

### Ver también

* class [Brush](../brush/)
* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


