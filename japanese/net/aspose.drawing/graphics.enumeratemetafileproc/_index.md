---
title: "デリゲート Graphics.EnumerateMetafileProc"
second_title: "Aspose.Drawing（.NET 用）API リファレンス"
description: "EnumerateMetafile メソッドのコールバック メソッドを提供します。"
type: docs
weight: 520
url: /ja/net/aspose.drawing/graphics.enumeratemetafileproc/
---
## Graphics.EnumerateMetafileProc delegate

[`EnumerateMetafile`](../graphics/enumeratemetafile/) メソッドのコールバック メソッドを提供します。

```csharp
public delegate bool EnumerateMetafileProc(EmfPlusRecordType recordType, int flags, int dataSize, 
    IntPtr data, PlayRecordCallback callbackData);
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| recordType | EmfPlusRecordType | [`EmfPlusRecordType`](../../aspose.drawing.imaging/emfplusrecordtype/) 列挙体のメンバーで、メタファイルレコードのタイプを指定します。 |
| フラグ | Int32 | レコードの属性を指定するフラグの集合です。 |
| dataSize | Int32 | レコード データのバイト数です。 |
| データ | IntPtr | レコードデータを含むバッファへのポインタです。 |
| callbackData | PlayRecordCallback | この引数は使用されません。 |

### 戻り値

レコードの列挙を続行したい場合は true を返し、そうでなければ false を返します。

### 参照

* enum [EmfPlusRecordType](../../aspose.drawing.imaging/emfplusrecordtype/)
* delegate [PlayRecordCallback](../../aspose.drawing.imaging/playrecordcallback/)
* class [Graphics](../graphics/)
* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


