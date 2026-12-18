---
title: "Enum CopyPixelOperation"
second_title: "Aspose.Drawing för .NET API-referens"
description: "Aspose.Drawing.CopyPixelOperation enum. Bestämmer hur källfärgen i en copy‑pixel‑operation kombineras med destinationsfärgen för att resultera i en slutgiltig färg"
type: docs
weight: 90
url: /sv/net/aspose.drawing/copypixeloperation/
---
## CopyPixelOperation enumeration

Bestämmer hur källfärgen i en kopiera-pixel-operation kombineras med destinationsfärgen för att resultera i en slutgiltig färg.

```csharp
public enum CopyPixelOperation
```

### Värden

| Namn | Värde | Beskrivning |
| --- | --- | --- |
| NoMirrorBitmap | `-2147483648` | Bitmap‑bilden är inte speglad. |
| Blackness | `66` | Destinationsområdet fylls genom att använda färgen som är associerad med index 0 i den fysiska paletten. (Denna färg är svart för standard‑fysisk palett.) |
| NotSourceErase | `1114278` | Käll‑ och destinationsfärger kombineras med den boolska `OR`‑operatorn, och den resulterande färgen inverteras sedan. |
| NotSourceCopy | `3342344` | Det inverterade källområdet kopieras till destinationen. |
| SourceErase | `4457256` | De inverterade färgerna i destinationsområdet kombineras med färgerna i källområdet med den boolska `AND`‑operatorn. |
| DestinationInvert | `5570569` | Destinationsområdet inverteras. |
| PatInvert | `5898313` | Färgerna på den pensel som för närvarande är vald i destinationsenhetens kontext kombineras med färgerna i destinationen med den boolska `XOR`‑operatorn. |
| SourceInvert | `6684742` | Färgerna i käll‑ och destinationsområdena kombineras med den boolska `XOR`‑operatorn. |
| SourceAnd | `8913094` | Färgerna i käll‑ och destinationsområdena kombineras med den boolska `AND`‑operatorn. |
| MergePaint | `12255782` | Färgerna i det inverterade källområdet slås samman med färgerna i destinationsområdet genom att använda den boolska `OR`‑operatorn. |
| MergeCopy | `12583114` | Färgerna i källområdet slås samman med färgerna i den valda penseln i destinationsenhetens kontext med hjälp av den booleska `AND`-operatorn. |
| SourceCopy | `13369376` | Källområdet kopieras direkt till destinationsområdet. |
| SourcePaint | `15597702` | Färgerna i käll- och destinationsområdena kombineras med den booleska `OR`-operatorn. |
| PatCopy | `15728673` | Den pensel som för närvarande är vald i destinationsenhetens kontext kopieras till destinationsbitmapen. |
| PatPaint | `16452105` | Färgerna i den pensel som för närvarande är vald i destinationsenhetens kontext kombineras med färgerna i det inverterade källområdet med den booleska `OR`-operatorn. Resultatet av denna operation kombineras med färgerna i destinationsområdet med den booleska `OR`-operatorn. |
| Whiteness | `16711778` | Destinationsområdet fylls genom att använda färgen som är associerad med index 1 i den fysiska paletten. (Denna färg är vit för standardpaletten.) |
| CaptureBlt | `1073741824` | Fönster som är lagrade ovanpå ditt fönster inkluderas i den resulterande bilden. Som standard innehåller bilden endast ditt fönster. Observera att detta generellt inte kan användas för utskriftsenhetens kontexter. |

### Se även

* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


