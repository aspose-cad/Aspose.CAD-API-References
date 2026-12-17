---
title: "Matrix3x3Array Class"
linktitle: "Matrix3x3Array"
articleTitle: "Matrix3x3Array"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.glb.memory.Matrix3x3Array class. Wraps an encoded `com.aspose.ms.System.ArraySegment` and exposes it as an `IList{Matrix4x4}`. `Ve..."
type: docs
weight: 60
url: "/java/com.aspose.cad.fileformats.glb.memory/matrix3x3array/"
keywords: "Matrix3x3Array, com.aspose.cad.fileformats.glb.memory, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## Matrix3x3Array class

Wraps an encoded `com.aspose.ms.System.ArraySegment` and exposes it as an `IList{Matrix4x4}`.

`Vector` namespace doesn't support a 3x3 matrix, so the array is`
`
decoded as a Matrix3x3 matrix internally, but exposed as a `Matrix4x4`.

```java
public class Matrix3x3Array extends com.aspose.ms.lang.Struct<Matrix3x3Array> implements com.aspose.ms.System.Collections.Generic.IGenericList<Matrix4x4>, Cloneable
```

## Constructors

| Name | Description |
| --- | --- |
| [Matrix3x3Array](#constructor)() | Initializes a new instance of the Matrix3x3Array class. |
| [Matrix3x3Array](#constructor_1)(ArraySegment&lt;Byte&gt;) | Initializes a new instance of the Matrix3x3Array class. |
| [Matrix3x3Array](#constructor_2)(ArraySegment&lt;Byte&gt;, int) | Initializes a new instance of the Matrix3x3Array class. |
| [Matrix3x3Array](#constructor_3)(ArraySegment&lt;Byte&gt;, int, EncodingType) | Initializes a new instance of the Matrix3x3Array class. |
| [Matrix3x3Array](#constructor_4)(ArraySegment&lt;Byte&gt;, int, EncodingType, boolean) | Initializes a new instance of the Matrix3x3Array class. |
| [Matrix3x3Array](#constructor_5)(ArraySegment&lt;Byte&gt;, int, int, int, EncodingType, boolean) | Initializes a new instance of the Matrix3x3Array class. |

## Methods

| Name | Description |
| --- | --- |
| [Clone](#clone)() |  |
| [CloneTo](#cloneto)(Matrix3x3Array) |  |
| [add](#add)(Matrix4x4) |  |
| [addItem](#additem)(Matrix4x4) |  |
| [clear](#clear)() |  |
| [clone](#clone)() |  |
| [contains](#contains)(Matrix4x4) |  |
| [containsItem](#containsitem)(Matrix4x4) |  |
| [copyTo](#copyto)(Matrix4x4[], int) |  |
| [copyToTArray](#copytotarray)(Matrix4x4[], int) |  |
| [equals](#equals)(Object) |  |
| [fill](#fill)(IGenericEnumerable&lt;Matrix4x4&gt;) |  |
| [fill](#fill_1)(IGenericEnumerable&lt;Matrix4x4&gt;, int) |  |
| [getClass](#getclass)() |  |
| [getCount](#getcount)() |  |
| [get_Item](#get_item)(int) |  |
| [hashCode](#hashcode)() |  |
| [indexOf](#indexof)(Matrix4x4) |  |
| [indexOfItem](#indexofitem)(Matrix4x4) |  |
| [insert](#insert)(int, Matrix4x4) |  |
| [insertItem](#insertitem)(int, Matrix4x4) |  |
| static [isEquals](#isequals)(Matrix3x3Array, Matrix3x3Array) |  |
| [isReadOnly](#isreadonly)() |  |
| [iterator](#iterator)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [remove](#remove)(Matrix4x4) |  |
| [removeAt](#removeat)(int) |  |
| [removeItem](#removeitem)(Matrix4x4) |  |
| [set_Item](#set_item)(int, Matrix4x4) |  |
| [size](#size)() |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### Matrix3x3Array() {#constructor}

Initializes a new instance of the Matrix3x3Array class.

### Matrix3x3Array(ArraySegment&lt;Byte&gt;) {#constructor_1}

Initializes a new instance of the Matrix3x3Array class.

| Parameter | Type | Description |
| --- | --- | --- |
| source | ArraySegment<Byte> |  |

### Matrix3x3Array(ArraySegment&lt;Byte&gt;, int) {#constructor_2}

Initializes a new instance of the Matrix3x3Array class.

| Parameter | Type | Description |
| --- | --- | --- |
| source | ArraySegment<Byte> |  |
| byteStride | int |  |

### Matrix3x3Array(ArraySegment&lt;Byte&gt;, int, EncodingType) {#constructor_3}

Initializes a new instance of the Matrix3x3Array class.

| Parameter | Type | Description |
| --- | --- | --- |
| source | ArraySegment<Byte> |  |
| byteStride | int |  |
| encoding | EncodingType |  |

### Matrix3x3Array(ArraySegment&lt;Byte&gt;, int, EncodingType, boolean) {#constructor_4}

Initializes a new instance of the Matrix3x3Array class.

| Parameter | Type | Description |
| --- | --- | --- |
| source | ArraySegment<Byte> |  |
| byteStride | int |  |
| encoding | EncodingType |  |
| normalized | boolean |  |

### Matrix3x3Array(ArraySegment&lt;Byte&gt;, int, int, int, EncodingType, boolean) {#constructor_5}

Initializes a new instance of the Matrix3x3Array class.

| Parameter | Type | Description |
| --- | --- | --- |
| source | ArraySegment<Byte> |  |
| byteOffset | int |  |
| itemsCount | int |  |
| byteStride | int |  |
| encoding | EncodingType |  |
| normalized | boolean |  |

### Clone() {#clone}

```java
public Matrix3x3Array Clone()
```

**Returns:** [Matrix3x3Array](../../../com.aspose.cad.fileformats.glb.memory/matrix3x3array/)

### CloneTo(Matrix3x3Array) {#cloneto}

```java
public void CloneTo(Matrix3x3Array that)
```

| Parameter | Type | Description |
| --- | --- | --- |
| that | Matrix3x3Array |  |

### add(Matrix4x4) {#add}

```java
public final void add(Matrix4x4 item)
```

| Parameter | Type | Description |
| --- | --- | --- |
| item | Matrix4x4 |  |

### addItem(Matrix4x4) {#additem}

```java
public final void addItem(Matrix4x4 item)
```

| Parameter | Type | Description |
| --- | --- | --- |
| item | Matrix4x4 |  |

### clear() {#clear}

```java
public final void clear()
```

### clone() {#clone}

```java
public Object clone()
```

**Returns:** [Object](https://docs.oracle.com/javase/8/docs/api/java/lang/Object.html)

### contains(Matrix4x4) {#contains}

```java
public final boolean contains(Matrix4x4 item)
```

| Parameter | Type | Description |
| --- | --- | --- |
| item | Matrix4x4 |  |

**Returns:** boolean

### containsItem(Matrix4x4) {#containsitem}

```java
public final boolean containsItem(Matrix4x4 item)
```

| Parameter | Type | Description |
| --- | --- | --- |
| item | Matrix4x4 |  |

**Returns:** boolean

### copyTo(Matrix4x4[], int) {#copyto}

```java
public final void copyTo(Matrix4x4[] array, int arrayIndex)
```

| Parameter | Type | Description |
| --- | --- | --- |
| array | Matrix4x4[] |  |
| arrayIndex | int |  |

### copyToTArray(Matrix4x4[], int) {#copytotarray}

```java
public final void copyToTArray(Matrix4x4[] array, int arrayIndex)
```

| Parameter | Type | Description |
| --- | --- | --- |
| array | Matrix4x4[] |  |
| arrayIndex | int |  |

### equals(Object) {#equals}

```java
public boolean equals(Object obj)
```

| Parameter | Type | Description |
| --- | --- | --- |
| obj | Object |  |

**Returns:** boolean

### fill(IGenericEnumerable&lt;Matrix4x4&gt;) {#fill}

```java
public final void fill(com.aspose.ms.System.Collections.Generic.IGenericEnumerable<Matrix4x4> values)
```

| Parameter | Type | Description |
| --- | --- | --- |
| values | IGenericEnumerable<Matrix4x4> |  |

### fill(IGenericEnumerable&lt;Matrix4x4&gt;, int) {#fill_1}

```java
public final void fill(com.aspose.ms.System.Collections.Generic.IGenericEnumerable<Matrix4x4> values, int dstStart)
```

| Parameter | Type | Description |
| --- | --- | --- |
| values | IGenericEnumerable<Matrix4x4> |  |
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
public final Matrix4x4 get_Item(int index)
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int |  |

**Returns:** [Matrix4x4](../../../com.aspose.cad.math/matrix4x4/)

### hashCode() {#hashcode}

```java
public int hashCode()
```

**Returns:** int

### indexOf(Matrix4x4) {#indexof}

```java
public final int indexOf(Matrix4x4 item)
```

| Parameter | Type | Description |
| --- | --- | --- |
| item | Matrix4x4 |  |

**Returns:** int

### indexOfItem(Matrix4x4) {#indexofitem}

```java
public final int indexOfItem(Matrix4x4 item)
```

| Parameter | Type | Description |
| --- | --- | --- |
| item | Matrix4x4 |  |

**Returns:** int

### insert(int, Matrix4x4) {#insert}

```java
public final void insert(int index, Matrix4x4 item)
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int |  |
| item | Matrix4x4 |  |

