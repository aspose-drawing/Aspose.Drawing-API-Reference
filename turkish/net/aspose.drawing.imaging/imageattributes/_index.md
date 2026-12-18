---
title: "Sınıf ImageAttributes"
second_title: "Aspose.Drawing .NET API Referansı"
description: "Aspose.Drawing.Imaging.ImageAttributes class. Bitmap ve metafile renklerinin renderleme sırasında nasıl manipüle edildiğine dair bilgileri içerir."
type: docs
weight: 710
url: /tr/net/aspose.drawing.imaging/imageattributes/
---
## ImageAttributes class

Bitmap ve metafile renklerinin oluşturma sırasında nasıl işlendiğine dair bilgi içerir.

```csharp
public sealed class ImageAttributes : IDisposable
```

## Yapıcılar

| Ad | Açıklama |
| --- | --- |
| [ImageAttributes](imageattributes/)() | `ImageAttributes` sınıfının yeni bir örneğini başlatır. |

## Yöntemler

| Ad | Açıklama |
| --- | --- |
| [ClearBrushRemapTable](../../aspose.drawing.imaging/imageattributes/clearbrushremaptable/)() | Bu ImageAttributes nesnesinin fırça renk yeniden eşleme tablosunu temizler. |
| [ClearColorKey](../../aspose.drawing.imaging/imageattributes/clearcolorkey/#clearcolorkey)() | Varsayılan kategori için renk anahtarını (şeffaflık aralığı) temizler. |
| [ClearColorKey](../../aspose.drawing.imaging/imageattributes/clearcolorkey/#clearcolorkey_1)(ColorAdjustType) | Belirtilen kategori için renk anahtarını (şeffaflık aralığı) temizler. |
| [ClearColorMatrix](../../aspose.drawing.imaging/imageattributes/clearcolormatrix/#clearcolormatrix)() | Varsayılan kategori için renk ayarlama matrisini temizler. |
| [ClearColorMatrix](../../aspose.drawing.imaging/imageattributes/clearcolormatrix/#clearcolormatrix_1)(ColorAdjustType) | Belirtilen kategori için renk ayarlama matrisini temizler. |
| [ClearGamma](../../aspose.drawing.imaging/imageattributes/cleargamma/#cleargamma)() | Varsayılan kategori için gama düzeltmesini devre dışı bırakır. |
| [ClearGamma](../../aspose.drawing.imaging/imageattributes/cleargamma/#cleargamma_1)(ColorAdjustType) | Belirtilen kategori için gama düzeltmesini devre dışı bırakır. |
| [ClearNoOp](../../aspose.drawing.imaging/imageattributes/clearnoop/#clearnoop)() | Varsayılan kategori için NoOp ayarını temizler. |
| [ClearNoOp](../../aspose.drawing.imaging/imageattributes/clearnoop/#clearnoop_1)(ColorAdjustType) | Belirtilen kategori için NoOp ayarını temizler. |
| [ClearOutputChannel](../../aspose.drawing.imaging/imageattributes/clearoutputchannel/#clearoutputchannel)() | Varsayılan kategori için CMYK (camgöbeği-mor-sarı-siyah) çıkış kanalı ayarını temizler. |
| [ClearOutputChannel](../../aspose.drawing.imaging/imageattributes/clearoutputchannel/#clearoutputchannel_1)(ColorAdjustType) | Belirtilen kategori için (camgöbeği-mor-sarı-siyah) çıkış kanalı ayarını temizler. |
| [ClearOutputChannelColorProfile](../../aspose.drawing.imaging/imageattributes/clearoutputchannelcolorprofile/#clearoutputchannelcolorprofile)() | Varsayılan kategori için çıkış kanalı renk profili ayarını temizler. |
| [ClearOutputChannelColorProfile](../../aspose.drawing.imaging/imageattributes/clearoutputchannelcolorprofile/#clearoutputchannelcolorprofile_1)(ColorAdjustType) | Belirli bir kategori için çıkış kanalı renk profili ayarını temizler. |
| [ClearRemapTable](../../aspose.drawing.imaging/imageattributes/clearremaptable/#clearremaptable)() | Varsayılan kategori için renk yeniden eşleme tablosunu temizler. |
| [ClearRemapTable](../../aspose.drawing.imaging/imageattributes/clearremaptable/#clearremaptable_1)(ColorAdjustType) | Belirli bir kategori için renk yeniden eşleme tablosunu temizler. |
| [ClearThreshold](../../aspose.drawing.imaging/imageattributes/clearthreshold/#clearthreshold)() | Varsayılan kategori için eşik değerini temizler. |
| [ClearThreshold](../../aspose.drawing.imaging/imageattributes/clearthreshold/#clearthreshold_1)(ColorAdjustType) | Belirtilen kategori için eşik değerini temizler. |
| [Clone](../../aspose.drawing.imaging/imageattributes/clone/)() | Bu ImageAttributes nesnesinin tam bir kopyasını oluşturur. |
| [Dispose](../../aspose.drawing.imaging/imageattributes/dispose/)() | Bu ImageAttributes nesnesi tarafından kullanılan tüm kaynakları serbest bırakır. |
| [GetAdjustedPalette](../../aspose.drawing.imaging/imageattributes/getadjustedpalette/)(ColorPalette, ColorAdjustType) | Belirli bir kategorinin ayarlarına göre bir palet içindeki renkleri ayarlar. |
| [SetBrushRemapTable](../../aspose.drawing.imaging/imageattributes/setbrushremaptable/)(ColorMap[]) | Fırça kategorisi için renk yeniden eşleme tablosunu ayarlar. |
| [SetColorKey](../../aspose.drawing.imaging/imageattributes/setcolorkey/#setcolorkey)(Color, Color) | Varsayılan kategori için renk anahtarını ayarlar. |
| [SetColorKey](../../aspose.drawing.imaging/imageattributes/setcolorkey/#setcolorkey_1)(Color, Color, ColorAdjustType) | Belirtilen kategori için renk anahtarını (şeffaflık aralığı) ayarlar. |
| [SetColorMatrices](../../aspose.drawing.imaging/imageattributes/setcolormatrices/#setcolormatrices)(ColorMatrix, ColorMatrix) | Varsayılan kategori için renk ayarlama matrisini ve gri tonlamalı ayarlama matrisini ayarlar. |
| [SetColorMatrices](../../aspose.drawing.imaging/imageattributes/setcolormatrices/#setcolormatrices_1)(ColorMatrix, ColorMatrix, ColorMatrixFlag) | Varsayılan kategori için renk ayarlama matrisini ve gri tonlamalı ayarlama matrisini ayarlar. |
| [SetColorMatrices](../../aspose.drawing.imaging/imageattributes/setcolormatrices/#setcolormatrices_2)(ColorMatrix, ColorMatrix, ColorMatrixFlag, ColorAdjustType) | Belirtilen kategori için renk ayarlama matrisini ve gri tonlamalı ayarlama matrisini ayarlar. |
| [SetColorMatrix](../../aspose.drawing.imaging/imageattributes/setcolormatrix/#setcolormatrix)(ColorMatrix) | Varsayılan kategori için renk ayarlama matrisini ayarlar. |
| [SetColorMatrix](../../aspose.drawing.imaging/imageattributes/setcolormatrix/#setcolormatrix_1)(ColorMatrix, ColorMatrixFlag) | Varsayılan kategori için renk ayarlama matrisini ayarlar. |
| [SetColorMatrix](../../aspose.drawing.imaging/imageattributes/setcolormatrix/#setcolormatrix_2)(ColorMatrix, ColorMatrixFlag, ColorAdjustType) | Belirtilen kategori için renk ayarlama matrisini ayarlar. |
| [SetGamma](../../aspose.drawing.imaging/imageattributes/setgamma/#setgamma)(float) | Varsayılan kategori için gama değerini ayarlar. |
| [SetGamma](../../aspose.drawing.imaging/imageattributes/setgamma/#setgamma_1)(float, ColorAdjustType) | Belirtilen kategori için gama değerini ayarlar. |
| [SetNoOp](../../aspose.drawing.imaging/imageattributes/setnoop/#setnoop)() | Varsayılan kategori için renk ayarlamasını kapatır. [`ClearNoOp`](./clearnoop/) yöntemini çağırarak, [`SetNoOp`](./setnoop/) yöntemine yapılan çağrıdan önceki renk ayarı ayarlarını yeniden etkinleştirebilirsiniz. |
| [SetNoOp](../../aspose.drawing.imaging/imageattributes/setnoop/#setnoop_1)(ColorAdjustType) | Belirtilen kategori için renk ayarlamasını kapatır. [`ClearNoOp`](./clearnoop/) yöntemini çağırarak, [`SetNoOp`](./setnoop/) yöntemine yapılan çağrıdan önceki renk ayarı ayarlarını yeniden etkinleştirebilirsiniz. |
| [SetOutputChannel](../../aspose.drawing.imaging/imageattributes/setoutputchannel/#setoutputchannel)(ColorChannelFlag) | Varsayılan kategori için CMYK (camgöbeği-mor-sarı-siyah) çıkış kanalını ayarlar. |
| [SetOutputChannel](../../aspose.drawing.imaging/imageattributes/setoutputchannel/#setoutputchannel_1)(ColorChannelFlag, ColorAdjustType) | Belirtilen kategori için CMYK (camgöbeği-mor-sarı-siyah) çıkış kanalını ayarlar. |
| [SetOutputChannelColorProfile](../../aspose.drawing.imaging/imageattributes/setoutputchannelcolorprofile/#setoutputchannelcolorprofile)(string) | Varsayılan kategori için çıkış kanalı renk profili dosyasını ayarlar. |
| [SetOutputChannelColorProfile](../../aspose.drawing.imaging/imageattributes/setoutputchannelcolorprofile/#setoutputchannelcolorprofile_1)(string, ColorAdjustType) | Belirli bir kategori için çıkış kanalı renk profili dosyasını ayarlar. |
| [SetRemapTable](../../aspose.drawing.imaging/imageattributes/setremaptable/#setremaptable)(ColorMap[]) | Varsayılan kategori için renk yeniden eşleme tablosunu ayarlar. |
| [SetRemapTable](../../aspose.drawing.imaging/imageattributes/setremaptable/#setremaptable_1)(ColorMap[], ColorAdjustType) | Belirli bir kategori için renk yeniden eşleme tablosunu ayarlar. |
| [SetThreshold](../../aspose.drawing.imaging/imageattributes/setthreshold/#setthreshold)(float) | Varsayılan kategori için eşik (şeffaflık aralığı) ayarlar. |
| [SetThreshold](../../aspose.drawing.imaging/imageattributes/setthreshold/#setthreshold_1)(float, ColorAdjustType) | Belirtilen kategori için eşik (şeffaflık aralığı) ayarlar. |
| [SetWrapMode](../../aspose.drawing.imaging/imageattributes/setwrapmode/#setwrapmode)(WrapMode) | Bir doku şekil üzerinde veya şekil sınırlarında nasıl döşeneceğine karar vermek için kullanılan sarma modunu ayarlar. Doku, dolduracağı şekilden daha küçük olduğunda şekil boyunca döşenerek doldurulur. |
| [SetWrapMode](../../aspose.drawing.imaging/imageattributes/setwrapmode/#setwrapmode_1)(WrapMode, Color) | Bir dokuyu bir şekil boyunca ya da şekil sınırlarında döşeme şeklini belirlemek için kullanılan sarma modunu ve rengi ayarlar. Doku, doldurulacak şekilden daha küçük olduğunda, şekli doldurmak için şekil boyunca döşenir. |
| [SetWrapMode](../../aspose.drawing.imaging/imageattributes/setwrapmode/#setwrapmode_2)(WrapMode, Color, bool) | Bir dokuyu bir şekil boyunca ya da şekil sınırlarında döşeme şeklini belirlemek için kullanılan sarma modunu ve rengi ayarlar. Doku, doldurulacak şekilden daha küçük olduğunda, şekli doldurmak için şekil boyunca döşenir. |

### Ayrıca Bakınız

* namespace [Aspose.Drawing.Imaging](../../aspose.drawing.imaging/)
* assembly [Aspose.Drawing.Common](../../)


