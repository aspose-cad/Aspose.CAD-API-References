---
title: "CellArray Class"
linktitle: "CellArray"
articleTitle: "CellArray"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.cgm.commands.CellArray class. Class=4, ElementId=9"
type: docs
weight: 300
url: "/java/com.aspose.cad.fileformats.cgm.commands/cellarray/"
keywords: "CellArray, com.aspose.cad.fileformats.cgm.commands, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## CellArray class

Class=4, ElementId=9

```java
public class CellArray extends Command
```

## Constructors

| Name | Description |
| --- | --- |
| [CellArray](#constructor)(CgmFile) | Initializes a new instance of the CellArray class. |
| [CellArray](#constructor_1)(CgmFile, int, int, int, CgmPoint, CgmPoint, CgmPoint, int, CgmColor[]) | Initializes a new instance of the CellArray class. |

## Methods

| Name | Description |
| --- | --- |
| static [assert_](../../com.aspose.cad.fileformats.cgm.commands/command/#assert_)(boolean, String) |  |
| [equals](#equals)(Object) |  |
| [getClass](#getclass)() |  |
| [getColors](#getcolors)() | either the colors are filled or the colorIndexes depending on the color selection mode |
| [getElementClass](../../com.aspose.cad.fileformats.cgm.commands/command/#getelementclass)() |  |
| [getElementId](../../com.aspose.cad.fileformats.cgm.commands/command/#getelementid)() |  |
| [getLocalColorPrecision](#getlocalcolorprecision)() |  |
| [getNx](#getnx)() |  |
| [getNy](#getny)() |  |
| [getP](#getp)() |  |
| [getQ](#getq)() |  |
| [getR](#getr)() |  |
| [getRepresentationFlag](#getrepresentationflag)() |  |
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

### CellArray(CgmFile) {#constructor}

Initializes a new instance of the CellArray class.

| Parameter | Type | Description |
| --- | --- | --- |
| container | CgmFile |  |

### CellArray(CgmFile, int, int, int, CgmPoint, CgmPoint, CgmPoint, int, CgmColor[]) {#constructor_1}

Initializes a new instance of the CellArray class.

| Parameter | Type | Description |
| --- | --- | --- |
| container | CgmFile |  |
| repesentationFlag | int |  |
| nx | int |  |
| ny | int |  |
| p | CgmPoint |  |
| q | CgmPoint |  |
| r | CgmPoint |  |
| localColorPrecision | int |  |
| colors | CgmColor[] |  |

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

either the colors are filled or the colorIndexes depending on the color selection mode

```java
public final CgmColor[] getColors()
```

**Returns:** either the colors are filled or the colorIndexes depending on the color selection mode.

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

### getP() {#getp}

```java
public final CgmPoint getP()
```

**Returns:** [CgmPoint](../../../com.aspose.cad.fileformats.cgm.classes/cgmpoint/)

### getQ() {#getq}

```java
public final CgmPoint getQ()
```

**Returns:** [CgmPoint](../../../com.aspose.cad.fileformats.cgm.classes/cgmpoint/)

### getR() {#getr}

```java
public final CgmPoint getR()
```

**Returns:** [CgmPoint](../../../com.aspose.cad.fileformats.cgm.classes/cgmpoint/)

### getRepresentationFlag() {#getrepresentationflag}

```java
public final int getRepresentationFlag()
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

