---
title: "ImageAttributes.SetWrapMode"
second_title: "Aspose.Drawing .NET API Referansı"
description: "ImageAttributes yöntemi. Bir dokunun bir şekil üzerinde veya şekil sınırlarında nasıl döşeneceğine karar vermek için kullanılan sarma modunu ayarlar. Dokunun, doldurduğu şekilden daha küçük olduğu durumlarda, şekil boyunca döşenerek doldurulmasını sağlar."
type: docs
weight: 240
url: /tr/net/aspose.drawing.imaging/imageattributes/setwrapmode/
---
## SetWrapMode(WrapMode) {#setwrapmode}

Bir doku şekil üzerinde veya şekil sınırlarında nasıl döşeneceğine karar vermek için kullanılan sarma modunu ayarlar. Doku, dolduracağı şekilden daha küçük olduğunda şekil boyunca döşenerek doldurulur.

```csharp
public void SetWrapMode(WrapMode mode)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| mod | WrapMode | WrapMode öğesinin, bir görüntünün yinelenen kopyalarının bir alanı nasıl döşemek için kullanılacağını belirten bir öğe. |

### Ayrıca Bakınız

* enum [WrapMode](../../../aspose.drawing.drawing2d/wrapmode/)
* class [ImageAttributes](../)
* namespace [Aspose.Drawing.Imaging](../../imageattributes/)
* assembly [Aspose.Drawing.Common](../../../)

---

## SetWrapMode(WrapMode, Color) {#setwrapmode_1}

Bir dokuyu bir şekil boyunca ya da şekil sınırlarında döşeme şeklini belirlemek için kullanılan sarma modunu ve rengi ayarlar. Doku, doldurulacak şekilden daha küçük olduğunda, şekli doldurmak için şekil boyunca döşenir.

```csharp
public void SetWrapMode(WrapMode mode, Color color)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| mod | WrapMode | WrapMode öğesinin, bir görüntünün yinelenen kopyalarının bir alanı nasıl döşemek için kullanılacağını belirten bir öğe. |
| color | Color | Render edilmiş bir görüntünün dışındaki piksellerin rengini belirten bir Color nesnesi. Bu renk, mod parametresi Clamp olarak ayarlandığında ve [`DrawImage`](../../../aspose.drawing/graphics/drawimage/) yöntemine geçirilen kaynak dikdörtgeni görüntünün kendisinden daha büyük olduğunda görünür. |

### Ayrıca Bakınız

* enum [WrapMode](../../../aspose.drawing.drawing2d/wrapmode/)
* struct [Color](../../../aspose.drawing/color/)
* class [ImageAttributes](../)
* namespace [Aspose.Drawing.Imaging](../../imageattributes/)
* assembly [Aspose.Drawing.Common](../../../)

---

## SetWrapMode(WrapMode, Color, bool) {#setwrapmode_2}

Bir dokuyu bir şekil boyunca ya da şekil sınırlarında döşeme şeklini belirlemek için kullanılan sarma modunu ve rengi ayarlar. Doku, doldurulacak şekilden daha küçük olduğunda, şekli doldurmak için şekil boyunca döşenir.

```csharp
public void SetWrapMode(WrapMode mode, Color color, bool clamp)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| mod | WrapMode | WrapMode öğesinin, bir görüntünün yinelenen kopyalarının bir alanı nasıl döşemek için kullanılacağını belirten bir öğe. |
| color | Color | Render edilmiş bir görüntünün dışındaki piksellerin rengini belirten bir renk nesnesi. Bu renk, mod parametresi Clamp olarak ayarlandığında ve [`DrawImage`](../../../aspose.drawing/graphics/drawimage/) yöntemine geçirilen kaynak dikdörtgeni görüntünün kendisinden daha büyük olduğunda görünür. |
| sıkıştır | Boolean | Bu parametrenin bir etkisi yoktur. False olarak ayarlayın. |

### Ayrıca Bakınız

* enum [WrapMode](../../../aspose.drawing.drawing2d/wrapmode/)
* struct [Color](../../../aspose.drawing/color/)
* class [ImageAttributes](../)
* namespace [Aspose.Drawing.Imaging](../../imageattributes/)
* assembly [Aspose.Drawing.Common](../../../)


