---
title: "StepRepresentationItem Class"
linktitle: "StepRepresentationItem"
articleTitle: "StepRepresentationItem"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.stp.items.StepRepresentationItem class. RepresentationItem class for STP."
type: docs
weight: 790
url: "/java/com.aspose.cad.fileformats.stp.items/steprepresentationitem/"
keywords: "StepRepresentationItem, com.aspose.cad.fileformats.stp.items, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## StepRepresentationItem class

RepresentationItem class for STP.

```java
public abstract class StepRepresentationItem implements com.aspose.ms.System.IEquatable<StepRepresentationItem>, IDrawingEntity, IMeasurableEntity
```

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(StepRepresentationItem) |  |
| [getArea](#getarea)() | Returns the area of the entity. |
| [getChilds](#getchilds)() | Gets the collection of a nested entities. |
| [getClass](#getclass)() |  |
| [getId](#getid)() | Gets the unique identifier of an object inside a drawing. |
| abstract [getItemType](#getitemtype)() |  |
| [getLength](#getlength)() | Returns the length of the entity. |
| [getName](#getname)() |  |
| [getUId](#getuid)() |  |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [setName](#setname)(String) |  |
| [setUId](#setuid)(int) |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### equals(StepRepresentationItem) {#equals}

```java
public final boolean equals(StepRepresentationItem other)
```

| Parameter | Type | Description |
| --- | --- | --- |
| other | StepRepresentationItem |  |

**Returns:** boolean

### getArea() {#getarea}

Returns the area of the entity.

```java
public final double getArea()
```

**Returns:** the area of the entity.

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

### getId() {#getid}

Gets the unique identifier of an object inside a drawing.

```java
public final String getId()
```

**Returns:** [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html)

### getItemType() {#getitemtype}

```java
public abstract StepItemType getItemType()
```

**Returns:** [StepItemType](../../../com.aspose.cad.fileformats.stp.items/stepitemtype/)

### getLength() {#getlength}

Returns the length of the entity.

```java
public final double getLength()
```

**Returns:** the length of the entity.

### getName() {#getname}

```java
public final String getName()
```

**Returns:** [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html)

### getUId() {#getuid}

```java
public final int getUId()
```

**Returns:** int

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

### setName(String) {#setname}

```java
public final void setName(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String |  |

### setUId(int) {#setuid}

```java
public final void setUId(int value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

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

* interface [IDrawingEntity](../../com.aspose.cad/idrawingentity/)
* interface [IMeasurableEntity](../../com.aspose.cad.measurement/imeasurableentity/)
* namespace [com.aspose.cad.fileformats.stp.items](../../com.aspose.cad.fileformats.stp.items/)
* assembly [Aspose.CAD](../../)

