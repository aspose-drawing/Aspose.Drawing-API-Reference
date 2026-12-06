---
title: "PixelFormat"
second_title: "Aspose.Drawing for Java API リファレンス"
description: "画像内の各ピクセルのカラー データの形式を指定します。"
type: docs
weight: 34
url: /ja/java/com.aspose.drawing.imaging/pixelformat/
---
**Inheritance:**
java.lang.Object, com.aspose.ms.System.ValueType, com.aspose.ms.System.Enum
```
public final class PixelFormat extends System.Enum
```

画像内の各ピクセルのカラー データの形式を指定します。
## フィールド

| フィールド | 説明 |
| --- | --- |
| [Indexed](#Indexed) | ピクセルデータはカラーインデックス値を含んでおり、これは個々のカラー値ではなくシステムのカラーテーブル内の色へのインデックスであることを意味します。 |
| [Gdi](#Gdi) | ピクセルデータは GDI カラーを含んでいます。 |
| [Alpha](#Alpha) | ピクセルデータは事前乗算されていないアルファ値を含んでいます。 |
| [PAlpha](#PAlpha) | ピクセルフォーマットは事前乗算されたアルファ値を含んでいます。 |
| [Extended](#Extended) | 予約された値です。 |
| [Canonical](#Canonical) | 1 ピクセルあたり 32 ビットのデフォルトピクセルフォーマットです。 |
| [Undefined](#Undefined) | ピクセル形式は未定義です。 |
| [DontCare](#DontCare) | ピクセル形式が指定されていません。 |
| [Format1bppIndexed](#Format1bppIndexed) | ピクセル形式が 1 ビット/ピクセル で、インデックスカラーを使用することを指定します。 |
| [Format4bppIndexed](#Format4bppIndexed) | 形式が 4 ビット/ピクセル、インデックスカラーであることを指定します。 |
| [Format8bppIndexed](#Format8bppIndexed) | 形式が 8 ビット/ピクセル、インデックスカラーであることを指定します。 |
| [Format16bppGrayScale](#Format16bppGrayScale) | ピクセル形式は 16 ビット/ピクセルです。 |
| [Format16bppRgb555](#Format16bppRgb555) | 形式が 16 ビット/ピクセルで、赤、緑、青の各コンポーネントに 5 ビットずつ使用されることを指定します。 |
| [Format16bppRgb565](#Format16bppRgb565) | 形式が 16 ビット/ピクセルで、赤コンポーネントに 5 ビット、緑コンポーネントに 6 ビット、青コンポーネントに 5 ビット使用されることを指定します。 |
| [Format16bppArgb1555](#Format16bppArgb1555) | ピクセル形式は 16 ビット/ピクセルです。 |
| [Format24bppRgb](#Format24bppRgb) | 形式が 24 ビット/ピクセルで、赤、緑、青の各コンポーネントに 8 ビットずつ使用されることを指定します。 |
| [Format32bppRgb](#Format32bppRgb) | 形式が 32 ビット/ピクセルで、赤、緑、青の各コンポーネントに 8 ビットずつ使用されることを指定します。 |
| [Format32bppArgb](#Format32bppArgb) | 形式が 32 ビット/ピクセルで、アルファ、赤、緑、青の各コンポーネントに 8 ビットずつ使用されることを指定します。 |
| [Format32bppPArgb](#Format32bppPArgb) | 形式が 32 ビット/ピクセルで、アルファ、赤、緑、青の各コンポーネントに 8 ビットずつ使用されることを指定します。 |
| [Format48bppRgb](#Format48bppRgb) | 形式が 48 ビット/ピクセルで、赤、緑、青の各コンポーネントに 16 ビットずつ使用されることを指定します。 |
| [Format64bppArgb](#Format64bppArgb) | 形式が 64 ビット/ピクセルで、アルファ、赤、緑、青の各コンポーネントに 16 ビットずつ使用されることを指定します。 |
| [Format64bppPArgb](#Format64bppPArgb) | 形式が 64 ビット/ピクセルで、アルファ、赤、緑、青の各コンポーネントに 16 ビットずつ使用されることを指定します。 |
| [Max](#Max) | この列挙体の最大値です。 |
### Indexed {#Indexed}
```
public static final int Indexed
```


ピクセルデータはカラーインデックス値を含んでおり、これは個々のカラー値ではなくシステムのカラーテーブル内の色へのインデックスであることを意味します。

### Gdi {#Gdi}
```
public static final int Gdi
```


ピクセルデータは GDI カラーを含んでいます。

### Alpha {#Alpha}
```
public static final int Alpha
```


ピクセルデータは事前乗算されていないアルファ値を含んでいます。

### PAlpha {#PAlpha}
```
public static final int PAlpha
```


ピクセルフォーマットは事前乗算されたアルファ値を含んでいます。

### Extended {#Extended}
```
public static final int Extended
```


予約された値です。

### Canonical {#Canonical}
```
public static final int Canonical
```


デフォルトのピクセル形式は 32 ビット/ピクセルです。この形式は 24 ビットの色深度と 8 ビットのアルファチャンネルを指定します。

### Undefined {#Undefined}
```
public static final int Undefined
```


ピクセル形式は未定義です。

### DontCare {#DontCare}
```
public static final int DontCare
```


ピクセル形式が指定されていません。

### Format1bppIndexed {#Format1bppIndexed}
```
public static final int Format1bppIndexed
```


ピクセル形式が 1 ビット/ピクセルで、インデックスカラーを使用することを指定します。そのため、カラーテーブルには 2 色が含まれます。

### Format4bppIndexed {#Format4bppIndexed}
```
public static final int Format4bppIndexed
```


形式が 4 ビット/ピクセル、インデックスカラーであることを指定します。

### Format8bppIndexed {#Format8bppIndexed}
```
public static final int Format8bppIndexed
```


形式が 8 ビット/ピクセル、インデックスカラーであることを指定します。そのため、カラーテーブルには 256 色が含まれます。

### Format16bppGrayScale {#Format16bppGrayScale}
```
public static final int Format16bppGrayScale
```


ピクセル形式は 16 ビット/ピクセルです。カラー情報は 65,536 段階のグレイを指定します。

### Format16bppRgb555 {#Format16bppRgb555}
```
public static final int Format16bppRgb555
```


形式が 16 ビット/ピクセルで、赤、緑、青の各コンポーネントに 5 ビットずつ使用され、残りのビットは使用されません。

### Format16bppRgb565 {#Format16bppRgb565}
```
public static final int Format16bppRgb565
```


形式が 16 ビット/ピクセルで、赤コンポーネントに 5 ビット、緑コンポーネントに 6 ビット、青コンポーネントに 5 ビット使用されることを指定します。

### Format16bppArgb1555 {#Format16bppArgb1555}
```
public static final int Format16bppArgb1555
```


ピクセル形式は 16 ビット/ピクセルです。カラー情報は 32,768 色階調を指定し、そのうち赤が 5 ビット、緑が 5 ビット、青が 5 ビット、アルファが 1 ビットです。

### Format24bppRgb {#Format24bppRgb}
```
public static final int Format24bppRgb
```


形式が 24 ビット/ピクセルで、赤、緑、青の各コンポーネントに 8 ビットずつ使用されることを指定します。

### Format32bppRgb {#Format32bppRgb}
```
public static final int Format32bppRgb
```


形式が 32 ビット/ピクセルで、赤、緑、青の各コンポーネントに 8 ビットずつ使用され、残りの 8 ビットは使用されません。

### Format32bppArgb {#Format32bppArgb}
```
public static final int Format32bppArgb
```


形式が 32 ビット/ピクセルで、アルファ、赤、緑、青の各コンポーネントに 8 ビットずつ使用されることを指定します。

### Format32bppPArgb {#Format32bppPArgb}
```
public static final int Format32bppPArgb
```


形式が 32 ビット/ピクセルで、アルファ、赤、緑、青の各コンポーネントに 8 ビットずつ使用されます。赤、緑、青のコンポーネントはアルファコンポーネントに従って事前乗算されています。

### Format48bppRgb {#Format48bppRgb}
```
public static final int Format48bppRgb
```


形式が 48 ビット/ピクセルで、赤、緑、青の各コンポーネントに 16 ビットずつ使用されることを指定します。

### Format64bppArgb {#Format64bppArgb}
```
public static final int Format64bppArgb
```


形式が 64 ビット/ピクセルで、アルファ、赤、緑、青の各コンポーネントに 16 ビットずつ使用されることを指定します。

### Format64bppPArgb {#Format64bppPArgb}
```
public static final int Format64bppPArgb
```


形式が 64 ビット/ピクセルで、アルファ、赤、緑、青の各コンポーネントに 16 ビットずつ使用されます。赤、緑、青のコンポーネントはアルファコンポーネントに従って事前乗算されています。

### Max {#Max}
```
public static final int Max
```


この列挙体の最大値です。

