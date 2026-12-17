---
title: "Délégué Graphics.EnumerateMetafileProc"
second_title: "Aspose.Drawing pour .NET Référence de l'API"
description: "Fournit une méthode de rappel pour la méthode EnumerateMetafile"
type: docs
weight: 520
url: /fr/net/aspose.drawing/graphics.enumeratemetafileproc/
---
## Graphics.EnumerateMetafileProc delegate

Fournit une méthode de rappel pour la méthode [`EnumerateMetafile`](../graphics/enumeratemetafile/).

```csharp
public delegate bool EnumerateMetafileProc(EmfPlusRecordType recordType, int flags, int dataSize, 
    IntPtr data, PlayRecordCallback callbackData);
```

| Paramètre | Type | Description |
| --- | --- | --- |
| recordType | EmfPlusRecordType | Membre de l'énumération [`EmfPlusRecordType`](../../aspose.drawing.imaging/emfplusrecordtype/) qui spécifie le type d'enregistrement de métafichier. |
| drapeaux | Int32 | Ensemble de drapeaux qui spécifient les attributs de l'enregistrement. |
| dataSize | Int32 | Nombre d'octets dans les données de l'enregistrement. |
| données | IntPtr | Pointeur vers un tampon contenant les données de l'enregistrement. |
| callbackData | PlayRecordCallback | L'argument n'est pas utilisé. |

### Valeur de retour

Renvoie true si vous souhaitez continuer à énumérer les enregistrements ; sinon, false.

### Voir aussi

* enum [EmfPlusRecordType](../../aspose.drawing.imaging/emfplusrecordtype/)
* delegate [PlayRecordCallback](../../aspose.drawing.imaging/playrecordcallback/)
* class [Graphics](../graphics/)
* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


