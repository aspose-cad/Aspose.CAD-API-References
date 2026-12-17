---
title: "TextAlignment Class"
linktitle: "TextAlignment"
articleTitle: "TextAlignment"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.cgm.commands.TextAlignment class."
type: docs
weight: 2000
url: "/java/com.aspose.cad.fileformats.cgm.commands/textalignment/"
keywords: "TextAlignment, com.aspose.cad.fileformats.cgm.commands, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## TextAlignment class



```java
public class TextAlignment extends Command
```

## Constructors

| Name | Description |
| --- | --- |
| [TextAlignment](#constructor)(CgmFile) | Initializes a new instance of the TextAlignment class. |
| [TextAlignment](#constructor_1)(CgmFile, HorizontalAlignmentType, VerticalAlignmentType, double, double) | Initializes a new instance of the TextAlignment class. |

## Methods

| Name | Description |
| --- | --- |
| static [assert_](../../com.aspose.cad.fileformats.cgm.commands/command/#assert_)(boolean, String) |  |
| [equals](#equals)(Object) |  |
| [getClass](#getclass)() |  |
| [getContinuousHorizontalAlignment](#getcontinuoushorizontalalignment)() |  |
| [getContinuousVerticalAlignment](#getcontinuousverticalalignment)() |  |
| [getElementClass](../../com.aspose.cad.fileformats.cgm.commands/command/#getelementclass)() |  |
| [getElementId](../../com.aspose.cad.fileformats.cgm.commands/command/#getelementid)() |  |
| [getHorizontalAlignment](#gethorizontalalignment)() |  |
| [getVerticalAlignment](#getverticalalignment)() |  |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [readFromBinary](#readfrombinary)(IBinaryReader) | Reads the binary data from the reader |
| [setContinuousHorizontalAlignment](#setcontinuoushorizontalalignment)(double) |  |
| [setContinuousVerticalAlignment](#setcontinuousverticalalignment)(double) |  |
| [setHorizontalAlignment](#sethorizontalalignment)(HorizontalAlignmentType) |  |
| [setVerticalAlignment](#setverticalalignment)(VerticalAlignmentType) |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |
| [writeAsBinary](#writeasbinary)(IBinaryWriter) | Writes/exports the command as binary mode |
| [writeAsClearText](#writeascleartext)(IClearTextWriter) | Writes/exports the command as clear text mode |

### TextAlignment(CgmFile) {#constructor}

Initializes a new instance of the TextAlignment class.

| Parameter | Type | Description |
| --- | --- | --- |
| container | CgmFile |  |

### TextAlignment(CgmFile, HorizontalAlignmentType, VerticalAlignmentType, double, double) {#constructor_1}

Initializes a new instance of the TextAlignment class.

| Parameter | Type | Description |
| --- | --- | --- |
| container | CgmFile |  |
| horz | HorizontalAlignmentType |  |
| vert | VerticalAlignmentType |  |
| continousHorz | double |  |
| continousVert | double |  |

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

### getContinuousHorizontalAlignment() {#getcontinuoushorizontalalignment}

```java
public final double getContinuousHorizontalAlignment()
```

**Returns:** double

### getContinuousVerticalAlignment() {#getcontinuousverticalalignment}

```java
public final double getContinuousVerticalAlignment()
```

**Returns:** double

### getHorizontalAlignment() {#gethorizontalalignment}

```java
public final HorizontalAlignmentType getHorizontalAlignment()
```

**Returns:** [HorizontalAlignmentType](../../../com.aspose.cad.fileformats.cgm.commands/horizontalalignmenttype/)

### getVerticalAlignment() {#getverticalalignment}

```java
public final VerticalAlignmentType getVerticalAlignment()
```

**Returns:** [VerticalAlignmentType](../../../com.aspose.cad.fileformats.cgm.commands/verticalalignmenttype/)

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

### setContinuousHorizontalAlignment(double) {#setcontinuoushorizontalalignment}

```java
public final void setContinuousHorizontalAlignment(double value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | double |  |

### setContinuousVerticalAlignment(double) {#setcontinuousverticalalignment}

```java
public final void setContinuousVerticalAlignment(double value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | double |  |

### setHorizontalAlignment(HorizontalAlignmentType) {#sethorizontalalignment}

```java
public final void setHorizontalAlignment(HorizontalAlignmentType value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | HorizontalAlignmentType |  |

### setVerticalAlignment(VerticalAlignmentType) {#setverticalalignment}

```java
public final void setVerticalAlignment(VerticalAlignmentType value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | VerticalAlignmentType |  |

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

