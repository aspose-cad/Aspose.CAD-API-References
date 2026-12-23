---
title: "PatternSize Class"
linktitle: "PatternSize"
articleTitle: "PatternSize"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.cgm.commands.PatternSize class. Class=5, ElementId=33"
type: docs
weight: 1620
url: "/java/com.aspose.cad.fileformats.cgm.commands/patternsize/"
keywords: "PatternSize, com.aspose.cad.fileformats.cgm.commands, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## PatternSize class

Class=5, ElementId=33

```java
public class PatternSize extends Command
```

## Constructors

| Name | Description |
| --- | --- |
| [PatternSize](#constructor)(CgmFile) | Initializes a new instance of the PatternSize class. |
| [PatternSize](#constructor_1)(CgmFile, double, double, double, double) | Initializes a new instance of the PatternSize class. |

## Methods

| Name | Description |
| --- | --- |
| static [assert_](../../com.aspose.cad.fileformats.cgm.commands/command/#assert_)(boolean, String) |  |
| [equals](#equals)(Object) |  |
| [getClass](#getclass)() |  |
| [getElementClass](../../com.aspose.cad.fileformats.cgm.commands/command/#getelementclass)() |  |
| [getElementId](../../com.aspose.cad.fileformats.cgm.commands/command/#getelementid)() |  |
| [getHeightX](#getheightx)() |  |
| [getHeightY](#getheighty)() |  |
| [getWidthX](#getwidthx)() |  |
| [getWidthY](#getwidthy)() |  |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [readFromBinary](#readfrombinary)(IBinaryReader) | Reads the binary data from the reader |
| [setHeightX](#setheightx)(double) |  |
| [setHeightY](#setheighty)(double) |  |
| [setWidthX](#setwidthx)(double) |  |
| [setWidthY](#setwidthy)(double) |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |
| [writeAsBinary](#writeasbinary)(IBinaryWriter) | Writes/exports the command as binary mode |
| [writeAsClearText](#writeascleartext)(IClearTextWriter) | Writes/exports the command as clear text mode |

### PatternSize(CgmFile) {#constructor}

Initializes a new instance of the PatternSize class.

| Parameter | Type | Description |
| --- | --- | --- |
| container | CgmFile |  |

### PatternSize(CgmFile, double, double, double, double) {#constructor_1}

Initializes a new instance of the PatternSize class.

| Parameter | Type | Description |
| --- | --- | --- |
| container | CgmFile |  |
| heightX | double |  |
| heightY | double |  |
| widthX | double |  |
| widthY | double |  |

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

### getHeightX() {#getheightx}

```java
public final double getHeightX()
```

**Returns:** double

### getHeightY() {#getheighty}

```java
public final double getHeightY()
```

**Returns:** double

### getWidthX() {#getwidthx}

```java
public final double getWidthX()
```

**Returns:** double

### getWidthY() {#getwidthy}

```java
public final double getWidthY()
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

### setHeightX(double) {#setheightx}

```java
public final void setHeightX(double value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | double |  |

### setHeightY(double) {#setheighty}

```java
public final void setHeightY(double value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | double |  |

### setWidthX(double) {#setwidthx}

```java
public final void setWidthX(double value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | double |  |

### setWidthY(double) {#setwidthy}

```java
public final void setWidthY(double value)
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

