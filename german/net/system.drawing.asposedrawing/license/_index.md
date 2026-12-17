---
title: "Klasse License"
second_title: "Aspose.Drawing für .NET API-Referenz"
description: "System.Drawing.AsposeDrawing.License Klasse. Stellt Methoden zum Lizenzieren der Komponente bereit"
type: docs
weight: 20
url: /de/net/system.drawing.asposedrawing/license/
---
## License class

Stellt Methoden zur Lizenzierung der Komponente bereit.

```csharp
public class License
```

## Konstruktoren

| Name | Beschreibung |
| --- | --- |
| [License](license/)() | Der Standardkonstruktor. |

## Methoden

| Name | Beschreibung |
| --- | --- |
| [SetLicense](../../system.drawing.asposedrawing/license/setlicense/#setlicense)(Stream) | Lizenziert die Komponente. |
| [SetLicense](../../system.drawing.asposedrawing/license/setlicense/#setlicense_1)(string) | Lizenziert die Komponente. |

## Beispiele

In diesem Beispiel wird versucht, eine Lizenzdatei mit dem Namen MyLicense.lic im Ordner zu finden, der die Komponente enthält, im Ordner, der die aufrufende Assembly enthält, im Ordner der Einstieg-Assembly und dann in den eingebetteten Ressourcen der aufrufenden Assembly.

```csharp
[C#]

License license = new License();
license.SetLicense("MyLicense.lic");

```

### Siehe auch

* namespace [System.Drawing.AsposeDrawing](../../system.drawing.asposedrawing/)
* assembly [Aspose.Drawing](../../)


