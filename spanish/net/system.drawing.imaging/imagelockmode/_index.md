---
title: "Enumeración ImageLockMode"
second_title: "Referencia de API de Aspose.Drawing para .NET"
description: "Enumeración System.Drawing.Imaging.ImageLockMode. Especifica los indicadores que se pasan al parámetro flags del método LockBits. El método LockBits bloquea una parte de una imagen para que pueda leer o escribir los datos de píxeles"
type: docs
weight: 770
url: /es/net/system.drawing.imaging/imagelockmode/
---
## ImageLockMode enumeration

Especifica los indicadores que se pasan al parámetro flags del método [`LockBits`](../../system.drawing/bitmap/lockbits/). El método [`LockBits`](../../system.drawing/bitmap/lockbits/) bloquea una parte de una imagen para que pueda leer o escribir los datos de píxeles.

```csharp
public enum ImageLockMode
```

### Valores

| Nombre | Valor | Descripción |
| --- | --- | --- |
| ReadOnly | `1` | Especifica que una parte de la imagen está bloqueada para lectura. |
| WriteOnly | `2` | Especifica que una parte de la imagen está bloqueada para escritura. |
| ReadWrite | `3` | Especifica que una parte de la imagen está bloqueada para lectura o escritura. |
| UserInputBuffer | `4` | Especifica que el búfer utilizado para leer o escribir datos de píxeles es asignado por el usuario. Si este indicador está activado, el parámetro *flags* del método [`LockBits`](../../system.drawing/bitmap/lockbits/) sirve como parámetro de entrada (y posiblemente como parámetro de salida). Si este indicador está desactivado, entonces el parámetro *flags* sirve solo como parámetro de salida. |

### Ver también

* namespace [System.Drawing.Imaging](../../system.drawing.imaging/)
* assembly [Aspose.Drawing](../../)


