---
title: "BitmapData"
second_title: "Aspose.Drawing für Java API-Referenz"
description: "Gibt die Attribute eines Bitmap-Bildes an."
type: docs
weight: 10
url: /de/java/com.aspose.drawing.imaging/bitmapdata/
---
**Inheritance:**
java.lang.Object
```
public final class BitmapData
```

Gibt die Attribute eines Bitmap-Bildes an. Die Klasse [BitmapData](../../com.aspose.drawing.imaging/bitmapdata) wird von den Methoden `E:Bitmap.LockBits` und `M:Bitmap.UnlockBits(BitmapData)` der Klasse [Bitmap](../../com.aspose.drawing/bitmap) verwendet. Nicht vererbbar.
## Konstruktoren

| Konstruktor | Beschreibung |
| --- | --- |
| [BitmapData()](#BitmapData--) |  |
## Methoden

| Methode | Beschreibung |
| --- | --- |
| [getWidth()](#getWidth--) | Liest die Pixelbreite des [Bitmap](../../com.aspose.drawing/bitmap) Objekts. |
| [setWidth(int value)](#setWidth-int-) | Setzt die Pixelbreite des [Bitmap](../../com.aspose.drawing/bitmap) Objekts. |
| [getHeight()](#getHeight--) | Liest die Pixelhöhe des [Bitmap](../../com.aspose.drawing/bitmap) Objekts. |
| [setHeight(int value)](#setHeight-int-) | Setzt die Pixelhöhe des [Bitmap](../../com.aspose.drawing/bitmap) Objekts. |
| [getStride()](#getStride--) | Liest die Stride-Breite (auch Scan-Breite genannt) des [Bitmap](../../com.aspose.drawing/bitmap) Objekts. |
| [setStride(int value)](#setStride-int-) | Setzt die Stride-Breite (auch Scan-Breite genannt) des [Bitmap](../../com.aspose.drawing/bitmap) Objekts. |
| [getPixelFormat()](#getPixelFormat--) | Liest das Format der Pixelinformationen im [Bitmap](../../com.aspose.drawing/bitmap) Objekt, das dieses [BitmapData](../../com.aspose.drawing.imaging/bitmapdata) Objekt zurückgibt. |
| [setPixelFormat(int value)](#setPixelFormat-int-) | Setzt das Format der Pixelinformationen im [Bitmap](../../com.aspose.drawing/bitmap) Objekt, das dieses [BitmapData](../../com.aspose.drawing.imaging/bitmapdata) Objekt zurückgibt. |
| [getScan0()](#getScan0--) | Liest die Adresse der ersten Pixeldaten im Bitmap. |
| [setScan0(int[] value)](#setScan0-int---) | Setzt die Adresse der ersten Pixeldaten im Bitmap. |
### BitmapData() {#BitmapData--}
```
public BitmapData()
```


### getWidth() {#getWidth--}
```
public int getWidth()
```


Liest die Pixelbreite des [Bitmap](../../com.aspose.drawing/bitmap) Objekts. Dies kann auch als die Anzahl der Pixel in einer Scanzeile verstanden werden.

**Returns:**
int - Die Pixelbreite des [Bitmap](../../com.aspose.drawing/bitmap)-Objekts.
### setWidth(int value) {#setWidth-int-}
```
public void setWidth(int value)
```


Setzt die Pixelbreite des [Bitmap](../../com.aspose.drawing/bitmap)-Objekts. Dies kann auch als die Anzahl der Pixel in einer Scanzeile betrachtet werden.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| value | int | die Pixelbreite des [Bitmap](../../com.aspose.drawing/bitmap)-Objekts. |

### getHeight() {#getHeight--}
```
public int getHeight()
```


Liefert die Pixelhöhe des [Bitmap](../../com.aspose.drawing/bitmap)-Objekts. Wird auch manchmal als die Anzahl der Scanzeilen bezeichnet.

**Returns:**
int - Die Pixelhöhe des [Bitmap](../../com.aspose.drawing/bitmap)-Objekts.
### setHeight(int value) {#setHeight-int-}
```
public void setHeight(int value)
```


Setzt die Pixelhöhe des [Bitmap](../../com.aspose.drawing/bitmap)-Objekts. Wird auch manchmal als die Anzahl der Scanzeilen bezeichnet.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| value | int | die Pixelhöhe des [Bitmap](../../com.aspose.drawing/bitmap)-Objekts. |

### getStride() {#getStride--}
```
public int getStride()
```


Liest die Stride-Breite (auch Scan-Breite genannt) des [Bitmap](../../com.aspose.drawing/bitmap) Objekts.

**Returns:**
int - Die Stride-Breite, in Bytes, des [Bitmap](../../com.aspose.drawing/bitmap)-Objekts.
### setStride(int value) {#setStride-int-}
```
public void setStride(int value)
```


Setzt die Stride-Breite (auch Scan-Breite genannt) des [Bitmap](../../com.aspose.drawing/bitmap) Objekts.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| value | int | die Stride-Breite (auch Scanbreite genannt) des [Bitmap](../../com.aspose.drawing/bitmap)-Objekts. |

### getPixelFormat() {#getPixelFormat--}
```
public int getPixelFormat()
```


Liest das Format der Pixelinformationen im [Bitmap](../../com.aspose.drawing/bitmap) Objekt, das dieses [BitmapData](../../com.aspose.drawing.imaging/bitmapdata) Objekt zurückgibt.

**Returns:**
int - Ein `PixelFormat`([.getPixelFormat](../../null/\#getPixelFormat)/[.setPixelFormat(int)](../../null/\#setPixelFormat-int-)), das das Format der Pixelinformationen im zugehörigen [Bitmap](../../com.aspose.drawing/bitmap)-Objekt angibt.
### setPixelFormat(int value) {#setPixelFormat-int-}
```
public void setPixelFormat(int value)
```


Setzt das Format der Pixelinformationen im [Bitmap](../../com.aspose.drawing/bitmap) Objekt, das dieses [BitmapData](../../com.aspose.drawing.imaging/bitmapdata) Objekt zurückgibt.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| value | int | das Format der Pixelinformationen im [Bitmap](../../com.aspose.drawing/bitmap)-Objekt, das dieses [BitmapData](../../com.aspose.drawing.imaging/bitmapdata)-Objekt zurückgab. |

### getScan0() {#getScan0--}
```
public int[] getScan0()
```


Liefert die Adresse der ersten Pixeldaten im Bitmap. Dies kann auch als die erste Scanzeile im Bitmap betrachtet werden.

**Returns:**
int[] - Die Adresse der ersten Pixeldaten im Bitmap.
### setScan0(int[] value) {#setScan0-int---}
```
public void setScan0(int[] value)
```


Setzt die Adresse der ersten Pixeldaten im Bitmap. Dies kann auch als die erste Scanzeile im Bitmap betrachtet werden.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| value | int[] | die Adresse der ersten Pixeldaten im Bitmap. |

