---
title: "Delegate Graphics.DrawImageAbort"
second_title: "Aspose.Drawing के लिए .NET API संदर्भ"
description: "एक कॉलबैक मेथड प्रदान करता है जो यह तय करता है कि DrawImage मेथड को कब पूर्वनिर्धारित रूप से निष्पादन रद्द करना चाहिए और छवि बनाना बंद करना चाहिए।"
type: docs
weight: 510
url: /hi/net/aspose.drawing/graphics.drawimageabort/
---
## Graphics.DrawImageAbort delegate

एक कॉलबैक मेथड प्रदान करता है जो यह तय करता है कि [`DrawImage`](../graphics/drawimage/) मेथड को कब पूर्वनिर्धारित रूप से निष्पादन रद्द करना चाहिए और छवि बनाना बंद करना चाहिए।

```csharp
public delegate bool DrawImageAbort(IntPtr callbackdata);
```

| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| callbackdata | IntPtr | कॉलबैक मेथड के लिए डेटा निर्दिष्ट करने वाला आंतरिक पॉइंटर। यह पैरामीटर सभी [`DrawImage`](../graphics/drawimage/) ओवरलोड्स द्वारा पास नहीं किया जाता। आप शून्य मान की जाँच करके इसकी अनुपस्थिति का परीक्षण कर सकते हैं। |

### रिटर्न मान

यदि यह तय करता है कि [`DrawImage`](../graphics/drawimage/) मेथड को पूर्वनिर्धारित रूप से निष्पादन रोकना चाहिए तो यह मेथड true लौटाता है। अन्यथा यह false लौटाता है ताकि यह संकेत दे कि [`DrawImage`](../graphics/drawimage/) मेथड को निष्पादन जारी रखना चाहिए।

### संबंधित देखें

* class [Graphics](../graphics/)
* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


