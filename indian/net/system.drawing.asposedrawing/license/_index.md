---
title: "क्लास License"
second_title: "Aspose.Drawing के लिए .NET API संदर्भ"
description: "System.Drawing.AsposeDrawing.License क्लास। घटक को लाइसेंस करने के लिए मेथड्स प्रदान करता है।"
type: docs
weight: 20
url: /hi/net/system.drawing.asposedrawing/license/
---
## License class

घटक को लाइसेंस करने के लिए मेथड प्रदान करता है।

```csharp
public class License
```

## निर्माता

| नाम | विवरण |
| --- | --- |
| [License](license/)() | डिफ़ॉल्ट कंस्ट्रक्टर। |

## विधियाँ

| नाम | विवरण |
| --- | --- |
| [SetLicense](../../system.drawing.asposedrawing/license/setlicense/#setlicense)(Stream) | घटक को लाइसेंस करता है। |
| [SetLicense](../../system.drawing.asposedrawing/license/setlicense/#setlicense_1)(string) | घटक को लाइसेंस करता है। |

## उदाहरण

इस उदाहरण में, घटक वाली फ़ोल्डर, कॉलिंग असेंबली वाली फ़ोल्डर, एंट्री असेंबली वाली फ़ोल्डर, और फिर कॉलिंग असेंबली के एम्बेडेड रिसोर्सेज़ में MyLicense.lic नाम की लाइसेंस फ़ाइल खोजने का प्रयास किया जाएगा।

```csharp
[C#]

License license = new License();
license.SetLicense("MyLicense.lic");

```

### संबंधित देखें

* namespace [System.Drawing.AsposeDrawing](../../system.drawing.asposedrawing/)
* assembly [Aspose.Drawing](../../)


