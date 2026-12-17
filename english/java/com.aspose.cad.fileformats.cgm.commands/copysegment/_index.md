---
title: "CopySegment Class"
linktitle: "CopySegment"
articleTitle: "CopySegment"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.cgm.commands.CopySegment class. ClassId=8, ElementId=1"
type: docs
weight: 630
url: "/java/com.aspose.cad.fileformats.cgm.commands/copysegment/"
keywords: "CopySegment, com.aspose.cad.fileformats.cgm.commands, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## CopySegment class

ClassId=8, ElementId=1

```java
public class CopySegment extends Command
```

## Constructors

| Name | Description |
| --- | --- |
| [CopySegment](#constructor)(CgmFile) | Initializes a new instance of the CopySegment class. |
| [CopySegment](#constructor_1)(CgmFile, int, double, double, double, double, double, double, boolean) | Initializes a new instance of the CopySegment class. |

## Methods

| Name | Description |
| --- | --- |
| static [assert_](../../com.aspose.cad.fileformats.cgm.commands/command/#assert_)(boolean, String) |  |
| [equals](#equals)(Object) |  |
| [getClass](#getclass)() |  |
| [getElementClass](../../com.aspose.cad.fileformats.cgm.commands/command/#getelementclass)() |  |
| [getElementId](../../com.aspose.cad.fileformats.cgm.commands/command/#getelementid)() |  |
| [getFlag](#getflag)() |  |
| [getId](#getid)() |  |
| [getXRotation](#getxrotation)() |  |
| [getXScale](#getxscale)() |  |
| [getXTranslation](#getxtranslation)() |  |
| [getYRotation](#getyrotation)() |  |
| [getYScale](#getyscale)() |  |
| [getYTranslation](#getytranslation)() |  |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [readFromBinary](#readfrombinary)(IBinaryReader) | Reads the binary data from the reader |
| [setFlag](#setflag)(boolean) |  |
| [setId](#setid)(int) |  |
| [setXRotation](#setxrotation)(double) |  |
| [setXScale](#setxscale)(double) |  |
| [setXTranslation](#setxtranslation)(double) |  |
| [setYRotation](#setyrotation)(double) |  |
| [setYScale](#setyscale)(double) |  |
| [setYTranslation](#setytranslation)(double) |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |
| [writeAsBinary](#writeasbinary)(IBinaryWriter) | Writes/exports the command as binary mode |
| [writeAsClearText](#writeascleartext)(IClearTextWriter) | Writes/exports the command as clear text mode |

### CopySegment(CgmFile) {#constructor}

Initializes a new instance of the CopySegment class.

| Parameter | Type | Description |
| --- | --- | --- |
| container | CgmFile |  |

### CopySegment(CgmFile, int, double, double, double, double, double, double, boolean) {#constructor_1}

Initializes a new instance of the CopySegment class.

| Parameter | Type | Description |
| --- | --- | --- |
| container | CgmFile |  |
| id | int |  |
| xScale | double |  |
| xRotation | double |  |
| yRotation | double |  |
| yScale | double |  |
| xTranslation | double |  |
| yTranslation | double |  |
| flag | boolean |  |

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

### getFlag() {#getflag}

```java
public final boolean getFlag()
```

**Returns:** boolean

### getId() {#getid}

```java
public final int getId()
```

**Returns:** int

### getXRotation() {#getxrotation}

```java
public final double getXRotation()
```

**Returns:** double

### getXScale() {#getxscale}

```java
public final double getXScale()
```

**Returns:** double

### getXTranslation() {#getxtranslation}

```java
public final double getXTranslation()
```

**Returns:** double

### getYRotation() {#getyrotation}

```java
public final double getYRotation()
```

**Returns:** double

### getYScale() {#getyscale}

```java
public final double getYScale()
```

**Returns:** double

### getYTranslation() {#getytranslation}

```java
public final double getYTranslation()
```

**Returns:** double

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

### setFlag(boolean) {#setflag}

```java
public final void setFlag(boolean value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | boolean |  |

### setId(int) {#setid}

```java
public final void setId(int value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

### setXRotation(double) {#setxrotation}

```java
public final void setXRotation(double value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | double |  |

### setXScale(double) {#setxscale}

```java
public final void setXScale(double value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | double |  |

### setXTranslation(double) {#setxtranslation}

```java
public final void setXTranslation(double value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | double |  |

### setYRotation(double) {#setyrotation}

```java
public final void setYRotation(double value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | double |  |

### setYScale(double) {#setyscale}

```java
public final void setYScale(double value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | double |  |

### setYTranslation(double) {#setytranslation}

```java
public final void setYTranslation(double value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | double |  |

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

