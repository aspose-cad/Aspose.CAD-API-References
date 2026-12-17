---
title: "ScalarArray Class"
linktitle: "ScalarArray"
articleTitle: "ScalarArray"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.glb.memory.ScalarArray class. Wraps an encoded `com.aspose.ms.System.ArraySegment` and exposes it as an `IList{single}`."
type: docs
weight: 130
url: "/java/com.aspose.cad.fileformats.glb.memory/scalararray/"
keywords: "ScalarArray, com.aspose.cad.fileformats.glb.memory, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## ScalarArray class

Wraps an encoded `com.aspose.ms.System.ArraySegment` and exposes it as an `IList{single}`.

```java
public class ScalarArray extends com.aspose.ms.lang.Struct<ScalarArray> implements com.aspose.ms.System.Collections.Generic.IGenericList<Float>, Cloneable
```

## Constructors

| Name | Description |
| --- | --- |
| [ScalarArray](#constructor)() | Initializes a new instance of the ScalarArray class. |
| [ScalarArray](#constructor_1)(ArraySegment&lt;Byte&gt;) | Initializes a new instance of the ScalarArray class. |
| [ScalarArray](#constructor_2)(ArraySegment&lt;Byte&gt;, int) | Initializes a new instance of the ScalarArray class. |
| [ScalarArray](#constructor_3)(ArraySegment&lt;Byte&gt;, int, EncodingType) | Initializes a new instance of the ScalarArray class. |
| [ScalarArray](#constructor_4)(ArraySegment&lt;Byte&gt;, int, EncodingType, boolean) | Initializes a new instance of the `ScalarArray` struct. |
| [ScalarArray](#constructor_5)(ArraySegment&lt;Byte&gt;, int, int, int) | Initializes a new instance of the ScalarArray class. |
| [ScalarArray](#constructor_6)(ArraySegment&lt;Byte&gt;, int, int, int, EncodingType) | Initializes a new instance of the ScalarArray class. |
| [ScalarArray](#constructor_7)(ArraySegment&lt;Byte&gt;, int, int, int, EncodingType, boolean) | Initializes a new instance of the `ScalarArray` struct. |

## Methods

| Name | Description |
| --- | --- |
| [Clone](#clone)() |  |
| [CloneTo](#cloneto)(ScalarArray) |  |
| [add](#add)(float) |  |
| [addItem](#additem)(Float) |  |
| [clear](#clear)() |  |
| [clone](#clone)() |  |
| [contains](#contains)(float) |  |
| [containsItem](#containsitem)(Float) |  |
| [copyTo](#copyto)(float[], int) |  |
| [copyToTArray](#copytotarray)(Float[], int) |  |
| [equals](#equals)(Object) |  |
| [fill](#fill)(IGenericEnumerable&lt;Float&gt;) |  |
| [fill](#fill_1)(IGenericEnumerable&lt;Float&gt;, int) |  |
| [getClass](#getclass)() |  |
| [getCount](#getcount)() |  |
| [get_Item](#get_item)(int) |  |
| [hashCode](#hashcode)() |  |
| [indexOf](#indexof)(float) |  |
| [indexOfItem](#indexofitem)(Float) |  |
| [insert](#insert)(int, float) |  |
| [insertItem](#insertitem)(int, Float) |  |
| static [isEquals](#isequals)(ScalarArray, ScalarArray) |  |
| [isReadOnly](#isreadonly)() |  |
| [iterator](#iterator)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [remove](#remove)(float) |  |
| [removeAt](#removeat)(int) |  |
| [removeItem](#removeitem)(Float) |  |
| [set_Item](#set_item)(int, Float) |  |
| [size](#size)() |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### ScalarArray() {#constructor}

Initializes a new instance of the ScalarArray class.

### ScalarArray(ArraySegment&lt;Byte&gt;) {#constructor_1}

Initializes a new instance of the ScalarArray class.

| Parameter | Type | Description |
| --- | --- | --- |
| source | ArraySegment<Byte> |  |

### ScalarArray(ArraySegment&lt;Byte&gt;, int) {#constructor_2}

Initializes a new instance of the ScalarArray class.

| Parameter | Type | Description |
| --- | --- | --- |
| source | ArraySegment<Byte> |  |
| byteStride | int |  |

### ScalarArray(ArraySegment&lt;Byte&gt;, int, EncodingType) {#constructor_3}

Initializes a new instance of the ScalarArray class.

| Parameter | Type | Description |
| --- | --- | --- |
| source | ArraySegment<Byte> |  |
| byteStride | int |  |
| encoding | EncodingType |  |

### ScalarArray(ArraySegment&lt;Byte&gt;, int, EncodingType, boolean) {#constructor_4}

Initializes a new instance of the [`ScalarArray`](../scalararray/) struct.

| Parameter | Type | Description |
| --- | --- | --- |
| source | ArraySegment<Byte> | The array range to wrap. |
| byteStride | int | The byte stride between elements. If the value is zero, the size of the item is used instead. |
| encoding | EncodingType | A value of [`EncodingType`](../../com.aspose.cad.fileformats.glb/encodingtype/). |
| normalized | boolean | `true` if values are normalized. |

### ScalarArray(ArraySegment&lt;Byte&gt;, int, int, int) {#constructor_5}

Initializes a new instance of the ScalarArray class.

| Parameter | Type | Description |
| --- | --- | --- |
| source | ArraySegment<Byte> |  |
| byteOffset | int |  |
| itemsCount | int |  |
| byteStride | int |  |

### ScalarArray(ArraySegment&lt;Byte&gt;, int, int, int, EncodingType) {#constructor_6}

Initializes a new instance of the ScalarArray class.

| Parameter | Type | Description |
| --- | --- | --- |
| source | ArraySegment<Byte> |  |
| byteOffset | int |  |
| itemsCount | int |  |
| byteStride | int |  |
| encoding | EncodingType |  |

### ScalarArray(ArraySegment&lt;Byte&gt;, int, int, int, EncodingType, boolean) {#constructor_7}

Initializes a new instance of the [`ScalarArray`](../scalararray/) struct.

| Parameter | Type | Description |
| --- | --- | --- |
| source | ArraySegment<Byte> | The array range to wrap. |
| byteOffset | int | The zero-based index of the first `byte` in `source`. |
| itemsCount | int | The number of `float` items in `source`. |
| byteStride | int | The byte stride between elements. If the value is zero, the size of the item is used instead. |
| encoding | EncodingType | A value of [`EncodingType`](../../com.aspose.cad.fileformats.glb/encodingtype/). |
| normalized | boolean | `true` if values are normalized. |

### Clone() {#clone}

```java
public ScalarArray Clone()
```

**Returns:** [ScalarArray](../../../com.aspose.cad.fileformats.glb.memory/scalararray/)

### CloneTo(ScalarArray) {#cloneto}

```java
public void CloneTo(ScalarArray that)
```

| Parameter | Type | Description |
| --- | --- | --- |
| that | ScalarArray |  |

### add(float) {#add}

```java
public final void add(float item)
```

| Parameter | Type | Description |
| --- | --- | --- |
| item | float |  |

### addItem(Float) {#additem}

```java
public final void addItem(Float item)
```

| Parameter | Type | Description |
| --- | --- | --- |
| item | Float |  |

### clear() {#clear}

```java
public final void clear()
```

### clone() {#clone}

```java
public Object clone()
```

**Returns:** [Object](https://docs.oracle.com/javase/8/docs/api/java/lang/Object.html)

### contains(float) {#contains}

```java
public final boolean contains(float item)
```

| Parameter | Type | Description |
| --- | --- | --- |
| item | float |  |

**Returns:** boolean

### containsItem(Float) {#containsitem}

```java
public final boolean containsItem(Float item)
```

| Parameter | Type | Description |
| --- | --- | --- |
| item | Float |  |

**Returns:** boolean

### copyTo(float[], int) {#copyto}

```java
public final void copyTo(float[] array, int arrayIndex)
```

| Parameter | Type | Description |
| --- | --- | --- |
| array | float[] |  |
| arrayIndex | int |  |

### copyToTArray(Float[], int) {#copytotarray}

```java
public final void copyToTArray(Float[] array, int arrayIndex)
```

| Parameter | Type | Description |
| --- | --- | --- |
| array | Float[] |  |
| arrayIndex | int |  |

### equals(Object) {#equals}

```java
public boolean equals(Object obj)
```

| Parameter | Type | Description |
| --- | --- | --- |
| obj | Object |  |

**Returns:** boolean

### fill(IGenericEnumerable&lt;Float&gt;) {#fill}

```java
public final void fill(com.aspose.ms.System.Collections.Generic.IGenericEnumerable<Float> values)
```

| Parameter | Type | Description |
| --- | --- | --- |
| values | IGenericEnumerable<Float> |  |

### fill(IGenericEnumerable&lt;Float&gt;, int) {#fill_1}

```java
public final void fill(com.aspose.ms.System.Collections.Generic.IGenericEnumerable<Float> values, int dstStart)
```

| Parameter | Type | Description |
| --- | --- | --- |
| values | IGenericEnumerable<Float> |  |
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
public final Float get_Item(int index)
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int |  |

**Returns:** Float

### hashCode() {#hashcode}

```java
public int hashCode()
```

**Returns:** int

### indexOf(float) {#indexof}

```java
public final int indexOf(float item)
```

| Parameter | Type | Description |
| --- | --- | --- |
| item | float |  |

**Returns:** int

### indexOfItem(Float) {#indexofitem}

```java
public final int indexOfItem(Float item)
```

| Parameter | Type | Description |
| --- | --- | --- |
| item | Float |  |

**Returns:** int

### insert(int, float) {#insert}

```java
public final void insert(int index, float item)
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int |  |
| item | float |  |

### insertItem(int, Float) {#insertitem}

```java
public final void insertItem(int index, Float item)
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int |  |
| item | Float |  |

### isEquals(ScalarArray, ScalarArray) {#isequals}

```java
public static boolean isEquals(ScalarArray obj1, ScalarArray obj2)
```

| Parameter | Type | Description |
| --- | --- | --- |
| obj1 | ScalarArray |  |
| obj2 | ScalarArray |  |

**Returns:** boolean

### isReadOnly() {#isreadonly}

```java
public final boolean isReadOnly()
```

**Returns:** boolean

### iterator() {#iterator}

```java
public final com.aspose.ms.System.Collections.Generic.IGenericEnumerator<Float> iterator()
```

**Returns:** IGenericEnumerator<Float>

### notify() {#notify}

```java
public final void notify()
```

### notifyAll() {#notifyall}

```java
public final void notifyAll()
```

### remove(float) {#remove}

```java
public final boolean remove(float item)
```

| Parameter | Type | Description |
| --- | --- | --- |
| item | float |  |

**Returns:** boolean

### removeAt(int) {#removeat}

```java
public final void removeAt(int index)
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int |  |

### removeItem(Float) {#removeitem}

```java
public final boolean removeItem(Float item)
```

| Parameter | Type | Description |
| --- | --- | --- |
| item | Float |  |

**Returns:** boolean

### set_Item(int, Float) {#set_item}

```java
public final void set_Item(int index, Float value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int |  |
| value | Float |  |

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

