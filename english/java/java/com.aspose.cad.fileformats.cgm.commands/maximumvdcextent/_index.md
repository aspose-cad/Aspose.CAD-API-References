---
title: "MaximumVdcExtent Class"
linktitle: "MaximumVdcExtent"
articleTitle: "MaximumVdcExtent"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.cgm.commands.MaximumVdcExtent class. Class=1, Element=17"
type: docs
weight: 1470
url: "/java/com.aspose.cad.fileformats.cgm.commands/maximumvdcextent/"
keywords: "MaximumVdcExtent, com.aspose.cad.fileformats.cgm.commands, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## MaximumVdcExtent class

Class=1, Element=17

```java
public class MaximumVdcExtent extends Command
```

## Constructors

| Name | Description |
| --- | --- |
| [MaximumVdcExtent](#constructor)(CgmFile) | Initializes a new instance of the MaximumVdcExtent class. |
| [MaximumVdcExtent](#constructor_1)(CgmFile, CgmPoint, CgmPoint) | Initializes a new instance of the MaximumVdcExtent class. |

## Methods

| Name | Description |
| --- | --- |
| static [assert_](../../com.aspose.cad.fileformats.cgm.commands/command/#assert_)(boolean, String) |  |
| [equals](#equals)(Object) |  |
| [getClass](#getclass)() |  |
| [getElementClass](../../com.aspose.cad.fileformats.cgm.commands/command/#getelementclass)() |  |
| [getElementId](../../com.aspose.cad.fileformats.cgm.commands/command/#getelementid)() |  |
| [getFirstCorner](#getfirstcorner)() |  |
| [getSecondCorner](#getsecondcorner)() |  |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [readFromBinary](#readfrombinary)(IBinaryReader) | Reads the binary data from the reader |
| [setFirstCorner](#setfirstcorner)(CgmPoint) |  |
| [setSecondCorner](#setsecondcorner)(CgmPoint) |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |
| [writeAsBinary](#writeasbinary)(IBinaryWriter) | Writes/exports the command as binary mode |
| [writeAsClearText](#writeascleartext)(IClearTextWriter) | Writes/exports the command as clear text mode |

### MaximumVdcExtent(CgmFile) {#constructor}

Initializes a new instance of the MaximumVdcExtent class.

| Parameter | Type | Description |
| --- | --- | --- |
| container | CgmFile |  |

### MaximumVdcExtent(CgmFile, CgmPoint, CgmPoint) {#constructor_1}

Initializes a new instance of the MaximumVdcExtent class.

| Parameter | Type | Description |
| --- | --- | --- |
| container | CgmFile |  |
| first | CgmPoint |  |
| second | CgmPoint |  |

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

### getFirstCorner() {#getfirstcorner}

```java
public final CgmPoint getFirstCorner()
```

**Returns:** [CgmPoint](../../../com.aspose.cad.fileformats.cgm.classes/cgmpoint/)

### getSecondCorner() {#getsecondcorner}

```java
public final CgmPoint getSecondCorner()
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

### setFirstCorner(CgmPoint) {#setfirstcorner}

```java
public final void setFirstCorner(CgmPoint value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | CgmPoint |  |

### setSecondCorner(CgmPoint) {#setsecondcorner}

```java
public final void setSecondCorner(CgmPoint value)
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

