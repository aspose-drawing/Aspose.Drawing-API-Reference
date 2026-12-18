---
title: "Klass License"
second_title: "Aspose.Drawing för .NET API-referens"
description: "System.Drawing.AsposeDrawing.License klass. Tillhandahåller metoder för att licensiera komponenten"
type: docs
weight: 20
url: /sv/net/system.drawing.asposedrawing/license/
---
## License class

Tillhandahåller metoder för att licensiera komponenten.

```csharp
public class License
```

## Konstruktörer

| Namn | Beskrivning |
| --- | --- |
| [License](license/)() | Standardkonstruktorn. |

## Metoder

| Namn | Beskrivning |
| --- | --- |
| [SetLicense](../../system.drawing.asposedrawing/license/setlicense/#setlicense)(Stream) | Licensierar komponenten. |
| [SetLicense](../../system.drawing.asposedrawing/license/setlicense/#setlicense_1)(string) | Licensierar komponenten. |

## Exempel

I det här exemplet kommer ett försök att hitta en licensfil med namnet MyLicense.lic i mappen som innehåller komponenten, i mappen som innehåller den anropande sammansättningen, i mappen för start‑sammansättningen och sedan i de inbäddade resurserna för den anropande sammansättningen.

```csharp
[C#]

License license = new License();
license.SetLicense("MyLicense.lic");

```

### Se även

* namespace [System.Drawing.AsposeDrawing](../../system.drawing.asposedrawing/)
* assembly [Aspose.Drawing](../../)


