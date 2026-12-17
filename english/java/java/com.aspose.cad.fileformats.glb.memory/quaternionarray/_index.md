---
title: "QuaternionArray Class"
linktitle: "QuaternionArray"
articleTitle: "QuaternionArray"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.glb.memory.QuaternionArray class. Wraps an encoded `com.aspose.ms.System.ArraySegment` and exposes it as an `IList{Quaternion}`."
type: docs
weight: 120
url: "/java/com.aspose.cad.fileformats.glb.memory/quaternionarray/"
keywords: "QuaternionArray, com.aspose.cad.fileformats.glb.memory, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## QuaternionArray class

Wraps an encoded `com.aspose.ms.System.ArraySegment` and exposes it as an `IList{Quaternion}`.

```java
public class QuaternionArray extends com.aspose.ms.lang.Struct<QuaternionArray> implements com.aspose.ms.System.Collections.Generic.IGenericList<Quaternion>, Cloneable
```

## Constructors

| Name | Description |
| --- | --- |
| [QuaternionArray](#constructor)() | Initializes a new instance of the QuaternionArray class. |
| [QuaternionArray](#constructor_1)(ArraySegment&lt;Byte&gt;) | Initializes a new instance of the QuaternionArray class. |
| [QuaternionArray](#constructor_2)(ArraySegment&lt;Byte&gt;, int) | Initializes a new instance of the QuaternionArray class. |
| [QuaternionArray](#constructor_3)(ArraySegment&lt;Byte&gt;, int, EncodingType) | Initializes a new instance of the QuaternionArray class. |
| [QuaternionArray](#constructor_4)(ArraySegment&lt;Byte&gt;, int, EncodingType, boolean) | Initializes a new instance of the QuaternionArray class. |
| [QuaternionArray](#constructor_5)(ArraySegment&lt;Byte&gt;, int, int, int, EncodingType, boolean) | Initializes a new instance of the QuaternionArray class. |

## Methods

| Name | Description |
| --- | --- |
| [Clone](#clone)() |  |
| [CloneTo](#cloneto)(QuaternionArray) |  |
| [add](#add)(Quaternion) |  |
| [addItem](#additem)(Quaternion) |  |
| [clear](#clear)() |  |
| [clone](#clone)() |  |
| [contains](#contains)(Quaternion) |  |
| [containsItem](#containsitem)(Quaternion) |  |
| [copyTo](#copyto)(Quaternion[], int) |  |
| [copyToTArray](#copytotarray)(Quaternion[], int) |  |
| [equals](#equals)(Object) |  |
| [fill](#fill)(IGenericEnumerable&lt;Quaternion&gt;) |  |
| [fill](#fill_1)(IGenericEnumerable&lt;Quaternion&gt;, int) |  |
| [getClass](#getclass)() |  |
| [getCount](#getcount)() |  |
| [get_Item](#get_item)(int) |  |
| [hashCode](#hashcode)() |  |
| [indexOf](#indexof)(Quaternion) |  |
| [indexOfItem](#indexofitem)(Quaternion) |  |
| [insert](#insert)(int, Quaternion) |  |
| [insertItem](#insertitem)(int, Quaternion) |  |
| static [isEquals](#isequals)(QuaternionArray, QuaternionArray) |  |
| [isReadOnly](#isreadonly)() |  |
| [iterator](#iterator)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [remove](#remove)(Quaternion) |  |
| [removeAt](#removeat)(int) |  |
| [removeItem](#removeitem)(Quaternion) |  |
| [set_Item](#set_item)(int, Quaternion) |  |
| [size](#size)() |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### QuaternionArray() {#constructor}

Initializes a new instance of the QuaternionArray class.

### QuaternionArray(ArraySegment&lt;Byte&gt;) {#constructor_1}

Initializes a new instance of the QuaternionArray class.

| Parameter | Type | Description |
| --- | --- | --- |
| source | ArraySegment<Byte> |  |

### QuaternionArray(ArraySegment&lt;Byte&gt;, int) {#constructor_2}

Initializes a new instance of the QuaternionArray class.

| Parameter | Type | Description |
| --- | --- | --- |
| source | ArraySegment<Byte> |  |
| byteStride | int |  |

### QuaternionArray(ArraySegment&lt;Byte&gt;, int, EncodingType) {#constructor_3}

Initializes a new instance of the QuaternionArray class.

| Parameter | Type | Description |
| --- | --- | --- |
| source | ArraySegment<Byte> |  |
| byteStride | int |  |
| encoding | EncodingType |  |

### QuaternionArray(ArraySegment&lt;Byte&gt;, int, EncodingType, boolean) {#constructor_4}

Initializes a new instance of the QuaternionArray class.

| Parameter | Type | Description |
| --- | --- | --- |
| source | ArraySegment<Byte> |  |
| byteStride | int |  |
| encoding | EncodingType |  |
| normalized | boolean |  |

### QuaternionArray(ArraySegment&lt;Byte&gt;, int, int, int, EncodingType, boolean) {#constructor_5}

Initializes a new instance of the QuaternionArray class.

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
public QuaternionArray Clone()
```

**Returns:** [QuaternionArray](../../../com.aspose.cad.fileformats.glb.memory/quaternionarray/)

### CloneTo(QuaternionArray) {#cloneto}

```java
public void CloneTo(QuaternionArray that)
```

| Parameter | Type | Description |
| --- | --- | --- |
| that | QuaternionArray |  |

### add(Quaternion) {#add}

```java
public final void add(Quaternion item)
```

| Parameter | Type | Description |
| --- | --- | --- |
| item | Quaternion |  |

### addItem(Quaternion) {#additem}

```java
public final void addItem(Quaternion item)
```

| Parameter | Type | Description |
| --- | --- | --- |
| item | Quaternion |  |

### clear() {#clear}

```java
public final void clear()
```

### clone() {#clone}

```java
public Object clone()
```

**Returns:** [Object](https://docs.oracle.com/javase/8/docs/api/java/lang/Object.html)

### contains(Quaternion) {#contains}

```java
public final boolean contains(Quaternion item)
```

| Parameter | Type | Description |
| --- | --- | --- |
| item | Quaternion |  |

**Returns:** boolean

### containsItem(Quaternion) {#containsitem}

```java
public final boolean containsItem(Quaternion item)
```

| Parameter | Type | Description |
| --- | --- | --- |
| item | Quaternion |  |

**Returns:** boolean

### copyTo(Quaternion[], int) {#copyto}

```java
public final void copyTo(Quaternion[] array, int arrayIndex)
```

| Parameter | Type | Description |
| --- | --- | --- |
| array | Quaternion[] |  |
| arrayIndex | int |  |

### copyToTArray(Quaternion[], int) {#copytotarray}

```java
public final void copyToTArray(Quaternion[] array, int arrayIndex)
```

| Parameter | Type | Description |
| --- | --- | --- |
| array | Quaternion[] |  |
| arrayIndex | int |  |

### equals(Object) {#equals}

```java
public boolean equals(Object obj)
```

| Parameter | Type | Description |
| --- | --- | --- |
| obj | Object |  |

**Returns:** boolean

### fill(IGenericEnumerable&lt;Quaternion&gt;) {#fill}

```java
public final void fill(com.aspose.ms.System.Collections.Generic.IGenericEnumerable<Quaternion> values)
```

| Parameter | Type | Description |
| --- | --- | --- |
| values | IGenericEnumerable<Quaternion> |  |

### fill(IGenericEnumerable&lt;Quaternion&gt;, int) {#fill_1}

```java
public final void fill(com.aspose.ms.System.Collections.Generic.IGenericEnumerable<Quaternion> values, int dstStart)
```

| Parameter | Type | Description |
| --- | --- | --- |
| values | IGenericEnumerable<Quaternion> |  |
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
public final Quaternion get_Item(int index)
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int |  |

**Returns:** [Quaternion](../../../com.aspose.cad.math/quaternion/)

### hashCode() {#hashcode}

```java
public int hashCode()
```

**Returns:** int

### indexOf(Quaternion) {#indexof}

```java
public final int indexOf(Quaternion item)
```

| Parameter | Type | Description |
| --- | --- | --- |
| item | Quaternion |  |

**Returns:** int

### indexOfItem(Quaternion) {#indexofitem}

```java
public final int indexOfItem(Quaternion item)
```

| Parameter | Type | Description |
| --- | --- | --- |
| item | Quaternion |  |

**Returns:** int

### insert(int, Quaternion) {#insert}

```java
public final void insert(int index, Quaternion item)
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int |  |
| item | Quaternion |  |

### insertItem(int, Quaternion) {#insertitem}

```java
public final void insertItem(int index, Quaternion item)
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int |  |
| item | Quaternion |  |

### isEquals(QuaternionArray, QuaternionArray) {#isequals}

```java
public static boolean isEquals(QuaternionArray obj1, QuaternionArray obj2)
```

| Parameter | Type | Description |
| --- | --- | --- |
| obj1 | QuaternionArray |  |
| obj2 | QuaternionArray |  |

**Returns:** boolean

### isReadOnly() {#isreadonly}

```java
public final boolean isReadOnly()
```

**Returns:** boolean

### iterator() {#iterator}

```java
public final com.aspose.ms.System.Collections.Generic.IGenericEnumerator<Quaternion> iterator()
```

**Returns:** IGenericEnumerator<[Quaternion](../../../com.aspose.cad.math/quaternion/)>

### notify() {#notify}

```java
public final void notify()
```

### notifyAll() {#notifyall}

```java
public final void notifyAll()
```

### remove(Quaternion) {#remove}

```java
public final boolean remove(Quaternion item)
```

| Parameter | Type | Description |
| --- | --- | --- |
| item | Quaternion |  |

**Returns:** boolean

### removeAt(int) {#removeat}

```java
public final void removeAt(int index)
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int |  |

### removeItem(Quaternion) {#removeitem}

```java
public final boolean removeItem(Quaternion item)
```

| Parameter | Type | Description |
| --- | --- | --- |
| item | Quaternion |  |

**Returns:** boolean

### set_Item(int, Quaternion) {#set_item}

```java
public final void set_Item(int index, Quaternion value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int |  |
| value | Quaternion |  |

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

