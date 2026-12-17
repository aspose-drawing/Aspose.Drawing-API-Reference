---
title: "Κλάση Metafile"
second_title: "Aspose.Drawing για .NET Αναφορά API"
description: "Κλάση System.Drawing.Imaging.Metafile. Ορίζει ένα γραφικό metafile. Ένα metafile περιέχει εγγραφές που περιγράφουν μια ακολουθία λειτουργιών γραφικών που μπορούν να καταγραφούν, να κατασκευαστούν και να αναπαραχθούν/εμφανιστούν. Αυτή η κλάση δεν είναι κληρονομήσιμη"
type: docs
weight: 790
url: /el/net/system.drawing.imaging/metafile/
---
## Metafile class

Ορίζει ένα γραφικό metafile. Ένα metafile περιέχει εγγραφές που περιγράφουν μια ακολουθία λειτουργιών γραφικών που μπορούν να καταγραφούν (να δημιουργηθούν) και να αναπαραχθούν (να εμφανιστούν). Αυτή η κλάση δεν είναι κληρονομήσιμη.

```csharp
public sealed class Metafile : Image
```

## Κατασκευαστές

| Όνομα | Περιγραφή |
| --- | --- |
| [Metafile](metafile/#constructor_2)(Stream) | Αρχικοποιεί μια νέα παρουσία της κλάσης `Metafile` από τη συγκεκριμένη ροή δεδομένων. |
| [Metafile](metafile/#constructor_6)(string) | Αρχικοποιεί μια νέα παρουσία της κλάσης `Metafile` από το καθορισμένο όνομα αρχείου. |
| [Metafile](metafile/#constructor)(IntPtr, bool) | Αρχικοποιεί μια νέα παρουσία της κλάσης `Metafile` από το καθορισμένο χειριστή. |
| [Metafile](metafile/#constructor_1)(IntPtr, EmfType) | Αρχικοποιεί μια νέα παρουσία της κλάσης `Metafile` από το καθορισμένο χειριστή σε ένα device context και μια απαρίθμηση EmfType που καθορίζει τη μορφή του Metafile. |
| [Metafile](metafile/#constructor_3)(Stream, IntPtr) | Αρχικοποιεί μια νέα παρουσία της κλάσης `Metafile` από τη συγκεκριμένη ροή δεδομένων και ένα Windows χειριστή σε ένα device context. /&gt;. |
| [Metafile](metafile/#constructor_7)(string, IntPtr) | Αρχικοποιεί μια νέα παρουσία της κλάσης `Metafile` από το καθορισμένο όνομα αρχείου. |
| [Metafile](metafile/#constructor_4)(Stream, IntPtr, EmfType) | Αρχικοποιεί μια νέα παρουσία της κλάσης `Metafile` από τη συγκεκριμένη ροή δεδομένων, ένα Windows χειριστή σε ένα device context και μια απαρίθμηση EmfType που καθορίζει τη μορφή του Metafile. |
| [Metafile](metafile/#constructor_5)(Stream, IntPtr, RectangleF, MetafileFrameUnit, EmfType) | Αρχικοποιεί μια νέα παρουσία της κλάσης `Metafile` από τη συγκεκριμένη ροή δεδομένων, ένα Windows χειριστή σε ένα device context και μια απαρίθμηση EmfType που καθορίζει τη μορφή του Metafile. |

## Ιδιότητες

| Όνομα | Περιγραφή |
| --- | --- |
| [Flags](../../system.drawing/image/flags/) { get; } | Αποκτά τον ακέραιο που αντιπροσωπεύει έναν bitwise συνδυασμό των [`ImageFlags`](../imageflags/) για αυτήν την Image. |
| override [FrameDimensionsList](../../system.drawing.imaging/metafile/framedimensionslist/) { get; } | Λαμβάνει έναν πίνακα GUID που αντιπροσωπεύουν τις διαστάσεις των πλαισίων μέσα σε αυτήν την Image. |
| override [Height](../../system.drawing.imaging/metafile/height/) { get; } | Λαμβάνει το ύψος, σε εικονοστοιχεία, αυτού του Metafile. |
| [HorizontalResolution](../../system.drawing/image/horizontalresolution/) { get; } | Λαμβάνει την οριζόντια ανάλυση, σε εικονοστοιχεία ανά ίντσα, αυτής της Image. |
| override [Palette](../../system.drawing.imaging/metafile/palette/) { get; set; } | Λαμβάνει ή ορίζει την παλέτα χρωμάτων που χρησιμοποιείται για αυτήν την Image. |
| [PhysicalDimension](../../system.drawing/image/physicaldimension/) { get; } | Λαμβάνει το πλάτος και το ύψος αυτής της εικόνας. |
| override [PixelFormat](../../system.drawing.imaging/metafile/pixelformat/) { get; } | Λαμβάνει τη μορφή εικονοστοιχείου για αυτήν την Image. |
| override [PropertyIdList](../../system.drawing.imaging/metafile/propertyidlist/) { get; } | Λαμβάνει τα αναγνωριστικά των στοιχείων ιδιοτήτων που αποθηκεύονται σε αυτήν την Image. |
| override [PropertyItems](../../system.drawing.imaging/metafile/propertyitems/) { get; } | Λαμβάνει όλα τα στοιχεία ιδιοτήτων (τμήματα μεταδεδομένων) που αποθηκεύονται σε αυτήν την Image. |
| override [RawFormat](../../system.drawing.imaging/metafile/rawformat/) { get; } | Λαμβάνει τη μορφή αρχείου αυτής της Image. |
| [Size](../../system.drawing/image/size/) { get; } | Λαμβάνει το πλάτος και το ύψος, σε εικονοστοιχεία, αυτής της εικόνας. |
| [Tag](../../system.drawing/image/tag/) { get; set; } | Λαμβάνει ή ορίζει ένα αντικείμενο που παρέχει πρόσθετα δεδομένα σχετικά με την εικόνα. |
| [VerticalResolution](../../system.drawing/image/verticalresolution/) { get; } | Λαμβάνει την κάθετη ανάλυση, σε εικονοστοιχεία ανά ίντσα, αυτής της Image. |
| override [Width](../../system.drawing.imaging/metafile/width/) { get; } | Λαμβάνει το πλάτος, σε εικονοστοιχεία, αυτού του Metafile. |

## Μέθοδοι

| Όνομα | Περιγραφή |
| --- | --- |
| [Clone](../../system.drawing/image/clone/)() | Δημιουργεί ένα ακριβές αντίγραφο αυτής της Image. |
| virtual [Dispose](../../system.drawing/image/dispose/)() | Απελευθερώνει όλους τους πόρους που χρησιμοποιούνται από αυτήν την Image. |
| [GetBounds](../../system.drawing/image/getbounds/)(ref GraphicsUnit) | Λαμβάνει τα όρια της εικόνας στη καθορισμένη μονάδα. |
| [GetFrameCount](../../system.drawing/image/getframecount/)(FrameDimension) | Επιστρέφει τον αριθμό των πλαισίων της καθορισμένης διάστασης. |
| [GetHenhmetafile](../../system.drawing.imaging/metafile/gethenhmetafile/)() | Επιστρέφει ένα Windows handle σε ένα βελτιωμένο Metafile. |
| [GetMetafileHeader](../../system.drawing.imaging/metafile/getmetafileheader/)() | Επιστρέφει το MetafileHeader που σχετίζεται με αυτό το Metafile. |
| override [GetPropertyItem](../../system.drawing.imaging/metafile/getpropertyitem/)(int) | Λαμβάνει το καθορισμένο στοιχείο ιδιότητας από αυτήν την Image. |
| [GetThumbnailImage](../../system.drawing/image/getthumbnailimage/)(int, int, GetThumbnailImageAbort, IntPtr) | Επιστρέφει μια μικρογραφία για αυτήν την Image. |
| [PlayRecord](../../system.drawing.imaging/metafile/playrecord/)(EmfPlusRecordType, int, int, byte[]) | Αναπαράγει μια μεμονωμένη εγγραφή μετααρχείου. |
| override [RemovePropertyItem](../../system.drawing.imaging/metafile/removepropertyitem/)(int) | Αφαιρεί το καθορισμένο στοιχείο ιδιότητας από αυτήν την Image. |
| override [RotateFlip](../../system.drawing.imaging/metafile/rotateflip/)(RotateFlipType) | Αυτή η μέθοδος περιστρέφει, αναστρέφει ή περιστρέφει και αναστρέφει την Image. |
| [Save](../../system.drawing/image/save/)(string) | Αποθηκεύει αυτήν την Image στο καθορισμένο αρχείο ή ροή. |
| [Save](../../system.drawing/image/save/)(Stream, ImageFormat) | Αποθηκεύει αυτήν την εικόνα στο καθορισμένο ρεύμα στη καθορισμένη μορφή. |
| [Save](../../system.drawing/image/save/)(string, ImageFormat) | Αποθηκεύει αυτήν την Image στο καθορισμένο αρχείο στη καθορισμένη μορφή. |
| [Save](../../system.drawing/image/save/)(Stream, ImageCodecInfo, EncoderParameters) | Αποθηκεύει αυτήν την εικόνα στο καθορισμένο ρεύμα, με τον καθορισμένο κωδικοποιητή και τις παραμέτρους κωδικοποιητή εικόνας. |
| [Save](../../system.drawing/image/save/)(string, ImageCodecInfo, EncoderParameters) | Αποθηκεύει αυτήν την Image στο καθορισμένο αρχείο, με τον καθορισμένο κωδικοποιητή και τις παραμέτρους κωδικοποιητή-εικόνας. |
| [SaveAdd](../../system.drawing/image/saveadd/)(EncoderParameters) | Προσθέτει ένα πλαίσιο στο αρχείο ή ρεύμα που καθορίστηκε σε προηγούμενη κλήση σε μία από τις μεθόδους Image.Save(...). Χρησιμοποιήστε αυτή τη μέθοδο για να αποθηκεύσετε επιλεγμένα πλαίσια από μια εικόνα πολλαπλών πλαισίων σε άλλη εικόνα πολλαπλών πλαισίων. |
| [SaveAdd](../../system.drawing/image/saveadd/)(Image, EncoderParameters) | Προσθέτει ένα πλαίσιο στο αρχείο ή ρεύμα που καθορίστηκε σε προηγούμενη κλήση σε μία από τις μεθόδους Image.Save(...). |
| [SelectActiveFrame](../../system.drawing/image/selectactiveframe/)(FrameDimension, int) | Επιλέγει το πλαίσιο που καθορίζεται από τη διάσταση και το ευρετήριο. |
| override [SetPropertyItem](../../system.drawing.imaging/metafile/setpropertyitem/)(PropertyItem) | Αποθηκεύει ένα στοιχείο ιδιότητας (τμήμα μεταδεδομένων) σε αυτήν την Image. |
| static [GetMetafileHeader](../../system.drawing.imaging/metafile/getmetafileheader/#getmetafileheader)(Stream) | Επιστρέφει το MetafileHeader που σχετίζεται με το καθορισμένο Metafile. |
| static [GetMetafileHeader](../../system.drawing.imaging/metafile/getmetafileheader/#getmetafileheader_1)(string) | Επιστρέφει το MetafileHeader που σχετίζεται με το καθορισμένο Metafile. |

### Δείτε επίσης

* class [Image](../../system.drawing/image/)
* namespace [System.Drawing.Imaging](../../system.drawing.imaging/)
* assembly [Aspose.Drawing](../../)


