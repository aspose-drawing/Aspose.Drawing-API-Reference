---
title: "Clase Region"
second_title: "Referencia de API de Aspose.Drawing para .NET"
description: "Aspose.Drawing.Region class. Describe el interior de una forma gráfica compuesta por rectángulos y rutas. Esta clase no puede heredarse"
type: docs
weight: 1020
url: /es/net/aspose.drawing/region/
---
## Region class

Describe el interior de una forma gráfica compuesta por rectángulos y rutas. Esta clase no puede heredarse.

```csharp
public sealed class Region : IDisposable
```

## Constructores

| Nombre | Descripción |
| --- | --- |
| [Region](region/#constructor)() | Inicializa una nueva instancia de la clase `Region`. |
| [Region](region/#constructor_1)(GraphicsPath) | Inicializa una nueva instancia de la clase `Region` con el GraphicsPath especificado. |
| [Region](region/#constructor_3)(Rectangle) | Inicializa una nueva instancia de la clase `Region` a partir de la estructura Rectangle especificada. |
| [Region](region/#constructor_4)(RectangleF) | Inicializa una nueva instancia de la clase `Region` a partir de la estructura RectangleF especificada. |
| [Region](region/#constructor_2)(RegionData) | Inicializa una nueva instancia de la clase `Region` a partir de los datos especificados. |

## Métodos

| Nombre | Descripción |
| --- | --- |
| [Clone](../../aspose.drawing/region/clone/)() | Crea una copia exacta de esta Region. |
| [Complement](../../aspose.drawing/region/complement/#complement)(GraphicsPath) | Actualiza esta Region para que contenga la porción del GraphicsPath especificado que no intersecta con esta Region. |
| [Complement](../../aspose.drawing/region/complement/#complement_1)(Rectangle) | Actualiza esta Region para que contenga la porción de la estructura Rectangle especificada que no intersecta con esta Region. |
| [Complement](../../aspose.drawing/region/complement/#complement_2)(RectangleF) | Actualiza esta Region para que contenga la porción de la estructura RectangleF especificada que no intersecta con esta Region. |
| [Complement](../../aspose.drawing/region/complement/#complement_3)(Region) | Actualiza esta Region para que contenga la porción de la Region especificada que no intersecta con esta Region. |
| [Dispose](../../aspose.drawing/region/dispose/)() | Libera todos los recursos utilizados por esta Region. |
| [Equals](../../aspose.drawing/region/equals/#equals)(Region, Graphics) | Prueba si la Region especificada es idéntica a esta Region en la superficie de dibujo especificada. |
| [Exclude](../../aspose.drawing/region/exclude/#exclude)(GraphicsPath) | Actualiza esta Region para que contenga solo la porción de su interior que no intersecta con el GraphicsPath especificado. |
| [Exclude](../../aspose.drawing/region/exclude/#exclude_1)(Rectangle) | Actualiza esta Region para que contenga solo la porción de su interior que no intersecta con la estructura Rectangle especificada. |
| [Exclude](../../aspose.drawing/region/exclude/#exclude_2)(RectangleF) | Actualiza esta Region para que contenga solo la porción de su interior que no intersecta con la estructura RectangleF especificada. |
| [Exclude](../../aspose.drawing/region/exclude/#exclude_3)(Region) | Actualiza esta Region para que contenga solo la porción de su interior que no intersecta con la Region especificada. |
| [GetBounds](../../aspose.drawing/region/getbounds/)(Graphics) | Obtiene una estructura RectangleF que representa un rectángulo que delimita esta Region en la superficie de dibujo de un objeto Graphics. |
| [GetRegionData](../../aspose.drawing/region/getregiondata/)() | Devuelve un RegionData que representa la información que describe esta Region. |
| [GetRegionScans](../../aspose.drawing/region/getregionscans/)(Matrix) | Devuelve una matriz de estructuras RectangleF que aproximan esta Region después de aplicar la transformación matricial especificada. |
| [Intersect](../../aspose.drawing/region/intersect/#intersect)(GraphicsPath) | Actualiza esta Region a la intersección de sí misma con el GraphicsPath especificado. |
| [Intersect](../../aspose.drawing/region/intersect/#intersect_1)(Rectangle) | Actualiza esta Region a la intersección de sí misma con la estructura Rectangle especificada. |
| [Intersect](../../aspose.drawing/region/intersect/#intersect_2)(RectangleF) | Actualiza esta Region a la intersección de sí misma con la estructura RectangleF especificada. |
| [Intersect](../../aspose.drawing/region/intersect/#intersect_3)(Region) | Actualiza esta Region a la intersección de sí misma con la Region especificada. |
| [IsEmpty](../../aspose.drawing/region/isempty/)(Graphics) | Comprueba si esta Region tiene un interior vacío en la superficie de dibujo especificada. |
| [IsInfinite](../../aspose.drawing/region/isinfinite/)(Graphics) | Comprueba si esta Region tiene un interior infinito en la superficie de dibujo especificada. |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible)(Point) | Comprueba si la estructura Point especificada está contenida dentro de esta Region. |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible_2)(PointF) | Comprueba si la estructura PointF especificada está contenida dentro de esta Region. |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible_4)(Rectangle) | Comprueba si alguna porción de la estructura Rectangle especificada está contenida dentro de esta Region. |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible_6)(RectangleF) | Comprueba si alguna porción de la estructura RectangleF especificada está contenida dentro de esta Region. |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible_11)(float, float) | Comprueba si el punto especificado está contenido dentro de esta Region. |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible_1)(Point, Graphics) | Comprueba si la estructura Point especificada está contenida dentro de esta Region cuando se dibuja usando el Graphics especificado. |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible_3)(PointF, Graphics) | Comprueba si la estructura PointF especificada está contenida dentro de esta Region cuando se dibuja usando el Graphics especificado. |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible_5)(Rectangle, Graphics) | Comprueba si alguna porción de la estructura Rectangle especificada está contenida dentro de esta Region cuando se dibuja usando el Graphics especificado. |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible_7)(RectangleF, Graphics) | Comprueba si alguna porción de la estructura RectangleF especificada está contenida dentro de esta Region cuando se dibuja usando el Graphics especificado. |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible_12)(float, float, Graphics) | Comprueba si el punto especificado está contenido dentro de esta Region cuando se dibuja usando el Graphics especificado. |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible_8)(int, int, Graphics) | Comprueba si el punto especificado está contenido dentro de este objeto Region cuando se dibuja usando el objeto Graphics especificado. |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible_13)(float, float, float, float) | Comprueba si alguna porción del rectángulo especificado está contenida dentro de esta Region. |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible_9)(int, int, int, int) | Comprueba si alguna porción del rectángulo especificado está contenida dentro de esta Region. |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible_14)(float, float, float, float, Graphics) | Comprueba si alguna porción del rectángulo especificado está contenida dentro de esta Region cuando se dibuja usando el Graphics especificado. |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible_10)(int, int, int, int, Graphics) | Comprueba si alguna porción del rectángulo especificado está contenida dentro de esta Region cuando se dibuja usando el Graphics especificado. |
| [MakeEmpty](../../aspose.drawing/region/makeempty/)() | Inicializa esta Región con un interior vacío. |
| [MakeInfinite](../../aspose.drawing/region/makeinfinite/)() | Inicializa este objeto Región con un interior infinito. |
| [Transform](../../aspose.drawing/region/transform/)(Matrix) | Transforma esta Región mediante la Matriz especificada. |
| [Translate](../../aspose.drawing/region/translate/#translate_1)(float, float) | Desplaza las coordenadas de esta Región en la cantidad especificada. |
| [Translate](../../aspose.drawing/region/translate/#translate)(int, int) | Desplaza las coordenadas de esta Región en la cantidad especificada. |
| [Union](../../aspose.drawing/region/union/#union)(GraphicsPath) | Actualiza esta Región a la unión de ella misma y el GraphicsPath especificado. |
| [Union](../../aspose.drawing/region/union/#union_1)(Rectangle) | Actualiza esta Región a la unión de ella misma y la estructura Rectangle especificada. |
| [Union](../../aspose.drawing/region/union/#union_2)(RectangleF) | Actualiza esta Región a la unión de ella misma y la estructura RectangleF especificada. |
| [Union](../../aspose.drawing/region/union/#union_3)(Region) | Actualiza esta Región a la unión de ella misma y la Región especificada. |
| [Xor](../../aspose.drawing/region/xor/#xor)(GraphicsPath) | Actualiza esta Región a la unión menos la intersección de ella misma con el GraphicsPath especificado. |
| [Xor](../../aspose.drawing/region/xor/#xor_1)(Rectangle) | Actualiza esta Región a la unión menos la intersección de ella misma con la estructura Rectangle especificada. |
| [Xor](../../aspose.drawing/region/xor/#xor_2)(RectangleF) | Actualiza esta Región a la unión menos la intersección de ella misma con la estructura RectangleF especificada. |
| [Xor](../../aspose.drawing/region/xor/#xor_3)(Region) | Actualiza esta Región a la unión menos la intersección de ella misma con la Región especificada. |

### Ver también

* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


