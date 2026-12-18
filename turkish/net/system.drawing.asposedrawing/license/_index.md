---
title: "Sınıf Lisansı"
second_title: "Aspose.Drawing .NET API Referansı"
description: "System.Drawing.AsposeDrawing.License sınıfı. Bileşeni lisanslamak için yöntemler sağlar"
type: docs
weight: 20
url: /tr/net/system.drawing.asposedrawing/license/
---
## License class

Bileşeni lisanslamak için yöntemler sağlar.

```csharp
public class License
```

## Yapıcılar

| Ad | Açıklama |
| --- | --- |
| [License](license/)() | Varsayılan yapıcı. |

## Yöntemler

| Ad | Açıklama |
| --- | --- |
| [SetLicense](../../system.drawing.asposedrawing/license/setlicense/#setlicense)(Stream) | Bileşeni lisanslar. |
| [SetLicense](../../system.drawing.asposedrawing/license/setlicense/#setlicense_1)(string) | Bileşeni lisanslar. |

## Örnekler

Bu örnekte, bileşeni içeren klasörde, çağıran derlemenin bulunduğu klasörde, giriş derlemesinin klasöründe ve ardından çağıran derlemenin gömülü kaynaklarında MyLicense.lic adlı bir lisans dosyası bulunmaya çalışılacak.

```csharp
[C#]

License license = new License();
license.SetLicense("MyLicense.lic");

```

### Ayrıca Bakınız

* namespace [System.Drawing.AsposeDrawing](../../system.drawing.asposedrawing/)
* assembly [Aspose.Drawing](../../)


