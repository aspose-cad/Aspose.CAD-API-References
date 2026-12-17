---
title: "PatternTable Class"
linktitle: "PatternTable"
articleTitle: "PatternTable"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.cgm.commands.PatternTable class. Class=5, ElementId=32"
type: docs
weight: 1630
url: "/java/com.aspose.cad.fileformats.cgm.commands/patterntable/"
keywords: "PatternTable, com.aspose.cad.fileformats.cgm.commands, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## PatternTable class

Class=5, ElementId=32

```java
public class PatternTable extends Command
```

## Constructors

| Name | Description |
| --- | --- |
| [PatternTable](#constructor)(CgmFile) | Initializes a new instance of the PatternTable class. |
| [PatternTable](#constructor_1)(CgmFile, int, int, int, int, IGenericEnumerable&lt;CgmColor&gt;) | Initializes a new instance of the PatternTable class. |

## Methods

| Name | Description |
| --- | --- |
| static [assert_](../../com.aspose.cad.fileformats.cgm.commands/command/#assert_)(boolean, String) |  |
| [equals](#equals)(Object) |  |
| [getClass](#getclass)() |  |
| [getColors](#getcolors)() |  |
| [getElementClass](../../com.aspose.cad.fileformats.cgm.commands/command/#getelementclass)() |  |
| [getElementId](../../com.aspose.cad.fileformats.cgm.commands/command/#getelementid)() |  |
| [getIndex](#getindex)() |  |
| [getLocalColorPrecision](#getlocalcolorprecision)() |  |
| [getNx](#getnx)() |  |
| [getNy](#getny)() |  |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [readFromBinary](#readfrombinary)(IBinaryReader) | Reads the binary data from the reader |
| [setColors](#setcolors)(List&lt;CgmColor&gt;) |  |
| [setIndex](#setindex)(int) |  |
| [setLocalColorPrecision](#setlocalcolorprecision)(int) |  |
| [setNx](#setnx)(int) |  |
| [setNy](#setny)(int) |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |
| [writeAsBinary](#writeasbinary)(IBinaryWriter) | Writes/exports the command as binary mode |
| [writeAsClearText](#writeascleartext)(IClearTextWriter) | Writes/exports the command as clear text mode |

### PatternTable(CgmFile) {#constructor}

Initializes a new instance of the PatternTable class.

| Parameter | Type | Description |
| --- | --- | --- |
| container | CgmFile |  |

### PatternTable(CgmFile, int, int, int, int, IGenericEnumerable&lt;CgmColor&gt;) {#constructor_1}

Initializes a new instance of the PatternTable class.

| Parameter | Type | Description |
| --- | --- | --- |
| container | CgmFile |  |
| index | int |  |
| nx | int |  |
| ny | int |  |
| localColorPrecision | int |  |
| colors | IGenericEnumerable<CgmColor> |  |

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

### getColors() {#getcolors}

```java
public final List<CgmColor> getColors()
```

**Returns:** [List](https://docs.oracle.com/javase/8/docs/api/java/util/List.html)<[CgmColor](../../../com.aspose.cad.fileformats.cgm.classes/cgmcolor/)>

### getIndex() {#getindex}

```java
public final int getIndex()
```

**Returns:** int

### getLocalColorPrecision() {#getlocalcolorprecision}

```java
public final int getLocalColorPrecision()
```

**Returns:** int

### getNx() {#getnx}

```java
public final int getNx()
```

**Returns:** int

### getNy() {#getny}

```java
public final int getNy()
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

### setColors(List&lt;CgmColor&gt;) {#setcolors}

```java
public final void setColors(List<CgmColor> value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | List<CgmColor> |  |

### setIndex(int) {#setindex}

```java
public final void setIndex(int value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

### setLocalColorPrecision(int) {#setlocalcolorprecision}

```java
public final void setLocalColorPrecision(int value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

### setNx(int) {#setnx}

```java
public final void setNx(int value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

### setNy(int) {#setny}

```java
public final void setNy(int value)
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

