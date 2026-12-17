---
title: "Vector3Array Class"
linktitle: "Vector3Array"
articleTitle: "Vector3Array"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.glb.memory.Vector3Array class. Wraps an encoded `com.aspose.ms.System.ArraySegment` and exposes it as an `IList{Vector3}`."
type: docs
weight: 150
url: "/java/com.aspose.cad.fileformats.glb.memory/vector3array/"
keywords: "Vector3Array, com.aspose.cad.fileformats.glb.memory, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## Vector3Array class

Wraps an encoded `com.aspose.ms.System.ArraySegment` and exposes it as an `IList{Vector3}`.

```java
public class Vector3Array extends com.aspose.ms.lang.Struct<Vector3Array> implements com.aspose.ms.System.Collections.Generic.IGenericList<Vector3>, Cloneable
```

## Constructors

| Name | Description |
| --- | --- |
| [Vector3Array](#constructor)() | Initializes a new instance of the Vector3Array class. |
| [Vector3Array](#constructor_1)(ArraySegment&lt;Byte&gt;) | Initializes a new instance of the Vector3Array class. |
| [Vector3Array](#constructor_2)(ArraySegment&lt;Byte&gt;, int) | Initializes a new instance of the Vector3Array class. |
| [Vector3Array](#constructor_3)(ArraySegment&lt;Byte&gt;, int, EncodingType) | Initializes a new instance of the Vector3Array class. |
| [Vector3Array](#constructor_4)(ArraySegment&lt;Byte&gt;, int, EncodingType, boolean) | Initializes a new instance of the `Vector3Array` struct. |
| [Vector3Array](#constructor_5)(ArraySegment&lt;Byte&gt;, int, int, int) | Initializes a new instance of the Vector3Array class. |
| [Vector3Array](#constructor_6)(ArraySegment&lt;Byte&gt;, int, int, int, EncodingType) | Initializes a new instance of the Vector3Array class. |
| [Vector3Array](#constructor_7)(ArraySegment&lt;Byte&gt;, int, int, int, EncodingType, boolean) | Initializes a new instance of the `Vector3Array` struct. |

## Methods

| Name | Description |
| --- | --- |
| [Clone](#clone)() |  |
| [CloneTo](#cloneto)(Vector3Array) |  |
| [add](#add)(Vector3) |  |
| [addItem](#additem)(Vector3) |  |
| [clear](#clear)() |  |
| [clone](#clone)() |  |
| [contains](#contains)(Vector3) |  |
| [containsItem](#containsitem)(Vector3) |  |
| [copyTo](#copyto)(Vector3[], int) |  |
| [copyToTArray](#copytotarray)(Vector3[], int) |  |
| [equals](#equals)(Object) |  |
| [fill](#fill)(IGenericEnumerable&lt;Vector3&gt;) |  |
| [fill](#fill_1)(IGenericEnumerable&lt;Vector3&gt;, int) |  |
| [getClass](#getclass)() |  |
| [getCount](#getcount)() |  |
| [get_Item](#get_item)(int) |  |
| [hashCode](#hashcode)() |  |
| [indexOf](#indexof)(Vector3) |  |
| [indexOfItem](#indexofitem)(Vector3) |  |
| [insert](#insert)(int, Vector3) |  |
| [insertItem](#insertitem)(int, Vector3) |  |
| static [isEquals](#isequals)(Vector3Array, Vector3Array) |  |
| [isReadOnly](#isreadonly)() |  |
| [iterator](#iterator)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [remove](#remove)(Vector3) |  |
| [removeAt](#removeat)(int) |  |
| [removeItem](#removeitem)(Vector3) |  |
| [set_Item](#set_item)(int, Vector3) |  |
| [size](#size)() |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### Vector3Array() {#constructor}

Initializes a new instance of the Vector3Array class.

### Vector3Array(ArraySegment&lt;Byte&gt;) {#constructor_1}

Initializes a new instance of the Vector3Array class.

| Parameter | Type | Description |
| --- | --- | --- |
| source | ArraySegment<Byte> |  |

### Vector3Array(ArraySegment&lt;Byte&gt;, int) {#constructor_2}

Initializes a new instance of the Vector3Array class.

| Parameter | Type | Description |
| --- | --- | --- |
| source | ArraySegment<Byte> |  |
| byteStride | int |  |

### Vector3Array(ArraySegment&lt;Byte&gt;, int, EncodingType) {#constructor_3}

Initializes a new instance of the Vector3Array class.

| Parameter | Type | Description |
| --- | --- | --- |
| source | ArraySegment<Byte> |  |
| byteStride | int |  |
| encoding | EncodingType |  |

### Vector3Array(ArraySegment&lt;Byte&gt;, int, EncodingType, boolean) {#constructor_4}

Initializes a new instance of the [`Vector3Array`](../vector3array/) struct.

| Parameter | Type | Description |
| --- | --- | --- |
| source | ArraySegment<Byte> | The array range to wrap. |
| byteStride | int | The byte stride between elements. If the value is zero, the size of the item is used instead. |
| encoding | EncodingType | A value of [`EncodingType`](../../com.aspose.cad.fileformats.glb/encodingtype/). |
| normalized | boolean | `true` if values are normalized. |

### Vector3Array(ArraySegment&lt;Byte&gt;, int, int, int) {#constructor_5}

Initializes a new instance of the Vector3Array class.

| Parameter | Type | Description |
| --- | --- | --- |
| source | ArraySegment<Byte> |  |
| byteOffset | int |  |
| itemsCount | int |  |
| byteStride | int |  |

### Vector3Array(ArraySegment&lt;Byte&gt;, int, int, int, EncodingType) {#constructor_6}

Initializes a new instance of the Vector3Array class.

| Parameter | Type | Description |
| --- | --- | --- |
| source | ArraySegment<Byte> |  |
| byteOffset | int |  |
| itemsCount | int |  |
| byteStride | int |  |
| encoding | EncodingType |  |

### Vector3Array(ArraySegment&lt;Byte&gt;, int, int, int, EncodingType, boolean) {#constructor_7}

Initializes a new instance of the [`Vector3Array`](../vector3array/) struct.

| Parameter | Type | Description |
| --- | --- | --- |
| source | ArraySegment<Byte> | The array range to wrap. |
| byteOffset | int | The zero-based index of the first `byte` in `source`. |
| itemsCount | int | The number of [`Vector3`](../../com.aspose.cad.math/vector3/) items in `source`. |
| byteStride | int | The byte stride between elements. If the value is zero, the size of the item is used instead. |
| encoding | EncodingType | A value of [`EncodingType`](../../com.aspose.cad.fileformats.glb/encodingtype/). |
| normalized | boolean | `true` if values are normalized. |

### Clone() {#clone}

```java
public Vector3Array Clone()
```

**Returns:** [Vector3Array](../../../com.aspose.cad.fileformats.glb.memory/vector3array/)

### CloneTo(Vector3Array) {#cloneto}

```java
public void CloneTo(Vector3Array that)
```

| Parameter | Type | Description |
| --- | --- | --- |
| that | Vector3Array |  |

### add(Vector3) {#add}

```java
public final void add(Vector3 item)
```

| Parameter | Type | Description |
| --- | --- | --- |
| item | Vector3 |  |

### addItem(Vector3) {#additem}

```java
public final void addItem(Vector3 item)
```

| Parameter | Type | Description |
| --- | --- | --- |
| item | Vector3 |  |

### clear() {#clear}

```java
public final void clear()
```

### clone() {#clone}

```java
public Object clone()
```

**Returns:** [Object](https://docs.oracle.com/javase/8/docs/api/java/lang/Object.html)

### contains(Vector3) {#contains}

```java
public final boolean contains(Vector3 item)
```

| Parameter | Type | Description |
| --- | --- | --- |
| item | Vector3 |  |

**Returns:** boolean

### containsItem(Vector3) {#containsitem}

```java
public final boolean containsItem(Vector3 item)
```

| Parameter | Type | Description |
| --- | --- | --- |
| item | Vector3 |  |

**Returns:** boolean

### copyTo(Vector3[], int) {#copyto}

```java
public final void copyTo(Vector3[] array, int arrayIndex)
```

| Parameter | Type | Description |
| --- | --- | --- |
| array | Vector3[] |  |
| arrayIndex | int |  |

### copyToTArray(Vector3[], int) {#copytotarray}

```java
public final void copyToTArray(Vector3[] array, int arrayIndex)
```

| Parameter | Type | Description |
| --- | --- | --- |
| array | Vector3[] |  |
| arrayIndex | int |  |

### equals(Object) {#equals}

```java
public boolean equals(Object obj)
```

| Parameter | Type | Description |
| --- | --- | --- |
| obj | Object |  |

**Returns:** boolean

### fill(IGenericEnumerable&lt;Vector3&gt;) {#fill}

```java
public final void fill(com.aspose.ms.System.Collections.Generic.IGenericEnumerable<Vector3> values)
```

| Parameter | Type | Description |
| --- | --- | --- |
| values | IGenericEnumerable<Vector3> |  |

### fill(IGenericEnumerable&lt;Vector3&gt;, int) {#fill_1}

```java
public final void fill(com.aspose.ms.System.Collections.Generic.IGenericEnumerable<Vector3> values, int dstStart)
```

| Parameter | Type | Description |
| --- | --- | --- |
| values | IGenericEnumerable<Vector3> |  |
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
public final Vector3 get_Item(int index)
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int |  |

**Returns:** [Vector3](../../../com.aspose.cad.math/vector3/)

### hashCode() {#hashcode}

```java
public int hashCode()
```

**Returns:** int

### indexOf(Vector3) {#indexof}

```java
public final int indexOf(Vector3 item)
```

| Parameter | Type | Description |
| --- | --- | --- |
| item | Vector3 |  |

**Returns:** int

### indexOfItem(Vector3) {#indexofitem}

```java
public final int indexOfItem(Vector3 item)
```

| Parameter | Type | Description |
| --- | --- | --- |
| item | Vector3 |  |

**Returns:** int

### insert(int, Vector3) {#insert}

```java
public final void insert(int index, Vector3 item)
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int |  |
| item | Vector3 |  |

### insertItem(int, Vector3) {#insertitem}

```java
public final void insertItem(int index, Vector3 item)
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int |  |
| item | Vector3 |  |

### isEquals(Vector3Array, Vector3Array) {#isequals}

```java
public static boolean isEquals(Vector3Array obj1, Vector3Array obj2)
```

| Parameter | Type | Description |
| --- | --- | --- |
| obj1 | Vector3Array |  |
| obj2 | Vector3Array |  |

**Returns:** boolean

### isReadOnly() {#isreadonly}

```java
public final boolean isReadOnly()
```

**Returns:** boolean

### iterator() {#iterator}

```java
public final com.aspose.ms.System.Collections.Generic.IGenericEnumerator<Vector3> iterator()
```

**Returns:** IGenericEnumerator<[Vector3](../../../com.aspose.cad.math/vector3/)>

### notify() {#notify}

```java
public final void notify()
```

### notifyAll() {#notifyall}

```java
public final void notifyAll()
```

### remove(Vector3) {#remove}

```java
public final boolean remove(Vector3 item)
```

| Parameter | Type | Description |
| --- | --- | --- |
| item | Vector3 |  |

**Returns:** boolean

### removeAt(int) {#removeat}

```java
public final void removeAt(int index)
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int |  |

### removeItem(Vector3) {#removeitem}

```java
public final boolean removeItem(Vector3 item)
```

| Parameter | Type | Description |
| --- | --- | --- |
| item | Vector3 |  |

**Returns:** boolean

### set_Item(int, Vector3) {#set_item}

```java
public final void set_Item(int index, Vector3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int |  |
| value | Vector3 |  |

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

