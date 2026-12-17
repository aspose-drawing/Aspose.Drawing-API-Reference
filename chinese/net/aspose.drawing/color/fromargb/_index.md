---
title: "Color.FromArgb"
second_title: "Aspose.Drawing 适用于 .NET API 参考"
description: "Color 方法。根据 32 位 ARGB 值创建 Color 结构"
type: docs
weight: 1430
url: /zh/net/aspose.drawing/color/fromargb/
---
## FromArgb(int) {#fromargb}

从 32 位 ARGB 值创建 Color 结构。

```csharp
public static Color FromArgb(int argb)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| argb | Int32 | 指定 32 位 ARGB 值的值。 |

### 返回值

此方法创建的 Color 结构。

### 另请参阅

* struct [Color](../)
* namespace [Aspose.Drawing](../../color/)
* assembly [Aspose.Drawing.Common](../../../)

---

## FromArgb(int, Color) {#fromargb_1}

从指定的 Color 结构创建 Color 结构，但使用新的指定 alpha 值。虽然此方法允许传入 32 位值作为 alpha 值，但该值限制为 8 位。

```csharp
public static Color FromArgb(int alpha, Color baseColor)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| alpha | Int32 | 新颜色的 alpha 值。有效值范围为 0 到 255。 |
| baseColor | Color | 用于创建新颜色的基色。 |

### 返回值

此方法创建的 Color。

### 另请参阅

* struct [Color](../)
* namespace [Aspose.Drawing](../../color/)
* assembly [Aspose.Drawing.Common](../../../)

---

## FromArgb(int, int, int) {#fromargb_2}

从指定的 8 位颜色值（红、绿、蓝）创建 Color 结构。alpha 值隐式为 255（完全不透明）。虽然此方法允许为每个颜色分量传入 32 位值，但每个分量的值限制为 8 位。

```csharp
public static Color FromArgb(int red, int green, int blue)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| red | Int32 | 新颜色的红色分量值。有效值范围为 0 到 255。 |
| green | Int32 | 新颜色的绿色分量值。有效值范围为 0 到 255。 |
| blue | Int32 | 新颜色的蓝色分量值。有效值范围为 0 到 255。 |

### 返回值

此方法创建的 Color。

### 另请参阅

* struct [Color](../)
* namespace [Aspose.Drawing](../../color/)
* assembly [Aspose.Drawing.Common](../../../)

---

## FromArgb(int, int, int, int) {#fromargb_3}

从四个 ARGB 分量（alpha、red、green、blue）值创建 Color 结构。虽然此方法允许为每个分量传入 32 位值，但每个分量的值限制为 8 位。

```csharp
public static Color FromArgb(int alpha, int red, int green, int blue)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| alpha | Int32 | alpha 分量。有效值范围为 0 到 255。 |
| red | Int32 | 红色分量。有效值范围为 0 到 255。 |
| green | Int32 | 绿色分量。有效值范围为 0 到 255。 |
| blue | Int32 | 蓝色分量。有效值范围为 0 到 255。 |

### 返回值

此方法创建的 Color。

### 另请参阅

* struct [Color](../)
* namespace [Aspose.Drawing](../../color/)
* assembly [Aspose.Drawing.Common](../../../)


