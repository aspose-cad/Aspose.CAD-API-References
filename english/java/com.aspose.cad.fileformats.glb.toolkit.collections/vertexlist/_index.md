---
title: "VertexList Class"
linktitle: "VertexList"
articleTitle: "VertexList"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.glb.toolkit.collections.VertexList class. Represent an ordered collection of `T` vertices, where every vertex is unique. `T`: A Ve..."
type: docs
weight: 40
url: "/java/com.aspose.cad.fileformats.glb.toolkit.collections/vertexlist/"
keywords: "VertexList, com.aspose.cad.fileformats.glb.toolkit.collections, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## VertexList class

Represent an ordered collection of `T` vertices, where every vertex is unique.

`T`: A Vertex type

```java
public class VertexList<T extends com.aspose.ms.lang.Struct<T>> implements com.aspose.ms.System.Collections.Generic.IGenericList<T>
```

## Constructors

| Name | Description |
| --- | --- |
| [VertexList](#constructor)() | Initializes a new instance of the VertexList class. |

## Methods

| Name | Description |
| --- | --- |
| [addItem](#additem)(T) |  |
| [applyTransform](#applytransform)(Func&lt;T,T&gt;) |  |
| [clear](#clear)() |  |
| [containsItem](#containsitem)(T) |  |
| [copyTo](#copyto)(VertexList&lt;T&gt;) |  |
| [copyToTArray](#copytotarray)(T[], int) |  |
| [equals](#equals)(Object) |  |
| [getClass](#getclass)() |  |
| [get_Item](#get_item)(int) |  |
| [hashCode](#hashcode)() |  |
| [indexOf](#indexof)(T) |  |
| [indexOfItem](#indexofitem)(T) |  |
| [insertItem](#insertitem)(int, T) |  |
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
| [use](#use)(T) |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### VertexList() {#constructor}

Initializes a new instance of the VertexList class.

### addItem(T) {#additem}

```java
public final void addItem(T item)
```

| Parameter | Type | Description |
| --- | --- | --- |
| item | T |  |

### applyTransform(Func&lt;T,T&gt;) {#applytransform}

```java
public final void applyTransform(com.aspose.delegates.Func<T,T> transformFunc)
```

| Parameter | Type | Description |
| --- | --- | --- |
| transformFunc | Func<T,T> |  |

### clear() {#clear}

```java
public final void clear()
```

### containsItem(T) {#containsitem}

```java
public final boolean containsItem(T item)
```

| Parameter | Type | Description |
| --- | --- | --- |
| item | T |  |

**Returns:** boolean

### copyTo(VertexList&lt;T&gt;) {#copyto}

```java
public final void copyTo(VertexList<T> dst)
```

| Parameter | Type | Description |
| --- | --- | --- |
| dst | VertexList<T> |  |

### copyToTArray(T[], int) {#copytotarray}

```java
public final void copyToTArray(T[] array, int arrayIndex)
```

| Parameter | Type | Description |
| --- | --- | --- |
| array | T[] |  |
| arrayIndex | int |  |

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

### indexOf(T) {#indexof}

```java
public final int indexOf(T v)
```

| Parameter | Type | Description |
| --- | --- | --- |
| v | T |  |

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

### use(T) {#use}

```java
public final int use(T v)
```

| Parameter | Type | Description |
| --- | --- | --- |
| v | T |  |

**Returns:** int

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

