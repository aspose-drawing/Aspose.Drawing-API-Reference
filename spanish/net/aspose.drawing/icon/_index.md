---
title: "Clase Icon"
second_title: "Referencia de API de Aspose.Drawing para .NET"
description: "Clase Aspose.Drawing.Icon. Representa un ícono de Windows que es una pequeña imagen de mapa de bits utilizada para representar un objeto. Los íconos pueden considerarse como mapas de bits transparentes aunque su tamaño lo determina el sistema"
type: docs
weight: 540
url: /es/net/aspose.drawing/icon/
---
## Icon class

Representa un ícono de Windows, que es una pequeña imagen bitmap utilizada para representar un objeto. Los íconos pueden considerarse como bitmaps transparentes, aunque su tamaño lo determina el sistema.

```csharp
public sealed class Icon : ICloneable, IDisposable, ISerializable
```

## Constructores

| Nombre | Descripción |
| --- | --- |
| [Icon](icon/#constructor_2)(Stream) | Inicializa una nueva instancia de la clase `Icon` a partir del flujo de datos especificado. |
| [Icon](icon/#constructor_5)(string) | Inicializa una nueva instancia de la clase `Icon` a partir del nombre de archivo especificado. |
| [Icon](icon/#constructor)(Icon, Size) | Inicializa una nueva instancia de la clase `Icon` y trata de encontrar una versión del ícono que coincida con el tamaño solicitado. |
| [Icon](icon/#constructor_3)(Stream, Size) | Inicializa una nueva instancia de la clase `Icon` del tamaño especificado a partir del flujo especificado. |
| [Icon](icon/#constructor_6)(string, Size) | Inicializa una nueva instancia de la clase `Icon` del tamaño especificado a partir del archivo especificado. |
| [Icon](icon/#constructor_8)(Type, string) | Inicializa una nueva instancia de la clase `Icon` a partir de un recurso en el ensamblado especificado. |
| [Icon](icon/#constructor_1)(Icon, int, int) | Inicializa una nueva instancia de la clase `Icon` y trata de encontrar una versión del ícono que coincida con el tamaño solicitado.. |
| [Icon](icon/#constructor_4)(Stream, int, int) | Inicializa una nueva instancia de la clase `Icon` a partir del flujo de datos especificado y con el ancho y alto especificados. |
| [Icon](icon/#constructor_7)(string, int, int) | Inicializa una nueva instancia de la clase `Icon` con el ancho y alto especificados a partir del archivo especificado. |

## Propiedades

| Nombre | Descripción |
| --- | --- |
| [Handle](../../aspose.drawing/icon/handle/) { get; } | Obtiene el manejador de este Icon. No es una copia del manejador; no lo libere. |
| [Height](../../aspose.drawing/icon/height/) { get; } | Obtiene la altura de este Icon. |
| [Size](../../aspose.drawing/icon/size/) { get; } | Obtiene el tamaño de este Icon. |
| [Width](../../aspose.drawing/icon/width/) { get; } | Obtiene el ancho de este Icon. |

## Métodos

| Nombre | Descripción |
| --- | --- |
| static [ExtractAssociatedIcon](../../aspose.drawing/icon/extractassociatedicon/)(string) | Devuelve una representación de ícono de una imagen que está contenida en el archivo especificado. |
| static [FromHandle](../../aspose.drawing/icon/fromhandle/)(IntPtr) | Crea un ícono GDI+ a partir del manejador de Windows especificado a un ícono (HICON). |
| [Clone](../../aspose.drawing/icon/clone/)() | Clona el Icon, creando una imagen duplicada. |
| [Dispose](../../aspose.drawing/icon/dispose/)() | Ejecuta tareas definidas por la aplicación asociadas con liberar, liberar o restablecer recursos no administrados. |
| [Save](../../aspose.drawing/icon/save/)(Stream) | Guarda este Icon en el flujo de salida especificado. |
| [ToBitmap](../../aspose.drawing/icon/tobitmap/)() | Convierte este Icon a un mapa de bits GDI+. |
| override [ToString](../../aspose.drawing/icon/tostring/)() | Obtiene una cadena legible por humanos que describe el Icon. |

### Ver también

* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


