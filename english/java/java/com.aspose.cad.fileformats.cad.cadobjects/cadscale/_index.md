---
title: "CadScale Class"
linktitle: "CadScale"
articleTitle: "CadScale"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.cad.cadobjects.CadScale class. Class describing CadScale object."
type: docs
weight: 1170
url: "/java/com.aspose.cad.fileformats.cad.cadobjects/cadscale/"
keywords: "CadScale, com.aspose.cad.fileformats.cad.cadobjects, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## CadScale class

Class describing CadScale object.

```java
public class CadScale extends CadBaseObject
```

## Constructors

| Name | Description |
| --- | --- |
| [CadScale](#constructor)() | Initializes a new instance of the `CadScale` class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getApplicationCodesContainer](../../com.aspose.cad.fileformats.cad.cadobjects/cadobjectbase/#getapplicationcodescontainer)() | Returns the application defined codes container. |
| [getAttribute102Values](../../com.aspose.cad.fileformats.cad.cadobjects/cadobjectbase/#getattribute102values)() | Returns the attribute102 values. |
| [getAttributes](../../com.aspose.cad.fileformats.cad.cadobjects/cadobjectbase/#getattributes)() | Returns the attributes. |
| [getChildObjects](../../com.aspose.cad.fileformats.cad.cadobjects/cadbaseobject/#getchildobjects)() | Returns the child objects. |
| [getClass](#getclass)() |  |
| [getDrawingUnits](#getdrawingunits)() | Returns the drawing units of the scale. |
| [getEmbeddedObjectsContainer](../../com.aspose.cad.fileformats.cad.cadobjects/cadobjectbase/#getembeddedobjectscontainer)() | Returns the embedded objects container. |
| [getHardOwner](../../com.aspose.cad.fileformats.cad.cadobjects/cadownedobjectbase/#gethardowner)() | Returns the hard owner. |
| [getName](#getname)() | Returns the name of the scale, as shown in the scale list, for example "1:100". |
| [getNumreactors](../../com.aspose.cad.fileformats.cad.cadobjects/cadownedobjectbase/#getnumreactors)() | The Numreactors. |
| [getObjectHandle](../../com.aspose.cad.fileformats.cad.cadobjects/cadobjectbase/#getobjecthandle)() | Returns the object handle. |
| [getPaperUnits](#getpaperunits)() | Returns the paper units of the scale, their ratio to `DrawingUnits`([`CadScale.getDrawingUnits()`](./getdrawingunits/)) does not necessarily match `Name`([`CadScale.getName()`](./getname/)). |
| [getReactors](../../com.aspose.cad.fileformats.cad.cadobjects/cadownedobjectbase/#getreactors)() | Get or sets the reactors handle. |
| [getSoftOwner](../../com.aspose.cad.fileformats.cad.cadobjects/cadownedobjectbase/#getsoftowner)() | Returns the soft owner. |
| [getStorageFlag](../../com.aspose.cad.fileformats.cad.cadobjects/cadownedobjectbase/#getstorageflag)() | Returns a value indicating that this entity has associated binary data in the data store. |
| [getTypeName](../../com.aspose.cad.fileformats.cad.cadobjects/cadbaseobject/#gettypename)() | Returns the name of the type. |
| [getUID](../../com.aspose.cad.fileformats.cad.cadobjects/cadobjectbase/#getuid)() | Identifier to use if object handle doesn't work. Done as method not to disturb FileComparer's property comparer |
| [getXdataContainer](../../com.aspose.cad.fileformats.cad.cadobjects/cadobjectbase/#getxdatacontainer)() | Returns the xdata container. |
| [hashCode](#hashcode)() |  |
| [isCurrent](#iscurrent)() | Returns a value indicating whether the scale is the current annotation scale of the drawing. |
| [isSoftOwnerSet](../../com.aspose.cad.fileformats.cad.cadobjects/cadownedobjectbase/#issoftownerset)() | Returns a value indicating whether soft owner is set. |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [setApplicationCodesContainer](../../com.aspose.cad.fileformats.cad.cadobjects/cadobjectbase/#setapplicationcodescontainer)(CadApplicationCodesContainer) | Sets the application defined codes container. |
| [setAttribute102Values](../../com.aspose.cad.fileformats.cad.cadobjects/cadobjectbase/#setattribute102values)(List&lt;CadCodeValue&gt;) | Sets the attribute102 values. |
| [setAttributes](../../com.aspose.cad.fileformats.cad.cadobjects/cadobjectbase/#setattributes)(List&lt;CadObjectAttribute&gt;) | Sets the attributes. |
| [setChildObjects](../../com.aspose.cad.fileformats.cad.cadobjects/cadbaseobject/#setchildobjects)(List&lt;CadObjectBase&gt;) | Sets the child objects. |
| [setEmbeddedObjectsContainer](../../com.aspose.cad.fileformats.cad.cadobjects/cadobjectbase/#setembeddedobjectscontainer)(CadEmbeddedObjectContainer) | Sets the embedded objects container. |
| [setHardOwner](../../com.aspose.cad.fileformats.cad.cadobjects/cadownedobjectbase/#sethardowner)(String) | Sets the hard owner. |
| [setNumreactors](../../com.aspose.cad.fileformats.cad.cadobjects/cadownedobjectbase/#setnumreactors)(int) | The Numreactors |
| [setObjectHandle](../../com.aspose.cad.fileformats.cad.cadobjects/cadobjectbase/#setobjecthandle)(String) | Sets the object handle. |
| [setReactors](../../com.aspose.cad.fileformats.cad.cadobjects/cadownedobjectbase/#setreactors)(List&lt;String&gt;) | Get or sets the reactors handle |
| [setSoftOwner](../../com.aspose.cad.fileformats.cad.cadobjects/cadownedobjectbase/#setsoftowner)(String) | Sets the soft owner. |
| [setStorageFlag](../../com.aspose.cad.fileformats.cad.cadobjects/cadownedobjectbase/#setstorageflag)(boolean) | Sets a value indicating that this entity has associated binary data in the data store. |
| [setUID](../../com.aspose.cad.fileformats.cad.cadobjects/cadobjectbase/#setuid)(String) | Sets |
| [setXdataContainer](../../com.aspose.cad.fileformats.cad.cadobjects/cadobjectbase/#setxdatacontainer)(CadXdataContainer) | Sets the xdata container. |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### CadScale() {#constructor}

Initializes a new instance of the [`CadScale`](../cadscale/) class.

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

### getDrawingUnits() {#getdrawingunits}

Returns the drawing units of the scale.

```java
public final Double getDrawingUnits()
```

**Returns:** the drawing units, or `null` if they are not specified

### getName() {#getname}

Returns the name of the scale, as shown in the scale list, for example "1:100".

```java
public final String getName()
```

**Returns:** the value.

### getPaperUnits() {#getpaperunits}

Returns the paper units of the scale, their ratio to `DrawingUnits`([`CadScale.getDrawingUnits()`](./getdrawingunits/)) does not necessarily match `Name`([`CadScale.getName()`](./getname/)).

```java
public final Double getPaperUnits()
```

**Returns:** the value.

### hashCode() {#hashcode}

```java
public int hashCode()
```

**Returns:** int

### isCurrent() {#iscurrent}

Returns a value indicating whether the scale is the current annotation scale of the drawing.

```java
public final Boolean isCurrent()
```

**Returns:** the value.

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

* class [CadBaseObject](../cadbaseobject/)
* namespace [com.aspose.cad.fileformats.cad.cadobjects](../../com.aspose.cad.fileformats.cad.cadobjects/)
* assembly [Aspose.CAD](../../)

