---
title: "TransparentCellColour Class"
linktitle: "TransparentCellColour"
articleTitle: "TransparentCellColour"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.cgm.commands.TransparentCellColour class. Class=3, ElementId=20"
type: docs
weight: 2150
url: "/java/com.aspose.cad.fileformats.cgm.commands/transparentcellcolour/"
keywords: "TransparentCellColour, com.aspose.cad.fileformats.cgm.commands, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## TransparentCellColour class

Class=3, ElementId=20

```java
public class TransparentCellColour extends Command
```

## Constructors

| Name | Description |
| --- | --- |
| [TransparentCellColour](#constructor)(CgmFile) | Initializes a new instance of the TransparentCellColour class. |
| [TransparentCellColour](#constructor_1)(CgmFile, boolean, CgmColor) | Initializes a new instance of the TransparentCellColour class. |

## Methods

| Name | Description |
| --- | --- |
| static [assert_](../../com.aspose.cad.fileformats.cgm.commands/command/#assert_)(boolean, String) |  |
| [equals](#equals)(Object) |  |
| [getClass](#getclass)() |  |
| [getColor](#getcolor)() |  |
| [getElementClass](../../com.aspose.cad.fileformats.cgm.commands/command/#getelementclass)() |  |
| [getElementId](../../com.aspose.cad.fileformats.cgm.commands/command/#getelementid)() |  |
| [getIndicator](#getindicator)() |  |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [readFromBinary](#readfrombinary)(IBinaryReader) | Reads the binary data from the reader |
| [setColor](#setcolor)(CgmColor) |  |
| [setIndicator](#setindicator)(boolean) |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |
| [writeAsBinary](#writeasbinary)(IBinaryWriter) | Writes/exports the command as binary mode |
| [writeAsClearText](#writeascleartext)(IClearTextWriter) | Writes/exports the command as clear text mode |

### TransparentCellColour(CgmFile) {#constructor}

Initializes a new instance of the TransparentCellColour class.

| Parameter | Type | Description |
| --- | --- | --- |
| container | CgmFile |  |

### TransparentCellColour(CgmFile, boolean, CgmColor) {#constructor_1}

Initializes a new instance of the TransparentCellColour class.

| Parameter | Type | Description |
| --- | --- | --- |
| container | CgmFile |  |
| indicator | boolean |  |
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

### getIndicator() {#getindicator}

```java
public final boolean getIndicator()
```

**Returns:** boolean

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

### setIndicator(boolean) {#setindicator}

```java
public final void setIndicator(boolean value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | boolean |  |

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

