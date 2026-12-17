---
title: "IfcCollection Class"
linktitle: "IfcCollection"
articleTitle: "IfcCollection"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.ifc.IfcCollection class. IfcCollection represents a collection of IFC elements ` var products = new IfcCollection(typeof(IIfcProdu..."
type: docs
weight: 50
url: "/java/com.aspose.cad.fileformats.ifc/ifccollection/"
keywords: "IfcCollection, com.aspose.cad.fileformats.ifc, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## IfcCollection class

IfcCollection represents a collection of IFC elements

`
var products = new IfcCollection(typeof(IIfcProduct));
`

```java
public class IfcCollection<T> extends IfcCollectionA implements com.aspose.ms.System.Collections.Generic.IGenericEnumerable<T>
```

## Constructors

| Name | Description |
| --- | --- |
| [IfcCollection](#constructor)(Class&lt;T&gt;) | Initializes a new instance of the collections class. |

## Methods

| Name | Description |
| --- | --- |
| [add](#add)(T) | Adds the specified item to the collection. |
| [contains](#contains)(T) | Determines whether a collection [contains] [the specified item]. |
| [equals](#equals)(Object) |  |
| [firstOrDefault](#firstordefault)(IfcPredicate&lt;T&gt;) | Firsts the or default item from the collection that satisfy the predicate. |
| [firstOrDefault](#firstordefault_1)() | Firsts the or default item from the collection that satisfy the predicate. |
| [getClass](#getclass)() |  |
| [getCount](#getcount)() | Returns the count of items in the collection. |
| [getTypeOfT](../../com.aspose.cad.fileformats.ifc/ifccollectiona/#gettypeoft)() | Returns the type of items in the collection. |
| [get_Item](#get_item)(int) |  |
| [hashCode](#hashcode)() |  |
| [iterator](#iterator)() | Returns an enumerator that iterates through the collection. |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [ofType](#oftype)(Class&lt;TOut&gt;) |  |
| [remove](#remove)(T) | Removes the specified item from the collection. The item is matched using its Equals implementation (IFC entities are matched by their entity label). Returns true when the item was found and removed. |
| [select](#select)(Class&lt;TOut&gt;, IfcSelectPredicate&lt;T,TOut&gt;) |  |
| [set_Item](#set_item)(int, T) |  |
| [toList](#tolist)() | To the list. |
| [toString](#tostring)() |  |
| [tryAddItemAsObject](#tryadditemasobject)(Object) | Tries to add item as object. Returns true when if operation was success |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |
| [where](#where)(IfcPredicate&lt;T&gt;) |  |
| [whereOfType](#whereoftype)(Class&lt;TOut&gt;, IfcPredicate&lt;TOut&gt;) |  |

### IfcCollection(Class&lt;T&gt;) {#constructor}

Initializes a new instance of the collections class.

| Parameter | Type | Description |
| --- | --- | --- |
| typeOfT | Class<T> |  |

### add(T) {#add}

Adds the specified item to the collection.

```java
public final void add(T item)
```

| Parameter | Type | Description |
| --- | --- | --- |
| item | T |  |

### contains(T) {#contains}

Determines whether a collection [contains] [the specified item].

```java
public final boolean contains(T item)
```

| Parameter | Type | Description |
| --- | --- | --- |
| item | T |  |

**Returns:** boolean

### equals(Object) {#equals}

```java
public boolean equals(Object arg0)
```

| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | Object |  |

**Returns:** boolean

### firstOrDefault(IfcPredicate&lt;T&gt;) {#firstordefault}

Firsts the or default item from the collection that satisfy the predicate.

```java
public final T firstOrDefault(IfcPredicate<T> predicate)
```

| Parameter | Type | Description |
| --- | --- | --- |
| predicate | IfcPredicate<T> | The predicate. |

**Returns:** the first matching item, or the type's default value when no item matches

### firstOrDefault() {#firstordefault_1}

Firsts the or default item from the collection that satisfy the predicate.

```java
public final T firstOrDefault()
```

**Returns:** the first item, or the type's default value when the collection is empty

### getClass() {#getclass}

```java
public final Class getClass()
```

**Returns:** Class

### getCount() {#getcount}

Returns the count of items in the collection.

```java
public final int getCount()
```

**Returns:** the count of items in the collection.

### get_Item(int) {#get_item}

```java
public final T get_Item(int index)
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int |  |

