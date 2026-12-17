---
title: "Κλάση TextureBrush"
second_title: "Aspose.Drawing για .NET Αναφορά API"
description: "Κλάση System.Drawing.TextureBrush. Κάθε ιδιότητα της κλάσης TextureBrush είναι ένα αντικείμενο Brush που χρησιμοποιεί μια εικόνα για να γεμίσει το εσωτερικό ενός σχήματος. Αυτή η κλάση δεν μπορεί να κληρονομηθεί."
type: docs
weight: 1210
url: /el/net/system.drawing/texturebrush/
---
## TextureBrush class

Κάθε ιδιότητα της κλάσης TextureBrush είναι ένα αντικείμενο Brush που χρησιμοποιεί μια εικόνα για να γεμίσει το εσωτερικό ενός σχήματος. Αυτή η κλάση δεν μπορεί να κληρονομηθεί.

```csharp
public sealed class TextureBrush : Brush
```

## Κατασκευαστές

| Όνομα | Περιγραφή |
| --- | --- |
| [TextureBrush](texturebrush/#constructor)(Image) | Αρχικοποιεί μια νέα παρουσία της κλάσης `TextureBrush` που χρησιμοποιεί την καθορισμένη εικόνα. |
| [TextureBrush](texturebrush/#constructor_3)(Image, RectangleF) | Αρχικοποιεί μια νέα παρουσία της κλάσης `TextureBrush` που χρησιμοποιεί την καθορισμένη εικόνα και το οριοθετημένο ορθογώνιο. |
| [TextureBrush](texturebrush/#constructor_1)(Image, WrapMode) | Αρχικοποιεί μια νέα παρουσία της κλάσης `TextureBrush` που χρησιμοποιεί την καθορισμένη εικόνα και τη λειτουργία περιτύλιξης. |
| [TextureBrush](texturebrush/#constructor_4)(Image, RectangleF, ImageAttributes) | Αρχικοποιεί μια νέα παρουσία της κλάσης `TextureBrush` που χρησιμοποιεί την καθορισμένη εικόνα, το οριοθετημένο ορθογώνιο και τα χαρακτηριστικά εικόνας. |
| [TextureBrush](texturebrush/#constructor_2)(Image, WrapMode, RectangleF) | Αρχικοποιεί μια νέα παρουσία της κλάσης `TextureBrush` που χρησιμοποιεί την καθορισμένη εικόνα, τη λειτουργία περιτύλιξης και το οριοθετημένο ορθογώνιο. |

## Ιδιότητες

| Όνομα | Περιγραφή |
| --- | --- |
| [Image](../../system.drawing/texturebrush/image/) { get; } | Αποκτά το αντικείμενο Image που σχετίζεται με αυτό το αντικείμενο TextureBrush. |
| [Transform](../../system.drawing/texturebrush/transform/) { get; set; } | Λαμβάνει ή ορίζει ένα αντίγραφο του αντικειμένου Matrix που ορίζει μια τοπική γεωμετρική μετασχηματισμό για την εικόνα που σχετίζεται με αυτό το αντικείμενο TextureBrush. |
| [WrapMode](../../system.drawing/texturebrush/wrapmode/) { get; set; } | Λαμβάνει ή ορίζει μια απαρίθμηση WrapMode που υποδεικνύει τη λειτουργία περιτύλιξης για αυτό το αντικείμενο TextureBrush. |

## Μέθοδοι

| Όνομα | Περιγραφή |
| --- | --- |
| override [Clone](../../system.drawing/texturebrush/clone/)() | Δημιουργεί ένα ακριβές αντίγραφο αυτού του αντικειμένου TextureBrush. |
| [Dispose](../../system.drawing/brush/dispose/)() | Απελευθερώνει όλους τους πόρους που χρησιμοποιούνται από αυτό το αντικείμενο Brush. |
| [MultiplyTransform](../../system.drawing/texturebrush/multiplytransform/#multiplytransform)(Matrix) | Πολλαπλασιάζει το αντικείμενο Matrix που αντιπροσωπεύει τη τοπική γεωμετρική μετασχηματισμό αυτού του αντικειμένου TextureBrush με το καθορισμένο αντικείμενο Matrix, προσθέτοντάς το στην αρχή. |
| [MultiplyTransform](../../system.drawing/texturebrush/multiplytransform/#multiplytransform_1)(Matrix, MatrixOrder) | Πολλαπλασιάζει το αντικείμενο Matrix που αντιπροσωπεύει τη τοπική γεωμετρική μετασχηματισμό αυτού του αντικειμένου TextureBrush με το καθορισμένο αντικείμενο Matrix με τη καθορισμένη σειρά. |
| [ResetTransform](../../system.drawing/texturebrush/resettransform/)() | Επαναφέρει την ιδιότητα Transform αυτού του αντικειμένου TextureBrush στην ταυτότητα. |
| [RotateTransform](../../system.drawing/texturebrush/rotatetransform/#rotatetransform)(float) | Περιστρέφει τη τοπική γεωμετρική μετασχηματισμό αυτού του αντικειμένου TextureBrush κατά το καθορισμένο ποσό. Αυτή η μέθοδος προσθέτει την περιστροφή στην αρχή του μετασχηματισμού. |
| [RotateTransform](../../system.drawing/texturebrush/rotatetransform/#rotatetransform_1)(float, MatrixOrder) | Περιστρέφει τη τοπική γεωμετρική μετασχηματισμό αυτού του αντικειμένου TextureBrush κατά το καθορισμένο ποσό με την καθορισμένη σειρά. |
| [ScaleTransform](../../system.drawing/texturebrush/scaletransform/#scaletransform)(float, float) | Κλιμακώνει τη τοπική γεωμετρική μετασχηματισμό αυτού του αντικειμένου TextureBrush κατά τα καθορισμένα ποσά. Αυτή η μέθοδος προσθέτει τον πίνακα κλιμάκωσης στον μετασχηματισμό. |
| [ScaleTransform](../../system.drawing/texturebrush/scaletransform/#scaletransform_1)(float, float, MatrixOrder) | Κλιμακώνει τη τοπική γεωμετρική μετασχηματισμό αυτού του αντικειμένου TextureBrush κατά τα καθορισμένα ποσά με την καθορισμένη σειρά. |
| [TranslateTransform](../../system.drawing/texturebrush/translatetransform/#translatetransform)(float, float) | Μετακινεί τη τοπική γεωμετρική μετασχηματισμό αυτού του αντικειμένου TextureBrush κατά τις καθορισμένες διαστάσεις. Αυτή η μέθοδος προσθέτει τη μετάφραση στον μετασχηματισμό. |
| [TranslateTransform](../../system.drawing/texturebrush/translatetransform/#translatetransform_1)(float, float, MatrixOrder) | Μετακινεί τη τοπική γεωμετρική μετασχηματισμό αυτού του αντικειμένου TextureBrush κατά τις καθορισμένες διαστάσεις με την καθορισμένη σειρά. |

### Δείτε επίσης

* class [Brush](../brush/)
* namespace [System.Drawing](../../system.drawing/)
* assembly [Aspose.Drawing](../../)


