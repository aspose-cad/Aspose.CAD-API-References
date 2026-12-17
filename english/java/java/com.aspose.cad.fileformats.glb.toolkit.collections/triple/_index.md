---
title: "Triple Class"
linktitle: "Triple"
articleTitle: "Triple"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.glb.toolkit.collections.Triple class. A fixed-size group of three values."
type: docs
weight: 20
url: "/java/com.aspose.cad.fileformats.glb.toolkit.collections/triple/"
keywords: "Triple, com.aspose.cad.fileformats.glb.toolkit.collections, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## Triple class

A fixed-size group of three values.

```java
public final class Triple<T> extends com.aspose.ms.lang.Struct<Triple> implements com.aspose.ms.System.Collections.Generic.IGenericList<T>, com.aspose.ms.System.IEquatable<Triple<T>>, Cloneable
```

## Constructors

| Name | Description |
| --- | --- |
| [Triple](#constructor)() | Initializes a new instance of the Triple class. |
| [Triple](#constructor_1)(T, T, T) | Initializes a new instance of the Triple class. |

## Methods

| Name | Description |
| --- | --- |
| [Clone](#clone)() |  |
| [CloneTo](#cloneto)(Triple) |  |
| [addItem](#additem)(T) |  |
| [clear](#clear)() |  |
| [clone](#clone)() |  |
| [containsItem](#containsitem)(T) |  |
| [copyToTArray](#copytotarray)(T[], int) |  |
| [equals](#equals)(Triple&lt;T&gt;) |  |
| [equals](#equals_1)(Object) |  |
| [getClass](#getclass)() |  |
| [getCount](#getcount)() |  |
| [get_Item](#get_item)(int) |  |
| [hashCode](#hashcode)() |  |
| [indexOfItem](#indexofitem)(T) |  |
| [insertItem](#insertitem)(int, T) |  |
| static [isEquals](#isequals)(Triple, Triple) |  |
| [isReadOnly](#isreadonly)() |  |
| [iterator](#iterator)() |  |
| [iterator_Rename_Namesake](#iterator_rename_namesake)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [removeAt](#removeat)(int) |  |
| [removeItem](#removeitem)(T) |  |
| [set_Item](#set_item)(int, T) |  |
| [size](#size)() |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

## Fields

| Name | Description |
| --- | --- |
| A |  |
| B |  |
| C |  |

### Triple() {#constructor}

Initializes a new instance of the Triple class.

### Triple(T, T, T) {#constructor_1}

Initializes a new instance of the Triple class.

| Parameter | Type | Description |
| --- | --- | --- |
| a | T |  |
| b | T |  |
| c | T |  |

### Clone() {#clone}

```java
public Triple<T> Clone()
```

**Returns:** [Triple](../../../com.aspose.cad.fileformats.glb.toolkit.collections/triple/)<T>

### CloneTo(Triple) {#cloneto}

```java
public void CloneTo(Triple that)
```

| Parameter | Type | Description |
| --- | --- | --- |
| that | Triple |  |

### addItem(T) {#additem}

```java
public final void addItem(T item)
```

| Parameter | Type | Description |
| --- | --- | --- |
| item | T |  |

### clear() {#clear}

```java
public final void clear()
```

### clone() {#clone}

```java
public Object clone()
```

**Returns:** [Object](https://docs.oracle.com/javase/8/docs/api/java/lang/Object.html)

### containsItem(T) {#containsitem}

```java
public final boolean containsItem(T item)
```

| Parameter | Type | Description |
| --- | --- | --- |
| item | T |  |

**Returns:** boolean

### copyToTArray(T[], int) {#copytotarray}

```java
public final void copyToTArray(T[] array, int arrayIndex)
```

| Parameter | Type | Description |
| --- | --- | --- |
| array | T[] |  |
| arrayIndex | int |  |

### equals(Triple&lt;T&gt;) {#equals}

```java
public final boolean equals(Triple<T> other)
```

| Parameter | Type | Description |
| --- | --- | --- |
| other | Triple<T> |  |

**Returns:** boolean

### equals(Object) {#equals_1}

```java
public boolean equals(Object obj)
```

| Parameter | Type | Description |
| --- | --- | --- |
| obj | Object |  |

**Returns:** boolean

### getClass() {#getclass}

```java
public final Class getClass()
```

**Returns:** Class

### getCount() {#getcount}

```java
public final int getCount()
```

**Returns:** int

### get_Item(int) {#get_item}

```java
public final T get_Item(int index)
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int |  |

**Returns:** T

### hashCode() {#hashcode}

```java
public int hashCode()
```

**Returns:** int

### indexOfItem(T) {#indexofitem}

```java
public final int indexOfItem(T item)
```

| Parameter | Type | Description |
| --- | --- | --- |
| item | T |  |

**Returns:** int

### insertItem(int, T) {#insertitem}

```java
public final void insertItem(int index, T item)
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int |  |
| item | T |  |

### isEquals(Triple, Triple) {#isequals}

```java
public static boolean isEquals(Triple obj1, Triple obj2)
```

| Parameter | Type | Description |
| --- | --- | --- |
| obj1 | Triple |  |
| obj2 | Triple |  |

**Returns:** boolean

### isReadOnly() {#isreadonly}

```java
public final boolean isReadOnly()
```

**Returns:** boolean

### iterator() {#iterator}

```java
public final com.aspose.ms.System.Collections.Generic.IGenericEnumerator<T> iterator()
```

**Returns:** IGenericEnumerator<T>

### iterator_Rename_Namesake() {#iterator_rename_namesake}

```java
public final com.aspose.ms.System.Collections.IEnumerator iterator_Rename_Namesake()
```

**Returns:** IEnumerator

### notify() {#notify}

```java
public final void notify()
```

### notifyAll() {#notifyall}

```java
public final void notifyAll()
```

### removeAt(int) {#removeat}

```java
public final void removeAt(int index)
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int |  |

### removeItem(T) {#removeitem}

```java
public final boolean removeItem(T item)
```

| Parameter | Type | Description |
| --- | --- | --- |
| item | T |  |

**Returns:** boolean

### set_Item(int, T) {#set_item}

```java
public final void set_Item(int index, T value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int |  |
| value | T |  |

### size() {#size}

```java
public final int size()
```

**Returns:** int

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

* namespace [com.aspose.cad.fileformats.glb.toolkit.collections](../../com.aspose.cad.fileformats.glb.toolkit.collections/)
* assembly [Aspose.CAD](../../)

