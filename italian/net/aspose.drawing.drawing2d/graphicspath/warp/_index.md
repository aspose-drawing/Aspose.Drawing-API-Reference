---
title: "GraphicsPath.Warp"
second_title: "Riferimento API di Aspose.Drawing per .NET"
description: "Metodo GraphicsPath. Applica una trasformazione di deformazione definita da un rettangolo e da un parallelogramma a questo GraphicsPath"
type: docs
weight: 350
url: /it/net/aspose.drawing.drawing2d/graphicspath/warp/
---
## Warp(PointF[], RectangleF) {#warp}

Applica una trasformazione di deformazione, definita da un rettangolo e da un parallelogramma, a questo [`GraphicsPath`](../).

```csharp
public void Warp(PointF[] destPoints, RectangleF srcRect)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| destPoints | PointF[] | Un array di strutture PointF che definisce un parallelogramma al quale il rettangolo definito da *srcRect* è trasformato. L'array può contenere tre o quattro elementi. Se l'array contiene tre elementi, l'angolo in basso a destra del parallelogramma è implicito nei primi tre punti. |
| srcRect | RectangleF | Un RectangleF che rappresenta il rettangolo trasformato nel parallelogramma definito da *destPoints*. |

### Vedi anche

* struct [PointF](../../../aspose.drawing/pointf/)
* struct [RectangleF](../../../aspose.drawing/rectanglef/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Warp(PointF[], RectangleF, Matrix) {#warp_1}

Applica una trasformazione di deformazione, definita da un rettangolo e da un parallelogramma, a questo [`GraphicsPath`](../).

```csharp
public void Warp(PointF[] destPoints, RectangleF srcRect, Matrix matrix)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| destPoints | PointF[] | Un array di strutture PointF che definisce un parallelogramma al quale il rettangolo definito da *srcRect* è trasformato. L'array può contenere tre o quattro elementi. Se l'array contiene tre elementi, l'angolo in basso a destra del parallelogramma è implicito nei primi tre punti. |
| srcRect | RectangleF | Un RectangleF che rappresenta il rettangolo trasformato nel parallelogramma definito da *destPoints*. |
| matrix | Matrix | Una [`Matrix`](../../matrix/) che specifica una trasformazione geometrica da applicare al percorso. |

### Vedi anche

* struct [PointF](../../../aspose.drawing/pointf/)
* struct [RectangleF](../../../aspose.drawing/rectanglef/)
* class [Matrix](../../matrix/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Warp(PointF[], RectangleF, Matrix, WarpMode) {#warp_2}

Applica una trasformazione di deformazione, definita da un rettangolo e da un parallelogramma, a questo [`GraphicsPath`](../).

```csharp
public void Warp(PointF[] destPoints, RectangleF srcRect, Matrix matrix, WarpMode warpMode)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| destPoints | PointF[] | Un array di strutture PointF che definisce un parallelogramma al quale il rettangolo definito da *srcRect* è trasformato. L'array può contenere tre o quattro elementi. Se l'array contiene tre elementi, l'angolo in basso a destra del parallelogramma è implicito nei primi tre punti. |
| srcRect | RectangleF | Un RectangleF che rappresenta il rettangolo trasformato nel parallelogramma definito da *destPoints*. |
| matrix | Matrix | Una [`Matrix`](../../matrix/) che specifica una trasformazione geometrica da applicare al percorso. |
| warpMode | WarpMode | Una enumerazione [`WarpMode`](../../warpmode/) che specifica se questa operazione di warp utilizza la modalità prospettiva o bilineare. |

### Vedi anche

* struct [PointF](../../../aspose.drawing/pointf/)
* struct [RectangleF](../../../aspose.drawing/rectanglef/)
* class [Matrix](../../matrix/)
* enum [WarpMode](../../warpmode/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Warp(PointF[], RectangleF, Matrix, WarpMode, float) {#warp_3}

Applica una trasformazione di deformazione, definita da un rettangolo e da un parallelogramma, a questo [`GraphicsPath`](../).

```csharp
public void Warp(PointF[] destPoints, RectangleF srcRect, Matrix matrix, WarpMode warpMode, 
    float flatness)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| destPoints | PointF[] | Un array di strutture PointF che definisce un parallelogramma al quale il rettangolo definito da *srcRect* è trasformato. L'array può contenere tre o quattro elementi. Se l'array contiene tre elementi, l'angolo in basso a destra del parallelogramma è implicito nei primi tre punti. |
| srcRect | RectangleF | Un RectangleF che rappresenta il rettangolo trasformato nel parallelogramma definito da *destPoints*. |
| matrix | Matrix | Una [`Matrix`](../../matrix/) che specifica una trasformazione geometrica da applicare al percorso. |
| warpMode | WarpMode | Una enumerazione [`WarpMode`](../../warpmode/) che specifica se questa operazione di warp utilizza la modalità prospettiva o bilineare. |
| piattezza | Single | Un valore da 0 a 1 che specifica quanto è piatta la traiettoria risultante. Per ulteriori informazioni, vedere i metodi Flatten. |

### Vedi anche

* struct [PointF](../../../aspose.drawing/pointf/)
* struct [RectangleF](../../../aspose.drawing/rectanglef/)
* class [Matrix](../../matrix/)
* enum [WarpMode](../../warpmode/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)


