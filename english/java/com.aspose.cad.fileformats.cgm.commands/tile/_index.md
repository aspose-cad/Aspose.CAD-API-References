---
title: "Tile Class"
linktitle: "Tile"
articleTitle: "Tile"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.cgm.commands.Tile class. Class=4, ElementId=29"
type: docs
weight: 2120
url: "/java/com.aspose.cad.fileformats.cgm.commands/tile/"
keywords: "Tile, com.aspose.cad.fileformats.cgm.commands, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## Tile class

Class=4, ElementId=29

```java
public class Tile extends TileElement
```

## Constructors

| Name | Description |
| --- | --- |
| [Tile](#constructor)(CgmFile) | Initializes a new instance of the Tile class. |
| [Tile](#constructor_1)(CgmFile, CompressionType, int, int, StructuredDataRecord, byte[]) | Initializes a new instance of the Tile class. |

## Methods

| Name | Description |
| --- | --- |
| static [assert_](../../com.aspose.cad.fileformats.cgm.commands/command/#assert_)(boolean, String) |  |
| [equals](#equals)(Object) |  |
| [getCellColorPrecision](#getcellcolorprecision)() |  |
| [getClass](#getclass)() |  |
| [getCompressionType](../../com.aspose.cad.fileformats.cgm.commands/tileelement/#getcompressiontype)() |  |
| [getDataRecord](../../com.aspose.cad.fileformats.cgm.commands/tileelement/#getdatarecord)() |  |
| [getElementClass](../../com.aspose.cad.fileformats.cgm.commands/command/#getelementclass)() |  |
| [getElementId](../../com.aspose.cad.fileformats.cgm.commands/command/#getelementid)() |  |
| [getImage](../../com.aspose.cad.fileformats.cgm.commands/tileelement/#getimage)() |  |
| [getRowPaddingIndicator](../../com.aspose.cad.fileformats.cgm.commands/tileelement/#getrowpaddingindicator)() |  |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [readFromBinary](#readfrombinary)(IBinaryReader) | Reads the binary data from the reader |
| [setCellColorPrecision](#setcellcolorprecision)(int) |  |
| [setImage](../../com.aspose.cad.fileformats.cgm.commands/tileelement/#setimage)(byte[]) |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |
| [writeAsBinary](#writeasbinary)(IBinaryWriter) | Writes/exports the command as binary mode |
| [writeAsClearText](#writeascleartext)(IClearTextWriter) | Writes/exports the command as clear text mode |

### Tile(CgmFile) {#constructor}

Initializes a new instance of the Tile class.

| Parameter | Type | Description |
| --- | --- | --- |
| container | CgmFile |  |

### Tile(CgmFile, CompressionType, int, int, StructuredDataRecord, byte[]) {#constructor_1}

Initializes a new instance of the Tile class.

| Parameter | Type | Description |
| --- | --- | --- |
| container | CgmFile |  |
| compressionType | CompressionType |  |
| rowPaddingIndicator | int |  |
| cellColorPrecision | int |  |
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

### getCellColorPrecision() {#getcellcolorprecision}

```java
public final int getCellColorPrecision()
```

**Returns:** int

### getClass() {#getclass}

```java
public final Class getClass()
```

**Returns:** Class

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

### setCellColorPrecision(int) {#setcellcolorprecision}

```java
public final void setCellColorPrecision(int value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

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

