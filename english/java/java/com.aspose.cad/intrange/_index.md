---
title: "IntRange Class"
linktitle: "IntRange"
articleTitle: "IntRange"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.IntRange class. Class for representing sequence of elements"
type: docs
weight: 550
url: "/java/com.aspose.cad/intrange/"
keywords: "IntRange, com.aspose.cad, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## IntRange class

Class for representing sequence of elements

```java
public class IntRange
```

## Constructors

| Name | Description |
| --- | --- |
| [IntRange](#constructor)(int, int) | Initializes a new instance of the `IntRange` class. |
| [IntRange](#constructor_1)(int, int, int) | Initializes a new instance of the `IntRange` class. |
| [IntRange](#constructor_2)(int[]) | Initializes a new instance of the `IntRange` class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getArrayOneItemFromIndex](#getarrayoneitemfromindex)(int) | Returns one item array from specified index |
| [getClass](#getclass)() |  |
| [getRange](#getrange)() | Returns the range. |
| static [getRange](#getrange_1)(int, int, int) | Returns the count range of int elements starting at start |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [setRange](#setrange)(int[]) | Sets the range. |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### IntRange(int, int) {#constructor}

Initializes a new instance of the `IntRange` class.

| Parameter | Type | Description |
| --- | --- | --- |
| start | int | The start. |
| count | int | The count. |

### IntRange(int, int, int) {#constructor_1}

Initializes a new instance of the `IntRange` class.

| Parameter | Type | Description |
| --- | --- | --- |
| start | int | The start. |
| count | int | The count. |
| delta | int | The delta. |

### IntRange(int[]) {#constructor_2}

Initializes a new instance of the `IntRange` class.

| Parameter | Type | Description |
| --- | --- | --- |
| range | int[] | The range. |

### equals(Object) {#equals}

```java
public boolean equals(Object arg0)
```

| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | Object |  |

**Returns:** boolean

### getArrayOneItemFromIndex(int) {#getarrayoneitemfromindex}

Returns one item array from specified index

```java
public int[] getArrayOneItemFromIndex(int index)
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int | The range index. |

**Returns:** The array of `int`

| Exception | Condition |
| --- | --- |
| [IndexOutOFRangeException](../../../com.aspose.cad.cadexceptions/indexoutofrangeexception/) | Index is out of range |

### getClass() {#getclass}

```java
public final Class getClass()
```

**Returns:** Class

### getRange() {#getrange}

Returns the range.

```java
public int[] getRange()
```

**Returns:** The range.

### getRange(int, int, int) {#getrange_1}

Returns the count range of int elements starting at start

```java
public static int[] getRange(int start, int count, int delta)
```

| Parameter | Type | Description |
| --- | --- | --- |
| start | int | The start. |
| count | int | The count. |
| delta | int | The delta. |

**Returns:** Array of items

| Exception | Condition |
| --- | --- |
| ArgumentException | Count can not be lover than 1 or {D255958A-8513-4226-94B9-080D98F904A1}Start page can not be lover than 0 |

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

### setRange(int[]) {#setrange}

Sets the range.

```java
public void setRange(int[] value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int[] | The range. |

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

* namespace [com.aspose.cad](../../com.aspose.cad/)
* assembly [Aspose.CAD](../../)

