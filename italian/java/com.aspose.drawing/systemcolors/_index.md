---
title: "SystemColors"
second_title: "Riferimento API di Aspose.Drawing per Java"
description: "Ogni proprietà della classe è una struttura che è il colore di un elemento di visualizzazione di Windows."
type: docs
weight: 50
url: /it/java/com.aspose.drawing/systemcolors/
---
**Inheritance:**
java.lang.Object
```
public final class SystemColors
```

Ogni proprietà della classe [SystemColors](../../com.aspose.drawing/systemcolors) è una struttura [Color](../../com.aspose.drawing/color) che è il colore di un elemento di visualizzazione di Windows.
## Metodi

| Metodo | Descrizione |
| --- | --- |
| [getActiveBorder()](#getActiveBorder--) | Ottiene una struttura [Color](../../com.aspose.drawing/color) che è il colore del bordo della finestra attiva. |
| [getActiveCaption()](#getActiveCaption--) | Ottiene una struttura [Color](../../com.aspose.drawing/color) che è il colore dello sfondo della barra del titolo della finestra attiva. |
| [getActiveCaptionText()](#getActiveCaptionText--) | Ottiene una struttura [Color](../../com.aspose.drawing/color) che è il colore del testo nella barra del titolo della finestra attiva. |
| [getAppWorkspace()](#getAppWorkspace--) | Ottiene una struttura [Color](../../com.aspose.drawing/color) che è il colore dell'area di lavoro dell'applicazione. |
| [getButtonFace()](#getButtonFace--) | Ottiene una struttura [Color](../../com.aspose.drawing/color) che è il colore di superficie di un elemento 3-D. |
| [getButtonHighlight()](#getButtonHighlight--) | Ottiene una struttura [Color](../../com.aspose.drawing/color) che è il colore di evidenziazione di un elemento 3-D. |
| [getButtonShadow()](#getButtonShadow--) | Ottiene una struttura [Color](../../com.aspose.drawing/color) che è il colore dell'ombra di un elemento 3-D. |
| [getControl()](#getControl--) | Ottiene una struttura [Color](../../com.aspose.drawing/color) che è il colore di superficie di un elemento 3-D. |
| [getControlDark()](#getControlDark--) | Ottiene una struttura [Color](../../com.aspose.drawing/color) che è il colore dell'ombra di un elemento 3-D. |
| [getControlDarkDark()](#getControlDarkDark--) | Ottiene una struttura [Color](../../com.aspose.drawing/color) che è il colore dell'ombra scura di un elemento 3-D. |
| [getControlLight()](#getControlLight--) | Ottiene una struttura [Color](../../com.aspose.drawing/color) che è il colore chiaro di un elemento 3-D. |
| [getControlLightLight()](#getControlLightLight--) | Ottiene una struttura [Color](../../com.aspose.drawing/color) che è il colore di evidenziazione di un elemento 3-D. |
| [getControlText()](#getControlText--) | Ottiene una struttura [Color](../../com.aspose.drawing/color) che è il colore del testo in un elemento 3-D. |
| [getDesktop()](#getDesktop--) | Ottiene una struttura [Color](../../com.aspose.drawing/color) che è il colore del desktop. |
| [getGradientActiveCaption()](#getGradientActiveCaption--) | Ottiene una struttura [Color](../../com.aspose.drawing/color) che è il colore più chiaro nella gradazione di colore della barra del titolo di una finestra attiva. |
| [getGradientInactiveCaption()](#getGradientInactiveCaption--) | Ottiene una struttura [Color](../../com.aspose.drawing/color) che è il colore più chiaro nella gradazione di colore della barra del titolo di una finestra inattiva. |
| [getGrayText()](#getGrayText--) | Ottiene una struttura [Color](../../com.aspose.drawing/color) che è il colore del testo attenuato. |
| [getHighlight()](#getHighlight--) | Ottiene una struttura [Color](../../com.aspose.drawing/color) che è il colore dello sfondo degli elementi selezionati. |
| [getHighlightText()](#getHighlightText--) | Ottiene una struttura [Color](../../com.aspose.drawing/color) che è il colore del testo degli elementi selezionati. |
| [getHotTrack()](#getHotTrack--) | Ottiene una struttura [Color](../../com.aspose.drawing/color) che è il colore usato per designare un elemento hot‑tracked. |
| [getInactiveBorder()](#getInactiveBorder--) | Ottiene una struttura [Color](../../com.aspose.drawing/color) che è il colore del bordo di una finestra inattiva. |
| [getInactiveCaption()](#getInactiveCaption--) | Ottiene una struttura [Color](../../com.aspose.drawing/color) che è il colore dello sfondo della barra del titolo di una finestra inattiva. |
| [getInactiveCaptionText()](#getInactiveCaptionText--) | Ottiene una struttura [Color](../../com.aspose.drawing/color) che è il colore del testo nella barra del titolo di una finestra inattiva. |
| [getInfo()](#getInfo--) | Ottiene una struttura [Color](../../com.aspose.drawing/color) che è il colore dello sfondo di un ToolTip. |
| [getInfoText()](#getInfoText--) | Ottiene una struttura [Color](../../com.aspose.drawing/color) che è il colore del testo di un ToolTip. |
| [getMenu()](#getMenu--) | Ottiene una struttura [Color](../../com.aspose.drawing/color) che è il colore dello sfondo di un menu. |
| [getMenuBar()](#getMenuBar--) | Ottiene una struttura [Color](../../com.aspose.drawing/color) che è il colore dello sfondo di una barra dei menu. |
| [getMenuHighlight()](#getMenuHighlight--) | Ottiene una struttura [Color](../../com.aspose.drawing/color) che è il colore usato per evidenziare gli elementi del menu quando il menu appare come menu piatto. |
| [getMenuText()](#getMenuText--) | Ottiene una struttura [Color](../../com.aspose.drawing/color) che è il colore del testo di un menu. |
| [getScrollBar()](#getScrollBar--) | Ottiene una struttura [Color](../../com.aspose.drawing/color) che è il colore dello sfondo di una barra di scorrimento. |
| [getWindow()](#getWindow--) | Ottiene una struttura [Color](../../com.aspose.drawing/color) che è il colore dello sfondo nell'area client di una finestra. |
| [getWindowFrame()](#getWindowFrame--) | Ottiene una struttura [Color](../../com.aspose.drawing/color) che è il colore della cornice di una finestra. |
| [getWindowText()](#getWindowText--) | Ottiene una struttura [Color](../../com.aspose.drawing/color) che è il colore del testo nell'area client di una finestra. |
### getActiveBorder() {#getActiveBorder--}
```
public static Color getActiveBorder()
```


Ottiene una struttura [Color](../../com.aspose.drawing/color) che è il colore del bordo della finestra attiva.

**Returns:**
[Color](../../com.aspose.drawing/color) - a [Color](../../com.aspose.drawing/color) structure that is the color of the active window's border.
### getActiveCaption() {#getActiveCaption--}
```
public static Color getActiveCaption()
```


Ottiene una struttura [Color](../../com.aspose.drawing/color) che è il colore dello sfondo della barra del titolo della finestra attiva.

**Returns:**
[Color](../../com.aspose.drawing/color) - a [Color](../../com.aspose.drawing/color) structure that is the color of the background of the active window's title bar.
### getActiveCaptionText() {#getActiveCaptionText--}
```
public static Color getActiveCaptionText()
```


Ottiene una struttura [Color](../../com.aspose.drawing/color) che è il colore del testo nella barra del titolo della finestra attiva.

**Returns:**
[Color](../../com.aspose.drawing/color) - a [Color](../../com.aspose.drawing/color) structure that is the color of the text in the active window's title bar.
### getAppWorkspace() {#getAppWorkspace--}
```
public static Color getAppWorkspace()
```


Ottiene una struttura [Color](../../com.aspose.drawing/color) che è il colore dell'area di lavoro dell'applicazione.

**Returns:**
[Color](../../com.aspose.drawing/color) - a [Color](../../com.aspose.drawing/color) structure that is the color of the application workspace.
### getButtonFace() {#getButtonFace--}
```
public static Color getButtonFace()
```


Ottiene una struttura [Color](../../com.aspose.drawing/color) che è il colore di superficie di un elemento 3-D.

**Returns:**
[Color](../../com.aspose.drawing/color) - a [Color](../../com.aspose.drawing/color) structure that is the face color of a 3-D element.
### getButtonHighlight() {#getButtonHighlight--}
```
public static Color getButtonHighlight()
```


Ottiene una struttura [Color](../../com.aspose.drawing/color) che è il colore di evidenziazione di un elemento 3-D.

**Returns:**
[Color](../../com.aspose.drawing/color) - a [Color](../../com.aspose.drawing/color) structure that is the highlight color of a 3-D element.
### getButtonShadow() {#getButtonShadow--}
```
public static Color getButtonShadow()
```


Ottiene una struttura [Color](../../com.aspose.drawing/color) che è il colore dell'ombra di un elemento 3-D.

**Returns:**
[Color](../../com.aspose.drawing/color) - a [Color](../../com.aspose.drawing/color) structure that is the shadow color of a 3-D element.
### getControl() {#getControl--}
```
public static Color getControl()
```


Ottiene una struttura [Color](../../com.aspose.drawing/color) che è il colore di superficie di un elemento 3-D.

**Returns:**
[Color](../../com.aspose.drawing/color) - a [Color](../../com.aspose.drawing/color) structure that is the face color of a 3-D element.
### getControlDark() {#getControlDark--}
```
public static Color getControlDark()
```


Ottiene una struttura [Color](../../com.aspose.drawing/color) che è il colore dell'ombra di un elemento 3-D.

**Returns:**
[Color](../../com.aspose.drawing/color) - a [Color](../../com.aspose.drawing/color) structure that is the shadow color of a 3-D element.
### getControlDarkDark() {#getControlDarkDark--}
```
public static Color getControlDarkDark()
```


Ottiene una struttura [Color](../../com.aspose.drawing/color) che è il colore dell'ombra scura di un elemento 3-D.

**Returns:**
[Color](../../com.aspose.drawing/color) - a [Color](../../com.aspose.drawing/color) structure that is the dark shadow color of a 3-D element.
### getControlLight() {#getControlLight--}
```
public static Color getControlLight()
```


Ottiene una struttura [Color](../../com.aspose.drawing/color) che è il colore chiaro di un elemento 3-D.

**Returns:**
[Color](../../com.aspose.drawing/color) - a [Color](../../com.aspose.drawing/color) structure that is the light color of a 3-D element.
### getControlLightLight() {#getControlLightLight--}
```
public static Color getControlLightLight()
```


Ottiene una struttura [Color](../../com.aspose.drawing/color) che è il colore di evidenziazione di un elemento 3-D.

**Returns:**
[Color](../../com.aspose.drawing/color) - a [Color](../../com.aspose.drawing/color) structure that is the highlight color of a 3-D element.
### getControlText() {#getControlText--}
```
public static Color getControlText()
```


Ottiene una struttura [Color](../../com.aspose.drawing/color) che è il colore del testo in un elemento 3-D.

**Returns:**
[Color](../../com.aspose.drawing/color) - a [Color](../../com.aspose.drawing/color) structure that is the color of text in a 3-D element.
### getDesktop() {#getDesktop--}
```
public static Color getDesktop()
```


Ottiene una struttura [Color](../../com.aspose.drawing/color) che è il colore del desktop.

**Returns:**
[Color](../../com.aspose.drawing/color) - a [Color](../../com.aspose.drawing/color) structure that is the color of the desktop.
### getGradientActiveCaption() {#getGradientActiveCaption--}
```
public static Color getGradientActiveCaption()
```


Ottiene una struttura [Color](../../com.aspose.drawing/color) che è il colore più chiaro nella gradazione di colore della barra del titolo di una finestra attiva.

**Returns:**
[Color](../../com.aspose.drawing/color) - a [Color](../../com.aspose.drawing/color) structure that is the lightest color in the color gradient of an active window's title bar.
### getGradientInactiveCaption() {#getGradientInactiveCaption--}
```
public static Color getGradientInactiveCaption()
```


Ottiene una struttura [Color](../../com.aspose.drawing/color) che è il colore più chiaro nella gradazione di colore della barra del titolo di una finestra inattiva.

**Returns:**
[Color](../../com.aspose.drawing/color) - a [Color](../../com.aspose.drawing/color) structure that is the lightest color in the color gradient of an inactive window's title bar.
### getGrayText() {#getGrayText--}
```
public static Color getGrayText()
```


Ottiene una struttura [Color](../../com.aspose.drawing/color) che è il colore del testo attenuato.

**Returns:**
[Color](../../com.aspose.drawing/color) - a [Color](../../com.aspose.drawing/color) structure that is the color of dimmed text.
### getHighlight() {#getHighlight--}
```
public static Color getHighlight()
```


Ottiene una struttura [Color](../../com.aspose.drawing/color) che è il colore dello sfondo degli elementi selezionati.

**Returns:**
[Color](../../com.aspose.drawing/color) - a [Color](../../com.aspose.drawing/color) structure that is the color of the background of selected items.
### getHighlightText() {#getHighlightText--}
```
public static Color getHighlightText()
```


Ottiene una struttura [Color](../../com.aspose.drawing/color) che è il colore del testo degli elementi selezionati.

**Returns:**
[Color](../../com.aspose.drawing/color) - a [Color](../../com.aspose.drawing/color) structure that is the color of the text of selected items.
### getHotTrack() {#getHotTrack--}
```
public static Color getHotTrack()
```


Ottiene una struttura [Color](../../com.aspose.drawing/color) che è il colore usato per designare un elemento hot‑tracked.

**Returns:**
[Color](../../com.aspose.drawing/color) - a [Color](../../com.aspose.drawing/color) structure that is the color used to designate a hot-tracked item.
### getInactiveBorder() {#getInactiveBorder--}
```
public static Color getInactiveBorder()
```


Ottiene una struttura [Color](../../com.aspose.drawing/color) che è il colore del bordo di una finestra inattiva.

**Returns:**
[Color](../../com.aspose.drawing/color) - a [Color](../../com.aspose.drawing/color) structure that is the color of an inactive window's border.
### getInactiveCaption() {#getInactiveCaption--}
```
public static Color getInactiveCaption()
```


Ottiene una struttura [Color](../../com.aspose.drawing/color) che è il colore dello sfondo della barra del titolo di una finestra inattiva.

**Returns:**
[Color](../../com.aspose.drawing/color) - a [Color](../../com.aspose.drawing/color) structure that is the color of the background of an inactive window's title bar.
### getInactiveCaptionText() {#getInactiveCaptionText--}
```
public static Color getInactiveCaptionText()
```


Ottiene una struttura [Color](../../com.aspose.drawing/color) che è il colore del testo nella barra del titolo di una finestra inattiva.

**Returns:**
[Color](../../com.aspose.drawing/color) - a [Color](../../com.aspose.drawing/color) structure that is the color of the text in an inactive window's title bar.
### getInfo() {#getInfo--}
```
public static Color getInfo()
```


Ottiene una struttura [Color](../../com.aspose.drawing/color) che è il colore dello sfondo di un ToolTip.

**Returns:**
[Color](../../com.aspose.drawing/color) - a [Color](../../com.aspose.drawing/color) structure that is the color of the background of a ToolTip.
### getInfoText() {#getInfoText--}
```
public static Color getInfoText()
```


Ottiene una struttura [Color](../../com.aspose.drawing/color) che è il colore del testo di un ToolTip.

**Returns:**
[Color](../../com.aspose.drawing/color) - a [Color](../../com.aspose.drawing/color) structure that is the color of the text of a ToolTip.
### getMenu() {#getMenu--}
```
public static Color getMenu()
```


Ottiene una struttura [Color](../../com.aspose.drawing/color) che è il colore dello sfondo di un menu.

**Returns:**
[Color](../../com.aspose.drawing/color) - a [Color](../../com.aspose.drawing/color) structure that is the color of a menu's background.
### getMenuBar() {#getMenuBar--}
```
public static Color getMenuBar()
```


Ottiene una struttura [Color](../../com.aspose.drawing/color) che è il colore dello sfondo di una barra dei menu.

**Returns:**
[Color](../../com.aspose.drawing/color) - a [Color](../../com.aspose.drawing/color) structure that is the color of the background of a menu bar.
### getMenuHighlight() {#getMenuHighlight--}
```
public static Color getMenuHighlight()
```


Ottiene una struttura [Color](../../com.aspose.drawing/color) che è il colore usato per evidenziare gli elementi del menu quando il menu appare come menu piatto.

**Returns:**
[Color](../../com.aspose.drawing/color) - a [Color](../../com.aspose.drawing/color) structure that is the color used to highlight menu items when the menu appears as a flat menu.
### getMenuText() {#getMenuText--}
```
public static Color getMenuText()
```


Ottiene una struttura [Color](../../com.aspose.drawing/color) che è il colore del testo di un menu.

**Returns:**
[Color](../../com.aspose.drawing/color) - a [Color](../../com.aspose.drawing/color) structure that is the color of a menu's text.
### getScrollBar() {#getScrollBar--}
```
public static Color getScrollBar()
```


Ottiene una struttura [Color](../../com.aspose.drawing/color) che è il colore dello sfondo di una barra di scorrimento.

**Returns:**
[Color](../../com.aspose.drawing/color) - a [Color](../../com.aspose.drawing/color) structure that is the color of the background of a scroll bar.
### getWindow() {#getWindow--}
```
public static Color getWindow()
```


Ottiene una struttura [Color](../../com.aspose.drawing/color) che è il colore dello sfondo nell'area client di una finestra.

**Returns:**
[Color](../../com.aspose.drawing/color) - a [Color](../../com.aspose.drawing/color) structure that is the color of the background in the client area of a window.
### getWindowFrame() {#getWindowFrame--}
```
public static Color getWindowFrame()
```


Ottiene una struttura [Color](../../com.aspose.drawing/color) che è il colore della cornice di una finestra.

**Returns:**
[Color](../../com.aspose.drawing/color) - a [Color](../../com.aspose.drawing/color) structure that is the color of a window frame.
### getWindowText() {#getWindowText--}
```
public static Color getWindowText()
```


Ottiene una struttura [Color](../../com.aspose.drawing/color) che è il colore del testo nell'area client di una finestra.

**Returns:**
[Color](../../com.aspose.drawing/color) - a [Color](../../com.aspose.drawing/color) structure that is the color of the text in the client area of a window.
