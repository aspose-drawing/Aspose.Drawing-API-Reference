---
title: "WmfPlaceableFileHeader"
second_title: "Riferimento API di Aspose.Drawing per Java"
description: "Definisce un metafile posizionabile."
type: docs
weight: 37
url: /it/java/com.aspose.drawing.imaging/wmfplaceablefileheader/
---
**Inheritance:**
java.lang.Object
```
public final class WmfPlaceableFileHeader
```

Definisce un metafile posizionabile. Non ereditabile.
## Costruttori

| Costruttore | Descrizione |
| --- | --- |
| [WmfPlaceableFileHeader()](#WmfPlaceableFileHeader--) |  |
## Metodi

| Metodo | Descrizione |
| --- | --- |
| [getKey()](#getKey--) | Ottiene un valore che indica la presenza di un'intestazione di metafile posizionabile. |
| [setKey(int value)](#setKey-int-) | Imposta un valore che indica la presenza di un'intestazione di metafile posizionabile. |
| [getHmf()](#getHmf--) | Ottiene il handle del metafile in memoria. |
| [setHmf(short value)](#setHmf-short-) | Imposta il handle del metafile in memoria. |
| [getBboxLeft()](#getBboxLeft--) | Ottiene la coordinata x dell'angolo in alto a sinistra del rettangolo di delimitazione dell'immagine metafile sul dispositivo di output. |
| [setBboxLeft(short value)](#setBboxLeft-short-) | Imposta la coordinata x dell'angolo in alto a sinistra del rettangolo di delimitazione dell'immagine metafile sul dispositivo di output. |
| [getBboxTop()](#getBboxTop--) | Ottiene la coordinata y dell'angolo in alto a sinistra del rettangolo di delimitazione dell'immagine metafile sul dispositivo di output. |
| [setBboxTop(short value)](#setBboxTop-short-) | Imposta la coordinata y dell'angolo in alto a sinistra del rettangolo di delimitazione dell'immagine metafile sul dispositivo di output. |
| [getBboxRight()](#getBboxRight--) | Ottiene la coordinata x dell'angolo in basso a destra del rettangolo di delimitazione dell'immagine metafile sul dispositivo di output. |
| [setBboxRight(short value)](#setBboxRight-short-) | Imposta la coordinata x dell'angolo in basso a destra del rettangolo di delimitazione dell'immagine metafile sul dispositivo di output. |
| [getBboxBottom()](#getBboxBottom--) | Ottiene la coordinata y dell'angolo in basso a destra del rettangolo di delimitazione dell'immagine metafile sul dispositivo di output. |
| [setBboxBottom(short value)](#setBboxBottom-short-) | Imposta la coordinata y dell'angolo inferiore destro del rettangolo di delimitazione dell'immagine metafile sul dispositivo di output. |
| [getInch()](#getInch--) | Restituisce il numero di twip per pollice. |
| [setInch(short value)](#setInch-short-) | Imposta il numero di twip per pollice. |
| [getReserved()](#getReserved--) | Riservato. |
| [setReserved(int value)](#setReserved-int-) | Riservato. |
| [getChecksum()](#getChecksum--) | Restituisce il valore di checksum per i precedenti dieci WORD s nell'intestazione. |
| [setChecksum(short value)](#setChecksum-short-) | Imposta il valore di checksum per i precedenti dieci WORD s nell'intestazione. |
### WmfPlaceableFileHeader() {#WmfPlaceableFileHeader--}
```
public WmfPlaceableFileHeader()
```


### getKey() {#getKey--}
```
public int getKey()
```


Ottiene un valore che indica la presenza di un'intestazione di metafile posizionabile.

**Returns:**
int - Un valore che indica la presenza di un'intestazione metafile posizionabile.
### setKey(int value) {#setKey-int-}
```
public void setKey(int value)
```


Imposta un valore che indica la presenza di un'intestazione di metafile posizionabile.

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| value | int | un valore che indica la presenza di un'intestazione metafile posizionabile. |

### getHmf() {#getHmf--}
```
public short getHmf()
```


Ottiene il handle del metafile in memoria.

**Returns:**
short - Il gestore del metafile in memoria.
### setHmf(short value) {#setHmf-short-}
```
public void setHmf(short value)
```


Imposta il handle del metafile in memoria.

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| value | short | il gestore del metafile in memoria. |

### getBboxLeft() {#getBboxLeft--}
```
public short getBboxLeft()
```


Ottiene la coordinata x dell'angolo in alto a sinistra del rettangolo di delimitazione dell'immagine metafile sul dispositivo di output.

**Returns:**
short - La coordinata x dell'angolo superiore sinistro del rettangolo di delimitazione dell'immagine metafile sul dispositivo di output.
### setBboxLeft(short value) {#setBboxLeft-short-}
```
public void setBboxLeft(short value)
```


Imposta la coordinata x dell'angolo in alto a sinistra del rettangolo di delimitazione dell'immagine metafile sul dispositivo di output.

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| value | short | la coordinata x dell'angolo superiore sinistro del rettangolo di delimitazione dell'immagine metafile sul dispositivo di output. |

### getBboxTop() {#getBboxTop--}
```
public short getBboxTop()
```


Ottiene la coordinata y dell'angolo in alto a sinistra del rettangolo di delimitazione dell'immagine metafile sul dispositivo di output.

**Returns:**
short - La coordinata y dell'angolo superiore sinistro del rettangolo di delimitazione dell'immagine metafile sul dispositivo di output.
### setBboxTop(short value) {#setBboxTop-short-}
```
public void setBboxTop(short value)
```


Imposta la coordinata y dell'angolo in alto a sinistra del rettangolo di delimitazione dell'immagine metafile sul dispositivo di output.

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| value | short | la coordinata y dell'angolo superiore sinistro del rettangolo di delimitazione dell'immagine metafile sul dispositivo di output. |

### getBboxRight() {#getBboxRight--}
```
public short getBboxRight()
```


Ottiene la coordinata x dell'angolo in basso a destra del rettangolo di delimitazione dell'immagine metafile sul dispositivo di output.

**Returns:**
short - La coordinata x dell'angolo inferiore destro del rettangolo di delimitazione dell'immagine metafile sul dispositivo di output.
### setBboxRight(short value) {#setBboxRight-short-}
```
public void setBboxRight(short value)
```


Imposta la coordinata x dell'angolo in basso a destra del rettangolo di delimitazione dell'immagine metafile sul dispositivo di output.

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| value | short | la coordinata x dell'angolo inferiore destro del rettangolo di delimitazione dell'immagine metafile sul dispositivo di output. |

### getBboxBottom() {#getBboxBottom--}
```
public short getBboxBottom()
```


Ottiene la coordinata y dell'angolo in basso a destra del rettangolo di delimitazione dell'immagine metafile sul dispositivo di output.

**Returns:**
short - La coordinata y dell'angolo inferiore destro del rettangolo di delimitazione dell'immagine metafile sul dispositivo di output.
### setBboxBottom(short value) {#setBboxBottom-short-}
```
public void setBboxBottom(short value)
```


Imposta la coordinata y dell'angolo inferiore destro del rettangolo di delimitazione dell'immagine metafile sul dispositivo di output.

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| value | short | la coordinata y dell'angolo inferiore destro del rettangolo di delimitazione dell'immagine metafile sul dispositivo di output. |

### getInch() {#getInch--}
```
public short getInch()
```


Restituisce il numero di twip per pollice.

**Returns:**
short - Il numero di twip per pollice.
### setInch(short value) {#setInch-short-}
```
public void setInch(short value)
```


Imposta il numero di twip per pollice.

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| value | short | il numero di twip per pollice. |

### getReserved() {#getReserved--}
```
public int getReserved()
```


Riservato. Non utilizzare.

**Returns:**
int - Riservato. Non utilizzare.
### setReserved(int value) {#setReserved-int-}
```
public void setReserved(int value)
```


Riservato. Non utilizzare.

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| value | int |  |

### getChecksum() {#getChecksum--}
```
public short getChecksum()
```


Restituisce il valore di checksum per i precedenti dieci WORD s nell'intestazione.

**Returns:**
short - Il valore di checksum per i precedenti dieci WORD s nell'intestazione.
### setChecksum(short value) {#setChecksum-short-}
```
public void setChecksum(short value)
```


Imposta il valore di checksum per i precedenti dieci WORD s nell'intestazione.

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| value | short | il valore di checksum per i precedenti dieci WORD s nell'intestazione. |

