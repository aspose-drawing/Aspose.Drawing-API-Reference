---
title: "Κατηγορία Icon"
second_title: "Aspose.Drawing για .NET Αναφορά API"
description: "Aspose.Drawing.Icon class. Αντιπροσωπεύει ένα εικονίδιο Windows, το οποίο είναι μια μικρή bitmap εικόνα που χρησιμοποιείται για την αναπαράσταση ενός αντικειμένου. Τα εικονίδια μπορούν να θεωρηθούν ως διαφανή bitmap, αν και το μέγεθός τους καθορίζεται από το σύστημα."
type: docs
weight: 540
url: /el/net/aspose.drawing/icon/
---
## Icon class

Αναπαριστά ένα εικονίδιο Windows, το οποίο είναι μια μικρή bitmap εικόνα που χρησιμοποιείται για την αναπαράσταση ενός αντικειμένου. Τα εικονίδια μπορούν να θεωρηθούν ως διαφανή bitmap, αν και το μέγεθός τους καθορίζεται από το σύστημα.

```csharp
public sealed class Icon : ICloneable, IDisposable, ISerializable
```

## Κατασκευαστές

| Όνομα | Περιγραφή |
| --- | --- |
| [Icon](icon/#constructor_2)(Stream) | Αρχικοποιεί μια νέα παρουσία της κλάσης `Icon` από το καθορισμένο ρεύμα δεδομένων. |
| [Icon](icon/#constructor_5)(string) | Αρχικοποιεί μια νέα παρουσία της κλάσης `Icon` από το καθορισμένο όνομα αρχείου. |
| [Icon](icon/#constructor)(Icon, Size) | Αρχικοποιεί μια νέα παρουσία της κλάσης `Icon` και προσπαθεί να βρει μια έκδοση του εικονιδίου που ταιριάζει στο ζητούμενο μέγεθος. |
| [Icon](icon/#constructor_3)(Stream, Size) | Αρχικοποιεί μια νέα παρουσία της κλάσης `Icon` του καθορισμένου μεγέθους από το καθορισμένο ρεύμα. |
| [Icon](icon/#constructor_6)(string, Size) | Αρχικοποιεί μια νέα παρουσία της κλάσης `Icon` του καθορισμένου μεγέθους από το καθορισμένο αρχείο. |
| [Icon](icon/#constructor_8)(Type, string) | Αρχικοποιεί μια νέα παρουσία της κλάσης `Icon` από έναν πόρο στην καθορισμένη συναρμολόγηση. |
| [Icon](icon/#constructor_1)(Icon, int, int) | Αρχικοποιεί μια νέα παρουσία της κλάσης `Icon` και προσπαθεί να βρει μια έκδοση του εικονιδίου που ταιριάζει στο ζητούμενο μέγεθος.. |
| [Icon](icon/#constructor_4)(Stream, int, int) | Αρχικοποιεί μια νέα παρουσία της κλάσης `Icon` από το καθορισμένο ρεύμα δεδομένων και με το καθορισμένο πλάτος και ύψος. |
| [Icon](icon/#constructor_7)(string, int, int) | Αρχικοποιεί μια νέα παρουσία της κλάσης `Icon` με το καθορισμένο πλάτος και ύψος από το καθορισμένο αρχείο. |

## Ιδιότητες

| Όνομα | Περιγραφή |
| --- | --- |
| [Handle](../../aspose.drawing/icon/handle/) { get; } | Αποκτά το χειριστήριο για αυτό το Icon. Αυτό δεν είναι αντίγραφο του χειριστηρίου· μην το ελευθερώσετε. |
| [Height](../../aspose.drawing/icon/height/) { get; } | Αποκτά το ύψος αυτού του Icon. |
| [Size](../../aspose.drawing/icon/size/) { get; } | Αποκτά το μέγεθος αυτού του Icon. |
| [Width](../../aspose.drawing/icon/width/) { get; } | Λαμβάνει το πλάτος αυτού του Icon. |

## Μέθοδοι

| Όνομα | Περιγραφή |
| --- | --- |
| static [ExtractAssociatedIcon](../../aspose.drawing/icon/extractassociatedicon/)(string) | Επιστρέφει μια αναπαράσταση εικονιδίου μιας εικόνας που περιέχεται στο καθορισμένο αρχείο. |
| static [FromHandle](../../aspose.drawing/icon/fromhandle/)(IntPtr) | Δημιουργεί ένα GDI+ Icon από το καθορισμένο Windows handle σε εικονίδιο (HICON). |
| [Clone](../../aspose.drawing/icon/clone/)() | Κλωνοποιεί το Icon, δημιουργώντας μια αντίγραφο εικόνας. |
| [Dispose](../../aspose.drawing/icon/dispose/)() | Εκτελεί εργασίες ορισμένες από την εφαρμογή που σχετίζονται με την απελευθέρωση, την αποδέσμευση ή την επαναφορά μη διαχειριζόμενων πόρων. |
| [Save](../../aspose.drawing/icon/save/)(Stream) | Αποθηκεύει αυτό το Icon στο καθορισμένο ρεύμα εξόδου (Stream). |
| [ToBitmap](../../aspose.drawing/icon/tobitmap/)() | Μετατρέπει αυτό το Icon σε GDI+ Bitmap. |
| override [ToString](../../aspose.drawing/icon/tostring/)() | Λαμβάνει μια αναγνώσιμη από άνθρωπο συμβολοσειρά που περιγράφει το Icon. |

### Δείτε επίσης

* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


