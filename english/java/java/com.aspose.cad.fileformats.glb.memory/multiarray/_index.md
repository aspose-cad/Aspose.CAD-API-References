---
title: "MultiArray Class"
linktitle: "MultiArray"
articleTitle: "MultiArray"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.glb.memory.MultiArray class. Wraps an encoded `com.aspose.ms.System.ArraySegment` and exposes it as an IList{Single[]}/>."
type: docs
weight: 110
url: "/java/com.aspose.cad.fileformats.glb.memory/multiarray/"
keywords: "MultiArray, com.aspose.cad.fileformats.glb.memory, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## MultiArray class

Wraps an encoded `com.aspose.ms.System.ArraySegment` and exposes it as an IList{Single[]}/>.

```java
public class MultiArray extends com.aspose.ms.lang.Struct<MultiArray> implements com.aspose.ms.System.Collections.Generic.IGenericList<float[]>, Cloneable
```

## Constructors

| Name | Description |
| --- | --- |
| [MultiArray](#constructor)() | Initializes a new instance of the MultiArray class. |
| [MultiArray](#constructor_1)(ArraySegment&lt;Byte&gt;, int, int, int, int, EncodingType, boolean) | Initializes a new instance of the MultiArray class. |

## Methods

| Name | Description |
| --- | --- |
| [Clone](#clone)() |  |
| [CloneTo](#cloneto)(MultiArray) |  |
| [add](#add)(float[]) |  |
| [addItem](#additem)(float[]) |  |
| [clear](#clear)() |  |
| [clone](#clone)() |  |
| [contains](#contains)(float[]) |  |
| [containsItem](#containsitem)(float[]) |  |
| [copyItemTo](#copyitemto)(int, float[]) |  |
| [copyTo](#copyto)(float[][], int) |  |
| [copyToTArray](#copytotarray)(float[][], int) |  |
| [equals](#equals)(Object) |  |
| [fill](#fill)(IGenericEnumerable&lt;float[]&gt;) |  |
| [fill](#fill_1)(IGenericEnumerable&lt;float[]&gt;, int) |  |
| [getClass](#getclass)() |  |
| [getCount](#getcount)() |  |
| [getDimensions](#getdimensions)() |  |
| [get_Item](#get_item)(int) |  |
| [hashCode](#hashcode)() |  |
| [indexOf](#indexof)(float[]) |  |
| [indexOfItem](#indexofitem)(float[]) |  |
| [insert](#insert)(int, float[]) |  |
| [insertItem](#insertitem)(int, float[]) |  |
| static [isEquals](#isequals)(MultiArray, MultiArray) |  |
| [isReadOnly](#isreadonly)() |  |
| [iterator](#iterator)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [remove](#remove)(float[]) |  |
| [removeAt](#removeat)(int) |  |
| [removeItem](#removeitem)(float[]) |  |
| [set_Item](#set_item)(int, float[]) |  |
| [size](#size)() |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### MultiArray() {#constructor}

Initializes a new instance of the MultiArray class.

### MultiArray(ArraySegment&lt;Byte&gt;, int, int, int, int, EncodingType, boolean) {#constructor_1}

Initializes a new instance of the MultiArray class.

| Parameter | Type | Description |
| --- | --- | --- |
| source | ArraySegment<Byte> |  |
| byteOffset | int |  |
| itemsCount | int |  |
| byteStride | int |  |
| dimensions | int |  |
| encoding | EncodingType |  |
| normalized | boolean |  |

### Clone() {#clone}

```java
public MultiArray Clone()
```

**Returns:** [MultiArray](../../../com.aspose.cad.fileformats.glb.memory/multiarray/)

### CloneTo(MultiArray) {#cloneto}

```java
public void CloneTo(MultiArray that)
```

| Parameter | Type | Description |
| --- | --- | --- |
| that | MultiArray |  |

### add(float[]) {#add}

```java
public final void add(float[] item)
```

| Parameter | Type | Description |
| --- | --- | --- |
| item | float[] |  |

### addItem(float[]) {#additem}

```java
public final void addItem(float[] item)
```

| Parameter | Type | Description |
| --- | --- | --- |
| item | float[] |  |

### clear() {#clear}

```java
public final void clear()
```

### clone() {#clone}

```java
public Object clone()
```

**Returns:** [Object](https://docs.oracle.com/javase/8/docs/api/java/lang/Object.html)

### contains(float[]) {#contains}

```java
public final boolean contains(float[] item)
```

| Parameter | Type | Description |
| --- | --- | --- |
| item | float[] |  |

**Returns:** boolean

### containsItem(float[]) {#containsitem}

```java
public final boolean containsItem(float[] item)
```

| Parameter | Type | Description |
| --- | --- | --- |
| item | float[] |  |

**Returns:** boolean

### copyItemTo(int, float[]) {#copyitemto}

```java
public final void copyItemTo(int index, float[] dstItem)
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int |  |
| dstItem | float[] |  |

### copyTo(float[][], int) {#copyto}

```java
public final void copyTo(float[][] array, int arrayIndex)
```

| Parameter | Type | Description |
| --- | --- | --- |
| array | float[][] |  |
| arrayIndex | int |  |

### copyToTArray(float[][], int) {#copytotarray}

```java
public final void copyToTArray(float[][] array, int arrayIndex)
```

| Parameter | Type | Description |
| --- | --- | --- |
| array | float[][] |  |
| arrayIndex | int |  |

### equals(Object) {#equals}

```java
public boolean equals(Object obj)
```

| Parameter | Type | Description |
| --- | --- | --- |
| obj | Object |  |

**Returns:** boolean

### fill(IGenericEnumerable&lt;float[]&gt;) {#fill}

```java
public final void fill(com.aspose.ms.System.Collections.Generic.IGenericEnumerable<float[]> values)
```

| Parameter | Type | Description |
| --- | --- | --- |
| values | IGenericEnumerable<float[]> |  |

### fill(IGenericEnumerable&lt;float[]&gt;, int) {#fill_1}

```java
public final void fill(com.aspose.ms.System.Collections.Generic.IGenericEnumerable<float[]> values, int dstStart)
```

| Parameter | Type | Description |
| --- | --- | --- |
| values | IGenericEnumerable<float[]> |  |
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

### getDimensions() {#getdimensions}

```java
public final int getDimensions()
```

**Returns:** int

### get_Item(int) {#get_item}

```java
public final float[] get_Item(int index)
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int |  |

**Returns:** float[]

### hashCode() {#hashcode}

```java
public int hashCode()
```

**Returns:** int

### indexOf(float[]) {#indexof}

```java
public final int indexOf(float[] item)
```

| Parameter | Type | Description |
| --- | --- | --- |
| item | float[] |  |

**Returns:** int

### indexOfItem(float[]) {#indexofitem}

```java
public final int indexOfItem(float[] item)
```

| Parameter | Type | Description |
| --- | --- | --- |
| item | float[] |  |

**Returns:** int

### insert(int, float[]) {#insert}

```java
public final void insert(int index, float[] item)
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int |  |
| item | float[] |  |

### insertItem(int, float[]) {#insertitem}

```java
public final void insertItem(int index, float[] item)
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int |  |
| item | float[] |  |

### isEquals(MultiArray, MultiArray) {#isequals}

```java
public static boolean isEquals(MultiArray obj1, MultiArray obj2)
```

| Parameter | Type | Description |
| --- | --- | --- |
| obj1 | MultiArray |  |
| obj2 | MultiArray |  |

**Returns:** boolean

### isReadOnly() {#isreadonly}

```java
public final boolean isReadOnly()
```

**Returns:** boolean

### iterator() {#iterator}

```java
public final com.aspose.ms.System.Collections.Generic.IGenericEnumerator<float[]> iterator()
```

**Returns:** IGenericEnumerator<float[]>

### notify() {#notify}

```java
public final void notify()
```

### notifyAll() {#notifyall}

```java
public final void notifyAll()
```

### remove(float[]) {#remove}

```java
public final boolean remove(float[] item)
```

| Parameter | Type | Description |
| --- | --- | --- |
| item | float[] |  |

**Returns:** boolean

### removeAt(int) {#removeat}

```java
public final void removeAt(int index)
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int |  |

### removeItem(float[]) {#removeitem}

```java
public final boolean removeItem(float[] item)
```

| Parameter | Type | Description |
| --- | --- | --- |
| item | float[] |  |

**Returns:** boolean

### set_Item(int, float[]) {#set_item}

```java
public final void set_Item(int index, float[] value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int |  |
| value | float[] |  |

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

