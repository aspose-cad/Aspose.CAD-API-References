---
title: "CircularArc3PointClose Class"
linktitle: "CircularArc3PointClose"
articleTitle: "CircularArc3PointClose"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.cgm.commands.CircularArc3PointClose class. Class=4, ElementId=14"
type: docs
weight: 420
url: "/java/com.aspose.cad.fileformats.cgm.commands/circulararc3pointclose/"
keywords: "CircularArc3PointClose, com.aspose.cad.fileformats.cgm.commands, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## CircularArc3PointClose class

Class=4, ElementId=14

```java
public class CircularArc3PointClose extends CircularArc3Point
```

## Constructors

| Name | Description |
| --- | --- |
| [CircularArc3PointClose](#constructor)(CgmFile) | Initializes a new instance of the CircularArc3PointClose class. |
| [CircularArc3PointClose](#constructor_1)(CgmFile, CgmPoint, CgmPoint, CgmPoint, ClosureType) | Initializes a new instance of the CircularArc3PointClose class. |

## Methods

| Name | Description |
| --- | --- |
| static [assert_](../../com.aspose.cad.fileformats.cgm.commands/command/#assert_)(boolean, String) |  |
| [equals](#equals)(Object) |  |
| [getClass](#getclass)() |  |
| [getElementClass](../../com.aspose.cad.fileformats.cgm.commands/command/#getelementclass)() |  |
| [getElementId](../../com.aspose.cad.fileformats.cgm.commands/command/#getelementid)() |  |
| [getP1](../../com.aspose.cad.fileformats.cgm.commands/circulararc3point/#getp1)() |  |
| [getP2](../../com.aspose.cad.fileformats.cgm.commands/circulararc3point/#getp2)() |  |
| [getP3](../../com.aspose.cad.fileformats.cgm.commands/circulararc3point/#getp3)() |  |
| [getType](#gettype)() |  |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [readFromBinary](#readfrombinary)(IBinaryReader) | Reads the binary data from the reader |
| [setP1](../../com.aspose.cad.fileformats.cgm.commands/circulararc3point/#setp1)(CgmPoint) |  |
| [setP2](../../com.aspose.cad.fileformats.cgm.commands/circulararc3point/#setp2)(CgmPoint) |  |
| [setP3](../../com.aspose.cad.fileformats.cgm.commands/circulararc3point/#setp3)(CgmPoint) |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |
| [writeAsBinary](#writeasbinary)(IBinaryWriter) | Writes/exports the command as binary mode |
| [writeAsClearText](#writeascleartext)(IClearTextWriter) | Writes/exports the command as clear text mode |

### CircularArc3PointClose(CgmFile) {#constructor}

Initializes a new instance of the CircularArc3PointClose class.

| Parameter | Type | Description |
| --- | --- | --- |
| container | CgmFile |  |

### CircularArc3PointClose(CgmFile, CgmPoint, CgmPoint, CgmPoint, ClosureType) {#constructor_1}

Initializes a new instance of the CircularArc3PointClose class.

| Parameter | Type | Description |
| --- | --- | --- |
| container | CgmFile |  |
| p1 | CgmPoint |  |
| p2 | CgmPoint |  |
| p3 | CgmPoint |  |
| closureType | ClosureType |  |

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

### getType() {#gettype}

```java
public final ClosureType getType()
```

**Returns:** [ClosureType](../../../com.aspose.cad.fileformats.cgm.enums/closuretype/)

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

* class [CircularArc3Point](../circulararc3point/)
* namespace [com.aspose.cad.fileformats.cgm.commands](../../com.aspose.cad.fileformats.cgm.commands/)
* assembly [Aspose.CAD](../../)

