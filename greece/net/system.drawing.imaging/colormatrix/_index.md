---
title: "Κλάση ColorMatrix"
second_title: "Aspose.Drawing για .NET Αναφορά API"
description: "Κλάση System.Drawing.Imaging.ColorMatrix. Ορίζει έναν πίνακα 5 x 5 που περιέχει τις συντεταγμένες για το χώρο RGBA. Πολλές μέθοδοι της κλάσης ImageAttributes προσαρμόζουν τα χρώματα της εικόνας χρησιμοποιώντας έναν πίνακα χρωμάτων. Αυτή η κλάση δεν μπορεί να κληρονομηθεί."
type: docs
weight: 630
url: /el/net/system.drawing.imaging/colormatrix/
---
## ColorMatrix class

Ορίζει έναν πίνακα 5 x 5 που περιέχει τις συντεταγμένες του χώρου RGBA. Πολλές μέθοδοι της κλάσης ImageAttributes προσαρμόζουν τα χρώματα της εικόνας χρησιμοποιώντας έναν πίνακα χρωμάτων. Αυτή η κλάση δεν μπορεί να κληρονομηθεί.

```csharp
public sealed class ColorMatrix
```

## Κατασκευαστές

| Όνομα | Περιγραφή |
| --- | --- |
| [ColorMatrix](colormatrix/#constructor)() | Αρχικοποιεί ένα νέο αντικείμενο της κλάσης `ColorMatrix`. |
| [ColorMatrix](colormatrix/#constructor_1)(float[][]) | Αρχικοποιεί ένα νέο αντικείμενο της κλάσης `ColorMatrix` χρησιμοποιώντας τα στοιχεία στον καθορισμένο πίνακα *newColorMatrix*. |

## Ιδιότητες

| Όνομα | Περιγραφή |
| --- | --- |
| [Item](../../system.drawing.imaging/colormatrix/item/) { get; set; } | Αποκτά ή ορίζει το στοιχείο στη συγκεκριμένη γραμμή και στήλη στο ColorMatrix. |
| [Matrix00](../../system.drawing.imaging/colormatrix/matrix00/) { get; set; } | Αποκτά ή ορίζει το στοιχείο στη γραμμή 0 (μηδέν) και στήλη 0 αυτού του ColorMatrix. |
| [Matrix01](../../system.drawing.imaging/colormatrix/matrix01/) { get; set; } | Αποκτά ή ορίζει το στοιχείο στη γραμμή 0 (μηδέν) και πρώτη στήλη αυτού του ColorMatrix. |
| [Matrix02](../../system.drawing.imaging/colormatrix/matrix02/) { get; set; } | Αποκτά ή ορίζει το στοιχείο στη γραμμή 0 (μηδέν) και δεύτερη στήλη αυτού του ColorMatrix. |
| [Matrix03](../../system.drawing.imaging/colormatrix/matrix03/) { get; set; } | Αποκτά ή ορίζει το στοιχείο στη γραμμή 0 (μηδέν) και τρίτη στήλη αυτού του ColorMatrix. |
| [Matrix04](../../system.drawing.imaging/colormatrix/matrix04/) { get; set; } | Αποκτά ή ορίζει το στοιχείο στη γραμμή 0 (μηδέν) και τέταρτη στήλη αυτού του ColorMatrix. |
| [Matrix10](../../system.drawing.imaging/colormatrix/matrix10/) { get; set; } | Αποκτά ή ορίζει το στοιχείο στην πρώτη γραμμή και στήλη 0 (μηδέν) αυτού του ColorMatrix. |
| [Matrix11](../../system.drawing.imaging/colormatrix/matrix11/) { get; set; } | Αποκτά ή ορίζει το στοιχείο στην πρώτη γραμμή και πρώτη στήλη αυτού του ColorMatrix. |
| [Matrix12](../../system.drawing.imaging/colormatrix/matrix12/) { get; set; } | Αποκτά ή ορίζει το στοιχείο στην πρώτη γραμμή και δεύτερη στήλη αυτού του ColorMatrix. |
| [Matrix13](../../system.drawing.imaging/colormatrix/matrix13/) { get; set; } | Αποκτά ή ορίζει το στοιχείο στην πρώτη γραμμή και τρίτη στήλη αυτού του ColorMatrix. |
| [Matrix14](../../system.drawing.imaging/colormatrix/matrix14/) { get; set; } | Αποκτά ή ορίζει το στοιχείο στην πρώτη γραμμή και τέταρτη στήλη αυτού του ColorMatrix. |
| [Matrix20](../../system.drawing.imaging/colormatrix/matrix20/) { get; set; } | Αποκτά ή ορίζει το στοιχείο στη δεύτερη γραμμή και στήλη 0 (μηδέν) αυτού του ColorMatrix. |
| [Matrix21](../../system.drawing.imaging/colormatrix/matrix21/) { get; set; } | Αποκτά ή ορίζει το στοιχείο στη δεύτερη γραμμή και πρώτη στήλη αυτού του ColorMatrix. |
| [Matrix22](../../system.drawing.imaging/colormatrix/matrix22/) { get; set; } | Αποκτά ή ορίζει το στοιχείο στη δεύτερη γραμμή και δεύτερη στήλη αυτού του ColorMatrix. |
| [Matrix23](../../system.drawing.imaging/colormatrix/matrix23/) { get; set; } | Αποκτά ή ορίζει το στοιχείο στη δεύτερη γραμμή και τρίτη στήλη αυτού του ColorMatrix. |
| [Matrix24](../../system.drawing.imaging/colormatrix/matrix24/) { get; set; } | Αποκτά ή ορίζει το στοιχείο στη δεύτερη γραμμή και τέταρτη στήλη αυτού του ColorMatrix. |
| [Matrix30](../../system.drawing.imaging/colormatrix/matrix30/) { get; set; } | Αποκτά ή ορίζει το στοιχείο στην τρίτη γραμμή και στήλη 0 (μηδέν) αυτού του ColorMatrix. |
| [Matrix31](../../system.drawing.imaging/colormatrix/matrix31/) { get; set; } | Αποκτά ή ορίζει το στοιχείο στην τρίτη γραμμή και πρώτη στήλη αυτού του ColorMatrix. |
| [Matrix32](../../system.drawing.imaging/colormatrix/matrix32/) { get; set; } | Αποκτά ή ορίζει το στοιχείο στην τρίτη γραμμή και δεύτερη στήλη αυτού του ColorMatrix. |
| [Matrix33](../../system.drawing.imaging/colormatrix/matrix33/) { get; set; } | Αποκτά ή ορίζει το στοιχείο στην τρίτη γραμμή και τρίτη στήλη αυτού του ColorMatrix. |
| [Matrix34](../../system.drawing.imaging/colormatrix/matrix34/) { get; set; } | Αποκτά ή ορίζει το στοιχείο στην τρίτη γραμμή και τέταρτη στήλη αυτού του ColorMatrix. |
| [Matrix40](../../system.drawing.imaging/colormatrix/matrix40/) { get; set; } | Αποκτά ή ορίζει το στοιχείο στην τέταρτη γραμμή και στήλη 0 (μηδέν) αυτού του ColorMatrix. |
| [Matrix41](../../system.drawing.imaging/colormatrix/matrix41/) { get; set; } | Λαμβάνει ή ορίζει το στοιχείο στην τέταρτη γραμμή και την πρώτη στήλη αυτού του T:.ColorMatrix. |
| [Matrix42](../../system.drawing.imaging/colormatrix/matrix42/) { get; set; } | Λαμβάνει ή ορίζει το στοιχείο στην τέταρτη γραμμή και τη δεύτερη στήλη αυτού του ColorMatrix. |
| [Matrix43](../../system.drawing.imaging/colormatrix/matrix43/) { get; set; } | Λαμβάνει ή ορίζει το στοιχείο στην τέταρτη γραμμή και την τρίτη στήλη αυτού του ColorMatrix. |
| [Matrix44](../../system.drawing.imaging/colormatrix/matrix44/) { get; set; } | Λαμβάνει ή ορίζει το στοιχείο στην τέταρτη γραμμή και την τέταρτη στήλη αυτού του ColorMatrix. |

### Δείτε επίσης

* namespace [System.Drawing.Imaging](../../system.drawing.imaging/)
* assembly [Aspose.Drawing](../../)


