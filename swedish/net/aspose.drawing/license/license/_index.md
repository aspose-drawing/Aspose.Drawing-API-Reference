---
title: "License.License"
second_title: "Aspose.Drawing för .NET API-referens"
description: "Licens‑konstruktor. Initierar en ny instans av den här klassen"
type: docs
weight: 10
url: /sv/net/aspose.drawing/license/license/
---
## License constructor

Initierar en ny instans av denna klass.

```csharp
public License()
```

## Exempel

I det här exemplet kommer ett försök att göras att hitta en licensfil med namnet MyLicense.lic i mappen som innehåller komponenten, i mappen som innehåller den anropande sammansättningen, i mappen för start‑sammansättningen och sedan i de inbäddade resurserna för den anropande sammansättningen.

```csharp
[C#]

License license = new License();
license.SetLicense("MyLicense.lic");


[Visual Basic]

Dim license As license = New license
License.SetLicense("MyLicense.lic")
```

komponent‑jar‑filen:

```csharp
License license = new License();
license.setLicense("MyLicense.lic");
```

### Se även

* class [License](../)
* namespace [Aspose.Drawing](../../license/)
* assembly [Aspose.Drawing.Common](../../../)


