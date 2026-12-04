---
title: "WmfPlaceableFileHeader"
second_title: "Référence de l'API Aspose.Drawing for Java"
description: "Définit un métafichier placable."
type: docs
weight: 37
url: /fr/java/com.aspose.drawing.imaging/wmfplaceablefileheader/
---
**Inheritance:**
java.lang.Object
```
public final class WmfPlaceableFileHeader
```

Définit un métafichier placable. Non héritable.
## Constructeurs

| Constructeur | Description |
| --- | --- |
| [WmfPlaceableFileHeader()](#WmfPlaceableFileHeader--) |  |
## Méthodes

| Méthode | Description |
| --- | --- |
| [getKey()](#getKey--) | Obtient une valeur indiquant la présence d'un en-tête de métafichier placable. |
| [setKey(int value)](#setKey-int-) | Définit une valeur indiquant la présence d'un en-tête de métafichier placable. |
| [getHmf()](#getHmf--) | Obtient le handle du métafichier en mémoire. |
| [setHmf(short value)](#setHmf-short-) | Définit le handle du métafichier en mémoire. |
| [getBboxLeft()](#getBboxLeft--) | Obtient la coordonnée x du coin supérieur gauche du rectangle englobant de l'image du métafichier sur le dispositif de sortie. |
| [setBboxLeft(short value)](#setBboxLeft-short-) | Définit la coordonnée x du coin supérieur gauche du rectangle englobant de l'image du métafichier sur le dispositif de sortie. |
| [getBboxTop()](#getBboxTop--) | Obtient la coordonnée y du coin supérieur gauche du rectangle englobant de l'image du métafichier sur le dispositif de sortie. |
| [setBboxTop(short value)](#setBboxTop-short-) | Définit la coordonnée y du coin supérieur gauche du rectangle englobant de l'image du métafichier sur le dispositif de sortie. |
| [getBboxRight()](#getBboxRight--) | Obtient la coordonnée x du coin inférieur droit du rectangle englobant de l'image du métafichier sur le dispositif de sortie. |
| [setBboxRight(short value)](#setBboxRight-short-) | Définit la coordonnée x du coin inférieur droit du rectangle englobant de l'image du métafichier sur le dispositif de sortie. |
| [getBboxBottom()](#getBboxBottom--) | Obtient la coordonnée y du coin inférieur droit du rectangle englobant de l'image du métafichier sur le dispositif de sortie. |
| [setBboxBottom(short value)](#setBboxBottom-short-) | Définit la coordonnée y du coin inférieur droit du rectangle englobant de l'image métafile sur le dispositif de sortie. |
| [getInch()](#getInch--) | Obtient le nombre de twips par pouce. |
| [setInch(short value)](#setInch-short-) | Définit le nombre de twips par pouce. |
| [getReserved()](#getReserved--) | Réservé. |
| [setReserved(int value)](#setReserved-int-) | Réservé. |
| [getChecksum()](#getChecksum--) | Obtient la valeur de la somme de contrôle pour les dix WORD s précédents dans l'en-tête. |
| [setChecksum(short value)](#setChecksum-short-) | Définit la valeur de la somme de contrôle pour les dix WORD s précédents dans l'en-tête. |
### WmfPlaceableFileHeader() {#WmfPlaceableFileHeader--}
```
public WmfPlaceableFileHeader()
```


### getKey() {#getKey--}
```
public int getKey()
```


Obtient une valeur indiquant la présence d'un en-tête de métafichier placable.

**Returns:**
int - Une valeur indiquant la présence d'un en-tête metafile placable.
### setKey(int value) {#setKey-int-}
```
public void setKey(int value)
```


Définit une valeur indiquant la présence d'un en-tête de métafichier placable.

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| value | int | une valeur indiquant la présence d'un en-tête metafile placable. |

### getHmf() {#getHmf--}
```
public short getHmf()
```


Obtient le handle du métafichier en mémoire.

**Returns:**
short - Le handle du metafile en mémoire.
### setHmf(short value) {#setHmf-short-}
```
public void setHmf(short value)
```


Définit le handle du métafichier en mémoire.

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| value | short | le handle du metafile en mémoire. |

### getBboxLeft() {#getBboxLeft--}
```
public short getBboxLeft()
```


Obtient la coordonnée x du coin supérieur gauche du rectangle englobant de l'image du métafichier sur le dispositif de sortie.

**Returns:**
short - La coordonnée x du coin supérieur gauche du rectangle englobant de l'image metafile sur le dispositif de sortie.
### setBboxLeft(short value) {#setBboxLeft-short-}
```
public void setBboxLeft(short value)
```


Définit la coordonnée x du coin supérieur gauche du rectangle englobant de l'image du métafichier sur le dispositif de sortie.

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| value | short | la coordonnée x du coin supérieur gauche du rectangle englobant de l'image metafile sur le dispositif de sortie. |

### getBboxTop() {#getBboxTop--}
```
public short getBboxTop()
```


Obtient la coordonnée y du coin supérieur gauche du rectangle englobant de l'image du métafichier sur le dispositif de sortie.

**Returns:**
short - La coordonnée y du coin supérieur gauche du rectangle englobant de l'image metafile sur le dispositif de sortie.
### setBboxTop(short value) {#setBboxTop-short-}
```
public void setBboxTop(short value)
```


Définit la coordonnée y du coin supérieur gauche du rectangle englobant de l'image du métafichier sur le dispositif de sortie.

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| value | short | la coordonnée y du coin supérieur gauche du rectangle englobant de l'image metafile sur le dispositif de sortie. |

### getBboxRight() {#getBboxRight--}
```
public short getBboxRight()
```


Obtient la coordonnée x du coin inférieur droit du rectangle englobant de l'image du métafichier sur le dispositif de sortie.

**Returns:**
short - La coordonnée x du coin inférieur droit du rectangle englobant de l'image metafile sur le dispositif de sortie.
### setBboxRight(short value) {#setBboxRight-short-}
```
public void setBboxRight(short value)
```


Définit la coordonnée x du coin inférieur droit du rectangle englobant de l'image du métafichier sur le dispositif de sortie.

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| value | short | la coordonnée x du coin inférieur droit du rectangle englobant de l'image metafile sur le dispositif de sortie. |

### getBboxBottom() {#getBboxBottom--}
```
public short getBboxBottom()
```


Obtient la coordonnée y du coin inférieur droit du rectangle englobant de l'image du métafichier sur le dispositif de sortie.

**Returns:**
short - La coordonnée y du coin inférieur droit du rectangle englobant de l'image metafile sur le dispositif de sortie.
### setBboxBottom(short value) {#setBboxBottom-short-}
```
public void setBboxBottom(short value)
```


Définit la coordonnée y du coin inférieur droit du rectangle englobant de l'image métafile sur le dispositif de sortie.

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| value | short | la coordonnée y du coin inférieur droit du rectangle englobant de l'image metafile sur le dispositif de sortie. |

### getInch() {#getInch--}
```
public short getInch()
```


Obtient le nombre de twips par pouce.

**Returns:**
short - Le nombre de twips par pouce.
### setInch(short value) {#setInch-short-}
```
public void setInch(short value)
```


Définit le nombre de twips par pouce.

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| value | short | le nombre de twips par pouce. |

### getReserved() {#getReserved--}
```
public int getReserved()
```


Réservé. Ne pas utiliser.

**Returns:**
int - Réservé. Ne pas utiliser.
### setReserved(int value) {#setReserved-int-}
```
public void setReserved(int value)
```


Réservé. Ne pas utiliser.

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| value | int |  |

### getChecksum() {#getChecksum--}
```
public short getChecksum()
```


Obtient la valeur de la somme de contrôle pour les dix WORD s précédents dans l'en-tête.

**Returns:**
short - La valeur de la somme de contrôle pour les dix WORD s précédents dans l'en-tête.
### setChecksum(short value) {#setChecksum-short-}
```
public void setChecksum(short value)
```


Définit la valeur de la somme de contrôle pour les dix WORD s précédents dans l'en-tête.

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| value | short | la valeur de la somme de contrôle pour les dix WORD s précédents dans l'en-tête. |

