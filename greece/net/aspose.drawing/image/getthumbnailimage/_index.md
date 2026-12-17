---
title: "Image.GetThumbnailImage"
second_title: "Aspose.Drawing για .NET Αναφορά API"
description: "Μέθοδος Image. Επιστρέφει μια μικρογραφία για αυτό το Image"
type: docs
weight: 230
url: /el/net/aspose.drawing/image/getthumbnailimage/
---
## Image.GetThumbnailImage method

Επιστρέφει μια μικρογραφία για αυτήν την Image.

```csharp
public Image GetThumbnailImage(int thumbWidth, int thumbHeight, GetThumbnailImageAbort callback, 
    IntPtr callbackData)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| thumbWidth | Int32 | Το πλάτος, σε εικονοστοιχεία, της ζητούμενης μικρογραφίας εικόνας. |
| thumbHeight | Int32 | Το ύψος, σε εικονοστοιχεία, της ζητούμενης μικρογραφίας εικόνας. |
| callback | GetThumbnailImageAbort | Ένας [`GetThumbnailImageAbort`](../../image.getthumbnailimageabort/) delegate. Σημείωση: Πρέπει να δημιουργήσετε ένα delegate και να περάσετε μια αναφορά στο delegate ως την παράμετρο *callback*, αλλά το delegate δεν χρησιμοποιείται. |
| callbackData | IntPtr | Πρέπει να είναι Μηδέν. |

### Τιμή Επιστροφής

Ένα Image που αντιπροσωπεύει τη μικρογραφία.

### Δείτε επίσης

* delegate [GetThumbnailImageAbort](../../image.getthumbnailimageabort/)
* class [Image](../)
* namespace [Aspose.Drawing](../../image/)
* assembly [Aspose.Drawing.Common](../../../)


