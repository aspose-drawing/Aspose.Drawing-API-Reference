---
title: "Graphics.SetClip"
second_title: "Aspose.Drawing 适用于 .NET API 参考"
description: "Graphics 方法。将此 Graphics 的裁剪区域设置为指定 Graphics 的 Clip 属性。"
type: docs
weight: 710
url: /zh/net/aspose.drawing/graphics/setclip/
---
## SetClip(Graphics) {#setclip_2}

将此 [`Graphics`](../) 的裁剪区域设置为指定 [`Graphics`](../) 的 Clip 属性。

```csharp
public void SetClip(Graphics g)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| g | Graphics | 此 [`Graphics`](../) - 用于获取 Clip 属性。 |

### 另请参阅

* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## SetClip(Graphics, CombineMode) {#setclip_3}

将此 [`Graphics`](../) 的裁剪区域设置为当前裁剪区域与指定 [`Graphics`](../) 的 Clip 属性之间的指定组合操作的结果。

```csharp
public void SetClip(Graphics g, CombineMode combineMode)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| g | Graphics | 指定要合并的裁剪区域的 [`Graphics`](../)。 |
| combineMode | CombineMode | `[`CombineMode`](../../../aspose.drawing.drawing2d/combinemode/)` 枚举的成员，指定要使用的合并操作。 |

### 另请参阅

* enum [CombineMode](../../../aspose.drawing.drawing2d/combinemode/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## SetClip(Rectangle) {#setclip_4}

将此 [`Graphics`](../) 的裁剪区域设置为当前裁剪区域与由 [`Rectangle`](../../rectangle/) 结构指定的矩形进行指定操作的结果。

```csharp
public void SetClip(Rectangle rect)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| rect | Rectangle | 要合并的 [`Rectangle`](../../rectangle/) 结构。 |

### 另请参阅

* struct [Rectangle](../../rectangle/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## SetClip(Rectangle, CombineMode) {#setclip_5}

将此 [`Graphics`](../) 的裁剪区域设置为当前裁剪区域与由 [`Rectangle`](../../rectangle/) 结构指定的矩形进行指定操作的结果。

```csharp
public void SetClip(Rectangle rect, CombineMode combineMode)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| rect | Rectangle | 要合并的 [`Rectangle`](../../rectangle/) 结构。 |
| combineMode | CombineMode | `[`CombineMode`](../../../aspose.drawing.drawing2d/combinemode/)` 枚举的成员，指定要使用的合并操作。 |

### 另请参阅

* struct [Rectangle](../../rectangle/)
* enum [CombineMode](../../../aspose.drawing.drawing2d/combinemode/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## SetClip(RectangleF) {#setclip_6}

将此 [`Graphics`](../) 的裁剪区域设置为当前裁剪区域与由 [`RectangleF`](../../rectanglef/) 结构指定的矩形进行指定操作的结果。

```csharp
public void SetClip(RectangleF rect)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| rect | RectangleF | 要合并的 [`RectangleF`](../../rectanglef/) 结构。 |

### 另请参阅

* struct [RectangleF](../../rectanglef/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## SetClip(RectangleF, CombineMode) {#setclip_7}

将此 [`Graphics`](../) 的裁剪区域设置为当前裁剪区域与由 [`RectangleF`](../../rectanglef/) 结构指定的矩形进行指定操作的结果。

```csharp
public void SetClip(RectangleF rect, CombineMode combineMode)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| rect | RectangleF | 要合并的 [`Rectangle`](../../rectangle/) 结构。 |
| combineMode | CombineMode | 组合模式。 |

### 另请参阅

* struct [RectangleF](../../rectanglef/)
* enum [CombineMode](../../../aspose.drawing.drawing2d/combinemode/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## SetClip(GraphicsPath) {#setclip}

将此 [`Graphics`](../) 的剪裁区域设置为指定的 [`GraphicsPath`](../../../aspose.drawing.drawing2d/graphicspath/)。

```csharp
public void SetClip(GraphicsPath path)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| path | GraphicsPath | 表示新剪裁区域的 [`GraphicsPath`](../../../aspose.drawing.drawing2d/graphicspath/)。 |

### 另请参阅

* class [GraphicsPath](../../../aspose.drawing.drawing2d/graphicspath/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## SetClip(GraphicsPath, CombineMode) {#setclip_1}

将此 [`Graphics`](../) 的剪裁区域设置为指定操作的结果，该操作将当前剪裁区域与指定的 [`GraphicsPath`](../../../aspose.drawing.drawing2d/graphicspath/) 合并。

```csharp
public void SetClip(GraphicsPath path, CombineMode combineMode)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| path | GraphicsPath | 用于组合的[`GraphicsPath`](../../../aspose.drawing.drawing2d/graphicspath/). |
| combineMode | CombineMode | 枚举[`CombineMode`](../../../aspose.drawing.drawing2d/combinemode/)的成员，用于指定要使用的组合操作。 |

### 另请参阅

* class [GraphicsPath](../../../aspose.drawing.drawing2d/graphicspath/)
* enum [CombineMode](../../../aspose.drawing.drawing2d/combinemode/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## SetClip(Region, CombineMode) {#setclip_8}

将此 Graphics 的裁剪区域设置为指定操作的结果，该操作将当前裁剪区域与指定的 Region 组合。

```csharp
public void SetClip(Region region, CombineMode combineMode)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| region | Region | 要合并的区域。 |
| combineMode | CombineMode | CombineMode 枚举中的成员，指定要使用的合并操作。 |

### 另请参阅

* class [Region](../../region/)
* enum [CombineMode](../../../aspose.drawing.drawing2d/combinemode/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)


