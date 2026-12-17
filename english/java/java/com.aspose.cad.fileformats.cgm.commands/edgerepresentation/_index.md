---
title: "EdgeRepresentation Class"
linktitle: "EdgeRepresentation"
articleTitle: "EdgeRepresentation"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.cgm.commands.EdgeRepresentation class. Class=2, Element=15"
type: docs
weight: 780
url: "/java/com.aspose.cad.fileformats.cgm.commands/edgerepresentation/"
keywords: "EdgeRepresentation, com.aspose.cad.fileformats.cgm.commands, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## EdgeRepresentation class

Class=2, Element=15

```java
public class EdgeRepresentation extends Command
```

## Constructors

| Name | Description |
| --- | --- |
| [EdgeRepresentation](#constructor)(CgmFile) | Initializes a new instance of the EdgeRepresentation class. |
| [EdgeRepresentation](#constructor_1)(CgmFile, int, int, double, CgmColor) | Initializes a new instance of the EdgeRepresentation class. |

## Methods

| Name | Description |
| --- | --- |
| static [assert_](../../com.aspose.cad.fileformats.cgm.commands/command/#assert_)(boolean, String) |  |
| [equals](#equals)(Object) |  |
| [getBundleIndex](#getbundleindex)() |  |
| [getClass](#getclass)() |  |
| [getEdgeColor](#getedgecolor)() |  |
| [getEdgeType](#getedgetype)() |  |
| [getEdgeWidth](#getedgewidth)() |  |
| [getElementClass](../../com.aspose.cad.fileformats.cgm.commands/command/#getelementclass)() |  |
| [getElementId](../../com.aspose.cad.fileformats.cgm.commands/command/#getelementid)() |  |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [readFromBinary](#readfrombinary)(IBinaryReader) | Reads the binary data from the reader |
| [setBundleIndex](#setbundleindex)(int) |  |
| [setEdgeColor](#setedgecolor)(CgmColor) |  |
| [setEdgeType](#setedgetype)(int) |  |
| [setEdgeWidth](#setedgewidth)(double) |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |
| [writeAsBinary](#writeasbinary)(IBinaryWriter) | Writes/exports the command as binary mode |
| [writeAsClearText](#writeascleartext)(IClearTextWriter) | Writes/exports the command as clear text mode |

### EdgeRepresentation(CgmFile) {#constructor}

Initializes a new instance of the EdgeRepresentation class.

| Parameter | Type | Description |
| --- | --- | --- |
| container | CgmFile |  |

### EdgeRepresentation(CgmFile, int, int, double, CgmColor) {#constructor_1}

Initializes a new instance of the EdgeRepresentation class.

| Parameter | Type | Description |
| --- | --- | --- |
| container | CgmFile |  |
| index | int |  |
| type | int |  |
| width | double |  |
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

### getEdgeColor() {#getedgecolor}

```java
public final CgmColor getEdgeColor()
```

**Returns:** [CgmColor](../../../com.aspose.cad.fileformats.cgm.classes/cgmcolor/)

### getEdgeType() {#getedgetype}

```java
public final int getEdgeType()
```

**Returns:** int

### getEdgeWidth() {#getedgewidth}

```java
public final double getEdgeWidth()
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

### setEdgeColor(CgmColor) {#setedgecolor}

```java
public final void setEdgeColor(CgmColor value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | CgmColor |  |

### setEdgeType(int) {#setedgetype}

```java
public final void setEdgeType(int value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

### setEdgeWidth(double) {#setedgewidth}

```java
public final void setEdgeWidth(double value)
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

