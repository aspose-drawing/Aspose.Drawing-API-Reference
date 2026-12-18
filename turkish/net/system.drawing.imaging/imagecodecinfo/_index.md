---
title: "Sınıf ImageCodecInfo"
second_title: "Aspose.Drawing .NET API Referansı"
description: "System.Drawing.Imaging.ImageCodecInfo sınıfı. ImageCodecInfo sınıfı, kurulu görüntü kodlayıcıları ve kod çözücüler (codecs) hakkında ilgili tüm bilgileri almak için gerekli depolama üyelerini ve yöntemleri sağlar. Kalıtılamaz"
type: docs
weight: 740
url: /tr/net/system.drawing.imaging/imagecodecinfo/
---
## ImageCodecInfo class

ImageCodecInfo sınıfı, yüklü görüntü kodlayıcıları ve çözücüler (kodçalar olarak adlandırılır) hakkında tüm ilgili bilgileri almak için gerekli depolama üyelerini ve yöntemleri sağlar. Kalıtılamaz.

```csharp
public sealed class ImageCodecInfo
```

## Özellikler

| Ad | Açıklama |
| --- | --- |
| [Clsid](../../system.drawing.imaging/imagecodecinfo/clsid/) { get; set; } | Belirli bir codec'i tanımlayan GUID'i içeren bir Guid yapısını alır veya ayarlar. |
| [CodecName](../../system.drawing.imaging/imagecodecinfo/codecname/) { get; set; } | Kodçanın adını içeren bir dizeyi alır veya ayarlar. |
| [FilenameExtension](../../system.drawing.imaging/imagecodecinfo/filenameextension/) { get; set; } | Kodlayıcıda kullanılan dosya adı uzantılarını içeren dizeyi alır veya ayarlar. Uzantılar noktalı virgülle ayrılır. |
| [FormatDescription](../../system.drawing.imaging/imagecodecinfo/formatdescription/) { get; set; } | Kodçanın dosya biçimini tanımlayan bir dizeyi alır veya ayarlar. |
| [FormatID](../../system.drawing.imaging/imagecodecinfo/formatid/) { get; set; } | Codec'in formatını tanımlayan GUID'i içeren bir Guid yapısını alır veya ayarlar. |
| [MimeType](../../system.drawing.imaging/imagecodecinfo/mimetype/) { get; set; } | Kodçanın Çok Amaçlı İnternet Posta Uzantıları (MIME) tipini içeren bir dizeyi alır veya ayarlar. |
| [SignatureMasks](../../system.drawing.imaging/imagecodecinfo/signaturemasks/) { get; set; } | Filtre olarak kullanılabilecek iki boyutlu bir bayt dizisini alır veya ayarlar. |
| [SignaturePatterns](../../system.drawing.imaging/imagecodecinfo/signaturepatterns/) { get; set; } | Kodçanın imzasını temsil eden iki boyutlu bir bayt dizisini alır veya ayarlar. |
| [Version](../../system.drawing.imaging/imagecodecinfo/version/) { get; set; } | Kodçanın sürüm numarasını alır veya ayarlar. |

## Yöntemler

| Ad | Açıklama |
| --- | --- |
| static [GetImageDecoders](../../system.drawing.imaging/imagecodecinfo/getimagedecoders/)() | GDI+ içinde yerleşik olan görüntü kod çözücüler hakkında bilgi içeren ImageCodecInfo nesnelerinin bir dizisini döndürür. |
| static [GetImageEncoders](../../system.drawing.imaging/imagecodecinfo/getimageencoders/)() | GDI+ içinde yerleşik olan görüntü kodlayıcılar hakkında bilgi içeren ImageCodecInfo nesnelerinin bir dizisini döndürür. |

### Ayrıca Bakınız

* namespace [System.Drawing.Imaging](../../system.drawing.imaging/)
* assembly [Aspose.Drawing](../../)


