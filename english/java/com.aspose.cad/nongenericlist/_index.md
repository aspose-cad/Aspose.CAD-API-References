---
title: "NonGenericList Class"
linktitle: "NonGenericList"
articleTitle: "NonGenericList"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.NonGenericList class. Non generic list of objects"
type: docs
weight: 690
url: "/java/com.aspose.cad/nongenericlist/"
keywords: "NonGenericList, com.aspose.cad, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## NonGenericList class

Non generic list of objects

```java
public class NonGenericList implements com.aspose.ms.System.Collections.IList
```

## Constructors

| Name | Description |
| --- | --- |
| [NonGenericList](#constructor)(List) | Initializes a new instance of the `NonGenericList` class. |

## Methods

| Name | Description |
| --- | --- |
| [addItem](#additem)(Object) | Adds an item to the `java.util.List`. |
| [clear](#clear)() | Removes all items from the `IList`. |
| [contains](#contains)(Object) | Determines whether the `IList` contains a specific value. |
| [copyTo](#copyto)(Array, int) | Copies the elements of this collection to an `Array`, starting at a particular array index. |
| [equals](#equals)(Object) |  |
| [getClass](#getclass)() |  |
| [getSyncRoot](#getsyncroot)() | Returns an object that can be used to synchronize access to this collection. |
| [get_Item](#get_item)(int) | Returns the element at the specified index. |
| [hashCode](#hashcode)() |  |
| [indexOf](#indexof)(Object) | Determines the index of a specific item in the `IList`. |
| [insertItem](#insertitem)(int, Object) | Inserts an item to the `java.util.List` at the specified index. |
| [isFixedSize](#isfixedsize)() | Returns a value indicating whether the `IList` has a fixed size. |
| [isReadOnly](#isreadonly)() | Returns a value indicating whether the `IList` is read-only. |
| [isSynchronized](#issynchronized)() | Returns a value indicating whether access to this collection is synchronized (thread safe). |
| [iterator](#iterator)() | Returns an enumerator that iterates through a collection. |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [removeAt](#removeat)(int) | Removes the `IList` item at the specified index. |
| [removeItem](#removeitem)(Object) | Removes the first occurrence of a specific object from the `java.util.List`. |
| [set_Item](#set_item)(int, Object) | Sets the element at the specified index. |
| [size](#size)() | Gets the number of elements contained in the `T:System.Collections.ICollection`. |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### NonGenericList(List) {#constructor}

Initializes a new instance of the `NonGenericList` class.

| Parameter | Type | Description |
| --- | --- | --- |
| list | List | The list - container of objects. |

### addItem(Object) {#additem}

Adds an item to the `java.util.List`.

```java
public int addItem(Object value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Object | The `T:java.lang.Object` to add to the `java.util.List`. |

**Returns:** The position into which the new element was inserted.

### clear() {#clear}

Removes all items from the `IList`.

```java
public void clear()
```

### contains(Object) {#contains}

Determines whether the `IList` contains a specific value.

```java
public boolean contains(Object value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Object | The Object to locate in the `IList`. |

**Returns:** true if the [Object](http://docs.oracle.com/javase/7/docs/api/java/lang/Object.html?is-external=true) is found in the `IList`; otherwise, false.

### copyTo(Array, int) {#copyto}

Copies the elements of this collection to an `Array`, starting at a particular array index.

```java
public void copyTo(com.aspose.ms.System.Array array, int index)
```

| Parameter | Type | Description |
| --- | --- | --- |
| array | Array | the one-dimensional destination array; it must use zero-based indexing |
| index | int | The zero-based index in at which copying begins. |

### equals(Object) {#equals}

```java
public boolean equals(Object arg0)
```

| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | Object |  |

**Returns:** boolean

### getClass() {#getclass}

```java
public final Class getClass()
```

**Returns:** Class

### getSyncRoot() {#getsyncroot}

Returns an object that can be used to synchronize access to this collection.

```java
public Object getSyncRoot()
```

**Returns:** the synchronization root for this collection

### get_Item(int) {#get_item}

Returns the element at the specified index.

```java
public Object get_Item(int index)
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int | The index. |

**Returns:** Object.

### hashCode() {#hashcode}

```java
public int hashCode()
```

**Returns:** int

### indexOf(Object) {#indexof}

Determines the index of a specific item in the `IList`.

```java
public int indexOf(Object value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Object | The Object to locate in the `IList`. |

**Returns:** The index of if found in the list; otherwise, -1.

### insertItem(int, Object) {#insertitem}

Inserts an item to the `java.util.List` at the specified index.

```java
public void insertItem(int index, Object value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int | The zero-based index at which `value` should be inserted. |
| value | Object | The `T:java.lang.Object` to insert into the `java.util.List`. |

### isFixedSize() {#isfixedsize}

Returns a value indicating whether the `IList` has a fixed size.

```java
public boolean isFixedSize()
```

**Returns:** a value indicating whether the `IList` has a fixed size.

### isReadOnly() {#isreadonly}

Returns a value indicating whether the `IList` is read-only.

```java
public boolean isReadOnly()
```

**Returns:** a value indicating whether the `IList` is read-only.

### isSynchronized() {#issynchronized}

Returns a value indicating whether access to this collection is synchronized (thread safe).

```java
public boolean isSynchronized()
```

**Returns:** `true` if access is synchronized; otherwise, `false`

### iterator() {#iterator}

Returns an enumerator that iterates through a collection.

```java
public com.aspose.ms.System.Collections.IEnumerator iterator()
```

**Returns:** An `T:System.Collections.IEnumerator` object that can be used to iterate through the collection.

### notify() {#notify}

```java
public final void notify()
```

### notifyAll() {#notifyall}

```java
public final void notifyAll()
```

### removeAt(int) {#removeat}

Removes the `IList` item at the specified index.

```java
public void removeAt(int index)
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int | The zero-based index of the item to remove. |

### removeItem(Object) {#removeitem}

Removes the first occurrence of a specific object from the `java.util.List`.

```java
public void removeItem(Object value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Object | The `T:java.lang.Object` to remove from the `java.util.List`. |

### set_Item(int, Object) {#set_item}

Sets the element at the specified index.

```java
public void set_Item(int index, Object value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int | The index. |
| value | Object | the value value. |

### size() {#size}

Gets the number of elements contained in the `T:System.Collections.ICollection`.

```java
public int size()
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

* namespace [com.aspose.cad](../../com.aspose.cad/)
* assembly [Aspose.CAD](../../)

