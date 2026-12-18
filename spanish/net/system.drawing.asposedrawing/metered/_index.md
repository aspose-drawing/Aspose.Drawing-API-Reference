---
title: "Clase Metered"
second_title: "Referencia de API de Aspose.Drawing para .NET"
description: "Clase System.Drawing.AsposeDrawing.Metered. Proporciona métodos para establecer la clave medida"
type: docs
weight: 30
url: /es/net/system.drawing.asposedrawing/metered/
---
## Metered class

Proporciona métodos para establecer la clave medida.

```csharp
public sealed class Metered : IDisposable
```

## Constructores

| Nombre | Descripción |
| --- | --- |
| [Metered](metered/)() | Inicializa una nueva instancia de la clase `Metered`. |

## Métodos

| Nombre | Descripción |
| --- | --- |
| [Dispose](../../system.drawing.asposedrawing/metered/dispose/)() | Ejecuta tareas definidas por la aplicación asociadas con liberar, liberar o restablecer recursos no administrados. |
| [SetMeteredKey](../../system.drawing.asposedrawing/metered/setmeteredkey/)(string, string) | Establece la clave pública y privada medida |
| static [GetConsumptionCredit](../../system.drawing.asposedrawing/metered/getconsumptioncredit/)() | Obtiene el crédito de consumo. |
| static [GetConsumptionQuantity](../../system.drawing.asposedrawing/metered/getconsumptionquantity/)() | Obtiene el tamaño del archivo de consumo. |

## Ejemplos

En este ejemplo, se intentará establecer la clave pública y privada medida

```csharp
[C#]

Metered matered = new Metered();
matered.SetMeteredKey("PublicKey", "PrivateKey");


[Visual Basic]

Dim matered As Metered = New Metered
matered.SetMeteredKey("PublicKey", "PrivateKey")
```

### Ver también

* namespace [System.Drawing.AsposeDrawing](../../system.drawing.asposedrawing/)
* assembly [Aspose.Drawing](../../)


