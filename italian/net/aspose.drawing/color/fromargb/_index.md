---
title: "Color.FromArgb"
second_title: "Riferimento API di Aspose.Drawing per .NET"
description: "Metodo Color. Crea una struttura Color da un valore ARGB a 32 bit"
type: docs
weight: 1430
url: /it/net/aspose.drawing/color/fromargb/
---
## FromArgb(int) {#fromargb}

Crea una struttura Color da un valore ARGB a 32 bit.

```csharp
public static Color FromArgb(int argb)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| argb | Int32 | Un valore che specifica il valore ARGB a 32 bit. |

### Valore di ritorno

La struttura Color che questo metodo crea.

### Vedi anche

* struct [Color](../)
* namespace [Aspose.Drawing](../../color/)
* assembly [Aspose.Drawing.Common](../../../)

---

## FromArgb(int, Color) {#fromargb_1}

Crea una struttura Color dalla struttura Color specificata, ma con il nuovo valore alfa specificato. Sebbene questo metodo consenta di passare un valore a 32 bit per il valore alfa, il valore è limitato a 8 bit.

```csharp
public static Color FromArgb(int alpha, Color baseColor)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| alpha | Int32 | Il valore alfa per il nuovo Color. I valori validi sono da 0 a 255. |
| baseColor | Color | Il Color da cui creare il nuovo Color. |

### Valore di ritorno

Il Color che questo metodo crea.

### Vedi anche

* struct [Color](../)
* namespace [Aspose.Drawing](../../color/)
* assembly [Aspose.Drawing.Common](../../../)

---

## FromArgb(int, int, int) {#fromargb_2}

Crea una struttura Color dai valori di colore a 8 bit specificati (rosso, verde e blu). Il valore alfa è implicitamente 255 (completamente opaco). Sebbene questo metodo consenta di passare un valore a 32 bit per ciascun componente del colore, il valore di ogni componente è limitato a 8 bit.

```csharp
public static Color FromArgb(int red, int green, int blue)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| red | Int32 | Il valore del componente rosso per il nuovo Color. I valori validi sono da 0 a 255. |
| verde | Int32 | Il valore del componente verde per il nuovo Color. I valori validi sono da 0 a 255. |
| blu | Int32 | Il valore del componente blu per il nuovo Color. I valori validi sono da 0 a 255. |

### Valore di ritorno

Il Color che questo metodo crea.

### Vedi anche

* struct [Color](../)
* namespace [Aspose.Drawing](../../color/)
* assembly [Aspose.Drawing.Common](../../../)

---

## FromArgb(int, int, int, int) {#fromargb_3}

Crea una struttura Color dai quattro valori dei componenti ARGB (alfa, rosso, verde e blu). Sebbene questo metodo consenta di passare un valore a 32 bit per ciascun componente, il valore di ogni componente è limitato a 8 bit.

```csharp
public static Color FromArgb(int alpha, int red, int green, int blue)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| alpha | Int32 | Il componente alfa. I valori validi sono da 0 a 255. |
| red | Int32 | Il componente rosso. I valori validi sono da 0 a 255. |
| verde | Int32 | Il componente verde. I valori validi sono da 0 a 255. |
| blu | Int32 | Il componente blu. I valori validi sono da 0 a 255. |

### Valore di ritorno

Il Color che questo metodo crea.

### Vedi anche

* struct [Color](../)
* namespace [Aspose.Drawing](../../color/)
* assembly [Aspose.Drawing.Common](../../../)


