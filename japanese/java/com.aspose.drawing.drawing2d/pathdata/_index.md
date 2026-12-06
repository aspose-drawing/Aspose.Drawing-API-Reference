---
title: "PathData"
second_title: "Aspose.Drawing for Java API リファレンス"
description: "オブジェクトを構成するグラフィカルデータを含みます。"
type: docs
weight: 35
url: /ja/java/com.aspose.drawing.drawing2d/pathdata/
---
**Inheritance:**
java.lang.Object
```
public final class PathData
```

[GraphicsPath](../../com.aspose.drawing.drawing2d/graphicspath) オブジェクトを構成するグラフィカルデータを含みます。このクラスは継承できません。
## コンストラクタ

| コンストラクタ | 説明 |
| --- | --- |
| [PathData()](#PathData--) |  |
## メソッド

| メソッド | 説明 |
| --- | --- |
| [getPoints()](#getPoints--) | [PointF](../../com.aspose.drawing/pointf) 構造体の配列を取得し、パスが構成される点を表します。 |
| [setPoints(PointF[] value)](#setPoints-com.aspose.drawing.PointF---) | [PointF](../../com.aspose.drawing/pointf) 構造体の配列を設定し、パスが構成される点を表します。 |
| [getTypes()](#getTypes--) | パス内の対応する点のタイプを取得します。 |
| [setTypes(byte[] value)](#setTypes-byte---) | パス内の対応する点のタイプを設定します。 |
### PathData() {#PathData--}
```
public PathData()
```


### getPoints() {#getPoints--}
```
public PointF[] getPoints()
```


[PointF](../../com.aspose.drawing/pointf) 構造体の配列を取得し、パスが構成される点を表します。

値: パスが構成される点を表す [PointF](../../com.aspose.drawing/pointf) オブジェクトの配列です。

**Returns:**
com.aspose.drawing.PointF[] - パスが構成される点を表す [PointF](../../com.aspose.drawing/pointf) 構造体の配列です。
### setPoints(PointF[] value) {#setPoints-com.aspose.drawing.PointF---}
```
public void setPoints(PointF[] value)
```


[PointF](../../com.aspose.drawing/pointf) 構造体の配列を設定し、パスが構成される点を表します。

値: パスが構成される点を表す [PointF](../../com.aspose.drawing/pointf) オブジェクトの配列です。

**Parameters:**
| パラメーター | 型 | 説明 |
| --- | --- | --- |
| value | [PointF\[\]](../../com.aspose.drawing/pointf) | パスが構成される点を表す [PointF](../../com.aspose.drawing/pointf) 構造体の配列です。 |

### getTypes() {#getTypes--}
```
public byte[] getTypes()
```


パス内の対応する点のタイプを取得します。

値: パス内の対応する点のタイプを指定するバイト配列です。

**Returns:**
byte[] - パス内の対応する点のタイプです。
### setTypes(byte[] value) {#setTypes-byte---}
```
public void setTypes(byte[] value)
```


パス内の対応する点のタイプを設定します。

値: パス内の対応する点のタイプを指定するバイト配列です。

**Parameters:**
| パラメーター | 型 | 説明 |
| --- | --- | --- |
| value | byte[] | パス内の対応するポイントのタイプ。 |

