---
title: "类 TextureBrush"
second_title: "Aspose.Drawing 适用于 .NET API 参考"
description: "Aspose.Drawing.TextureBrush 类。TextureBrush 类的每个属性都是使用图像填充形状内部的 Brush 对象。此类不可被继承。"
type: docs
weight: 1210
url: /zh/net/aspose.drawing/texturebrush/
---
## TextureBrush class

TextureBrush 类的每个属性都是一个使用图像填充形状内部的 Brush 对象。此类不可被继承。

```csharp
public sealed class TextureBrush : Brush
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [TextureBrush](texturebrush/#constructor)(Image) | 初始化使用指定图像的 `TextureBrush` 类的新实例。 |
| [TextureBrush](texturebrush/#constructor_3)(Image, RectangleF) | 初始化使用指定图像和边界矩形的 `TextureBrush` 类的新实例。 |
| [TextureBrush](texturebrush/#constructor_1)(Image, WrapMode) | 初始化使用指定图像和包装模式的 `TextureBrush` 类的新实例。 |
| [TextureBrush](texturebrush/#constructor_4)(Image, RectangleF, ImageAttributes) | 初始化使用指定图像、边界矩形和图像属性的 `TextureBrush` 类的新实例。 |
| [TextureBrush](texturebrush/#constructor_2)(Image, WrapMode, RectangleF) | 初始化使用指定图像、包装模式和边界矩形的 `TextureBrush` 类的新实例。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [Image](../../aspose.drawing/texturebrush/image/) { get; } | 获取与此 TextureBrush 对象关联的 Image 对象。 |
| [Transform](../../aspose.drawing/texturebrush/transform/) { get; set; } | 获取或设置定义与此 TextureBrush 对象关联的图像的局部几何变换的 Matrix 对象的副本。 |
| [WrapMode](../../aspose.drawing/texturebrush/wrapmode/) { get; set; } | 获取或设置指示此 TextureBrush 对象包装模式的 WrapMode 枚举。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| override [Clone](../../aspose.drawing/texturebrush/clone/)() | 创建此 TextureBrush 对象的精确副本。 |
| [Dispose](../../aspose.drawing/brush/dispose/)() | 释放此 Brush 对象使用的所有资源。 |
| [MultiplyTransform](../../aspose.drawing/texturebrush/multiplytransform/#multiplytransform)(Matrix) | 通过在前面添加指定的 Matrix 对象，将表示此 TextureBrush 对象局部几何变换的 Matrix 对象乘以指定的 Matrix 对象。 |
| [MultiplyTransform](../../aspose.drawing/texturebrush/multiplytransform/#multiplytransform_1)(Matrix, MatrixOrder) | 按照指定顺序，将表示此 TextureBrush 对象局部几何变换的 Matrix 对象乘以指定的 Matrix 对象。 |
| [ResetTransform](../../aspose.drawing/texturebrush/resettransform/)() | 将此 TextureBrush 对象的 Transform 属性重置为单位矩阵。 |
| [RotateTransform](../../aspose.drawing/texturebrush/rotatetransform/#rotatetransform)(float) | 按指定的量旋转此 TextureBrush 对象的局部几何变换。此方法将在变换之前添加旋转。 |
| [RotateTransform](../../aspose.drawing/texturebrush/rotatetransform/#rotatetransform_1)(float, MatrixOrder) | 按指定的量并按指定的顺序旋转此 TextureBrush 对象的局部几何变换。 |
| [ScaleTransform](../../aspose.drawing/texturebrush/scaletransform/#scaletransform)(float, float) | 按指定的量缩放此 TextureBrush 对象的局部几何变换。此方法将在变换之前添加缩放矩阵。 |
| [ScaleTransform](../../aspose.drawing/texturebrush/scaletransform/#scaletransform_1)(float, float, MatrixOrder) | 按指定的量并按指定的顺序缩放此 TextureBrush 对象的局部几何变换。 |
| [TranslateTransform](../../aspose.drawing/texturebrush/translatetransform/#translatetransform)(float, float) | 按指定的尺寸平移此 TextureBrush 对象的局部几何变换。此方法将在变换之前添加平移。 |
| [TranslateTransform](../../aspose.drawing/texturebrush/translatetransform/#translatetransform_1)(float, float, MatrixOrder) | 按指定的尺寸并按指定的顺序平移此 TextureBrush 对象的局部几何变换。 |

### 另请参阅

* class [Brush](../brush/)
* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


