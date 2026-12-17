---
title: "क्लास ImageCodecInfo"
second_title: "Aspose.Drawing के लिए .NET API संदर्भ"
description: "System.Drawing.Imaging.ImageCodecInfo क्लास। ImageCodecInfo क्लास आवश्यक स्टोरेज सदस्य और मेथड्स प्रदान करता है ताकि स्थापित इमेज एन्कोडर्स और डिकोडर्स (कोडेक्स) के बारे में सभी प्रासंगिक जानकारी प्राप्त की जा सके। यह इनहेरिटेबल नहीं है।"
type: docs
weight: 740
url: /hi/net/system.drawing.imaging/imagecodecinfo/
---
## ImageCodecInfo class

ImageCodecInfo क्लास आवश्यक स्टोरेज सदस्य और विधियाँ प्रदान करती है ताकि स्थापित इमेज एन्कोडर और डिकोडर (जिन्हें कोडेक्स कहा जाता है) के सभी प्रासंगिक जानकारी प्राप्त की जा सके। विरासत में नहीं ली जा सकती।

```csharp
public sealed class ImageCodecInfo
```

## गुण

| नाम | विवरण |
| --- | --- |
| [Clsid](../../system.drawing.imaging/imagecodecinfo/clsid/) { get; set; } | एक Guid स्ट्रक्चर प्राप्त या सेट करता है जिसमें एक GUID होता है जो एक विशिष्ट कोडेक की पहचान करता है। |
| [CodecName](../../system.drawing.imaging/imagecodecinfo/codecname/) { get; set; } | कोडेक के नाम को शामिल करने वाली स्ट्रिंग प्राप्त करता है या सेट करता है। |
| [FilenameExtension](../../system.drawing.imaging/imagecodecinfo/filenameextension/) { get; set; } | कोडेक में उपयोग किए जाने वाले फ़ाइल नाम एक्सटेंशन(s) को शामिल करने वाली स्ट्रिंग को प्राप्त करता है या सेट करता है। एक्सटेंशन सेमीकोलन द्वारा अलग किए जाते हैं। |
| [FormatDescription](../../system.drawing.imaging/imagecodecinfo/formatdescription/) { get; set; } | कोडेक के फ़ाइल फ़ॉर्मेट का वर्णन करने वाली स्ट्रिंग प्राप्त करता है या सेट करता है। |
| [FormatID](../../system.drawing.imaging/imagecodecinfo/formatid/) { get; set; } | एक Guid स्ट्रक्चर प्राप्त या सेट करता है जिसमें एक GUID होता है जो कोडेक के फ़ॉर्मेट की पहचान करता है। |
| [MimeType](../../system.drawing.imaging/imagecodecinfo/mimetype/) { get; set; } | कोडेक के मल्टीपर्पज़ इंटरनेट मेल एक्सटेंशन (MIME) प्रकार को शामिल करने वाली स्ट्रिंग प्राप्त करता है या सेट करता है। |
| [SignatureMasks](../../system.drawing.imaging/imagecodecinfo/signaturemasks/) { get; set; } | फ़िल्टर के रूप में उपयोग किए जा सकने वाले बाइट्स के दो-आयामी एरे को प्राप्त करता है या सेट करता है। |
| [SignaturePatterns](../../system.drawing.imaging/imagecodecinfo/signaturepatterns/) { get; set; } | कोडेक के हस्ताक्षर को दर्शाने वाले बाइट्स के दो-आयामी एरे को प्राप्त करता है या सेट करता है। |
| [Version](../../system.drawing.imaging/imagecodecinfo/version/) { get; set; } | कोडेक का संस्करण संख्या प्राप्त करता है या सेट करता है। |

## विधियाँ

| नाम | विवरण |
| --- | --- |
| static [GetImageDecoders](../../system.drawing.imaging/imagecodecinfo/getimagedecoders/)() | GDI+ में निर्मित इमेज डिकोडर के बारे में जानकारी रखने वाले ImageCodecInfo ऑब्जेक्ट्स की एक एरे लौटाता है। |
| static [GetImageEncoders](../../system.drawing.imaging/imagecodecinfo/getimageencoders/)() | GDI+ में निर्मित इमेज एन्कोडर के बारे में जानकारी रखने वाले ImageCodecInfo ऑब्जेक्ट्स की एक एरे लौटाता है। |

### संबंधित देखें

* namespace [System.Drawing.Imaging](../../system.drawing.imaging/)
* assembly [Aspose.Drawing](../../)


