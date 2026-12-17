---
title: "DgnCellHeaderElement Class"
linktitle: "DgnCellHeaderElement"
articleTitle: "DgnCellHeaderElement"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.dgn.dgnelements.DgnCellHeaderElement class. Represents cell header element"
type: docs
weight: 60
url: "/java/com.aspose.cad.fileformats.dgn.dgnelements/dgncellheaderelement/"
keywords: "DgnCellHeaderElement, com.aspose.cad.fileformats.dgn.dgnelements, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## DgnCellHeaderElement class

Represents cell header element

```java
public class DgnCellHeaderElement extends DgnDrawableEntityBase implements ICompositeDgnElement
```

## Constructors

| Name | Description |
| --- | --- |
| [DgnCellHeaderElement](#constructor)(byte[], boolean) | Initializes a new instance of the `DgnCellHeaderElement` class |

## Methods

| Name | Description |
| --- | --- |
| [addChild](#addchild)(DgnElementBase) | Adds element as a child |
| [equals](#equals)(Object) |  |
| [getChilds](#getchilds)() | Returns childs of the composite element |
| [getClass](#getclass)() |  |
| [getClassBitmap](#getclassbitmap)() | Returns cell's class bit map |
| [getId](../../com.aspose.cad.fileformats.dgn.dgnelements/dgnelementbase/#getid)() | Gets the unique identifier of an object inside a drawing. |
| [getLevels](#getlevels)() | Returns array of levels used in cell |
| [getMaxPoint](#getmaxpoint)() | Returns the max point of object. |
| [getMetadata](../../com.aspose.cad.fileformats.dgn.dgnelements/dgnelementbase/#getmetadata)() | Returns element metadata |
| [getMinPoint](#getminpoint)() | Returns the min point of object. |
| [getName](#getname)() | Returns cell name |
| [getOrigin](#getorigin)() | Returns cell's origin point |
| [getRangeBlockHi](#getrangeblockhi)() | Returns cell's range block hi |
| [getRangeBlockLow](#getrangeblocklow)() | Returns cell's range block low |
| [getRotation](#getrotation)() | Returns cell's rotation angle |
| [getTransFormationMatrix](#gettransformationmatrix)() | Returns cell's 2D/3D transformation matrix |
| [getXScale](#getxscale)() | Returns cell's x scale |
| [getYScale](#getyscale)() | Returns cell's y scale |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### DgnCellHeaderElement(byte[], boolean) {#constructor}

Initializes a new instance of the `DgnCellHeaderElement` class

| Parameter | Type | Description |
| --- | --- | --- |
| rawData | byte[] | raw data |
| is3DElementExpected | boolean | is 3D |

### addChild(DgnElementBase) {#addchild}

Adds element as a child

```java
public void addChild(DgnElementBase child)
```

| Parameter | Type | Description |
| --- | --- | --- |
| child | DgnElementBase | element to add as a child |

### equals(Object) {#equals}

```java
public boolean equals(Object arg0)
```

| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | Object |  |

**Returns:** boolean

### getChilds() {#getchilds}

Returns childs of the composite element

```java
public List<IDrawingEntity> getChilds()
```

**Returns:** childs of the composite element.

### getClass() {#getclass}

```java
public final Class getClass()
```

**Returns:** Class

### getClassBitmap() {#getclassbitmap}

Returns cell's class bit map

```java
public int getClassBitmap()
```

**Returns:** cell's class bit map.

### getLevels() {#getlevels}

Returns array of levels used in cell

```java
public int[] getLevels()
```

**Returns:** array of levels used in cell.

### getMaxPoint() {#getmaxpoint}

Returns the max point of object.

```java
public Cad3DPoint getMaxPoint()
```

**Returns:** Max point of object.

### getMinPoint() {#getminpoint}

Returns the min point of object.

```java
public Cad3DPoint getMinPoint()
```

**Returns:** Min point of object.

### getName() {#getname}

Returns cell name

```java
public String getName()
```

**Returns:** cell name.

### getOrigin() {#getorigin}

Returns cell's origin point

```java
public DgnPoint getOrigin()
```

**Returns:** cell's origin point.

### getRangeBlockHi() {#getrangeblockhi}

Returns cell's range block hi

```java
public DgnPoint getRangeBlockHi()
```

**Returns:** cell's range block hi.

### getRangeBlockLow() {#getrangeblocklow}

Returns cell's range block low

```java
public DgnPoint getRangeBlockLow()
```

**Returns:** cell's range block low.

### getRotation() {#getrotation}

Returns cell's rotation angle

```java
public double getRotation()
```

**Returns:** cell's rotation angle.

### getTransFormationMatrix() {#gettransformationmatrix}

Returns cell's 2D/3D transformation matrix

```java
public double[] getTransFormationMatrix()
```

**Returns:** cell's 2D/3D transformation matrix.

### getXScale() {#getxscale}

Returns cell's x scale

```java
public double getXScale()
```

**Returns:** cell's x scale.

### getYScale() {#getyscale}

Returns cell's y scale

```java
public double getYScale()
```

**Returns:** cell's y scale.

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

* class [DgnDrawableEntityBase](../dgndrawableentitybase/)
* interface [ICompositeDgnElement](../icompositedgnelement/)
* namespace [com.aspose.cad.fileformats.dgn.dgnelements](../../com.aspose.cad.fileformats.dgn.dgnelements/)
* assembly [Aspose.CAD](../../)

