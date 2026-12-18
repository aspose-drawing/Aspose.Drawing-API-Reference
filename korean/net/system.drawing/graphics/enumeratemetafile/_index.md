---
title: "Graphics 메서드. 지정된 Metafile의 레코드를 하나씩 콜백 메서드에 보내어 지정된 이미지 속성을 사용해 지정된 지점에 표시합니다."
second_title: "Aspose.Drawing for .NET API 참조"
description: "지정된 [`Metafile`](../../../system.drawing.imaging/metafile/)의 레코드를 하나씩 콜백 메서드에 보내어 지정된 이미지 속성을 사용해 지정된 지점에 표시합니다."
type: docs
weight: 460
url: /ko/net/system.drawing/graphics/enumeratemetafile/
---
## EnumerateMetafile(Metafile, PointF, EnumerateMetafileProc, IntPtr, ImageAttributes) {#enumeratemetafile_8}

[`Metafile`](../../../system.drawing.imaging/metafile/)을 열거합니다.

```csharp
public void EnumerateMetafile(Metafile metafile, PointF destPoint, EnumerateMetafileProc callback, 
    IntPtr callbackData, ImageAttributes imageAttr)
```

| Parameter | Type | 설명 |
| --- | --- | --- |
| metafile | Metafile | 그려진 메타파일의 왼쪽 위 모서리 위치를 지정하는 [`PointF`](../../pointf/) 구조체. |
| destPoint | PointF | 메타파일 레코드가 전송되는 메서드를 지정하는 [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) 대리자. |
| callback | EnumerateMetafileProc | 필수이지만 무시되는 내부 포인터입니다. 이 매개변수에 대해 Zero를 전달할 수 있습니다. |
| callbackData | IntPtr | 그려진 이미지에 대한 이미지 속성 정보를 지정하는 [`ImageAttributes`](../../../system.drawing.imaging/imageattributes/). |
| imageAttr | ImageAttributes | 지정된 [`Metafile`](../../../system.drawing.imaging/metafile/)의 레코드를 하나씩 콜백 메서드에 보내어 지정된 지점에 표시합니다. |

### See Also

