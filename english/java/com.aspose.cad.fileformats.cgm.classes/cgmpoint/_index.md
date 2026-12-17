---
title: "CgmPoint Class"
linktitle: "CgmPoint"
articleTitle: "CgmPoint"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.cgm.classes.CgmPoint class. Represents a point parameter type"
type: docs
weight: 40
url: "/java/com.aspose.cad.fileformats.cgm.classes/cgmpoint/"
keywords: "CgmPoint, com.aspose.cad.fileformats.cgm.classes, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## CgmPoint class

Represents a point parameter type

```java
public final class CgmPoint implements com.aspose.ms.System.IEquatable<CgmPoint>, Comparable<CgmPoint>
```

## Constructors

| Name | Description |
| --- | --- |
| [CgmPoint](#constructor)(double, double) | Initializes a new instance of the CgmPoint class. |

## Methods

| Name | Description |
| --- | --- |
| [compareTo](#compareto)(CgmPoint) | sort CGMPoints to the leftest upper corner |
| static [compareValues](#comparevalues)(double, double) |  |
| [equals](#equals)(Object) |  |
| [equals](#equals_1)(CgmPoint) |  |
| [getClass](#getclass)() |  |
| [getX](#getx)() |  |
| [getY](#gety)() |  |
| [hashCode](#hashcode)() |  |
| static [isSame](#issame)(double, double) |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [setX](#setx)(double) |  |
| [setY](#sety)(double) |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### CgmPoint(double, double) {#constructor}

Initializes a new instance of the CgmPoint class.

| Parameter | Type | Description |
| --- | --- | --- |
| x | double |  |
| y | double |  |

### compareTo(CgmPoint) {#compareto}

sort CGMPoints to the leftest upper corner

```java
public final int compareTo(CgmPoint other)
```

| Parameter | Type | Description |
| --- | --- | --- |
| other | CgmPoint | An object to compare with this instance. |

**Returns:** A value that indicates the relative order of the objects being compared. The return value has these meanings: Value Meaning Less than zero This instance precedes in the sort order. Zero This instance occurs in the same position in the sort order as . Greater than zero This instance follows in the sort order.

| Exception | Condition |
| --- | --- |
| NotImplementedException | NotImplementedException |

### compareValues(double, double) {#comparevalues}

```java
public static int compareValues(double x, double y)
```

| Parameter | Type | Description |
| --- | --- | --- |
| x | double |  |
| y | double |  |

**Returns:** int

### equals(Object) {#equals}

```java
public boolean equals(Object obj)
```

| Parameter | Type | Description |
| --- | --- | --- |
| obj | Object |  |

**Returns:** boolean

### equals(CgmPoint) {#equals_1}

```java
public final boolean equals(CgmPoint other)
```

| Parameter | Type | Description |
| --- | --- | --- |
| other | CgmPoint |  |

**Returns:** boolean

### getClass() {#getclass}

```java
public final Class getClass()
```

**Returns:** Class

### getX() {#getx}

```java
public final double getX()
```

**Returns:** double

### getY() {#gety}

```java
public final double getY()
```

**Returns:** double

### hashCode() {#hashcode}

```java
public int hashCode()
```

**Returns:** int

### isSame(double, double) {#issame}

```java
public static boolean isSame(double x, double y)
```

| Parameter | Type | Description |
| --- | --- | --- |
| x | double |  |
| y | double |  |

**Returns:** boolean

### notify() {#notify}

```java
public final void notify()
```

### notifyAll() {#notifyall}

```java
public final void notifyAll()
```

### setX(double) {#setx}

```java
public final void setX(double value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | double |  |

### setY(double) {#sety}

```java
public final void setY(double value)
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

### See Also

* namespace [com.aspose.cad.fileformats.cgm.classes](../../com.aspose.cad.fileformats.cgm.classes/)
* assembly [Aspose.CAD](../../)

