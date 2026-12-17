---
title: "CircularArcCentreClose Class"
linktitle: "CircularArcCentreClose"
articleTitle: "CircularArcCentreClose"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.cgm.commands.CircularArcCentreClose class. Class=4, ElementId=16"
type: docs
weight: 440
url: "/java/com.aspose.cad.fileformats.cgm.commands/circulararccentreclose/"
keywords: "CircularArcCentreClose, com.aspose.cad.fileformats.cgm.commands, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## CircularArcCentreClose class

Class=4, ElementId=16

```java
public class CircularArcCentreClose extends CircularArcCentre
```

## Constructors

| Name | Description |
| --- | --- |
| [CircularArcCentreClose](#constructor)(CgmFile) | Initializes a new instance of the CircularArcCentreClose class. |
| [CircularArcCentreClose](#constructor_1)(CgmFile, CgmPoint, double, double, double, double, double, ClosureType) | Initializes a new instance of the CircularArcCentreClose class. |

## Methods

| Name | Description |
| --- | --- |
| static [assert_](../../com.aspose.cad.fileformats.cgm.commands/command/#assert_)(boolean, String) |  |
| [equals](#equals)(Object) |  |
| [getCenter](../../com.aspose.cad.fileformats.cgm.commands/circulararccentre/#getcenter)() |  |
| [getClass](#getclass)() |  |
| [getElementClass](../../com.aspose.cad.fileformats.cgm.commands/command/#getelementclass)() |  |
| [getElementId](../../com.aspose.cad.fileformats.cgm.commands/command/#getelementid)() |  |
| [getEndDeltaX](../../com.aspose.cad.fileformats.cgm.commands/circulararccentre/#getenddeltax)() |  |
| [getEndDeltaY](../../com.aspose.cad.fileformats.cgm.commands/circulararccentre/#getenddeltay)() |  |
| [getRadius](../../com.aspose.cad.fileformats.cgm.commands/circulararccentre/#getradius)() |  |
| [getStartDeltaX](../../com.aspose.cad.fileformats.cgm.commands/circulararccentre/#getstartdeltax)() |  |
| [getStartDeltaY](../../com.aspose.cad.fileformats.cgm.commands/circulararccentre/#getstartdeltay)() |  |
| [getType](#gettype)() |  |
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

### CircularArcCentreClose(CgmFile) {#constructor}

Initializes a new instance of the CircularArcCentreClose class.

| Parameter | Type | Description |
| --- | --- | --- |
| container | CgmFile |  |

### CircularArcCentreClose(CgmFile, CgmPoint, double, double, double, double, double, ClosureType) {#constructor_1}

Initializes a new instance of the CircularArcCentreClose class.

| Parameter | Type | Description |
| --- | --- | --- |
| container | CgmFile |  |
| center | CgmPoint |  |
| startDeltaX | double |  |
| startDeltaY | double |  |
| endDeltaX | double |  |
| endDeltaY | double |  |
| radius | double |  |
| closure | ClosureType |  |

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

* class [CircularArcCentre](../circulararccentre/)
* namespace [com.aspose.cad.fileformats.cgm.commands](../../com.aspose.cad.fileformats.cgm.commands/)
* assembly [Aspose.CAD](../../)

