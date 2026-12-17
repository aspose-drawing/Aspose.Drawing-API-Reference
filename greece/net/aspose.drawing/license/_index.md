---
title: "Κλάση License"
second_title: "Aspose.Drawing για .NET Αναφορά API"
description: "Aspose.Drawing.License class. Παρέχει μεθόδους για την αδειοδότηση του στοιχείου"
type: docs
weight: 860
url: /el/net/aspose.drawing/license/
---
## License class

Παρέχει μεθόδους για την αδειοδότηση του στοιχείου.

```csharp
public class License
```

## Κατασκευαστές

| Όνομα | Περιγραφή |
| --- | --- |
| [License](license/)() | Αρχικοποιεί μια νέα παρουσία αυτής της κλάσης. |

## Μέθοδοι

| Όνομα | Περιγραφή |
| --- | --- |
| [SetLicense](../../aspose.drawing/license/setlicense/#setlicense)(Stream) | Παρέχει άδεια στο στοιχείο. |
| [SetLicense](../../aspose.drawing/license/setlicense/#setlicense_1)(string) | Παρέχει άδεια στο στοιχείο. |

## Παραδείγματα

Σε αυτό το παράδειγμα, θα γίνει προσπάθεια να βρεθεί ένα αρχείο άδειας με όνομα MyLicense.lic στον φάκελο που περιέχει το στοιχείο, στον φάκελο που περιέχει το καλούντα assembly, στον φάκελο του entry assembly και, τέλος, στους ενσωματωμένους πόρους του καλούντος assembly.

```csharp
[C#]

License license = new License();
license.SetLicense("MyLicense.lic");

```

### Δείτε επίσης

* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


