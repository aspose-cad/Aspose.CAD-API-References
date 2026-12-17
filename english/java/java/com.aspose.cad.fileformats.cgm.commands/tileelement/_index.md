---
title: "TileElement Class"
linktitle: "TileElement"
articleTitle: "TileElement"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.cgm.commands.TileElement class."
type: docs
weight: 2130
url: "/java/com.aspose.cad.fileformats.cgm.commands/tileelement/"
keywords: "TileElement, com.aspose.cad.fileformats.cgm.commands, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## TileElement class



```java
public abstract class TileElement extends Command
```

## Methods

| Name | Description |
| --- | --- |
| static [assert_](../../com.aspose.cad.fileformats.cgm.commands/command/#assert_)(boolean, String) |  |
| [equals](#equals)(Object) |  |
| [getClass](#getclass)() |  |
| [getCompressionType](#getcompressiontype)() |  |
| [getDataRecord](#getdatarecord)() |  |
| [getElementClass](../../com.aspose.cad.fileformats.cgm.commands/command/#getelementclass)() |  |
| [getElementId](../../com.aspose.cad.fileformats.cgm.commands/command/#getelementid)() |  |
| [getImage](#getimage)() |  |
| [getRowPaddingIndicator](#getrowpaddingindicator)() |  |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| abstract [readFromBinary](../../com.aspose.cad.fileformats.cgm.commands/command/#readfrombinary)(IBinaryReader) | Reads the binary data from the reader |
| [setImage](#setimage)(byte[]) |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |
| abstract [writeAsBinary](../../com.aspose.cad.fileformats.cgm.commands/command/#writeasbinary)(IBinaryWriter) | Writes/exports the command as binary mode |
| abstract [writeAsClearText](../../com.aspose.cad.fileformats.cgm.commands/command/#writeascleartext)(IClearTextWriter) | Writes/exports the command as clear text mode |

### equals(Object) {#equals}

```java
public boolean equals(Object arg0)
```

| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | Object |  |

**Returns:** boolean

### getClass() {#getclass}

```java
public final Class getClass()
```

**Returns:** Class

### getCompressionType() {#getcompressiontype}

```java
public final CompressionType getCompressionType()
```

**Returns:** [CompressionType](../../../com.aspose.cad.fileformats.cgm.enums/compressiontype/)

### getDataRecord() {#getdatarecord}

```java
public final StructuredDataRecord getDataRecord()
```

**Returns:** [StructuredDataRecord](../../../com.aspose.cad.fileformats.cgm.classes/structureddatarecord/)

### getImage() {#getimage}

```java
public final byte[] getImage()
```

**Returns:** byte[]

### getRowPaddingIndicator() {#getrowpaddingindicator}

```java
public final int getRowPaddingIndicator()
```

**Returns:** int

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

### setImage(byte[]) {#setimage}

```java
public final void setImage(byte[] value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | byte[] |  |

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

### See Also

* class [Command](../command/)
* namespace [com.aspose.cad.fileformats.cgm.commands](../../com.aspose.cad.fileformats.cgm.commands/)
* assembly [Aspose.CAD](../../)