### insertItem(int, Matrix4x4) {#insertitem}

```java
public final void insertItem(int index, Matrix4x4 item)
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int |  |
| item | Matrix4x4 |  |

### isEquals(Matrix3x3Array, Matrix3x3Array) {#isequals}

```java
public static boolean isEquals(Matrix3x3Array obj1, Matrix3x3Array obj2)
```

| Parameter | Type | Description |
| --- | --- | --- |
| obj1 | Matrix3x3Array |  |
| obj2 | Matrix3x3Array |  |

**Returns:** boolean

### isReadOnly() {#isreadonly}

```java
public final boolean isReadOnly()
```

**Returns:** boolean

### iterator() {#iterator}

```java
public final com.aspose.ms.System.Collections.Generic.IGenericEnumerator<Matrix4x4> iterator()
```

**Returns:** IGenericEnumerator<[Matrix4x4](../../../com.aspose.cad.math/matrix4x4/)>

### notify() {#notify}

```java
public final void notify()
```

### notifyAll() {#notifyall}

```java
public final void notifyAll()
```

### remove(Matrix4x4) {#remove}

```java
public final boolean remove(Matrix4x4 item)
```

| Parameter | Type | Description |
| --- | --- | --- |
| item | Matrix4x4 |  |

**Returns:** boolean

### removeAt(int) {#removeat}

```java
public final void removeAt(int index)
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int |  |

### removeItem(Matrix4x4) {#removeitem}

```java
public final boolean removeItem(Matrix4x4 item)
```

| Parameter | Type | Description |
| --- | --- | --- |
| item | Matrix4x4 |  |

**Returns:** boolean

### set_Item(int, Matrix4x4) {#set_item}

```java
public final void set_Item(int index, Matrix4x4 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int |  |
| value | Matrix4x4 |  |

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

