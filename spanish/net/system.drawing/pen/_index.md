---
title: "Clase Pen"
second_title: "Referencia de API de Aspose.Drawing para .NET"
description: "Clase System.Drawing.Pen. Define un objeto usado para dibujar líneas y curvas"
type: docs
weight: 880
url: /es/net/system.drawing/pen/
---
## Pen class

Define un objeto utilizado para dibujar líneas y curvas.

```csharp
public class Pen : IDisposable
```

## Constructores

| Nombre | Descripción |
| --- | --- |
| [Pen](pen/#constructor)(Brush) | Inicializa una nueva instancia de la clase `Pen` con el Brush especificado. |
| [Pen](pen/#constructor_2)(Color) | Inicializa una nueva instancia de la clase `Pen` con el Color especificado. |
| [Pen](pen/#constructor_1)(Brush, float) | Inicializa una nueva instancia de la clase Pen con el Brush y el Width especificados. |
| [Pen](pen/#constructor_3)(Color, float) | Inicializa una nueva instancia de la clase Pen con las propiedades Color y Width especificadas. |

## Propiedades

| Nombre | Descripción |
| --- | --- |
| [Alignment](../../system.drawing/pen/alignment/) { get; set; } | Obtiene o establece la alineación de esta Pen. |
| [Brush](../../system.drawing/pen/brush/) { get; set; } | Obtiene o establece el Brush que determina los atributos de este Pen. |
| [Color](../../system.drawing/pen/color/) { get; set; } | Obtiene o establece el color de este Pen. |
| [CompoundArray](../../system.drawing/pen/compoundarray/) { get; set; } | Obtiene o establece una matriz de valores que especifica un pen compuesto. Un pen compuesto dibuja una línea compuesta formada por líneas paralelas y espacios. |
| [CustomEndCap](../../system.drawing/pen/customendcap/) { get; set; } | Obtiene o establece una tapa personalizada para usar al final de las líneas dibujadas con este Pen. |
| [CustomStartCap](../../system.drawing/pen/customstartcap/) { get; set; } | Obtiene o establece una tapa personalizada para usar al comienzo de las líneas dibujadas con este Pen. |
| [DashCap](../../system.drawing/pen/dashcap/) { get; set; } | Obtiene o establece el estilo de tapa usado al final de los guiones que forman líneas discontinuas dibujadas con este Pen. |
| [DashOffset](../../system.drawing/pen/dashoffset/) { get; set; } | Obtiene o establece la distancia desde el inicio de una línea hasta el comienzo de un patrón de guiones. |
| [DashPattern](../../system.drawing/pen/dashpattern/) { get; set; } | Obtiene o establece una matriz de guiones y espacios personalizados. |
| [DashStyle](../../system.drawing/pen/dashstyle/) { get; set; } | Obtiene o establece el estilo usado para líneas discontinuas dibujadas con este Pen. |
| [EndCap](../../system.drawing/pen/endcap/) { get; set; } | Obtiene o establece el estilo de tapa usado al final de las líneas dibujadas con este Pen. |
| [LineJoin](../../system.drawing/pen/linejoin/) { get; set; } | Obtiene o establece el estilo de unión para los extremos de dos líneas consecutivas dibujadas con este Pen. |
| [MiterLimit](../../system.drawing/pen/miterlimit/) { get; set; } | Obtiene o establece el límite del grosor de la unión en una esquina biselada. |
| [PenType](../../system.drawing/pen/pentype/) { get; } | Obtiene el estilo de las líneas dibujadas con este Pen. |
| [StartCap](../../system.drawing/pen/startcap/) { get; set; } | Obtiene o establece el estilo de tapa usado al comienzo de las líneas dibujadas con este Pen. |
| [Transform](../../system.drawing/pen/transform/) { get; set; } | Obtiene o establece una copia de la transformación geométrica de este Pen. |
| [Width](../../system.drawing/pen/width/) { get; set; } | Obtiene o establece el ancho de este Pen, en unidades del objeto Graphics usado para dibujar. |

## Métodos

| Nombre | Descripción |
| --- | --- |
| [Clone](../../system.drawing/pen/clone/)() | Crea una copia exacta de este Pen. |
| [Dispose](../../system.drawing/pen/dispose/)() | Libera todos los recursos usados por este Pen. |
| [MultiplyTransform](../../system.drawing/pen/multiplytransform/#multiplytransform)(Matrix) | Multiplica la matriz de transformación de este Pen por la Matrix especificada. |
| [MultiplyTransform](../../system.drawing/pen/multiplytransform/#multiplytransform_1)(Matrix, MatrixOrder) | Multiplica la matriz de transformación de este Pen por la Matrix especificada en el orden especificado. |
| [ResetTransform](../../system.drawing/pen/resettransform/)() | Restablece la matriz de transformación geométrica de este Pen a la identidad. |
| [RotateTransform](../../system.drawing/pen/rotatetransform/#rotatetransform)(float) | Rota la transformación geométrica local por el ángulo especificado. Este método antepone la rotación a la transformación. |
| [RotateTransform](../../system.drawing/pen/rotatetransform/#rotatetransform_1)(float, MatrixOrder) | Rota la transformación geométrica local por el ángulo especificado en el orden especificado. |
| [ScaleTransform](../../system.drawing/pen/scaletransform/#scaletransform)(float, float) | Escala la transformación geométrica local por los factores especificados. Este método antepone la matriz de escala a la transformación. |
| [ScaleTransform](../../system.drawing/pen/scaletransform/#scaletransform_1)(float, float, MatrixOrder) | Escala la transformación geométrica local por los factores especificados en el orden especificado. |
| [SetLineCap](../../system.drawing/pen/setlinecap/)(LineCap, LineCap, DashCap) | Establece los valores que determinan el estilo de la punta utilizada para terminar las líneas dibujadas por este `Pen`. |
| [TranslateTransform](../../system.drawing/pen/translatetransform/#translatetransform)(float, float) | Traslada la transformación geométrica local por las dimensiones especificadas. Este método antepone la traslación a la transformación. |
| [TranslateTransform](../../system.drawing/pen/translatetransform/#translatetransform_1)(float, float, MatrixOrder) | Traslada la transformación geométrica local por las dimensiones especificadas en el orden especificado. |

### Ver también

* namespace [System.Drawing](../../system.drawing/)
* assembly [Aspose.Drawing](../../)