* class [Metafile](../../../system.drawing.imaging/metafile/)
* struct [PointF](../../pointf/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [ImageAttributes](../../../system.drawing.imaging/imageattributes/)
* class [Graphics](../)
* namespace [System.Drawing](../../graphics/)
* assembly [Aspose.Drawing](../../../)

---

## EnumerateMetafile(Metafile, PointF, EnumerateMetafileProc, IntPtr) {#enumeratemetafile_7}

지정된 [`Metafile`](../../../system.drawing.imaging/metafile/)의 레코드를 하나씩 콜백 메서드에 보내어 지정된 평행사변형에 표시합니다.

```csharp
public void EnumerateMetafile(Metafile metafile, PointF destPoint, EnumerateMetafileProc callback, 
    IntPtr callbackData)
```

| Parameter | Type | 설명 |
| --- | --- | --- |
| metafile | Metafile | 그려진 메타파일의 왼쪽 위 모서리 위치를 지정하는 [`PointF`](../../pointf/) 구조체. |
| destPoint | PointF | 메타파일 레코드가 전송되는 메서드를 지정하는 [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) 대리자. |
| callback | EnumerateMetafileProc | 필수이지만 무시되는 내부 포인터입니다. 이 매개변수에 대해 Zero를 전달할 수 있습니다. |
| callbackData | IntPtr | 그려진 이미지에 대한 이미지 속성 정보를 지정하는 [`ImageAttributes`](../../../system.drawing.imaging/imageattributes/). |

### See Also

* class [Metafile](../../../system.drawing.imaging/metafile/)
* struct [PointF](../../pointf/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [System.Drawing](../../graphics/)
* assembly [Aspose.Drawing](../../../)

---

## EnumerateMetafile(Metafile, PointF[], EnumerateMetafileProc) {#enumeratemetafile_12}

그려진 메타파일의 크기와 위치를 결정하는 평행사변형을 정의하는 세 개의 [`PointF`](../../pointf/) 구조체 배열.

```csharp
public void EnumerateMetafile(Metafile metafile, PointF[] destPoints, 
    EnumerateMetafileProc callback)
```

| Parameter | Type | 설명 |
| --- | --- | --- |
| metafile | Metafile | 그려진 메타파일의 왼쪽 위 모서리 위치를 지정하는 [`PointF`](../../pointf/) 구조체. |
| destPoints | PointF[] | 그려진 메타파일의 왼쪽 위 모서리 위치를 지정하는 [`Point`](../../point/) 구조체. |
| callback | EnumerateMetafileProc | 필수이지만 무시되는 내부 포인터입니다. 이 매개변수에 대해 Zero를 전달할 수 있습니다. |

### See Also

* class [Metafile](../../../system.drawing.imaging/metafile/)
* struct [PointF](../../pointf/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [System.Drawing](../../graphics/)
* assembly [Aspose.Drawing](../../../)

---

## EnumerateMetafile(Metafile, Point, EnumerateMetafileProc) {#enumeratemetafile}

지정된 [`Metafile`](../../../system.drawing.imaging/metafile/)의 레코드를 하나씩 콜백 메서드에 보내어 지정된 평행사변형에 표시합니다.

```csharp
public void EnumerateMetafile(Metafile metafile, Point destPoint, EnumerateMetafileProc callback)
```

| Parameter | Type | 설명 |
| --- | --- | --- |
| metafile | Metafile | 그려진 메타파일의 왼쪽 위 모서리 위치를 지정하는 [`PointF`](../../pointf/) 구조체. |
| destPoint | Point | 지정된 [`Metafile`](../../../system.drawing.imaging/metafile/)의 레코드를 하나씩 콜백 메서드에 보내어 지정된 사각형에 표시합니다. |
| callback | EnumerateMetafileProc | 필수이지만 무시되는 내부 포인터입니다. 이 매개변수에 대해 Zero를 전달할 수 있습니다. |

### See Also

* class [Metafile](../../../system.drawing.imaging/metafile/)
* struct [Point](../../point/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [System.Drawing](../../graphics/)
* assembly [Aspose.Drawing](../../../)

---

## EnumerateMetafile(Metafile, Point, EnumerateMetafileProc, IntPtr) {#enumeratemetafile_1}

지정된 [`Metafile`](../../../system.drawing.imaging/metafile/)의 레코드를 하나씩 콜백 메서드에 보내어 지정된 평행사변형에 표시합니다.

```csharp
public void EnumerateMetafile(Metafile metafile, Point destPoint, EnumerateMetafileProc callback, 
    IntPtr callbackData)
```

| Parameter | Type | 설명 |
| --- | --- | --- |
| metafile | Metafile | 그려진 메타파일의 왼쪽 위 모서리 위치를 지정하는 [`PointF`](../../pointf/) 구조체. |
| destPoint | Point | 지정된 [`Metafile`](../../../system.drawing.imaging/metafile/)의 레코드를 하나씩 콜백 메서드에 보내어 지정된 사각형에 표시합니다. |
| callback | EnumerateMetafileProc | 필수이지만 무시되는 내부 포인터입니다. 이 매개변수에 대해 Zero를 전달할 수 있습니다. |
| callbackData | IntPtr | 그려진 이미지에 대한 이미지 속성 정보를 지정하는 [`ImageAttributes`](../../../system.drawing.imaging/imageattributes/). |

### See Also

* class [Metafile](../../../system.drawing.imaging/metafile/)
* struct [Point](../../point/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [System.Drawing](../../graphics/)
* assembly [Aspose.Drawing](../../../)

---

## EnumerateMetafile(Metafile, Point, EnumerateMetafileProc, IntPtr, ImageAttributes) {#enumeratemetafile_2}

[`Metafile`](../../../system.drawing.imaging/metafile/)을 열거합니다.

```csharp
public void EnumerateMetafile(Metafile metafile, Point destPoint, EnumerateMetafileProc callback, 
    IntPtr callbackData, ImageAttributes imageAttr)
```

| Parameter | Type | 설명 |
| --- | --- | --- |
| metafile | Metafile | 그려진 메타파일의 왼쪽 위 모서리 위치를 지정하는 [`PointF`](../../pointf/) 구조체. |
| destPoint | Point | 지정된 [`Metafile`](../../../system.drawing.imaging/metafile/)의 레코드를 하나씩 콜백 메서드에 보내어 지정된 사각형에 표시합니다. |
| callback | EnumerateMetafileProc | 필수이지만 무시되는 내부 포인터입니다. 이 매개변수에 대해 Zero를 전달할 수 있습니다. |
| callbackData | IntPtr | 그려진 이미지에 대한 이미지 속성 정보를 지정하는 [`ImageAttributes`](../../../system.drawing.imaging/imageattributes/). |
| imageAttr | ImageAttributes | 지정된 [`Metafile`](../../../system.drawing.imaging/metafile/)의 레코드를 하나씩 콜백 메서드에 보내어 지정된 지점에 표시합니다. |

### See Also

* class [Metafile](../../../system.drawing.imaging/metafile/)
* struct [Point](../../point/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [ImageAttributes](../../../system.drawing.imaging/imageattributes/)
* class [Graphics](../)
* namespace [System.Drawing](../../graphics/)
* assembly [Aspose.Drawing](../../../)

---

## EnumerateMetafile(Metafile, RectangleF, EnumerateMetafileProc) {#enumeratemetafile_30}

지정된 [`Metafile`](../../../system.drawing.imaging/metafile/)의 레코드를 하나씩 콜백 메서드에 보내어 지정된 사각형에 표시합니다.

```csharp
public void EnumerateMetafile(Metafile metafile, RectangleF destRect, 
    EnumerateMetafileProc callback)
```

| Parameter | Type | 설명 |
| --- | --- | --- |
| metafile | Metafile | 그려진 메타파일의 왼쪽 위 모서리 위치를 지정하는 [`PointF`](../../pointf/) 구조체. |
| destRect | RectangleF | [`RectangleF`](../../rectanglef/) 구조는 그려진 메타파일의 위치와 크기를 지정합니다. |
| callback | EnumerateMetafileProc | 필수이지만 무시되는 내부 포인터입니다. 이 매개변수에 대해 Zero를 전달할 수 있습니다. |

### See Also

* class [Metafile](../../../system.drawing.imaging/metafile/)
* struct [RectangleF](../../rectanglef/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [System.Drawing](../../graphics/)
* assembly [Aspose.Drawing](../../../)

---

## EnumerateMetafile(Metafile, RectangleF, EnumerateMetafileProc, IntPtr) {#enumeratemetafile_31}

지정된 [`Metafile`](../../../system.drawing.imaging/metafile/)의 레코드를 하나씩 콜백 메서드에 보내어 지정된 사각형에 표시합니다.

```csharp
public void EnumerateMetafile(Metafile metafile, RectangleF destRect, 
    EnumerateMetafileProc callback, IntPtr callbackData)
```

| Parameter | Type | 설명 |
| --- | --- | --- |
| metafile | Metafile | 그려진 메타파일의 왼쪽 위 모서리 위치를 지정하는 [`PointF`](../../pointf/) 구조체. |
| destRect | RectangleF | [`RectangleF`](../../rectanglef/) 구조는 그려진 메타파일의 위치와 크기를 지정합니다. |
| callback | EnumerateMetafileProc | 필수이지만 무시되는 내부 포인터입니다. 이 매개변수에 대해 Zero를 전달할 수 있습니다. |
| callbackData | IntPtr | 그려진 이미지에 대한 이미지 속성 정보를 지정하는 [`ImageAttributes`](../../../system.drawing.imaging/imageattributes/). |

### See Also

* class [Metafile](../../../system.drawing.imaging/metafile/)
* struct [RectangleF](../../rectanglef/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [System.Drawing](../../graphics/)
* assembly [Aspose.Drawing](../../../)

---

## EnumerateMetafile(Metafile, RectangleF, EnumerateMetafileProc, IntPtr, ImageAttributes) {#enumeratemetafile_32}

지정된 [`Metafile`](../../../system.drawing.imaging/metafile/)의 레코드를 하나씩 전송하여, 지정된 사각형에 지정된 이미지 속성을 사용해 표시하도록 콜백 메서드에 전달합니다.

```csharp
public void EnumerateMetafile(Metafile metafile, RectangleF destRect, 
    EnumerateMetafileProc callback, IntPtr callbackData, ImageAttributes imageAttr)
```

| Parameter | Type | 설명 |
| --- | --- | --- |
| metafile | Metafile | 그려진 메타파일의 왼쪽 위 모서리 위치를 지정하는 [`PointF`](../../pointf/) 구조체. |
| destRect | RectangleF | [`RectangleF`](../../rectanglef/) 구조는 그려진 메타파일의 위치와 크기를 지정합니다. |
| callback | EnumerateMetafileProc | 필수이지만 무시되는 내부 포인터입니다. 이 매개변수에 대해 Zero를 전달할 수 있습니다. |
| callbackData | IntPtr | 그려진 이미지에 대한 이미지 속성 정보를 지정하는 [`ImageAttributes`](../../../system.drawing.imaging/imageattributes/). |
| imageAttr | ImageAttributes | 지정된 [`Metafile`](../../../system.drawing.imaging/metafile/)의 레코드를 하나씩 콜백 메서드에 보내어 지정된 지점에 표시합니다. |

### See Also

* class [Metafile](../../../system.drawing.imaging/metafile/)
* struct [RectangleF](../../rectanglef/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [ImageAttributes](../../../system.drawing.imaging/imageattributes/)
* class [Graphics](../)
* namespace [System.Drawing](../../graphics/)
* assembly [Aspose.Drawing](../../../)

---

## EnumerateMetafile(Metafile, Rectangle, EnumerateMetafileProc) {#enumeratemetafile_24}

지정된 [`Metafile`](../../../system.drawing.imaging/metafile/)의 레코드를 하나씩 콜백 메서드에 보내어 지정된 사각형에 표시합니다.

```csharp
public void EnumerateMetafile(Metafile metafile, Rectangle destRect, EnumerateMetafileProc callback)
```

| Parameter | Type | 설명 |
| --- | --- | --- |
| metafile | Metafile | 그려진 메타파일의 왼쪽 위 모서리 위치를 지정하는 [`PointF`](../../pointf/) 구조체. |
| destRect | Rectangle | [`Rectangle`](../../rectangle/) 구조는 그려진 메타파일의 위치와 크기를 지정합니다. |
| callback | EnumerateMetafileProc | 필수이지만 무시되는 내부 포인터입니다. 이 매개변수에 대해 Zero를 전달할 수 있습니다. |

### See Also

* class [Metafile](../../../system.drawing.imaging/metafile/)
* struct [Rectangle](../../rectangle/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [System.Drawing](../../graphics/)
* assembly [Aspose.Drawing](../../../)

---

## EnumerateMetafile(Metafile, PointF, EnumerateMetafileProc) {#enumeratemetafile_6}

지정된 [`Metafile`](../../../system.drawing.imaging/metafile/)의 레코드를 하나씩 콜백 메서드에 보내어 지정된 평행사변형에 표시합니다.

```csharp
public void EnumerateMetafile(Metafile metafile, PointF destPoint, EnumerateMetafileProc callback)
```

| Parameter | Type | 설명 |
| --- | --- | --- |
| metafile | Metafile | 그려진 메타파일의 왼쪽 위 모서리 위치를 지정하는 [`PointF`](../../pointf/) 구조체. |
| destPoint | PointF | 메타파일 레코드가 전송되는 메서드를 지정하는 [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) 대리자. |
| callback | EnumerateMetafileProc | 필수이지만 무시되는 내부 포인터입니다. 이 매개변수에 대해 Zero를 전달할 수 있습니다. |

### See Also

* class [Metafile](../../../system.drawing.imaging/metafile/)
* struct [PointF](../../pointf/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [System.Drawing](../../graphics/)
* assembly [Aspose.Drawing](../../../)

---

## EnumerateMetafile(Metafile, PointF[], EnumerateMetafileProc, IntPtr) {#enumeratemetafile_13}

그려진 메타파일의 크기와 위치를 결정하는 평행사변형을 정의하는 세 개의 [`PointF`](../../pointf/) 구조체 배열.

```csharp
public void EnumerateMetafile(Metafile metafile, PointF[] destPoints, 
    EnumerateMetafileProc callback, IntPtr callbackData)
```

| Parameter | Type | 설명 |
| --- | --- | --- |
| metafile | Metafile | 그려진 메타파일의 왼쪽 위 모서리 위치를 지정하는 [`PointF`](../../pointf/) 구조체. |
| destPoints | PointF[] | 그려진 메타파일의 왼쪽 위 모서리 위치를 지정하는 [`Point`](../../point/) 구조체. |
| callback | EnumerateMetafileProc | 필수이지만 무시되는 내부 포인터입니다. 이 매개변수에 대해 Zero를 전달할 수 있습니다. |
| callbackData | IntPtr | 그려진 이미지에 대한 이미지 속성 정보를 지정하는 [`ImageAttributes`](../../../system.drawing.imaging/imageattributes/). |

### See Also

* class [Metafile](../../../system.drawing.imaging/metafile/)
* struct [PointF](../../pointf/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [System.Drawing](../../graphics/)
* assembly [Aspose.Drawing](../../../)

---

## EnumerateMetafile(Metafile, Point[], EnumerateMetafileProc, IntPtr) {#enumeratemetafile_19}

그려진 메타파일의 크기와 위치를 결정하는 평행사변형을 정의하는 세 개의 [`PointF`](../../pointf/) 구조체 배열.

```csharp
public void EnumerateMetafile(Metafile metafile, Point[] destPoints, 
    EnumerateMetafileProc callback, IntPtr callbackData)
```

| Parameter | Type | 설명 |
| --- | --- | --- |
| metafile | Metafile | 그려진 메타파일의 왼쪽 위 모서리 위치를 지정하는 [`PointF`](../../pointf/) 구조체. |
| destPoints | Point[] | 그려진 메타파일의 크기와 위치를 결정하는 평행사변형을 정의하는 세 개의 [`Point`](../../point/) 구조 배열입니다. |
| callback | EnumerateMetafileProc | 필수이지만 무시되는 내부 포인터입니다. 이 매개변수에 대해 Zero를 전달할 수 있습니다. |
| callbackData | IntPtr | 그려진 이미지에 대한 이미지 속성 정보를 지정하는 [`ImageAttributes`](../../../system.drawing.imaging/imageattributes/). |

### See Also

* class [Metafile](../../../system.drawing.imaging/metafile/)
* struct [Point](../../point/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [System.Drawing](../../graphics/)
* assembly [Aspose.Drawing](../../../)

---

## EnumerateMetafile(Metafile, Point[], EnumerateMetafileProc) {#enumeratemetafile_18}

그려진 메타파일의 크기와 위치를 결정하는 평행사변형을 정의하는 세 개의 [`PointF`](../../pointf/) 구조체 배열.

```csharp
public void EnumerateMetafile(Metafile metafile, Point[] destPoints, EnumerateMetafileProc callback)
```

| Parameter | Type | 설명 |
| --- | --- | --- |
| metafile | Metafile | 그려진 메타파일의 왼쪽 위 모서리 위치를 지정하는 [`PointF`](../../pointf/) 구조체. |
| destPoints | Point[] | 그려진 메타파일의 크기와 위치를 결정하는 평행사변형을 정의하는 세 개의 [`Point`](../../point/) 구조 배열입니다. |
| callback | EnumerateMetafileProc | 필수이지만 무시되는 내부 포인터입니다. 이 매개변수에 대해 Zero를 전달할 수 있습니다. |

### See Also

* class [Metafile](../../../system.drawing.imaging/metafile/)
* struct [Point](../../point/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [System.Drawing](../../graphics/)
* assembly [Aspose.Drawing](../../../)

---

## EnumerateMetafile(Metafile, Point[], Rectangle, GraphicsUnit, EnumerateMetafileProc, IntPtr, ImageAttributes) {#enumeratemetafile_23}

선택된 사각형 내의 레코드를 [`Metafile`](../../../system.drawing.imaging/metafile/)에서 하나씩 전송하여, 지정된 이미지 속성을 사용해 지정된 평행사변형에 표시하도록 콜백 메서드에 전달합니다.

```csharp
public void EnumerateMetafile(Metafile metafile, Point[] destPoints, Rectangle srcRect, 
    GraphicsUnit unit, EnumerateMetafileProc callback, IntPtr callbackData, 
    ImageAttributes imageAttr)
```

| Parameter | Type | 설명 |
| --- | --- | --- |
| metafile | Metafile | 그려진 메타파일의 왼쪽 위 모서리 위치를 지정하는 [`PointF`](../../pointf/) 구조체. |
| destPoints | Point[] | 그려진 메타파일의 크기와 위치를 결정하는 평행사변형을 정의하는 세 개의 [`Point`](../../point/) 구조 배열입니다. |
| srcRect | Rectangle | [`Rectangle`](../../rectangle/) 구조는 메타파일의 왼쪽 위 모서리를 기준으로 그릴 부분을 지정합니다. |
| unit | GraphicsUnit | the[`GraphicsUnit`](../../graphicsunit/) 열거형의 멤버로, *srcRect* 매개변수에 의해 지정된 사각형이 포함하는 메타파일 부분을 결정하는 데 사용되는 측정 단위를 지정합니다. |
| callback | EnumerateMetafileProc | 필수이지만 무시되는 내부 포인터입니다. 이 매개변수에 대해 Zero를 전달할 수 있습니다. |
| callbackData | IntPtr | 그려진 이미지에 대한 이미지 속성 정보를 지정하는 [`ImageAttributes`](../../../system.drawing.imaging/imageattributes/). |
| imageAttr | ImageAttributes | 지정된 [`Metafile`](../../../system.drawing.imaging/metafile/)의 레코드를 하나씩 콜백 메서드에 보내어 지정된 지점에 표시합니다. |

### See Also

* class [Metafile](../../../system.drawing.imaging/metafile/)
* struct [Point](../../point/)
* struct [Rectangle](../../rectangle/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [ImageAttributes](../../../system.drawing.imaging/imageattributes/)
* class [Graphics](../)
* namespace [System.Drawing](../../graphics/)
* assembly [Aspose.Drawing](../../../)

---

## EnumerateMetafile(Metafile, Point[], Rectangle, GraphicsUnit, EnumerateMetafileProc, IntPtr) {#enumeratemetafile_22}

선택된 사각형 내의 레코드를 [`Metafile`](../../../system.drawing.imaging/metafile/)에서 하나씩 전송하여, 지정된 평행사변형에 표시하도록 콜백 메서드에 전달합니다.

```csharp
public void EnumerateMetafile(Metafile metafile, Point[] destPoints, Rectangle srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback, IntPtr callbackData)
```

| Parameter | Type | 설명 |
| --- | --- | --- |
| metafile | Metafile | 그려진 메타파일의 왼쪽 위 모서리 위치를 지정하는 [`PointF`](../../pointf/) 구조체. |
| destPoints | Point[] | 그려진 메타파일의 크기와 위치를 결정하는 평행사변형을 정의하는 세 개의 [`Point`](../../point/) 구조 배열입니다. |
| srcRect | Rectangle | [`Rectangle`](../../rectangle/) 구조는 메타파일의 왼쪽 위 모서리를 기준으로 그릴 부분을 지정합니다. |
| srcUnit | GraphicsUnit | the[`GraphicsUnit`](../../graphicsunit/) 열거형의 멤버로, *srcRect* 매개변수에 의해 지정된 사각형이 포함하는 메타파일 부분을 결정하는 데 사용되는 측정 단위를 지정합니다. |
| callback | EnumerateMetafileProc | 필수이지만 무시되는 내부 포인터입니다. 이 매개변수에 대해 Zero를 전달할 수 있습니다. |
| callbackData | IntPtr | 그려진 이미지에 대한 이미지 속성 정보를 지정하는 [`ImageAttributes`](../../../system.drawing.imaging/imageattributes/). |

### See Also

* class [Metafile](../../../system.drawing.imaging/metafile/)
* struct [Point](../../point/)
* struct [Rectangle](../../rectangle/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [System.Drawing](../../graphics/)
* assembly [Aspose.Drawing](../../../)

---

## EnumerateMetafile(Metafile, Point[], Rectangle, GraphicsUnit, EnumerateMetafileProc) {#enumeratemetafile_21}

선택된 사각형 내의 레코드를 [`Metafile`](../../../system.drawing.imaging/metafile/)에서 하나씩 전송하여, 지정된 평행사변형에 표시하도록 콜백 메서드에 전달합니다.

```csharp
public void EnumerateMetafile(Metafile metafile, Point[] destPoints, Rectangle srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback)
```

| Parameter | Type | 설명 |
| --- | --- | --- |
| metafile | Metafile | 그려진 메타파일의 왼쪽 위 모서리 위치를 지정하는 [`PointF`](../../pointf/) 구조체. |
| destPoints | Point[] | 그려진 메타파일의 크기와 위치를 결정하는 평행사변형을 정의하는 세 개의 [`Point`](../../point/) 구조 배열입니다. |
| srcRect | Rectangle | [`Rectangle`](../../rectangle/) 구조는 메타파일의 왼쪽 위 모서리를 기준으로 그릴 부분을 지정합니다. |
| srcUnit | GraphicsUnit | the[`GraphicsUnit`](../../graphicsunit/) 열거형의 멤버로, *srcRect* 매개변수에 의해 지정된 사각형이 포함하는 메타파일 부분을 결정하는 데 사용되는 측정 단위를 지정합니다. |
| callback | EnumerateMetafileProc | 필수이지만 무시되는 내부 포인터입니다. 이 매개변수에 대해 Zero를 전달할 수 있습니다. |

### See Also

* class [Metafile](../../../system.drawing.imaging/metafile/)
* struct [Point](../../point/)
* struct [Rectangle](../../rectangle/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [System.Drawing](../../graphics/)
* assembly [Aspose.Drawing](../../../)

---

## EnumerateMetafile(Metafile, PointF[], RectangleF, GraphicsUnit, EnumerateMetafileProc, IntPtr, ImageAttributes) {#enumeratemetafile_17}

선택된 사각형 내의 레코드를 [`Metafile`](../../../system.drawing.imaging/metafile/)에서 하나씩 전송하여, 지정된 이미지 속성을 사용해 지정된 평행사변형에 표시하도록 콜백 메서드에 전달합니다.

```csharp
public void EnumerateMetafile(Metafile metafile, PointF[] destPoints, RectangleF srcRect, 
    GraphicsUnit unit, EnumerateMetafileProc callback, IntPtr callbackData, 
    ImageAttributes imageAttr)
```

| Parameter | Type | 설명 |
| --- | --- | --- |
| metafile | Metafile | 그려진 메타파일의 왼쪽 위 모서리 위치를 지정하는 [`PointF`](../../pointf/) 구조체. |
| destPoints | PointF[] | 그려진 메타파일의 왼쪽 위 모서리 위치를 지정하는 [`Point`](../../point/) 구조체. |
| srcRect | RectangleF | [`RectangleF`](../../rectanglef/) 구조는 메타파일의 왼쪽 위 모서리를 기준으로 그릴 부분을 지정합니다. |
| unit | GraphicsUnit | the[`GraphicsUnit`](../../graphicsunit/) 열거형의 멤버로, *srcRect* 매개변수에 의해 지정된 사각형이 포함하는 메타파일 부분을 결정하는 데 사용되는 측정 단위를 지정합니다. |
| callback | EnumerateMetafileProc | 필수이지만 무시되는 내부 포인터입니다. 이 매개변수에 대해 Zero를 전달할 수 있습니다. |
| callbackData | IntPtr | 그려진 이미지에 대한 이미지 속성 정보를 지정하는 [`ImageAttributes`](../../../system.drawing.imaging/imageattributes/). |
| imageAttr | ImageAttributes | 지정된 [`Metafile`](../../../system.drawing.imaging/metafile/)의 레코드를 하나씩 콜백 메서드에 보내어 지정된 지점에 표시합니다. |

### See Also

* class [Metafile](../../../system.drawing.imaging/metafile/)
* struct [PointF](../../pointf/)
* struct [RectangleF](../../rectanglef/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [ImageAttributes](../../../system.drawing.imaging/imageattributes/)
* class [Graphics](../)
* namespace [System.Drawing](../../graphics/)
* assembly [Aspose.Drawing](../../../)

---

## EnumerateMetafile(Metafile, PointF[], RectangleF, GraphicsUnit, EnumerateMetafileProc, IntPtr) {#enumeratemetafile_16}

선택된 사각형 내의 레코드를 [`Metafile`](../../../system.drawing.imaging/metafile/)에서 하나씩 전송하여, 지정된 평행사변형에 표시하도록 콜백 메서드에 전달합니다.

```csharp
public void EnumerateMetafile(Metafile metafile, PointF[] destPoints, RectangleF srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback, IntPtr callbackData)
```

| Parameter | Type | 설명 |
| --- | --- | --- |
| metafile | Metafile | 그려진 메타파일의 왼쪽 위 모서리 위치를 지정하는 [`PointF`](../../pointf/) 구조체. |
| destPoints | PointF[] | 그려진 메타파일의 왼쪽 위 모서리 위치를 지정하는 [`Point`](../../point/) 구조체. |
| srcRect | RectangleF | [`RectangleF`](../../rectanglef/) 구조는 메타파일의 왼쪽 위 모서리를 기준으로 그릴 부분을 지정합니다. |
| srcUnit | GraphicsUnit | the[`GraphicsUnit`](../../graphicsunit/) 열거형의 멤버로, *srcRect* 매개변수에 의해 지정된 사각형이 포함하는 메타파일 부분을 결정하는 데 사용되는 측정 단위를 지정합니다. |
| callback | EnumerateMetafileProc | 필수이지만 무시되는 내부 포인터입니다. 이 매개변수에 대해 Zero를 전달할 수 있습니다. |
| callbackData | IntPtr | 그려진 이미지에 대한 이미지 속성 정보를 지정하는 [`ImageAttributes`](../../../system.drawing.imaging/imageattributes/). |

### See Also

* class [Metafile](../../../system.drawing.imaging/metafile/)
* struct [PointF](../../pointf/)
* struct [RectangleF](../../rectanglef/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [System.Drawing](../../graphics/)
* assembly [Aspose.Drawing](../../../)

---

## EnumerateMetafile(Metafile, PointF[], RectangleF, GraphicsUnit, EnumerateMetafileProc) {#enumeratemetafile_15}

선택된 사각형 내의 레코드를 S[`Metafile`](../../../system.drawing.imaging/metafile/)에서 하나씩 전송하여, 지정된 평행사변형에 표시하도록 콜백 메서드에 전달합니다.

```csharp
public void EnumerateMetafile(Metafile metafile, PointF[] destPoints, RectangleF srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback)
```

| Parameter | Type | 설명 |
| --- | --- | --- |
| metafile | Metafile | 그려진 메타파일의 왼쪽 위 모서리 위치를 지정하는 [`PointF`](../../pointf/) 구조체. |
| destPoints | PointF[] | 그려진 메타파일의 왼쪽 위 모서리 위치를 지정하는 [`Point`](../../point/) 구조체. |
| srcRect | RectangleF | [`RectangleF`](../../rectanglef/) 구조는 메타파일의 왼쪽 위 모서리를 기준으로 그릴 부분을 지정합니다. |
| srcUnit | GraphicsUnit | the[`GraphicsUnit`](../../graphicsunit/) 열거형의 멤버로, *srcRect* 매개변수에 의해 지정된 사각형이 포함하는 메타파일 부분을 결정하는 데 사용되는 측정 단위를 지정합니다. |
| callback | EnumerateMetafileProc | 필수이지만 무시되는 내부 포인터입니다. 이 매개변수에 대해 Zero를 전달할 수 있습니다. |

### See Also

* class [Metafile](../../../system.drawing.imaging/metafile/)
* struct [PointF](../../pointf/)
* struct [RectangleF](../../rectanglef/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [System.Drawing](../../graphics/)
* assembly [Aspose.Drawing](../../../)

---

## EnumerateMetafile(Metafile, Rectangle, Rectangle, GraphicsUnit, EnumerateMetafileProc, IntPtr, ImageAttributes) {#enumeratemetafile_29}

선택된 사각형의 레코드를 [`Metafile`](../../../system.drawing.imaging/metafile/)에서 하나씩 전송하여, 지정된 이미지 속성을 사용해 지정된 사각형에 표시하도록 콜백 메서드에 전달합니다.

```csharp
public void EnumerateMetafile(Metafile metafile, Rectangle destRect, Rectangle srcRect, 
    GraphicsUnit unit, EnumerateMetafileProc callback, IntPtr callbackData, 
    ImageAttributes imageAttr)
```

| Parameter | Type | 설명 |
| --- | --- | --- |
| metafile | Metafile | 그려진 메타파일의 왼쪽 위 모서리 위치를 지정하는 [`PointF`](../../pointf/) 구조체. |
| destRect | Rectangle | [`Rectangle`](../../rectangle/) 구조는 그려진 메타파일의 위치와 크기를 지정합니다. |
| srcRect | Rectangle | [`Rectangle`](../../rectangle/) 구조는 메타파일의 왼쪽 위 모서리를 기준으로 그릴 부분을 지정합니다. |
| unit | GraphicsUnit | the[`GraphicsUnit`](../../graphicsunit/) 열거형의 멤버로, *srcRect* 매개변수에 의해 지정된 사각형이 포함하는 메타파일 부분을 결정하는 데 사용되는 측정 단위를 지정합니다. |
| callback | EnumerateMetafileProc | 필수이지만 무시되는 내부 포인터입니다. 이 매개변수에 대해 Zero를 전달할 수 있습니다. |
| callbackData | IntPtr | 그려진 이미지에 대한 이미지 속성 정보를 지정하는 [`ImageAttributes`](../../../system.drawing.imaging/imageattributes/). |
| imageAttr | ImageAttributes | 지정된 [`Metafile`](../../../system.drawing.imaging/metafile/)의 레코드를 하나씩 콜백 메서드에 보내어 지정된 지점에 표시합니다. |

### See Also

* class [Metafile](../../../system.drawing.imaging/metafile/)
* struct [Rectangle](../../rectangle/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [ImageAttributes](../../../system.drawing.imaging/imageattributes/)
* class [Graphics](../)
* namespace [System.Drawing](../../graphics/)
* assembly [Aspose.Drawing](../../../)

---

## EnumerateMetafile(Metafile, Rectangle, Rectangle, GraphicsUnit, EnumerateMetafileProc, IntPtr) {#enumeratemetafile_28}

선택된 사각형의 레코드를 [`Metafile`](../../../system.drawing.imaging/metafile/)에서 하나씩 전송하여, 지정된 사각형에 표시하도록 콜백 메서드에 전달합니다.

```csharp
public void EnumerateMetafile(Metafile metafile, Rectangle destRect, Rectangle srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback, IntPtr callbackData)
```

| Parameter | Type | 설명 |
| --- | --- | --- |
| metafile | Metafile | 그려진 메타파일의 왼쪽 위 모서리 위치를 지정하는 [`PointF`](../../pointf/) 구조체. |
| destRect | Rectangle | [`Rectangle`](../../rectangle/) 구조는 그려진 메타파일의 위치와 크기를 지정합니다. |
| srcRect | Rectangle | [`Rectangle`](../../rectangle/) 구조는 메타파일의 왼쪽 위 모서리를 기준으로 그릴 부분을 지정합니다. |
| srcUnit | GraphicsUnit | the[`GraphicsUnit`](../../graphicsunit/) 열거형의 멤버로, *srcRect* 매개변수에 의해 지정된 사각형이 포함하는 메타파일 부분을 결정하는 데 사용되는 측정 단위를 지정합니다. |
| callback | EnumerateMetafileProc | 필수이지만 무시되는 내부 포인터입니다. 이 매개변수에 대해 Zero를 전달할 수 있습니다. |
| callbackData | IntPtr | 그려진 이미지에 대한 이미지 속성 정보를 지정하는 [`ImageAttributes`](../../../system.drawing.imaging/imageattributes/). |

### See Also

* class [Metafile](../../../system.drawing.imaging/metafile/)
* struct [Rectangle](../../rectangle/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [System.Drawing](../../graphics/)
* assembly [Aspose.Drawing](../../../)

---

## EnumerateMetafile(Metafile, Rectangle, Rectangle, GraphicsUnit, EnumerateMetafileProc) {#enumeratemetafile_27}

선택된 사각형의 레코드를 [`Metafile`](../../../system.drawing.imaging/metafile/)에서 하나씩 전송하여, 지정된 사각형에 표시하도록 콜백 메서드에 전달합니다.

```csharp
public void EnumerateMetafile(Metafile metafile, Rectangle destRect, Rectangle srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback)
```

| Parameter | Type | 설명 |
| --- | --- | --- |
| metafile | Metafile | 그려진 메타파일의 왼쪽 위 모서리 위치를 지정하는 [`PointF`](../../pointf/) 구조체. |
| destRect | Rectangle | [`Rectangle`](../../rectangle/) 구조는 그려진 메타파일의 위치와 크기를 지정합니다. |
| srcRect | Rectangle | [`Rectangle`](../../rectangle/) 구조는 메타파일의 왼쪽 위 모서리를 기준으로 그릴 부분을 지정합니다. |
| srcUnit | GraphicsUnit | the[`GraphicsUnit`](../../graphicsunit/) 열거형의 멤버로, *srcRect* 매개변수에 의해 지정된 사각형이 포함하는 메타파일 부분을 결정하는 데 사용되는 측정 단위를 지정합니다. |
| callback | EnumerateMetafileProc | 필수이지만 무시되는 내부 포인터입니다. 이 매개변수에 대해 Zero를 전달할 수 있습니다. |

### See Also

* class [Metafile](../../../system.drawing.imaging/metafile/)
* struct [Rectangle](../../rectangle/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [System.Drawing](../../graphics/)
* assembly [Aspose.Drawing](../../../)

---

## EnumerateMetafile(Metafile, PointF[], EnumerateMetafileProc, IntPtr, ImageAttributes) {#enumeratemetafile_14}

지정된 [`Metafile`](../../../system.drawing.imaging/metafile/)의 레코드를 하나씩 전송하여, 지정된 이미지 속성을 사용해 지정된 평행사변형에 표시하도록 콜백 메서드에 전달합니다.

```csharp
public void EnumerateMetafile(Metafile metafile, PointF[] destPoints, 
    EnumerateMetafileProc callback, IntPtr callbackData, ImageAttributes imageAttr)
```

| Parameter | Type | 설명 |
| --- | --- | --- |
| metafile | Metafile | 그려진 메타파일의 왼쪽 위 모서리 위치를 지정하는 [`PointF`](../../pointf/) 구조체. |
| destPoints | PointF[] | 그려진 메타파일의 왼쪽 위 모서리 위치를 지정하는 [`Point`](../../point/) 구조체. |
| callback | EnumerateMetafileProc | 필수이지만 무시되는 내부 포인터입니다. 이 매개변수에 대해 Zero를 전달할 수 있습니다. |
| callbackData | IntPtr | 그려진 이미지에 대한 이미지 속성 정보를 지정하는 [`ImageAttributes`](../../../system.drawing.imaging/imageattributes/). |
| imageAttr | ImageAttributes | 지정된 [`Metafile`](../../../system.drawing.imaging/metafile/)의 레코드를 하나씩 콜백 메서드에 보내어 지정된 지점에 표시합니다. |

### See Also

* class [Metafile](../../../system.drawing.imaging/metafile/)
* struct [PointF](../../pointf/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [ImageAttributes](../../../system.drawing.imaging/imageattributes/)
* class [Graphics](../)
* namespace [System.Drawing](../../graphics/)
* assembly [Aspose.Drawing](../../../)

---

## EnumerateMetafile(Metafile, RectangleF, RectangleF, GraphicsUnit, EnumerateMetafileProc, IntPtr, ImageAttributes) {#enumeratemetafile_35}

선택된 사각형의 레코드를 [`Metafile`](../../../system.drawing.imaging/metafile/)에서 하나씩 전송하여, 지정된 이미지 속성을 사용해 지정된 사각형에 표시하도록 콜백 메서드에 전달합니다.

```csharp
public void EnumerateMetafile(Metafile metafile, RectangleF destRect, RectangleF srcRect, 
    GraphicsUnit unit, EnumerateMetafileProc callback, IntPtr callbackData, 
    ImageAttributes imageAttr)
```

| Parameter | Type | 설명 |
| --- | --- | --- |
| metafile | Metafile | 그려진 메타파일의 왼쪽 위 모서리 위치를 지정하는 [`PointF`](../../pointf/) 구조체. |
| destRect | RectangleF | [`RectangleF`](../../rectanglef/) 구조는 그려진 메타파일의 위치와 크기를 지정합니다. |
| srcRect | RectangleF | [`RectangleF`](../../rectanglef/) 구조는 메타파일의 왼쪽 위 모서리를 기준으로 그릴 부분을 지정합니다. |
| unit | GraphicsUnit | the[`GraphicsUnit`](../../graphicsunit/) 열거형의 멤버로, *srcRect* 매개변수에 의해 지정된 사각형이 포함하는 메타파일 부분을 결정하는 데 사용되는 측정 단위를 지정합니다. |
| callback | EnumerateMetafileProc | 필수이지만 무시되는 내부 포인터입니다. 이 매개변수에 대해 Zero를 전달할 수 있습니다. |
| callbackData | IntPtr | 그려진 이미지에 대한 이미지 속성 정보를 지정하는 [`ImageAttributes`](../../../system.drawing.imaging/imageattributes/). |
| imageAttr | ImageAttributes | 지정된 [`Metafile`](../../../system.drawing.imaging/metafile/)의 레코드를 하나씩 콜백 메서드에 보내어 지정된 지점에 표시합니다. |

### See Also

* class [Metafile](../../../system.drawing.imaging/metafile/)
* struct [RectangleF](../../rectanglef/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [ImageAttributes](../../../system.drawing.imaging/imageattributes/)
* class [Graphics](../)
* namespace [System.Drawing](../../graphics/)
* assembly [Aspose.Drawing](../../../)

---

## EnumerateMetafile(Metafile, RectangleF, RectangleF, GraphicsUnit, EnumerateMetafileProc) {#enumeratemetafile_33}

선택된 사각형의 레코드를 [`Metafile`](../../../system.drawing.imaging/metafile/)에서 하나씩 전송하여, 지정된 사각형에 표시하도록 콜백 메서드에 전달합니다.

```csharp
public void EnumerateMetafile(Metafile metafile, RectangleF destRect, RectangleF srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback)
```

| Parameter | Type | 설명 |
| --- | --- | --- |
| metafile | Metafile | 그려진 메타파일의 왼쪽 위 모서리 위치를 지정하는 [`PointF`](../../pointf/) 구조체. |
| destRect | RectangleF | [`RectangleF`](../../rectanglef/) 구조는 그려진 메타파일의 위치와 크기를 지정합니다. |
| srcRect | RectangleF | [`RectangleF`](../../rectanglef/) 구조는 메타파일의 왼쪽 위 모서리를 기준으로 그릴 부분을 지정합니다. |
| srcUnit | GraphicsUnit | the[`GraphicsUnit`](../../graphicsunit/) 열거형의 멤버로, *srcRect* 매개변수에 의해 지정된 사각형이 포함하는 메타파일 부분을 결정하는 데 사용되는 측정 단위를 지정합니다. |
| callback | EnumerateMetafileProc | 필수이지만 무시되는 내부 포인터입니다. 이 매개변수에 대해 Zero를 전달할 수 있습니다. |

### See Also

* class [Metafile](../../../system.drawing.imaging/metafile/)
* struct [RectangleF](../../rectanglef/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [System.Drawing](../../graphics/)
* assembly [Aspose.Drawing](../../../)

---

## EnumerateMetafile(Metafile, Point, Rectangle, GraphicsUnit, EnumerateMetafileProc, IntPtr, ImageAttributes) {#enumeratemetafile_5}

선택된 사각형 내의 레코드를 [`Metafile`](../../../system.drawing.imaging/metafile/)에서 하나씩 전송하여, 지정된 이미지 속성을 사용해 지정된 지점에 표시하도록 콜백 메서드에 전달합니다.

```csharp
public void EnumerateMetafile(Metafile metafile, Point destPoint, Rectangle srcRect, 
    GraphicsUnit unit, EnumerateMetafileProc callback, IntPtr callbackData, 
    ImageAttributes imageAttr)
```

| Parameter | Type | 설명 |
| --- | --- | --- |
| metafile | Metafile | 그려진 메타파일의 왼쪽 위 모서리 위치를 지정하는 [`PointF`](../../pointf/) 구조체. |
| destPoint | Point | 지정된 [`Metafile`](../../../system.drawing.imaging/metafile/)의 레코드를 하나씩 콜백 메서드에 보내어 지정된 사각형에 표시합니다. |
| srcRect | Rectangle | [`Rectangle`](../../rectangle/) 구조는 메타파일의 왼쪽 위 모서리를 기준으로 그릴 부분을 지정합니다. |
| unit | GraphicsUnit | the[`GraphicsUnit`](../../graphicsunit/) 열거형의 멤버로, *srcRect* 매개변수에 의해 지정된 사각형이 포함하는 메타파일 부분을 결정하는 데 사용되는 측정 단위를 지정합니다. |
| callback | EnumerateMetafileProc | 필수이지만 무시되는 내부 포인터입니다. 이 매개변수에 대해 Zero를 전달할 수 있습니다. |
| callbackData | IntPtr | 그려진 이미지에 대한 이미지 속성 정보를 지정하는 [`ImageAttributes`](../../../system.drawing.imaging/imageattributes/). |
| imageAttr | ImageAttributes | 지정된 [`Metafile`](../../../system.drawing.imaging/metafile/)의 레코드를 하나씩 콜백 메서드에 보내어 지정된 지점에 표시합니다. |

### See Also

* class [Metafile](../../../system.drawing.imaging/metafile/)
* struct [Point](../../point/)
* struct [Rectangle](../../rectangle/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [ImageAttributes](../../../system.drawing.imaging/imageattributes/)
* class [Graphics](../)
* namespace [System.Drawing](../../graphics/)
* assembly [Aspose.Drawing](../../../)

---

## EnumerateMetafile(Metafile, Point, Rectangle, GraphicsUnit, EnumerateMetafileProc, IntPtr) {#enumeratemetafile_4}

선택된 사각형 내의 레코드를 [`Metafile`](../../../system.drawing.imaging/metafile/)에서 하나씩 전송하여, 지정된 지점에 표시하도록 콜백 메서드에 전달합니다.

```csharp
public void EnumerateMetafile(Metafile metafile, Point destPoint, Rectangle srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback, IntPtr callbackData)
```

| Parameter | Type | 설명 |
| --- | --- | --- |
| metafile | Metafile | 그려진 메타파일의 왼쪽 위 모서리 위치를 지정하는 [`PointF`](../../pointf/) 구조체. |
| destPoint | Point | 지정된 [`Metafile`](../../../system.drawing.imaging/metafile/)의 레코드를 하나씩 콜백 메서드에 보내어 지정된 사각형에 표시합니다. |
| srcRect | Rectangle | [`Rectangle`](../../rectangle/) 구조는 메타파일의 왼쪽 위 모서리를 기준으로 그릴 부분을 지정합니다. |
| srcUnit | GraphicsUnit | the[`GraphicsUnit`](../../graphicsunit/) 열거형의 멤버로, *srcRect* 매개변수에 의해 지정된 사각형이 포함하는 메타파일 부분을 결정하는 데 사용되는 측정 단위를 지정합니다. |
| callback | EnumerateMetafileProc | 필수이지만 무시되는 내부 포인터입니다. 이 매개변수에 대해 Zero를 전달할 수 있습니다. |
| callbackData | IntPtr | 그려진 이미지에 대한 이미지 속성 정보를 지정하는 [`ImageAttributes`](../../../system.drawing.imaging/imageattributes/). |

### See Also

* class [Metafile](../../../system.drawing.imaging/metafile/)
* struct [Point](../../point/)
* struct [Rectangle](../../rectangle/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [System.Drawing](../../graphics/)
* assembly [Aspose.Drawing](../../../)

---

## EnumerateMetafile(Metafile, Point, Rectangle, GraphicsUnit, EnumerateMetafileProc) {#enumeratemetafile_3}

선택된 사각형 내의 레코드를 [`Metafile`](../../../system.drawing.imaging/metafile/)에서 하나씩 전송하여, 지정된 지점에 표시하도록 콜백 메서드에 전달합니다.

```csharp
public void EnumerateMetafile(Metafile metafile, Point destPoint, Rectangle srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback)
```

| Parameter | Type | 설명 |
| --- | --- | --- |
| metafile | Metafile | 그려진 메타파일의 왼쪽 위 모서리 위치를 지정하는 [`PointF`](../../pointf/) 구조체. |
| destPoint | Point | 지정된 [`Metafile`](../../../system.drawing.imaging/metafile/)의 레코드를 하나씩 콜백 메서드에 보내어 지정된 사각형에 표시합니다. |
| srcRect | Rectangle | [`Rectangle`](../../rectangle/) 구조는 메타파일의 왼쪽 위 모서리를 기준으로 그릴 부분을 지정합니다. |
| srcUnit | GraphicsUnit | the[`GraphicsUnit`](../../graphicsunit/) 열거형의 멤버로, *srcRect* 매개변수에 의해 지정된 사각형이 포함하는 메타파일 부분을 결정하는 데 사용되는 측정 단위를 지정합니다. |
| callback | EnumerateMetafileProc | 필수이지만 무시되는 내부 포인터입니다. 이 매개변수에 대해 Zero를 전달할 수 있습니다. |

### See Also

* class [Metafile](../../../system.drawing.imaging/metafile/)
* struct [Point](../../point/)
* struct [Rectangle](../../rectangle/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [System.Drawing](../../graphics/)
* assembly [Aspose.Drawing](../../../)

---

## EnumerateMetafile(Metafile, Rectangle, EnumerateMetafileProc, IntPtr) {#enumeratemetafile_25}

지정된 [`Metafile`](../../../system.drawing.imaging/metafile/)의 레코드를 하나씩 콜백 메서드에 보내어 지정된 사각형에 표시합니다.

```csharp
public void EnumerateMetafile(Metafile metafile, Rectangle destRect, 
    EnumerateMetafileProc callback, IntPtr callbackData)
```

| Parameter | Type | 설명 |
| --- | --- | --- |
| metafile | Metafile | 그려진 메타파일의 왼쪽 위 모서리 위치를 지정하는 [`PointF`](../../pointf/) 구조체. |
| destRect | Rectangle | [`RectangleF`](../../rectanglef/) 구조는 그려진 메타파일의 위치와 크기를 지정합니다. |
| callback | EnumerateMetafileProc | 필수이지만 무시되는 내부 포인터입니다. 이 매개변수에 대해 Zero를 전달할 수 있습니다. |
| callbackData | IntPtr | 그려진 이미지에 대한 이미지 속성 정보를 지정하는 [`ImageAttributes`](../../../system.drawing.imaging/imageattributes/). |

### See Also

* class [Metafile](../../../system.drawing.imaging/metafile/)
* struct [Rectangle](../../rectangle/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [System.Drawing](../../graphics/)
* assembly [Aspose.Drawing](../../../)

---

## EnumerateMetafile(Metafile, PointF, RectangleF, GraphicsUnit, EnumerateMetafileProc, IntPtr, ImageAttributes) {#enumeratemetafile_11}

선택된 사각형 내의 레코드를 [`Metafile`](../../../system.drawing.imaging/metafile/)에서 하나씩 전송하여, 지정된 이미지 속성을 사용해 지정된 지점에 표시하도록 콜백 메서드에 전달합니다.

```csharp
public void EnumerateMetafile(Metafile metafile, PointF destPoint, RectangleF srcRect, 
    GraphicsUnit unit, EnumerateMetafileProc callback, IntPtr callbackData, 
    ImageAttributes imageAttr)
```

| Parameter | Type | 설명 |
| --- | --- | --- |
| metafile | Metafile | 그려진 메타파일의 왼쪽 위 모서리 위치를 지정하는 [`PointF`](../../pointf/) 구조체. |
| destPoint | PointF | 메타파일 레코드가 전송되는 메서드를 지정하는 [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) 대리자. |
| srcRect | RectangleF | [`RectangleF`](../../rectanglef/) 구조는 메타파일의 왼쪽 위 모서리를 기준으로 그릴 부분을 지정합니다. |
| unit | GraphicsUnit | the[`GraphicsUnit`](../../graphicsunit/) 열거형의 멤버로, *srcRect* 매개변수에 의해 지정된 사각형이 포함하는 메타파일 부분을 결정하는 데 사용되는 측정 단위를 지정합니다. |
| callback | EnumerateMetafileProc | 필수이지만 무시되는 내부 포인터입니다. 이 매개변수에 대해 Zero를 전달할 수 있습니다. |
| callbackData | IntPtr | 그려진 이미지에 대한 이미지 속성 정보를 지정하는 [`ImageAttributes`](../../../system.drawing.imaging/imageattributes/). |
| imageAttr | ImageAttributes | 지정된 [`Metafile`](../../../system.drawing.imaging/metafile/)의 레코드를 하나씩 콜백 메서드에 보내어 지정된 지점에 표시합니다. |

### See Also

* class [Metafile](../../../system.drawing.imaging/metafile/)
* struct [PointF](../../pointf/)
* struct [RectangleF](../../rectanglef/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [ImageAttributes](../../../system.drawing.imaging/imageattributes/)
* class [Graphics](../)
* namespace [System.Drawing](../../graphics/)
* assembly [Aspose.Drawing](../../../)

---

## EnumerateMetafile(Metafile, PointF, RectangleF, GraphicsUnit, EnumerateMetafileProc, IntPtr) {#enumeratemetafile_10}

선택된 사각형 내의 레코드를 [`Metafile`](../../../system.drawing.imaging/metafile/)에서 하나씩 전송하여, 지정된 지점에 표시하도록 콜백 메서드에 전달합니다.

```csharp
public void EnumerateMetafile(Metafile metafile, PointF destPoint, RectangleF srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback, IntPtr callbackData)
```

| Parameter | Type | 설명 |
| --- | --- | --- |
| metafile | Metafile | 그려진 메타파일의 왼쪽 위 모서리 위치를 지정하는 [`PointF`](../../pointf/) 구조체. |
| destPoint | PointF | 메타파일 레코드가 전송되는 메서드를 지정하는 [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) 대리자. |
| srcRect | RectangleF | [`RectangleF`](../../rectanglef/) 구조는 메타파일의 왼쪽 위 모서리를 기준으로 그릴 부분을 지정합니다. |
| srcUnit | GraphicsUnit | the[`GraphicsUnit`](../../graphicsunit/) 열거형의 멤버로, *srcRect* 매개변수에 의해 지정된 사각형이 포함하는 메타파일 부분을 결정하는 데 사용되는 측정 단위를 지정합니다. |
| callback | EnumerateMetafileProc | 필수이지만 무시되는 내부 포인터입니다. 이 매개변수에 대해 Zero를 전달할 수 있습니다. |
| callbackData | IntPtr | 그려진 이미지에 대한 이미지 속성 정보를 지정하는 [`ImageAttributes`](../../../system.drawing.imaging/imageattributes/). |

### See Also

* class [Metafile](../../../system.drawing.imaging/metafile/)
* struct [PointF](../../pointf/)
* struct [RectangleF](../../rectanglef/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [System.Drawing](../../graphics/)
* assembly [Aspose.Drawing](../../../)

---

## EnumerateMetafile(Metafile, PointF, RectangleF, GraphicsUnit, EnumerateMetafileProc) {#enumeratemetafile_9}

선택된 사각형 내의 레코드를 [`Metafile`](../../../system.drawing.imaging/metafile/)에서 하나씩 전송하여, 지정된 지점에 표시하도록 콜백 메서드에 전달합니다.

```csharp
public void EnumerateMetafile(Metafile metafile, PointF destPoint, RectangleF srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback)
```

| Parameter | Type | 설명 |
| --- | --- | --- |
| metafile | Metafile | 그려진 메타파일의 왼쪽 위 모서리 위치를 지정하는 [`PointF`](../../pointf/) 구조체. |
| destPoint | PointF | 메타파일 레코드가 전송되는 메서드를 지정하는 [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) 대리자. |
| srcRect | RectangleF | System.Drawing.RectangleF 구조는 메타파일의 왼쪽 위 모서리를 기준으로 그릴 부분을 지정합니다. |
| srcUnit | GraphicsUnit | the[`GraphicsUnit`](../../graphicsunit/) 열거형의 멤버로, *srcRect* 매개변수에 의해 지정된 사각형이 포함하는 메타파일 부분을 결정하는 데 사용되는 측정 단위를 지정합니다. |
| callback | EnumerateMetafileProc | 필수이지만 무시되는 내부 포인터입니다. 이 매개변수에 대해 Zero를 전달할 수 있습니다. |

### See Also

* class [Metafile](../../../system.drawing.imaging/metafile/)
* struct [PointF](../../pointf/)
* struct [RectangleF](../../rectanglef/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [System.Drawing](../../graphics/)
* assembly [Aspose.Drawing](../../../)

---

## EnumerateMetafile(Metafile, Point[], EnumerateMetafileProc, IntPtr, ImageAttributes) {#enumeratemetafile_20}

지정된 [`Metafile`](../../../system.drawing.imaging/metafile/)의 레코드를 하나씩 전송하여, 지정된 이미지 속성을 사용해 지정된 평행사변형에 표시하도록 콜백 메서드에 전달합니다.

```csharp
public void EnumerateMetafile(Metafile metafile, Point[] destPoints, 
    EnumerateMetafileProc callback, IntPtr callbackData, ImageAttributes imageAttr)
```

| Parameter | Type | 설명 |
| --- | --- | --- |
| metafile | Metafile | 그려진 메타파일의 왼쪽 위 모서리 위치를 지정하는 [`PointF`](../../pointf/) 구조체. |
| destPoints | Point[] | 그려진 메타파일의 크기와 위치를 결정하는 평행사변형을 정의하는 세 개의 [`Point`](../../point/) 구조 배열입니다. |
| callback | EnumerateMetafileProc | 필수이지만 무시되는 내부 포인터입니다. 이 매개변수에 대해 Zero를 전달할 수 있습니다. |
| callbackData | IntPtr | 그려진 이미지에 대한 이미지 속성 정보를 지정하는 [`ImageAttributes`](../../../system.drawing.imaging/imageattributes/). |
| imageAttr | ImageAttributes | 지정된 [`Metafile`](../../../system.drawing.imaging/metafile/)의 레코드를 하나씩 콜백 메서드에 보내어 지정된 지점에 표시합니다. |

### See Also

* class [Metafile](../../../system.drawing.imaging/metafile/)
* struct [Point](../../point/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [ImageAttributes](../../../system.drawing.imaging/imageattributes/)
* class [Graphics](../)
* namespace [System.Drawing](../../graphics/)
* assembly [Aspose.Drawing](../../../)

---

## EnumerateMetafile(Metafile, RectangleF, RectangleF, GraphicsUnit, EnumerateMetafileProc, IntPtr) {#enumeratemetafile_34}

선택된 사각형의 레코드를 [`Metafile`](../../../system.drawing.imaging/metafile/)에서 하나씩 전송하여, 지정된 사각형에 표시하도록 콜백 메서드에 전달합니다.

```csharp
public void EnumerateMetafile(Metafile metafile, RectangleF destRect, RectangleF srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback, IntPtr callbackData)
```

| Parameter | Type | 설명 |
| --- | --- | --- |
| metafile | Metafile | 그려진 메타파일의 왼쪽 위 모서리 위치를 지정하는 [`PointF`](../../pointf/) 구조체. |
| destRect | RectangleF | [`RectangleF`](../../rectanglef/) 구조는 그려진 메타파일의 위치와 크기를 지정합니다. |
| srcRect | RectangleF | [`RectangleF`](../../rectanglef/) 구조는 메타파일의 왼쪽 위 모서리를 기준으로 그릴 부분을 지정합니다. |
| srcUnit | GraphicsUnit | `[`GraphicsUnit`](../../graphicsunit/)` 열거형의 멤버로, *srcRect* 매개변수에 의해 지정된 사각형이 포함하는 메타파일 부분을 결정하는 데 사용되는 측정 단위를 지정합니다. |
| callback | EnumerateMetafileProc | 필수이지만 무시되는 내부 포인터입니다. 이 매개변수에 대해 Zero를 전달할 수 있습니다. |
| callbackData | IntPtr | 그려진 이미지에 대한 이미지 속성 정보를 지정하는 [`ImageAttributes`](../../../system.drawing.imaging/imageattributes/). |

### See Also

* class [Metafile](../../../system.drawing.imaging/metafile/)
* struct [RectangleF](../../rectanglef/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [System.Drawing](../../graphics/)
* assembly [Aspose.Drawing](../../../)

---

## EnumerateMetafile(Metafile, Rectangle, EnumerateMetafileProc, IntPtr, ImageAttributes) {#enumeratemetafile_26}

지정된 [`Metafile`](../../../system.drawing.imaging/metafile/)의 레코드를 하나씩 전송하여, 지정된 사각형에 지정된 이미지 속성을 사용해 표시하도록 콜백 메서드에 전달합니다.

```csharp
public void EnumerateMetafile(Metafile metafile, Rectangle destRect, 
    EnumerateMetafileProc callback, IntPtr callbackData, ImageAttributes imageAttr)
```

| Parameter | Type | 설명 |
| --- | --- | --- |
| metafile | Metafile | 그려진 메타파일의 왼쪽 위 모서리 위치를 지정하는 [`PointF`](../../pointf/) 구조체. |
| destRect | Rectangle | [`Rectangle`](../../rectangle/) 구조는 그려진 메타파일의 위치와 크기를 지정합니다. |
| callback | EnumerateMetafileProc | 필수이지만 무시되는 내부 포인터입니다. 이 매개변수에 대해 Zero를 전달할 수 있습니다. |
| callbackData | IntPtr | 그려진 이미지에 대한 이미지 속성 정보를 지정하는 [`ImageAttributes`](../../../system.drawing.imaging/imageattributes/). |
| imageAttr | ImageAttributes | 지정된 [`Metafile`](../../../system.drawing.imaging/metafile/)의 레코드를 하나씩 콜백 메서드에 보내어 지정된 지점에 표시합니다. |

### See Also

* class [Metafile](../../../system.drawing.imaging/metafile/)
* struct [Rectangle](../../rectangle/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [ImageAttributes](../../../system.drawing.imaging/imageattributes/)
* class [Graphics](../)
* namespace [System.Drawing](../../graphics/)
* assembly [Aspose.Drawing](../../../)


