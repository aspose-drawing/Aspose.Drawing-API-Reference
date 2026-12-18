---
title: "Klass License"
second_title: "Aspose.Drawing för .NET API-referens"
description: "Klassen Aspose.Drawing.License. Tillhandahåller metoder för att licensiera komponenten."
type: docs
weight: 860
url: /sv/net/aspose.drawing/license/
---
## License class

Tillhandahåller metoder för att licensiera komponenten.

```csharp
public class License
```

## Konstruktörer

| Namn | Beskrivning |
| --- | --- |
| [License](license/)() | Initierar en ny instans av denna klass. |

## Metoder

| Namn | Beskrivning |
| --- | --- |
| [SetLicense](../../aspose.drawing/license/setlicense/#setlicense)(Stream) | Licensierar komponenten. |
| [SetLicense](../../aspose.drawing/license/setlicense/#setlicense_1)(string) | Licensierar komponenten. |

## Exempel

I det här exemplet kommer ett försök att göras att hitta en licensfil med namnet MyLicense.lic i mappen som innehåller komponenten, i mappen som innehåller den anropande sammansättningen, i mappen för start‑sammansättningen och sedan i de inbäddade resurserna för den anropande sammansättningen.

```csharp
[C#]

License license = new License();
license.SetLicense("MyLicense.lic");

```

### Se även

* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


