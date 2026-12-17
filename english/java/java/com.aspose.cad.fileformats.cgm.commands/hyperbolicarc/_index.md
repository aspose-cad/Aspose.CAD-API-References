---
title: "HyperbolicArc Class"
linktitle: "HyperbolicArc"
articleTitle: "HyperbolicArc"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.cgm.commands.HyperbolicArc class. Class=4, ElementId=22"
type: docs
weight: 1160
url: "/java/com.aspose.cad.fileformats.cgm.commands/hyperbolicarc/"
keywords: "HyperbolicArc, com.aspose.cad.fileformats.cgm.commands, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## HyperbolicArc class

Class=4, ElementId=22

```java
public class HyperbolicArc extends Command
```

## Constructors

| Name | Description |
| --- | --- |
| [HyperbolicArc](#constructor)(CgmFile) | Initializes a new instance of the HyperbolicArc class. |
| [HyperbolicArc](#constructor_1)(CgmFile, CgmPoint, CgmPoint, CgmPoint, double, double, double, double) | Initializes a new instance of the HyperbolicArc class. |

## Methods

| Name | Description |
| --- | --- |
| static [assert_](../../com.aspose.cad.fileformats.cgm.commands/command/#assert_)(boolean, String) |  |
| [equals](#equals)(Object) |  |
| [getCenter](#getcenter)() |  |
| [getClass](#getclass)() |  |
| [getConjugateRadius](#getconjugateradius)() |  |
| [getElementClass](../../com.aspose.cad.fileformats.cgm.commands/command/#getelementclass)() |  |
| [getElementId](../../com.aspose.cad.fileformats.cgm.commands/command/#getelementid)() |  |
| [getEndX](#getendx)() |  |
| [getEndY](#getendy)() |  |
| [getStartX](#getstartx)() |  |
| [getStartY](#getstarty)() |  |
| [getTransverseRadius](#gettransverseradius)() |  |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [readFromBinary](#readfrombinary)(IBinaryReader) | Reads the binary data from the reader |
| [setCenter](#setcenter)(CgmPoint) |  |
| [setConjugateRadius](#setconjugateradius)(CgmPoint) |  |
| [setEndX](#setendx)(double) |  |
| [setEndY](#setendy)(double) |  |
| [setStartX](#setstartx)(double) |  |
| [setStartY](#setstarty)(double) |  |
| [setTransverseRadius](#settransverseradius)(CgmPoint) |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |
| [writeAsBinary](#writeasbinary)(IBinaryWriter) | Writes/exports the command as binary mode |
| [writeAsClearText](#writeascleartext)(IClearTextWriter) | Writes/exports the command as clear text mode |

### HyperbolicArc(CgmFile) {#constructor}

Initializes a new instance of the HyperbolicArc class.

| Parameter | Type | Description |
| --- | --- | --- |
| container | CgmFile |  |

### HyperbolicArc(CgmFile, CgmPoint, CgmPoint, CgmPoint, double, double, double, double) {#constructor_1}

Initializes a new instance of the HyperbolicArc class.

| Parameter | Type | Description |
| --- | --- | --- |
| container | CgmFile |  |
| center | CgmPoint |  |
| transverseRadius | CgmPoint |  |
| conjugateRadius | CgmPoint |  |
| startX | double |  |
| startY | double |  |
| endX | double |  |
| endY | double |  |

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

### getConjugateRadius() {#getconjugateradius}

```java
public final CgmPoint getConjugateRadius()
```

**Returns:** [CgmPoint](../../../com.aspose.cad.fileformats.cgm.classes/cgmpoint/)

### getEndX() {#getendx}

```java
public final double getEndX()
```

**Returns:** double

### getEndY() {#getendy}

```java
public final double getEndY()
```

**Returns:** double

### getStartX() {#getstartx}

```java
public final double getStartX()
```

**Returns:** double

### getStartY() {#getstarty}

```java
public final double getStartY()
```

**Returns:** double

### getTransverseRadius() {#gettransverseradius}

```java
public final CgmPoint getTransverseRadius()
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

### setConjugateRadius(CgmPoint) {#setconjugateradius}

```java
public final void setConjugateRadius(CgmPoint value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | CgmPoint |  |

### setEndX(double) {#setendx}

```java
public final void setEndX(double value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | double |  |

### setEndY(double) {#setendy}

```java
public final void setEndY(double value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | double |  |

### setStartX(double) {#setstartx}

```java
public final void setStartX(double value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | double |  |

### setStartY(double) {#setstarty}

```java
public final void setStartY(double value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | double |  |

### setTransverseRadius(CgmPoint) {#settransverseradius}

```java
public final void setTransverseRadius(CgmPoint value)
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

