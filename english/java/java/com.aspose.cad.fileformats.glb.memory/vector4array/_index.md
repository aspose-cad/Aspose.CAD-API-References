---
title: "Vector4Array Class"
linktitle: "Vector4Array"
articleTitle: "Vector4Array"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.glb.memory.Vector4Array class. Wraps an encoded `com.aspose.ms.System.ArraySegment` and exposes it as an `IList{Vector4}`."
type: docs
weight: 160
url: "/java/com.aspose.cad.fileformats.glb.memory/vector4array/"
keywords: "Vector4Array, com.aspose.cad.fileformats.glb.memory, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## Vector4Array class

Wraps an encoded `com.aspose.ms.System.ArraySegment` and exposes it as an `IList{Vector4}`.

```java
public class Vector4Array extends com.aspose.ms.lang.Struct<Vector4Array> implements com.aspose.ms.System.Collections.Generic.IGenericList<Vector4>, Cloneable
```

## Constructors

| Name | Description |
| --- | --- |
| [Vector4Array](#constructor)() | Initializes a new instance of the Vector4Array class. |
| [Vector4Array](#constructor_1)(ArraySegment&lt;Byte&gt;) | Initializes a new instance of the Vector4Array class. |
| [Vector4Array](#constructor_2)(ArraySegment&lt;Byte&gt;, int) | Initializes a new instance of the Vector4Array class. |
| [Vector4Array](#constructor_3)(ArraySegment&lt;Byte&gt;, int, EncodingType) | Initializes a new instance of the Vector4Array class. |
| [Vector4Array](#constructor_4)(ArraySegment&lt;Byte&gt;, int, EncodingType, boolean) | Initializes a new instance of the `Vector4Array` struct. |
| [Vector4Array](#constructor_5)(ArraySegment&lt;Byte&gt;, int, int, int) | Initializes a new instance of the Vector4Array class. |
| [Vector4Array](#constructor_6)(ArraySegment&lt;Byte&gt;, int, int, int, EncodingType) | Initializes a new instance of the Vector4Array class. |
| [Vector4Array](#constructor_7)(ArraySegment&lt;Byte&gt;, int, int, int, EncodingType, boolean) | Initializes a new instance of the `Vector4Array` struct. |

## Methods

| Name | Description |
| --- | --- |
| [Clone](#clone)() |  |
| [CloneTo](#cloneto)(Vector4Array) |  |
| [add](#add)(Vector4) |  |
| [addItem](#additem)(Vector4) |  |
| [clear](#clear)() |  |
| [clone](#clone)() |  |
| [contains](#contains)(Vector4) |  |
| [containsItem](#containsitem)(Vector4) |  |
| [copyTo](#copyto)(Vector4[], int) |  |
| [copyToTArray](#copytotarray)(Vector4[], int) |  |
| [equals](#equals)(Object) |  |
| [fill](#fill)(IGenericEnumerable&lt;Vector4&gt;) |  |
| [fill](#fill_1)(IGenericEnumerable&lt;Vector4&gt;, int) |  |
| [getClass](#getclass)() |  |
| [getCount](#getcount)() |  |
| [get_Item](#get_item)(int) |  |
| [hashCode](#hashcode)() |  |
| [indexOf](#indexof)(Vector4) |  |
| [indexOfItem](#indexofitem)(Vector4) |  |
| [insert](#insert)(int, Vector4) |  |
| [insertItem](#insertitem)(int, Vector4) |  |
| static [isEquals](#isequals)(Vector4Array, Vector4Array) |  |
| [isReadOnly](#isreadonly)() |  |
| [iterator](#iterator)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [remove](#remove)(Vector4) |  |
| [removeAt](#removeat)(int) |  |
| [removeItem](#removeitem)(Vector4) |  |
| [set_Item](#set_item)(int, Vector4) |  |
| [size](#size)() |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### Vector4Array() {#constructor}

Initializes a new instance of the Vector4Array class.

### Vector4Array(ArraySegment&lt;Byte&gt;) {#constructor_1}

Initializes a new instance of the Vector4Array class.

| Parameter | Type | Description |
| --- | --- | --- |
| source | ArraySegment<Byte> |  |

### Vector4Array(ArraySegment&lt;Byte&gt;, int) {#constructor_2}

Initializes a new instance of the Vector4Array class.

| Parameter | Type | Description |
| --- | --- | --- |
| source | ArraySegment<Byte> |  |
| byteStride | int |  |

### Vector4Array(ArraySegment&lt;Byte&gt;, int, EncodingType) {#constructor_3}

Initializes a new instance of the Vector4Array class.

| Parameter | Type | Description |
| --- | --- | --- |
| source | ArraySegment<Byte> |  |
| byteStride | int |  |
| encoding | EncodingType |  |

### Vector4Array(ArraySegment&lt;Byte&gt;, int, EncodingType, boolean) {#constructor_4}

Initializes a new instance of the [`Vector4Array`](../vector4array/) struct.

| Parameter | Type | Description |
| --- | --- | --- |
| source | ArraySegment<Byte> | The array range to wrap. |
| byteStride | int | The byte stride between elements. If the value is zero, the size of the item is used instead. |
| encoding | EncodingType | A value of [`EncodingType`](../../com.aspose.cad.fileformats.glb/encodingtype/). |
| normalized | boolean | `true` if values are normalized. |

### Vector4Array(ArraySegment&lt;Byte&gt;, int, int, int) {#constructor_5}

Initializes a new instance of the Vector4Array class.

| Parameter | Type | Description |
| --- | --- | --- |
| source | ArraySegment<Byte> |  |
| byteOffset | int |  |
| itemsCount | int |  |
| byteStride | int |  |

### Vector4Array(ArraySegment&lt;Byte&gt;, int, int, int, EncodingType) {#constructor_6}

Initializes a new instance of the Vector4Array class.

| Parameter | Type | Description |
| --- | --- | --- |
| source | ArraySegment<Byte> |  |
| byteOffset | int |  |
| itemsCount | int |  |
| byteStride | int |  |
| encoding | EncodingType |  |

### Vector4Array(ArraySegment&lt;Byte&gt;, int, int, int, EncodingType, boolean) {#constructor_7}

Initializes a new instance of the [`Vector4Array`](../vector4array/) struct.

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
public Vector4Array Clone()
```

**Returns:** [Vector4Array](../../../com.aspose.cad.fileformats.glb.memory/vector4array/)

### CloneTo(Vector4Array) {#cloneto}

```java
public void CloneTo(Vector4Array that)
```

| Parameter | Type | Description |
| --- | --- | --- |
| that | Vector4Array |  |

### add(Vector4) {#add}

```java
public final void add(Vector4 item)
```

| Parameter | Type | Description |
| --- | --- | --- |
| item | Vector4 |  |

### addItem(Vector4) {#additem}

```java
public final void addItem(Vector4 item)
```

| Parameter | Type | Description |
| --- | --- | --- |
| item | Vector4 |  |

### clear() {#clear}

```java
public final void clear()
```

### clone() {#clone}

```java
public Object clone()
```

**Returns:** [Object](https://docs.oracle.com/javase/8/docs/api/java/lang/Object.html)

### contains(Vector4) {#contains}

```java
public final boolean contains(Vector4 item)
```

| Parameter | Type | Description |
| --- | --- | --- |
| item | Vector4 |  |

**Returns:** boolean

### containsItem(Vector4) {#containsitem}

```java
public final boolean containsItem(Vector4 item)
```

| Parameter | Type | Description |
| --- | --- | --- |
| item | Vector4 |  |

**Returns:** boolean

### copyTo(Vector4[], int) {#copyto}

```java
public final void copyTo(Vector4[] array, int arrayIndex)
```

| Parameter | Type | Description |
| --- | --- | --- |
| array | Vector4[] |  |
| arrayIndex | int |  |

### copyToTArray(Vector4[], int) {#copytotarray}

```java
public final void copyToTArray(Vector4[] array, int arrayIndex)
```

| Parameter | Type | Description |
| --- | --- | --- |
| array | Vector4[] |  |
| arrayIndex | int |  |

### equals(Object) {#equals}

```java
public boolean equals(Object obj)
```

| Parameter | Type | Description |
| --- | --- | --- |
| obj | Object |  |

**Returns:** boolean

### fill(IGenericEnumerable&lt;Vector4&gt;) {#fill}

```java
public final void fill(com.aspose.ms.System.Collections.Generic.IGenericEnumerable<Vector4> values)
```

| Parameter | Type | Description |
| --- | --- | --- |
| values | IGenericEnumerable<Vector4> |  |

### fill(IGenericEnumerable&lt;Vector4&gt;, int) {#fill_1}

```java
public final void fill(com.aspose.ms.System.Collections.Generic.IGenericEnumerable<Vector4> values, int dstStart)
```

| Parameter | Type | Description |
| --- | --- | --- |
| values | IGenericEnumerable<Vector4> |  |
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
public final Vector4 get_Item(int index)
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int |  |

**Returns:** [Vector4](../../../com.aspose.cad.math/vector4/)

### hashCode() {#hashcode}

```java
public int hashCode()
```

**Returns:** int

### indexOf(Vector4) {#indexof}

```java
public final int indexOf(Vector4 item)
```

| Parameter | Type | Description |
| --- | --- | --- |
| item | Vector4 |  |

**Returns:** int

### indexOfItem(Vector4) {#indexofitem}

```java
public final int indexOfItem(Vector4 item)
```

| Parameter | Type | Description |
| --- | --- | --- |
| item | Vector4 |  |

**Returns:** int

### insert(int, Vector4) {#insert}

```java
public final void insert(int index, Vector4 item)
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int |  |
| item | Vector4 |  |

### insertItem(int, Vector4) {#insertitem}

```java
public final void insertItem(int index, Vector4 item)
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int |  |
| item | Vector4 |  |

### isEquals(Vector4Array, Vector4Array) {#isequals}

```java
public static boolean isEquals(Vector4Array obj1, Vector4Array obj2)
```

| Parameter | Type | Description |
| --- | --- | --- |
| obj1 | Vector4Array |  |
| obj2 | Vector4Array |  |

**Returns:** boolean

### isReadOnly() {#isreadonly}

```java
public final boolean isReadOnly()
```

**Returns:** boolean

### iterator() {#iterator}

```java
public final com.aspose.ms.System.Collections.Generic.IGenericEnumerator<Vector4> iterator()
```

**Returns:** IGenericEnumerator<[Vector4](../../../com.aspose.cad.math/vector4/)>

### notify() {#notify}

```java
public final void notify()
```

### notifyAll() {#notifyall}

```java
public final void notifyAll()
```

### remove(Vector4) {#remove}

```java
public final boolean remove(Vector4 item)
```

| Parameter | Type | Description |
| --- | --- | --- |
| item | Vector4 |  |

**Returns:** boolean

### removeAt(int) {#removeat}

```java
public final void removeAt(int index)
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int |  |

### removeItem(Vector4) {#removeitem}

```java
public final boolean removeItem(Vector4 item)
```

| Parameter | Type | Description |
| --- | --- | --- |
| item | Vector4 |  |

**Returns:** boolean

### set_Item(int, Vector4) {#set_item}

```java
public final void set_Item(int index, Vector4 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int |  |
| value | Vector4 |  |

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

