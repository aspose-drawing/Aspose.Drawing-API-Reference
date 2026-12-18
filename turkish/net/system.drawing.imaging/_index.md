---
title: "System.Drawing.Imaging"
second_title: "Aspose.Drawing .NET API Referansı"
description: "Imaging ad alanı gelişmiş GDI görüntü işlevselliği sağlar. Temel grafik işlevselliği Drawing ad alanı tarafından sağlanır."
type: docs
weight: 40
url: /tr/net/system.drawing.imaging/
---
Imaging ad alanı, gelişmiş GDI+ görüntü işlevselliği sağlar. Temel grafik işlevselliği Drawing ad alanı tarafından sağlanır.

## Sınıflar

| Sınıf | Açıklama |
| --- | --- |
| [BitmapData](./bitmapdata/) | Bitmap görüntüsünün özniteliklerini belirtir. BitmapData sınıfı, Bitmap sınıfının LockBits ve UnlockBits yöntemleri tarafından kullanılır. Kalıtılamaz. |
| [ColorMap](./colormap/) | Renk dönüştürme için bir harita tanımlar. ImageAttributes sınıfının çeşitli yöntemleri, bir renk‑yeniden eşleme tablosu (ColorMap yapılarının bir dizisi) kullanarak görüntü renklerini ayarlar. Kalıtılamaz. |
| [ColorMatrix](./colormatrix/) | RGBA uzayı için koordinatları içeren 5 x 5 bir matris tanımlar. ImageAttributes sınıfının çeşitli yöntemleri, bir renk matrisi kullanarak görüntü renklerini ayarlar. Bu sınıf kalıtılamaz. |
| [ColorPalette](./colorpalette/) | Bir renk paletini oluşturan renklerin bir dizisini tanımlar. Renkler 32-bit ARGB renkleridir. Kalıtılamaz. |
| [Encoder](./encoder/) | Bir Encoder nesnesi, bir görüntü kodlayıcı parametresinin kategorisini tanımlayan küresel benzersiz tanımlayıcıyı (GUID) kapsar. |
| [EncoderParameter](./encoderparameter/) | Bir görüntü kodlayıcıya bir değer veya değerler dizisi geçirmek için kullanılır. |
| [EncoderParameters](./encoderparameters/) | EncoderParameter nesnelerinin bir dizisini kapsar. |
| [FrameDimension](./framedimension/) | Bir görüntünün çerçeve boyutlarını elde eden özellikler sağlar. Kalıtılamaz. |
| [ImageAttributes](./imageattributes/) | Bitmap ve metafile renklerinin oluşturma sırasında nasıl işlendiğine dair bilgi içerir. |
| [ImageCodecInfo](./imagecodecinfo/) | ImageCodecInfo sınıfı, yüklü görüntü kodlayıcıları ve çözücüler (kodçalar olarak adlandırılır) hakkında tüm ilgili bilgileri almak için gerekli depolama üyelerini ve yöntemleri sağlar. Kalıtılamaz. |
| [ImageFormat](./imageformat/) | Görselin dosya formatını belirtir. Kalıtılamaz. |
| [Metafile](./metafile/) | Bir grafik metafili tanımlar. Bir metafil, kaydedilebilen (oluşturulan) ve geri oynatılabilen (görüntülenen) bir dizi grafik işlemini tanımlayan kayıtlar içerir. Bu sınıf kalıtılamaz. |
| [MetafileHeader](./metafileheader/) | İlişkili bir Metafile'ın özniteliklerini içerir. Kalıtılamaz. |
| [MetaHeader](./metaheader/) | Windows biçimli (WMF) bir metafile hakkında bilgi içerir. |
| [PlayRecordCallback](./playrecordcallback/) | Bu temsilci kullanılmaz. Bir metafilenin kayıtlarını numaralandırma örneği için, [`EnumerateMetafile`](../system.drawing/graphics/enumeratemetafile/) adresine bakın. |
| [PropertyItem](./propertyitem/) | Bir görüntü dosyasına dahil edilecek bir üst veri özelliğini kapsüller. Kalıtılamaz. |
| [WmfPlaceableFileHeader](./wmfplaceablefileheader/) | Yerleştirilebilir bir metafile tanımlar. Devralınamaz. |
## Numaralandırma

| Numaralandırma | Açıklama |
| --- | --- |
| [ColorAdjustType](./coloradjusttype/) | Hangi GDI+ nesnelerinin renk ayarlama bilgisi kullandığını belirtir. |
| [ColorChannelFlag](./colorchannelflag/) | CMYK (camgöbeği, macenta, sarı, siyah) renk uzayındaki bireysel kanalları belirtir. Bu sayım, [`SetOutputChannel`](../system.drawing.imaging/imageattributes/setoutputchannel/) yöntemleri tarafından kullanılır. |
| [ColorMatrixFlag](./colormatrixflag/) | ImageAttributes'ın renk ve gri ton ayarlarından etkilenecek görüntü ve renk türlerini belirtir. |
| [EmfPlusRecordType](./emfplusrecordtype/) | Bir metafile ile grafik komutlarını okuma ve yazma için kullanılabilir yöntemleri belirtir. |
| [EmfType](./emftype/) | Gelişmiş Metafile (EMF) dosyasına yerleştirilen kayıtların niteliğini belirtir. Bu sayım, Metafile sınıfındaki çeşitli yapıcılar tarafından kullanılır. |
| [EncoderValue](./encodervalue/) | EncoderParameters) veya EncoderParameters) yöntemlerini kullanırken bir JPEG veya TIFF görüntü kodlayıcısına geçirilen parametre değerini belirtmek için kullanılır. |
| [ImageFlags](./imageflags/) | Bir [`Image`](../system.drawing/image/) nesnesinde bulunan piksel verisinin niteliklerini belirtir. Flags özelliği bu enum'un bir üyesini döndürür. Bu enum, üye değerlerinin bit düzeyinde birleştirilmesine izin veren bir FlagsAttribute özniteliğine sahiptir. |
| [ImageLockMode](./imagelockmode/) | [`LockBits`](../system.drawing/bitmap/lockbits/) metodunun flags parametresine geçirilen bayrakları belirtir. [`LockBits`](../system.drawing/bitmap/lockbits/) metodu, bir görüntünün bir bölümünü kilitleyerek piksel verisini okuyabilir veya yazabilirsiniz. |
| [MetafileFrameUnit](./metafileframeunit/) | Metafile'ın boyutlandırılması ve konumlandırılması için kullanılan dikdörtgenin ölçü birimini belirtir. Bu, Metafile nesnesi oluşturulurken belirtilir. |
| [MetafileType](./metafiletype/) | Metafile türlerini belirtir. |
| [PixelFormat](./pixelformat/) | Görüntüdeki her piksel için renk verisinin biçimini belirtir. |


