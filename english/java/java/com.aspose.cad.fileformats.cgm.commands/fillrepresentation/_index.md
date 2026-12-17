---
title: "FillRepresentation Class"
linktitle: "FillRepresentation"
articleTitle: "FillRepresentation"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.cgm.commands.FillRepresentation class. Class=2, Element=14"
type: docs
weight: 1010
url: "/java/com.aspose.cad.fileformats.cgm.commands/fillrepresentation/"
keywords: "FillRepresentation, com.aspose.cad.fileformats.cgm.commands, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## FillRepresentation class

Class=2, Element=14

```java
public class FillRepresentation extends Command
```

## Constructors

| Name | Description |
| --- | --- |
| [FillRepresentation](#constructor)(CgmFile) | Initializes a new instance of the FillRepresentation class. |
| [FillRepresentation](#constructor_1)(CgmFile, int, int, CgmColor, int, int) | Initializes a new instance of the FillRepresentation class. |

## Methods

| Name | Description |
| --- | --- |
| static [assert_](../../com.aspose.cad.fileformats.cgm.commands/command/#assert_)(boolean, String) |  |
| [equals](#equals)(Object) |  |
| [getBundleIndex](#getbundleindex)() |  |
| [getClass](#getclass)() |  |
| [getColor](#getcolor)() |  |
| [getElementClass](../../com.aspose.cad.fileformats.cgm.commands/command/#getelementclass)() |  |
| [getElementId](../../com.aspose.cad.fileformats.cgm.commands/command/#getelementid)() |  |
| [getHatchIndex](#gethatchindex)() |  |
| [getPatternIndex](#getpatternindex)() |  |
| [getStyle](#getstyle)() |  |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [readFromBinary](#readfrombinary)(IBinaryReader) | Reads the binary data from the reader |
| [setBundleIndex](#setbundleindex)(int) |  |
| [setColor](#setcolor)(CgmColor) |  |
| [setHatchIndex](#sethatchindex)(int) |  |
| [setPatternIndex](#setpatternindex)(int) |  |
| [setStyle](#setstyle)(int) |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |
| [writeAsBinary](#writeasbinary)(IBinaryWriter) | Writes/exports the command as binary mode |
| [writeAsClearText](#writeascleartext)(IClearTextWriter) | Writes/exports the command as clear text mode |

### FillRepresentation(CgmFile) {#constructor}

Initializes a new instance of the FillRepresentation class.

| Parameter | Type | Description |
| --- | --- | --- |
| container | CgmFile |  |

### FillRepresentation(CgmFile, int, int, CgmColor, int, int) {#constructor_1}

Initializes a new instance of the FillRepresentation class.

| Parameter | Type | Description |
| --- | --- | --- |
| container | CgmFile |  |
| index | int |  |
| style | int |  |
| color | CgmColor |  |
| hatchIndex | int |  |
| patternIndex | int |  |

### equals(Object) {#equals}

```java
public boolean equals(Object arg0)
```

| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | Object |  |

**Returns:** boolean

### getBundleIndex() {#getbundleindex}

```java
public final int getBundleIndex()
```

**Returns:** int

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

### getHatchIndex() {#gethatchindex}

```java
public final int getHatchIndex()
```

**Returns:** int

### getPatternIndex() {#getpatternindex}

```java
public final int getPatternIndex()
```

**Returns:** int

### getStyle() {#getstyle}

```java
public final int getStyle()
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

### setBundleIndex(int) {#setbundleindex}

```java
public final void setBundleIndex(int value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

### setColor(CgmColor) {#setcolor}

```java
public final void setColor(CgmColor value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | CgmColor |  |

### setHatchIndex(int) {#sethatchindex}

```java
public final void setHatchIndex(int value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

### setPatternIndex(int) {#setpatternindex}

```java
public final void setPatternIndex(int value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

### setStyle(int) {#setstyle}

```java
public final void setStyle(int value)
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

