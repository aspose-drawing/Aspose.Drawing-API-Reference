---
title: "Font"
second_title: "Aspose.Drawing für Java API-Referenz"
description: "Definiert ein bestimmtes Format für Text, einschließlich Schriftart, Größe und Stil-Attribute."
type: docs
weight: 21
url: /de/java/com.aspose.drawing/font/
---
**Inheritance:**
java.lang.Object

**All Implemented Interfaces:**
com.aspose.ms.System.IDisposable
```
public final class Font implements System.IDisposable
```

Definiert ein bestimmtes Format für Text, einschließlich Schriftart, Größe und Stil-Attribute. Diese Klasse kann nicht abgeleitet werden.
## Konstruktoren

| Konstruktor | Beschreibung |
| --- | --- |
| [Font(Font prototype, int newStyle)](#Font-com.aspose.drawing.Font-int-) | Initialisiert eine neue Instanz der [Font](../../com.aspose.drawing/font)-Klasse, die das angegebene vorhandene [Font](../../com.aspose.drawing/font) und die [FontStyle](../../com.aspose.drawing/fontstyle)-Aufzählung verwendet.. |
| [Font(FontFamily family, float emSize)](#Font-com.aspose.drawing.FontFamily-float-) | Initialisiert eine neue Instanz der [Font](../../com.aspose.drawing/font)-Klasse. |
| [Font(FontFamily family, float emSize, int style)](#Font-com.aspose.drawing.FontFamily-float-int-) | Initialisiert eine neue Instanz der [Font](../../com.aspose.drawing/font)-Klasse mit einer angegebenen Größe und einem Stil.. |
| [Font(FontFamily family, float emSize, int style, int unit)](#Font-com.aspose.drawing.FontFamily-float-int-int-) | Initialisiert eine neue Instanz der [Font](../../com.aspose.drawing/font)-Klasse mit einer angegebenen Größe, einem Stil und einer Einheit. |
| [Font(FontFamily family, float emSize, int style, int unit, byte gdiCharSet)](#Font-com.aspose.drawing.FontFamily-float-int-int-byte-) | Initialisiert eine neue Instanz der [Font](../../com.aspose.drawing/font)-Klasse mit einer angegebenen Größe, einem Stil, einer Einheit und einem Zeichensatz.. |
| [Font(FontFamily family, float emSize, int style, int unit, byte gdiCharSet, boolean gdiVerticalFont)](#Font-com.aspose.drawing.FontFamily-float-int-int-byte-boolean-) | Initialisiert eine neue Instanz der [Font](../../com.aspose.drawing/font)-Klasse mit einer angegebenen Größe, einem Stil, einer Einheit und einem Zeichensatz.. |
| [Font(String familyName, float emSize)](#Font-java.lang.String-float-) | Initialisiert eine neue Instanz der [Font](../../com.aspose.drawing/font)-Klasse mit einer angegebenen Größe. |
| [Font(String familyName, float emSize, int style)](#Font-java.lang.String-float-int-) | Initialisiert eine neue Instanz der [Font](../../com.aspose.drawing/font)-Klasse mit einer angegebenen Größe und einem Stil. |
| [Font(String familyName, float emSize, int style, int unit)](#Font-java.lang.String-float-int-int-) | Initialisiert eine neue Instanz der [Font](../../com.aspose.drawing/font)-Klasse mit einer angegebenen Größe, einem Stil und einer Einheit. |
| [Font(String familyName, float emSize, int style, int unit, byte gdiCharSet)](#Font-java.lang.String-float-int-int-byte-) | Initialisiert eine neue Instanz der [Font](../../com.aspose.drawing/font)-Klasse mit einer angegebenen Größe, einem Stil, einer Einheit und einem Zeichensatz. |
| [Font(String familyName, float emSize, int style, int unit, byte gdiCharSet, boolean gdiVerticalFont)](#Font-java.lang.String-float-int-int-byte-boolean-) | Initialisiert eine neue Instanz der [Font](../../com.aspose.drawing/font)-Klasse mit der angegebenen Größe, dem Stil, der Einheit und dem Zeichensatz. |
## Methoden

| Methode | Beschreibung |
| --- | --- |
| [getFontFamily()](#getFontFamily--) | Gibt die `FontFamily`([.getFontFamily](../../null/\#getFontFamily)) zurück, die mit diesem [Font](../../com.aspose.drawing/font) verknüpft ist. |
| [getBold()](#getBold--) | Gibt einen Wert zurück, der angibt, ob dieses [Font](../../com.aspose.drawing/font) fett ist. |
| [getGdiCharSet()](#getGdiCharSet--) | Gibt einen Byte-Wert zurück, der den GDI-Zeichensatz angibt, den dieses [Font](../../com.aspose.drawing/font) verwendet. |
| [getGdiVerticalFont()](#getGdiVerticalFont--) | Gibt einen Wert zurück, der angibt, ob dieses [Font](../../com.aspose.drawing/font) von einer GDI-Vertikal-Schrift abgeleitet ist.. |
| [getItalic()](#getItalic--) | Gibt einen Wert zurück, der angibt, ob diese [Font](../../com.aspose.drawing/font) kursiv ist. |
| [getName()](#getName--) | Gibt den Schriftartnamen dieser [Font](../../com.aspose.drawing/font) zurück. |
| [getStrikeout()](#getStrikeout--) | Gibt einen Wert zurück, der angibt, ob diese [Font](../../com.aspose.drawing/font) eine horizontale Durchstreichung festlegt. |
| [getUnderline()](#getUnderline--) | Gibt einen Wert zurück, der angibt, ob diese [Font](../../com.aspose.drawing/font) unterstrichen ist. |
| [getStyle()](#getStyle--) | Gibt Stilinformationen für diese [Font](../../com.aspose.drawing/font) zurück. |
| [getSize()](#getSize--) | Gibt die Em-Größe dieser [Font](../../com.aspose.drawing/font) zurück, gemessen in den durch die Eigenschaft `Font.Unit` angegebenen Einheiten. |
| [getSizeInPoints()](#getSizeInPoints--) | Gibt die Em-Größe dieser [Font](../../com.aspose.drawing/font) in Punkten zurück. |
| [getUnit()](#getUnit--) | Gibt die Maßeinheit für diese [Font](../../com.aspose.drawing/font) zurück. |
| [getHeight_Rename_Namesake()](#getHeight-Rename-Namesake--) | Gibt den Zeilenabstand dieses Fonts zurück. |
| [isSystemFont()](#isSystemFont--) | Gibt einen Wert zurück, der angibt, ob die Schrift ein Mitglied von [SystemFonts](../../com.aspose.drawing/systemfonts) ist. |
| [getSystemFontName()](#getSystemFontName--) | Gibt den Namen der Systemschrift zurück, wenn die Eigenschaft IsSystemFont true zurückgibt. |
| [getOriginalFontName()](#getOriginalFontName--) | Gibt den ursprünglich angegebenen Namen der Schrift zurück. |
| [deepClone()](#deepClone--) | Erstellt eine exakte Kopie dieser [Font](../../com.aspose.drawing/font). |
| [equals(Object obj)](#equals-java.lang.Object-) | Gibt an, ob das angegebene Objekt ein [Font](../../com.aspose.drawing/font) ist und dieselben `FontFamily`([.getFontFamily](../../null/\#getFontFamily)), `M:GdiVerticalFont`, `M:GdiCharSet`, `M:Style`, `M:Size` und `M:Unit` Eigenschaftswerte wie diese [Font](../../com.aspose.drawing/font) hat. |
| [hashCode()](#hashCode--) | Gibt den Hashcode für diese [Font](../../com.aspose.drawing/font) zurück. |
| [getHeight()](#getHeight--) | Gibt den Zeilenabstand dieses Fonts in Pixeln zurück. |
| [getHeight(Graphics graphics)](#getHeight-com.aspose.drawing.Graphics-) | Gibt den Zeilenabstand dieses Fonts in der aktuellen Einheit eines angegebenen [Graphics](../../com.aspose.drawing/graphics) zurück. |
| [getHeight(float dpi)](#getHeight-float-) | Gibt die Höhe dieses [Font](../../com.aspose.drawing/font) in Pixeln zurück, wenn er auf ein Gerät mit der angegebenen vertikalen Auflösung gezeichnet wird. |
| [dispose()](#dispose--) | Gibt alle von dieser [Font](../../com.aspose.drawing/font) verwendeten Ressourcen frei. |
| [toString()](#toString--) | Gibt eine menschenlesbare Zeichenkettenrepräsentation dieser [Font](../../com.aspose.drawing/font) zurück. |
| [getCharacterSet()](#getCharacterSet--) | Gibt einen Byte-Wert zurück, der den Zeichensatz angibt, den dieses `Font` verwendet. |
### Font(Font prototype, int newStyle) {#Font-com.aspose.drawing.Font-int-}
```
public Font(Font prototype, int newStyle)
```


Initialisiert eine neue Instanz der [Font](../../com.aspose.drawing/font)-Klasse, die das angegebene vorhandene [Font](../../com.aspose.drawing/font) und die [FontStyle](../../com.aspose.drawing/fontstyle)-Aufzählung verwendet..

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| prototype | [Font](../../com.aspose.drawing/font) | Der vorhandene [Font](../../com.aspose.drawing/font), aus dem der neue [Font](../../com.aspose.drawing/font) erstellt wird. |
| newStyle | int | Der [FontStyle](../../com.aspose.drawing/fontstyle), der auf den neuen [Font](../../com.aspose.drawing/font) angewendet wird. Mehrere Werte der Aufzählung [FontStyle](../../com.aspose.drawing/fontstyle) können mit dem ODER-Operator kombiniert werden. |

### Font(FontFamily family, float emSize) {#Font-com.aspose.drawing.FontFamily-float-}
```
public Font(FontFamily family, float emSize)
```


Initialisiert eine neue Instanz der [Font](../../com.aspose.drawing/font)-Klasse.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| family | [FontFamily](../../com.aspose.drawing/fontfamily) | Die `FontFamily`([.getFontFamily](../../null/\#getFontFamily)) des neuen [Font](../../com.aspose.drawing/font). |
| emSize | float | Die Em-Größe, in Punkten, der neuen Schriftart. |

### Font(FontFamily family, float emSize, int style) {#Font-com.aspose.drawing.FontFamily-float-int-}
```
public Font(FontFamily family, float emSize, int style)
```


Initialisiert eine neue Instanz der [Font](../../com.aspose.drawing/font)-Klasse mit einer angegebenen Größe und einem Stil..

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| family | [FontFamily](../../com.aspose.drawing/fontfamily) | Die `FontFamily`([.getFontFamily](../../null/\#getFontFamily)) des neuen [Font](../../com.aspose.drawing/font). |
| emSize | float | Die Em-Größe, in Punkten, der neuen Schriftart. |
| style | int | Der [FontStyle](../../com.aspose.drawing/fontstyle) der neuen Schriftart. |

### Font(FontFamily family, float emSize, int style, int unit) {#Font-com.aspose.drawing.FontFamily-float-int-int-}
```
public Font(FontFamily family, float emSize, int style, int unit)
```


Initialisiert eine neue Instanz der [Font](../../com.aspose.drawing/font)-Klasse mit einer angegebenen Größe, einem Stil und einer Einheit.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| family | [FontFamily](../../com.aspose.drawing/fontfamily) | Die `FontFamily`([.getFontFamily](../../null/\#getFontFamily)) des neuen [Font](../../com.aspose.drawing/font). |
| emSize | float | Die Em-Größe der neuen Schriftart in den durch den `unit`-Parameter angegebenen Einheiten. |
| style | int | Der [FontStyle](../../com.aspose.drawing/fontstyle) der neuen Schriftart. |
| unit | int | Die [GraphicsUnit](../../com.aspose.drawing/graphicsunit) der neuen Schriftart. |

### Font(FontFamily family, float emSize, int style, int unit, byte gdiCharSet) {#Font-com.aspose.drawing.FontFamily-float-int-int-byte-}
```
public Font(FontFamily family, float emSize, int style, int unit, byte gdiCharSet)
```


Initialisiert eine neue Instanz der [Font](../../com.aspose.drawing/font)-Klasse mit einer angegebenen Größe, einem Stil, einer Einheit und einem Zeichensatz..

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| family | [FontFamily](../../com.aspose.drawing/fontfamily) | Die `FontFamily`([.getFontFamily](../../null/\#getFontFamily)) des neuen [Font](../../com.aspose.drawing/font). |
| emSize | float | Die Em-Größe der neuen Schriftart in den durch den `unit`-Parameter angegebenen Einheiten. |
| style | int | Der [FontStyle](../../com.aspose.drawing/fontstyle) der neuen Schriftart. |
| unit | int | Die [GraphicsUnit](../../com.aspose.drawing/graphicsunit) der neuen Schriftart. |
| gdiCharSet | byte | GDI-Zeichensatz, der für die neue Schriftart verwendet wird. |

### Font(FontFamily family, float emSize, int style, int unit, byte gdiCharSet, boolean gdiVerticalFont) {#Font-com.aspose.drawing.FontFamily-float-int-int-byte-boolean-}
```
public Font(FontFamily family, float emSize, int style, int unit, byte gdiCharSet, boolean gdiVerticalFont)
```


Initialisiert eine neue Instanz der [Font](../../com.aspose.drawing/font)-Klasse mit einer angegebenen Größe, einem Stil, einer Einheit und einem Zeichensatz..

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| family | [FontFamily](../../com.aspose.drawing/fontfamily) | Die `FontFamily`([.getFontFamily](../../null/\#getFontFamily)) des neuen [Font](../../com.aspose.drawing/font). |
| emSize | float | Die Em-Größe der neuen Schriftart in den durch den `unit`-Parameter angegebenen Einheiten. |
| style | int | Der [FontStyle](../../com.aspose.drawing/fontstyle) der neuen Schriftart. |
| unit | int | Die [GraphicsUnit](../../com.aspose.drawing/graphicsunit) der neuen Schriftart. |
| gdiCharSet | byte | GDI-Zeichensatz, der für die neue Schriftart verwendet wird. |
| gdiVerticalFont | boolean | Ein Boolescher Wert, der angibt, ob die neue Schriftart von einer GDI‑vertikalen Schriftart abgeleitet ist. |

### Font(String familyName, float emSize) {#Font-java.lang.String-float-}
```
public Font(String familyName, float emSize)
```


Initialisiert eine neue Instanz der [Font](../../com.aspose.drawing/font)-Klasse mit einer angegebenen Größe.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| familyName | java.lang.String | Eine Zeichenkettenrepräsentation der FontFamily für die neue [Font](../../com.aspose.drawing/font). |
| emSize | float | Die Em-Größe, in Punkten, der neuen Schriftart. |

### Font(String familyName, float emSize, int style) {#Font-java.lang.String-float-int-}
```
public Font(String familyName, float emSize, int style)
```


Initialisiert eine neue Instanz der [Font](../../com.aspose.drawing/font)-Klasse mit einer angegebenen Größe und einem Stil.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| familyName | java.lang.String | Eine Zeichenkettenrepräsentation der FontFamily für die neue [Font](../../com.aspose.drawing/font). |
| emSize | float | Die Em-Größe, in Punkten, der neuen Schriftart. |
| style | int | Der [FontStyle](../../com.aspose.drawing/fontstyle) der neuen Schriftart. |

### Font(String familyName, float emSize, int style, int unit) {#Font-java.lang.String-float-int-int-}
```
public Font(String familyName, float emSize, int style, int unit)
```


Initialisiert eine neue Instanz der [Font](../../com.aspose.drawing/font)-Klasse mit einer angegebenen Größe, einem Stil und einer Einheit.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| familyName | java.lang.String | Eine Zeichenkettenrepräsentation des `FontFamily`([.getFontFamily](../../null/\#getFontFamily)) für die neue [Font](../../com.aspose.drawing/font). |
| emSize | float | Die Em-Größe der neuen Schriftart in den durch den `unit`-Parameter angegebenen Einheiten. |
| style | int | Der [FontStyle](../../com.aspose.drawing/fontstyle) der neuen Schriftart. |
| unit | int | Die [GraphicsUnit](../../com.aspose.drawing/graphicsunit) der neuen Schriftart. |

### Font(String familyName, float emSize, int style, int unit, byte gdiCharSet) {#Font-java.lang.String-float-int-int-byte-}
```
public Font(String familyName, float emSize, int style, int unit, byte gdiCharSet)
```


Initialisiert eine neue Instanz der [Font](../../com.aspose.drawing/font)-Klasse mit einer angegebenen Größe, einem Stil, einer Einheit und einem Zeichensatz.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| familyName | java.lang.String | Eine Zeichenkettenrepräsentation der FontFamily für die neue [Font](../../com.aspose.drawing/font). |
| emSize | float | Die Em-Größe der neuen Schriftart in den durch den `unit`-Parameter angegebenen Einheiten. |
| style | int | Der [FontStyle](../../com.aspose.drawing/fontstyle) der neuen Schriftart. |
| unit | int | Die [GraphicsUnit](../../com.aspose.drawing/graphicsunit) der neuen Schriftart. |
| gdiCharSet | byte | Ein Byte, das den für diese Schriftart zu verwendenden GDI‑Zeichensatz angibt. |

### Font(String familyName, float emSize, int style, int unit, byte gdiCharSet, boolean gdiVerticalFont) {#Font-java.lang.String-float-int-int-byte-boolean-}
```
public Font(String familyName, float emSize, int style, int unit, byte gdiCharSet, boolean gdiVerticalFont)
```


Initialisiert eine neue Instanz der [Font](../../com.aspose.drawing/font)-Klasse mit der angegebenen Größe, dem Stil, der Einheit und dem Zeichensatz.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| familyName | java.lang.String | Eine Zeichenkettenrepräsentation der FontFamily für die neue [Font](../../com.aspose.drawing/font). |
| emSize | float | Die Em-Größe der neuen Schriftart in den durch den `unit`-Parameter angegebenen Einheiten. |
| style | int | Der [FontStyle](../../com.aspose.drawing/fontstyle) der neuen Schriftart. |
| unit | int | Die [GraphicsUnit](../../com.aspose.drawing/graphicsunit) der neuen Schriftart. |
| gdiCharSet | byte | Ein Byte, das den für diese Schriftart zu verwendenden GDI‑Zeichensatz angibt. |
| gdiVerticalFont | boolean | Ein Boolescher Wert, der angibt, ob die neue [Font](../../com.aspose.drawing/font) von einer GDI‑vertikalen Schriftart abgeleitet ist. |

### getFontFamily() {#getFontFamily--}
```
public FontFamily getFontFamily()
```


Gibt die `FontFamily`([.getFontFamily](../../null/\#getFontFamily)) zurück, die mit diesem [Font](../../com.aspose.drawing/font) verknüpft ist.

**Returns:**
[FontFamily](../../com.aspose.drawing/fontfamily) - The `FontFamily`([.getFontFamily](../../null/\#getFontFamily)) associated with this [Font](../../com.aspose.drawing/font).
### getBold() {#getBold--}
```
public boolean getBold()
```


Gibt einen Wert zurück, der angibt, ob dieses [Font](../../com.aspose.drawing/font) fett ist.

**Returns:**
boolean - ein Wert, der angibt, ob diese [Font](../../com.aspose.drawing/font) fett ist.
### getGdiCharSet() {#getGdiCharSet--}
```
public byte getGdiCharSet()
```


Gibt einen Byte-Wert zurück, der den GDI-Zeichensatz angibt, den dieses [Font](../../com.aspose.drawing/font) verwendet.

**Returns:**
byte - ein Byte‑Wert, der den GDI‑Zeichensatz angibt, den diese [Font](../../com.aspose.drawing/font) verwendet.
### getGdiVerticalFont() {#getGdiVerticalFont--}
```
public boolean getGdiVerticalFont()
```


Gibt einen Wert zurück, der angibt, ob dieses [Font](../../com.aspose.drawing/font) von einer GDI-Vertikal-Schrift abgeleitet ist..

Wert: `true` wenn diese [Font](../../com.aspose.drawing/font) von einer GDI‑vertikalen Schriftart abgeleitet ist; andernfalls `false`.

**Returns:**
boolean - ein Wert, der angibt, ob diese [Font](../../com.aspose.drawing/font) von einer GDI‑vertikalen Schriftart abgeleitet ist.
### getItalic() {#getItalic--}
```
public boolean getItalic()
```


Gibt einen Wert zurück, der angibt, ob diese [Font](../../com.aspose.drawing/font) kursiv ist.

**Returns:**
boolean - ein Wert, der angibt, ob diese [Font](../../com.aspose.drawing/font) kursiv ist.
### getName() {#getName--}
```
public String getName()
```


Gibt den Schriftartnamen dieser [Font](../../com.aspose.drawing/font) zurück.

**Returns:**
java.lang.String - der Schriftartname dieser [Font](../../com.aspose.drawing/font).
### getStrikeout() {#getStrikeout--}
```
public boolean getStrikeout()
```


Gibt einen Wert zurück, der angibt, ob diese [Font](../../com.aspose.drawing/font) eine horizontale Durchstreichung festlegt.

**Returns:**
boolean - ein Wert, der angibt, ob diese [Font](../../com.aspose.drawing/font) eine horizontale Durchstreichung definiert.
### getUnderline() {#getUnderline--}
```
public boolean getUnderline()
```


Gibt einen Wert zurück, der angibt, ob diese [Font](../../com.aspose.drawing/font) unterstrichen ist.

**Returns:**
boolean - ein Wert, der angibt, ob diese [Font](../../com.aspose.drawing/font) unterstrichen ist.
### getStyle() {#getStyle--}
```
public int getStyle()
```


Gibt Stilinformationen für diese [Font](../../com.aspose.drawing/font) zurück.

**Returns:**
int - Stilinformationen für diese [Font](../../com.aspose.drawing/font).
### getSize() {#getSize--}
```
public float getSize()
```


Gibt die Em-Größe dieser [Font](../../com.aspose.drawing/font) zurück, gemessen in den durch die Eigenschaft `Font.Unit` angegebenen Einheiten.

**Returns:**
float - die Em-Größe dieser [Font](../../com.aspose.drawing/font) gemessen in den durch \{@code Font angegebenen Einheiten.
### getSizeInPoints() {#getSizeInPoints--}
```
public float getSizeInPoints()
```


Gibt die Em-Größe dieser [Font](../../com.aspose.drawing/font) in Punkten zurück.

**Returns:**
float - Die Em-Größe, in Punkten, dieser [Font](../../com.aspose.drawing/font).
### getUnit() {#getUnit--}
```
public int getUnit()
```


Gibt die Maßeinheit für diese [Font](../../com.aspose.drawing/font) zurück.

**Returns:**
int - die Maßeinheit für diese [Font](../../com.aspose.drawing/font).
### getHeight_Rename_Namesake() {#getHeight-Rename-Namesake--}
```
public int getHeight_Rename_Namesake()
```


Gibt den Zeilenabstand dieses Fonts zurück.

Wert: Der Zeilenabstand in Pixeln dieser Schriftart.

**Returns:**
int - der Zeilenabstand dieser Schriftart.
### isSystemFont() {#isSystemFont--}
```
public boolean isSystemFont()
```


Gibt einen Wert zurück, der angibt, ob die Schrift ein Mitglied von [SystemFonts](../../com.aspose.drawing/systemfonts) ist.

Wert: `true`, wenn die Schriftart ein Mitglied von [SystemFonts](../../com.aspose.drawing/systemfonts) ist; andernfalls `false`.

**Returns:**
boolean - ein Wert, der angibt, ob die Schriftart ein Mitglied von [SystemFonts](../../com.aspose.drawing/systemfonts) ist.
### getSystemFontName() {#getSystemFontName--}
```
public String getSystemFontName()
```


Gibt den Namen der Systemschrift zurück, wenn die Eigenschaft IsSystemFont true zurückgibt.

Wert: Der Name der Systemschriftart, wenn IsSystemFont true zurückgibt; andernfalls ein leerer String ("").

**Returns:**
java.lang.String - der Name der Systemschriftart, wenn die Eigenschaft IsSystemFont true zurückgibt.
### getOriginalFontName() {#getOriginalFontName--}
```
public String getOriginalFontName()
```


Gibt den ursprünglich angegebenen Namen der Schrift zurück.

Wert: Der String, der den ursprünglich angegebenen Namen der Schriftart darstellt.

**Returns:**
java.lang.String - der ursprünglich angegebene Name der Schriftart.
### deepClone() {#deepClone--}
```
public Font deepClone()
```


Erstellt eine exakte Kopie dieser [Font](../../com.aspose.drawing/font).

**Returns:**
[Font](../../com.aspose.drawing/font) - The [Font](../../com.aspose.drawing/font) this method creates, cast as an Object.
### equals(Object obj) {#equals-java.lang.Object-}
```
public boolean equals(Object obj)
```


Gibt an, ob das angegebene Objekt ein [Font](../../com.aspose.drawing/font) ist und dieselben `FontFamily`([.getFontFamily](../../null/\#getFontFamily)), `M:GdiVerticalFont`, `M:GdiCharSet`, `M:Style`, `M:Size` und `M:Unit` Eigenschaftswerte wie diese [Font](../../com.aspose.drawing/font) hat.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| obj | java.lang.Object | Das zu testende Objekt. |

**Returns:**
boolean - `true`, wenn der Parameter obj ein [Font](../../com.aspose.drawing/font) ist und die gleichen `FontFamily`([.getFontFamily](../../null/\#getFontFamily)), `M:GdiVerticalFont`, `M:GdiCharSet`, `M:Style`, `M:Size` und `M:Unit` Eigenschaftswerte wie dieses [Font](../../com.aspose.drawing/font) hat; andernfalls `false`.
### hashCode() {#hashCode--}
```
public int hashCode()
```


Gibt den Hashcode für diese [Font](../../com.aspose.drawing/font) zurück.

**Returns:**
int - Der Hashcode für dieses [Font](../../com.aspose.drawing/font).
### getHeight() {#getHeight--}
```
public int getHeight()
```


Gibt den Zeilenabstand dieses Fonts in Pixeln zurück.

**Returns:**
int - Der Zeilenabstand in Pixeln dieser Schriftart.
### getHeight(Graphics graphics) {#getHeight-com.aspose.drawing.Graphics-}
```
public float getHeight(Graphics graphics)
```


Gibt den Zeilenabstand dieses Fonts in der aktuellen Einheit eines angegebenen [Graphics](../../com.aspose.drawing/graphics) zurück.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| graphics | [Graphics](../../com.aspose.drawing/graphics) | Ein [Graphics](../../com.aspose.drawing/graphics), das die vertikale Auflösung des Anzeigegeräts in DPI sowie Einstellungen für Seiteneinheit und Seitenskalierung enthält. |

**Returns:**
float - Der Zeilenabstand in Pixeln dieser Schriftart.
### getHeight(float dpi) {#getHeight-float-}
```
public int getHeight(float dpi)
```


Gibt die Höhe dieses [Font](../../com.aspose.drawing/font) in Pixeln zurück, wenn er auf ein Gerät mit der angegebenen vertikalen Auflösung gezeichnet wird.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| dpi | float | Die vertikale Auflösung in DPI, die zur Berechnung der Höhe der Schriftart verwendet wird. |

**Returns:**
int - Die Höhe in Pixeln dieses [Font](../../com.aspose.drawing/font).
### dispose() {#dispose--}
```
public void dispose()
```


Gibt alle von dieser [Font](../../com.aspose.drawing/font) verwendeten Ressourcen frei.

### toString() {#toString--}
```
public String toString()
```


Gibt eine menschenlesbare Zeichenkettenrepräsentation dieser [Font](../../com.aspose.drawing/font) zurück.

**Returns:**
java.lang.String - Ein String, der dieses [Font](../../com.aspose.drawing/font) darstellt.
### getCharacterSet() {#getCharacterSet--}
```
public int getCharacterSet()
```


Gibt einen Byte-Wert zurück, der den Zeichensatz angibt, den dieses `Font` verwendet.

**Returns:**
int - Ein Zeichensatz, den dieses `Font` verwendet.
