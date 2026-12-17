---
title: "BeginTileArray Class"
linktitle: "BeginTileArray"
articleTitle: "BeginTileArray"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.cgm.commands.BeginTileArray class. Class=0, ElementId=19"
type: docs
weight: 270
url: "/java/com.aspose.cad.fileformats.cgm.commands/begintilearray/"
keywords: "BeginTileArray, com.aspose.cad.fileformats.cgm.commands, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## BeginTileArray class

Class=0, ElementId=19

```java
public class BeginTileArray extends Command
```

## Constructors

| Name | Description |
| --- | --- |
| [BeginTileArray](#constructor)(CgmFile) | Initializes a new instance of the BeginTileArray class. |
| [BeginTileArray](#constructor_1)(CgmFile, CgmPoint, int, int, int, int, int, int, double, double, int, int, int, int) | Initializes a new instance of the BeginTileArray class. |

## Methods

| Name | Description |
| --- | --- |
| static [assert_](../../com.aspose.cad.fileformats.cgm.commands/command/#assert_)(boolean, String) |  |
| [equals](#equals)(Object) |  |
| [getCellPathDirection](#getcellpathdirection)() |  |
| [getCellSizeInLineDirection](#getcellsizeinlinedirection)() |  |
| [getCellSizeInPathDirection](#getcellsizeinpathdirection)() |  |
| [getClass](#getclass)() |  |
| [getElementClass](../../com.aspose.cad.fileformats.cgm.commands/command/#getelementclass)() |  |
| [getElementId](../../com.aspose.cad.fileformats.cgm.commands/command/#getelementid)() |  |
| [getImageOffsetInLineDirection](#getimageoffsetinlinedirection)() |  |
| [getImageOffsetInPathDirection](#getimageoffsetinpathdirection)() |  |
| [getLineProgressionDirection](#getlineprogressiondirection)() |  |
| [getNumberCellsInLineDirection](#getnumbercellsinlinedirection)() |  |
| [getNumberCellsInPathDirection](#getnumbercellsinpathdirection)() |  |
| [getNumberCellsPerTileInLineDirection](#getnumbercellspertileinlinedirection)() |  |
| [getNumberCellsPerTileInPathDirection](#getnumbercellspertileinpathdirection)() |  |
| [getNumberTilesInLineDirection](#getnumbertilesinlinedirection)() |  |
| [getNumberTilesInPathDirection](#getnumbertilesinpathdirection)() |  |
| [getPosition](#getposition)() |  |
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

### BeginTileArray(CgmFile) {#constructor}

Initializes a new instance of the BeginTileArray class.

| Parameter | Type | Description |
| --- | --- | --- |
| container | CgmFile |  |

### BeginTileArray(CgmFile, CgmPoint, int, int, int, int, int, int, double, double, int, int, int, int) {#constructor_1}

Initializes a new instance of the BeginTileArray class.

| Parameter | Type | Description |
| --- | --- | --- |
| container | CgmFile |  |
| position | CgmPoint |  |
| cellPathDirection | int |  |
| lineProgressionDirection | int |  |
| numberTilesInPathDirection | int |  |
| numberTilesInLineDirection | int |  |
| numberCellsPerTileInPathDirection | int |  |
| numberCellsPerTileInLineDirection | int |  |
| cellSizeInPathDirection | double |  |
| cellSizeInLineDirection | double |  |
| imageOffsetinPathDirection | int |  |
| imageOffsetInLineDirection | int |  |
| numberCellsInPathDirection | int |  |
| numberCellsInLineDirection | int |  |

### equals(Object) {#equals}

```java
public boolean equals(Object arg0)
```

| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | Object |  |

**Returns:** boolean

### getCellPathDirection() {#getcellpathdirection}

```java
public final int getCellPathDirection()
```

**Returns:** int

### getCellSizeInLineDirection() {#getcellsizeinlinedirection}

```java
public final double getCellSizeInLineDirection()
```

**Returns:** double

### getCellSizeInPathDirection() {#getcellsizeinpathdirection}

```java
public final double getCellSizeInPathDirection()
```

**Returns:** double

### getClass() {#getclass}

```java
public final Class getClass()
```

**Returns:** Class

### getImageOffsetInLineDirection() {#getimageoffsetinlinedirection}

```java
public final int getImageOffsetInLineDirection()
```

**Returns:** int

### getImageOffsetInPathDirection() {#getimageoffsetinpathdirection}

```java
public final int getImageOffsetInPathDirection()
```

**Returns:** int

### getLineProgressionDirection() {#getlineprogressiondirection}

```java
public final int getLineProgressionDirection()
```

**Returns:** int

### getNumberCellsInLineDirection() {#getnumbercellsinlinedirection}

```java
public final int getNumberCellsInLineDirection()
```

**Returns:** int

### getNumberCellsInPathDirection() {#getnumbercellsinpathdirection}

```java
public final int getNumberCellsInPathDirection()
```

**Returns:** int

### getNumberCellsPerTileInLineDirection() {#getnumbercellspertileinlinedirection}

```java
public final int getNumberCellsPerTileInLineDirection()
```

**Returns:** int

### getNumberCellsPerTileInPathDirection() {#getnumbercellspertileinpathdirection}

```java
public final int getNumberCellsPerTileInPathDirection()
```

**Returns:** int

### getNumberTilesInLineDirection() {#getnumbertilesinlinedirection}

```java
public final int getNumberTilesInLineDirection()
```

**Returns:** int

### getNumberTilesInPathDirection() {#getnumbertilesinpathdirection}

```java
public final int getNumberTilesInPathDirection()
```

**Returns:** int

### getPosition() {#getposition}

```java
public final CgmPoint getPosition()
```

**Returns:** [CgmPoint](../../../com.aspose.cad.fileformats.cgm.classes/cgmpoint/)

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

