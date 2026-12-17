---
title: "VdcExtent Class"
linktitle: "VdcExtent"
articleTitle: "VdcExtent"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.cgm.commands.VdcExtent class. Class=2, Element=6"
type: docs
weight: 2170
url: "/java/com.aspose.cad.fileformats.cgm.commands/vdcextent/"
keywords: "VdcExtent, com.aspose.cad.fileformats.cgm.commands, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## VdcExtent class

Class=2, Element=6

```java
public class VdcExtent extends Command
```

## Constructors

| Name | Description |
| --- | --- |
| [VdcExtent](#constructor)(CgmFile) | Initializes a new instance of the VdcExtent class. |
| [VdcExtent](#constructor_1)(CgmFile, CgmPoint, CgmPoint) | Initializes a new instance of the VdcExtent class. |

## Methods

| Name | Description |
| --- | --- |
| static [assert_](../../com.aspose.cad.fileformats.cgm.commands/command/#assert_)(boolean, String) |  |
| [equals](#equals)(Object) |  |
| [getClass](#getclass)() |  |
| [getElementClass](../../com.aspose.cad.fileformats.cgm.commands/command/#getelementclass)() |  |
| [getElementId](../../com.aspose.cad.fileformats.cgm.commands/command/#getelementid)() |  |
| [getLowerLeftCorner](#getlowerleftcorner)() |  |
| [getUpperRightCorner](#getupperrightcorner)() |  |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [readFromBinary](#readfrombinary)(IBinaryReader) | Reads the binary data from the reader |
| [setLowerLeftCorner](#setlowerleftcorner)(CgmPoint) |  |
| [setUpperRightCorner](#setupperrightcorner)(CgmPoint) |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |
| [writeAsBinary](#writeasbinary)(IBinaryWriter) | Writes/exports the command as binary mode |
| [writeAsClearText](#writeascleartext)(IClearTextWriter) | Writes/exports the command as clear text mode |

### VdcExtent(CgmFile) {#constructor}

Initializes a new instance of the VdcExtent class.

| Parameter | Type | Description |
| --- | --- | --- |
| container | CgmFile |  |

### VdcExtent(CgmFile, CgmPoint, CgmPoint) {#constructor_1}

Initializes a new instance of the VdcExtent class.

| Parameter | Type | Description |
| --- | --- | --- |
| container | CgmFile |  |
| lowerLeft | CgmPoint |  |
| upperRight | CgmPoint |  |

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

### getLowerLeftCorner() {#getlowerleftcorner}

```java
public final CgmPoint getLowerLeftCorner()
```

**Returns:** [CgmPoint](../../../com.aspose.cad.fileformats.cgm.classes/cgmpoint/)

### getUpperRightCorner() {#getupperrightcorner}

```java
public final CgmPoint getUpperRightCorner()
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

### setLowerLeftCorner(CgmPoint) {#setlowerleftcorner}

```java
public final void setLowerLeftCorner(CgmPoint value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | CgmPoint |  |

### setUpperRightCorner(CgmPoint) {#setupperrightcorner}

```java
public final void setUpperRightCorner(CgmPoint value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | CgmPoint |  |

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

