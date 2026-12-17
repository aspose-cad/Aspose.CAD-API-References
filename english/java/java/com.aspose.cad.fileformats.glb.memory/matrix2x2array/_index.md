---
title: "Matrix2x2Array Class"
linktitle: "Matrix2x2Array"
articleTitle: "Matrix2x2Array"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.glb.memory.Matrix2x2Array class. Wraps an encoded `com.aspose.ms.System.ArraySegment` and exposes it as an `IList{Matrix3x2}`. `Ve..."
type: docs
weight: 40
url: "/java/com.aspose.cad.fileformats.glb.memory/matrix2x2array/"
keywords: "Matrix2x2Array, com.aspose.cad.fileformats.glb.memory, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## Matrix2x2Array class

Wraps an encoded `com.aspose.ms.System.ArraySegment` and exposes it as an `IList{Matrix3x2}`.

`Vector` namespace doesn't support a 2x2 matrix, so the array is`
`
decoded as a Matrix2x2 matrix internally, but exposed as a `Matrix3x2`.

```java
public class Matrix2x2Array extends com.aspose.ms.lang.Struct<Matrix2x2Array> implements com.aspose.ms.System.Collections.Generic.IGenericList<Matrix3x2>, Cloneable
```

## Constructors

| Name | Description |
| --- | --- |
| [Matrix2x2Array](#constructor)() | Initializes a new instance of the Matrix2x2Array class. |
| [Matrix2x2Array](#constructor_1)(ArraySegment&lt;Byte&gt;) | Initializes a new instance of the Matrix2x2Array class. |
| [Matrix2x2Array](#constructor_2)(ArraySegment&lt;Byte&gt;, int) | Initializes a new instance of the Matrix2x2Array class. |
| [Matrix2x2Array](#constructor_3)(ArraySegment&lt;Byte&gt;, int, EncodingType) | Initializes a new instance of the Matrix2x2Array class. |
| [Matrix2x2Array](#constructor_4)(ArraySegment&lt;Byte&gt;, int, EncodingType, boolean) | Initializes a new instance of the Matrix2x2Array class. |
| [Matrix2x2Array](#constructor_5)(ArraySegment&lt;Byte&gt;, int, int, int, EncodingType, boolean) | Initializes a new instance of the Matrix2x2Array class. |

## Methods

| Name | Description |
| --- | --- |
| [Clone](#clone)() |  |
| [CloneTo](#cloneto)(Matrix2x2Array) |  |
| [add](#add)(Matrix3x2) |  |
| [addItem](#additem)(Matrix3x2) |  |
| [clear](#clear)() |  |
| [clone](#clone)() |  |
| [contains](#contains)(Matrix3x2) |  |
| [containsItem](#containsitem)(Matrix3x2) |  |
| [copyTo](#copyto)(Matrix3x2[], int) |  |
| [copyToTArray](#copytotarray)(Matrix3x2[], int) |  |
| [equals](#equals)(Object) |  |
| [fill](#fill)(IGenericEnumerable&lt;Matrix3x2&gt;) |  |
| [fill](#fill_1)(IGenericEnumerable&lt;Matrix3x2&gt;, int) |  |
| [getClass](#getclass)() |  |
| [getCount](#getcount)() |  |
| [get_Item](#get_item)(int) |  |
| [hashCode](#hashcode)() |  |
| [indexOf](#indexof)(Matrix3x2) |  |
| [indexOfItem](#indexofitem)(Matrix3x2) |  |
| [insert](#insert)(int, Matrix3x2) |  |
| [insertItem](#insertitem)(int, Matrix3x2) |  |
| static [isEquals](#isequals)(Matrix2x2Array, Matrix2x2Array) |  |
| [isReadOnly](#isreadonly)() |  |
| [iterator](#iterator)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [remove](#remove)(Matrix3x2) |  |
| [removeAt](#removeat)(int) |  |
| [removeItem](#removeitem)(Matrix3x2) |  |
| [set_Item](#set_item)(int, Matrix3x2) |  |
| [size](#size)() |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### Matrix2x2Array() {#constructor}

Initializes a new instance of the Matrix2x2Array class.

### Matrix2x2Array(ArraySegment&lt;Byte&gt;) {#constructor_1}

Initializes a new instance of the Matrix2x2Array class.

| Parameter | Type | Description |
| --- | --- | --- |
| source | ArraySegment<Byte> |  |

### Matrix2x2Array(ArraySegment&lt;Byte&gt;, int) {#constructor_2}

Initializes a new instance of the Matrix2x2Array class.

| Parameter | Type | Description |
| --- | --- | --- |
| source | ArraySegment<Byte> |  |
| byteStride | int |  |

### Matrix2x2Array(ArraySegment&lt;Byte&gt;, int, EncodingType) {#constructor_3}

Initializes a new instance of the Matrix2x2Array class.

| Parameter | Type | Description |
| --- | --- | --- |
| source | ArraySegment<Byte> |  |
| byteStride | int |  |
| encoding | EncodingType |  |

### Matrix2x2Array(ArraySegment&lt;Byte&gt;, int, EncodingType, boolean) {#constructor_4}

Initializes a new instance of the Matrix2x2Array class.

| Parameter | Type | Description |
| --- | --- | --- |
| source | ArraySegment<Byte> |  |
| byteStride | int |  |
| encoding | EncodingType |  |
| normalized | boolean |  |

### Matrix2x2Array(ArraySegment&lt;Byte&gt;, int, int, int, EncodingType, boolean) {#constructor_5}

Initializes a new instance of the Matrix2x2Array class.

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
public Matrix2x2Array Clone()
```

