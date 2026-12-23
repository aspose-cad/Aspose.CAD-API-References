---
title: "SymbolSize Class"
linktitle: "SymbolSize"
articleTitle: "SymbolSize"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.cgm.commands.SymbolSize class. Class=5, ElementId=50"
type: docs
weight: 1970
url: "/java/com.aspose.cad.fileformats.cgm.commands/symbolsize/"
keywords: "SymbolSize, com.aspose.cad.fileformats.cgm.commands, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## SymbolSize class

Class=5, ElementId=50

```java
public class SymbolSize extends Command
```

## Constructors

| Name | Description |
| --- | --- |
| [SymbolSize](#constructor)(CgmFile) | Initializes a new instance of the SymbolSize class. |
| [SymbolSize](#constructor_1)(CgmFile, ScaleIndicator, double, double) | Initializes a new instance of the SymbolSize class. |

## Methods

| Name | Description |
| --- | --- |
| static [assert_](../../com.aspose.cad.fileformats.cgm.commands/command/#assert_)(boolean, String) |  |
| [equals](#equals)(Object) |  |
| [getClass](#getclass)() |  |
| [getElementClass](../../com.aspose.cad.fileformats.cgm.commands/command/#getelementclass)() |  |
| [getElementId](../../com.aspose.cad.fileformats.cgm.commands/command/#getelementid)() |  |
| [getHeight](#getheight)() |  |
| [getIndicator](#getindicator)() |  |
| [getWidth](#getwidth)() |  |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [readFromBinary](#readfrombinary)(IBinaryReader) | Reads the binary data from the reader |
| [setHeight](#setheight)(double) |  |
| [setIndicator](#setindicator)(ScaleIndicator) |  |
| [setWidth](#setwidth)(double) |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |
| [writeAsBinary](#writeasbinary)(IBinaryWriter) | Writes/exports the command as binary mode |
| [writeAsClearText](#writeascleartext)(IClearTextWriter) | Writes/exports the command as clear text mode |

## Other Members

| Name | Description |
| --- | --- |
| enum [ScaleIndicator](../../com.aspose.cad.fileformats.cgm.commands/symbolsize.scaleindicator) |  |

### SymbolSize(CgmFile) {#constructor}

Initializes a new instance of the SymbolSize class.

| Parameter | Type | Description |
| --- | --- | --- |
| container | CgmFile |  |

### SymbolSize(CgmFile, ScaleIndicator, double, double) {#constructor_1}

Initializes a new instance of the SymbolSize class.

| Parameter | Type | Description |
| --- | --- | --- |
| container | CgmFile |  |
| indicator | ScaleIndicator |  |
| width | double |  |
| height | double |  |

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

### getHeight() {#getheight}

```java
public final double getHeight()
```

**Returns:** double

### getIndicator() {#getindicator}

```java
public final SymbolSize.ScaleIndicator getIndicator()
```

**Returns:** ScaleIndicator

### getWidth() {#getwidth}

```java
public final double getWidth()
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

### setHeight(double) {#setheight}

```java
public final void setHeight(double value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | double |  |

### setIndicator(ScaleIndicator) {#setindicator}

```java
public final void setIndicator(SymbolSize.ScaleIndicator value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | ScaleIndicator |  |

### setWidth(double) {#setwidth}

```java
public final void setWidth(double value)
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