**Returns:** T

### hashCode() {#hashcode}

```java
public int hashCode()
```

**Returns:** int

### iterator() {#iterator}

Returns an enumerator that iterates through the collection.

```java
public final com.aspose.ms.System.Collections.Generic.IGenericEnumerator<T> iterator()
```

**Returns:** A that can be used to iterate through the collection.

### notify() {#notify}

```java
public final void notify()
```

### notifyAll() {#notifyall}

```java
public final void notifyAll()
```

### ofType(Class&lt;TOut&gt;) {#oftype}

```java
public final <TOut> IfcCollection<TOut> ofType(Class<TOut> typeOfTOut)
```

| Parameter | Type | Description |
| --- | --- | --- |
| typeOfTOut | Class<TOut> |  |

**Returns:** <TOut> IfcCollection<TOut>

### remove(T) {#remove}

Removes the specified item from the collection.
The item is matched using its Equals implementation (IFC entities are matched by their entity label).
Returns true when the item was found and removed.

```java
public final boolean remove(T item)
```

| Parameter | Type | Description |
| --- | --- | --- |
| item | T |  |

**Returns:** boolean

### select(Class&lt;TOut&gt;, IfcSelectPredicate&lt;T,TOut&gt;) {#select}

```java
public final <TOut> IfcCollection<TOut> select(Class<TOut> typeOfTOut, IfcSelectPredicate<T,TOut> select)
```

| Parameter | Type | Description |
| --- | --- | --- |
| typeOfTOut | Class<TOut> |  |
| select | IfcSelectPredicate<T,TOut> |  |

**Returns:** <TOut> IfcCollection<TOut>

### set_Item(int, T) {#set_item}

```java
public final void set_Item(int index, T value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int |  |
| value | T |  |

### toList() {#tolist}

To the list.

```java
public final com.aspose.ms.System.Collections.Generic.IGenericList<T> toList()
```

**Returns:** returns collection items as List

### toString() {#tostring}

```java
public String toString()
```

**Returns:** [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html)

### tryAddItemAsObject(Object) {#tryadditemasobject}

Tries to add item as object.
Returns true when if operation was success

```java
public boolean tryAddItemAsObject(Object item)
```

| Parameter | Type | Description |
| --- | --- | --- |
| item | Object |  |

**Returns:** boolean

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

### where(IfcPredicate&lt;T&gt;) {#where}

```java
public final IfcCollection<T> where(IfcPredicate<T> predicate)
```

| Parameter | Type | Description |
| --- | --- | --- |
| predicate | IfcPredicate<T> |  |

**Returns:** [IfcCollection](../../../com.aspose.cad.fileformats.ifc/ifccollection/)<T>

### whereOfType(Class&lt;TOut&gt;, IfcPredicate&lt;TOut&gt;) {#whereoftype}

```java
public final <TOut> IfcCollection<TOut> whereOfType(Class<TOut> typeOfTOut, IfcPredicate<TOut> predicate)
```

| Parameter | Type | Description |
| --- | --- | --- |
| typeOfTOut | Class<TOut> |  |
| predicate | IfcPredicate<TOut> |  |

**Returns:** <TOut> IfcCollection<TOut>

### See Also

* class [IfcCollectionA](../ifccollectiona/)
* namespace [com.aspose.cad.fileformats.ifc](../../com.aspose.cad.fileformats.ifc/)
* assembly [Aspose.CAD](../../)

