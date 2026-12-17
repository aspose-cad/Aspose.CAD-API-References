---
title: "IfcCollection2D Class"
linktitle: "IfcCollection2D"
articleTitle: "IfcCollection2D"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.ifc.IfcCollection2D class."
type: docs
weight: 60
url: "/java/com.aspose.cad.fileformats.ifc/ifccollection2d/"
keywords: "IfcCollection2D, com.aspose.cad.fileformats.ifc, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## IfcCollection2D class



```java
public class IfcCollection2D<T> extends IfcCollection<IfcCollection<T>>
```

## Constructors

| Name | Description |
| --- | --- |
| [IfcCollection2D](#constructor)(Class&lt;?&gt;) | Initializes a new instance of the IfcCollection2D class. |

## Methods

| Name | Description |
| --- | --- |
| [add](../../com.aspose.cad.fileformats.ifc/ifccollection/#add)(T) | Adds the specified item to the collection. |
| [contains](../../com.aspose.cad.fileformats.ifc/ifccollection/#contains)(T) | Determines whether a collection [contains] [the specified item]. |
| [equals](#equals)(Object) |  |
| [firstOrDefault](../../com.aspose.cad.fileformats.ifc/ifccollection/#firstordefault)(IfcPredicate&lt;T&gt;) | Firsts the or default item from the collection that satisfy the predicate. |
| [firstOrDefault](../../com.aspose.cad.fileformats.ifc/ifccollection/#firstordefault)() | Firsts the or default item from the collection that satisfy the predicate. |
| [getClass](#getclass)() |  |
| [getCount](../../com.aspose.cad.fileformats.ifc/ifccollection/#getcount)() | Returns the count of items in the collection. |
| [getTypeOfT](../../com.aspose.cad.fileformats.ifc/ifccollectiona/#gettypeoft)() | Returns the type of items in the collection. |
| [get_Item](../../com.aspose.cad.fileformats.ifc/ifccollection/#get_item)(int) |  |
| [hashCode](#hashcode)() |  |
| [iterator](../../com.aspose.cad.fileformats.ifc/ifccollection/#iterator)() | Returns an enumerator that iterates through the collection. |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [ofType](../../com.aspose.cad.fileformats.ifc/ifccollection/#oftype)(Class&lt;TOut&gt;) |  |
| [remove](../../com.aspose.cad.fileformats.ifc/ifccollection/#remove)(T) | Removes the specified item from the collection. The item is matched using its Equals implementation (IFC entities are matched by their entity label). Returns true when the item was found and removed. |
| [select](../../com.aspose.cad.fileformats.ifc/ifccollection/#select)(Class&lt;TOut&gt;, IfcSelectPredicate&lt;T,TOut&gt;) |  |
| [set_Item](../../com.aspose.cad.fileformats.ifc/ifccollection/#set_item)(int, T) |  |
| [toList](../../com.aspose.cad.fileformats.ifc/ifccollection/#tolist)() | To the list. |
| [toString](#tostring)() |  |
| [tryAddItemAsObject](#tryadditemasobject)(Object) | Tries to add item as object. Returns true when if operation was success |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |
| [where](../../com.aspose.cad.fileformats.ifc/ifccollection/#where)(IfcPredicate&lt;T&gt;) |  |
| [whereOfType](../../com.aspose.cad.fileformats.ifc/ifccollection/#whereoftype)(Class&lt;TOut&gt;, IfcPredicate&lt;TOut&gt;) |  |

### IfcCollection2D(Class&lt;?&gt;) {#constructor}

Initializes a new instance of the IfcCollection2D class.

| Parameter | Type | Description |
| --- | --- | --- |
| typeOfT | Class<?> |  |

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

### hashCode() {#hashcode}

```java
public int hashCode()
```

**Returns:** int

### notify() {#notify}

```java
public final void notify()
```

### notifyAll() {#notifyall}

```java
public final void notifyAll()
```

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

### See Also

* class [IfcCollection](../ifccollection/)
* namespace [com.aspose.cad.fileformats.ifc](../../com.aspose.cad.fileformats.ifc/)
* assembly [Aspose.CAD](../../)

