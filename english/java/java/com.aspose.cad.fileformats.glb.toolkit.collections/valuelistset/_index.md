---
title: "ValueListSet Class"
linktitle: "ValueListSet"
articleTitle: "ValueListSet"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.glb.toolkit.collections.ValueListSet class. Represents A specialised list that requires all elements to be unique. `T`: Any value ..."
type: docs
weight: 30
url: "/java/com.aspose.cad.fileformats.glb.toolkit.collections/valuelistset/"
keywords: "ValueListSet, com.aspose.cad.fileformats.glb.toolkit.collections, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## ValueListSet class

Represents A specialised list that requires all elements to be unique.

`T`: Any value type.

- This collection is based on `Dictionary{TKey, TValue}`
- Replaces `VertexList{T}`
- Designed to work with lists of vertices.
This collection is:
- like a HashSet, in the sense that every element must be unique.
- like a list, because elements can be accessed by index through [`ValueListSet.get_Item(int)`](./get_item/).
- `IndexOf(in T)` and `Use(in T)` are fast as in a HashSet.

```java
public class ValueListSet<T> implements com.aspose.ms.System.Collections.Generic.IGenericList<T>
```

## Constructors

| Name | Description |
| --- | --- |
| [ValueListSet](#constructor)() | Initializes a new instance of the ValueListSet class. |
| [ValueListSet](#constructor_1)(int) | Initializes a new instance of the ValueListSet class. |
| [ValueListSet](#constructor_2)(int, IEqualityComparer) | Initializes a new instance of the ValueListSet class. |

## Methods

| Name | Description |
| --- | --- |
| [add](#add)(T) |  |
| [addItem](#additem)(T) |  |
| [applyTransform](#applytransform)(Func&lt;T,T&gt;) |  |
| [clear](#clear)() |  |
| [contains](#contains)(T) |  |
| [containsItem](#containsitem)(T) |  |
| [copyTo](#copyto)(T[], int) |  |
| [copyTo](#copyto_1)(ValueListSet&lt;T&gt;) |  |
| [copyToTArray](#copytotarray)(T[], int) |  |
| [equals](#equals)(Object) |  |
| [exists](#exists)(int) |  |
| [getClass](#getclass)() |  |
| [getComparer](#getcomparer)() |  |
| [getIndices](#getindices)() |  |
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

### ValueListSet() {#constructor}

Initializes a new instance of the ValueListSet class.

### ValueListSet(int) {#constructor_1}

Initializes a new instance of the ValueListSet class.

| Parameter | Type | Description |
| --- | --- | --- |
| capacity | int |  |

### ValueListSet(int, IEqualityComparer) {#constructor_2}

Initializes a new instance of the ValueListSet class.

| Parameter | Type | Description |
| --- | --- | --- |
| capacity | int |  |
| comparer | IEqualityComparer |  |

### add(T) {#add}

```java
public final int add(T value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | T |  |

**Returns:** int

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

### contains(T) {#contains}

```java
public final boolean contains(T item)
```

| Parameter | Type | Description |
| --- | --- | --- |
| item | T |  |

**Returns:** boolean

### containsItem(T) {#containsitem}

```java
public final boolean containsItem(T item)
```

| Parameter | Type | Description |
| --- | --- | --- |
| item | T |  |

**Returns:** boolean

### copyTo(T[], int) {#copyto}

```java
public final void copyTo(T[] array, int arrayIndex)
```

| Parameter | Type | Description |
| --- | --- | --- |
| array | T[] |  |
| arrayIndex | int |  |

### copyTo(ValueListSet&lt;T&gt;) {#copyto_1}

```java
public final void copyTo(ValueListSet<T> dst)
```

| Parameter | Type | Description |
| --- | --- | --- |
| dst | ValueListSet<T> |  |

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

### exists(int) {#exists}

```java
public final boolean exists(int index)
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int |  |

**Returns:** boolean

### getClass() {#getclass}

```java
public final Class getClass()
```

**Returns:** Class

### getComparer() {#getcomparer}

```java
public final com.aspose.ms.System.Collections.IEqualityComparer getComparer()
```

**Returns:** IEqualityComparer

### getIndices() {#getindices}

```java
public final com.aspose.ms.System.Collections.IEnumerable getIndices()
```

**Returns:** [IEnumerable](https://learn.microsoft.com/dotnet/api/system.collections.generic.ienumerable-1)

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
public final int indexOf(T value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | T |  |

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
public com.aspose.ms.System.Collections.Generic.IGenericEnumerator<T> iterator()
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
public final void set_Item(int index, T item)
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int |  |
| item | T |  |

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
public final int use(T value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | T |  |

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

