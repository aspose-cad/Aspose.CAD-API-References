---
title: "TextRepresentation Class"
linktitle: "TextRepresentation"
articleTitle: "TextRepresentation"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.cgm.commands.TextRepresentation class. Class=2, Element=13"
type: docs
weight: 2090
url: "/java/com.aspose.cad.fileformats.cgm.commands/textrepresentation/"
keywords: "TextRepresentation, com.aspose.cad.fileformats.cgm.commands, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## TextRepresentation class

Class=2, Element=13

```java
public class TextRepresentation extends Command
```

## Constructors

| Name | Description |
| --- | --- |
| [TextRepresentation](#constructor)(CgmFile) | Initializes a new instance of the TextRepresentation class. |
| [TextRepresentation](#constructor_1)(CgmFile, int, int, TextPrecisionType, double, double, CgmColor) | Initializes a new instance of the TextRepresentation class. |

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
| [getExpansion](#getexpansion)() |  |
| [getFontIndex](#getfontindex)() |  |
| [getPrecision](#getprecision)() |  |
| [getSpacing](#getspacing)() |  |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [readFromBinary](#readfrombinary)(IBinaryReader) | Reads the binary data from the reader |
| [setBundleIndex](#setbundleindex)(int) |  |
| [setColor](#setcolor)(CgmColor) |  |
| [setExpansion](#setexpansion)(double) |  |
| [setFontIndex](#setfontindex)(int) |  |
| [setPrecision](#setprecision)(TextPrecisionType) |  |
| [setSpacing](#setspacing)(double) |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |
| [writeAsBinary](#writeasbinary)(IBinaryWriter) | Writes/exports the command as binary mode |
| [writeAsClearText](#writeascleartext)(IClearTextWriter) | Writes/exports the command as clear text mode |

### TextRepresentation(CgmFile) {#constructor}

Initializes a new instance of the TextRepresentation class.

| Parameter | Type | Description |
| --- | --- | --- |
| container | CgmFile |  |

### TextRepresentation(CgmFile, int, int, TextPrecisionType, double, double, CgmColor) {#constructor_1}

Initializes a new instance of the TextRepresentation class.

| Parameter | Type | Description |
| --- | --- | --- |
| container | CgmFile |  |
| bundleIndex | int |  |
| fontIndex | int |  |
| precision | TextPrecisionType |  |
| spacing | double |  |
| expansion | double |  |
| color | CgmColor |  |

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

### getExpansion() {#getexpansion}

```java
public final double getExpansion()
```

**Returns:** double

### getFontIndex() {#getfontindex}

```java
public final int getFontIndex()
```

**Returns:** int

### getPrecision() {#getprecision}

```java
public final TextPrecisionType getPrecision()
```

**Returns:** [TextPrecisionType](../../../com.aspose.cad.fileformats.cgm.commands/textprecisiontype/)

### getSpacing() {#getspacing}

```java
public final double getSpacing()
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

### setExpansion(double) {#setexpansion}

```java
public final void setExpansion(double value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | double |  |

### setFontIndex(int) {#setfontindex}

```java
public final void setFontIndex(int value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

### setPrecision(TextPrecisionType) {#setprecision}

```java
public final void setPrecision(TextPrecisionType value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | TextPrecisionType |  |

### setSpacing(double) {#setspacing}

```java
public final void setSpacing(double value)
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

