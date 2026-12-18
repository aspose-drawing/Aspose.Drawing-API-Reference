---
title: "GraphicsPath.Widen"
second_title: "Aspose.Drawing .NET API Referansı"
description: "GraphicsPath yöntemi. Yola ek bir dış hat ekler."
type: docs
weight: 360
url: /tr/net/aspose.drawing.drawing2d/graphicspath/widen/
---
## Widen(Pen) {#widen}

Yola ek bir dış hat ekler.

```csharp
public void Widen(Pen pen)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| pen | Pen | Bu yöntemin oluşturduğu yeni dış hat ile yolun orijinal dış hattı arasındaki genişliği belirten bir Pen. |

### İstisnalar

| istisna | koşul |
| --- | --- |
| NotImplementedException | Yöntem uygulanmadı. |

### Ayrıca Bakınız

* class [Pen](../../../aspose.drawing/pen/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Widen(Pen, Matrix) {#widen_1}

GraphicsPath nesnesine ek bir dış hat ekler.

```csharp
public void Widen(Pen pen, Matrix matrix)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| pen | Pen | Bu yöntemin oluşturduğu yeni dış hat ile yolun orijinal dış hattı arasındaki genişliği belirten bir Pen. |
| matrix | Matrix | Yol genişletilmeden önce uygulanacak dönüşümü belirten bir Matrix. |

### Ayrıca Bakınız

* class [Pen](../../../aspose.drawing/pen/)
* class [Matrix](../../matrix/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Widen(Pen, Matrix, float) {#widen_2}

Bu GraphicsPath'i, belirtilen kalemle yol çizildiğinde doldurulan alanı çevreleyen eğrilerle değiştirir.

```csharp
public void Widen(Pen pen, Matrix matrix, float flatness)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| pen | Pen | Bu yöntemin oluşturduğu yeni dış hat ile yolun orijinal dış hattı arasındaki genişliği belirten bir Pen. |
| matrix | Matrix | Yol genişletilmeden önce uygulanacak dönüşümü belirten bir Matrix. |
| düzlük | Single | Eğriler için düzlüğü belirten bir değer. |

## Açıklamalar

MS System.Drawing uygulaması, Widen() içinde Flatten() çağırır veya aynı algoritmayı kullanır. Aspose.Drawing uygulaması, eğrileri çizgi segmentlerine dönüştürmeden Skia algoritmasını kullanır. `flatness` parametresini yok sayar.

### Ayrıca Bakınız

* class [Pen](../../../aspose.drawing/pen/)
* class [Matrix](../../matrix/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)


