---
title: "Κλάση License"
second_title: "Aspose.Drawing για .NET Αναφορά API"
description: "System.Drawing.AsposeDrawing.License κλάση. Παρέχει μεθόδους για την αδειοδότηση του στοιχείου"
type: docs
weight: 20
url: /el/net/system.drawing.asposedrawing/license/
---
## License class

Παρέχει μεθόδους για την αδειοδότηση του στοιχείου.

```csharp
public class License
```

## Κατασκευαστές

| Όνομα | Περιγραφή |
| --- | --- |
| [License](license/)() | Ο προεπιλεγμένος κατασκευαστής. |

## Μέθοδοι

| Όνομα | Περιγραφή |
| --- | --- |
| [SetLicense](../../system.drawing.asposedrawing/license/setlicense/#setlicense)(Stream) | Παρέχει άδεια στο στοιχείο. |
| [SetLicense](../../system.drawing.asposedrawing/license/setlicense/#setlicense_1)(string) | Παρέχει άδεια στο στοιχείο. |

## Παραδείγματα

Σε αυτό το παράδειγμα, θα γίνει προσπάθεια να βρεθεί ένα αρχείο αδείας με όνομα MyLicense.lic στο φάκελο που περιέχει το component, στο φάκελο που περιέχει το calling assembly, στο φάκελο του entry assembly και, στη συνέχεια, στους ενσωματωμένους πόρους του calling assembly.

```csharp
[C#]

License license = new License();
license.SetLicense("MyLicense.lic");

```

### Δείτε επίσης

* namespace [System.Drawing.AsposeDrawing](../../system.drawing.asposedrawing/)
* assembly [Aspose.Drawing](../../)


