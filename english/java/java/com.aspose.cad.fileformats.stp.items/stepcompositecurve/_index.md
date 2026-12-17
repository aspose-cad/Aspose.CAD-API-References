---
title: "StepCompositeCurve Class"
linktitle: "StepCompositeCurve"
articleTitle: "StepCompositeCurve"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.stp.items.StepCompositeCurve class. CompositeCurve class for STP file."
type: docs
weight: 240
url: "/java/com.aspose.cad.fileformats.stp.items/stepcompositecurve/"
keywords: "StepCompositeCurve, com.aspose.cad.fileformats.stp.items, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## StepCompositeCurve class

CompositeCurve class for STP file.

```java
public class StepCompositeCurve extends StepBoundedCurve
```

## Constructors

| Name | Description |
| --- | --- |
| [StepCompositeCurve](#constructor)() | Initializes a new instance of the StepCompositeCurve class. |
| [StepCompositeCurve](#constructor_1)(String, List&lt;StepRepresentationItem&gt;, boolean) | Initializes a new instance of the StepCompositeCurve class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [equals](../../com.aspose.cad.fileformats.stp.items/steprepresentationitem/#equals)(StepRepresentationItem) |  |
| [getArea](../../com.aspose.cad.fileformats.stp.items/steprepresentationitem/#getarea)() | Returns the area of the entity. |
| [getChilds](../../com.aspose.cad.fileformats.stp.items/steprepresentationitem/#getchilds)() | Gets the collection of a nested entities. |
| [getClass](#getclass)() |  |
| [getId](../../com.aspose.cad.fileformats.stp.items/steprepresentationitem/#getid)() | Gets the unique identifier of an object inside a drawing. |
| [getItemType](#getitemtype)() |  |
| [getLength](../../com.aspose.cad.fileformats.stp.items/steprepresentationitem/#getlength)() | Returns the length of the entity. |
| [getName](../../com.aspose.cad.fileformats.stp.items/steprepresentationitem/#getname)() |  |
| [getSegments](#getsegments)() |  |
| [getSelfIntersect](#getselfintersect)() |  |
| [getUId](../../com.aspose.cad.fileformats.stp.items/steprepresentationitem/#getuid)() |  |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [setName](../../com.aspose.cad.fileformats.stp.items/steprepresentationitem/#setname)(String) |  |
| [setSegments](#setsegments)(List&lt;StepRepresentationItem&gt;) |  |
| [setSelfIntersect](#setselfintersect)(boolean) |  |
| [setUId](../../com.aspose.cad.fileformats.stp.items/steprepresentationitem/#setuid)(int) |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### StepCompositeCurve() {#constructor}

Initializes a new instance of the StepCompositeCurve class.

### StepCompositeCurve(String, List&lt;StepRepresentationItem&gt;, boolean) {#constructor_1}

Initializes a new instance of the StepCompositeCurve class.

| Parameter | Type | Description |
| --- | --- | --- |
| name | String |  |
| segments | List<StepRepresentationItem> |  |
| selfIntersect | boolean |  |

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

### getItemType() {#getitemtype}

```java
public StepItemType getItemType()
```

**Returns:** [StepItemType](../../../com.aspose.cad.fileformats.stp.items/stepitemtype/)

### getSegments() {#getsegments}

```java
public final List<StepRepresentationItem> getSegments()
```

**Returns:** [List](https://docs.oracle.com/javase/8/docs/api/java/util/List.html)<[StepRepresentationItem](../../../com.aspose.cad.fileformats.stp.items/steprepresentationitem/)>

### getSelfIntersect() {#getselfintersect}

```java
public final boolean getSelfIntersect()
```

**Returns:** boolean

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

### setSegments(List&lt;StepRepresentationItem&gt;) {#setsegments}

```java
public final void setSegments(List<StepRepresentationItem> value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | List<StepRepresentationItem> |  |

### setSelfIntersect(boolean) {#setselfintersect}

```java
public final void setSelfIntersect(boolean value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | boolean |  |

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

* class [StepBoundedCurve](../stepboundedcurve/)
* namespace [com.aspose.cad.fileformats.stp.items](../../com.aspose.cad.fileformats.stp.items/)
* assembly [Aspose.CAD](../../)

