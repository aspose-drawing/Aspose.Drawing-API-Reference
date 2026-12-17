---
title: "Κλάση StringFormat"
second_title: "Aspose.Drawing για .NET Αναφορά API"
description: "Aspose.Drawing.StringFormat class. Συνοψίζει πληροφορίες διάταξης κειμένου όπως ευθυγράμμιση, προσανατολισμό και στάσεις στηλοθέτη, καθώς και χειρισμούς εμφάνισης όπως εισαγωγή αποσιωπητικών, αντικατάσταση εθνικών ψηφίων και χαρακτηριστικά OpenType. Αυτή η κλάση δεν μπορεί να κληρονομηθεί."
type: docs
weight: 1090
url: /el/net/aspose.drawing/stringformat/
---
## StringFormat class

Περιλαμβάνει πληροφορίες διάταξης κειμένου (όπως ευθυγράμμιση, προσανατολισμό και διακοπές) και χειρισμούς εμφάνισης (όπως εισαγωγή αποσιωπητικού και αντικατάσταση εθνικών ψηφίων) καθώς και λειτουργίες OpenType. Αυτή η κλάση δεν μπορεί να κληρονομηθεί.

```csharp
public sealed class StringFormat : IDisposable
```

## Κατασκευαστές

| Όνομα | Περιγραφή |
| --- | --- |
| [StringFormat](stringformat/#constructor)() | Αρχικοποιεί μια νέα παρουσία της κλάσης `StringFormat`. |
| [StringFormat](stringformat/#constructor_1)(StringFormat) | Αρχικοποιεί μια νέα παρουσία της κλάσης `StringFormat` από το καθορισμένο υπάρχον αντικείμενο StringFormat. |
| [StringFormat](stringformat/#constructor_2)(StringFormatFlags) | Αρχικοποιεί μια νέα παρουσία της κλάσης `StringFormat` με την καθορισμένη απαρίθμηση StringFormatFlags. |
| [StringFormat](stringformat/#constructor_3)(StringFormatFlags, int) | Αρχικοποιεί μια νέα παρουσία της κλάσης `StringFormat` με την καθορισμένη απαρίθμηση [`StringFormatFlags`](../stringformatflags/) και γλώσσα. |

## Ιδιότητες

| Όνομα | Περιγραφή |
| --- | --- |
| static [GenericDefault](../../aspose.drawing/stringformat/genericdefault/) { get; } | Αποκτά ένα γενικό προεπιλεγμένο αντικείμενο StringFormat. |
| static [GenericTypographic](../../aspose.drawing/stringformat/generictypographic/) { get; } | Αποκτά ένα γενικό τυπογραφικό αντικείμενο StringFormat. |
| [Alignment](../../aspose.drawing/stringformat/alignment/) { get; set; } | Αποκτά ή ορίζει πληροφορίες ευθυγράμμισης κειμένου στο κατακόρυφο επίπεδο. |
| [DigitSubstitutionLanguage](../../aspose.drawing/stringformat/digitsubstitutionlanguage/) { get; } | Αποκτά τη γλώσσα που χρησιμοποιείται όταν οι τοπικοί αριθμοί αντικαθίστανται από δυτικούς αριθμούς. |
| [DigitSubstitutionMethod](../../aspose.drawing/stringformat/digitsubstitutionmethod/) { get; } | Αποκτά τη μέθοδο που θα χρησιμοποιηθεί για την αντικατάσταση ψηφίων. |
| [FormatFlags](../../aspose.drawing/stringformat/formatflags/) { get; set; } | Αποκτά ή ορίζει μια απαρίθμηση StringFormatFlags που περιέχει πληροφορίες μορφοποίησης. |
| [HotkeyPrefix](../../aspose.drawing/stringformat/hotkeyprefix/) { get; set; } | Αποκτά ή ορίζει το αντικείμενο HotkeyPrefix για αυτό το αντικείμενο StringFormat. |
| [LineAlignment](../../aspose.drawing/stringformat/linealignment/) { get; set; } | Αποκτά ή ορίζει την ευθυγράμμιση της γραμμής στο οριζόντιο επίπεδο. |
| [Trimming](../../aspose.drawing/stringformat/trimming/) { get; set; } | Αποκτά ή ορίζει την απαρίθμηση StringTrimming για αυτό το αντικείμενο StringFormat. |

## Μέθοδοι

| Όνομα | Περιγραφή |
| --- | --- |
| [Clone](../../aspose.drawing/stringformat/clone/)() | Δημιουργεί ένα ακριβές αντίγραφο αυτού του αντικειμένου `StringFormat`. |
| [Dispose](../../aspose.drawing/stringformat/dispose/)() | Απελευθερώνει όλους τους πόρους που χρησιμοποιεί αυτό το αντικείμενο StringFormat. |
| [GetTabStops](../../aspose.drawing/stringformat/gettabstops/)(out float) | Λαμβάνει τις θέσεις στηλοθέτη για αυτό το αντικείμενο StringFormat. |
| [SetDigitSubstitution](../../aspose.drawing/stringformat/setdigitsubstitution/)(int, StringDigitSubstitute) | Καθορίζει τη γλώσσα και τη μέθοδο που θα χρησιμοποιηθούν όταν οι τοπικοί αριθμοί αντικαθίστανται από δυτικούς αριθμούς. |
| [SetMeasurableCharacterRanges](../../aspose.drawing/stringformat/setmeasurablecharacterranges/)(CharacterRange[]) | Καθορίζει έναν πίνακα δομών CharacterRange που αντιπροσωπεύουν τις περιοχές χαρακτήρων που μετρώνται από μια κλήση στη μέθοδο MeasureCharacterRanges. |
| [SetTabStops](../../aspose.drawing/stringformat/settabstops/)(float, float[]) | Ορίζει τις θέσεις στηλοθέτη για αυτό το αντικείμενο StringFormat. |

### Δείτε επίσης

* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


