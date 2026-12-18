---
title: "Klasse License"
second_title: "Aspose.Drawing voor .NET API-referentie"
description: "Aspose.Drawing.License class. Biedt methoden om het component te licentiëren"
type: docs
weight: 860
url: /nl/net/aspose.drawing/license/
---
## License class

Biedt methoden om het component te licentiëren.

```csharp
public class License
```

## Constructors

| Naam | Beschrijving |
| --- | --- |
| [License](license/)() | Initialiseert een nieuw exemplaar van deze class. |

## Methoden

| Naam | Beschrijving |
| --- | --- |
| [SetLicense](../../aspose.drawing/license/setlicense/#setlicense)(Stream) | Licentieert het component. |
| [SetLicense](../../aspose.drawing/license/setlicense/#setlicense_1)(string) | Licentieert het component. |

## Voorbeelden

In dit voorbeeld wordt geprobeerd een licentiebestand met de naam MyLicense.lic te vinden in de map die de component bevat, in de map die de aanroepende assembly bevat, in de map van de entry-assembly en vervolgens in de ingebedde resources van de aanroepende assembly.

```csharp
[C#]

License license = new License();
license.SetLicense("MyLicense.lic");

```

### Zie ook

* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


