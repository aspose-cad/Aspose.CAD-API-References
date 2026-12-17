---
title: "DgnRootElement Class"
linktitle: "DgnRootElement"
articleTitle: "DgnRootElement"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.dgn.dgnelements.DgnRootElement class. Represents root element of a DGN file"
type: docs
weight: 210
url: "/java/com.aspose.cad.fileformats.dgn.dgnelements/dgnrootelement/"
keywords: "DgnRootElement, com.aspose.cad.fileformats.dgn.dgnelements, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## DgnRootElement class

Represents root element of a DGN file

```java
public class DgnRootElement extends DgnElementBase
```

## Constructors

| Name | Description |
| --- | --- |
| [DgnRootElement](#constructor)(byte[]) | Initializes a new instance of the `DgnRootElement` class |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getActiveCell](#getactivecell)() | Returns active cell |
| [getActiveLineTerminator](#getactivelineterminator)() | Returns active line terminator |
| [getActiveLineTerminatorScale](#getactivelineterminatorscale)() | Returns active line terminator scale |
| [getActivePatteringAngle](#getactivepatteringangle)() | Returns active pattering angle |
| [getActivePatteringAngle2](#getactivepatteringangle2)() | Returns second active pattering angle |
| [getActivePatteringCell](#getactivepatteringcell)() | Returns active pattering cell |
| [getActivePatteringColumnSpacing](#getactivepatteringcolumnspacing)() | Returns active pattering column spacing |
| [getActivePatteringRowSpacing](#getactivepatteringrowspacing)() | Returns active pattering row spacing |
| [getActivePatteringScale](#getactivepatteringscale)() | Returns active pattering scale |
| [getActivePoint](#getactivepoint)() | Returns active point |
| [getAxisLockAngel](#getaxislockangel)() | Returns axis lock angel |
| [getAxisLockOrigin](#getaxislockorigin)() | Returns axis lock origin |
| [getChilds](../../com.aspose.cad.fileformats.dgn.dgnelements/dgnelementbase/#getchilds)() | Gets the collection of a nested entities. |
| [getClass](#getclass)() |  |
| [getId](../../com.aspose.cad.fileformats.dgn.dgnelements/dgnelementbase/#getid)() | Gets the unique identifier of an object inside a drawing. |
| [getIs3D](#getis3d)() | Returns a value indicating whether the file is 3D model |
| [getKeyPointSnapDivisor](#getkeypointsnapdivisor)() | Returns key point snap divisor |
| [getKeyPointSnapFlag](#getkeypointsnapflag)() | Returns key point snap flag |
| [getMetadata](../../com.aspose.cad.fileformats.dgn.dgnelements/dgnelementbase/#getmetadata)() | Returns element metadata |
| [getOriginPoint](#getoriginpoint)() | Returns global origin point |
| [getScale](#getscale)() | Returns global scale factor |
| [getSubUnitType](#getsubunittype)() | Returns sub-unit type of design file |
| [getUnitType](#getunittype)() | Returns unit type of design file |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### DgnRootElement(byte[]) {#constructor}

Initializes a new instance of the `DgnRootElement` class

| Parameter | Type | Description |
| --- | --- | --- |
| data | byte[] | raw data |

### equals(Object) {#equals}

```java
public boolean equals(Object arg0)
```

| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | Object |  |

**Returns:** boolean

### getActiveCell() {#getactivecell}

Returns active cell

```java
public int getActiveCell()
```

**Returns:** active cell.

### getActiveLineTerminator() {#getactivelineterminator}

Returns active line terminator

```java
public int getActiveLineTerminator()
```

**Returns:** active line terminator.

### getActiveLineTerminatorScale() {#getactivelineterminatorscale}

Returns active line terminator scale

```java
public double getActiveLineTerminatorScale()
```

**Returns:** active line terminator scale.

### getActivePatteringAngle() {#getactivepatteringangle}

Returns active pattering angle

```java
public double getActivePatteringAngle()
```

**Returns:** active pattering angle.

### getActivePatteringAngle2() {#getactivepatteringangle2}

Returns second active pattering angle

```java
public double getActivePatteringAngle2()
```

**Returns:** second active pattering angle.

### getActivePatteringCell() {#getactivepatteringcell}

Returns active pattering cell

```java
public int getActivePatteringCell()
```

**Returns:** active pattering cell.

### getActivePatteringColumnSpacing() {#getactivepatteringcolumnspacing}

Returns active pattering column spacing

```java
public int getActivePatteringColumnSpacing()
```

**Returns:** active pattering column spacing.

### getActivePatteringRowSpacing() {#getactivepatteringrowspacing}

Returns active pattering row spacing

```java
public int getActivePatteringRowSpacing()
```

**Returns:** active pattering row spacing.

### getActivePatteringScale() {#getactivepatteringscale}

Returns active pattering scale

```java
public double getActivePatteringScale()
```

**Returns:** active pattering scale.

### getActivePoint() {#getactivepoint}

Returns active point

```java
public int getActivePoint()
```

**Returns:** active point.

### getAxisLockAngel() {#getaxislockangel}

Returns axis lock angel

```java
public double getAxisLockAngel()
```

**Returns:** axis lock angel.

### getAxisLockOrigin() {#getaxislockorigin}

Returns axis lock origin

```java
public double getAxisLockOrigin()
```

**Returns:** axis lock origin.

### getClass() {#getclass}

```java
public final Class getClass()
```

**Returns:** Class

### getIs3D() {#getis3d}

Returns a value indicating whether the file is 3D model

```java
public boolean getIs3D()
```

**Returns:** a value indicating whether the file is 3D model.

### getKeyPointSnapDivisor() {#getkeypointsnapdivisor}

Returns key point snap divisor

```java
public short getKeyPointSnapDivisor()
```

**Returns:** key point snap divisor.

### getKeyPointSnapFlag() {#getkeypointsnapflag}

Returns key point snap flag

```java
public short getKeyPointSnapFlag()
```

**Returns:** key point snap flag.

### getOriginPoint() {#getoriginpoint}

Returns global origin point

```java
public DgnPoint getOriginPoint()
```

**Returns:** global origin point.

### getScale() {#getscale}

Returns global scale factor

```java
public double getScale()
```

**Returns:** global scale factor.

### getSubUnitType() {#getsubunittype}

Returns sub-unit type of design file

```java
public UnitType getSubUnitType()
```

**Returns:** sub-unit type of design file.

### getUnitType() {#getunittype}

Returns unit type of design file

```java
public UnitType getUnitType()
```

**Returns:** unit type of design file.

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

* class [DgnElementBase](../dgnelementbase/)
* namespace [com.aspose.cad.fileformats.dgn.dgnelements](../../com.aspose.cad.fileformats.dgn.dgnelements/)
* assembly [Aspose.CAD](../../)

