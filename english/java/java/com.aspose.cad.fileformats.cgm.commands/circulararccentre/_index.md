---
title: "CircularArcCentre Class"
linktitle: "CircularArcCentre"
articleTitle: "CircularArcCentre"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.cgm.commands.CircularArcCentre class. Class=4, ElementId=15"
type: docs
weight: 430
url: "/java/com.aspose.cad.fileformats.cgm.commands/circulararccentre/"
keywords: "CircularArcCentre, com.aspose.cad.fileformats.cgm.commands, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## CircularArcCentre class

Class=4, ElementId=15

```java
public class CircularArcCentre extends Command
```

## Constructors

| Name | Description |
| --- | --- |
| [CircularArcCentre](#constructor)(CgmFile) | Initializes a new instance of the CircularArcCentre class. |
| [CircularArcCentre](#constructor_1)(CgmFile, CgmPoint, double, double, double, double, double) | Initializes a new instance of the CircularArcCentre class. |
| [CircularArcCentre](#constructor_2)(CommandConstructorArguments) | Initializes a new instance of the CircularArcCentre class. |

## Methods

| Name | Description |
| --- | --- |
| static [assert_](../../com.aspose.cad.fileformats.cgm.commands/command/#assert_)(boolean, String) |  |
| [equals](#equals)(Object) |  |
| [getCenter](#getcenter)() |  |
| [getClass](#getclass)() |  |
| [getElementClass](../../com.aspose.cad.fileformats.cgm.commands/command/#getelementclass)() |  |
| [getElementId](../../com.aspose.cad.fileformats.cgm.commands/command/#getelementid)() |  |
| [getEndDeltaX](#getenddeltax)() |  |
| [getEndDeltaY](#getenddeltay)() |  |
| [getRadius](#getradius)() |  |
| [getStartDeltaX](#getstartdeltax)() |  |
| [getStartDeltaY](#getstartdeltay)() |  |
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

### CircularArcCentre(CgmFile) {#constructor}

Initializes a new instance of the CircularArcCentre class.

| Parameter | Type | Description |
| --- | --- | --- |
| container | CgmFile |  |

### CircularArcCentre(CgmFile, CgmPoint, double, double, double, double, double) {#constructor_1}

Initializes a new instance of the CircularArcCentre class.

| Parameter | Type | Description |
| --- | --- | --- |
| container | CgmFile |  |
| center | CgmPoint |  |
| startDeltaX | double |  |
| startDeltaY | double |  |
| endDeltaX | double |  |
| endDeltaY | double |  |
| radius | double |  |

### CircularArcCentre(CommandConstructorArguments) {#constructor_2}

Initializes a new instance of the CircularArcCentre class.

| Parameter | Type | Description |
| --- | --- | --- |
| args | CommandConstructorArguments |  |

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

### getEndDeltaX() {#getenddeltax}

```java
public final double getEndDeltaX()
```

**Returns:** double

### getEndDeltaY() {#getenddeltay}

```java
public final double getEndDeltaY()
```

**Returns:** double

### getRadius() {#getradius}

```java
public final double getRadius()
```

**Returns:** double

### getStartDeltaX() {#getstartdeltax}

```java
public final double getStartDeltaX()
```

**Returns:** double

### getStartDeltaY() {#getstartdeltay}

```java
public final double getStartDeltaY()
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

