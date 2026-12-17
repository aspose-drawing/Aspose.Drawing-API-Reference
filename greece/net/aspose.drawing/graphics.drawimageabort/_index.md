---
title: "Αντιπρόσωπος Graphics.DrawImageAbort"
second_title: "Aspose.Drawing για .NET Αναφορά API"
description: "Παρέχει μια μέθοδο callback για την απόφαση πότε η μέθοδος DrawImage πρέπει να ακυρώσει πρόωρα την εκτέλεση και να σταματήσει τη σχεδίαση μιας εικόνας"
type: docs
weight: 510
url: /el/net/aspose.drawing/graphics.drawimageabort/
---
## Graphics.DrawImageAbort delegate

Παρέχει μια μέθοδο callback για την απόφαση πότε η μέθοδος [`DrawImage`](../graphics/drawimage/) πρέπει να ακυρώσει πρόωρα την εκτέλεση και να σταματήσει τη σχεδίαση μιας εικόνας.

```csharp
public delegate bool DrawImageAbort(IntPtr callbackdata);
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| callbackdata | IntPtr | Εσωτερικός δείκτης που καθορίζει δεδομένα για τη μέθοδο callback. Αυτή η παράμετρος δεν παρέχεται από όλες τις υπερφορτώσεις της μεθόδου [`DrawImage`](../graphics/drawimage/). Μπορείτε να ελέγξετε την απουσία της ελέγχοντας την τιμή Μηδέν. |

### Τιμή Επιστροφής

Αυτή η μέθοδος επιστρέφει true εάν αποφασίσει ότι η μέθοδος [`DrawImage`](../graphics/drawimage/) πρέπει να σταματήσει πρόωρα την εκτέλεση. Διαφορετικά επιστρέφει false για να υποδείξει ότι η μέθοδος [`DrawImage`](../graphics/drawimage/) πρέπει να συνεχίσει την εκτέλεση.

### Δείτε επίσης

* class [Graphics](../graphics/)
* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


