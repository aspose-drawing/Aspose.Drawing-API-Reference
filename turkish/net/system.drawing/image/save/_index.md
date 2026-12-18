---
title: "Image.Save"
second_title: "Aspose.Drawing .NET API Referansı"
description: "Image yöntemi. Bu Image'i belirtilen dosyaya veya akışa kaydeder"
type: docs
weight: 260
url: /tr/net/system.drawing/image/save/
---
## Save(string) {#save_2}

Bu Görüntüyü belirtilen dosyaya veya akışa kaydeder.

```csharp
public void Save(string filename)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| filename | String | Bu Image'i kaydetmek için kullanılacak dosyanın adını içeren bir dize. |

### Ayrıca Bakınız

* class [Image](../)
* namespace [System.Drawing](../../image/)
* assembly [Aspose.Drawing](../../../)

---

## Save(string, ImageFormat) {#save_4}

Bu Görüntüyü belirtilen biçimde belirtilen dosyaya kaydeder.

```csharp
public void Save(string filename, ImageFormat format)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| filename | String | Bu Image'i kaydetmek için kullanılacak dosyanın adını içeren bir dize. |
| biçim | ImageFormat | Bu Image için ImageFormat. |

### Ayrıca Bakınız

* class [ImageFormat](../../../system.drawing.imaging/imageformat/)
* class [Image](../)
* namespace [System.Drawing](../../image/)
* assembly [Aspose.Drawing](../../../)

---

## Save(string, ImageCodecInfo, EncoderParameters) {#save_3}

Bu Görüntüyü belirtilen dosyaya, belirtilen kodlayıcı ve görüntü‑kodlayıcı parametreleriyle kaydeder.

```csharp
public void Save(string filename, ImageCodecInfo encoder, EncoderParameters encoderParams)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| filename | String | Bu Image'i kaydetmek için kullanılacak dosyanın adını içeren bir dize. |
| encoder | ImageCodecInfo | Bu Image için ImageCodecInfo. |
| encoderParams | EncoderParameters | Bu Image için kullanılacak bir EncoderParameters. |

### Ayrıca Bakınız

* class [ImageCodecInfo](../../../system.drawing.imaging/imagecodecinfo/)
* class [EncoderParameters](../../../system.drawing.imaging/encoderparameters/)
* class [Image](../)
* namespace [System.Drawing](../../image/)
* assembly [Aspose.Drawing](../../../)

---

## Save(Stream, ImageFormat) {#save_1}

Bu görüntüyü belirtilen biçimde belirtilen akışa kaydeder.

```csharp
public void Save(Stream stream, ImageFormat format)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| stream | Stream | Image'in kaydedileceği Stream. |
| biçim | ImageFormat | Kaydedilen Image'in formatını belirten bir ImageFormat. |

### Ayrıca Bakınız

* class [ImageFormat](../../../system.drawing.imaging/imageformat/)
* class [Image](../)
* namespace [System.Drawing](../../image/)
* assembly [Aspose.Drawing](../../../)

---

## Save(Stream, ImageCodecInfo, EncoderParameters) {#save}

Bu görüntüyü belirtilen akışa, belirtilen kodlayıcı ve görüntü kodlayıcı parametreleriyle kaydeder.

```csharp
public void Save(Stream stream, ImageCodecInfo encoder, EncoderParameters encoderParams)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| stream | Stream | Image'in kaydedileceği Stream. |
| encoder | ImageCodecInfo | Bu Image için ImageCodecInfo. |
| encoderParams | EncoderParameters | Image kodlayıcı tarafından kullanılan parametreleri belirten bir EncoderParameters. |

### Ayrıca Bakınız

* class [ImageCodecInfo](../../../system.drawing.imaging/imagecodecinfo/)
* class [EncoderParameters](../../../system.drawing.imaging/encoderparameters/)
* class [Image](../)
* namespace [System.Drawing](../../image/)
* assembly [Aspose.Drawing](../../../)


