---
title: "Sınıf Bitmap"
second_title: "Aspose.Drawing .NET API Referansı"
description: "System.Drawing.Bitmap sınıfı. Grafik görüntüsü için piksel verileri ve özniteliklerinden oluşan bir bitmap'i kapsüller. Bir Bitmap, piksel verileriyle tanımlanan görüntülerle çalışmak için kullanılan bir nesnedir."
type: docs
weight: 40
url: /tr/net/system.drawing/bitmap/
---
## Bitmap class

Bir bitmap'i kapsüller; bu bitmap, grafik görüntüsü için piksel verileri ve özniteliklerinden oluşur. Bir `Bitmap` piksel verileriyle tanımlanan görüntülerle çalışmak için kullanılan bir nesnedir.

```csharp
public class Bitmap : Image
```

## Yapıcılar

| Ad | Açıklama |
| --- | --- |
| [Bitmap](bitmap/#constructor_3)(Image) | Belirtilen mevcut görüntüden `Bitmap` sınıfının yeni bir örneğini başlatır. |
| [Bitmap](bitmap/#constructor_6)(Stream) | Belirtilen veri akışından `Bitmap` sınıfının yeni bir örneğini başlatır. |
| [Bitmap](bitmap/#constructor_8)(string) | Belirtilen dosyadan `Bitmap` sınıfının yeni bir örneğini başlatır. |
| [Bitmap](bitmap/#constructor_5)(Image, Size) | Belirtilen mevcut görüntüden, belirtilen boyuta ölçeklendirilmiş `Bitmap` sınıfının yeni bir örneğini başlatır. |
| [Bitmap](bitmap/#constructor)(int, int) | Belirtilen boyutla `Bitmap` sınıfının yeni bir örneğini başlatır. |
| [Bitmap](bitmap/#constructor_7)(Stream, bool) | Belirtilen veri akışından `Bitmap` sınıfının yeni bir örneğini başlatır. |
| [Bitmap](bitmap/#constructor_9)(string, bool) | Belirtilen dosyadan `Bitmap` sınıfının yeni bir örneğini başlatır. |
| [Bitmap](bitmap/#constructor_4)(Image, int, int) | Belirtilen mevcut görüntüden, belirtilen boyuta ölçeklendirilmiş `Bitmap` sınıfının yeni bir örneğini başlatır. |
| [Bitmap](bitmap/#constructor_2)(int, int, PixelFormat) | Belirtilen boyut ve biçimle `Bitmap` sınıfının yeni bir örneğini başlatır. |
| [Bitmap](bitmap/#constructor_1)(int, int, int, PixelFormat, int[]) | Belirtilen boyut ve piksel verileriyle `Bitmap` sınıfının yeni bir örneğini başlatır. |

## Özellikler

| Ad | Açıklama |
| --- | --- |
| [Flags](../../system.drawing/image/flags/) { get; } | Bu Image için bit düzeyinde birleştirme temsil eden tam sayıyı alır [`ImageFlags`](../../system.drawing.imaging/imageflags/). |
| override [FrameDimensionsList](../../system.drawing/bitmap/framedimensionslist/) { get; } | Bu Image içindeki çerçevelerin boyutlarını temsil eden GUID dizisini alır. |
| override [Height](../../system.drawing/bitmap/height/) { get; } | Bu Bitmap'in yüksekliğini, piksel cinsinden alır. |
| [HorizontalResolution](../../system.drawing/image/horizontalresolution/) { get; } | Bu Image'in inç başına piksel cinsinden yatay çözünürlüğünü alır. |
| override [Palette](../../system.drawing/bitmap/palette/) { get; set; } | Bu Image için kullanılan renk paletini alır veya ayarlar. |
| [PhysicalDimension](../../system.drawing/image/physicaldimension/) { get; } | Bu görüntünün genişliğini ve yüksekliğini alır. |
| override [PixelFormat](../../system.drawing/bitmap/pixelformat/) { get; } | Bu Image'in piksel biçimini alır. |
| override [PropertyIdList](../../system.drawing/bitmap/propertyidlist/) { get; } | Bu Image'de depolanan özellik öğelerinin kimliklerini alır. |
| override [PropertyItems](../../system.drawing/bitmap/propertyitems/) { get; } | Bu Image'de depolanan tüm özellik öğelerini (meta veri parçaları) alır. |
| override [RawFormat](../../system.drawing/bitmap/rawformat/) { get; } | Bu Image'in dosya biçimini alır. |
| [Size](../../system.drawing/image/size/) { get; } | Bu görüntünün genişliğini ve yüksekliğini piksel cinsinden alır. |
| [Tag](../../system.drawing/image/tag/) { get; set; } | Görüntü hakkında ek veri sağlayan bir nesneyi alır veya ayarlar. |
| [VerticalResolution](../../system.drawing/image/verticalresolution/) { get; } | Bu Image'in inç başına piksel cinsinden dikey çözünürlüğünü alır. |
| override [Width](../../system.drawing/bitmap/width/) { get; } | Bu Bitmap'in piksel cinsinden genişliğini alır. |

## Yöntemler

| Ad | Açıklama |
| --- | --- |
| [Clone](../../system.drawing/image/clone/)() | Bu Image'in tam bir kopyasını oluşturur. |
| [Clone](../../system.drawing/bitmap/clone/#clone)(Rectangle, PixelFormat) | Rectangle yapısı tarafından tanımlanan ve belirtilen PixelFormat sayımıyla bu Bitmap'in bölümünün bir kopyasını oluşturur. |
| [Clone](../../system.drawing/bitmap/clone/#clone_1)(RectangleF, PixelFormat) | Belirtilen PixelFormat sayımıyla bu Bitmap'in bölümünün bir kopyasını oluşturur. |
| virtual [Dispose](../../system.drawing/image/dispose/)() | Bu Image tarafından kullanılan tüm kaynakları serbest bırakır. |
| [GetBounds](../../system.drawing/image/getbounds/)(ref GraphicsUnit) | Belirtilen birimde görüntünün sınırlarını alır. |
| [GetFrameCount](../../system.drawing/image/getframecount/)(FrameDimension) | Belirtilen boyuttaki çerçeve sayısını döndürür. |
| [GetPixel](../../system.drawing/bitmap/getpixel/)(int, int) | Bu Bitmap'teki belirtilen pikselin rengini alır. |
| override [GetPropertyItem](../../system.drawing/bitmap/getpropertyitem/)(int) | Bu Image'den belirtilen özellik öğesini alır. |
| [GetThumbnailImage](../../system.drawing/image/getthumbnailimage/)(int, int, GetThumbnailImageAbort, IntPtr) | Bu Görüntü için bir küçük resim döndürür. |
| [LockBits](../../system.drawing/bitmap/lockbits/)(Rectangle, ImageLockMode, PixelFormat) | Bir Bitmap'i sistem belleğine kilitler. |
| [MakeTransparent](../../system.drawing/bitmap/maketransparent/#maketransparent)() | Belirtilen rengi bu Bitmap için şeffaf yapar. |
| [MakeTransparent](../../system.drawing/bitmap/maketransparent/#maketransparent_1)(Color) | Belirtilen rengi bu Bitmap için şeffaf yapar. |
| [ReadArgb32Pixels](../../system.drawing/bitmap/readargb32pixels/)(int[]) | Bitmap piksellerini ARGB32 formatında verilen diziye okur. |
| override [RemovePropertyItem](../../system.drawing/bitmap/removepropertyitem/)(int) | Bu Görüntüden belirtilen özellik öğesini kaldırır. |
| override [RotateFlip](../../system.drawing/bitmap/rotateflip/)(RotateFlipType) | Bu yöntem Görüntüyü döndürür, çevirir veya döndürüp çevirir. |
| [Save](../../system.drawing/image/save/)(string) | Bu Görüntüyü belirtilen dosyaya veya akışa kaydeder. |
| [Save](../../system.drawing/image/save/)(Stream, ImageFormat) | Bu görüntüyü belirtilen biçimde belirtilen akışa kaydeder. |
| [Save](../../system.drawing/image/save/)(string, ImageFormat) | Bu Görüntüyü belirtilen biçimde belirtilen dosyaya kaydeder. |
| [Save](../../system.drawing/image/save/)(Stream, ImageCodecInfo, EncoderParameters) | Bu görüntüyü belirtilen akışa, belirtilen kodlayıcı ve görüntü kodlayıcı parametreleriyle kaydeder. |
| [Save](../../system.drawing/image/save/)(string, ImageCodecInfo, EncoderParameters) | Bu Görüntüyü belirtilen dosyaya, belirtilen kodlayıcı ve görüntü‑kodlayıcı parametreleriyle kaydeder. |
| [SaveAdd](../../system.drawing/image/saveadd/)(EncoderParameters) | Önceki bir Image.Save(...) çağrısında belirtilen dosyaya veya akışa bir çerçeve ekler. Bu yöntemi, çoklu çerçeve görüntüsünden seçilen çerçeveleri başka bir çoklu çerçeve görüntüsüne kaydetmek için kullanın. |
| [SaveAdd](../../system.drawing/image/saveadd/)(Image, EncoderParameters) | Önceki bir Image.Save(...) çağrısında belirtilen dosyaya veya akışa bir çerçeve ekler. |
| [SelectActiveFrame](../../system.drawing/image/selectactiveframe/)(FrameDimension, int) | Boyut ve indeks tarafından belirtilen çerçeveyi seçer. |
| [SetPixel](../../system.drawing/bitmap/setpixel/)(int, int, Color) | Bu Bitmap'teki belirtilen pikselin rengini ayarlar. |
| override [SetPropertyItem](../../system.drawing/bitmap/setpropertyitem/)(PropertyItem) | Bu Görüntüde bir özellik öğesi (meta veri parçası) saklar. |
| [SetResolution](../../system.drawing/bitmap/setresolution/)(float, float) | Bu Bitmap'in çözünürlüğünü ayarlar. |
| [UnlockBits](../../system.drawing/bitmap/unlockbits/)(BitmapData) | Bu Bitmap'i sistem belleğinden kilidini açar. |
| [WriteArgb32Pixels](../../system.drawing/bitmap/writeargb32pixels/)(int[]) | Pikselleri bitmap'e yazar. |

### Ayrıca Bakınız

* class [Image](../image/)
* namespace [System.Drawing](../../system.drawing/)
* assembly [Aspose.Drawing](../../)


