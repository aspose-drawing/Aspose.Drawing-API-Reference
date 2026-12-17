---
title: "License.SetLicense"
second_title: "Aspose.Drawing για .NET Αναφορά API"
description: "Μέθοδος License. Αδειοδοτεί το στοιχείο"
type: docs
weight: 20
url: /el/net/system.drawing.asposedrawing/license/setlicense/
---
## SetLicense(string) {#setlicense_1}

Παρέχει άδεια στο στοιχείο.

```csharp
public void SetLicense(string licenseName)
```

## Παρατηρήσεις

Προσπαθεί να βρει την άδεια στις ακόλουθες τοποθεσίες:

1. Σαφής διαδρομή.

2. Ο φάκελος που περιέχει το Aspose component assembly.

3. Ο φάκελος που περιέχει το calling assembly του πελάτη.

4. Ο φάκελος που περιέχει το entry (startup) assembly.

5. Ένας ενσωματωμένος πόρος στο calling assembly του πελάτη.

**Note:**On the .NET Compact Framework, tries to find the license only in these locations:

1. Σαφής διαδρομή.

2. Ένας ενσωματωμένος πόρος στο calling assembly του πελάτη.

## Παραδείγματα

Σε αυτό το παράδειγμα, θα γίνει προσπάθεια να βρεθεί ένα αρχείο αδείας με όνομα MyLicense.lic στο φάκελο που περιέχει το component, στο φάκελο που περιέχει το calling assembly, στο φάκελο του entry assembly και, στη συνέχεια, στους ενσωματωμένους πόρους του calling assembly.

```csharp
[C#]

License license = new License();
license.SetLicense("MyLicense.lic");


[Visual Basic]

Dim license As License = New License
license.SetLicense("MyLicense.lic")
```

Μπορεί να είναι πλήρες ή σύντομο όνομα αρχείου ή όνομα ενσωματωμένου πόρου. Χρησιμοποιήστε μια κενή συμβολοσειρά για να μεταβείτε σε λειτουργία αξιολόγησης.

### Δείτε επίσης

* class [License](../)
* namespace [System.Drawing.AsposeDrawing](../../license/)
* assembly [Aspose.Drawing](../../../)

---

## SetLicense(Stream) {#setlicense}

Παρέχει άδεια στο στοιχείο.

```csharp
public void SetLicense(Stream stream)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| stream | Stream | Μια ροή που περιέχει την άδεια. |

## Παρατηρήσεις

Χρησιμοποιήστε αυτή τη μέθοδο για να φορτώσετε μια άδεια από μια ροή.

## Παραδείγματα

```csharp
[C#]

License license = new License();
license.SetLicense(myStream);


[Visual Basic]

Dim license as License = new License
license.SetLicense(myStream)
```

### Δείτε επίσης

* class [License](../)
* namespace [System.Drawing.AsposeDrawing](../../license/)
* assembly [Aspose.Drawing](../../../)


