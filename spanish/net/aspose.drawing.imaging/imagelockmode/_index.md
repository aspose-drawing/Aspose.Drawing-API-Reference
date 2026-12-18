---
title: "Enumeración ImageLockMode"
second_title: "Referencia de API de Aspose.Drawing para .NET"
description: "Aspose.Drawing.Imaging.ImageLockMode enum. Especifica los indicadores que se pasan al parámetro flags del método LockBits. El método LockBits bloquea una porción de una imagen para que pueda leer o escribir los datos de píxel."
type: docs
weight: 750
url: /es/net/aspose.drawing.imaging/imagelockmode/
---
## ImageLockMode enumeration

Especifica los indicadores que se pasan al parámetro flags del método [`LockBits`](../../aspose.drawing/bitmap/lockbits/). El método [`LockBits`](../../aspose.drawing/bitmap/lockbits/) bloquea una porción de una imagen para que pueda leer o escribir los datos de píxel.

```csharp
public enum ImageLockMode
```

### Valores

| Nombre | Valor | Descripción |
| --- | --- | --- |
| ReadOnly | `1` | Especifica que una parte de la imagen está bloqueada para lectura. |
| WriteOnly | `2` | Especifica que una parte de la imagen está bloqueada para escritura. |
| ReadWrite | `3` | Especifica que una parte de la imagen está bloqueada para lectura o escritura. |
| UserInputBuffer | `4` | Especifica que el búfer utilizado para leer o escribir datos de píxel es asignado por el usuario. Si este indicador está activado, el parámetro *flags* del método [`LockBits`](../../aspose.drawing/bitmap/lockbits/) funciona como un parámetro de entrada (y posiblemente como un parámetro de salida). Si este indicador se desactiva, entonces el parámetro *flags* funciona solo como un parámetro de salida. |

### Ver también

* namespace [Aspose.Drawing.Imaging](../../aspose.drawing.imaging/)
* assembly [Aspose.Drawing.Common](../../)


