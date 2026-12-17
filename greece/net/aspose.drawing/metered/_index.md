---
title: "Κλάση Metered"
second_title: "Aspose.Drawing για .NET Αναφορά API"
description: "Aspose.Drawing.Metered class. Παρέχει μεθόδους για τον ορισμό κλειδιού μέτρησης."
type: docs
weight: 870
url: /el/net/aspose.drawing/metered/
---
## Metered class

Παρέχει μεθόδους για τον ορισμό κλειδιού με μέτρηση.

```csharp
public sealed class Metered : IDisposable
```

## Κατασκευαστές

| Όνομα | Περιγραφή |
| --- | --- |
| [Metered](metered/)() | Αρχικοποιεί ένα νέο αντικείμενο της κλάσης `Metered`. |

## Μέθοδοι

| Όνομα | Περιγραφή |
| --- | --- |
| [Dispose](../../aspose.drawing/metered/dispose/)() | Εκτελεί εργασίες ορισμένες από την εφαρμογή που σχετίζονται με την απελευθέρωση, την αποδέσμευση ή την επαναφορά μη διαχειριζόμενων πόρων. |
| [SetMeteredKey](../../aspose.drawing/metered/setmeteredkey/)(string, string) | Ορίζει το δημόσιο και ιδιωτικό κλειδί μετρητή |
| static [GetConsumptionCredit](../../aspose.drawing/metered/getconsumptioncredit/)() | Λαμβάνει το πιστωτικό ποσό κατανάλωσης. |
| static [GetConsumptionQuantity](../../aspose.drawing/metered/getconsumptionquantity/)() | Λαμβάνει το μέγεθος αρχείου κατανάλωσης. |

## Παραδείγματα

Σε αυτό το παράδειγμα, θα γίνει προσπάθεια να οριστεί το δημόσιο και ιδιωτικό κλειδί του μετρητή

```csharp
[C#]

Metered matered = new Metered();
matered.SetMeteredKey("PublicKey", "PrivateKey");


[Visual Basic]

Dim matered As Metered = New Metered
matered.SetMeteredKey("PublicKey", "PrivateKey")
```

το αρχείο component jar:

```csharp
Metered matered = new Metered();
matered.setMeteredKey("PublicKey", "PrivateKey");
```

### Δείτε επίσης

* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


