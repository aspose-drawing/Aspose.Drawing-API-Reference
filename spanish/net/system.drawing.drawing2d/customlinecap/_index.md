---
title: "Clase CustomLineCap"
second_title: "Referencia de API de Aspose.Drawing para .NET"
description: "Clase System.Drawing.Drawing2D.CustomLineCap. Encapsula una tapa de línea personalizada definida por el usuario"
type: docs
weight: 200
url: /es/net/system.drawing.drawing2d/customlinecap/
---
## CustomLineCap class

Encapsula una tapa de línea personalizada definida por el usuario.

```csharp
public class CustomLineCap : ICloneable, IDisposable
```

## Constructores

| Nombre | Descripción |
| --- | --- |
| [CustomLineCap](customlinecap/#constructor)(GraphicsPath, GraphicsPath) | Inicializa una nueva instancia de la clase `CustomLineCap` con el contorno y relleno especificados. |
| [CustomLineCap](customlinecap/#constructor_1)(GraphicsPath, GraphicsPath, LineCap) | Inicializa una nueva instancia de la clase `CustomLineCap` a partir de la enumeración LineCap existente especificada con el contorno y relleno especificados. |
| [CustomLineCap](customlinecap/#constructor_2)(GraphicsPath, GraphicsPath, LineCap, float) | Inicializa una nueva instancia de la clase `CustomLineCap` a partir de la enumeración LineCap existente especificada con el contorno, relleno y sangrado especificados. |

## Propiedades

| Nombre | Descripción |
| --- | --- |
| [BaseCap](../../system.drawing.drawing2d/customlinecap/basecap/) { get; set; } | Obtiene o establece la enumeración LineCap en la que se basa este CustomLineCap. |
| [BaseInset](../../system.drawing.drawing2d/customlinecap/baseinset/) { get; set; } | Obtiene o establece la distancia entre la tapa y la línea. |
| [StrokeJoin](../../system.drawing.drawing2d/customlinecap/strokejoin/) { get; set; } | Obtiene o establece la enumeración LineJoin que determina cómo se unen las líneas que componen este objeto CustomLineCap. |
| [WidthScale](../../system.drawing.drawing2d/customlinecap/widthscale/) { get; set; } | Obtiene o establece la cantidad por la que escalar este objeto CustomLineCap Class con respecto al ancho del objeto Pen. |

## Métodos

| Nombre | Descripción |
| --- | --- |
| [Clone](../../system.drawing.drawing2d/customlinecap/clone/)() | Crea una copia exacta de este CustomLineCap. |
| [Dispose](../../system.drawing.drawing2d/customlinecap/dispose/)() | Libera todos los recursos utilizados por este objeto CustomLineCap. |
| [GetStrokeCaps](../../system.drawing.drawing2d/customlinecap/getstrokecaps/)(out LineCap, out LineCap) | Obtiene las tapas usadas para iniciar y terminar las líneas que forman esta tapa personalizada. |
| [SetStrokeCaps](../../system.drawing.drawing2d/customlinecap/setstrokecaps/)(LineCap, LineCap) | Establece las tapas usadas para iniciar y terminar las líneas que forman esta tapa personalizada. |

### Ver también

* namespace [System.Drawing.Drawing2D](../../system.drawing.drawing2d/)
* assembly [Aspose.Drawing](../../)


