---
title: "Classe License"
second_title: "Aspose.Drawing pour .NET Référence de l'API"
description: "Classe System.Drawing.AsposeDrawing.License. Fournit des méthodes pour licencier le composant."
type: docs
weight: 20
url: /fr/net/system.drawing.asposedrawing/license/
---
## License class

Fournit des méthodes pour licencier le composant.

```csharp
public class License
```

## Constructeurs

| Nom | Description |
| --- | --- |
| [License](license/)() | Le constructeur par défaut. |

## Méthodes

| Nom | Description |
| --- | --- |
| [SetLicense](../../system.drawing.asposedrawing/license/setlicense/#setlicense)(Stream) | Licence le composant. |
| [SetLicense](../../system.drawing.asposedrawing/license/setlicense/#setlicense_1)(string) | Licence le composant. |

## Exemples

Dans cet exemple, une tentative sera faite de trouver un fichier de licence nommé MyLicense.lic dans le dossier contenant le composant, dans le dossier contenant l'assembly appelant, dans le dossier de l'assembly d'entrée, puis dans les ressources incorporées de l'assembly appelant.

```csharp
[C#]

License license = new License();
license.SetLicense("MyLicense.lic");

```

### Voir aussi

* namespace [System.Drawing.AsposeDrawing](../../system.drawing.asposedrawing/)
* assembly [Aspose.Drawing](../../)


