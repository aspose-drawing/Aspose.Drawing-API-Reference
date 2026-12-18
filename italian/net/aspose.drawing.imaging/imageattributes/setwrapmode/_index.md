---
title: "ImageAttributes.SetWrapMode"
second_title: "Riferimento API di Aspose.Drawing per .NET"
description: "Metodo ImageAttributes. Imposta la modalità di avvolgimento utilizzata per decidere come ripetere una texture su una forma o ai bordi della forma. Una texture viene ripetuta su una forma per riempirla quando la texture è più piccola della forma da riempire"
type: docs
weight: 240
url: /it/net/aspose.drawing.imaging/imageattributes/setwrapmode/
---
## SetWrapMode(WrapMode) {#setwrapmode}

Imposta la modalità di avvolgimento utilizzata per decidere come ripetere una texture su una forma, o ai bordi della forma. Una texture viene ripetuta su una forma per riempirla quando la texture è più piccola della forma da riempire.

```csharp
public void SetWrapMode(WrapMode mode)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| mode | WrapMode | Un elemento di WrapMode che specifica come le copie ripetute di un'immagine vengano utilizzate per riempire un'area. |

### Vedi anche

* enum [WrapMode](../../../aspose.drawing.drawing2d/wrapmode/)
* class [ImageAttributes](../)
* namespace [Aspose.Drawing.Imaging](../../imageattributes/)
* assembly [Aspose.Drawing.Common](../../../)

---

## SetWrapMode(WrapMode, Color) {#setwrapmode_1}

Imposta la modalità di avvolgimento e il colore utilizzati per decidere come ripetere una texture su una forma, o ai bordi della forma. Una texture viene ripetuta su una forma per riempirla quando la texture è più piccola della forma da riempire.

```csharp
public void SetWrapMode(WrapMode mode, Color color)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| mode | WrapMode | Un elemento di WrapMode che specifica come le copie ripetute di un'immagine vengano utilizzate per riempire un'area. |
| color | Color | Un oggetto Color che specifica il colore dei pixel al di fuori di un'immagine renderizzata. Questo colore è visibile se il parametro mode è impostato su Clamp e il rettangolo di origine passato a [`DrawImage`](../../../aspose.drawing/graphics/drawimage/) è più grande dell'immagine stessa. |

### Vedi anche

* enum [WrapMode](../../../aspose.drawing.drawing2d/wrapmode/)
* struct [Color](../../../aspose.drawing/color/)
* class [ImageAttributes](../)
* namespace [Aspose.Drawing.Imaging](../../imageattributes/)
* assembly [Aspose.Drawing.Common](../../../)

---

## SetWrapMode(WrapMode, Color, bool) {#setwrapmode_2}

Imposta la modalità di avvolgimento e il colore utilizzati per decidere come ripetere una texture su una forma, o ai bordi della forma. Una texture viene ripetuta su una forma per riempirla quando la texture è più piccola della forma da riempire.

```csharp
public void SetWrapMode(WrapMode mode, Color color, bool clamp)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| mode | WrapMode | Un elemento di WrapMode che specifica come le copie ripetute di un'immagine vengano utilizzate per riempire un'area. |
| color | Color | Un oggetto colore che specifica il colore dei pixel al di fuori di un'immagine renderizzata. Questo colore è visibile se il parametro mode è impostato su Clamp e il rettangolo di origine passato a [`DrawImage`](../../../aspose.drawing/graphics/drawimage/) è più grande dell'immagine stessa. |
| clamp | Boolean | Questo parametro non ha effetto. Impostalo su false. |

### Vedi anche

* enum [WrapMode](../../../aspose.drawing.drawing2d/wrapmode/)
* struct [Color](../../../aspose.drawing/color/)
* class [ImageAttributes](../)
* namespace [Aspose.Drawing.Imaging](../../imageattributes/)
* assembly [Aspose.Drawing.Common](../../../)


