---
title: "DgnConeElement Class"
linktitle: "DgnConeElement"
articleTitle: "DgnConeElement"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.dgn.dgnelements.DgnConeElement class. Represents Cone element"
type: docs
weight: 80
url: "/java/com.aspose.cad.fileformats.dgn.dgnelements/dgnconeelement/"
keywords: "DgnConeElement, com.aspose.cad.fileformats.dgn.dgnelements, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## DgnConeElement class

Represents Cone element

```java
public class DgnConeElement extends DgnDrawingElementBaseQuaternion
```

## Constructors

| Name | Description |
| --- | --- |
| [DgnConeElement](#constructor)(byte[], boolean) | Initializes a new instance of the `DgnConeElement` class from raw data |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getChilds](../../com.aspose.cad.fileformats.dgn.dgnelements/dgnelementbase/#getchilds)() | Gets the collection of a nested entities. |
| [getClass](#getclass)() |  |
| [getFirstCircle](#getfirstcircle)() | Returns first circle |
| [getId](../../com.aspose.cad.fileformats.dgn.dgnelements/dgnelementbase/#getid)() | Gets the unique identifier of an object inside a drawing. |
| [getMaxPoint](#getmaxpoint)() | Returns the max point of object. |
| [getMetadata](../../com.aspose.cad.fileformats.dgn.dgnelements/dgnelementbase/#getmetadata)() | Returns element metadata |
| [getMinPoint](#getminpoint)() | Returns the min point of object. |
| [getQuaternionRotations](../../com.aspose.cad.fileformats.dgn.dgnelements/dgndrawingelementbasequaternion/#getquaternionrotations)() | Returns |
| [getSecondCircle](#getsecondcircle)() | Returns second circle |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### DgnConeElement(byte[], boolean) {#constructor}

Initializes a new instance of the `DgnConeElement` class from raw data

Initializes a new instance of the `DgnArcElement` class

| Parameter | Type | Description |
| --- | --- | --- |
| rawData | byte[] | raw data |
| is3DElementExpected | boolean | is 3D object expected |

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

### getFirstCircle() {#getfirstcircle}

Returns first circle

```java
public DgnCircle getFirstCircle()
```

**Returns:** first circle.

### getMaxPoint() {#getmaxpoint}

Returns the max point of object.

```java
public Cad3DPoint getMaxPoint()
```

**Returns:** Max point of object.

### getMinPoint() {#getminpoint}

Returns the min point of object.

```java
public Cad3DPoint getMinPoint()
```

**Returns:** Min point of object.

### getSecondCircle() {#getsecondcircle}

Returns second circle

```java
public DgnCircle getSecondCircle()
```

**Returns:** second circle.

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

### See Also

* class [DgnDrawingElementBaseQuaternion](../dgndrawingelementbasequaternion/)
* namespace [com.aspose.cad.fileformats.dgn.dgnelements](../../com.aspose.cad.fileformats.dgn.dgnelements/)
* assembly [Aspose.CAD](../../)

