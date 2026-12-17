---
title: "MarkerRepresentation Class"
linktitle: "MarkerRepresentation"
articleTitle: "MarkerRepresentation"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.cgm.commands.MarkerRepresentation class. Class=2, Element=12"
type: docs
weight: 1410
url: "/java/com.aspose.cad.fileformats.cgm.commands/markerrepresentation/"
keywords: "MarkerRepresentation, com.aspose.cad.fileformats.cgm.commands, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## MarkerRepresentation class

Class=2, Element=12

```java
public class MarkerRepresentation extends Command
```

## Constructors

| Name | Description |
| --- | --- |
| [MarkerRepresentation](#constructor)(CgmFile) | Initializes a new instance of the MarkerRepresentation class. |
| [MarkerRepresentation](#constructor_1)(CgmFile, int, int, double, CgmColor) | Initializes a new instance of the MarkerRepresentation class. |

## Methods

| Name | Description |
| --- | --- |
| static [assert_](../../com.aspose.cad.fileformats.cgm.commands/command/#assert_)(boolean, String) |  |
| [equals](#equals)(Object) |  |
| [getClass](#getclass)() |  |
| [getColor](#getcolor)() |  |
| [getElementClass](../../com.aspose.cad.fileformats.cgm.commands/command/#getelementclass)() |  |
| [getElementId](../../com.aspose.cad.fileformats.cgm.commands/command/#getelementid)() |  |
| [getIndex](#getindex)() |  |
| [getSize](#getsize)() |  |
| [getType](#gettype)() |  |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [readFromBinary](#readfrombinary)(IBinaryReader) | Reads the binary data from the reader |
| [setColor](#setcolor)(CgmColor) |  |
| [setIndex](#setindex)(int) |  |
| [setSize](#setsize)(double) |  |
| [setType](#settype)(int) |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |
| [writeAsBinary](#writeasbinary)(IBinaryWriter) | Writes/exports the command as binary mode |
| [writeAsClearText](#writeascleartext)(IClearTextWriter) | Writes/exports the command as clear text mode |

### MarkerRepresentation(CgmFile) {#constructor}

Initializes a new instance of the MarkerRepresentation class.

| Parameter | Type | Description |
| --- | --- | --- |
| container | CgmFile |  |

### MarkerRepresentation(CgmFile, int, int, double, CgmColor) {#constructor_1}

Initializes a new instance of the MarkerRepresentation class.

| Parameter | Type | Description |
| --- | --- | --- |
| container | CgmFile |  |
| index | int |  |
| type | int |  |
| size | double |  |
| color | CgmColor |  |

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

### getColor() {#getcolor}

```java
public final CgmColor getColor()
```

**Returns:** [CgmColor](../../../com.aspose.cad.fileformats.cgm.classes/cgmcolor/)

### getIndex() {#getindex}

```java
public final int getIndex()
```

**Returns:** int

### getSize() {#getsize}

```java
public final double getSize()
```

**Returns:** double

### getType() {#gettype}

```java
public final int getType()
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

### readFromBinary(IBinaryReader) {#readfrombinary}

Reads the binary data from the reader

```java
public void readFromBinary(IBinaryReader reader)
```

| Parameter | Type | Description |
| --- | --- | --- |
| reader | IBinaryReader |  |

### setColor(CgmColor) {#setcolor}

```java
public final void setColor(CgmColor value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | CgmColor |  |

### setIndex(int) {#setindex}

```java
public final void setIndex(int value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

### setSize(double) {#setsize}

```java
public final void setSize(double value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | double |  |

### setType(int) {#settype}

```java
public final void setType(int value)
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

* class [Command](../command/)
* namespace [com.aspose.cad.fileformats.cgm.commands](../../com.aspose.cad.fileformats.cgm.commands/)
* assembly [Aspose.CAD](../../)

