---
title: "ImageCodecInfo"
second_title: "Aspose.Drawing für Java API-Referenz"
description: "Die Klasse stellt die erforderlichen Speicher­mitglieder und Methoden bereit, um alle relevanten Informationen über die installierten Bild‑Encoder und -Decoder, sogenannte Codecs, abzurufen."
type: docs
weight: 25
url: /de/java/com.aspose.drawing.imaging/imagecodecinfo/
---
**Inheritance:**
java.lang.Object
```
public final class ImageCodecInfo
```

Die [ImageCodecInfo](../../com.aspose.drawing.imaging/imagecodecinfo)-Klasse stellt die erforderlichen Speicher­mitglieder und Methoden bereit, um alle relevanten Informationen über die installierten Bild‑Encoder und -Decoder (genannt Codecs) abzurufen. Nicht vererbbar.
## Konstruktoren

| Konstruktor | Beschreibung |
| --- | --- |
| [ImageCodecInfo()](#ImageCodecInfo--) | Initialisiert eine neue Instanz der [ImageCodecInfo](../../com.aspose.drawing.imaging/imagecodecinfo)-Klasse. |
| [ImageCodecInfo(UUID clsid, String codecName, String filenameExtension, String formatDescription, UUID formatID, String mimeType, int version)](#ImageCodecInfo-java.util.UUID-java.lang.String-java.lang.String-java.lang.String-java.util.UUID-java.lang.String-int-) |  |
## Methoden

| Methode | Beschreibung |
| --- | --- |
| [getClsid()](#getClsid--) | Ruft eine java.util.UUID‑Struktur ab, die eine GUID enthält, die einen bestimmten Codec identifiziert. |
| [setClsid(UUID value)](#setClsid-java.util.UUID-) | Legt eine java.util.UUID‑Struktur fest, die eine GUID enthält, die einen bestimmten Codec identifiziert. |
| [getFormatID()](#getFormatID--) | Ruft eine java.util.UUID‑Struktur ab, die eine GUID enthält, die das Format des Codecs identifiziert. |
| [setFormatID(UUID value)](#setFormatID-java.util.UUID-) | Legt eine java.util.UUID‑Struktur fest, die eine GUID enthält, die das Format des Codecs identifiziert. |
| [getCodecName()](#getCodecName--) | Ruft ab oder legt eine Zeichenkette fest, die den Namen des Codecs enthält. |
| [setCodecName(String value)](#setCodecName-java.lang.String-) | Ruft ab oder legt eine Zeichenkette fest, die den Namen des Codecs enthält. |
| [getFormatDescription()](#getFormatDescription--) | Ruft ab oder legt eine Zeichenkette fest, die das Dateiformat des Codecs beschreibt. |
| [setFormatDescription(String value)](#setFormatDescription-java.lang.String-) | Ruft ab oder legt eine Zeichenkette fest, die das Dateiformat des Codecs beschreibt. |
| [getFilenameExtension()](#getFilenameExtension--) | Ruft ab oder legt eine Zeichenkette fest, die die Dateierweiterung(en) enthält, die im Codec verwendet werden. |
| [setFilenameExtension(String value)](#setFilenameExtension-java.lang.String-) | Ruft ab oder legt eine Zeichenkette fest, die die Dateierweiterung(en) enthält, die im Codec verwendet werden. |
| [getMimeType()](#getMimeType--) | Ruft ab oder legt eine Zeichenkette fest, die den Multipurpose Internet Mail Extensions (MIME)-Typ des Codecs enthält. |
| [setMimeType(String value)](#setMimeType-java.lang.String-) | Ruft ab oder legt eine Zeichenkette fest, die den Multipurpose Internet Mail Extensions (MIME)-Typ des Codecs enthält. |
| [getVersion()](#getVersion--) | Ruft ab oder legt die Versionsnummer des Codecs fest. |
| [setVersion(int value)](#setVersion-int-) | Ruft ab oder legt die Versionsnummer des Codecs fest. |
| [getSignaturePatterns()](#getSignaturePatterns--) | Ruft ab oder legt ein zweidimensionales Byte‑Array fest, das die Signatur des Codecs darstellt. |
| [setSignaturePatterns(byte[][] value)](#setSignaturePatterns-byte-----) | Ruft ab oder legt ein zweidimensionales Byte‑Array fest, das die Signatur des Codecs darstellt. |
| [getSignatureMasks()](#getSignatureMasks--) | Ruft ab oder legt ein zweidimensionales Byte‑Array fest, das als Filter verwendet werden kann. |
| [setSignatureMasks(byte[][] value)](#setSignatureMasks-byte-----) | Ruft ab oder legt ein zweidimensionales Byte‑Array fest, das als Filter verwendet werden kann. |
| [getImageDecoders()](#getImageDecoders--) | Gibt ein Array von [ImageCodecInfo](../../com.aspose.drawing.imaging/imagecodecinfo)-Objekten zurück, die Informationen über die in GDI+ integrierten Bild‑Decoder enthalten. |
| [getImageEncoders()](#getImageEncoders--) | Gibt ein Array von [ImageCodecInfo](../../com.aspose.drawing.imaging/imagecodecinfo)-Objekten zurück, die Informationen über die in GDI+ integrierten Bild‑Encoder enthalten. |
### ImageCodecInfo() {#ImageCodecInfo--}
```
public ImageCodecInfo()
```


Initialisiert eine neue Instanz der [ImageCodecInfo](../../com.aspose.drawing.imaging/imagecodecinfo)-Klasse.

### ImageCodecInfo(UUID clsid, String codecName, String filenameExtension, String formatDescription, UUID formatID, String mimeType, int version) {#ImageCodecInfo-java.util.UUID-java.lang.String-java.lang.String-java.lang.String-java.util.UUID-java.lang.String-int-}
```
public ImageCodecInfo(UUID clsid, String codecName, String filenameExtension, String formatDescription, UUID formatID, String mimeType, int version)
```


**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| clsid | java.util.UUID |  |
| codecName | java.lang.String |  |
| filenameExtension | java.lang.String |  |
| formatDescription | java.lang.String |  |
| formatID | java.util.UUID |  |
| mimeType | java.lang.String |  |
| version | int |  |

### getClsid() {#getClsid--}
```
public UUID getClsid()
```


Ruft eine java.util.UUID‑Struktur ab, die eine GUID enthält, die einen bestimmten Codec identifiziert.

**Returns:**
java.util.UUID – ein java.util.UUID
### setClsid(UUID value) {#setClsid-java.util.UUID-}
```
public void setClsid(UUID value)
```


Legt eine java.util.UUID‑Struktur fest, die eine GUID enthält, die einen bestimmten Codec identifiziert.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| value | java.util.UUID | ein java.util.UUID |

### getFormatID() {#getFormatID--}
```
public UUID getFormatID()
```


Ruft eine java.util.UUID‑Struktur ab, die eine GUID enthält, die das Format des Codecs identifiziert.

**Returns:**
java.util.UUID – ein java.util.UUID
### setFormatID(UUID value) {#setFormatID-java.util.UUID-}
```
public void setFormatID(UUID value)
```


Legt eine java.util.UUID‑Struktur fest, die eine GUID enthält, die das Format des Codecs identifiziert.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| value | java.util.UUID | ein java.util.UUID |

### getCodecName() {#getCodecName--}
```
public String getCodecName()
```


Ruft ab oder legt eine Zeichenkette fest, die den Namen des Codecs enthält.

**Returns:**
java.lang.String
### setCodecName(String value) {#setCodecName-java.lang.String-}
```
public void setCodecName(String value)
```


Ruft ab oder legt eine Zeichenkette fest, die den Namen des Codecs enthält.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| value | java.lang.String |  |

### getFormatDescription() {#getFormatDescription--}
```
public String getFormatDescription()
```


Ruft ab oder legt eine Zeichenkette fest, die das Dateiformat des Codecs beschreibt.

**Returns:**
java.lang.String
### setFormatDescription(String value) {#setFormatDescription-java.lang.String-}
```
public void setFormatDescription(String value)
```


Ruft ab oder legt eine Zeichenkette fest, die das Dateiformat des Codecs beschreibt.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| value | java.lang.String |  |

### getFilenameExtension() {#getFilenameExtension--}
```
public String getFilenameExtension()
```


Liest oder setzt die Zeichenkette, die die Dateinamenerweiterung(en) enthält, die im Codec verwendet werden. Die Erweiterungen sind durch Semikolons getrennt.

**Returns:**
java.lang.String
### setFilenameExtension(String value) {#setFilenameExtension-java.lang.String-}
```
public void setFilenameExtension(String value)
```


Liest oder setzt die Zeichenkette, die die Dateinamenerweiterung(en) enthält, die im Codec verwendet werden. Die Erweiterungen sind durch Semikolons getrennt.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| value | java.lang.String |  |

### getMimeType() {#getMimeType--}
```
public String getMimeType()
```


Ruft ab oder legt eine Zeichenkette fest, die den Multipurpose Internet Mail Extensions (MIME)-Typ des Codecs enthält.

**Returns:**
java.lang.String
### setMimeType(String value) {#setMimeType-java.lang.String-}
```
public void setMimeType(String value)
```


Ruft ab oder legt eine Zeichenkette fest, die den Multipurpose Internet Mail Extensions (MIME)-Typ des Codecs enthält.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| value | java.lang.String |  |

### getVersion() {#getVersion--}
```
public int getVersion()
```


Ruft ab oder legt die Versionsnummer des Codecs fest.

**Returns:**
int
### setVersion(int value) {#setVersion-int-}
```
public void setVersion(int value)
```


Ruft ab oder legt die Versionsnummer des Codecs fest.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| value | int |  |

### getSignaturePatterns() {#getSignaturePatterns--}
```
public byte[][] getSignaturePatterns()
```


Ruft ab oder legt ein zweidimensionales Byte‑Array fest, das die Signatur des Codecs darstellt.

**Returns:**
byte[][]
### setSignaturePatterns(byte[][] value) {#setSignaturePatterns-byte-----}
```
public void setSignaturePatterns(byte[][] value)
```


Ruft ab oder legt ein zweidimensionales Byte‑Array fest, das die Signatur des Codecs darstellt.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| value | byte[][] |  |

### getSignatureMasks() {#getSignatureMasks--}
```
public byte[][] getSignatureMasks()
```


Ruft ab oder legt ein zweidimensionales Byte‑Array fest, das als Filter verwendet werden kann.

**Returns:**
byte[][]
### setSignatureMasks(byte[][] value) {#setSignatureMasks-byte-----}
```
public void setSignatureMasks(byte[][] value)
```


Ruft ab oder legt ein zweidimensionales Byte‑Array fest, das als Filter verwendet werden kann.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| value | byte[][] |  |

### getImageDecoders() {#getImageDecoders--}
```
public static ImageCodecInfo[] getImageDecoders()
```


Gibt ein Array von [ImageCodecInfo](../../com.aspose.drawing.imaging/imagecodecinfo)-Objekten zurück, die Informationen über die in GDI+ integrierten Bild‑Decoder enthalten.

**Returns:**
com.aspose.drawing.imaging.ImageCodecInfo[] - Ein Array von [ImageCodecInfo](../../com.aspose.drawing.imaging/imagecodecinfo)-Objekten. Jedes [ImageCodecInfo](../../com.aspose.drawing.imaging/imagecodecinfo)-Objekt im Array enthält Informationen über einen der integrierten Bilddecoder.
### getImageEncoders() {#getImageEncoders--}
```
public static ImageCodecInfo[] getImageEncoders()
```


Gibt ein Array von [ImageCodecInfo](../../com.aspose.drawing.imaging/imagecodecinfo)-Objekten zurück, die Informationen über die in GDI+ integrierten Bild‑Encoder enthalten.

**Returns:**
com.aspose.drawing.imaging.ImageCodecInfo[] - Ein Array von [ImageCodecInfo](../../com.aspose.drawing.imaging/imagecodecinfo)-Objekten. Jedes [ImageCodecInfo](../../com.aspose.drawing.imaging/imagecodecinfo)-Objekt im Array enthält Informationen über einen der integrierten Bildencoder.
