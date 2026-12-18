---
title: "GraphicsPath.GetBounds"
second_title: "Riferimento API di Aspose.Drawing per .NET"
description: "Metodo GraphicsPath. Restituisce un rettangolo che delimita questo GraphicsPath"
type: docs
weight: 260
url: /it/net/aspose.drawing.drawing2d/graphicspath/getbounds/
---
## GetBounds() {#getbounds}

Restituisce un rettangolo che delimita questo GraphicsPath.

```csharp
public RectangleF GetBounds()
```

### Valore di ritorno

Un RectangleF che rappresenta un rettangolo che delimita questo GraphicsPath.

### Vedi anche

* struct [RectangleF](../../../aspose.drawing/rectanglef/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)

---

## GetBounds(Matrix) {#getbounds_1}

Restituisce un rettangolo che delimita questo GraphicsPath quando questo percorso è trasformato dalla Matrix specificata.

```csharp
public RectangleF GetBounds(Matrix matrix)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| matrice | Matrix | La Matrix che specifica una trasformazione da applicare a questo percorso prima che venga calcolato il rettangolo di delimitazione. Questo percorso non è trasformato permanentemente; la trasformazione è utilizzata solo durante il processo di calcolo del rettangolo di delimitazione. |

### Valore di ritorno

Un RectangleF che rappresenta un rettangolo che delimita questo GraphicsPath.

### Vedi anche

* struct [RectangleF](../../../aspose.drawing/rectanglef/)
* class [Matrix](../../matrix/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)

---

## GetBounds(Matrix, Pen) {#getbounds_2}

Restituisce un rettangolo che delimita questo GraphicsPath quando il percorso corrente è trasformato dalla Matrix specificata e disegnato con la Pen specificata.

```csharp
public RectangleF GetBounds(Matrix matrix, Pen pen)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| matrice | Matrix | La Matrix che specifica una trasformazione da applicare a questo percorso prima che venga calcolato il rettangolo di delimitazione. Questo percorso non è trasformato permanentemente; la trasformazione è utilizzata solo durante il processo di calcolo del rettangolo di delimitazione. |
| pen | Pen | La Pen con cui disegnare il GraphicsPath. |

### Valore di ritorno

Un RectangleF che rappresenta un rettangolo che delimita questo GraphicsPath.

### Vedi anche

* struct [RectangleF](../../../aspose.drawing/rectanglef/)
* class [Matrix](../../matrix/)
* class [Pen](../../../aspose.drawing/pen/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)


