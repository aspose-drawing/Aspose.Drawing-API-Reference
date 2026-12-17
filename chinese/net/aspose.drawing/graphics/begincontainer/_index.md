---
title: "Graphics.BeginContainer"
second_title: "Aspose.Drawing 适用于 .NET API 参考"
description: "Graphics 方法。保存当前 Graphics 状态的图形容器，并打开和使用一个新的图形容器。"
type: docs
weight: 220
url: /zh/net/aspose.drawing/graphics/begincontainer/
---
## BeginContainer() {#begincontainer}

保存一个包含此 Graphics 当前状态的图形容器，并打开并使用一个新的图形容器。

```csharp
public GraphicsContainer BeginContainer()
```

### 返回值

此方法返回一个 GraphicsContainer，表示调用时此 Graphics 的状态。

### 另请参阅

* class [GraphicsContainer](../../../aspose.drawing.drawing2d/graphicscontainer/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## BeginContainer(Rectangle, Rectangle, GraphicsUnit) {#begincontainer_1}

保存一个包含此 Graphics 当前状态的图形容器，并打开并使用一个带有指定比例变换的新图形容器。

```csharp
public GraphicsContainer BeginContainer(Rectangle dstrect, Rectangle srcrect, GraphicsUnit unit)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| dstrect | Rectangle | Rectangle 结构，与 srcrect 参数一起指定容器的缩放变换。 |
| srcrect | Rectangle | Rectangle 结构体与 dstrect 参数一起指定容器的缩放变换。 |
| unit | GraphicsUnit | GraphicsUnit 枚举的成员，指定容器的度量单位。 |

### 返回值

此方法返回一个 GraphicsContainer，表示调用时此 Graphics 的状态。

### 另请参阅

* class [GraphicsContainer](../../../aspose.drawing.drawing2d/graphicscontainer/)
* struct [Rectangle](../../rectangle/)
* enum [GraphicsUnit](../../graphicsunit/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## BeginContainer(RectangleF, RectangleF, GraphicsUnit) {#begincontainer_2}

保存一个包含此 Graphics 当前状态的图形容器，并打开并使用一个带有指定比例变换的新图形容器。

```csharp
public GraphicsContainer BeginContainer(RectangleF dstrect, RectangleF srcrect, GraphicsUnit unit)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| dstrect | RectangleF | RectangleF 结构体与 srcrect 参数一起指定容器的缩放变换。 |
| srcrect | RectangleF | RectangleF 结构体与 dstrect 参数一起指定容器的缩放变换。 |
| unit | GraphicsUnit | GraphicsUnit 枚举的成员，指定容器的度量单位。 |

### 返回值

此方法返回一个 GraphicsContainer，表示调用时此 Graphics 的状态。

### 另请参阅

* class [GraphicsContainer](../../../aspose.drawing.drawing2d/graphicscontainer/)
* struct [RectangleF](../../rectanglef/)
* enum [GraphicsUnit](../../graphicsunit/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)


