---
title: "Vector2Array Class"
linktitle: "Vector2Array"
articleTitle: "Vector2Array"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.glb.memory.Vector2Array class. Wraps an encoded `com.aspose.ms.System.ArraySegment` and exposes it as an `IList{Vector2}`."
type: docs
weight: 140
url: "/java/com.aspose.cad.fileformats.glb.memory/vector2array/"
keywords: "Vector2Array, com.aspose.cad.fileformats.glb.memory, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## Vector2Array class

Wraps an encoded `com.aspose.ms.System.ArraySegment` and exposes it as an `IList{Vector2}`.

```java
public class Vector2Array extends com.aspose.ms.lang.Struct<Vector2Array> implements com.aspose.ms.System.Collections.Generic.IGenericList<Vector2>, Cloneable
```

## Constructors

| Name | Description |
| --- | --- |
| [Vector2Array](#constructor)() | Initializes a new instance of the Vector2Array class. |
| [Vector2Array](#constructor_1)(ArraySegment&lt;Byte&gt;) | Initializes a new instance of the Vector2Array class. |
| [Vector2Array](#constructor_2)(ArraySegment&lt;Byte&gt;, int) | Initializes a new instance of the Vector2Array class. |
| [Vector2Array](#constructor_3)(ArraySegment&lt;Byte&gt;, int, EncodingType) | Initializes a new instance of the Vector2Array class. |
| [Vector2Array](#constructor_4)(ArraySegment&lt;Byte&gt;, int, EncodingType, boolean) | Initializes a new instance of the `Vector2Array` struct. |
| [Vector2Array](#constructor_5)(ArraySegment&lt;Byte&gt;, int, int, int) | Initializes a new instance of the Vector2Array class. |
| [Vector2Array](#constructor_6)(ArraySegment&lt;Byte&gt;, int, int, int, EncodingType) | Initializes a new instance of the Vector2Array class. |
| [Vector2Array](#constructor_7)(ArraySegment&lt;Byte&gt;, int, int, int, EncodingType, boolean) | Initializes a new instance of the `Vector2Array` struct. |

## Methods

| Name | Description |
| --- | --- |
| [Clone](#clone)() |  |
| [CloneTo](#cloneto)(Vector2Array) |  |
| [add](#add)(Vector2) |  |
| [addItem](#additem)(Vector2) |  |
| [clear](#clear)() |  |
| [clone](#clone)() |  |
| [contains](#contains)(Vector2) |  |
| [containsItem](#containsitem)(Vector2) |  |
| [copyTo](#copyto)(Vector2[], int) |  |
| [copyToTArray](#copytotarray)(Vector2[], int) |  |
| [equals](#equals)(Object) |  |
| [fill](#fill)(IGenericEnumerable&lt;Vector2&gt;) |  |
| [fill](#fill_1)(IGenericEnumerable&lt;Vector2&gt;, int) |  |
| [getClass](#getclass)() |  |
| [getCount](#getcount)() |  |
| [get_Item](#get_item)(int) |  |
| [hashCode](#hashcode)() |  |
| [indexOf](#indexof)(Vector2) |  |
| [indexOfItem](#indexofitem)(Vector2) |  |
| [insert](#insert)(int, Vector2) |  |
| [insertItem](#insertitem)(int, Vector2) |  |
| static [isEquals](#isequals)(Vector2Array, Vector2Array) |  |
| [isReadOnly](#isreadonly)() |  |
| [iterator](#iterator)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [remove](#remove)(Vector2) |  |
| [removeAt](#removeat)(int) |  |
| [removeItem](#removeitem)(Vector2) |  |
| [set_Item](#set_item)(int, Vector2) |  |
| [size](#size)() |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### Vector2Array() {#constructor}

Initializes a new instance of the Vector2Array class.

### Vector2Array(ArraySegment&lt;Byte&gt;) {#constructor_1}

Initializes a new instance of the Vector2Array class.

| Parameter | Type | Description |
| --- | --- | --- |
| source | ArraySegment<Byte> |  |

### Vector2Array(ArraySegment&lt;Byte&gt;, int) {#constructor_2}

Initializes a new instance of the Vector2Array class.

| Parameter | Type | Description |
| --- | --- | --- |
| source | ArraySegment<Byte> |  |
| byteStride | int |  |

### Vector2Array(ArraySegment&lt;Byte&gt;, int, EncodingType) {#constructor_3}

Initializes a new instance of the Vector2Array class.

| Parameter | Type | Description |
| --- | --- | --- |
| source | ArraySegment<Byte> |  |
| byteStride | int |  |
| encoding | EncodingType |  |

### Vector2Array(ArraySegment&lt;Byte&gt;, int, EncodingType, boolean) {#constructor_4}

Initializes a new instance of the [`Vector2Array`](../vector2array/) struct.

| Parameter | Type | Description |
| --- | --- | --- |
| source | ArraySegment<Byte> | The array range to wrap. |
| byteStride | int | The byte stride between elements. If the value is zero, the size of the item is used instead. |
| encoding | EncodingType | A value of [`EncodingType`](../../com.aspose.cad.fileformats.glb/encodingtype/). |
| normalized | boolean | `true` if values are normalized. |

### Vector2Array(ArraySegment&lt;Byte&gt;, int, int, int) {#constructor_5}

Initializes a new instance of the Vector2Array class.

| Parameter | Type | Description |
| --- | --- | --- |
| source | ArraySegment<Byte> |  |
| byteOffset | int |  |
| itemsCount | int |  |
| byteStride | int |  |

### Vector2Array(ArraySegment&lt;Byte&gt;, int, int, int, EncodingType) {#constructor_6}

Initializes a new instance of the Vector2Array class.

| Parameter | Type | Description |
| --- | --- | --- |
| source | ArraySegment<Byte> |  |
| byteOffset | int |  |
| itemsCount | int |  |
| byteStride | int |  |
| encoding | EncodingType |  |

### Vector2Array(ArraySegment&lt;Byte&gt;, int, int, int, EncodingType, boolean) {#constructor_7}

Initializes a new instance of the [`Vector2Array`](../vector2array/) struct.

| Parameter | Type | Description |
| --- | --- | --- |
| source | ArraySegment<Byte> | The array range to wrap. |
| byteOffset | int | The zero-based index of the first `byte` in `source`. |
| itemsCount | int | >The number of [`Vector2`](../../com.aspose.cad.math/vector2/) items in `source`. |
| byteStride | int | The byte stride between elements. If the value is zero, the size of the item is used instead. |
| encoding | EncodingType | A value of [`EncodingType`](../../com.aspose.cad.fileformats.glb/encodingtype/). |
| normalized | boolean | `true` if values are normalized. |

### Clone() {#clone}

```java
public Vector2Array Clone()
```

**Returns:** [Vector2Array](../../../com.aspose.cad.fileformats.glb.memory/vector2array/)

### CloneTo(Vector2Array) {#cloneto}

```java
public void CloneTo(Vector2Array that)
```

| Parameter | Type | Description |
| --- | --- | --- |
| that | Vector2Array |  |

### add(Vector2) {#add}

```java
public final void add(Vector2 item)
```

| Parameter | Type | Description |
| --- | --- | --- |
| item | Vector2 |  |

### addItem(Vector2) {#additem}

```java
public final void addItem(Vector2 item)
```

| Parameter | Type | Description |
| --- | --- | --- |
| item | Vector2 |  |

### clear() {#clear}

```java
public final void clear()
```

### clone() {#clone}

```java
public Object clone()
```

**Returns:** [Object](https://docs.oracle.com/javase/8/docs/api/java/lang/Object.html)

### contains(Vector2) {#contains}

```java
public final boolean contains(Vector2 item)
```

| Parameter | Type | Description |
| --- | --- | --- |
| item | Vector2 |  |

**Returns:** boolean

### containsItem(Vector2) {#containsitem}

```java
public final boolean containsItem(Vector2 item)
```

| Parameter | Type | Description |
| --- | --- | --- |
| item | Vector2 |  |

**Returns:** boolean

### copyTo(Vector2[], int) {#copyto}

```java
public final void copyTo(Vector2[] array, int arrayIndex)
```

| Parameter | Type | Description |
| --- | --- | --- |
| array | Vector2[] |  |
| arrayIndex | int |  |

### copyToTArray(Vector2[], int) {#copytotarray}

```java
public final void copyToTArray(Vector2[] array, int arrayIndex)
```

| Parameter | Type | Description |
| --- | --- | --- |
| array | Vector2[] |  |
| arrayIndex | int |  |

### equals(Object) {#equals}

```java
public boolean equals(Object obj)
```

| Parameter | Type | Description |
| --- | --- | --- |
| obj | Object |  |

**Returns:** boolean

### fill(IGenericEnumerable&lt;Vector2&gt;) {#fill}

```java
public final void fill(com.aspose.ms.System.Collections.Generic.IGenericEnumerable<Vector2> values)
```

| Parameter | Type | Description |
| --- | --- | --- |
| values | IGenericEnumerable<Vector2> |  |

### fill(IGenericEnumerable&lt;Vector2&gt;, int) {#fill_1}

```java
public final void fill(com.aspose.ms.System.Collections.Generic.IGenericEnumerable<Vector2> values, int dstStart)
```

| Parameter | Type | Description |
| --- | --- | --- |
| values | IGenericEnumerable<Vector2> |  |
| dstStart | int |  |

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
public final Vector2 get_Item(int index)
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int |  |

**Returns:** [Vector2](../../../com.aspose.cad.math/vector2/)

### hashCode() {#hashcode}

```java
public int hashCode()
```

**Returns:** int

### indexOf(Vector2) {#indexof}

```java
public final int indexOf(Vector2 item)
```

| Parameter | Type | Description |
| --- | --- | --- |
| item | Vector2 |  |

**Returns:** int

### indexOfItem(Vector2) {#indexofitem}

```java
public final int indexOfItem(Vector2 item)
```

| Parameter | Type | Description |
| --- | --- | --- |
| item | Vector2 |  |

**Returns:** int

### insert(int, Vector2) {#insert}

```java
public final void insert(int index, Vector2 item)
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int |  |
| item | Vector2 |  |

### insertItem(int, Vector2) {#insertitem}

```java
public final void insertItem(int index, Vector2 item)
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int |  |
| item | Vector2 |  |

### isEquals(Vector2Array, Vector2Array) {#isequals}

```java
public static boolean isEquals(Vector2Array obj1, Vector2Array obj2)
```

| Parameter | Type | Description |
| --- | --- | --- |
| obj1 | Vector2Array |  |
| obj2 | Vector2Array |  |

**Returns:** boolean

### isReadOnly() {#isreadonly}

```java
public final boolean isReadOnly()
```

**Returns:** boolean

### iterator() {#iterator}

```java
public final com.aspose.ms.System.Collections.Generic.IGenericEnumerator<Vector2> iterator()
```

**Returns:** IGenericEnumerator<[Vector2](../../../com.aspose.cad.math/vector2/)>

### notify() {#notify}

```java
public final void notify()
```

### notifyAll() {#notifyall}

```java
public final void notifyAll()
```

### remove(Vector2) {#remove}

```java
public final boolean remove(Vector2 item)
```

| Parameter | Type | Description |
| --- | --- | --- |
| item | Vector2 |  |

**Returns:** boolean

### removeAt(int) {#removeat}

```java
public final void removeAt(int index)
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int |  |

### removeItem(Vector2) {#removeitem}

```java
public final boolean removeItem(Vector2 item)
```

| Parameter | Type | Description |
| --- | --- | --- |
| item | Vector2 |  |

**Returns:** boolean

### set_Item(int, Vector2) {#set_item}

```java
public final void set_Item(int index, Vector2 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int |  |
| value | Vector2 |  |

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

