---
title: "EllipticalArc Class"
linktitle: "EllipticalArc"
articleTitle: "EllipticalArc"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.cgm.commands.EllipticalArc class. Class=4, ElementId=18"
type: docs
weight: 860
url: "/java/com.aspose.cad.fileformats.cgm.commands/ellipticalarc/"
keywords: "EllipticalArc, com.aspose.cad.fileformats.cgm.commands, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## EllipticalArc class

Class=4, ElementId=18

```java
public class EllipticalArc extends EllipseElement
```

## Constructors

| Name | Description |
| --- | --- |
| [EllipticalArc](#constructor)(CgmFile) | Initializes a new instance of the EllipticalArc class. |
| [EllipticalArc](#constructor_1)(CommandConstructorArguments) | Initializes a new instance of the EllipticalArc class. |
| [EllipticalArc](#constructor_2)(CgmFile, double, double, double, double, CgmPoint, CgmPoint, CgmPoint) | Initializes a new instance of the EllipticalArc class. |

## Methods

| Name | Description |
| --- | --- |
| static [assert_](../../com.aspose.cad.fileformats.cgm.commands/command/#assert_)(boolean, String) |  |
| [equals](#equals)(Object) |  |
| [getCenter](../../com.aspose.cad.fileformats.cgm.commands/ellipseelement/#getcenter)() |  |
| [getClass](#getclass)() |  |
| [getElementClass](../../com.aspose.cad.fileformats.cgm.commands/command/#getelementclass)() |  |
| [getElementId](../../com.aspose.cad.fileformats.cgm.commands/command/#getelementid)() |  |
| [getEndVectorDeltaX](#getendvectordeltax)() |  |
| [getEndVectorDeltaY](#getendvectordeltay)() |  |
| [getFirstConjugateDiameterEndPoint](../../com.aspose.cad.fileformats.cgm.commands/ellipseelement/#getfirstconjugatediameterendpoint)() |  |
| [getSecondConjugateDiameterEndPoint](../../com.aspose.cad.fileformats.cgm.commands/ellipseelement/#getsecondconjugatediameterendpoint)() |  |
| [getStartVectorDeltaX](#getstartvectordeltax)() |  |
| [getStartVectorDeltaY](#getstartvectordeltay)() |  |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [readFromBinary](#readfrombinary)(IBinaryReader) | Reads the binary data from the reader |
| [setCenter](../../com.aspose.cad.fileformats.cgm.commands/ellipseelement/#setcenter)(CgmPoint) |  |
| [setEndVectorDeltaX](#setendvectordeltax)(double) |  |
| [setEndVectorDeltaY](#setendvectordeltay)(double) |  |
| [setFirstConjugateDiameterEndPoint](../../com.aspose.cad.fileformats.cgm.commands/ellipseelement/#setfirstconjugatediameterendpoint)(CgmPoint) |  |
| [setSecondConjugateDiameterEndPoint](../../com.aspose.cad.fileformats.cgm.commands/ellipseelement/#setsecondconjugatediameterendpoint)(CgmPoint) |  |
| [setStartVectorDeltaX](#setstartvectordeltax)(double) |  |
| [setStartVectorDeltaY](#setstartvectordeltay)(double) |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |
| [writeAsBinary](#writeasbinary)(IBinaryWriter) | Writes/exports the command as binary mode |
| [writeAsClearText](#writeascleartext)(IClearTextWriter) | Writes/exports the command as clear text mode |

### EllipticalArc(CgmFile) {#constructor}

Initializes a new instance of the EllipticalArc class.

| Parameter | Type | Description |
| --- | --- | --- |
| container | CgmFile |  |

### EllipticalArc(CommandConstructorArguments) {#constructor_1}

Initializes a new instance of the EllipticalArc class.

| Parameter | Type | Description |
| --- | --- | --- |
| args | CommandConstructorArguments |  |

### EllipticalArc(CgmFile, double, double, double, double, CgmPoint, CgmPoint, CgmPoint) {#constructor_2}

Initializes a new instance of the EllipticalArc class.

| Parameter | Type | Description |
| --- | --- | --- |
| container | CgmFile |  |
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

### getEndVectorDeltaX() {#getendvectordeltax}

```java
public final double getEndVectorDeltaX()
```

**Returns:** double

### getEndVectorDeltaY() {#getendvectordeltay}

```java
public final double getEndVectorDeltaY()
```

**Returns:** double

### getStartVectorDeltaX() {#getstartvectordeltax}

```java
public final double getStartVectorDeltaX()
```

**Returns:** double

### getStartVectorDeltaY() {#getstartvectordeltay}

```java
public final double getStartVectorDeltaY()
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

### setEndVectorDeltaX(double) {#setendvectordeltax}

```java
public final void setEndVectorDeltaX(double value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | double |  |

### setEndVectorDeltaY(double) {#setendvectordeltay}

```java
public final void setEndVectorDeltaY(double value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | double |  |

### setStartVectorDeltaX(double) {#setstartvectordeltax}

```java
public final void setStartVectorDeltaX(double value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | double |  |

### setStartVectorDeltaY(double) {#setstartvectordeltay}

```java
public final void setStartVectorDeltaY(double value)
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

* class [EllipseElement](../ellipseelement/)
* namespace [com.aspose.cad.fileformats.cgm.commands](../../com.aspose.cad.fileformats.cgm.commands/)
* assembly [Aspose.CAD](../../)

