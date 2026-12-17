---
title: "BitonalTile Class"
linktitle: "BitonalTile"
articleTitle: "BitonalTile"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.cgm.commands.BitonalTile class. Class=4, ElementId=28"
type: docs
weight: 280
url: "/java/com.aspose.cad.fileformats.cgm.commands/bitonaltile/"
keywords: "BitonalTile, com.aspose.cad.fileformats.cgm.commands, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## BitonalTile class

Class=4, ElementId=28

```java
public class BitonalTile extends TileElement
```

## Constructors

| Name | Description |
| --- | --- |
| [BitonalTile](#constructor)(CgmFile) | Initializes a new instance of the BitonalTile class. |
| [BitonalTile](#constructor_1)(CgmFile, CompressionType, int, CgmColor, CgmColor, StructuredDataRecord, byte[]) | Initializes a new instance of the BitonalTile class. |

## Methods

| Name | Description |
| --- | --- |
| static [assert_](../../com.aspose.cad.fileformats.cgm.commands/command/#assert_)(boolean, String) |  |
| [equals](#equals)(Object) |  |
| [getBackgroundcolor](#getbackgroundcolor)() |  |
| [getClass](#getclass)() |  |
| [getCompressionType](../../com.aspose.cad.fileformats.cgm.commands/tileelement/#getcompressiontype)() |  |
| [getDataRecord](../../com.aspose.cad.fileformats.cgm.commands/tileelement/#getdatarecord)() |  |
| [getElementClass](../../com.aspose.cad.fileformats.cgm.commands/command/#getelementclass)() |  |
| [getElementId](../../com.aspose.cad.fileformats.cgm.commands/command/#getelementid)() |  |
| [getForegroundcolor](#getforegroundcolor)() |  |
| [getImage](../../com.aspose.cad.fileformats.cgm.commands/tileelement/#getimage)() |  |
| [getRowPaddingIndicator](../../com.aspose.cad.fileformats.cgm.commands/tileelement/#getrowpaddingindicator)() |  |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [readFromBinary](#readfrombinary)(IBinaryReader) | Reads the binary data from the reader |
| [setImage](../../com.aspose.cad.fileformats.cgm.commands/tileelement/#setimage)(byte[]) |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |
| [writeAsBinary](#writeasbinary)(IBinaryWriter) | Writes/exports the command as binary mode |
| [writeAsClearText](#writeascleartext)(IClearTextWriter) | Writes/exports the command as clear text mode |

### BitonalTile(CgmFile) {#constructor}

Initializes a new instance of the BitonalTile class.

| Parameter | Type | Description |
| --- | --- | --- |
| container | CgmFile |  |

### BitonalTile(CgmFile, CompressionType, int, CgmColor, CgmColor, StructuredDataRecord, byte[]) {#constructor_1}

Initializes a new instance of the BitonalTile class.

| Parameter | Type | Description |
| --- | --- | --- |
| container | CgmFile |  |
| compressionType | CompressionType |  |
| rowPaddingIndicator | int |  |
| backgroundcolor | CgmColor |  |
| foregroundcolor | CgmColor |  |
| sdr | StructuredDataRecord |  |
| image | byte[] |  |

### equals(Object) {#equals}

```java
public boolean equals(Object arg0)
```

| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | Object |  |

**Returns:** boolean

### getBackgroundcolor() {#getbackgroundcolor}

```java
public final CgmColor getBackgroundcolor()
```

**Returns:** [CgmColor](../../../com.aspose.cad.fileformats.cgm.classes/cgmcolor/)

### getClass() {#getclass}

```java
public final Class getClass()
```

**Returns:** Class

### getForegroundcolor() {#getforegroundcolor}

```java
public final CgmColor getForegroundcolor()
```

**Returns:** [CgmColor](../../../com.aspose.cad.fileformats.cgm.classes/cgmcolor/)

### hashCode() {#hashcode}

```java
public int hashCode()
```

**Returns:** int

### notify() {#notify}

```java
public final void notify()
```

### notifyAll() {#notifyall}

```java
public final void notifyAll()
```

### readFromBinary(IBinaryReader) {#readfrombinary}

Reads the binary data from the reader

```java
public void readFromBinary(IBinaryReader reader)
```

| Parameter | Type | Description |
| --- | --- | --- |
| reader | IBinaryReader |  |

### toString() {#tostring}

```java
public String toString()
```

**Returns:** [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html)

### wait() {#wait}

```java
public final void wait()
```

### wait(long) {#wait_1}

```java
public final void wait(long arg0)
```

| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | long |  |

### wait(long, int) {#wait_2}

```java
public final void wait(long arg0, int arg1)
```

| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | long |  |
| arg1 | int |  |

### writeAsBinary(IBinaryWriter) {#writeasbinary}

Writes/exports the command as binary mode

```java
public void writeAsBinary(IBinaryWriter writer)
```

| Parameter | Type | Description |
| --- | --- | --- |
| writer | IBinaryWriter | The writer to write the binary content to. |

### writeAsClearText(IClearTextWriter) {#writeascleartext}

Writes/exports the command as clear text mode

```java
public void writeAsClearText(IClearTextWriter writer)
```

| Parameter | Type | Description |
| --- | --- | --- |
| writer | IClearTextWriter | The text writer to write the clear text to. |

### See Also

* class [TileElement](../tileelement/)
* namespace [com.aspose.cad.fileformats.cgm.commands](../../com.aspose.cad.fileformats.cgm.commands/)
* assembly [Aspose.CAD](../../)

