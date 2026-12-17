---
title: "StepAxis2Placement3D Class"
linktitle: "StepAxis2Placement3D"
articleTitle: "StepAxis2Placement3D"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.stp.items.StepAxis2Placement3D class. Axis2Placement3D class for STP file."
type: docs
weight: 60
url: "/java/com.aspose.cad.fileformats.stp.items/stepaxis2placement3d/"
keywords: "StepAxis2Placement3D, com.aspose.cad.fileformats.stp.items, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## StepAxis2Placement3D class

Axis2Placement3D class for STP file.

```java
public class StepAxis2Placement3D extends StepAxis2Placement
```

## Constructors

| Name | Description |
| --- | --- |
| [StepAxis2Placement3D](#constructor)(String, StepCartesianPoint, StepDirection, StepDirection) | Initializes a new instance of the StepAxis2Placement3D class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [equals](../../com.aspose.cad.fileformats.stp.items/steprepresentationitem/#equals)(StepRepresentationItem) |  |
| [getArea](../../com.aspose.cad.fileformats.stp.items/steprepresentationitem/#getarea)() | Returns the area of the entity. |
| [getAxis](#getaxis)() | The axis attribute defines the exact direction of the local Z axis. |
| [getChilds](../../com.aspose.cad.fileformats.stp.items/steprepresentationitem/#getchilds)() | Gets the collection of a nested entities. |
| [getClass](#getclass)() |  |
| [getId](../../com.aspose.cad.fileformats.stp.items/steprepresentationitem/#getid)() | Gets the unique identifier of an object inside a drawing. |
| [getItemType](#getitemtype)() |  |
| [getLength](../../com.aspose.cad.fileformats.stp.items/steprepresentationitem/#getlength)() | Returns the length of the entity. |
| [getLocation](../../com.aspose.cad.fileformats.stp.items/stepaxis2placement/#getlocation)() | The location attribute defines the spatial position of the reference point and origin of the associated placement coordinate system. |
| [getName](../../com.aspose.cad.fileformats.stp.items/steprepresentationitem/#getname)() |  |
| [getRefDirection](../../com.aspose.cad.fileformats.stp.items/stepaxis2placement/#getrefdirection)() | The ref_direction attribute can be used to determine the direction of the local X axis. |
| [getUId](../../com.aspose.cad.fileformats.stp.items/steprepresentationitem/#getuid)() |  |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [setAxis](#setaxis)(StepDirection) | The axis attribute defines the exact direction of the local Z axis. |
| [setLocation](../../com.aspose.cad.fileformats.stp.items/stepaxis2placement/#setlocation)(StepCartesianPoint) | The location attribute defines the spatial position of the reference point and origin of the associated placement coordinate system. |
| [setName](../../com.aspose.cad.fileformats.stp.items/steprepresentationitem/#setname)(String) |  |
| [setRefDirection](../../com.aspose.cad.fileformats.stp.items/stepaxis2placement/#setrefdirection)(StepDirection) | The ref_direction attribute can be used to determine the direction of the local X axis. |
| [setUId](../../com.aspose.cad.fileformats.stp.items/steprepresentationitem/#setuid)(int) |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### StepAxis2Placement3D(String, StepCartesianPoint, StepDirection, StepDirection) {#constructor}

Initializes a new instance of the StepAxis2Placement3D class.

| Parameter | Type | Description |
| --- | --- | --- |
| name | String |  |
| location | StepCartesianPoint |  |
| axis | StepDirection |  |
| refDirection | StepDirection |  |

### equals(Object) {#equals}

```java
public boolean equals(Object arg0)
```

| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | Object |  |

**Returns:** boolean

### getAxis() {#getaxis}

The axis attribute defines the exact direction of the local Z axis.

```java
public final StepDirection getAxis()
```

**Returns:** the axis attribute defines the exact direction of the local Z axis.

### getClass() {#getclass}

```java
public final Class getClass()
```

**Returns:** Class

### getItemType() {#getitemtype}

```java
public StepItemType getItemType()
```

**Returns:** [StepItemType](../../../com.aspose.cad.fileformats.stp.items/stepitemtype/)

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

### setAxis(StepDirection) {#setaxis}

The axis attribute defines the exact direction of the local Z axis.

```java
public final void setAxis(StepDirection value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | StepDirection | the axis attribute defines the exact direction of the local Z axis. |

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

* class [StepAxis2Placement](../stepaxis2placement/)
* namespace [com.aspose.cad.fileformats.stp.items](../../com.aspose.cad.fileformats.stp.items/)
* assembly [Aspose.CAD](../../)

