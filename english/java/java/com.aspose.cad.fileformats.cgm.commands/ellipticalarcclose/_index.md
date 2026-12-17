---
title: "EllipticalArcClose Class"
linktitle: "EllipticalArcClose"
articleTitle: "EllipticalArcClose"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.cgm.commands.EllipticalArcClose class. Class=4, ElementId=19"
type: docs
weight: 870
url: "/java/com.aspose.cad.fileformats.cgm.commands/ellipticalarcclose/"
keywords: "EllipticalArcClose, com.aspose.cad.fileformats.cgm.commands, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## EllipticalArcClose class

Class=4, ElementId=19

```java
public class EllipticalArcClose extends EllipticalArc
```

## Constructors

| Name | Description |
| --- | --- |
| [EllipticalArcClose](#constructor)(CgmFile) | Initializes a new instance of the EllipticalArcClose class. |
| [EllipticalArcClose](#constructor_1)(CgmFile, ClosureType, double, double, double, double, CgmPoint, CgmPoint, CgmPoint) | Initializes a new instance of the EllipticalArcClose class. |

## Methods

| Name | Description |
| --- | --- |
| static [assert_](../../com.aspose.cad.fileformats.cgm.commands/command/#assert_)(boolean, String) |  |
| [equals](#equals)(Object) |  |
| [getCenter](../../com.aspose.cad.fileformats.cgm.commands/ellipseelement/#getcenter)() |  |
| [getClass](#getclass)() |  |
| [getClosureType](#getclosuretype)() |  |
| [getElementClass](../../com.aspose.cad.fileformats.cgm.commands/command/#getelementclass)() |  |
| [getElementId](../../com.aspose.cad.fileformats.cgm.commands/command/#getelementid)() |  |
| [getEndVectorDeltaX](../../com.aspose.cad.fileformats.cgm.commands/ellipticalarc/#getendvectordeltax)() |  |
| [getEndVectorDeltaY](../../com.aspose.cad.fileformats.cgm.commands/ellipticalarc/#getendvectordeltay)() |  |
| [getFirstConjugateDiameterEndPoint](../../com.aspose.cad.fileformats.cgm.commands/ellipseelement/#getfirstconjugatediameterendpoint)() |  |
| [getSecondConjugateDiameterEndPoint](../../com.aspose.cad.fileformats.cgm.commands/ellipseelement/#getsecondconjugatediameterendpoint)() |  |
| [getStartVectorDeltaX](../../com.aspose.cad.fileformats.cgm.commands/ellipticalarc/#getstartvectordeltax)() |  |
| [getStartVectorDeltaY](../../com.aspose.cad.fileformats.cgm.commands/ellipticalarc/#getstartvectordeltay)() |  |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [readFromBinary](#readfrombinary)(IBinaryReader) | Reads the binary data from the reader |
| [setCenter](../../com.aspose.cad.fileformats.cgm.commands/ellipseelement/#setcenter)(CgmPoint) |  |
| [setClosureType](#setclosuretype)(ClosureType) |  |
| [setEndVectorDeltaX](../../com.aspose.cad.fileformats.cgm.commands/ellipticalarc/#setendvectordeltax)(double) |  |
| [setEndVectorDeltaY](../../com.aspose.cad.fileformats.cgm.commands/ellipticalarc/#setendvectordeltay)(double) |  |
| [setFirstConjugateDiameterEndPoint](../../com.aspose.cad.fileformats.cgm.commands/ellipseelement/#setfirstconjugatediameterendpoint)(CgmPoint) |  |
| [setSecondConjugateDiameterEndPoint](../../com.aspose.cad.fileformats.cgm.commands/ellipseelement/#setsecondconjugatediameterendpoint)(CgmPoint) |  |
| [setStartVectorDeltaX](../../com.aspose.cad.fileformats.cgm.commands/ellipticalarc/#setstartvectordeltax)(double) |  |
| [setStartVectorDeltaY](../../com.aspose.cad.fileformats.cgm.commands/ellipticalarc/#setstartvectordeltay)(double) |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |
| [writeAsBinary](#writeasbinary)(IBinaryWriter) | Writes/exports the command as binary mode |
| [writeAsClearText](#writeascleartext)(IClearTextWriter) | Writes/exports the command as clear text mode |

### EllipticalArcClose(CgmFile) {#constructor}

Initializes a new instance of the EllipticalArcClose class.

| Parameter | Type | Description |
| --- | --- | --- |
| container | CgmFile |  |

### EllipticalArcClose(CgmFile, ClosureType, double, double, double, double, CgmPoint, CgmPoint, CgmPoint) {#constructor_1}

Initializes a new instance of the EllipticalArcClose class.

| Parameter | Type | Description |
| --- | --- | --- |
| container | CgmFile |  |
| type | ClosureType |  |
| startX | double |  |
| startY | double |  |
| endX | double |  |
| endY | double |  |
| center | CgmPoint |  |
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

### getClosureType() {#getclosuretype}

```java
public final ClosureType getClosureType()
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

### setClosureType(ClosureType) {#setclosuretype}

```java
public final void setClosureType(ClosureType value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | ClosureType |  |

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

* class [EllipticalArc](../ellipticalarc/)
* namespace [com.aspose.cad.fileformats.cgm.commands](../../com.aspose.cad.fileformats.cgm.commands/)
* assembly [Aspose.CAD](../../)

