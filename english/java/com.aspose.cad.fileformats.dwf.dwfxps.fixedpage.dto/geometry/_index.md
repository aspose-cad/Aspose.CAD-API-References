---
title: "Geometry Class"
linktitle: "Geometry"
articleTitle: "Geometry"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.dwf.dwfxps.fixedpage.dto.Geometry class. The geometry. Geometries are used to build visual representations of geometric shapes. Th..."
type: docs
weight: 110
url: "/java/com.aspose.cad.fileformats.dwf.dwfxps.fixedpage.dto/geometry/"
keywords: "Geometry, com.aspose.cad.fileformats.dwf.dwfxps.fixedpage.dto, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## Geometry class

The geometry.
Geometries are used to build visual representations of geometric shapes.
The smallest atomic unit in a geometry is a segment.
Segments can be lines or curves.
One or more segments are combined into a path figure definition.
A path figure is a single shape comprised of continuous segments.
One or more path figures collectively define an entire path geometry.
A path geometry MAY define the fill algorithm to be used on the component path figures.

```java
public class Geometry
```

## Constructors

| Name | Description |
| --- | --- |
| [Geometry](#constructor)() | Initializes a new instance of the Geometry class. |
| [Geometry](#constructor_1)() | Initializes a new instance of the Geometry class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [equals](#equals_1)(Object) |  |
| [getAsset](#getasset)() | Returns the asset. The geometry element may contain an asset element. |
| [getClass](#getclass)() |  |
| [getClass](#getclass_1)() |  |
| [getExtra](#getextra)() | Returns the extra. |
| [getId](#getid)() | Returns the id. The id attribute is a text string containing the unique identifier of this element. This value must be unique within the instance document. Optional attribute. |
| [getItem](#getitem)() | Returns the geometry item. |
| [getName](#getname)() | Returns the name. The name attribute is the text string name of this element. Optional attribute. |
| [getPathGeometry](#getpathgeometry)() | Returns the path geometry. A PathGeometry element constitutes a complete geometry definition. A PathGeometry element contains a set of path figures specified either with the Figures attribute or with a child PathFigure element. |
| [hashCode](#hashcode)() |  |
| [hashCode](#hashcode_1)() |  |
| [notify](#notify)() |  |
| [notify](#notify_1)() |  |
| [notifyAll](#notifyall)() |  |
| [notifyAll](#notifyall_1)() |  |
| [setAsset](#setasset)(Asset) | Sets the asset. The geometry element may contain an asset element. |
| [setExtra](#setextra)(Extra[]) | Sets the extra. |
| [setId](#setid)(String) | Sets the id. The id attribute is a text string containing the unique identifier of this element. This value must be unique within the instance document. Optional attribute. |
| [setItem](#setitem)(Object) | Sets the geometry item. |
| [setName](#setname)(String) | Sets the name. The name attribute is the text string name of this element. Optional attribute. |
| [setPathGeometry](#setpathgeometry)(PathGeometry) | Sets the path geometry. A PathGeometry element constitutes a complete geometry definition. A PathGeometry element contains a set of path figures specified either with the Figures attribute or with a child PathFigure element. |
| [toString](#tostring)() |  |
| [toString](#tostring_1)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |
| [wait](#wait_3)() |  |
| [wait](#wait_4)(long) |  |
| [wait](#wait_5)(long, int) |  |

### Geometry() {#constructor}

Initializes a new instance of the Geometry class.

### Geometry() {#constructor_1}

Initializes a new instance of the Geometry class.

### equals(Object) {#equals}

```java
public boolean equals(Object arg0)
```

| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | Object |  |

**Returns:** boolean

### equals(Object) {#equals_1}

```java
public boolean equals(Object arg0)
```

| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | Object |  |

**Returns:** boolean

### getAsset() {#getasset}

Returns the asset. The geometry element may contain an asset element.

```java
public final Asset getAsset()
```

**Returns:** the asset. The geometry element may contain an asset element.

### getClass() {#getclass}

```java
public final Class getClass()
```

**Returns:** Class

### getClass() {#getclass_1}

```java
public final Class getClass()
```

**Returns:** Class

### getExtra() {#getextra}

Returns the extra.

```java
public final Extra[] getExtra()
```

**Returns:** the extra.

### getId() {#getid}

Returns the id. The id attribute is a text string containing the unique identifier of this element. This value must be unique within the instance document. Optional attribute.

```java
public final String getId()
```

**Returns:** the id. The id attribute is a text string containing the unique identifier of this element. This value must be unique within the instance document. Optional attribute.

### getItem() {#getitem}

Returns the geometry item.

```java
public final Object getItem()
```

**Returns:** the geometry item.

### getName() {#getname}

Returns the name. The name attribute is the text string name of this element. Optional attribute.

```java
public final String getName()
```

**Returns:** the name. The name attribute is the text string name of this element. Optional attribute.

### getPathGeometry() {#getpathgeometry}

Returns the path geometry.
A PathGeometry element constitutes a complete geometry definition.
A PathGeometry element contains a set of path figures specified either
with the Figures attribute or with a child PathFigure element.

```java
public final PathGeometry getPathGeometry()
```

**Returns:** the path geometry. A PathGeometry element constitutes a complete geometry definition. A PathGeometry element contains a set of path figures specified either with the Figures attribute or with a child PathFigure element.

### hashCode() {#hashcode}

```java
public int hashCode()
```

**Returns:** int

### hashCode() {#hashcode_1}

```java
public int hashCode()
```

**Returns:** int

### notify() {#notify}

```java
public final void notify()
```

### notify() {#notify_1}

```java
public final void notify()
```

### notifyAll() {#notifyall}

```java
public final void notifyAll()
```

### notifyAll() {#notifyall_1}

```java
public final void notifyAll()
```

### setAsset(Asset) {#setasset}

Sets the asset. The geometry element may contain an asset element.

```java
public final void setAsset(Asset value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Asset | the asset. The geometry element may contain an asset element. |

### setExtra(Extra[]) {#setextra}

Sets the extra.

```java
public final void setExtra(Extra[] value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Extra[] | the extra. |

### setId(String) {#setid}

Sets the id. The id attribute is a text string containing the unique identifier of this element. This value must be unique within the instance document. Optional attribute.

```java
public final void setId(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | the id. The id attribute is a text string containing the unique identifier of this element. This value must be unique within the instance document. Optional attribute. |

### setItem(Object) {#setitem}

Sets the geometry item.

```java
public final void setItem(Object value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Object | The value to set. |

### setName(String) {#setname}

Sets the name. The name attribute is the text string name of this element. Optional attribute.

```java
public final void setName(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | the name. The name attribute is the text string name of this element. Optional attribute. |

### setPathGeometry(PathGeometry) {#setpathgeometry}

Sets the path geometry.
A PathGeometry element constitutes a complete geometry definition.
A PathGeometry element contains a set of path figures specified either
with the Figures attribute or with a child PathFigure element.

```java
public final void setPathGeometry(PathGeometry value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | PathGeometry | the path geometry. A PathGeometry element constitutes a complete geometry definition. A PathGeometry element contains a set of path figures specified either with the Figures attribute or with a child PathFigure element. |

### toString() {#tostring}

```java
public String toString()
```

**Returns:** [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html)

### toString() {#tostring_1}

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

### wait() {#wait_3}

```java
public final void wait()
```

### wait(long) {#wait_4}

```java
public final void wait(long arg0)
```

| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | long |  |

### wait(long, int) {#wait_5}

```java
public final void wait(long arg0, int arg1)
```

| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | long |  |
| arg1 | int |  |

### See Also

* namespace [com.aspose.cad.fileformats.dwf.dwfxps.fixedpage.dto](../../com.aspose.cad.fileformats.dwf.dwfxps.fixedpage.dto/)
* assembly [Aspose.CAD](../../)

