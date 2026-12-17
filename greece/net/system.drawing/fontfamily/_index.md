---
title: "Κλάση FontFamily"
second_title: "Aspose.Drawing για .NET Αναφορά API"
description: "Κλάση System.Drawing.FontFamily. Ορίζει μια ομάδα γραμματοσειρών που έχουν παρόμοιο βασικό σχέδιο και ορισμένες παραλλαγές σε στυλ. Αυτή η κλάση δεν μπορεί να κληρονομηθεί."
type: docs
weight: 500
url: /el/net/system.drawing/fontfamily/
---
## FontFamily class

Ορίζει μια ομάδα γραμματοσειρών που έχουν παρόμοιο βασικό σχέδιο και ορισμένες παραλλαγές σε στυλ. Αυτή η κλάση δεν μπορεί να κληρονομηθεί.

```csharp
public sealed class FontFamily : IDisposable
```

## Κατασκευαστές

| Όνομα | Περιγραφή |
| --- | --- |
| [FontFamily](fontfamily/#constructor)(string) | Αρχικοποιεί μια νέα παρουσία της κλάσης `FontFamily` με το καθορισμένο όνομα. |
| [FontFamily](fontfamily/#constructor_1)(string, FontCollection) | Αρχικοποιεί μια νέα παρουσία της κλάσης `FontFamily`. |

## Ιδιότητες

| Όνομα | Περιγραφή |
| --- | --- |
| static [GenericMonospace](../../system.drawing/fontfamily/genericmonospace/) { get; } | Λαμβάνει μια γενική μονόχωρη FontFamily. |
| static [GenericSansSerif](../../system.drawing/fontfamily/genericsansserif/) { get; } | Λαμβάνει ένα γενικό αντικείμενο FontFamily sans serif. |
| static [GenericSerif](../../system.drawing/fontfamily/genericserif/) { get; } | Λαμβάνει μια γενική serif FontFamily. |
| [Name](../../system.drawing/fontfamily/name/) { get; } | Λαμβάνει το όνομα αυτής της FontFamily. |
| static [Families](../../system.drawing/fontfamily/families/) { get; } | Λαμβάνει έναν πίνακα που περιέχει όλα τα αντικείμενα FontFamily που σχετίζονται με το τρέχον πλαίσιο γραφικών. |

## Μέθοδοι

| Όνομα | Περιγραφή |
| --- | --- |
| [Dispose](../../system.drawing/fontfamily/dispose/)() | Απελευθερώνει όλους τους πόρους που χρησιμοποιεί αυτή η FontFamily. |
| override [Equals](../../system.drawing/fontfamily/equals/)(object) | Δείχνει εάν το καθορισμένο αντικείμενο είναι FontFamily και είναι ταυτόσημο με αυτή τη FontFamily. |
| [GetCellAscent](../../system.drawing/fontfamily/getcellascent/)(FontStyle) | Επιστρέφει την ανόρθωση κελιού, σε μονάδες σχεδίασης, της FontFamily του καθορισμένου στυλ. |
| [GetCellDescent](../../system.drawing/fontfamily/getcelldescent/)(FontStyle) | Επιστρέφει την καθοδική απόσταση του κελιού, σε μονάδες σχεδίασης, της FontFamily του καθορισμένου στυλ. |
| [GetEmHeight](../../system.drawing/fontfamily/getemheight/)(FontStyle) | Επιστρέφει το ύψος, σε μονάδες σχεδίασης γραμματοσειράς, του τετραγώνου EM για το καθορισμένο στυλ. |
| override [GetHashCode](../../system.drawing/fontfamily/gethashcode/)() | Λαμβάνει έναν κωδικό κατακερματισμού για αυτή τη FontFamily. |
| [GetLineSpacing](../../system.drawing/fontfamily/getlinespacing/)(FontStyle) | Επιστρέφει το διάστιχο, σε μονάδες σχεδίασης, της FontFamily του καθορισμένου στυλ. Το διάστιχο είναι η κάθετη απόσταση μεταξύ των βασικών γραμμών δύο διαδοχικών γραμμών κειμένου. |
| [GetName](../../system.drawing/fontfamily/getname/)(int) | Επιστρέφει το όνομα, στη καθορισμένη γλώσσα, αυτής της FontFamily. |
| [IsStyleAvailable](../../system.drawing/fontfamily/isstyleavailable/)(FontStyle) | Δείχνει εάν η καθορισμένη απαρίθμηση FontStyle είναι διαθέσιμη. |

### Δείτε επίσης

* namespace [System.Drawing](../../system.drawing/)
* assembly [Aspose.Drawing](../../)


