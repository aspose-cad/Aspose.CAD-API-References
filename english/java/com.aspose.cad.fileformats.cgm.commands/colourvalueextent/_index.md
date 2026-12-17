---
title: "ColourValueExtent Class"
linktitle: "ColourValueExtent"
articleTitle: "ColourValueExtent"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.cgm.commands.ColourValueExtent class. Class=1, Element=10"
type: docs
weight: 590
url: "/java/com.aspose.cad.fileformats.cgm.commands/colourvalueextent/"
keywords: "ColourValueExtent, com.aspose.cad.fileformats.cgm.commands, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## ColourValueExtent class

Class=1, Element=10

```java
public class ColourValueExtent extends Command
```

## Constructors

| Name | Description |
| --- | --- |
| [ColourValueExtent](#constructor)(CgmFile) | Initializes a new instance of the ColourValueExtent class. |
| [ColourValueExtent](#constructor_1)(CgmFile, int[], int[], double, double, double) | Initializes a new instance of the ColourValueExtent class. |

## Methods

| Name | Description |
| --- | --- |
| static [assert_](../../com.aspose.cad.fileformats.cgm.commands/command/#assert_)(boolean, String) |  |
| [equals](#equals)(Object) |  |
| [getClass](#getclass)() |  |
| [getElementClass](../../com.aspose.cad.fileformats.cgm.commands/command/#getelementclass)() |  |
| [getElementId](../../com.aspose.cad.fileformats.cgm.commands/command/#getelementid)() |  |
| [getFirstComponentScale](#getfirstcomponentscale)() |  |
| [getMaximumColorValueRGB](#getmaximumcolorvaluergb)() |  |
| [getMinimumColorValueRGB](#getminimumcolorvaluergb)() |  |
| [getSecondComponentScale](#getsecondcomponentscale)() |  |
| [getThirdComponentScale](#getthirdcomponentscale)() |  |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [readFromBinary](#readfrombinary)(IBinaryReader) | Reads the binary data from the reader |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |
| [writeAsBinary](#writeasbinary)(IBinaryWriter) | Writes/exports the command as binary mode |
| [writeAsClearText](#writeascleartext)(IClearTextWriter) | Writes/exports the command as clear text mode |

### ColourValueExtent(CgmFile) {#constructor}

Initializes a new instance of the ColourValueExtent class.

| Parameter | Type | Description |
| --- | --- | --- |
| container | CgmFile |  |

### ColourValueExtent(CgmFile, int[], int[], double, double, double) {#constructor_1}

Initializes a new instance of the ColourValueExtent class.

| Parameter | Type | Description |
| --- | --- | --- |
| container | CgmFile |  |
| minimumColorValueRGB | int[] |  |
| maximumColorValueRGB | int[] |  |
| firstComponentScale | double |  |
| second | double |  |
| third | double |  |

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

### getFirstComponentScale() {#getfirstcomponentscale}

```java
public final double getFirstComponentScale()
```

**Returns:** double

### getMaximumColorValueRGB() {#getmaximumcolorvaluergb}

```java
public final int[] getMaximumColorValueRGB()
```

**Returns:** int[]

### getMinimumColorValueRGB() {#getminimumcolorvaluergb}

```java
public final int[] getMinimumColorValueRGB()
```

**Returns:** int[]

### getSecondComponentScale() {#getsecondcomponentscale}

```java
public final double getSecondComponentScale()
```

**Returns:** double

### getThirdComponentScale() {#getthirdcomponentscale}

```java
public final double getThirdComponentScale()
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

