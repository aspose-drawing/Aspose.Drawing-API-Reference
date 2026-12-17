---
title: "Enum ImageLockMode"
second_title: "Aspose.Drawing के लिए .NET API संदर्भ"
description: "Aspose.Drawing.Imaging.ImageLockMode enum. यह उन फ़्लैग्स को निर्दिष्ट करता है जो LockBits मेथड के flags पैरामीटर को पास किए जाते हैं। LockBits मेथड छवि के एक हिस्से को लॉक करता है ताकि आप पिक्सेल डेटा को पढ़ या लिख सकें"
type: docs
weight: 750
url: /hi/net/aspose.drawing.imaging/imagelockmode/
---
## ImageLockMode enumeration

फ़्लैग्स को निर्दिष्ट करता है जो [`LockBits`](../../aspose.drawing/bitmap/lockbits/) मेथड के flags पैरामीटर को पास किए जाते हैं। [`LockBits`](../../aspose.drawing/bitmap/lockbits/) मेथड छवि के एक हिस्से को लॉक करता है ताकि आप पिक्सेल डेटा को पढ़ या लिख सकें।

```csharp
public enum ImageLockMode
```

### मान

| नाम | मान | विवरण |
| --- | --- | --- |
| ReadOnly | `1` | निर्दिष्ट करता है कि छवि का एक भाग पढ़ने के लिए लॉक किया गया है। |
| WriteOnly | `2` | निर्दिष्ट करता है कि छवि का एक भाग लिखने के लिए लॉक किया गया है। |
| ReadWrite | `3` | निर्दिष्ट करता है कि छवि का एक भाग पढ़ने या लिखने के लिए लॉक किया गया है। |
| UserInputBuffer | `4` | निर्दिष्ट करता है कि पिक्सेल डेटा को पढ़ने या लिखने के लिए उपयोग किया गया बफ़र उपयोगकर्ता द्वारा आवंटित किया गया है। यदि यह फ़्लैग सेट है, तो [`LockBits`](../../aspose.drawing/bitmap/lockbits/) मेथड का *flags* पैरामीटर इनपुट पैरामीटर (और संभवतः आउटपुट पैरामीटर) के रूप में कार्य करता है। यदि यह फ़्लैग साफ़ किया जाता है, तो *flags* पैरामीटर केवल आउटपुट पैरामीटर के रूप में कार्य करता है। |

### संबंधित देखें

* namespace [Aspose.Drawing.Imaging](../../aspose.drawing.imaging/)
* assembly [Aspose.Drawing.Common](../../)


