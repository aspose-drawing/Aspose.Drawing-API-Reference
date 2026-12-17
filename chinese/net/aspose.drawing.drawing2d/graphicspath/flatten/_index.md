---
title: "GraphicsPath.Flatten"
second_title: "Aspose.Drawing 适用于 .NET API 参考"
description: "GraphicsPath 方法。将此路径中的每条曲线转换为一系列相连的线段"
type: docs
weight: 250
url: /zh/net/aspose.drawing.drawing2d/graphicspath/flatten/
---
## Flatten() {#flatten}

将此路径中的每条曲线转换为一系列相连的线段。

```csharp
public void Flatten()
```

### 另请参阅

* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Flatten(Matrix) {#flatten_1}

应用指定的变换，然后将此 GraphicsPath 中的每条曲线转换。

```csharp
public void Flatten(Matrix matrix)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| matrix | Matrix | 在扁平化之前用于变换此 GraphicsPath 的 Matrix。 |

### 另请参阅

* class [Matrix](../../matrix/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Flatten(Matrix, float) {#flatten_2}

将此 GraphicsPath 中的每条曲线转换为一系列相连的线段。

```csharp
public void Flatten(Matrix matrix, float flatness)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| matrix | Matrix | 在扁平化之前用于变换此 GraphicsPath 的 Matrix。 |
| 平滑度 | Single | 指定曲线与其扁平化近似之间允许的最大误差。默认值为 0.25。降低平整度值会增加近似中的线段数量。 |

### 另请参阅

* class [Matrix](../../matrix/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)


