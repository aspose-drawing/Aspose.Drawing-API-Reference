---
title: "Κλάση Font"
second_title: "Aspose.Drawing για .NET Αναφορά API"
description: "Κλάση System.Drawing.Font. Ορίζει μια συγκεκριμένη μορφή κειμένου που περιλαμβάνει το μέγεθος και τα χαρακτηριστικά στυλ της γραμματοσειράς. Αυτή η κλάση δεν μπορεί να κληρονομηθεί"
type: docs
weight: 490
url: /el/net/system.drawing/font/
---
## Font class

Ορίζει μια συγκεκριμένη μορφή κειμένου, συμπεριλαμβανομένων του τύπου γραμματοσειράς, του μεγέθους και των χαρακτηριστικών στυλ. Αυτή η κλάση δεν μπορεί να κληρονομηθεί.

```csharp
public sealed class Font : IDisposable
```

## Κατασκευαστές

| Όνομα | Περιγραφή |
| --- | --- |
| [Font](font/#constructor)(Font, FontStyle) | Αρχικοποιεί ένα νέο αντικείμενο της κλάσης `Font` χρησιμοποιεί τη συγκεκριμένη υπάρχουσα Font και την απαρίθμηση FontStyle.. |
| [Font](font/#constructor_1)(FontFamily, float) | Αρχικοποιεί ένα νέο αντικείμενο της κλάσης `Font`. |
| [Font](font/#constructor_7)(string, float) | Αρχικοποιεί ένα νέο αντικείμενο της κλάσης `Font` χρησιμοποιώντας ένα καθορισμένο μέγεθος. |
| [Font](font/#constructor_2)(FontFamily, float, FontStyle) | Αρχικοποιεί ένα νέο αντικείμενο της κλάσης `Font` χρησιμοποιώντας ένα καθορισμένο μέγεθος και στυλ.. |
| [Font](font/#constructor_6)(FontFamily, float, GraphicsUnit) | Αρχικοποιεί ένα νέο αντικείμενο της κλάσης `Font` χρησιμοποιώντας ένα καθορισμένο μέγεθος και μονάδα. Ορίζει το στυλ σε Regular. |
| [Font](font/#constructor_8)(string, float, FontStyle) | Αρχικοποιεί ένα νέο αντικείμενο της κλάσης `Font` χρησιμοποιώντας ένα καθορισμένο μέγεθος και στυλ. |
| [Font](font/#constructor_12)(string, float, GraphicsUnit) | Αρχικοποιεί ένα νέο αντικείμενο της κλάσης `Font` χρησιμοποιώντας ένα καθορισμένο μέγεθος και μονάδα. Το στυλ ορίζεται σε Regular. |
| [Font](font/#constructor_3)(FontFamily, float, FontStyle, GraphicsUnit) | Αρχικοποιεί ένα νέο αντικείμενο της κλάσης `Font` χρησιμοποιώντας ένα καθορισμένο μέγεθος, στυλ και μονάδα. |
| [Font](font/#constructor_9)(string, float, FontStyle, GraphicsUnit) | Αρχικοποιεί ένα νέο αντικείμενο της κλάσης `Font` χρησιμοποιώντας ένα καθορισμένο μέγεθος, στυλ και μονάδα. |
| [Font](font/#constructor_4)(FontFamily, float, FontStyle, GraphicsUnit, byte) | Αρχικοποιεί ένα νέο αντικείμενο της κλάσης `Font` χρησιμοποιώντας ένα καθορισμένο μέγεθος, στυλ, μονάδα και σύνολο χαρακτήρων.. |
| [Font](font/#constructor_10)(string, float, FontStyle, GraphicsUnit, byte) | Αρχικοποιεί ένα νέο αντικείμενο της κλάσης `Font` χρησιμοποιώντας ένα καθορισμένο μέγεθος, στυλ, μονάδα και σύνολο χαρακτήρων. |
| [Font](font/#constructor_5)(FontFamily, float, FontStyle, GraphicsUnit, byte, bool) | Αρχικοποιεί ένα νέο αντικείμενο της κλάσης `Font` χρησιμοποιώντας ένα καθορισμένο μέγεθος, στυλ, μονάδα και σύνολο χαρακτήρων.. |
| [Font](font/#constructor_11)(string, float, FontStyle, GraphicsUnit, byte, bool) | Αρχικοποιεί ένα νέο αντικείμενο της κλάσης `Font` χρησιμοποιώντας το καθορισμένο μέγεθος, στυλ, μονάδα και σύνολο χαρακτήρων. |

## Ιδιότητες

| Όνομα | Περιγραφή |
| --- | --- |
| [Bold](../../system.drawing/font/bold/) { get; } | Λαμβάνει μια τιμή που υποδεικνύει εάν αυτή η Font είναι έντονη. |
| [FontFamily](../../system.drawing/font/fontfamily/) { get; } | Λαμβάνει το FontFamily που σχετίζεται με αυτή τη Font. |
| [GdiCharSet](../../system.drawing/font/gdicharset/) { get; } | Λαμβάνει μια τιμή byte που καθορίζει το σύνολο χαρακτήρων GDI που χρησιμοποιεί αυτή η Font. |
| [GdiVerticalFont](../../system.drawing/font/gdiverticalfont/) { get; } | Λαμβάνει μια τιμή που υποδεικνύει εάν αυτή η Font προέρχεται από μια κατακόρυφη γραμματοσειρά GDI.. |
| [Height](../../system.drawing/font/height/) { get; } | Λαμβάνει το διάστημα γραμμής αυτής της γραμματοσειράς. |
| [IsSystemFont](../../system.drawing/font/issystemfont/) { get; } | Λαμβάνει μια τιμή που υποδεικνύει εάν η γραμματοσειρά είναι μέλος των SystemFonts. |
| [Italic](../../system.drawing/font/italic/) { get; } | Λαμβάνει μια τιμή που υποδεικνύει εάν αυτή η Font είναι πλάγια. |
| [Name](../../system.drawing/font/name/) { get; } | Λαμβάνει το όνομα προσώπου αυτής της Font. |
| [OriginalFontName](../../system.drawing/font/originalfontname/) { get; } | Λαμβάνει το όνομα της γραμματοσειράς που καθορίστηκε αρχικά. |
| [Size](../../system.drawing/font/size/) { get; } | Λαμβάνει το μέγεθος em αυτής της Font, μετρημένο στις μονάδες που καθορίζονται από την ιδιότητα Unit. |
| [SizeInPoints](../../system.drawing/font/sizeinpoints/) { get; } | Λαμβάνει το μέγεθος em, σε σημεία, αυτής της Font. |
| [Strikeout](../../system.drawing/font/strikeout/) { get; } | Λαμβάνει μια τιμή που υποδεικνύει εάν αυτή η Font καθορίζει οριζόντια γραμμή μέσω της γραμματοσειράς. |
| [Style](../../system.drawing/font/style/) { get; } | Λαμβάνει πληροφορίες στυλ για αυτή τη Font. |
| [SystemFontName](../../system.drawing/font/systemfontname/) { get; } | Λαμβάνει το όνομα της συστημικής γραμματοσειράς εάν η ιδιότητα IsSystemFont επιστρέφει true. |
| [Underline](../../system.drawing/font/underline/) { get; } | Λαμβάνει μια τιμή που υποδεικνύει εάν αυτή η Font είναι υπογραμμισμένη. |
| [Unit](../../system.drawing/font/unit/) { get; } | Λαμβάνει τη μονάδα μέτρησης για αυτή τη Font. |

## Μέθοδοι

| Όνομα | Περιγραφή |
| --- | --- |
| [Clone](../../system.drawing/font/clone/)() | Δημιουργεί ένα ακριβές αντίγραφο αυτής της Font. |
| [Dispose](../../system.drawing/font/dispose/)() | Απελευθερώνει όλους τους πόρους που χρησιμοποιεί αυτή η Font. |
| override [Equals](../../system.drawing/font/equals/)(object) | Υποδεικνύει εάν το καθορισμένο αντικείμενο είναι μια Font και έχει τις ίδιες τιμές ιδιοτήτων FontFamily, GdiVerticalFont, GdiCharSet, Style, Size και Unit με αυτή τη Font. |
| override [GetHashCode](../../system.drawing/font/gethashcode/)() | Λαμβάνει τον κωδικό hash για αυτή τη Font. |
| [GetHeight](../../system.drawing/font/getheight/#getheight)() | Επιστρέφει το διάστημα γραμμής, σε εικονοστοιχεία, αυτής της Font. |
| [GetHeight](../../system.drawing/font/getheight/#getheight_1)(float) | Επιστρέφει το ύψος, σε εικονοστοιχεία, αυτής της Font όταν σχεδιάζεται σε συσκευή με την καθορισμένη κάθετη ανάλυση. |
| [GetHeight](../../system.drawing/font/getheight/#getheight_2)(Graphics) | Επιστρέφει το διάστημα γραμμής, στη τρέχουσα μονάδα ενός καθορισμένου Graphics, αυτής της font. |
| override [ToString](../../system.drawing/font/tostring/)() | Επιστρέφει μια αναγνώσιμη από άνθρωπο αναπαράσταση συμβολοσειράς αυτής της Font. |

### Δείτε επίσης

* namespace [System.Drawing](../../system.drawing/)
* assembly [Aspose.Drawing](../../)


