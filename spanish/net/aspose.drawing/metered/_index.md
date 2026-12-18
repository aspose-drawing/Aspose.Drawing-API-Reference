---
title: "Clase Metered"
second_title: "Referencia de API de Aspose.Drawing para .NET"
description: "Aspose.Drawing.Metered class. Proporciona métodos para establecer la clave medida"
type: docs
weight: 870
url: /es/net/aspose.drawing/metered/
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
| [Dispose](../../aspose.drawing/metered/dispose/)() | Ejecuta tareas definidas por la aplicación asociadas con liberar, liberar o restablecer recursos no administrados. |
| [SetMeteredKey](../../aspose.drawing/metered/setmeteredkey/)(string, string) | Establece la clave pública y privada medida |
| static [GetConsumptionCredit](../../aspose.drawing/metered/getconsumptioncredit/)() | Obtiene el crédito de consumo. |
| static [GetConsumptionQuantity](../../aspose.drawing/metered/getconsumptionquantity/)() | Obtiene el tamaño del archivo de consumo. |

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

el archivo jar del componente:

```csharp
Metered matered = new Metered();
matered.setMeteredKey("PublicKey", "PrivateKey");
```

### Ver también

* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


