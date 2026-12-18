---
title: "Metafile.Metafile"
second_title: "Aspose.Drawing for .NET API 참조"
description: "Metafile 생성자. 지정된 핸들에서 Metafile 클래스의 새 인스턴스를 초기화합니다."
type: docs
weight: 10
url: /ko/net/aspose.drawing.imaging/metafile/metafile/
---
## Metafile(IntPtr, bool) {#constructor_1}

지정된 핸들에서 [`Metafile`](../) 클래스의 새 인스턴스를 초기화합니다.

```csharp
public Metafile(IntPtr henhmetafile, bool deleteEmf)
```

| Parameter | Type | 설명 |
| --- | --- | --- |
| henhmetafile | IntPtr | 향상된 메타파일에 대한 핸들입니다. |
| deleteEmf | Boolean | Metafile이 삭제될 때 향상된 메타파일 핸들을 삭제하려면 true, 그렇지 않으면 false. |

### See Also

* class [Metafile](../)
* namespace [Aspose.Drawing.Imaging](../../metafile/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Metafile(IntPtr, EmfType) {#constructor}

지정된 장치 컨텍스트 핸들과 Metafile 형식을 지정하는 EmfType 열거형을 사용하여 [`Metafile`](../) 클래스의 새 인스턴스를 초기화합니다.

```csharp
public Metafile(IntPtr referenceHdc, EmfType emfType)
```

| Parameter | Type | 설명 |
| --- | --- | --- |
| referenceHdc | IntPtr | 장치 컨텍스트에 대한 핸들입니다. |
| emfType | EmfType | Metafile의 형식을 지정하는 EmfType입니다. |

### See Also

* enum [EmfType](../../emftype/)
* class [Metafile](../)
* namespace [Aspose.Drawing.Imaging](../../metafile/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Metafile(string) {#constructor_6}

지정된 파일 이름을 사용하여 [`Metafile`](../) 클래스의 새 인스턴스를 초기화합니다.

```csharp
public Metafile(string filename)
```

| Parameter | Type | 설명 |
| --- | --- | --- |
| filename | String | 새 Metafile을 만들 파일 이름을 나타내는 문자열입니다. |

### See Also

* class [Metafile](../)
* namespace [Aspose.Drawing.Imaging](../../metafile/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Metafile(string, IntPtr) {#constructor_7}

지정된 파일 이름을 사용하여 [`Metafile`](../) 클래스의 새 인스턴스를 초기화합니다.

```csharp
public Metafile(string filename, IntPtr referenceHdc)
```

| Parameter | Type | 설명 |
| --- | --- | --- |
| filename | String | 새 Metafile을 만들 파일 이름을 나타내는 문자열입니다. |
| referenceHdc | IntPtr | 장치 컨텍스트에 대한 Windows 핸들입니다. |

### See Also

* class [Metafile](../)
* namespace [Aspose.Drawing.Imaging](../../metafile/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Metafile(Stream) {#constructor_2}

지정된 데이터 스트림을 사용하여 [`Metafile`](../) 클래스의 새 인스턴스를 초기화합니다.

```csharp
public Metafile(Stream stream)
```

| Parameter | Type | 설명 |
| --- | --- | --- |
| stream | Stream | 새 Metafile을 만들 스트림입니다. |

### See Also

* class [Metafile](../)
* namespace [Aspose.Drawing.Imaging](../../metafile/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Metafile(Stream, IntPtr) {#constructor_3}

지정된 데이터 스트림과 장치 컨텍스트에 대한 Windows 핸들을 사용하여 [`Metafile`](../) 클래스의 새 인스턴스를 초기화합니다. /&gt;.

```csharp
public Metafile(Stream stream, IntPtr referenceHdc)
```

| Parameter | Type | 설명 |
| --- | --- | --- |
| stream | Stream | 이 Metafile의 데이터를 포함하는 스트림입니다. |
| referenceHdc | IntPtr | Metafile 객체의 장치 컨텍스트에 대한 Windows 핸들입니다. |

### See Also

* class [Metafile](../)
* namespace [Aspose.Drawing.Imaging](../../metafile/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Metafile(Stream, IntPtr, EmfType) {#constructor_4}

지정된 데이터 스트림, 장치 컨텍스트에 대한 Windows 핸들, 그리고 Metafile 형식을 지정하는 EmfType 열거형을 사용하여 [`Metafile`](../) 클래스의 새 인스턴스를 초기화합니다.

```csharp
public Metafile(Stream stream, IntPtr referenceHdc, EmfType type)
```

| Parameter | Type | 설명 |
| --- | --- | --- |
| stream | Stream | 이 Metafile의 데이터를 포함하는 스트림입니다. |
| referenceHdc | IntPtr | 장치 컨텍스트에 대한 Windows 핸들입니다. |
| type | EmfType | Metafile의 형식을 지정하는 EmfType입니다. |

### See Also

* enum [EmfType](../../emftype/)
* class [Metafile](../)
* namespace [Aspose.Drawing.Imaging](../../metafile/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Metafile(Stream, IntPtr, RectangleF, MetafileFrameUnit, EmfType) {#constructor_5}

지정된 데이터 스트림, 장치 컨텍스트에 대한 Windows 핸들, 그리고 Metafile 형식을 지정하는 EmfType 열거형을 사용하여 [`Metafile`](../) 클래스의 새 인스턴스를 초기화합니다.

```csharp
public Metafile(Stream stream, IntPtr referenceHdc, RectangleF frameRect, 
    MetafileFrameUnit frameUnit, EmfType type)
```

| Parameter | Type | 설명 |
| --- | --- | --- |
| stream | Stream | 이 Metafile의 데이터를 포함하는 스트림입니다. |
| referenceHdc | IntPtr | 장치 컨텍스트에 대한 Windows 핸들입니다. |
| frameRect | RectangleF | 새 Metafile을 둘러싼 사각형을 나타내는 Rectangle입니다. |
| frameUnit | MetafileFrameUnit | frameRect의 측정 단위를 지정하는 MetafileFrameUnit입니다. |
| type | EmfType | Metafile의 형식을 지정하는 EmfType입니다. |

### See Also

* struct [RectangleF](../../../aspose.drawing/rectanglef/)
* enum [MetafileFrameUnit](../../metafileframeunit/)
* enum [EmfType](../../emftype/)
* class [Metafile](../)
* namespace [Aspose.Drawing.Imaging](../../metafile/)
* assembly [Aspose.Drawing.Common](../../../)


