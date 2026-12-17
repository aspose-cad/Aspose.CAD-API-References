---
title: "EllipseElement Class"
linktitle: "EllipseElement"
articleTitle: "EllipseElement"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.cgm.commands.EllipseElement class. Class=4, ElementId=17"
type: docs
weight: 850
url: "/java/com.aspose.cad.fileformats.cgm.commands/ellipseelement/"
keywords: "EllipseElement, com.aspose.cad.fileformats.cgm.commands, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## EllipseElement class

Class=4, ElementId=17

```java
public class EllipseElement extends Command
```

## Constructors

| Name | Description |
| --- | --- |
| [EllipseElement](#constructor)(CgmFile) | Initializes a new instance of the EllipseElement class. |
| [EllipseElement](#constructor_1)(CommandConstructorArguments) | Initializes a new instance of the EllipseElement class. |
| [EllipseElement](#constructor_2)(CgmFile, CgmPoint, CgmPoint, CgmPoint) | Initializes a new instance of the EllipseElement class. |

## Methods

| Name | Description |
| --- | --- |
| static [assert_](../../com.aspose.cad.fileformats.cgm.commands/command/#assert_)(boolean, String) |  |
| [equals](#equals)(Object) |  |
| [getCenter](#getcenter)() |  |
| [getClass](#getclass)() |  |
| [getElementClass](../../com.aspose.cad.fileformats.cgm.commands/command/#getelementclass)() |  |
| [getElementId](../../com.aspose.cad.fileformats.cgm.commands/command/#getelementid)() |  |
| [getFirstConjugateDiameterEndPoint](#getfirstconjugatediameterendpoint)() |  |
| [getSecondConjugateDiameterEndPoint](#getsecondconjugatediameterendpoint)() |  |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [readFromBinary](#readfrombinary)(IBinaryReader) | Reads the binary data from the reader |
| [setCenter](#setcenter)(CgmPoint) |  |
| [setFirstConjugateDiameterEndPoint](#setfirstconjugatediameterendpoint)(CgmPoint) |  |
| [setSecondConjugateDiameterEndPoint](#setsecondconjugatediameterendpoint)(CgmPoint) |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |
| [writeAsBinary](#writeasbinary)(IBinaryWriter) | Writes/exports the command as binary mode |
| [writeAsClearText](#writeascleartext)(IClearTextWriter) | Writes/exports the command as clear text mode |

### EllipseElement(CgmFile) {#constructor}

Initializes a new instance of the EllipseElement class.

| Parameter | Type | Description |
| --- | --- | --- |
| container | CgmFile |  |

### EllipseElement(CommandConstructorArguments) {#constructor_1}

Initializes a new instance of the EllipseElement class.

| Parameter | Type | Description |
| --- | --- | --- |
| args | CommandConstructorArguments |  |

### EllipseElement(CgmFile, CgmPoint, CgmPoint, CgmPoint) {#constructor_2}

Initializes a new instance of the EllipseElement class.

| Parameter | Type | Description |
| --- | --- | --- |
| container | CgmFile |  |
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

### getCenter() {#getcenter}

```java
public final CgmPoint getCenter()
```

**Returns:** [CgmPoint](../../../com.aspose.cad.fileformats.cgm.classes/cgmpoint/)

### getClass() {#getclass}

```java
public final Class getClass()
```

**Returns:** Class

### getFirstConjugateDiameterEndPoint() {#getfirstconjugatediameterendpoint}

```java
public final CgmPoint getFirstConjugateDiameterEndPoint()
```

**Returns:** [CgmPoint](../../../com.aspose.cad.fileformats.cgm.classes/cgmpoint/)

### getSecondConjugateDiameterEndPoint() {#getsecondconjugatediameterendpoint}

```java
public final CgmPoint getSecondConjugateDiameterEndPoint()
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

### setCenter(CgmPoint) {#setcenter}

```java
public final void setCenter(CgmPoint value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | CgmPoint |  |

### setFirstConjugateDiameterEndPoint(CgmPoint) {#setfirstconjugatediameterendpoint}

```java
public final void setFirstConjugateDiameterEndPoint(CgmPoint value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | CgmPoint |  |

### setSecondConjugateDiameterEndPoint(CgmPoint) {#setsecondconjugatediameterendpoint}

```java
public final void setSecondConjugateDiameterEndPoint(CgmPoint value)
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

