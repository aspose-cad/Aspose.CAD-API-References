---
title: "MarkerClipping Class"
linktitle: "MarkerClipping"
articleTitle: "MarkerClipping"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.cgm.commands.MarkerClipping class. ClassId=3, ElementId=8"
type: docs
weight: 1390
url: "/java/com.aspose.cad.fileformats.cgm.commands/markerclipping/"
keywords: "MarkerClipping, com.aspose.cad.fileformats.cgm.commands, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## MarkerClipping class

ClassId=3, ElementId=8

```java
public class MarkerClipping extends Command
```

## Constructors

| Name | Description |
| --- | --- |
| [MarkerClipping](#constructor)(CgmFile) | Initializes a new instance of the MarkerClipping class. |
| [MarkerClipping](#constructor_1)(CgmFile, ClippingMode) | Initializes a new instance of the MarkerClipping class. |

## Methods

| Name | Description |
| --- | --- |
| static [assert_](../../com.aspose.cad.fileformats.cgm.commands/command/#assert_)(boolean, String) |  |
| [equals](#equals)(Object) |  |
| [getClass](#getclass)() |  |
| [getElementClass](../../com.aspose.cad.fileformats.cgm.commands/command/#getelementclass)() |  |
| [getElementId](../../com.aspose.cad.fileformats.cgm.commands/command/#getelementid)() |  |
| [getMode](#getmode)() |  |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [readFromBinary](#readfrombinary)(IBinaryReader) | Reads the binary data from the reader |
| [setMode](#setmode)(ClippingMode) |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |
| [writeAsBinary](#writeasbinary)(IBinaryWriter) | Writes/exports the command as binary mode |
| [writeAsClearText](#writeascleartext)(IClearTextWriter) | Writes/exports the command as clear text mode |

### MarkerClipping(CgmFile) {#constructor}

Initializes a new instance of the MarkerClipping class.

| Parameter | Type | Description |
| --- | --- | --- |
| container | CgmFile |  |

### MarkerClipping(CgmFile, ClippingMode) {#constructor_1}

Initializes a new instance of the MarkerClipping class.

| Parameter | Type | Description |
| --- | --- | --- |
| container | CgmFile |  |
| mode | ClippingMode |  |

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

### getMode() {#getmode}

```java
public final ClippingMode getMode()
```

**Returns:** [ClippingMode](../../../com.aspose.cad.fileformats.cgm.enums/clippingmode/)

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

### setMode(ClippingMode) {#setmode}

```java
public final void setMode(ClippingMode value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | ClippingMode |  |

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

* class [Command](../command/)
* namespace [com.aspose.cad.fileformats.cgm.commands](../../com.aspose.cad.fileformats.cgm.commands/)
* assembly [Aspose.CAD](../../)

