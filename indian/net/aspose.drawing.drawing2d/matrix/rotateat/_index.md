---
title: "Matrix.RotateAt"
second_title: "Aspose.Drawing के लिए .NET API संदर्भ"
description: "Matrix मेथड। बिंदु पैरामीटर में निर्दिष्ट बिंदु के चारों ओर इस Matrix पर घड़ी की दिशा में घुमाव लागू करता है और घुमाव को पहले जोड़कर (prepend) लागू करता है।"
type: docs
weight: 130
url: /hi/net/aspose.drawing.drawing2d/matrix/rotateat/
---
## RotateAt(float, PointF) {#rotateat}

point पैरामीटर में निर्दिष्ट बिंदु के चारों ओर इस Matrix पर घड़ी की दिशा में घूर्णन लागू करता है, और घूर्णन को पहले जोड़कर।

```csharp
public void RotateAt(float angle, PointF point)
```

| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| angle | Single | घूर्णन का कोण (परिमाण), डिग्री में। |
| बिंदु | PointF | एक PointF जो घूर्णन के केंद्र को दर्शाता है। |

### संबंधित देखें

* struct [PointF](../../../aspose.drawing/pointf/)
* class [Matrix](../)
* namespace [Aspose.Drawing.Drawing2D](../../matrix/)
* assembly [Aspose.Drawing.Common](../../../)

---

## RotateAt(float, PointF, MatrixOrder) {#rotateat_1}

निर्दिष्ट बिंदु के बारे में इस Matrix पर घड़ी की दिशा में घूर्णन को निर्दिष्ट क्रम में लागू करता है।

```csharp
public void RotateAt(float angle, PointF point, MatrixOrder order)
```

| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| angle | Single | घूर्णन का कोण, डिग्री में। |
| बिंदु | PointF | एक PointF जो घूर्णन के केंद्र को दर्शाता है। |
| order | MatrixOrder | एक MatrixOrder जो क्रम (append या prepend) निर्दिष्ट करता है जिसमें घूर्णन लागू होता है। |

### संबंधित देखें

* struct [PointF](../../../aspose.drawing/pointf/)
* enum [MatrixOrder](../../matrixorder/)
* class [Matrix](../)
* namespace [Aspose.Drawing.Drawing2D](../../matrix/)
* assembly [Aspose.Drawing.Common](../../../)


