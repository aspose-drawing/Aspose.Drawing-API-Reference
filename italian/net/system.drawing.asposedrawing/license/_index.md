---
title: "Licenza della classe"
second_title: "Riferimento API di Aspose.Drawing per .NET"
description: "System.Drawing.AsposeDrawing.License classe. Fornisce metodi per licenziare il componente"
type: docs
weight: 20
url: /it/net/system.drawing.asposedrawing/license/
---
## License class

Fornisce metodi per licenziare il componente.

```csharp
public class License
```

## Costruttori

| Nome | Descrizione |
| --- | --- |
| [License](license/)() | Il costruttore predefinito. |

## Metodi

| Nome | Descrizione |
| --- | --- |
| [SetLicense](../../system.drawing.asposedrawing/license/setlicense/#setlicense)(Stream) | Licenzia il componente. |
| [SetLicense](../../system.drawing.asposedrawing/license/setlicense/#setlicense_1)(string) | Licenzia il componente. |

## Esempi

In questo esempio, verrà tentato di trovare un file di licenza denominato MyLicense.lic nella cartella che contiene il componente, nella cartella che contiene l'assembly chiamante, nella cartella dell'assembly di ingresso e quindi nelle risorse incorporate dell'assembly chiamante.

```csharp
[C#]

License license = new License();
license.SetLicense("MyLicense.lic");

```

### Vedi anche

* namespace [System.Drawing.AsposeDrawing](../../system.drawing.asposedrawing/)
* assembly [Aspose.Drawing](../../)


