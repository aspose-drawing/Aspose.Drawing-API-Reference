---
title: "Κλάση TextureBrush"
second_title: "Aspose.Drawing για .NET Αναφορά API"
description: "Aspose.Drawing.TextureBrush class. Κάθε ιδιότητα της κλάσης TextureBrush είναι ένα αντικείμενο Brush που χρησιμοποιεί μια εικόνα για να γεμίσει το εσωτερικό ενός σχήματος. Αυτή η κλάση δεν μπορεί να κληρονομηθεί"
type: docs
weight: 1210
url: /el/net/aspose.drawing/texturebrush/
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
| [Image](../../aspose.drawing/texturebrush/image/) { get; } | Αποκτά το αντικείμενο Image που σχετίζεται με αυτό το αντικείμενο TextureBrush. |
| [Transform](../../aspose.drawing/texturebrush/transform/) { get; set; } | Λαμβάνει ή ορίζει ένα αντίγραφο του αντικειμένου Matrix που ορίζει μια τοπική γεωμετρική μετασχηματισμό για την εικόνα που σχετίζεται με αυτό το αντικείμενο TextureBrush. |
| [WrapMode](../../aspose.drawing/texturebrush/wrapmode/) { get; set; } | Λαμβάνει ή ορίζει μια απαρίθμηση WrapMode που υποδεικνύει τη λειτουργία περιτύλιξης για αυτό το αντικείμενο TextureBrush. |

## Μέθοδοι

| Όνομα | Περιγραφή |
| --- | --- |
| override [Clone](../../aspose.drawing/texturebrush/clone/)() | Δημιουργεί ένα ακριβές αντίγραφο αυτού του αντικειμένου TextureBrush. |
| [Dispose](../../aspose.drawing/brush/dispose/)() | Απελευθερώνει όλους τους πόρους που χρησιμοποιούνται από αυτό το αντικείμενο Brush. |
| [MultiplyTransform](../../aspose.drawing/texturebrush/multiplytransform/#multiplytransform)(Matrix) | Πολλαπλασιάζει το αντικείμενο Matrix που αντιπροσωπεύει τη τοπική γεωμετρική μετασχηματισμό αυτού του αντικειμένου TextureBrush με το καθορισμένο αντικείμενο Matrix, προσθέτοντάς το στην αρχή. |
| [MultiplyTransform](../../aspose.drawing/texturebrush/multiplytransform/#multiplytransform_1)(Matrix, MatrixOrder) | Πολλαπλασιάζει το αντικείμενο Matrix που αντιπροσωπεύει τη τοπική γεωμετρική μετασχηματισμό αυτού του αντικειμένου TextureBrush με το καθορισμένο αντικείμενο Matrix με τη καθορισμένη σειρά. |
| [ResetTransform](../../aspose.drawing/texturebrush/resettransform/)() | Επαναφέρει την ιδιότητα Transform αυτού του αντικειμένου TextureBrush στην ταυτότητα. |
| [RotateTransform](../../aspose.drawing/texturebrush/rotatetransform/#rotatetransform)(float) | Περιστρέφει τη τοπική γεωμετρική μετασχηματισμό αυτού του αντικειμένου TextureBrush κατά το καθορισμένο ποσό. Αυτή η μέθοδος προσθέτει την περιστροφή στην αρχή του μετασχηματισμού. |
| [RotateTransform](../../aspose.drawing/texturebrush/rotatetransform/#rotatetransform_1)(float, MatrixOrder) | Περιστρέφει τη τοπική γεωμετρική μετασχηματισμό αυτού του αντικειμένου TextureBrush κατά το καθορισμένο ποσό με την καθορισμένη σειρά. |
| [ScaleTransform](../../aspose.drawing/texturebrush/scaletransform/#scaletransform)(float, float) | Κλιμακώνει τη τοπική γεωμετρική μετασχηματισμό αυτού του αντικειμένου TextureBrush κατά τα καθορισμένα ποσά. Αυτή η μέθοδος προσθέτει τον πίνακα κλιμάκωσης στον μετασχηματισμό. |
| [ScaleTransform](../../aspose.drawing/texturebrush/scaletransform/#scaletransform_1)(float, float, MatrixOrder) | Κλιμακώνει τη τοπική γεωμετρική μετασχηματισμό αυτού του αντικειμένου TextureBrush κατά τα καθορισμένα ποσά με την καθορισμένη σειρά. |
| [TranslateTransform](../../aspose.drawing/texturebrush/translatetransform/#translatetransform)(float, float) | Μετακινεί τη τοπική γεωμετρική μετασχηματισμό αυτού του αντικειμένου TextureBrush κατά τις καθορισμένες διαστάσεις. Αυτή η μέθοδος προσθέτει τη μετάφραση στον μετασχηματισμό. |
| [TranslateTransform](../../aspose.drawing/texturebrush/translatetransform/#translatetransform_1)(float, float, MatrixOrder) | Μετακινεί τη τοπική γεωμετρική μετασχηματισμό αυτού του αντικειμένου TextureBrush κατά τις καθορισμένες διαστάσεις με την καθορισμένη σειρά. |

### Δείτε επίσης

* class [Brush](../brush/)
* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


