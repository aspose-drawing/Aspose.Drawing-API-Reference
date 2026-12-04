---
title: "Couleur"
second_title: "Référence de l'API Aspose.Drawing for Java"
description: "Représente une couleur ARGB alpha rouge vert bleu."
type: docs
weight: 14
url: /fr/java/com.aspose.drawing/color/
---
**Inheritance:**
java.lang.Object, com.aspose.ms.System.ValueType, com.aspose.ms.lang.Struct

**All Implemented Interfaces:**
com.aspose.ms.System.IEquatable, java.lang.Cloneable
```
public class Color extends Struct<Color> implements System.IEquatable<Color>, Cloneable
```

Représente une couleur ARGB (alpha, rouge, vert, bleu).
## Constructeurs

| Constructeur | Description |
| --- | --- |
| [Color()](#Color--) |  |
## Champs

| Champ | Description |
| --- | --- |
| [EMPTY](#EMPTY) | Représente une couleur nulle. |
## Méthodes

| Méthode | Description |
| --- | --- |
| [getTransparent()](#getTransparent--) | Obtient une couleur définie par le système. |
| [getAliceBlue()](#getAliceBlue--) | Obtient une couleur définie par le système dont la valeur ARGB est \#FFF0F8FF. |
| [getAntiqueWhite()](#getAntiqueWhite--) | Obtient une couleur définie par le système dont la valeur ARGB est \#FFFAEBD7. |
| [getAqua()](#getAqua--) | Obtient une couleur définie par le système dont la valeur ARGB est \#FF00FFFF. |
| [getAquamarine()](#getAquamarine--) | Obtient une couleur définie par le système dont la valeur ARGB est \#FF7FFFD4. |
| [getAzure()](#getAzure--) | Obtient une couleur définie par le système dont la valeur ARGB est \#FFF0FFFF. |
| [getBeige()](#getBeige--) | Obtient une couleur définie par le système dont la valeur ARGB est \#FFF5F5DC. |
| [getBisque()](#getBisque--) | Obtient une couleur définie par le système dont la valeur ARGB est \#FFFFE4C4. |
| [getBlack()](#getBlack--) | Obtient une couleur définie par le système dont la valeur ARGB est \#FF000000. |
| [getBlanchedAlmond()](#getBlanchedAlmond--) | Obtient une couleur définie par le système dont la valeur ARGB est \#FFFFEBCD. |
| [getBlue()](#getBlue--) | Obtient une couleur définie par le système dont la valeur ARGB est \#FF0000FF. |
| [getBlueViolet()](#getBlueViolet--) | Obtient une couleur définie par le système dont la valeur ARGB est \#FF8A2BE2. |
| [getBrown()](#getBrown--) | Obtient une couleur définie par le système dont la valeur ARGB est \#FFA52A2A. |
| [getBurlyWood()](#getBurlyWood--) | Obtient une couleur définie par le système dont la valeur ARGB est \#FFDEB887. |
| [getCadetBlue()](#getCadetBlue--) | Obtient une couleur définie par le système dont la valeur ARGB est \#FF5F9EA0. |
| [getChartreuse()](#getChartreuse--) | Obtient une couleur définie par le système dont la valeur ARGB est \#FF7FFF00. |
| [getChocolate()](#getChocolate--) | Obtient une couleur définie par le système dont la valeur ARGB est \#FFD2691E. |
| [getCoral()](#getCoral--) | Obtient une couleur définie par le système dont la valeur ARGB est \#FFFF7F50. |
| [getCornflowerBlue()](#getCornflowerBlue--) | Obtient une couleur définie par le système dont la valeur ARGB est \#FF6495ED. |
| [getCornsilk()](#getCornsilk--) | Obtient une couleur définie par le système dont la valeur ARGB est \#FFFFF8DC. |
| [getCrimson()](#getCrimson--) | Obtient une couleur définie par le système dont la valeur ARGB est \#FFDC143C. |
| [getCyan()](#getCyan--) | Obtient une couleur définie par le système dont la valeur ARGB est \#FF00FFFF. |
| [getDarkBlue()](#getDarkBlue--) | Obtient une couleur définie par le système dont la valeur ARGB est \#FF00008B. |
| [getDarkCyan()](#getDarkCyan--) | Obtient une couleur définie par le système dont la valeur ARGB est \#FF008B8B. |
| [getDarkGoldenrod()](#getDarkGoldenrod--) | Obtient une couleur définie par le système dont la valeur ARGB est \#FFB8860B. |
| [getDarkGray()](#getDarkGray--) | Obtient une couleur définie par le système dont la valeur ARGB est \#FFA9A9A9. |
| [getDarkGreen()](#getDarkGreen--) | Obtient une couleur définie par le système dont la valeur ARGB est \#FF006400. |
| [getDarkKhaki()](#getDarkKhaki--) | Obtient une couleur définie par le système dont la valeur ARGB est \#FFBDB76B. |
| [getDarkMagenta()](#getDarkMagenta--) | Obtient une couleur définie par le système dont la valeur ARGB est \#FF8B008B. |
| [getDarkOliveGreen()](#getDarkOliveGreen--) | Obtient une couleur définie par le système dont la valeur ARGB est \#FF556B2F. |
| [getDarkOrange()](#getDarkOrange--) | Obtient une couleur définie par le système dont la valeur ARGB est \#FFFF8C00. |
| [getDarkOrchid()](#getDarkOrchid--) | Obtient une couleur définie par le système dont la valeur ARGB est \#FF9932CC. |
| [getDarkRed()](#getDarkRed--) | Obtient une couleur définie par le système dont la valeur ARGB est \#FF8B0000. |
| [getDarkSalmon()](#getDarkSalmon--) | Obtient une couleur définie par le système dont la valeur ARGB est \#FFE9967A. |
| [getDarkSeaGreen()](#getDarkSeaGreen--) | Obtient une couleur définie par le système dont la valeur ARGB est \#FF8FBC8F. |
| [getDarkSlateBlue()](#getDarkSlateBlue--) | Obtient une couleur définie par le système dont la valeur ARGB est \#FF483D8B. |
| [getDarkSlateGray()](#getDarkSlateGray--) | Obtient une couleur définie par le système dont la valeur ARGB est \#FF2F4F4F. |
| [getDarkTurquoise()](#getDarkTurquoise--) | Obtient une couleur définie par le système qui a une valeur ARGB de \#FF00CED1. |
| [getDarkViolet()](#getDarkViolet--) | Obtient une couleur définie par le système qui a une valeur ARGB de \#FF9400D3. |
| [getDeepPink()](#getDeepPink--) | Obtient une couleur définie par le système qui a une valeur ARGB de \#FFFF1493. |
| [getDeepSkyBlue()](#getDeepSkyBlue--) | Obtient une couleur définie par le système qui a une valeur ARGB de \#FF00BFFF. |
| [getDimGray()](#getDimGray--) | Obtient une couleur définie par le système qui a une valeur ARGB de \#FF696969. |
| [getDodgerBlue()](#getDodgerBlue--) | Obtient une couleur définie par le système qui a une valeur ARGB de \#FF1E90FF. |
| [getFirebrick()](#getFirebrick--) | Obtient une couleur définie par le système qui a une valeur ARGB de \#FFB22222. |
| [getFloralWhite()](#getFloralWhite--) | Obtient une couleur définie par le système qui a une valeur ARGB de \#FFFFFAF0. |
| [getForestGreen()](#getForestGreen--) | Obtient une couleur définie par le système qui a une valeur ARGB de \#FF228B22. |
| [getFuchsia()](#getFuchsia--) | Obtient une couleur définie par le système qui a une valeur ARGB de \#FFFF00FF. |
| [getGainsboro()](#getGainsboro--) | Obtient une couleur définie par le système qui a une valeur ARGB de \#FFDCDCDC. |
| [getGhostWhite()](#getGhostWhite--) | Obtient une couleur définie par le système qui a une valeur ARGB de \#FFF8F8FF. |
| [getGold()](#getGold--) | Obtient une couleur définie par le système qui a une valeur ARGB de \#FFFFD700. |
| [getGoldenrod()](#getGoldenrod--) | Obtient une couleur définie par le système qui a une valeur ARGB de \#FFDAA520. |
| [getGray()](#getGray--) | Obtient une couleur définie par le système qui a une valeur ARGB de \#FF808080. |
| [getGreen()](#getGreen--) | Obtient une couleur définie par le système qui a une valeur ARGB de \#FF008000. |
| [getGreenYellow()](#getGreenYellow--) | Obtient une couleur définie par le système qui a une valeur ARGB de \#FFADFF2F. |
| [getHoneydew()](#getHoneydew--) | Obtient une couleur définie par le système qui a une valeur ARGB de \#FFF0FFF0. |
| [getHotPink()](#getHotPink--) | Obtient une couleur définie par le système qui a une valeur ARGB de \#FFFF69B4. |
| [getIndianRed()](#getIndianRed--) | Obtient une couleur définie par le système qui a une valeur ARGB de \#FFCD5C5C. |
| [getIndigo()](#getIndigo--) | Obtient une couleur définie par le système qui a une valeur ARGB de \#FF4B0082. |
| [getIvory()](#getIvory--) | Obtient une couleur définie par le système qui a une valeur ARGB de \#FFFFFFF0. |
| [getKhaki()](#getKhaki--) | Obtient une couleur définie par le système qui a une valeur ARGB de \#FFF0E68C. |
| [getLavender()](#getLavender--) | Obtient une couleur définie par le système qui a une valeur ARGB de \#FFE6E6FA. |
| [getLavenderBlush()](#getLavenderBlush--) | Obtient une couleur définie par le système qui a une valeur ARGB de \#FFFFF0F5. |
| [getLawnGreen()](#getLawnGreen--) | Obtient une couleur définie par le système dont la valeur ARGB est \#FF7CFC00. |
| [getLemonChiffon()](#getLemonChiffon--) | Obtient une couleur définie par le système dont la valeur ARGB est \#FFFFFACD. |
| [getLightBlue()](#getLightBlue--) | Obtient une couleur définie par le système dont la valeur ARGB est \#FFADD8E6. |
| [getLightCoral()](#getLightCoral--) | Obtient une couleur définie par le système dont la valeur ARGB est \#FFF08080. |
| [getLightCyan()](#getLightCyan--) | Obtient une couleur définie par le système dont la valeur ARGB est \#FFE0FFFF. |
| [getLightGoldenrodYellow()](#getLightGoldenrodYellow--) | Obtient une couleur définie par le système dont la valeur ARGB est \#FFFAFAD2. |
| [getLightGreen()](#getLightGreen--) | Obtient une couleur définie par le système dont la valeur ARGB est \#FF90EE90. |
| [getLightGray()](#getLightGray--) | Obtient une couleur définie par le système dont la valeur ARGB est \#FFD3D3D3. |
| [getLightPink()](#getLightPink--) | Obtient une couleur définie par le système dont la valeur ARGB est \#FFFFB6C1. |
| [getLightSalmon()](#getLightSalmon--) | Obtient une couleur définie par le système dont la valeur ARGB est \#FFFFA07A. |
| [getLightSeaGreen()](#getLightSeaGreen--) | Obtient une couleur définie par le système dont la valeur ARGB est \#FF20B2AA. |
| [getLightSkyBlue()](#getLightSkyBlue--) | Obtient une couleur définie par le système dont la valeur ARGB est \#FF87CEFA. |
| [getLightSlateGray()](#getLightSlateGray--) | Obtient une couleur définie par le système dont la valeur ARGB est \#FF778899. |
| [getLightSteelBlue()](#getLightSteelBlue--) | Obtient une couleur définie par le système dont la valeur ARGB est \#FFB0C4DE. |
| [getLightYellow()](#getLightYellow--) | Obtient une couleur définie par le système dont la valeur ARGB est \#FFFFFFE0. |
| [getLime()](#getLime--) | Obtient une couleur définie par le système dont la valeur ARGB est \#FF00FF00. |
| [getLimeGreen()](#getLimeGreen--) | Obtient une couleur définie par le système dont la valeur ARGB est \#FF32CD32. |
| [getLinen()](#getLinen--) | Obtient une couleur définie par le système dont la valeur ARGB est \#FFFAF0E6. |
| [getMagenta()](#getMagenta--) | Obtient une couleur définie par le système qui a une valeur ARGB de \#FFFF00FF. |
| [getMaroon()](#getMaroon--) | Obtient une couleur définie par le système dont la valeur ARGB est \#FF800000. |
| [getMediumAquamarine()](#getMediumAquamarine--) | Obtient une couleur définie par le système dont la valeur ARGB est \#FF66CDAA. |
| [getMediumBlue()](#getMediumBlue--) | Obtient une couleur définie par le système dont la valeur ARGB est \#FF0000CD. |
| [getMediumOrchid()](#getMediumOrchid--) | Obtient une couleur définie par le système dont la valeur ARGB est \#FFBA55D3. |
| [getMediumPurple()](#getMediumPurple--) | Obtient une couleur définie par le système dont la valeur ARGB est \#FF9370DB. |
| [getMediumSeaGreen()](#getMediumSeaGreen--) | Obtient une couleur définie par le système dont la valeur ARGB est \#FF3CB371. |
| [getMediumSlateBlue()](#getMediumSlateBlue--) | Obtient une couleur définie par le système dont la valeur ARGB est \#FF7B68EE. |
| [getMediumSpringGreen()](#getMediumSpringGreen--) | Obtient une couleur définie par le système dont la valeur ARGB est \#FF00FA9A. |
| [getMediumTurquoise()](#getMediumTurquoise--) | Obtient une couleur définie par le système dont la valeur ARGB est \#FF48D1CC. |
| [getMediumVioletRed()](#getMediumVioletRed--) | Obtient une couleur définie par le système dont la valeur ARGB est \#FFC71585. |
| [getMidnightBlue()](#getMidnightBlue--) | Obtient une couleur définie par le système dont la valeur ARGB est \#FF191970. |
| [getMintCream()](#getMintCream--) | Obtient une couleur définie par le système dont la valeur ARGB est \#FFF5FFFA. |
| [getMistyRose()](#getMistyRose--) | Obtient une couleur définie par le système dont la valeur ARGB est \#FFFFE4E1. |
| [getMoccasin()](#getMoccasin--) | Obtient une couleur définie par le système dont la valeur ARGB est \#FFFFE4B5. |
| [getNavajoWhite()](#getNavajoWhite--) | Obtient une couleur définie par le système dont la valeur ARGB est \#FFFFDEAD. |
| [getNavy()](#getNavy--) | Obtient une couleur définie par le système dont la valeur ARGB est \#FF000080. |
| [getOldLace()](#getOldLace--) | Obtient une couleur définie par le système dont la valeur ARGB est \#FFFDF5E6. |
| [getOlive()](#getOlive--) | Obtient une couleur définie par le système dont la valeur ARGB est \#FF808000. |
| [getOliveDrab()](#getOliveDrab--) | Obtient une couleur définie par le système dont la valeur ARGB est \#FF6B8E23. |
| [getOrange()](#getOrange--) | Obtient une couleur définie par le système dont la valeur ARGB est \#FFFFA500. |
| [getOrangeRed()](#getOrangeRed--) | Obtient une couleur définie par le système dont la valeur ARGB est \#FFFF4500. |
| [getOrchid()](#getOrchid--) | Obtient une couleur définie par le système dont la valeur ARGB est \#FFDA70D6. |
| [getPaleGoldenrod()](#getPaleGoldenrod--) | Obtient une couleur définie par le système dont la valeur ARGB est \#FFEEE8AA. |
| [getPaleGreen()](#getPaleGreen--) | Obtient une couleur définie par le système dont la valeur ARGB est \#FF98FB98. |
| [getPaleTurquoise()](#getPaleTurquoise--) | Obtient une couleur définie par le système dont la valeur ARGB est \#FFAFEEEE. |
| [getPaleVioletRed()](#getPaleVioletRed--) | Obtient une couleur définie par le système dont la valeur ARGB est \#FFDB7093. |
| [getPapayaWhip()](#getPapayaWhip--) | Obtient une couleur définie par le système dont la valeur ARGB est \#FFFFEFD5. |
| [getPeachPuff()](#getPeachPuff--) | Obtient une couleur définie par le système dont la valeur ARGB est \#FFFFDAB9. |
| [getPeru()](#getPeru--) | Obtient une couleur définie par le système dont la valeur ARGB est \#FFCD853F. |
| [getPink()](#getPink--) | Obtient une couleur définie par le système dont la valeur ARGB est \#FFFFC0CB. |
| [getPlum()](#getPlum--) | Obtient une couleur définie par le système dont la valeur ARGB est \#FFDDA0DD. |
| [getPowderBlue()](#getPowderBlue--) | Obtient une couleur définie par le système dont la valeur ARGB est \#FFB0E0E6. |
| [getPurple()](#getPurple--) | Obtient une couleur définie par le système qui a une valeur ARGB de \#FF800080. |
| [getRed()](#getRed--) | Obtient une couleur définie par le système qui a une valeur ARGB de \#FFFF0000. |
| [getRosyBrown()](#getRosyBrown--) | Obtient une couleur définie par le système qui a une valeur ARGB de \#FFBC8F8F. |
| [getRoyalBlue()](#getRoyalBlue--) | Obtient une couleur définie par le système qui a une valeur ARGB de \#FF4169E1. |
| [getSaddleBrown()](#getSaddleBrown--) | Obtient une couleur définie par le système qui a une valeur ARGB de \#FF8B4513. |
| [getSalmon()](#getSalmon--) | Obtient une couleur définie par le système qui a une valeur ARGB de \#FFFA8072. |
| [getSandyBrown()](#getSandyBrown--) | Obtient une couleur définie par le système qui a une valeur ARGB de \#FFF4A460. |
| [getSeaGreen()](#getSeaGreen--) | Obtient une couleur définie par le système qui a une valeur ARGB de \#FF2E8B57. |
| [getSeaShell()](#getSeaShell--) | Obtient une couleur définie par le système qui a une valeur ARGB de \#FFFFF5EE. |
| [getSienna()](#getSienna--) | Obtient une couleur définie par le système qui a une valeur ARGB de \#FFA0522D. |
| [getSilver()](#getSilver--) | Obtient une couleur définie par le système qui a une valeur ARGB de \#FFC0C0C0. |
| [getSkyBlue()](#getSkyBlue--) | Obtient une couleur définie par le système qui a une valeur ARGB de \#FF87CEEB. |
| [getSlateBlue()](#getSlateBlue--) | Obtient une couleur définie par le système qui a une valeur ARGB de \#FF6A5ACD. |
| [getSlateGray()](#getSlateGray--) | Obtient une couleur définie par le système qui a une valeur ARGB de \#FF708090. |
| [getSnow()](#getSnow--) | Obtient une couleur définie par le système qui a une valeur ARGB de \#FFFFFAFA. |
| [getSpringGreen()](#getSpringGreen--) | Obtient une couleur définie par le système qui a une valeur ARGB de \#FF00FF7F. |
| [getSteelBlue()](#getSteelBlue--) | Obtient une couleur définie par le système qui a une valeur ARGB de \#FF4682B4. |
| [getTan()](#getTan--) | Obtient une couleur définie par le système qui a une valeur ARGB de \#FFD2B48C. |
| [getTeal()](#getTeal--) | Obtient une couleur définie par le système qui a une valeur ARGB de \#FF008080. |
| [getThistle()](#getThistle--) | Obtient une couleur définie par le système qui a une valeur ARGB de \#FFD8BFD8. |
| [getTomato()](#getTomato--) | Obtient une couleur définie par le système qui a une valeur ARGB de \#FFFF6347. |
| [getTurquoise()](#getTurquoise--) | Obtient une couleur définie par le système qui a une valeur ARGB de \#FF40E0D0. |
| [getViolet()](#getViolet--) | Obtient une couleur définie par le système qui a une valeur ARGB de \#FFEE82EE. |
| [getWheat()](#getWheat--) | Obtient une couleur définie par le système qui a une valeur ARGB de \#FFF5DEB3. |
| [getWhite()](#getWhite--) | Obtient une couleur définie par le système qui a une valeur ARGB de \#FFFFFFFF. |
| [getWhiteSmoke()](#getWhiteSmoke--) | Obtient une couleur définie par le système dont la valeur ARGB est \#FFF5F5F5. |
| [getYellow()](#getYellow--) | Obtient une couleur définie par le système dont la valeur ARGB est \#FFFFFF00. |
| [getYellowGreen()](#getYellowGreen--) | Obtient une couleur définie par le système dont la valeur ARGB est \#FF9ACD32. |
| [getA()](#getA--) | Obtient la valeur du composant alpha de cette structure [Color](../../com.aspose.drawing/color). |
| [getR()](#getR--) | Obtient la valeur du composant rouge de cette structure [Color](../../com.aspose.drawing/color). |
| [getG()](#getG--) | Obtient la valeur du composant vert de cette structure [Color](../../com.aspose.drawing/color). |
| [getB()](#getB--) | Obtient la valeur du composant bleu de cette structure [Color](../../com.aspose.drawing/color). |
| [isKnownColor()](#isKnownColor--) | Obtient une valeur indiquant si cette structure [Color](../../com.aspose.drawing/color) est une couleur prédéfinie. |
| [isEmpty()](#isEmpty--) | Obtient une valeur indiquant si cette structure [Color](../../com.aspose.drawing/color) n'est pas initialisée. |
| [isNamedColor()](#isNamedColor--) | Obtient une valeur indiquant si cette structure [Color](../../com.aspose.drawing/color) est une couleur nommée ou un membre de l'énumération [KnownColor](../../com.aspose.drawing/knowncolor). |
| [isSystemColor()](#isSystemColor--) | Obtient une valeur indiquant si cette structure [Color](../../com.aspose.drawing/color) est une couleur système. |
| [getName()](#getName--) | Obtient le nom de cette [Color](../../com.aspose.drawing/color). |
| [fromArgb(int argb)](#fromArgb-int-) | Crée une structure [Color](../../com.aspose.drawing/color) à partir d'une valeur ARGB de 32 bits. |
| [fromArgb(int alpha, Color baseColor)](#fromArgb-int-com.aspose.drawing.Color-) | Crée une structure [Color](../../com.aspose.drawing/color) à partir de la structure [Color](../../com.aspose.drawing/color) spécifiée, mais avec la nouvelle valeur alpha spécifiée. |
| [fromArgb(int red, int green, int blue)](#fromArgb-int-int-int-) | Crée une structure [Color](../../com.aspose.drawing/color) à partir des valeurs de couleur 8 bits spécifiées (rouge, vert et bleu). |
| [fromArgb(int alpha, int red, int green, int blue)](#fromArgb-int-int-int-int-) | Crée une structure Color à partir des quatre valeurs de composant ARGB (alpha, rouge, vert et bleu). |
| [fromKnownColor(int color)](#fromKnownColor-int-) | Crée une structure [Color](../../com.aspose.drawing/color) à partir de la couleur prédéfinie spécifiée. |
| [fromName(String name)](#fromName-java.lang.String-) | Crée une structure [Color](../../com.aspose.drawing/color) à partir du nom spécifié d'une couleur prédéfinie. |
| [op_Equality(Color left, Color right)](#op-Equality-com.aspose.drawing.Color-com.aspose.drawing.Color-) | Teste si deux structures [Color](../../com.aspose.drawing/color) spécifiées sont équivalentes. |
| [op_Inequality(Color left, Color right)](#op-Inequality-com.aspose.drawing.Color-com.aspose.drawing.Color-) | Teste si deux structures [Color](../../com.aspose.drawing/color) spécifiées sont différentes. |
| [equals(Color other)](#equals-com.aspose.drawing.Color-) | Teste si la couleur spécifiée est équivalente à cette couleur. |
| [equals(Object obj)](#equals-java.lang.Object-) | Teste si l'objet spécifié est équivalent à cette couleur. |
| [toArgb()](#toArgb--) | Obtient la valeur ARGB de 32 bits de cette structure Color. |
| [getBrightness()](#getBrightness--) | Obtient la valeur de luminosité hue-saturation-brightness (HSB) pour cette structure [Color](../../com.aspose.drawing/color). |
| [getHue()](#getHue--) | Obtient la valeur de teinte hue-saturation-brightness (HSB), en degrés, pour cette structure [Color](../../com.aspose.drawing/color). |
| [getSaturation()](#getSaturation--) | Obtient la valeur de saturation hue-saturation-brightness (HSB) de cette structure [Color](../../com.aspose.drawing/color). |
| [toKnownColor()](#toKnownColor--) | Obtient la valeur [KnownColor](../../com.aspose.drawing/knowncolor) de cette structure [Color](../../com.aspose.drawing/color). |
| [toString()](#toString--) | Renvoie une String qui représente cette instance. |
| [hashCode()](#hashCode--) | Renvoie un code de hachage pour cette instance. |
| [isEquals(Color obj1, Color obj2)](#isEquals-com.aspose.drawing.Color-com.aspose.drawing.Color-) |  |
| [getEmpty()](#getEmpty--) |  |
| [CloneTo(Color that)](#CloneTo-com.aspose.drawing.Color-) |  |
| [Clone()](#Clone--) |  |
### Color() {#Color--}
```
public Color()
```


### EMPTY {#EMPTY}
```
public static final Color EMPTY
```


Représente une couleur nulle.

### getTransparent() {#getTransparent--}
```
public static Color getTransparent()
```


Obtient une couleur définie par le système.

**Returns:**
[Color](../../com.aspose.drawing/color) - A [Color](../../com.aspose.drawing/color) representing a system-defined color. `1`
### getAliceBlue() {#getAliceBlue--}
```
public static Color getAliceBlue()
```


Obtient une couleur définie par le système dont la valeur ARGB est \#FFF0F8FF.

**Returns:**
[Color](../../com.aspose.drawing/color) - A [Color](../../com.aspose.drawing/color) representing a system-defined color. `1`
### getAntiqueWhite() {#getAntiqueWhite--}
```
public static Color getAntiqueWhite()
```


Obtient une couleur définie par le système dont la valeur ARGB est \#FFFAEBD7.

**Returns:**
[Color](../../com.aspose.drawing/color) - A [Color](../../com.aspose.drawing/color) representing a system-defined color. `1`
### getAqua() {#getAqua--}
```
public static Color getAqua()
```


Obtient une couleur définie par le système dont la valeur ARGB est \#FF00FFFF.

**Returns:**
[Color](../../com.aspose.drawing/color) - A [Color](../../com.aspose.drawing/color) representing a system-defined color. `1`
### getAquamarine() {#getAquamarine--}
```
public static Color getAquamarine()
```


Obtient une couleur définie par le système dont la valeur ARGB est \#FF7FFFD4.

**Returns:**
[Color](../../com.aspose.drawing/color) - A [Color](../../com.aspose.drawing/color) representing a system-defined color. `1`
### getAzure() {#getAzure--}
```
public static Color getAzure()
```


Obtient une couleur définie par le système dont la valeur ARGB est \#FFF0FFFF.

**Returns:**
[Color](../../com.aspose.drawing/color) - A [Color](../../com.aspose.drawing/color) representing a system-defined color. `1`
### getBeige() {#getBeige--}
```
public static Color getBeige()
```


Obtient une couleur définie par le système dont la valeur ARGB est \#FFF5F5DC.

**Returns:**
[Color](../../com.aspose.drawing/color) - A [Color](../../com.aspose.drawing/color) representing a system-defined color. `1`
### getBisque() {#getBisque--}
```
public static Color getBisque()
```


Obtient une couleur définie par le système dont la valeur ARGB est \#FFFFE4C4.

**Returns:**
[Color](../../com.aspose.drawing/color) - A [Color](../../com.aspose.drawing/color) representing a system-defined color. `1`
### getBlack() {#getBlack--}
```
public static Color getBlack()
```


Obtient une couleur définie par le système dont la valeur ARGB est \#FF000000.

**Returns:**
[Color](../../com.aspose.drawing/color) - A [Color](../../com.aspose.drawing/color) representing a system-defined color. `1`
### getBlanchedAlmond() {#getBlanchedAlmond--}
```
public static Color getBlanchedAlmond()
```


Obtient une couleur définie par le système dont la valeur ARGB est \#FFFFEBCD.

**Returns:**
[Color](../../com.aspose.drawing/color) - A [Color](../../com.aspose.drawing/color) representing a system-defined color. `1`
### getBlue() {#getBlue--}
```
public static Color getBlue()
```


Obtient une couleur définie par le système dont la valeur ARGB est \#FF0000FF.

**Returns:**
[Color](../../com.aspose.drawing/color) - A [Color](../../com.aspose.drawing/color) representing a system-defined color. `1`
### getBlueViolet() {#getBlueViolet--}
```
public static Color getBlueViolet()
```


Obtient une couleur définie par le système dont la valeur ARGB est \#FF8A2BE2.

**Returns:**
[Color](../../com.aspose.drawing/color) - A [Color](../../com.aspose.drawing/color) representing a system-defined color. `1`
### getBrown() {#getBrown--}
```
public static Color getBrown()
```


Obtient une couleur définie par le système dont la valeur ARGB est \#FFA52A2A.

**Returns:**
[Color](../../com.aspose.drawing/color) - A [Color](../../com.aspose.drawing/color) representing a system-defined color. `1`
### getBurlyWood() {#getBurlyWood--}
```
public static Color getBurlyWood()
```


Obtient une couleur définie par le système dont la valeur ARGB est \#FFDEB887.

**Returns:**
[Color](../../com.aspose.drawing/color) - A [Color](../../com.aspose.drawing/color) representing a system-defined color. `1`
### getCadetBlue() {#getCadetBlue--}
```
public static Color getCadetBlue()
```


Obtient une couleur définie par le système dont la valeur ARGB est \#FF5F9EA0.

**Returns:**
[Color](../../com.aspose.drawing/color) - A [Color](../../com.aspose.drawing/color) representing a system-defined color. `1`
### getChartreuse() {#getChartreuse--}
```
public static Color getChartreuse()
```


Obtient une couleur définie par le système dont la valeur ARGB est \#FF7FFF00.

**Returns:**
[Color](../../com.aspose.drawing/color) - A [Color](../../com.aspose.drawing/color) representing a system-defined color. `1`
### getChocolate() {#getChocolate--}
```
public static Color getChocolate()
```


Obtient une couleur définie par le système dont la valeur ARGB est \#FFD2691E.

**Returns:**
[Color](../../com.aspose.drawing/color) - A [Color](../../com.aspose.drawing/color) representing a system-defined color. `1`
### getCoral() {#getCoral--}
```
public static Color getCoral()
```


Obtient une couleur définie par le système dont la valeur ARGB est \#FFFF7F50.

**Returns:**
[Color](../../com.aspose.drawing/color) - A [Color](../../com.aspose.drawing/color) representing a system-defined color. `1`
### getCornflowerBlue() {#getCornflowerBlue--}
```
public static Color getCornflowerBlue()
```


Obtient une couleur définie par le système dont la valeur ARGB est \#FF6495ED.

**Returns:**
[Color](../../com.aspose.drawing/color) - A [Color](../../com.aspose.drawing/color) representing a system-defined color. `1`
### getCornsilk() {#getCornsilk--}
```
public static Color getCornsilk()
```


Obtient une couleur définie par le système dont la valeur ARGB est \#FFFFF8DC.

**Returns:**
[Color](../../com.aspose.drawing/color) - A [Color](../../com.aspose.drawing/color) representing a system-defined color. `1`
### getCrimson() {#getCrimson--}
```
public static Color getCrimson()
```


Obtient une couleur définie par le système dont la valeur ARGB est \#FFDC143C.

**Returns:**
[Color](../../com.aspose.drawing/color) - A [Color](../../com.aspose.drawing/color) representing a system-defined color. `1`
### getCyan() {#getCyan--}
```
public static Color getCyan()
```


Obtient une couleur définie par le système dont la valeur ARGB est \#FF00FFFF.

**Returns:**
[Color](../../com.aspose.drawing/color) - A [Color](../../com.aspose.drawing/color) representing a system-defined color. `1`
### getDarkBlue() {#getDarkBlue--}
```
public static Color getDarkBlue()
```


Obtient une couleur définie par le système dont la valeur ARGB est \#FF00008B.

**Returns:**
[Color](../../com.aspose.drawing/color) - A [Color](../../com.aspose.drawing/color) representing a system-defined color. `1`
### getDarkCyan() {#getDarkCyan--}
```
public static Color getDarkCyan()
```


Obtient une couleur définie par le système dont la valeur ARGB est \#FF008B8B.

**Returns:**
[Color](../../com.aspose.drawing/color) - A [Color](../../com.aspose.drawing/color) representing a system-defined color. `1`
### getDarkGoldenrod() {#getDarkGoldenrod--}
```
public static Color getDarkGoldenrod()
```


Obtient une couleur définie par le système dont la valeur ARGB est \#FFB8860B.

**Returns:**
[Color](../../com.aspose.drawing/color) - A [Color](../../com.aspose.drawing/color) representing a system-defined color. `1`
### getDarkGray() {#getDarkGray--}
```
public static Color getDarkGray()
```


Obtient une couleur définie par le système dont la valeur ARGB est \#FFA9A9A9.

**Returns:**
[Color](../../com.aspose.drawing/color) - A [Color](../../com.aspose.drawing/color) representing a system-defined color. `1`
### getDarkGreen() {#getDarkGreen--}
```
public static Color getDarkGreen()
```


Obtient une couleur définie par le système dont la valeur ARGB est \#FF006400.

**Returns:**
[Color](../../com.aspose.drawing/color) - A [Color](../../com.aspose.drawing/color) representing a system-defined color. `1`
### getDarkKhaki() {#getDarkKhaki--}
```
public static Color getDarkKhaki()
```


Obtient une couleur définie par le système dont la valeur ARGB est \#FFBDB76B.

**Returns:**
[Color](../../com.aspose.drawing/color) - A [Color](../../com.aspose.drawing/color) representing a system-defined color. `1`
### getDarkMagenta() {#getDarkMagenta--}
```
public static Color getDarkMagenta()
```


Obtient une couleur définie par le système dont la valeur ARGB est \#FF8B008B.

**Returns:**
[Color](../../com.aspose.drawing/color) - A [Color](../../com.aspose.drawing/color) representing a system-defined color. `1`
### getDarkOliveGreen() {#getDarkOliveGreen--}
```
public static Color getDarkOliveGreen()
```


Obtient une couleur définie par le système dont la valeur ARGB est \#FF556B2F.

**Returns:**
[Color](../../com.aspose.drawing/color) - A [Color](../../com.aspose.drawing/color) representing a system-defined color. `1`
### getDarkOrange() {#getDarkOrange--}
```
public static Color getDarkOrange()
```


Obtient une couleur définie par le système dont la valeur ARGB est \#FFFF8C00.

**Returns:**
[Color](../../com.aspose.drawing/color) - A [Color](../../com.aspose.drawing/color) representing a system-defined color. `1`
### getDarkOrchid() {#getDarkOrchid--}
```
public static Color getDarkOrchid()
```


Obtient une couleur définie par le système dont la valeur ARGB est \#FF9932CC.

**Returns:**
[Color](../../com.aspose.drawing/color) - A [Color](../../com.aspose.drawing/color) representing a system-defined color. `1`
### getDarkRed() {#getDarkRed--}
```
public static Color getDarkRed()
```


Obtient une couleur définie par le système dont la valeur ARGB est \#FF8B0000.

**Returns:**
[Color](../../com.aspose.drawing/color) - A [Color](../../com.aspose.drawing/color) representing a system-defined color. `1`
### getDarkSalmon() {#getDarkSalmon--}
```
public static Color getDarkSalmon()
```


Obtient une couleur définie par le système dont la valeur ARGB est \#FFE9967A.

**Returns:**
[Color](../../com.aspose.drawing/color) - A [Color](../../com.aspose.drawing/color) representing a system-defined color. `1`
### getDarkSeaGreen() {#getDarkSeaGreen--}
```
public static Color getDarkSeaGreen()
```


Obtient une couleur définie par le système dont la valeur ARGB est \#FF8FBC8F.

**Returns:**
[Color](../../com.aspose.drawing/color) - A [Color](../../com.aspose.drawing/color) representing a system-defined color. `1`
### getDarkSlateBlue() {#getDarkSlateBlue--}
```
public static Color getDarkSlateBlue()
```


Obtient une couleur définie par le système dont la valeur ARGB est \#FF483D8B.

**Returns:**
[Color](../../com.aspose.drawing/color) - A [Color](../../com.aspose.drawing/color) representing a system-defined color. `1`
### getDarkSlateGray() {#getDarkSlateGray--}
```
public static Color getDarkSlateGray()
```


Obtient une couleur définie par le système dont la valeur ARGB est \#FF2F4F4F.

**Returns:**
[Color](../../com.aspose.drawing/color) - A [Color](../../com.aspose.drawing/color) representing a system-defined color. `1`
### getDarkTurquoise() {#getDarkTurquoise--}
```
public static Color getDarkTurquoise()
```


Obtient une couleur définie par le système qui a une valeur ARGB de \#FF00CED1.

**Returns:**
[Color](../../com.aspose.drawing/color) - A [Color](../../com.aspose.drawing/color) representing a system-defined color. `1`
### getDarkViolet() {#getDarkViolet--}
```
public static Color getDarkViolet()
```


Obtient une couleur définie par le système qui a une valeur ARGB de \#FF9400D3.

**Returns:**
[Color](../../com.aspose.drawing/color) - A [Color](../../com.aspose.drawing/color) representing a system-defined color. `1`
### getDeepPink() {#getDeepPink--}
```
public static Color getDeepPink()
```


Obtient une couleur définie par le système qui a une valeur ARGB de \#FFFF1493.

**Returns:**
[Color](../../com.aspose.drawing/color) - A [Color](../../com.aspose.drawing/color) representing a system-defined color. `1`
### getDeepSkyBlue() {#getDeepSkyBlue--}
```
public static Color getDeepSkyBlue()
```


Obtient une couleur définie par le système qui a une valeur ARGB de \#FF00BFFF.

**Returns:**
[Color](../../com.aspose.drawing/color) - A [Color](../../com.aspose.drawing/color) representing a system-defined color. `1`
### getDimGray() {#getDimGray--}
```
public static Color getDimGray()
```


Obtient une couleur définie par le système qui a une valeur ARGB de \#FF696969.

**Returns:**
[Color](../../com.aspose.drawing/color) - A [Color](../../com.aspose.drawing/color) representing a system-defined color. `1`
### getDodgerBlue() {#getDodgerBlue--}
```
public static Color getDodgerBlue()
```


Obtient une couleur définie par le système qui a une valeur ARGB de \#FF1E90FF.

**Returns:**
[Color](../../com.aspose.drawing/color) - A [Color](../../com.aspose.drawing/color) representing a system-defined color. `1`
### getFirebrick() {#getFirebrick--}
```
public static Color getFirebrick()
```


Obtient une couleur définie par le système qui a une valeur ARGB de \#FFB22222.

**Returns:**
[Color](../../com.aspose.drawing/color) - A [Color](../../com.aspose.drawing/color) representing a system-defined color. `1`
### getFloralWhite() {#getFloralWhite--}
```
public static Color getFloralWhite()
```


Obtient une couleur définie par le système qui a une valeur ARGB de \#FFFFFAF0.

**Returns:**
[Color](../../com.aspose.drawing/color) - A [Color](../../com.aspose.drawing/color) representing a system-defined color. `1`
### getForestGreen() {#getForestGreen--}
```
public static Color getForestGreen()
```


Obtient une couleur définie par le système qui a une valeur ARGB de \#FF228B22.

**Returns:**
[Color](../../com.aspose.drawing/color) - A [Color](../../com.aspose.drawing/color) representing a system-defined color. `1`
### getFuchsia() {#getFuchsia--}
```
public static Color getFuchsia()
```


Obtient une couleur définie par le système qui a une valeur ARGB de \#FFFF00FF.

**Returns:**
[Color](../../com.aspose.drawing/color) - A [Color](../../com.aspose.drawing/color) representing a system-defined color. `1`
### getGainsboro() {#getGainsboro--}
```
public static Color getGainsboro()
```


Obtient une couleur définie par le système qui a une valeur ARGB de \#FFDCDCDC.

**Returns:**
[Color](../../com.aspose.drawing/color) - A [Color](../../com.aspose.drawing/color) representing a system-defined color. `1`
### getGhostWhite() {#getGhostWhite--}
```
public static Color getGhostWhite()
```


Obtient une couleur définie par le système qui a une valeur ARGB de \#FFF8F8FF.

**Returns:**
[Color](../../com.aspose.drawing/color) - A [Color](../../com.aspose.drawing/color) representing a system-defined color. `1`
### getGold() {#getGold--}
```
public static Color getGold()
```


Obtient une couleur définie par le système qui a une valeur ARGB de \#FFFFD700.

**Returns:**
[Color](../../com.aspose.drawing/color) - A [Color](../../com.aspose.drawing/color) representing a system-defined color. `1`
### getGoldenrod() {#getGoldenrod--}
```
public static Color getGoldenrod()
```


Obtient une couleur définie par le système qui a une valeur ARGB de \#FFDAA520.

**Returns:**
[Color](../../com.aspose.drawing/color) - A [Color](../../com.aspose.drawing/color) representing a system-defined color. `1`
### getGray() {#getGray--}
```
public static Color getGray()
```


Obtient une couleur définie par le système qui a une valeur ARGB de \#FF808080.

**Returns:**
[Color](../../com.aspose.drawing/color) - A [Color](../../com.aspose.drawing/color) strcture representing a system-defined color. `1`
### getGreen() {#getGreen--}
```
public static Color getGreen()
```


Obtient une couleur définie par le système qui a une valeur ARGB de \#FF008000.

**Returns:**
[Color](../../com.aspose.drawing/color) - A [Color](../../com.aspose.drawing/color) representing a system-defined color. `1`
### getGreenYellow() {#getGreenYellow--}
```
public static Color getGreenYellow()
```


Obtient une couleur définie par le système qui a une valeur ARGB de \#FFADFF2F.

**Returns:**
[Color](../../com.aspose.drawing/color) - A [Color](../../com.aspose.drawing/color) representing a system-defined color. `1`
### getHoneydew() {#getHoneydew--}
```
public static Color getHoneydew()
```


Obtient une couleur définie par le système qui a une valeur ARGB de \#FFF0FFF0.

**Returns:**
[Color](../../com.aspose.drawing/color) - A [Color](../../com.aspose.drawing/color) representing a system-defined color. `1`
### getHotPink() {#getHotPink--}
```
public static Color getHotPink()
```


Obtient une couleur définie par le système qui a une valeur ARGB de \#FFFF69B4.

**Returns:**
[Color](../../com.aspose.drawing/color) - A [Color](../../com.aspose.drawing/color) representing a system-defined color. `1`
### getIndianRed() {#getIndianRed--}
```
public static Color getIndianRed()
```


Obtient une couleur définie par le système qui a une valeur ARGB de \#FFCD5C5C.

**Returns:**
[Color](../../com.aspose.drawing/color) - A [Color](../../com.aspose.drawing/color) representing a system-defined color. `1`
### getIndigo() {#getIndigo--}
```
public static Color getIndigo()
```


Obtient une couleur définie par le système qui a une valeur ARGB de \#FF4B0082.

**Returns:**
[Color](../../com.aspose.drawing/color) - A [Color](../../com.aspose.drawing/color) representing a system-defined color. `1`
### getIvory() {#getIvory--}
```
public static Color getIvory()
```


Obtient une couleur définie par le système qui a une valeur ARGB de \#FFFFFFF0.

**Returns:**
[Color](../../com.aspose.drawing/color) - A [Color](../../com.aspose.drawing/color) representing a system-defined color. `1`
### getKhaki() {#getKhaki--}
```
public static Color getKhaki()
```


Obtient une couleur définie par le système qui a une valeur ARGB de \#FFF0E68C.

**Returns:**
[Color](../../com.aspose.drawing/color) - A [Color](../../com.aspose.drawing/color) representing a system-defined color. `1`
### getLavender() {#getLavender--}
```
public static Color getLavender()
```


Obtient une couleur définie par le système qui a une valeur ARGB de \#FFE6E6FA.

**Returns:**
[Color](../../com.aspose.drawing/color) - A [Color](../../com.aspose.drawing/color) representing a system-defined color. `1`
### getLavenderBlush() {#getLavenderBlush--}
```
public static Color getLavenderBlush()
```


Obtient une couleur définie par le système qui a une valeur ARGB de \#FFFFF0F5.

**Returns:**
[Color](../../com.aspose.drawing/color) - A [Color](../../com.aspose.drawing/color) representing a system-defined color. `1`
### getLawnGreen() {#getLawnGreen--}
```
public static Color getLawnGreen()
```


Obtient une couleur définie par le système dont la valeur ARGB est \#FF7CFC00.

**Returns:**
[Color](../../com.aspose.drawing/color) - A [Color](../../com.aspose.drawing/color) representing a system-defined color. `1`
### getLemonChiffon() {#getLemonChiffon--}
```
public static Color getLemonChiffon()
```


Obtient une couleur définie par le système dont la valeur ARGB est \#FFFFFACD.

**Returns:**
[Color](../../com.aspose.drawing/color) - A [Color](../../com.aspose.drawing/color) representing a system-defined color. `1`
### getLightBlue() {#getLightBlue--}
```
public static Color getLightBlue()
```


Obtient une couleur définie par le système dont la valeur ARGB est \#FFADD8E6.

**Returns:**
[Color](../../com.aspose.drawing/color) - A [Color](../../com.aspose.drawing/color) representing a system-defined color. `1`
### getLightCoral() {#getLightCoral--}
```
public static Color getLightCoral()
```


Obtient une couleur définie par le système dont la valeur ARGB est \#FFF08080.

**Returns:**
[Color](../../com.aspose.drawing/color) - A [Color](../../com.aspose.drawing/color) representing a system-defined color. `1`
### getLightCyan() {#getLightCyan--}
```
public static Color getLightCyan()
```


Obtient une couleur définie par le système dont la valeur ARGB est \#FFE0FFFF.

**Returns:**
[Color](../../com.aspose.drawing/color) - A [Color](../../com.aspose.drawing/color) representing a system-defined color. `1`
### getLightGoldenrodYellow() {#getLightGoldenrodYellow--}
```
public static Color getLightGoldenrodYellow()
```


Obtient une couleur définie par le système dont la valeur ARGB est \#FFFAFAD2.

**Returns:**
[Color](../../com.aspose.drawing/color) - A [Color](../../com.aspose.drawing/color) representing a system-defined color. `1`
### getLightGreen() {#getLightGreen--}
```
public static Color getLightGreen()
```


Obtient une couleur définie par le système dont la valeur ARGB est \#FF90EE90.

**Returns:**
[Color](../../com.aspose.drawing/color) - A [Color](../../com.aspose.drawing/color) representing a system-defined color. `1`
### getLightGray() {#getLightGray--}
```
public static Color getLightGray()
```


Obtient une couleur définie par le système dont la valeur ARGB est \#FFD3D3D3.

**Returns:**
[Color](../../com.aspose.drawing/color) - A [Color](../../com.aspose.drawing/color) representing a system-defined color. `1`
### getLightPink() {#getLightPink--}
```
public static Color getLightPink()
```


Obtient une couleur définie par le système dont la valeur ARGB est \#FFFFB6C1.

**Returns:**
[Color](../../com.aspose.drawing/color) - A [Color](../../com.aspose.drawing/color) representing a system-defined color. `1`
### getLightSalmon() {#getLightSalmon--}
```
public static Color getLightSalmon()
```


Obtient une couleur définie par le système dont la valeur ARGB est \#FFFFA07A.

**Returns:**
[Color](../../com.aspose.drawing/color) - A [Color](../../com.aspose.drawing/color) representing a system-defined color. `1`
### getLightSeaGreen() {#getLightSeaGreen--}
```
public static Color getLightSeaGreen()
```


Obtient une couleur définie par le système dont la valeur ARGB est \#FF20B2AA.

**Returns:**
[Color](../../com.aspose.drawing/color) - A [Color](../../com.aspose.drawing/color) representing a system-defined color. `1`
### getLightSkyBlue() {#getLightSkyBlue--}
```
public static Color getLightSkyBlue()
```


Obtient une couleur définie par le système dont la valeur ARGB est \#FF87CEFA.

**Returns:**
[Color](../../com.aspose.drawing/color) - A [Color](../../com.aspose.drawing/color) representing a system-defined color. `1`
### getLightSlateGray() {#getLightSlateGray--}
```
public static Color getLightSlateGray()
```


Obtient une couleur définie par le système dont la valeur ARGB est \#FF778899.

**Returns:**
[Color](../../com.aspose.drawing/color) - A [Color](../../com.aspose.drawing/color) representing a system-defined color. `1`
### getLightSteelBlue() {#getLightSteelBlue--}
```
public static Color getLightSteelBlue()
```


Obtient une couleur définie par le système dont la valeur ARGB est \#FFB0C4DE.

**Returns:**
[Color](../../com.aspose.drawing/color) - A [Color](../../com.aspose.drawing/color) representing a system-defined color. `1`
### getLightYellow() {#getLightYellow--}
```
public static Color getLightYellow()
```


Obtient une couleur définie par le système dont la valeur ARGB est \#FFFFFFE0.

**Returns:**
[Color](../../com.aspose.drawing/color) - A [Color](../../com.aspose.drawing/color) representing a system-defined color. `1`
### getLime() {#getLime--}
```
public static Color getLime()
```


Obtient une couleur définie par le système dont la valeur ARGB est \#FF00FF00.

**Returns:**
[Color](../../com.aspose.drawing/color) - A [Color](../../com.aspose.drawing/color) representing a system-defined color. `1`
### getLimeGreen() {#getLimeGreen--}
```
public static Color getLimeGreen()
```


Obtient une couleur définie par le système dont la valeur ARGB est \#FF32CD32.

**Returns:**
[Color](../../com.aspose.drawing/color) - A [Color](../../com.aspose.drawing/color) representing a system-defined color. `1`
### getLinen() {#getLinen--}
```
public static Color getLinen()
```


Obtient une couleur définie par le système dont la valeur ARGB est \#FFFAF0E6.

**Returns:**
[Color](../../com.aspose.drawing/color) - A [Color](../../com.aspose.drawing/color) representing a system-defined color. `1`
### getMagenta() {#getMagenta--}
```
public static Color getMagenta()
```


Obtient une couleur définie par le système qui a une valeur ARGB de \#FFFF00FF.

**Returns:**
[Color](../../com.aspose.drawing/color) - A [Color](../../com.aspose.drawing/color) representing a system-defined color. `1`
### getMaroon() {#getMaroon--}
```
public static Color getMaroon()
```


Obtient une couleur définie par le système dont la valeur ARGB est \#FF800000.

**Returns:**
[Color](../../com.aspose.drawing/color) - A [Color](../../com.aspose.drawing/color) representing a system-defined color. `1`
### getMediumAquamarine() {#getMediumAquamarine--}
```
public static Color getMediumAquamarine()
```


Obtient une couleur définie par le système dont la valeur ARGB est \#FF66CDAA.

**Returns:**
[Color](../../com.aspose.drawing/color) - A [Color](../../com.aspose.drawing/color) representing a system-defined color. `1`
### getMediumBlue() {#getMediumBlue--}
```
public static Color getMediumBlue()
```


Obtient une couleur définie par le système dont la valeur ARGB est \#FF0000CD.

**Returns:**
[Color](../../com.aspose.drawing/color) - A [Color](../../com.aspose.drawing/color) representing a system-defined color. `1`
### getMediumOrchid() {#getMediumOrchid--}
```
public static Color getMediumOrchid()
```


Obtient une couleur définie par le système dont la valeur ARGB est \#FFBA55D3.

**Returns:**
[Color](../../com.aspose.drawing/color) - A [Color](../../com.aspose.drawing/color) representing a system-defined color. `1`
### getMediumPurple() {#getMediumPurple--}
```
public static Color getMediumPurple()
```


Obtient une couleur définie par le système dont la valeur ARGB est \#FF9370DB.

**Returns:**
[Color](../../com.aspose.drawing/color) - A [Color](../../com.aspose.drawing/color) representing a system-defined color. `1`
### getMediumSeaGreen() {#getMediumSeaGreen--}
```
public static Color getMediumSeaGreen()
```


Obtient une couleur définie par le système dont la valeur ARGB est \#FF3CB371.

**Returns:**
[Color](../../com.aspose.drawing/color) - A [Color](../../com.aspose.drawing/color) representing a system-defined color. `1`
### getMediumSlateBlue() {#getMediumSlateBlue--}
```
public static Color getMediumSlateBlue()
```


Obtient une couleur définie par le système dont la valeur ARGB est \#FF7B68EE.

**Returns:**
[Color](../../com.aspose.drawing/color) - A [Color](../../com.aspose.drawing/color) representing a system-defined color. `1`
### getMediumSpringGreen() {#getMediumSpringGreen--}
```
public static Color getMediumSpringGreen()
```


Obtient une couleur définie par le système dont la valeur ARGB est \#FF00FA9A.

**Returns:**
[Color](../../com.aspose.drawing/color) - A [Color](../../com.aspose.drawing/color) representing a system-defined color. `1`
### getMediumTurquoise() {#getMediumTurquoise--}
```
public static Color getMediumTurquoise()
```


Obtient une couleur définie par le système dont la valeur ARGB est \#FF48D1CC.

**Returns:**
[Color](../../com.aspose.drawing/color) - A [Color](../../com.aspose.drawing/color) representing a system-defined color. `1`
### getMediumVioletRed() {#getMediumVioletRed--}
```
public static Color getMediumVioletRed()
```


Obtient une couleur définie par le système dont la valeur ARGB est \#FFC71585.

**Returns:**
[Color](../../com.aspose.drawing/color) - A [Color](../../com.aspose.drawing/color) representing a system-defined color. `1`
### getMidnightBlue() {#getMidnightBlue--}
```
public static Color getMidnightBlue()
```


Obtient une couleur définie par le système dont la valeur ARGB est \#FF191970.

**Returns:**
[Color](../../com.aspose.drawing/color) - A [Color](../../com.aspose.drawing/color) representing a system-defined color. `1`
### getMintCream() {#getMintCream--}
```
public static Color getMintCream()
```


Obtient une couleur définie par le système dont la valeur ARGB est \#FFF5FFFA.

**Returns:**
[Color](../../com.aspose.drawing/color) - A [Color](../../com.aspose.drawing/color) representing a system-defined color. `1`
### getMistyRose() {#getMistyRose--}
```
public static Color getMistyRose()
```


Obtient une couleur définie par le système dont la valeur ARGB est \#FFFFE4E1.

**Returns:**
[Color](../../com.aspose.drawing/color) - A [Color](../../com.aspose.drawing/color) representing a system-defined color. `1`
### getMoccasin() {#getMoccasin--}
```
public static Color getMoccasin()
```


Obtient une couleur définie par le système dont la valeur ARGB est \#FFFFE4B5.

**Returns:**
[Color](../../com.aspose.drawing/color) - A [Color](../../com.aspose.drawing/color) representing a system-defined color. `1`
### getNavajoWhite() {#getNavajoWhite--}
```
public static Color getNavajoWhite()
```


Obtient une couleur définie par le système dont la valeur ARGB est \#FFFFDEAD.

**Returns:**
[Color](../../com.aspose.drawing/color) - A [Color](../../com.aspose.drawing/color) representing a system-defined color. `1`
### getNavy() {#getNavy--}
```
public static Color getNavy()
```


Obtient une couleur définie par le système dont la valeur ARGB est \#FF000080.

**Returns:**
[Color](../../com.aspose.drawing/color) - A [Color](../../com.aspose.drawing/color) representing a system-defined color. `1`
### getOldLace() {#getOldLace--}
```
public static Color getOldLace()
```


Obtient une couleur définie par le système dont la valeur ARGB est \#FFFDF5E6.

**Returns:**
[Color](../../com.aspose.drawing/color) - A [Color](../../com.aspose.drawing/color) representing a system-defined color. `1`
### getOlive() {#getOlive--}
```
public static Color getOlive()
```


Obtient une couleur définie par le système dont la valeur ARGB est \#FF808000.

**Returns:**
[Color](../../com.aspose.drawing/color) - A [Color](../../com.aspose.drawing/color) representing a system-defined color. `1`
### getOliveDrab() {#getOliveDrab--}
```
public static Color getOliveDrab()
```


Obtient une couleur définie par le système dont la valeur ARGB est \#FF6B8E23.

**Returns:**
[Color](../../com.aspose.drawing/color) - A [Color](../../com.aspose.drawing/color) representing a system-defined color. `1`
### getOrange() {#getOrange--}
```
public static Color getOrange()
```


Obtient une couleur définie par le système dont la valeur ARGB est \#FFFFA500.

**Returns:**
[Color](../../com.aspose.drawing/color) - A [Color](../../com.aspose.drawing/color) representing a system-defined color. `1`
### getOrangeRed() {#getOrangeRed--}
```
public static Color getOrangeRed()
```


Obtient une couleur définie par le système dont la valeur ARGB est \#FFFF4500.

**Returns:**
[Color](../../com.aspose.drawing/color) - A [Color](../../com.aspose.drawing/color) representing a system-defined color. `1`
### getOrchid() {#getOrchid--}
```
public static Color getOrchid()
```


Obtient une couleur définie par le système dont la valeur ARGB est \#FFDA70D6.

**Returns:**
[Color](../../com.aspose.drawing/color) - A [Color](../../com.aspose.drawing/color) representing a system-defined color. `1`
### getPaleGoldenrod() {#getPaleGoldenrod--}
```
public static Color getPaleGoldenrod()
```


Obtient une couleur définie par le système dont la valeur ARGB est \#FFEEE8AA.

**Returns:**
[Color](../../com.aspose.drawing/color) - A [Color](../../com.aspose.drawing/color) representing a system-defined color. `1`
### getPaleGreen() {#getPaleGreen--}
```
public static Color getPaleGreen()
```


Obtient une couleur définie par le système dont la valeur ARGB est \#FF98FB98.

**Returns:**
[Color](../../com.aspose.drawing/color) - A [Color](../../com.aspose.drawing/color) representing a system-defined color. `1`
### getPaleTurquoise() {#getPaleTurquoise--}
```
public static Color getPaleTurquoise()
```


Obtient une couleur définie par le système dont la valeur ARGB est \#FFAFEEEE.

**Returns:**
[Color](../../com.aspose.drawing/color) - A [Color](../../com.aspose.drawing/color) representing a system-defined color. `1`
### getPaleVioletRed() {#getPaleVioletRed--}
```
public static Color getPaleVioletRed()
```


Obtient une couleur définie par le système dont la valeur ARGB est \#FFDB7093.

**Returns:**
[Color](../../com.aspose.drawing/color) - A [Color](../../com.aspose.drawing/color) representing a system-defined color. `1`
### getPapayaWhip() {#getPapayaWhip--}
```
public static Color getPapayaWhip()
```


Obtient une couleur définie par le système dont la valeur ARGB est \#FFFFEFD5.

**Returns:**
[Color](../../com.aspose.drawing/color) - A [Color](../../com.aspose.drawing/color) representing a system-defined color. `1`
### getPeachPuff() {#getPeachPuff--}
```
public static Color getPeachPuff()
```


Obtient une couleur définie par le système dont la valeur ARGB est \#FFFFDAB9.

**Returns:**
[Color](../../com.aspose.drawing/color) - A [Color](../../com.aspose.drawing/color) representing a system-defined color. `1`
### getPeru() {#getPeru--}
```
public static Color getPeru()
```


Obtient une couleur définie par le système dont la valeur ARGB est \#FFCD853F.

**Returns:**
[Color](../../com.aspose.drawing/color) - A [Color](../../com.aspose.drawing/color) representing a system-defined color. `1`
### getPink() {#getPink--}
```
public static Color getPink()
```


Obtient une couleur définie par le système dont la valeur ARGB est \#FFFFC0CB.

**Returns:**
[Color](../../com.aspose.drawing/color) - A [Color](../../com.aspose.drawing/color) representing a system-defined color. `1`
### getPlum() {#getPlum--}
```
public static Color getPlum()
```


Obtient une couleur définie par le système dont la valeur ARGB est \#FFDDA0DD.

**Returns:**
[Color](../../com.aspose.drawing/color) - A [Color](../../com.aspose.drawing/color) representing a system-defined color. `1`
### getPowderBlue() {#getPowderBlue--}
```
public static Color getPowderBlue()
```


Obtient une couleur définie par le système dont la valeur ARGB est \#FFB0E0E6.

**Returns:**
[Color](../../com.aspose.drawing/color) - A [Color](../../com.aspose.drawing/color) representing a system-defined color. `1`
### getPurple() {#getPurple--}
```
public static Color getPurple()
```


Obtient une couleur définie par le système qui a une valeur ARGB de \#FF800080.

**Returns:**
[Color](../../com.aspose.drawing/color) - A [Color](../../com.aspose.drawing/color) representing a system-defined color. `1`
### getRed() {#getRed--}
```
public static Color getRed()
```


Obtient une couleur définie par le système qui a une valeur ARGB de \#FFFF0000.

**Returns:**
[Color](../../com.aspose.drawing/color) - A [Color](../../com.aspose.drawing/color) representing a system-defined color. `1`
### getRosyBrown() {#getRosyBrown--}
```
public static Color getRosyBrown()
```


Obtient une couleur définie par le système qui a une valeur ARGB de \#FFBC8F8F.

**Returns:**
[Color](../../com.aspose.drawing/color) - A [Color](../../com.aspose.drawing/color) representing a system-defined color. `1`
### getRoyalBlue() {#getRoyalBlue--}
```
public static Color getRoyalBlue()
```


Obtient une couleur définie par le système qui a une valeur ARGB de \#FF4169E1.

**Returns:**
[Color](../../com.aspose.drawing/color) - A [Color](../../com.aspose.drawing/color) representing a system-defined color. `1`
### getSaddleBrown() {#getSaddleBrown--}
```
public static Color getSaddleBrown()
```


Obtient une couleur définie par le système qui a une valeur ARGB de \#FF8B4513.

**Returns:**
[Color](../../com.aspose.drawing/color) - A [Color](../../com.aspose.drawing/color) representing a system-defined color. `1`
### getSalmon() {#getSalmon--}
```
public static Color getSalmon()
```


Obtient une couleur définie par le système qui a une valeur ARGB de \#FFFA8072.

**Returns:**
[Color](../../com.aspose.drawing/color) - A [Color](../../com.aspose.drawing/color) representing a system-defined color. `1`
### getSandyBrown() {#getSandyBrown--}
```
public static Color getSandyBrown()
```


Obtient une couleur définie par le système qui a une valeur ARGB de \#FFF4A460.

**Returns:**
[Color](../../com.aspose.drawing/color) - A [Color](../../com.aspose.drawing/color) representing a system-defined color. `1`
### getSeaGreen() {#getSeaGreen--}
```
public static Color getSeaGreen()
```


Obtient une couleur définie par le système qui a une valeur ARGB de \#FF2E8B57.

**Returns:**
[Color](../../com.aspose.drawing/color) - A [Color](../../com.aspose.drawing/color) representing a system-defined color. `1`
### getSeaShell() {#getSeaShell--}
```
public static Color getSeaShell()
```


Obtient une couleur définie par le système qui a une valeur ARGB de \#FFFFF5EE.

**Returns:**
[Color](../../com.aspose.drawing/color) - A [Color](../../com.aspose.drawing/color) representing a system-defined color. `1`
### getSienna() {#getSienna--}
```
public static Color getSienna()
```


Obtient une couleur définie par le système qui a une valeur ARGB de \#FFA0522D.

**Returns:**
[Color](../../com.aspose.drawing/color) - A [Color](../../com.aspose.drawing/color) representing a system-defined color. `1`
### getSilver() {#getSilver--}
```
public static Color getSilver()
```


Obtient une couleur définie par le système qui a une valeur ARGB de \#FFC0C0C0.

**Returns:**
[Color](../../com.aspose.drawing/color) - A [Color](../../com.aspose.drawing/color) representing a system-defined color. `1`
### getSkyBlue() {#getSkyBlue--}
```
public static Color getSkyBlue()
```


Obtient une couleur définie par le système qui a une valeur ARGB de \#FF87CEEB.

**Returns:**
[Color](../../com.aspose.drawing/color) - A [Color](../../com.aspose.drawing/color) representing a system-defined color. `1`
### getSlateBlue() {#getSlateBlue--}
```
public static Color getSlateBlue()
```


Obtient une couleur définie par le système qui a une valeur ARGB de \#FF6A5ACD.

**Returns:**
[Color](../../com.aspose.drawing/color) - A [Color](../../com.aspose.drawing/color) representing a system-defined color. `1`
### getSlateGray() {#getSlateGray--}
```
public static Color getSlateGray()
```


Obtient une couleur définie par le système qui a une valeur ARGB de \#FF708090.

**Returns:**
[Color](../../com.aspose.drawing/color) - A [Color](../../com.aspose.drawing/color) representing a system-defined color. `1`
### getSnow() {#getSnow--}
```
public static Color getSnow()
```


Obtient une couleur définie par le système qui a une valeur ARGB de \#FFFFFAFA.

**Returns:**
[Color](../../com.aspose.drawing/color) - A [Color](../../com.aspose.drawing/color) representing a system-defined color. `1`
### getSpringGreen() {#getSpringGreen--}
```
public static Color getSpringGreen()
```


Obtient une couleur définie par le système qui a une valeur ARGB de \#FF00FF7F.

**Returns:**
[Color](../../com.aspose.drawing/color) - A [Color](../../com.aspose.drawing/color) representing a system-defined color. `1`
### getSteelBlue() {#getSteelBlue--}
```
public static Color getSteelBlue()
```


Obtient une couleur définie par le système qui a une valeur ARGB de \#FF4682B4.

**Returns:**
[Color](../../com.aspose.drawing/color) - A [Color](../../com.aspose.drawing/color) representing a system-defined color. `1`
### getTan() {#getTan--}
```
public static Color getTan()
```


Obtient une couleur définie par le système qui a une valeur ARGB de \#FFD2B48C.

**Returns:**
[Color](../../com.aspose.drawing/color) - A [Color](../../com.aspose.drawing/color) representing a system-defined color. `1`
### getTeal() {#getTeal--}
```
public static Color getTeal()
```


Obtient une couleur définie par le système qui a une valeur ARGB de \#FF008080.

**Returns:**
[Color](../../com.aspose.drawing/color) - A [Color](../../com.aspose.drawing/color) representing a system-defined color. `1`
### getThistle() {#getThistle--}
```
public static Color getThistle()
```


Obtient une couleur définie par le système qui a une valeur ARGB de \#FFD8BFD8.

**Returns:**
[Color](../../com.aspose.drawing/color) - A [Color](../../com.aspose.drawing/color) representing a system-defined color. `1`
### getTomato() {#getTomato--}
```
public static Color getTomato()
```


Obtient une couleur définie par le système qui a une valeur ARGB de \#FFFF6347.

**Returns:**
[Color](../../com.aspose.drawing/color) - A [Color](../../com.aspose.drawing/color) representing a system-defined color. `1`
### getTurquoise() {#getTurquoise--}
```
public static Color getTurquoise()
```


Obtient une couleur définie par le système qui a une valeur ARGB de \#FF40E0D0.

**Returns:**
[Color](../../com.aspose.drawing/color) - A [Color](../../com.aspose.drawing/color) representing a system-defined color. `1`
### getViolet() {#getViolet--}
```
public static Color getViolet()
```


Obtient une couleur définie par le système qui a une valeur ARGB de \#FFEE82EE.

**Returns:**
[Color](../../com.aspose.drawing/color) - A [Color](../../com.aspose.drawing/color) representing a system-defined color. `1`
### getWheat() {#getWheat--}
```
public static Color getWheat()
```


Obtient une couleur définie par le système qui a une valeur ARGB de \#FFF5DEB3.

**Returns:**
[Color](../../com.aspose.drawing/color) - A [Color](../../com.aspose.drawing/color) representing a system-defined color. `1`
### getWhite() {#getWhite--}
```
public static Color getWhite()
```


Obtient une couleur définie par le système qui a une valeur ARGB de \#FFFFFFFF.

**Returns:**
[Color](../../com.aspose.drawing/color) - A [Color](../../com.aspose.drawing/color) representing a system-defined color. `1`
### getWhiteSmoke() {#getWhiteSmoke--}
```
public static Color getWhiteSmoke()
```


Obtient une couleur définie par le système dont la valeur ARGB est \#FFF5F5F5.

**Returns:**
[Color](../../com.aspose.drawing/color) - A [Color](../../com.aspose.drawing/color) representing a system-defined color. `1`
### getYellow() {#getYellow--}
```
public static Color getYellow()
```


Obtient une couleur définie par le système dont la valeur ARGB est \#FFFFFF00.

**Returns:**
[Color](../../com.aspose.drawing/color) - A [Color](../../com.aspose.drawing/color) representing a system-defined color. `1`
### getYellowGreen() {#getYellowGreen--}
```
public static Color getYellowGreen()
```


Obtient une couleur définie par le système dont la valeur ARGB est \#FF9ACD32.

**Returns:**
[Color](../../com.aspose.drawing/color) - A [Color](../../com.aspose.drawing/color) representing a system-defined color. `1`
### getA() {#getA--}
```
public final int getA()
```


Obtient la valeur du composant alpha de cette structure [Color](../../com.aspose.drawing/color).

**Returns:**
int - La valeur du composant alpha de ce [Color](../../com.aspose.drawing/color).
### getR() {#getR--}
```
public final int getR()
```


Obtient la valeur du composant rouge de cette structure [Color](../../com.aspose.drawing/color).

**Returns:**
int - La valeur du composant rouge de ce [Color](../../com.aspose.drawing/color).
### getG() {#getG--}
```
public final int getG()
```


Obtient la valeur du composant vert de cette structure [Color](../../com.aspose.drawing/color).

**Returns:**
int - La valeur du composant vert de ce [Color](../../com.aspose.drawing/color).
### getB() {#getB--}
```
public final int getB()
```


Obtient la valeur du composant bleu de cette structure [Color](../../com.aspose.drawing/color).

**Returns:**
int - La valeur du composant bleu de ce [Color](../../com.aspose.drawing/color).
### isKnownColor() {#isKnownColor--}
```
public final boolean isKnownColor()
```


Obtient une valeur indiquant si cette structure [Color](../../com.aspose.drawing/color) est une couleur prédéfinie. Les couleurs prédéfinies sont représentées par les éléments de l'énumération [KnownColor](../../com.aspose.drawing/knowncolor).

Valeur : `true` si ce [Color](../../com.aspose.drawing/color) a été créé à partir d'une couleur prédéfinie en utilisant soit la méthode `M:Color.FromName(System.String)`, soit la méthode `M:Color.FromKnownColor(System.Drawing.KnownColor)` ; sinon, `false`.

**Returns:**
boolean
### isEmpty() {#isEmpty--}
```
public final boolean isEmpty()
```


Obtient une valeur indiquant si cette structure [Color](../../com.aspose.drawing/color) n'est pas initialisée.

Valeur : Cette propriété renvoie true si cette couleur n'est pas initialisée ; sinon, false.

**Returns:**
boolean
### isNamedColor() {#isNamedColor--}
```
public final boolean isNamedColor()
```


Obtient une valeur indiquant si cette structure [Color](../../com.aspose.drawing/color) est une couleur nommée ou un membre de l'énumération [KnownColor](../../com.aspose.drawing/knowncolor).

Valeur : `true` si ce [Color](../../com.aspose.drawing/color) a été créé en utilisant soit la méthode `M:Color.FromName(System.String)`, soit la méthode `M:Color.FromKnownColor(System.Drawing.KnownColor)` ; sinon, `false`.

**Returns:**
boolean
### isSystemColor() {#isSystemColor--}
```
public final boolean isSystemColor()
```


Obtient une valeur indiquant si cette structure [Color](../../com.aspose.drawing/color) est une couleur système. Une couleur système est une couleur utilisée dans un élément d'affichage Windows. Les couleurs système sont représentées par les éléments de l'énumération [KnownColor](../../com.aspose.drawing/knowncolor).

Valeur : `true` si ce [Color](../../com.aspose.drawing/color) a été créé à partir d'une couleur système en utilisant soit la méthode `M:Color.FromName(System.String)`, soit la méthode `M:Color.FromKnownColor(System.Drawing.KnownColor)` ; sinon, `false`.

**Returns:**
boolean
### getName() {#getName--}
```
public final String getName()
```


Obtient le nom de cette [Color](../../com.aspose.drawing/color).

**Returns:**
java.lang.String
### fromArgb(int argb) {#fromArgb-int-}
```
public static Color fromArgb(int argb)
```


Crée une structure [Color](../../com.aspose.drawing/color) à partir d'une valeur ARGB de 32 bits.

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| argb | int | Une valeur spécifiant la valeur ARGB 32 bits. |

**Returns:**
[Color](../../com.aspose.drawing/color) - The [Color](../../com.aspose.drawing/color) structure that this method creates.
### fromArgb(int alpha, Color baseColor) {#fromArgb-int-com.aspose.drawing.Color-}
```
public static Color fromArgb(int alpha, Color baseColor)
```


Crée une structure [Color](../../com.aspose.drawing/color) à partir de la structure [Color](../../com.aspose.drawing/color) spécifiée, mais avec la nouvelle valeur alpha spécifiée. Bien que cette méthode autorise le passage d'une valeur 32 bits pour le composant alpha, la valeur est limitée à 8 bits.

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| alpha | int | La valeur alpha pour le nouveau [Color](../../com.aspose.drawing/color). Les valeurs valides sont de 0 à 255. |
| baseColor | [Color](../../com.aspose.drawing/color) | Le [Color](../../com.aspose.drawing/color) à partir duquel créer le nouveau [Color](../../com.aspose.drawing/color). |

**Returns:**
[Color](../../com.aspose.drawing/color) - The [Color](../../com.aspose.drawing/color) that this method creates.
### fromArgb(int red, int green, int blue) {#fromArgb-int-int-int-}
```
public static Color fromArgb(int red, int green, int blue)
```


Crée une structure [Color](../../com.aspose.drawing/color) à partir des valeurs de couleur 8 bits spécifiées (rouge, vert et bleu). La valeur alpha est implicitement 255 (complètement opaque). Bien que cette méthode autorise le passage d'une valeur 32 bits pour chaque composant de couleur, la valeur de chaque composant est limitée à 8 bits.

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| red | int | La valeur du composant rouge pour le nouveau [Color](../../com.aspose.drawing/color). Les valeurs valides sont de 0 à 255. |
| green | int | La valeur du composant vert pour le nouveau [Color](../../com.aspose.drawing/color). Les valeurs valides sont de 0 à 255. |
| blue | int | La valeur du composant bleu pour le nouveau [Color](../../com.aspose.drawing/color). Les valeurs valides sont de 0 à 255. |

**Returns:**
[Color](../../com.aspose.drawing/color) - The [Color](../../com.aspose.drawing/color) that this method creates.
### fromArgb(int alpha, int red, int green, int blue) {#fromArgb-int-int-int-int-}
```
public static Color fromArgb(int alpha, int red, int green, int blue)
```


Crée une structure Color à partir des quatre valeurs de composants ARGB (alpha, rouge, vert et bleu). Bien que cette méthode autorise le passage d'une valeur 32 bits pour chaque composant, la valeur de chaque composant est limitée à 8 bits.

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| alpha | int | Le composant alpha. Les valeurs valides sont de 0 à 255. |
| rouge | int | Le composant rouge. Les valeurs valides sont de 0 à 255. |
| vert | int | Le composant vert. Les valeurs valides sont de 0 à 255. |
| bleu | int | Le composant bleu. Les valeurs valides sont de 0 à 255. |

**Returns:**
[Color](../../com.aspose.drawing/color) - The Color that this method creates.
### fromKnownColor(int color) {#fromKnownColor-int-}
```
public static Color fromKnownColor(int color)
```


Crée une structure [Color](../../com.aspose.drawing/color) à partir de la couleur prédéfinie spécifiée.

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| color | int | Un élément de l'énumération [KnownColor](../../com.aspose.drawing/knowncolor). |

**Returns:**
[Color](../../com.aspose.drawing/color) - The [Color](../../com.aspose.drawing/color) that this method creates.
### fromName(String name) {#fromName-java.lang.String-}
```
public static Color fromName(String name)
```


Crée une structure [Color](../../com.aspose.drawing/color) à partir du nom spécifié d'une couleur prédéfinie.

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| name | java.lang.String | Une chaîne qui est le nom d'une couleur prédéfinie. Les noms valides sont les mêmes que les noms des éléments de l'énumération [KnownColor](../../com.aspose.drawing/knowncolor). |

**Returns:**
[Color](../../com.aspose.drawing/color) - The [Color](../../com.aspose.drawing/color) that this method creates.
### op_Equality(Color left, Color right) {#op-Equality-com.aspose.drawing.Color-com.aspose.drawing.Color-}
```
public static boolean op_Equality(Color left, Color right)
```


Teste si deux structures [Color](../../com.aspose.drawing/color) spécifiées sont équivalentes.

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| left | [Color](../../com.aspose.drawing/color) | Le [Color](../../com.aspose.drawing/color) qui se trouve à gauche de l'opérateur d'égalité. |
| right | [Color](../../com.aspose.drawing/color) | Le [Color](../../com.aspose.drawing/color) qui se trouve à droite de l'opérateur d'égalité. |

**Returns:**
booléen - `true` si les deux structures [Color](../../com.aspose.drawing/color) sont égales ; sinon, `false`.
### op_Inequality(Color left, Color right) {#op-Inequality-com.aspose.drawing.Color-com.aspose.drawing.Color-}
```
public static boolean op_Inequality(Color left, Color right)
```


Teste si deux structures [Color](../../com.aspose.drawing/color) spécifiées sont différentes.

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| left | [Color](../../com.aspose.drawing/color) | Le [Color](../../com.aspose.drawing/color) qui se trouve à gauche de l'opérateur d'inégalité. |
| right | [Color](../../com.aspose.drawing/color) | Le [Color](../../com.aspose.drawing/color) qui se trouve à droite de l'opérateur d'inégalité. |

**Returns:**
booléen - `true` si les deux structures [Color](../../com.aspose.drawing/color) sont différentes ; sinon, `false`.
### equals(Color other) {#equals-com.aspose.drawing.Color-}
```
public final boolean equals(Color other)
```


Teste si la couleur spécifiée est équivalente à cette couleur.

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| other | [Color](../../com.aspose.drawing/color) | La couleur à tester. |

**Returns:**
booléen - `` si la couleur spécifiée est équivalente à cette couleur ; sinon, ``.
### equals(Object obj) {#equals-java.lang.Object-}
```
public boolean equals(Object obj)
```


Teste si l'objet spécifié est équivalent à cette couleur.

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| obj | java.lang.Object | L'objet à tester. |

**Returns:**
booléen - `` si l'objet spécifié est équivalent à cette couleur ; sinon, ``.
### toArgb() {#toArgb--}
```
public final int toArgb()
```


Obtient la valeur ARGB de 32 bits de cette structure Color.

**Returns:**
int - La valeur ARGB 32 bits de ce Color.
### getBrightness() {#getBrightness--}
```
public final float getBrightness()
```


Obtient la valeur de luminosité hue-saturation-brightness (HSB) pour cette structure [Color](../../com.aspose.drawing/color).

**Returns:**
float - La luminosité de ce [Color](../../com.aspose.drawing/color). La luminosité varie de 0.0 à 1.0, où 0.0 représente le noir et 1.0 représente le blanc.
### getHue() {#getHue--}
```
public final float getHue()
```


Obtient la valeur de teinte hue-saturation-brightness (HSB), en degrés, pour cette structure [Color](../../com.aspose.drawing/color).

**Returns:**
float - La teinte, en degrés, de ce java.awt.Color. La teinte est mesurée en degrés, variant de 0.0 à 360.0, dans l'espace colorimétrique HSB.
### getSaturation() {#getSaturation--}
```
public final float getSaturation()
```


Obtient la valeur de saturation hue-saturation-brightness (HSB) de cette structure [Color](../../com.aspose.drawing/color).

**Returns:**
float - La saturation de ce [Color](../../com.aspose.drawing/color). La saturation varie de 0.0 à 1.0, où 0.0 correspond à du gris et 1.0 à la saturation maximale.
### toKnownColor() {#toKnownColor--}
```
public final int toKnownColor()
```


Obtient la valeur [KnownColor](../../com.aspose.drawing/knowncolor) de cette structure [Color](../../com.aspose.drawing/color).

**Returns:**
int - Un élément de l'énumération [KnownColor](../../com.aspose.drawing/knowncolor), si le [Color](../../com.aspose.drawing/color) est créé à partir d'une couleur prédéfinie en utilisant soit la méthode `M:Color.FromName(System.String)` soit la méthode `M:Color.FromKnownColor(KnownColor)` ; sinon, 0.
### toString() {#toString--}
```
public String toString()
```


Renvoie une String qui représente cette instance.

**Returns:**
java.lang.String - Une chaîne qui représente cette instance.
### hashCode() {#hashCode--}
```
public int hashCode()
```


Renvoie un code de hachage pour cette instance.

**Returns:**
int - Un code de hachage pour cette instance, adapté à une utilisation dans les algorithmes de hachage et les structures de données comme une table de hachage.
### isEquals(Color obj1, Color obj2) {#isEquals-com.aspose.drawing.Color-com.aspose.drawing.Color-}
```
public static boolean isEquals(Color obj1, Color obj2)
```




**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| obj1 | [Color](../../com.aspose.drawing/color) |  |
| obj2 | [Color](../../com.aspose.drawing/color) |  |

**Returns:**
boolean
### getEmpty() {#getEmpty--}
```
public static Color getEmpty()
```




**Returns:**
[Color](../../com.aspose.drawing/color)
### CloneTo(Color that) {#CloneTo-com.aspose.drawing.Color-}
```
public void CloneTo(Color that)
```




**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| that | [Color](../../com.aspose.drawing/color) |  |

### Clone() {#Clone--}
```
public Color Clone()
```




**Returns:**
[Color](../../com.aspose.drawing/color)
