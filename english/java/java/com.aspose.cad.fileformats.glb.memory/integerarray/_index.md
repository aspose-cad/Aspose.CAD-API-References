---
title: "IntegerArray Class"
linktitle: "IntegerArray"
articleTitle: "IntegerArray"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.glb.memory.IntegerArray class. Wraps an encoded `com.aspose.ms.System.ArraySegment` and exposes it as an `IList{UInt32}`."
type: docs
weight: 30
url: "/java/com.aspose.cad.fileformats.glb.memory/integerarray/"
keywords: "IntegerArray, com.aspose.cad.fileformats.glb.memory, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## IntegerArray class

Wraps an encoded `com.aspose.ms.System.ArraySegment` and exposes it as an `IList{UInt32}`.

```java
public final class IntegerArray extends com.aspose.ms.lang.Struct<IntegerArray> implements com.aspose.ms.System.Collections.Generic.IGenericList<Long>, Cloneable
```

## Constructors

| Name | Description |
| --- | --- |
| [IntegerArray](#constructor)() | Initializes a new instance of the IntegerArray class. |
| [IntegerArray](#constructor_1)(ArraySegment&lt;Byte&gt;) | Initializes a new instance of the IntegerArray class. |
| [IntegerArray](#constructor_2)(ArraySegment&lt;Byte&gt;, IndexEncodingType) | Initializes a new instance of the `IntegerArray` struct. |
| [IntegerArray](#constructor_3)(ArraySegment&lt;Byte&gt;, int, int, IndexEncodingType) | Initializes a new instance of the `IntegerArray` struct. |

## Methods

| Name | Description |
| --- | --- |
| [Clone](#clone)() |  |
| [CloneTo](#cloneto)(IntegerArray) |  |
| [add](#add)(long) |  |
| [addItem](#additem)(Long) |  |
| [clear](#clear)() |  |
| [clone](#clone)() |  |
| [contains](#contains)(long) |  |
| [containsItem](#containsitem)(Long) |  |
| [copyTo](#copyto)(long[], int) |  |
| [copyToTArray](#copytotarray)(Long[], int) |  |
| [equals](#equals)(Object) |  |
| [fill](#fill)(IGenericEnumerable&lt;Long&gt;) |  |
| [fill](#fill_1)(IGenericEnumerable&lt;Long&gt;, int) |  |
| [fillIntegers](#fillintegers)(IGenericEnumerable&lt;Integer&gt;) |  |
| [fillIntegers](#fillintegers_1)(IGenericEnumerable&lt;Integer&gt;, int) |  |
| [getClass](#getclass)() |  |
| [getCount](#getcount)() | Returns the number of elements in the range delimited by the `IntegerArray` |
| [get_Item](#get_item)(int) |  |
| [hashCode](#hashcode)() |  |
| [indexOf](#indexof)(long) |  |
| [indexOfItem](#indexofitem)(Long) |  |
| [insert](#insert)(int, long) |  |
| [insertItem](#insertitem)(int, Long) |  |
| static [isEquals](#isequals)(IntegerArray, IntegerArray) |  |
| [isReadOnly](#isreadonly)() |  |
| [iterator](#iterator)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [remove](#remove)(long) |  |
| [removeAt](#removeat)(int) |  |
| [removeItem](#removeitem)(Long) |  |
| [set_Item](#set_item)(int, Long) |  |
| [size](#size)() |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### IntegerArray() {#constructor}

Initializes a new instance of the IntegerArray class.

### IntegerArray(ArraySegment&lt;Byte&gt;) {#constructor_1}

Initializes a new instance of the IntegerArray class.

| Parameter | Type | Description |
| --- | --- | --- |
| source | ArraySegment<Byte> |  |

### IntegerArray(ArraySegment&lt;Byte&gt;, IndexEncodingType) {#constructor_2}

Initializes a new instance of the [`IntegerArray`](../integerarray/) struct.

| Parameter | Type | Description |
| --- | --- | --- |
| source | ArraySegment<Byte> | The array range to wrap. |
| encoding | IndexEncodingType | Byte encoding. |

### IntegerArray(ArraySegment&lt;Byte&gt;, int, int, IndexEncodingType) {#constructor_3}

Initializes a new instance of the [`IntegerArray`](../integerarray/) struct.

| Parameter | Type | Description |
| --- | --- | --- |
| source | ArraySegment<Byte> | The array range to wrap. |
| byteOffset | int | The zero-based index of the first `byte` in `source`. |
| itemsCount | int | The number of `long` items in `source`. |
| encoding | IndexEncodingType | Byte encoding. |

### Clone() {#clone}

```java
public IntegerArray Clone()
```

**Returns:** [IntegerArray](../../../com.aspose.cad.fileformats.glb.memory/integerarray/)

### CloneTo(IntegerArray) {#cloneto}

```java
public void CloneTo(IntegerArray that)
```

| Parameter | Type | Description |
| --- | --- | --- |
| that | IntegerArray |  |

### add(long) {#add}

```java
public final void add(long item)
```

| Parameter | Type | Description |
| --- | --- | --- |
| item | long |  |

### addItem(Long) {#additem}

```java
public final void addItem(Long item)
```

| Parameter | Type | Description |
| --- | --- | --- |
| item | Long |  |

### clear() {#clear}

```java
public final void clear()
```

### clone() {#clone}

```java
public Object clone()
```

**Returns:** [Object](https://docs.oracle.com/javase/8/docs/api/java/lang/Object.html)

### contains(long) {#contains}

```java
public final boolean contains(long item)
```

| Parameter | Type | Description |
| --- | --- | --- |
| item | long |  |

**Returns:** boolean

### containsItem(Long) {#containsitem}

```java
public final boolean containsItem(Long item)
```

| Parameter | Type | Description |
| --- | --- | --- |
| item | Long |  |

**Returns:** boolean

### copyTo(long[], int) {#copyto}

```java
public final void copyTo(long[] array, int arrayIndex)
```

| Parameter | Type | Description |
| --- | --- | --- |
| array | long[] |  |
| arrayIndex | int |  |

### copyToTArray(Long[], int) {#copytotarray}

```java
public final void copyToTArray(Long[] array, int arrayIndex)
```

| Parameter | Type | Description |
| --- | --- | --- |
| array | Long[] |  |
| arrayIndex | int |  |

### equals(Object) {#equals}

```java
public boolean equals(Object obj)
```

| Parameter | Type | Description |
| --- | --- | --- |
| obj | Object |  |

**Returns:** boolean

### fill(IGenericEnumerable&lt;Long&gt;) {#fill}

```java
public final void fill(com.aspose.ms.System.Collections.Generic.IGenericEnumerable<Long> values)
```

| Parameter | Type | Description |
| --- | --- | --- |
| values | IGenericEnumerable<Long> |  |

### fill(IGenericEnumerable&lt;Long&gt;, int) {#fill_1}

```java
public final void fill(com.aspose.ms.System.Collections.Generic.IGenericEnumerable<Long> values, int dstStart)
```

| Parameter | Type | Description |
| --- | --- | --- |
| values | IGenericEnumerable<Long> |  |
| dstStart | int |  |

### fillIntegers(IGenericEnumerable&lt;Integer&gt;) {#fillintegers}

```java
public final void fillIntegers(com.aspose.ms.System.Collections.Generic.IGenericEnumerable<Integer> values)
```

| Parameter | Type | Description |
| --- | --- | --- |
| values | IGenericEnumerable<Integer> |  |

### fillIntegers(IGenericEnumerable&lt;Integer&gt;, int) {#fillintegers_1}

```java
public final void fillIntegers(com.aspose.ms.System.Collections.Generic.IGenericEnumerable<Integer> values, int dstStart)
```

| Parameter | Type | Description |
| --- | --- | --- |
| values | IGenericEnumerable<Integer> |  |
| dstStart | int |  |

### getClass() {#getclass}

```java
public final Class getClass()
```

**Returns:** Class

### getCount() {#getcount}

Returns the number of elements in the range delimited by the [`IntegerArray`](../integerarray/)

```java
public final int getCount()
```

**Returns:** the number of elements in the range delimited by the [`IntegerArray`](../integerarray/).

### get_Item(int) {#get_item}

```java
public final Long get_Item(int index)
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int |  |

**Returns:** [Long](https://docs.oracle.com/javase/8/docs/api/java/lang/Long.html)

### hashCode() {#hashcode}

```java
public int hashCode()
```

**Returns:** int

### indexOf(long) {#indexof}

```java
public final int indexOf(long item)
```

| Parameter | Type | Description |
| --- | --- | --- |
| item | long |  |

**Returns:** int

### indexOfItem(Long) {#indexofitem}

```java
public final int indexOfItem(Long item)
```

| Parameter | Type | Description |
| --- | --- | --- |
| item | Long |  |

**Returns:** int

### insert(int, long) {#insert}

```java
public final void insert(int index, long item)
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int |  |
| item | long |  |

### insertItem(int, Long) {#insertitem}

```java
public final void insertItem(int index, Long item)
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int |  |
| item | Long |  |

### isEquals(IntegerArray, IntegerArray) {#isequals}

```java
public static boolean isEquals(IntegerArray obj1, IntegerArray obj2)
```

| Parameter | Type | Description |
| --- | --- | --- |
| obj1 | IntegerArray |  |
| obj2 | IntegerArray |  |

**Returns:** boolean

### isReadOnly() {#isreadonly}

```java
public final boolean isReadOnly()
```

**Returns:** boolean

### iterator() {#iterator}

```java
public final com.aspose.ms.System.Collections.Generic.IGenericEnumerator<Long> iterator()
```

**Returns:** IGenericEnumerator<[Long](https://docs.oracle.com/javase/8/docs/api/java/lang/Long.html)>

### notify() {#notify}

```java
public final void notify()
```

### notifyAll() {#notifyall}

```java
public final void notifyAll()
```

### remove(long) {#remove}

```java
public final boolean remove(long item)
```

| Parameter | Type | Description |
| --- | --- | --- |
| item | long |  |

**Returns:** boolean

### removeAt(int) {#removeat}

```java
public final void removeAt(int index)
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int |  |

### removeItem(Long) {#removeitem}

```java
public final boolean removeItem(Long item)
```

| Parameter | Type | Description |
| --- | --- | --- |
| item | Long |  |

**Returns:** boolean

### set_Item(int, Long) {#set_item}

```java
public final void set_Item(int index, Long value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int |  |
| value | Long |  |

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

* namespace [com.aspose.cad.fileformats.glb.memory](../../com.aspose.cad.fileformats.glb.memory/)
* assembly [Aspose.CAD](../../)

