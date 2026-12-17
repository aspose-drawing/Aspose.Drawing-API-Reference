---
title: "डेलीगेट Graphics.EnumerateMetafileProc"
second_title: "Aspose.Drawing के लिए .NET API संदर्भ"
description: "EnumerateMetafile मेथड के लिए एक कॉलबैक मेथड प्रदान करता है"
type: docs
weight: 540
url: /hi/net/system.drawing/graphics.enumeratemetafileproc/
---
## Graphics.EnumerateMetafileProc delegate

[`EnumerateMetafile`](../graphics/enumeratemetafile/) मेथड के लिए एक कॉलबैक मेथड प्रदान करता है।

```csharp
public delegate bool EnumerateMetafileProc(EmfPlusRecordType recordType, int flags, int dataSize, 
    IntPtr data, PlayRecordCallback callbackData);
```

| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| recordType | EmfPlusRecordType | [`EmfPlusRecordType`](../../system.drawing.imaging/emfplusrecordtype/) एनेमरेशन का सदस्य जो मेटाफाइल रिकॉर्ड का प्रकार निर्दिष्ट करता है। |
| flags | Int32 | फ़्लैग्स का सेट जो रिकॉर्ड के गुणों को निर्दिष्ट करता है। |
| dataSize | Int32 | रिकॉर्ड डेटा में बाइट्स की संख्या। |
| data | IntPtr | एक बफ़र का पॉइंटर जो रिकॉर्ड डेटा रखता है। |
| callbackData | PlayRecordCallback | तर्क (argument) का उपयोग नहीं किया गया है। |

### रिटर्न मान

यदि आप रिकॉर्ड्स को क्रमबद्ध करना जारी रखना चाहते हैं तो true लौटाएँ; अन्यथा false।

### संबंधित देखें

* enum [EmfPlusRecordType](../../system.drawing.imaging/emfplusrecordtype/)
* delegate [PlayRecordCallback](../../system.drawing.imaging/playrecordcallback/)
* class [Graphics](../graphics/)
* namespace [System.Drawing](../../system.drawing/)
* assembly [Aspose.Drawing](../../)


