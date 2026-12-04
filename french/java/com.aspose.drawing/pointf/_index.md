---
title: "PointF"
second_title: "Référence de l'API Aspose.Drawing for Java"
description: "Représente une paire ordonnée de coordonnées x et y à virgule flottante qui définit un point dans un plan à deux dimensions."
type: docs
weight: 37
url: /fr/java/com.aspose.drawing/pointf/
---
**Inheritance:**
java.lang.Object, com.aspose.ms.System.ValueType, com.aspose.ms.lang.Struct

**All Implemented Interfaces:**
com.aspose.ms.System.IEquatable, java.lang.Cloneable
```
public class PointF extends Struct<PointF> implements System.IEquatable<PointF>, Cloneable
```

Représente une paire ordonnée de coordonnées x et y à virgule flottante qui définit un point dans un plan à deux dimensions.
## Constructeurs

| Constructeur | Description |
| --- | --- |
| [PointF()](#PointF--) |  |
| [PointF(float x, float y)](#PointF-float-float-) | Initialise une nouvelle instance de la structure PointF avec les coordonnées spécifiées. |
## Méthodes

| Méthode | Description |
| --- | --- |
| [op_Addition(PointF pt, Size sz)](#op-Addition-com.aspose.drawing.PointF-com.aspose.drawing.Size-) |  |
| [op_Subtraction(PointF pt, Size sz)](#op-Subtraction-com.aspose.drawing.PointF-com.aspose.drawing.Size-) |  |
| [op_Addition(PointF pt, SizeF sz)](#op-Addition-com.aspose.drawing.PointF-com.aspose.drawing.SizeF-) |  |
| [op_Subtraction(PointF pt, SizeF sz)](#op-Subtraction-com.aspose.drawing.PointF-com.aspose.drawing.SizeF-) |  |
| [op_Equality(PointF left, PointF right)](#op-Equality-com.aspose.drawing.PointF-com.aspose.drawing.PointF-) | Compare deux structures [PointF](../../com.aspose.drawing/pointf). |
| [op_Inequality(PointF left, PointF right)](#op-Inequality-com.aspose.drawing.PointF-com.aspose.drawing.PointF-) | Détermine si les coordonnées des points spécifiés ne sont pas égales. |
| [add(PointF orig, Size size)](#add-com.aspose.drawing.PointF-com.aspose.drawing.Size-) | Translater un [PointF](../../com.aspose.drawing/pointf) donné par un [SizeF](../../com.aspose.drawing/sizef) spécifié. |
| [subtract(PointF pt, Size sz)](#subtract-com.aspose.drawing.PointF-com.aspose.drawing.Size-) |  |
| [add(PointF orig, SizeF sizeF)](#add-com.aspose.drawing.PointF-com.aspose.drawing.SizeF-) | Translater un [PointF](../../com.aspose.drawing/pointf) donné par un [SizeF](../../com.aspose.drawing/sizef) spécifié. |
| [subtract(PointF pt, SizeF sz)](#subtract-com.aspose.drawing.PointF-com.aspose.drawing.SizeF-) |  |
| [isEquals(PointF obj1, PointF obj2)](#isEquals-com.aspose.drawing.PointF-com.aspose.drawing.PointF-) |  |
| [getEmpty()](#getEmpty--) |  |
| [isEmpty()](#isEmpty--) | Obtient une valeur indiquant si ce [PointF](../../com.aspose.drawing/pointf) est vide. |
| [getX()](#getX--) | Obtient la coordonnée x de ce PointF. |
| [setX(float value)](#setX-float-) | Définit la coordonnée x de ce PointF. |
| [getY()](#getY--) | Obtient la coordonnée y de ce PointF. |
| [setY(float value)](#setY-float-) | Définit la coordonnée y de ce PointF. |
| [equals(Object obj)](#equals-java.lang.Object-) | Spécifie si ce [PointF](../../com.aspose.drawing/pointf) contient les mêmes coordonnées que l'objet spécifié. |
| [hashCode()](#hashCode--) | Renvoie un code de hachage pour cette instance. |
| [toString()](#toString--) |  |
| [equals(PointF other)](#equals-com.aspose.drawing.PointF-) | Teste si une autre structure [PointF](../../com.aspose.drawing/pointf) a le même emplacement que cette structure [PointF](../../com.aspose.drawing/pointf). |
| [CloneTo(PointF that)](#CloneTo-com.aspose.drawing.PointF-) |  |
| [Clone()](#Clone--) |  |
| [clone()](#clone--) |  |
### PointF() {#PointF--}
```
public PointF()
```


### PointF(float x, float y) {#PointF-float-float-}
```
public PointF(float x, float y)
```


Initialise une nouvelle instance de la structure PointF avec les coordonnées spécifiées.

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| x | float | La position horizontale du point. |
| y | float | La position verticale du point. |

### op_Addition(PointF pt, Size sz) {#op-Addition-com.aspose.drawing.PointF-com.aspose.drawing.Size-}
```
public static PointF op_Addition(PointF pt, Size sz)
```




**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| pt | [PointF](../../com.aspose.drawing/pointf) |  |
| sz | [Size](../../com.aspose.drawing/size) |  |

**Returns:**
[PointF](../../com.aspose.drawing/pointf)
### op_Subtraction(PointF pt, Size sz) {#op-Subtraction-com.aspose.drawing.PointF-com.aspose.drawing.Size-}
```
public static PointF op_Subtraction(PointF pt, Size sz)
```




**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| pt | [PointF](../../com.aspose.drawing/pointf) |  |
| sz | [Size](../../com.aspose.drawing/size) |  |

**Returns:**
[PointF](../../com.aspose.drawing/pointf)
### op_Addition(PointF pt, SizeF sz) {#op-Addition-com.aspose.drawing.PointF-com.aspose.drawing.SizeF-}
```
public static PointF op_Addition(PointF pt, SizeF sz)
```




**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| pt | [PointF](../../com.aspose.drawing/pointf) |  |
| sz | [SizeF](../../com.aspose.drawing/sizef) |  |

**Returns:**
[PointF](../../com.aspose.drawing/pointf)
### op_Subtraction(PointF pt, SizeF sz) {#op-Subtraction-com.aspose.drawing.PointF-com.aspose.drawing.SizeF-}
```
public static PointF op_Subtraction(PointF pt, SizeF sz)
```




**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| pt | [PointF](../../com.aspose.drawing/pointf) |  |
| sz | [SizeF](../../com.aspose.drawing/sizef) |  |

**Returns:**
[PointF](../../com.aspose.drawing/pointf)
### op_Equality(PointF left, PointF right) {#op-Equality-com.aspose.drawing.PointF-com.aspose.drawing.PointF-}
```
public static boolean op_Equality(PointF left, PointF right)
```


Compare deux structures [PointF](../../com.aspose.drawing/pointf). Le résultat indique si les valeurs des propriétés `PointF.X` et `PointF.Y` des deux structures [PointF](../../com.aspose.drawing/pointf) sont égales.

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| left | [PointF](../../com.aspose.drawing/pointf) | Premier [PointF](../../com.aspose.drawing/pointf) à comparer. |
| right | [PointF](../../com.aspose.drawing/pointf) | Deuxième [PointF](../../com.aspose.drawing/pointf) à comparer. |

**Returns:**
booléen - vrai si les valeurs `PointF.X` et `PointF.Y` des structures [PointF](../../com.aspose.drawing/pointf) gauche et droite sont égales ; sinon, faux.
### op_Inequality(PointF left, PointF right) {#op-Inequality-com.aspose.drawing.PointF-com.aspose.drawing.PointF-}
```
public static boolean op_Inequality(PointF left, PointF right)
```


Détermine si les coordonnées des points spécifiés ne sont pas égales.

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| left | [PointF](../../com.aspose.drawing/pointf) | Premier [PointF](../../com.aspose.drawing/pointf) à comparer. |
| right | [PointF](../../com.aspose.drawing/pointf) | Deuxième [PointF](../../com.aspose.drawing/pointf) à comparer. |

**Returns:**
booléen - vrai pour indiquer que les valeurs `PointF.X` et `PointF.Y` de `left` et `right` ne sont pas égales ; sinon, faux.
### add(PointF orig, Size size) {#add-com.aspose.drawing.PointF-com.aspose.drawing.Size-}
```
public static PointF add(PointF orig, Size size)
```


Translater un [PointF](../../com.aspose.drawing/pointf) donné par un [SizeF](../../com.aspose.drawing/sizef) spécifié.

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| orig | [PointF](../../com.aspose.drawing/pointf) | Le [PointF](../../com.aspose.drawing/pointf) à traduire. |
| size | [Size](../../com.aspose.drawing/size) | Le [Size](../../com.aspose.drawing/size) qui spécifie les nombres à ajouter aux coordonnées de `orig`. |

**Returns:**
[PointF](../../com.aspose.drawing/pointf) - The translated [PointF](../../com.aspose.drawing/pointf).
### subtract(PointF pt, Size sz) {#subtract-com.aspose.drawing.PointF-com.aspose.drawing.Size-}
```
public static PointF subtract(PointF pt, Size sz)
```




**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| pt | [PointF](../../com.aspose.drawing/pointf) |  |
| sz | [Size](../../com.aspose.drawing/size) |  |

**Returns:**
[PointF](../../com.aspose.drawing/pointf)
### add(PointF orig, SizeF sizeF) {#add-com.aspose.drawing.PointF-com.aspose.drawing.SizeF-}
```
public static PointF add(PointF orig, SizeF sizeF)
```


Translater un [PointF](../../com.aspose.drawing/pointf) donné par un [SizeF](../../com.aspose.drawing/sizef) spécifié.

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| orig | [PointF](../../com.aspose.drawing/pointf) | Le [PointF](../../com.aspose.drawing/pointf) à traduire. |
| sizeF | [SizeF](../../com.aspose.drawing/sizef) | Le [SizeF](../../com.aspose.drawing/sizef) qui spécifie les nombres à ajouter aux coordonnées de `orig`. |

**Returns:**
[PointF](../../com.aspose.drawing/pointf) - The translated [PointF](../../com.aspose.drawing/pointf).
### subtract(PointF pt, SizeF sz) {#subtract-com.aspose.drawing.PointF-com.aspose.drawing.SizeF-}
```
public static PointF subtract(PointF pt, SizeF sz)
```




**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| pt | [PointF](../../com.aspose.drawing/pointf) |  |
| sz | [SizeF](../../com.aspose.drawing/sizef) |  |

**Returns:**
[PointF](../../com.aspose.drawing/pointf)
### isEquals(PointF obj1, PointF obj2) {#isEquals-com.aspose.drawing.PointF-com.aspose.drawing.PointF-}
```
public static boolean isEquals(PointF obj1, PointF obj2)
```




**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| obj1 | [PointF](../../com.aspose.drawing/pointf) |  |
| obj2 | [PointF](../../com.aspose.drawing/pointf) |  |

**Returns:**
boolean
### getEmpty() {#getEmpty--}
```
public static PointF getEmpty()
```




**Returns:**
[PointF](../../com.aspose.drawing/pointf)
### isEmpty() {#isEmpty--}
```
public final boolean isEmpty()
```


Obtient une valeur indiquant si ce [PointF](../../com.aspose.drawing/pointf) est vide.

**Returns:**
booléen - une valeur indiquant si ce [PointF](../../com.aspose.drawing/pointf) est vide.
### getX() {#getX--}
```
public final float getX()
```


Obtient la coordonnée x de ce PointF.

**Returns:**
float - la coordonnée x de ce PointF.
### setX(float value) {#setX-float-}
```
public final void setX(float value)
```


Définit la coordonnée x de ce PointF.

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| value | float | la coordonnée x de ce PointF. |

### getY() {#getY--}
```
public final float getY()
```


Obtient la coordonnée y de ce PointF.

**Returns:**
float - la coordonnée y de ce PointF.
### setY(float value) {#setY-float-}
```
public final void setY(float value)
```


Définit la coordonnée y de ce PointF.

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| value | float | la coordonnée y de ce PointF. |

### equals(Object obj) {#equals-java.lang.Object-}
```
public boolean equals(Object obj)
```


Spécifie si ce [PointF](../../com.aspose.drawing/pointf) contient les mêmes coordonnées que l'objet spécifié.

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| obj | java.lang.Object | L'Object à tester. |

**Returns:**
booléen - Cette méthode renvoie vrai si `obj` est un [PointF](../../com.aspose.drawing/pointf) et possède les mêmes coordonnées que ce [Point](../../com.aspose.drawing/point).
### hashCode() {#hashCode--}
```
public int hashCode()
```


Renvoie un code de hachage pour cette instance.

**Returns:**
int - Un code de hachage pour cette instance, adapté à une utilisation dans les algorithmes de hachage et les structures de données comme une table de hachage.
### toString() {#toString--}
```
public String toString()
```




**Returns:**
java.lang.String
### equals(PointF other) {#equals-com.aspose.drawing.PointF-}
```
public final boolean equals(PointF other)
```


Teste si une autre structure [PointF](../../com.aspose.drawing/pointf) a le même emplacement que cette structure [PointF](../../com.aspose.drawing/pointf).

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| other | [PointF](../../com.aspose.drawing/pointf) | Autre point à tester |

**Returns:**
booléen - Cette méthode renvoie `true` si une autre structure [PointF](../../com.aspose.drawing/pointf) et ses propriétés X et Y sont égales aux propriétés correspondantes de cette structure [PointF](../../com.aspose.drawing/pointf) ; sinon, `false`.
### CloneTo(PointF that) {#CloneTo-com.aspose.drawing.PointF-}
```
public void CloneTo(PointF that)
```




**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| that | [PointF](../../com.aspose.drawing/pointf) |  |

### Clone() {#Clone--}
```
public PointF Clone()
```




**Returns:**
[PointF](../../com.aspose.drawing/pointf)
### clone() {#clone--}
```
public Object clone()
```




**Returns:**
java.lang.Object
