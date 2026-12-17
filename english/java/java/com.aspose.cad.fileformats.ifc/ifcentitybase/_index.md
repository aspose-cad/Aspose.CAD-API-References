---
title: "IfcEntityBase Class"
linktitle: "IfcEntityBase"
articleTitle: "IfcEntityBase"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.ifc.IfcEntityBase class. IfcEntity is a base abstract class for all IFC entities"
type: docs
weight: 80
url: "/java/com.aspose.cad.fileformats.ifc/ifcentitybase/"
keywords: "IfcEntityBase, com.aspose.cad.fileformats.ifc, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## IfcEntityBase class

IfcEntity is a base abstract class for all IFC entities

```java
public abstract class IfcEntityBase implements IIfcEntity
```

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) | Determines whether the specified is equal to this instance. |
| [getChilds](#getchilds)() | Gets the collection of a nested entities. |
| [getClass](#getclass)() |  |
| [getEntityLabel](#getentitylabel)() | Returns the entity label. Each entity has its label, which is unique and represents it in the file |
| [getId](#getid)() | Gets the unique identifier of an object inside a drawing. |
| [hashCode](#hashcode)() | Returns a hash code for this instance. |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| static [op_Equality](#op_equality)(IfcEntityBase, IfcEntityBase) | Implements the operator ==. Used to compare two entities for equal |
| static [op_Inequality](#op_inequality)(IfcEntityBase, IfcEntityBase) | Implements the operator !=. Used to compare two entities to does not equal |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### equals(Object) {#equals}

Determines whether the specified is equal to this instance.

```java
public boolean equals(Object obj)
```

| Parameter | Type | Description |
| --- | --- | --- |
| obj | Object | The to compare with this instance. |

**Returns:** `true` if the specified is equal to this instance; otherwise, `false`.

### getChilds() {#getchilds}

Gets the collection of a nested entities.

```java
public final List<IDrawingEntity> getChilds()
```

**Returns:** [List](https://docs.oracle.com/javase/8/docs/api/java/util/List.html)<[IDrawingEntity](../../../com.aspose.cad/idrawingentity/)>

### getClass() {#getclass}

```java
public final Class getClass()
```

**Returns:** Class

### getEntityLabel() {#getentitylabel}

Returns the entity label.
Each entity has its label, which is unique and represents it in the file

The entity label.

```java
public final int getEntityLabel()
```

**Returns:** the entity label. Each entity has its label, which is unique and represents it in the file The entity label.

### getId() {#getid}

Gets the unique identifier of an object inside a drawing.

```java
public final String getId()
```

**Returns:** [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html)

### hashCode() {#hashcode}

Returns a hash code for this instance.

```java
public int hashCode()
```

**Returns:** A hash code for this instance, suitable for use in hashing algorithms and data structures like a hash table.

### notify() {#notify}

```java
public final void notify()
```

### notifyAll() {#notifyall}

```java
public final void notifyAll()
```

### op_Equality(IfcEntityBase, IfcEntityBase) {#op_equality}

Implements the operator ==.
Used to compare two entities for equal

```java
public static boolean op_Equality(IfcEntityBase left, IfcEntityBase right)
```

| Parameter | Type | Description |
| --- | --- | --- |
| left | IfcEntityBase | The left. |
| right | IfcEntityBase | The right. |

**Returns:** The result of the operator.

### op_Inequality(IfcEntityBase, IfcEntityBase) {#op_inequality}

Implements the operator !=.
Used to compare two entities to does not equal

```java
public static boolean op_Inequality(IfcEntityBase left, IfcEntityBase right)
```

| Parameter | Type | Description |
| --- | --- | --- |
| left | IfcEntityBase | The left. |
| right | IfcEntityBase | The right. |

**Returns:** The result of the operator.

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

* interface [IIfcEntity](../iifcentity/)
* namespace [com.aspose.cad.fileformats.ifc](../../com.aspose.cad.fileformats.ifc/)
* assembly [Aspose.CAD](../../)

