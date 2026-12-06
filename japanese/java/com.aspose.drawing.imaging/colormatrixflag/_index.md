---
title: "ColorMatrixFlag"
second_title: "Aspose.Drawing for Java API リファレンス"
description: "カラーとグレースケールの調整設定の影響を受ける画像および色のタイプを指定します。"
type: docs
weight: 15
url: /ja/java/com.aspose.drawing.imaging/colormatrixflag/
---
**Inheritance:**
java.lang.Object, com.aspose.ms.System.ValueType, com.aspose.ms.System.Enum
```
public final class ColorMatrixFlag extends System.Enum
```

[ImageAttributes](../../com.aspose.drawing.imaging/imageattributes) のカラーとグレースケール調整設定の影響を受ける画像および色のタイプを指定します。
## フィールド

| フィールド | 説明 |
| --- | --- |
| [Default](#Default) | グレイシェードを含むすべてのカラー値は、同じカラー調整マトリックスで調整されます。 |
| [SkipGrays](#SkipGrays) | すべての色は調整されますが、グレイシェードは調整されません。 |
| [AltGrays](#AltGrays) | グレイシェードのみが調整されます。 |
### Default {#Default}
```
public static final int Default
```


グレイシェードを含むすべてのカラー値は、同じカラー調整マトリックスで調整されます。

### SkipGrays {#SkipGrays}
```
public static final int SkipGrays
```


すべての色は調整されますが、グレイシェードは調整されません。グレイシェードとは、赤、緑、青の各成分の値が同じである任意の色のことです。

### AltGrays {#AltGrays}
```
public static final int AltGrays
```


グレイシェードのみが調整されます。

