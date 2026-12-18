---
title: "Licenza della classe"
second_title: "Riferimento API di Aspose.Drawing per .NET"
description: "Classe Aspose.Drawing.License. Fornisce metodi per licenziare il componente."
type: docs
weight: 860
url: /it/net/aspose.drawing/license/
---
## License class

Fornisce metodi per licenziare il componente.

```csharp
public class License
```

## Costruttori

| Nome | Descrizione |
| --- | --- |
| [License](license/)() | Inizializza una nuova istanza di questa classe. |

## Metodi

| Nome | Descrizione |
| --- | --- |
| [SetLicense](../../aspose.drawing/license/setlicense/#setlicense)(Stream) | Licenzia il componente. |
| [SetLicense](../../aspose.drawing/license/setlicense/#setlicense_1)(string) | Licenzia il componente. |

## Esempi

In questo esempio, verrà tentato di trovare un file di licenza denominato MyLicense.lic nella cartella che contiene il componente, nella cartella che contiene l'assembly chiamante, nella cartella dell'assembly di ingresso e poi nelle risorse incorporate dell'assembly chiamante.

```csharp
[C#]

License license = new License();
license.SetLicense("MyLicense.lic");

```

### Vedi anche

* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


