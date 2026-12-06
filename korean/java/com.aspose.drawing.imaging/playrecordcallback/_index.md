---
title: "PlayRecordCallback"
second_title: "Java용 Aspose.Drawing API 참조"
description: "이 대리자는 사용되지 않습니다."
type: docs
weight: 35
url: /ko/java/com.aspose.drawing.imaging/playrecordcallback/
---
**Inheritance:**
java.lang.Object, com.aspose.ms.System.Delegate, com.aspose.ms.System.MulticastDelegate
```
public abstract class PlayRecordCallback extends System.MulticastDelegate
```

이 대리자는 사용되지 않습니다. 메타파일 레코드를 열거하는 예제는 [Graphics.enumerateMetafile(Metafile, Point, Graphics.EnumerateMetafileProc)](../../com.aspose.drawing/graphics\#enumerateMetafile-Metafile--Point--Graphics.EnumerateMetafileProc-)를 참조하십시오.
## 생성자

| 생성자 | 설명 |
| --- | --- |
| [PlayRecordCallback()](#PlayRecordCallback--) |  |
## 메서드

| 메서드 | 설명 |
| --- | --- |
| [invoke(int recordType, int flags, int dataSize, byte[] recordData)](#invoke-int-int-int-byte---) |  |
| [beginInvoke(int recordType, int flags, int dataSize, byte[] recordData, System.AsyncCallback callback, Object state)](#beginInvoke-int-int-int-byte---com.aspose.ms.System.AsyncCallback-java.lang.Object-) |  |
| [endInvoke(System.IAsyncResult result)](#endInvoke-com.aspose.ms.System.IAsyncResult-) |  |
### PlayRecordCallback() {#PlayRecordCallback--}
```
public PlayRecordCallback()
```


### invoke(int recordType, int flags, int dataSize, byte[] recordData) {#invoke-int-int-int-byte---}
```
public abstract void invoke(int recordType, int flags, int dataSize, byte[] recordData)
```




**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| recordType | int |  |
| 플래그 | int |  |
| 데이터 크기 | int |  |
| 레코드 데이터 | byte[] |  |

### beginInvoke(int recordType, int flags, int dataSize, byte[] recordData, System.AsyncCallback callback, Object state) {#beginInvoke-int-int-int-byte---com.aspose.ms.System.AsyncCallback-java.lang.Object-}
```
public final System.IAsyncResult beginInvoke(int recordType, int flags, int dataSize, byte[] recordData, System.AsyncCallback callback, Object state)
```




**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| recordType | int |  |
| 플래그 | int |  |
| 데이터 크기 | int |  |
| 레코드 데이터 | byte[] |  |
| 콜백 | com.aspose.ms.System.AsyncCallback |  |
| 상태 | java.lang.Object |  |

**Returns:**
com.aspose.ms.System.IAsyncResult
### endInvoke(System.IAsyncResult result) {#endInvoke-com.aspose.ms.System.IAsyncResult-}
```
public final void endInvoke(System.IAsyncResult result)
```




**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| 결과 | com.aspose.ms.System.IAsyncResult |  |

