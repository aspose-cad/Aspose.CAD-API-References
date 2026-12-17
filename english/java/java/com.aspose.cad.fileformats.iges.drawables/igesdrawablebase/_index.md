---
title: "IgesDrawableBase Class"
linktitle: "IgesDrawableBase"
articleTitle: "IgesDrawableBase"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.iges.drawables.IgesDrawableBase class. Provides a base class for intermediate representation of document entities in simple geomet..."
type: docs
weight: 100
url: "/java/com.aspose.cad.fileformats.iges.drawables/igesdrawablebase/"
keywords: "IgesDrawableBase, com.aspose.cad.fileformats.iges.drawables, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## IgesDrawableBase class

Provides a base class for intermediate representation of document entities in simple geometric form

```java
public abstract class IgesDrawableBase implements IIgesDrawable, IDrawingEntity
```

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getAllPoints](#getallpoints)() | Array of all points defining geometry. |
| [getChilds](#getchilds)() | Gets the collection of a nested entities. |
| [getClass](#getclass)() |  |
| [getEntityUID](#getentityuid)() | Unique identifier (line number) of entity that created this entity |
| [getId](#getid)() | Gets the unique identifier of an object inside a drawing. |
| abstract [getNewPropsDrawable](#getnewpropsdrawable)(IDrawableProperties) | Creates a new drawable using geometry of current drawable and provided non-geometric properties |
| [getProperties](#getproperties)() | Non-geometric properties for geometry. |
| abstract [getTransformedDrawable](#gettransformeddrawable)(Point3D[]) | Creates a new drawable using provided points and non-geometric properties of current drawable |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [setEntityUID](#setentityuid)(String) | Unique identifier (line number) of entity that created this entity |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### equals(Object) {#equals}

```java
public boolean equals(Object arg0)
```

| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | Object |  |

**Returns:** boolean

### getAllPoints() {#getallpoints}

Array of all points defining geometry.

```java
public final Point3D[] getAllPoints()
```

**Returns:** array of all points defining geometry.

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

### getEntityUID() {#getentityuid}

Unique identifier (line number) of entity that created this entity

```java
public final String getEntityUID()
```

**Returns:** unique identifier (line number) of entity that created this entity.

### getId() {#getid}

Gets the unique identifier of an object inside a drawing.

```java
public final String getId()
```

**Returns:** [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html)

### getNewPropsDrawable(IDrawableProperties) {#getnewpropsdrawable}

Creates a new drawable using geometry of current drawable and provided non-geometric properties

```java
public abstract IIgesDrawable getNewPropsDrawable(IDrawableProperties props)
```

| Parameter | Type | Description |
| --- | --- | --- |
| props | IDrawableProperties | New non-geometric properties |

**Returns:** New drawable with current geometry and new non-geometric properties

### getProperties() {#getproperties}

Non-geometric properties for geometry.

```java
public final IDrawableProperties getProperties()
```

**Returns:** non-geometric properties for geometry.

### getTransformedDrawable(Point3D[]) {#gettransformeddrawable}

Creates a new drawable using provided points and non-geometric properties of current drawable

```java
public abstract IIgesDrawable getTransformedDrawable(Point3D[] newPoints)
```

| Parameter | Type | Description |
| --- | --- | --- |
| newPoints | Point3D[] | All points defining new geometry |

**Returns:** New drawable with new geometry and current non-geometric properties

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

### setEntityUID(String) {#setentityuid}

Unique identifier (line number) of entity that created this entity

```java
public final void setEntityUID(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | unique identifier (line number) of entity that created this entity. |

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

* interface [IIgesDrawable](../iigesdrawable/)
* interface [IDrawingEntity](../../com.aspose.cad/idrawingentity/)
* namespace [com.aspose.cad.fileformats.iges.drawables](../../com.aspose.cad.fileformats.iges.drawables/)
* assembly [Aspose.CAD](../../)