**Returns:** [Matrix2x2Array](../../../com.aspose.cad.fileformats.glb.memory/matrix2x2array/)

### CloneTo(Matrix2x2Array) {#cloneto}

```java
public void CloneTo(Matrix2x2Array that)
```

| Parameter | Type | Description |
| --- | --- | --- |
| that | Matrix2x2Array |  |

### add(Matrix3x2) {#add}

```java
public final void add(Matrix3x2 item)
```

| Parameter | Type | Description |
| --- | --- | --- |
| item | Matrix3x2 |  |

### addItem(Matrix3x2) {#additem}

```java
public final void addItem(Matrix3x2 item)
```

| Parameter | Type | Description |
| --- | --- | --- |
| item | Matrix3x2 |  |

### clear() {#clear}

```java
public final void clear()
```

### clone() {#clone}

```java
public Object clone()
```

**Returns:** [Object](https://docs.oracle.com/javase/8/docs/api/java/lang/Object.html)

### contains(Matrix3x2) {#contains}

```java
public final boolean contains(Matrix3x2 item)
```

| Parameter | Type | Description |
| --- | --- | --- |
| item | Matrix3x2 |  |

**Returns:** boolean

### containsItem(Matrix3x2) {#containsitem}

```java
public final boolean containsItem(Matrix3x2 item)
```

| Parameter | Type | Description |
| --- | --- | --- |
| item | Matrix3x2 |  |

**Returns:** boolean

### copyTo(Matrix3x2[], int) {#copyto}

```java
public final void copyTo(Matrix3x2[] array, int arrayIndex)
```

| Parameter | Type | Description |
| --- | --- | --- |
| array | Matrix3x2[] |  |
| arrayIndex | int |  |

### copyToTArray(Matrix3x2[], int) {#copytotarray}

```java
public final void copyToTArray(Matrix3x2[] array, int arrayIndex)
```

| Parameter | Type | Description |
| --- | --- | --- |
| array | Matrix3x2[] |  |
| arrayIndex | int |  |

### equals(Object) {#equals}

```java
public boolean equals(Object obj)
```

| Parameter | Type | Description |
| --- | --- | --- |
| obj | Object |  |

**Returns:** boolean

### fill(IGenericEnumerable&lt;Matrix3x2&gt;) {#fill}

```java
public final void fill(com.aspose.ms.System.Collections.Generic.IGenericEnumerable<Matrix3x2> values)
```

| Parameter | Type | Description |
| --- | --- | --- |
| values | IGenericEnumerable<Matrix3x2> |  |

### fill(IGenericEnumerable&lt;Matrix3x2&gt;, int) {#fill_1}

```java
public final void fill(com.aspose.ms.System.Collections.Generic.IGenericEnumerable<Matrix3x2> values, int dstStart)
```

| Parameter | Type | Description |
| --- | --- | --- |
| values | IGenericEnumerable<Matrix3x2> |  |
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
public final Matrix3x2 get_Item(int index)
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int |  |

**Returns:** [Matrix3x2](../../../com.aspose.cad.math/matrix3x2/)

### hashCode() {#hashcode}

```java
public int hashCode()
```

**Returns:** int

### indexOf(Matrix3x2) {#indexof}

```java
public final int indexOf(Matrix3x2 item)
```

| Parameter | Type | Description |
| --- | --- | --- |
| item | Matrix3x2 |  |

**Returns:** int

### indexOfItem(Matrix3x2) {#indexofitem}

```java
public final int indexOfItem(Matrix3x2 item)
```

| Parameter | Type | Description |
| --- | --- | --- |
| item | Matrix3x2 |  |

**Returns:** int

### insert(int, Matrix3x2) {#insert}

```java
public final void insert(int index, Matrix3x2 item)
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int |  |
| item | Matrix3x2 |  |

### insertItem(int, Matrix3x2) {#insertitem}

```java
public final void insertItem(int index, Matrix3x2 item)
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int |  |
| item | Matrix3x2 |  |

### isEquals(Matrix2x2Array, Matrix2x2Array) {#isequals}

```java
public static boolean isEquals(Matrix2x2Array obj1, Matrix2x2Array obj2)
```

| Parameter | Type | Description |
| --- | --- | --- |
| obj1 | Matrix2x2Array |  |
| obj2 | Matrix2x2Array |  |

**Returns:** boolean

### isReadOnly() {#isreadonly}

```java
public final boolean isReadOnly()
```

**Returns:** boolean

### iterator() {#iterator}

```java
public final com.aspose.ms.System.Collections.Generic.IGenericEnumerator<Matrix3x2> iterator()
```

**Returns:** IGenericEnumerator<[Matrix3x2](../../../com.aspose.cad.math/matrix3x2/)>

### notify() {#notify}

```java
public final void notify()
```

### notifyAll() {#notifyall}

```java
public final void notifyAll()
```

### remove(Matrix3x2) {#remove}

```java
public final boolean remove(Matrix3x2 item)
```

| Parameter | Type | Description |
| --- | --- | --- |
| item | Matrix3x2 |  |

**Returns:** boolean

### removeAt(int) {#removeat}

```java
public final void removeAt(int index)
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int |  |

### removeItem(Matrix3x2) {#removeitem}

```java
public final boolean removeItem(Matrix3x2 item)
```

| Parameter | Type | Description |
| --- | --- | --- |
| item | Matrix3x2 |  |

**Returns:** boolean

### set_Item(int, Matrix3x2) {#set_item}

```java
public final void set_Item(int index, Matrix3x2 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int |  |
| value | Matrix3x2 |  |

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

