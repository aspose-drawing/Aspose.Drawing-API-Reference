---
title: "Κλάση ImageAttributes"
second_title: "Aspose.Drawing για .NET Αναφορά API"
description: "System.Drawing.Imaging.ImageAttributes κλάση. Περιέχει πληροφορίες σχετικά με το πώς τα χρώματα bitmap και metafile χειρίζονται κατά τη διάρκεια της απόδοσης."
type: docs
weight: 730
url: /el/net/system.drawing.imaging/imageattributes/
---
## ImageAttributes class

Περιέχει πληροφορίες σχετικά με το πώς τα χρώματα bitmap και metafile χειρίζονται κατά τη διαδικασία απόδοσης.

```csharp
public sealed class ImageAttributes : ICloneable, IDisposable
```

## Κατασκευαστές

| Όνομα | Περιγραφή |
| --- | --- |
| [ImageAttributes](imageattributes/)() | Ο προεπιλεγμένος κατασκευαστής. |

## Μέθοδοι

| Όνομα | Περιγραφή |
| --- | --- |
| [ClearBrushRemapTable](../../system.drawing.imaging/imageattributes/clearbrushremaptable/)() | Καθαρίζει τον πίνακα επαναχαρτογράφησης χρώματος πινέλου αυτού του αντικειμένου ImageAttributes. |
| [ClearColorKey](../../system.drawing.imaging/imageattributes/clearcolorkey/#clearcolorkey)() | Καθαρίζει το κλειδί χρώματος (εύρος διαφάνειας) για την προεπιλεγμένη κατηγορία. |
| [ClearColorKey](../../system.drawing.imaging/imageattributes/clearcolorkey/#clearcolorkey_1)(ColorAdjustType) | Καθαρίζει το κλειδί χρώματος (εύρος διαφάνειας) για μια καθορισμένη κατηγορία. |
| [ClearColorMatrix](../../system.drawing.imaging/imageattributes/clearcolormatrix/#clearcolormatrix)() | Καθαρίζει τον πίνακα προσαρμογής χρώματος για την προεπιλεγμένη κατηγορία. |
| [ClearColorMatrix](../../system.drawing.imaging/imageattributes/clearcolormatrix/#clearcolormatrix_1)(ColorAdjustType) | Καθαρίζει τον πίνακα προσαρμογής χρώματος για μια καθορισμένη κατηγορία. |
| [ClearGamma](../../system.drawing.imaging/imageattributes/cleargamma/#cleargamma)() | Απενεργοποιεί τη διόρθωση γάμμα για την προεπιλεγμένη κατηγορία. |
| [ClearGamma](../../system.drawing.imaging/imageattributes/cleargamma/#cleargamma_1)(ColorAdjustType) | Απενεργοποιεί τη διόρθωση γάμμα για μια καθορισμένη κατηγορία. |
| [ClearNoOp](../../system.drawing.imaging/imageattributes/clearnoop/#clearnoop)() | Καθαρίζει τη ρύθμιση NoOp για την προεπιλεγμένη κατηγορία. |
| [ClearNoOp](../../system.drawing.imaging/imageattributes/clearnoop/#clearnoop_1)(ColorAdjustType) | Καθαρίζει τη ρύθμιση NoOp για μια καθορισμένη κατηγορία. |
| [ClearOutputChannel](../../system.drawing.imaging/imageattributes/clearoutputchannel/#clearoutputchannel)() | Καθαρίζει τη ρύθμιση του καναλιού εξόδου CMYK (κυανό-ματζέντα-κίτρινο-μαύρο) για την προεπιλεγμένη κατηγορία. |
| [ClearOutputChannel](../../system.drawing.imaging/imageattributes/clearoutputchannel/#clearoutputchannel_1)(ColorAdjustType) | Καθαρίζει τη ρύθμιση του καναλιού εξόδου (κυανό-ματζέντα-κίτρινο-μαύρο) για μια καθορισμένη κατηγορία. |
| [ClearOutputChannelColorProfile](../../system.drawing.imaging/imageattributes/clearoutputchannelcolorprofile/#clearoutputchannelcolorprofile)() | Καθαρίζει τη ρύθμιση προφίλ χρώματος του καναλιού εξόδου για την προεπιλεγμένη κατηγορία. |
| [ClearOutputChannelColorProfile](../../system.drawing.imaging/imageattributes/clearoutputchannelcolorprofile/#clearoutputchannelcolorprofile_1)(ColorAdjustType) | Καθαρίζει τη ρύθμιση προφίλ χρώματος του καναλιού εξόδου για μια καθορισμένη κατηγορία. |
| [ClearRemapTable](../../system.drawing.imaging/imageattributes/clearremaptable/#clearremaptable)() | Καθαρίζει τον πίνακα επαναχαρτογράφησης χρώματος για την προεπιλεγμένη κατηγορία. |
| [ClearRemapTable](../../system.drawing.imaging/imageattributes/clearremaptable/#clearremaptable_1)(ColorAdjustType) | Καθαρίζει τον πίνακα επαναχαρτογράφησης χρώματος για μια καθορισμένη κατηγορία. |
| [ClearThreshold](../../system.drawing.imaging/imageattributes/clearthreshold/#clearthreshold)() | Καθαρίζει την τιμή του ορίου για την προεπιλεγμένη κατηγορία. |
| [ClearThreshold](../../system.drawing.imaging/imageattributes/clearthreshold/#clearthreshold_1)(ColorAdjustType) | Καθαρίζει την τιμή του ορίου για μια καθορισμένη κατηγορία. |
| [Clone](../../system.drawing.imaging/imageattributes/clone/)() | Δημιουργεί ένα ακριβές αντίγραφο αυτού του αντικειμένου ImageAttributes. |
| [Dispose](../../system.drawing.imaging/imageattributes/dispose/)() | Απελευθερώνει όλους τους πόρους που χρησιμοποιούνται από αυτό το αντικείμενο ImageAttributes. |
| [GetAdjustedPalette](../../system.drawing.imaging/imageattributes/getadjustedpalette/)(ColorPalette, ColorAdjustType) | Ρυθμίζει τα χρώματα σε μια παλέτα σύμφωνα με τις ρυθμίσεις προσαρμογής μιας καθορισμένης κατηγορίας. |
| [SetBrushRemapTable](../../system.drawing.imaging/imageattributes/setbrushremaptable/)(ColorMap[]) | Ορίζει τον πίνακα επαναχαρτογράφησης χρώματος για την κατηγορία πινέλου. |
| [SetColorKey](../../system.drawing.imaging/imageattributes/setcolorkey/#setcolorkey)(Color, Color) | Ορίζει το κλειδί χρώματος για την προεπιλεγμένη κατηγορία. |
| [SetColorKey](../../system.drawing.imaging/imageattributes/setcolorkey/#setcolorkey_1)(Color, Color, ColorAdjustType) | Ορίζει το κλειδί χρώματος (εύρος διαφάνειας) για μια καθορισμένη κατηγορία. |
| [SetColorMatrices](../../system.drawing.imaging/imageattributes/setcolormatrices/#setcolormatrices)(ColorMatrix, ColorMatrix) | Ορίζει τον πίνακα προσαρμογής χρώματος και τον πίνακα προσαρμογής κλίμακας του γκρι για την προεπιλεγμένη κατηγορία. |
| [SetColorMatrices](../../system.drawing.imaging/imageattributes/setcolormatrices/#setcolormatrices_1)(ColorMatrix, ColorMatrix, ColorMatrixFlag) | Ορίζει τον πίνακα προσαρμογής χρώματος και τον πίνακα προσαρμογής κλίμακας του γκρι για την προεπιλεγμένη κατηγορία. |
| [SetColorMatrices](../../system.drawing.imaging/imageattributes/setcolormatrices/#setcolormatrices_2)(ColorMatrix, ColorMatrix, ColorMatrixFlag, ColorAdjustType) | Ορίζει τον πίνακα προσαρμογής χρώματος και τον πίνακα προσαρμογής κλίμακας του γκρι για μια καθορισμένη κατηγορία. |
| [SetColorMatrix](../../system.drawing.imaging/imageattributes/setcolormatrix/#setcolormatrix)(ColorMatrix) | Ορίζει τον πίνακα προσαρμογής χρώματος για την προεπιλεγμένη κατηγορία. |
| [SetColorMatrix](../../system.drawing.imaging/imageattributes/setcolormatrix/#setcolormatrix_1)(ColorMatrix, ColorMatrixFlag) | Ορίζει τον πίνακα προσαρμογής χρώματος για την προεπιλεγμένη κατηγορία. |
| [SetColorMatrix](../../system.drawing.imaging/imageattributes/setcolormatrix/#setcolormatrix_2)(ColorMatrix, ColorMatrixFlag, ColorAdjustType) | Ορίζει τον πίνακα προσαρμογής χρώματος για μια καθορισμένη κατηγορία. |
| [SetGamma](../../system.drawing.imaging/imageattributes/setgamma/#setgamma)(float) | Ορίζει την τιμή γάμμα για την προεπιλεγμένη κατηγορία. |
| [SetGamma](../../system.drawing.imaging/imageattributes/setgamma/#setgamma_1)(float, ColorAdjustType) | Ορίζει την τιμή γάμμα για μια καθορισμένη κατηγορία. |
| [SetNoOp](../../system.drawing.imaging/imageattributes/setnoop/#setnoop)() | Απενεργοποιεί τη ρύθμιση χρώματος για την προεπιλεγμένη κατηγορία. Μπορείτε να καλέσετε τη μέθοδο [`ClearNoOp`](./clearnoop/) για να επαναφέρετε τις ρυθμίσεις ρύθμισης χρώματος που ήταν ενεργές πριν από την κλήση της μεθόδου [`SetNoOp`](./setnoop/). |
| [SetNoOp](../../system.drawing.imaging/imageattributes/setnoop/#setnoop_1)(ColorAdjustType) | Απενεργοποιεί τη ρύθμιση χρώματος για μια καθορισμένη κατηγορία. Μπορείτε να καλέσετε τη μέθοδο [`ClearNoOp`](./clearnoop/) για να επαναφέρετε τις ρυθμίσεις ρύθμισης χρώματος που ήταν ενεργές πριν από την κλήση της μεθόδου [`SetNoOp`](./setnoop/). |
| [SetOutputChannel](../../system.drawing.imaging/imageattributes/setoutputchannel/#setoutputchannel)(ColorChannelFlag) | Ορίζει το κανάλι εξόδου CMYK (κυανό-ματζέντα-κίτρινο-μαύρο) για την προεπιλεγμένη κατηγορία. |
| [SetOutputChannel](../../system.drawing.imaging/imageattributes/setoutputchannel/#setoutputchannel_1)(ColorChannelFlag, ColorAdjustType) | Ορίζει το κανάλι εξόδου CMYK (κυανό-ματζέντα-κίτρινο-μαύρο) για μια καθορισμένη κατηγορία. |
| [SetOutputChannelColorProfile](../../system.drawing.imaging/imageattributes/setoutputchannelcolorprofile/#setoutputchannelcolorprofile)(string) | Ορίζει το αρχείο προφίλ χρώματος του καναλιού εξόδου για την προεπιλεγμένη κατηγορία. |
| [SetOutputChannelColorProfile](../../system.drawing.imaging/imageattributes/setoutputchannelcolorprofile/#setoutputchannelcolorprofile_1)(string, ColorAdjustType) | Ορίζει το αρχείο προφίλ χρώματος του καναλιού εξόδου για μια καθορισμένη κατηγορία. |
| [SetRemapTable](../../system.drawing.imaging/imageattributes/setremaptable/#setremaptable)(ColorMap[]) | Ορίζει τον πίνακα επαναχαρτογράφησης χρώματος για την προεπιλεγμένη κατηγορία. |
| [SetRemapTable](../../system.drawing.imaging/imageattributes/setremaptable/#setremaptable_1)(ColorMap[], ColorAdjustType) | Ορίζει τον πίνακα επαναχαρτογράφησης χρώματος για μια καθορισμένη κατηγορία. |
| [SetThreshold](../../system.drawing.imaging/imageattributes/setthreshold/#setthreshold)(float) | Ορίζει το όριο (εύρος διαφάνειας) για την προεπιλεγμένη κατηγορία. |
| [SetThreshold](../../system.drawing.imaging/imageattributes/setthreshold/#setthreshold_1)(float, ColorAdjustType) | Ορίζει το όριο (εύρος διαφάνειας) για μια καθορισμένη κατηγορία. |
| [SetWrapMode](../../system.drawing.imaging/imageattributes/setwrapmode/#setwrapmode)(WrapMode) | Ορίζει τη λειτουργία περιτύλιξης που χρησιμοποιείται για να αποφασίσει πώς θα τοποθετηθεί ένα υφασμάτινο μοτίβο πάνω σε ένα σχήμα ή στα όρια του σχήματος. Ένα υφασμάτινο μοτίβο τοποθετείται επαναλαμβανόμενα πάνω σε ένα σχήμα για να το γεμίσει όταν το μοτίβο είναι μικρότερο από το σχήμα που γεμίζει. |
| [SetWrapMode](../../system.drawing.imaging/imageattributes/setwrapmode/#setwrapmode_1)(WrapMode, Color) | Ορίζει τη λειτουργία περιτύλιξης και το χρώμα που χρησιμοποιείται για να αποφασίσει πώς θα τοποθετηθεί ένα υφή σε ένα σχήμα, ή στα όρια του σχήματος. Ένα υφή τοποθετείται σε ένα σχήμα για να το γεμίσει όταν το υφή είναι μικρότερο από το σχήμα που γεμίζει. |
| [SetWrapMode](../../system.drawing.imaging/imageattributes/setwrapmode/#setwrapmode_2)(WrapMode, Color, bool) | Ορίζει τη λειτουργία περιτύλιξης και το χρώμα που χρησιμοποιείται για να αποφασίσει πώς θα τοποθετηθεί ένα υφή σε ένα σχήμα, ή στα όρια του σχήματος. Ένα υφή τοποθετείται σε ένα σχήμα για να το γεμίσει όταν το υφή είναι μικρότερο από το σχήμα που γεμίζει. |

### Δείτε επίσης

* namespace [System.Drawing.Imaging](../../system.drawing.imaging/)
* assembly [Aspose.Drawing](../../)


