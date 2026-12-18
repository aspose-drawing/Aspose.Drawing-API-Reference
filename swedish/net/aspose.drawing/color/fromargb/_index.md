---
title: "Color.FromArgb"
second_title: "Aspose.Drawing för .NET API-referens"
description: "Color‑metod. Skapar en Color‑struktur från ett 32‑bitars ARGB‑värde"
type: docs
weight: 1430
url: /sv/net/aspose.drawing/color/fromargb/
---
## FromArgb(int) {#fromargb}

Skapar en Color‑struktur från ett 32‑bitars ARGB‑värde.

```csharp
public static Color FromArgb(int argb)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| argb | Int32 | Ett värde som specificerar det 32‑bitars ARGB‑värdet. |

### Returvärde

Color‑strukturen som den här metoden skapar.

### Se även

* struct [Color](../)
* namespace [Aspose.Drawing](../../color/)
* assembly [Aspose.Drawing.Common](../../../)

---

## FromArgb(int, Color) {#fromargb_1}

Skapar en Color‑struktur från den angivna Color‑strukturen, men med det nya angivna alfa‑värdet. Även om den här metoden tillåter att ett 32‑bitars värde skickas för alfa‑värdet, är värdet begränsat till 8 bitar.

```csharp
public static Color FromArgb(int alpha, Color baseColor)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| alpha | Int32 | Alfavärdet för den nya Color. Giltiga värden är 0 till 255. |
| baseColor | Color | Den Color som den nya Color ska skapas från. |

### Returvärde

Den Color som den här metoden skapar.

### Se även

* struct [Color](../)
* namespace [Aspose.Drawing](../../color/)
* assembly [Aspose.Drawing.Common](../../../)

---

## FromArgb(int, int, int) {#fromargb_2}

Skapar en Color‑struktur från de angivna 8‑bitars färgvärdena (röd, grön och blå). Alfa‑värdet är implicit 255 (fullt opakt). Även om den här metoden tillåter att ett 32‑bitars värde skickas för varje färgkomponent, är värdet för varje komponent begränsat till 8 bitar.

```csharp
public static Color FromArgb(int red, int green, int blue)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| red | Int32 | Rödkomponentens värde för den nya Color. Giltiga värden är 0 till 255. |
| green | Int32 | Grönkomponentens värde för den nya Color. Giltiga värden är 0 till 255. |
| blue | Int32 | Blåkomponentens värde för den nya Color. Giltiga värden är 0 till 255. |

### Returvärde

Den Color som den här metoden skapar.

### Se även

* struct [Color](../)
* namespace [Aspose.Drawing](../../color/)
* assembly [Aspose.Drawing.Common](../../../)

---

## FromArgb(int, int, int, int) {#fromargb_3}

Skapar en Color‑struktur från de fyra ARGB‑komponenternas (alfa, röd, grön och blå) värden. Även om den här metoden tillåter att ett 32‑bitars värde skickas för varje komponent, är värdet för varje komponent begränsat till 8 bitar.

```csharp
public static Color FromArgb(int alpha, int red, int green, int blue)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| alpha | Int32 | Alfakomponenten. Giltiga värden är 0 till 255. |
| red | Int32 | Rödkomponenten. Giltiga värden är 0 till 255. |
| green | Int32 | Grönkomponenten. Giltiga värden är 0 till 255. |
| blue | Int32 | Blåkomponenten. Giltiga värden är 0 till 255. |

### Returvärde

Den Color som den här metoden skapar.

### Se även

* struct [Color](../)
* namespace [Aspose.Drawing](../../color/)
* assembly [Aspose.Drawing.Common](../../../)


