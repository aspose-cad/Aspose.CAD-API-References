---
title: "IfcDoorLiningProperties2X3 Class"
linktitle: "IfcDoorLiningProperties2X3"
articleTitle: "IfcDoorLiningProperties2X3"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.ifc.ifc2x3.entities.IfcDoorLiningProperties2X3 class. IfcDoorLiningProperties"
type: docs
weight: 1720
url: "/java/com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcdoorliningproperties2x3/"
keywords: "IfcDoorLiningProperties2X3, com.aspose.cad.fileformats.ifc.ifc2x3.entities, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## IfcDoorLiningProperties2X3 class

IfcDoorLiningProperties

```java
public class IfcDoorLiningProperties2X3 extends IfcPropertySetDefinition2X3
```

## Constructors

| Name | Description |
| --- | --- |
| [IfcDoorLiningProperties2X3](#constructor)() | Initializes a new instance of the IfcDoorLiningProperties2X3 class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getCasingDepth](#getcasingdepth)() |  |
| [getCasingThickness](#getcasingthickness)() |  |
| [getChilds](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getchilds)() | Gets the collection of a nested entities. |
| [getClass](#getclass)() |  |
| [getDefinesType](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcpropertysetdefinition2x3/#getdefinestype)() |  |
| [getDescription](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcroot2x3/#getdescription)() |  |
| [getEntityLabel](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getentitylabel)() | Returns the entity label. Each entity has its label, which is unique and represents it in the file |
| [getGlobalId](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcroot2x3/#getglobalid)() |  |
| [getId](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getid)() | Gets the unique identifier of an object inside a drawing. |
| [getLiningDepth](#getliningdepth)() |  |
| [getLiningOffset](#getliningoffset)() |  |
| [getLiningThickness](#getliningthickness)() |  |
| [getName](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcroot2x3/#getname)() |  |
| [getOwnerHistory](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcroot2x3/#getownerhistory)() |  |
| [getPropertyDefinitionOf](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcpropertysetdefinition2x3/#getpropertydefinitionof)() |  |
| [getShapeAspectStyle](#getshapeaspectstyle)() |  |
| [getThresholdDepth](#getthresholddepth)() |  |
| [getThresholdOffset](#getthresholdoffset)() |  |
| [getThresholdThickness](#getthresholdthickness)() |  |
| [getTransomOffset](#gettransomoffset)() |  |
| [getTransomThickness](#gettransomthickness)() |  |
| [hasAssociations](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcpropertydefinition2x3/#hasassociations)() |  |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| static [op_Equality](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#op_equality)(IfcEntityBase, IfcEntityBase) | Implements the operator ==. Used to compare two entities for equal |
| static [op_Inequality](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#op_inequality)(IfcEntityBase, IfcEntityBase) | Implements the operator !=. Used to compare two entities to does not equal |
| [setCasingDepth](#setcasingdepth)(IfcPositiveLengthMeasure2X3) |  |
| [setCasingThickness](#setcasingthickness)(IfcPositiveLengthMeasure2X3) |  |
| [setDescription](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcroot2x3/#setdescription)(IfcText2X3) |  |
| [setGlobalId](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcroot2x3/#setglobalid)(IfcGloballyUniqueId2X3) |  |
| [setLiningDepth](#setliningdepth)(IfcPositiveLengthMeasure2X3) |  |
| [setLiningOffset](#setliningoffset)(IfcLengthMeasure2X3) |  |
| [setLiningThickness](#setliningthickness)(IfcPositiveLengthMeasure2X3) |  |
| [setName](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcroot2x3/#setname)(IfcLabel2X3) |  |
| [setOwnerHistory](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcroot2x3/#setownerhistory)(IfcOwnerHistory2X3) |  |
| [setShapeAspectStyle](#setshapeaspectstyle)(IfcShapeAspect2X3) |  |
| [setThresholdDepth](#setthresholddepth)(IfcPositiveLengthMeasure2X3) |  |
| [setThresholdOffset](#setthresholdoffset)(IfcLengthMeasure2X3) |  |
| [setThresholdThickness](#setthresholdthickness)(IfcPositiveLengthMeasure2X3) |  |
| [setTransomOffset](#settransomoffset)(IfcLengthMeasure2X3) |  |
| [setTransomThickness](#settransomthickness)(IfcPositiveLengthMeasure2X3) |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### IfcDoorLiningProperties2X3() {#constructor}

Initializes a new instance of the IfcDoorLiningProperties2X3 class.

### equals(Object) {#equals}

```java
public boolean equals(Object arg0)
```

| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | Object |  |

**Returns:** boolean

### getCasingDepth() {#getcasingdepth}

```java
public final IfcPositiveLengthMeasure2X3 getCasingDepth()
```

**Returns:** [IfcPositiveLengthMeasure2X3](../../../com.aspose.cad.fileformats.ifc.ifc2x3.types/ifcpositivelengthmeasure2x3/)

### getCasingThickness() {#getcasingthickness}

```java
public final IfcPositiveLengthMeasure2X3 getCasingThickness()
```

**Returns:** [IfcPositiveLengthMeasure2X3](../../../com.aspose.cad.fileformats.ifc.ifc2x3.types/ifcpositivelengthmeasure2x3/)

### getClass() {#getclass}

```java
public final Class getClass()
```

**Returns:** Class

### getLiningDepth() {#getliningdepth}

```java
public final IfcPositiveLengthMeasure2X3 getLiningDepth()
```

**Returns:** [IfcPositiveLengthMeasure2X3](../../../com.aspose.cad.fileformats.ifc.ifc2x3.types/ifcpositivelengthmeasure2x3/)

### getLiningOffset() {#getliningoffset}

```java
public final IfcLengthMeasure2X3 getLiningOffset()
```

**Returns:** [IfcLengthMeasure2X3](../../../com.aspose.cad.fileformats.ifc.ifc2x3.types/ifclengthmeasure2x3/)

### getLiningThickness() {#getliningthickness}

```java
public final IfcPositiveLengthMeasure2X3 getLiningThickness()
```

**Returns:** [IfcPositiveLengthMeasure2X3](../../../com.aspose.cad.fileformats.ifc.ifc2x3.types/ifcpositivelengthmeasure2x3/)

### getShapeAspectStyle() {#getshapeaspectstyle}

```java
public final IfcShapeAspect2X3 getShapeAspectStyle()
```

**Returns:** [IfcShapeAspect2X3](../../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcshapeaspect2x3/)

### getThresholdDepth() {#getthresholddepth}

```java
public final IfcPositiveLengthMeasure2X3 getThresholdDepth()
```

**Returns:** [IfcPositiveLengthMeasure2X3](../../../com.aspose.cad.fileformats.ifc.ifc2x3.types/ifcpositivelengthmeasure2x3/)

### getThresholdOffset() {#getthresholdoffset}

```java
public final IfcLengthMeasure2X3 getThresholdOffset()
```

**Returns:** [IfcLengthMeasure2X3](../../../com.aspose.cad.fileformats.ifc.ifc2x3.types/ifclengthmeasure2x3/)

### getThresholdThickness() {#getthresholdthickness}

```java
public final IfcPositiveLengthMeasure2X3 getThresholdThickness()
```

**Returns:** [IfcPositiveLengthMeasure2X3](../../../com.aspose.cad.fileformats.ifc.ifc2x3.types/ifcpositivelengthmeasure2x3/)

### getTransomOffset() {#gettransomoffset}

```java
public final IfcLengthMeasure2X3 getTransomOffset()
```

**Returns:** [IfcLengthMeasure2X3](../../../com.aspose.cad.fileformats.ifc.ifc2x3.types/ifclengthmeasure2x3/)

### getTransomThickness() {#gettransomthickness}

```java
public final IfcPositiveLengthMeasure2X3 getTransomThickness()
```

**Returns:** [IfcPositiveLengthMeasure2X3](../../../com.aspose.cad.fileformats.ifc.ifc2x3.types/ifcpositivelengthmeasure2x3/)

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

### setCasingDepth(IfcPositiveLengthMeasure2X3) {#setcasingdepth}

```java
public final void setCasingDepth(IfcPositiveLengthMeasure2X3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcPositiveLengthMeasure2X3 |  |

### setCasingThickness(IfcPositiveLengthMeasure2X3) {#setcasingthickness}

```java
public final void setCasingThickness(IfcPositiveLengthMeasure2X3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcPositiveLengthMeasure2X3 |  |

### setLiningDepth(IfcPositiveLengthMeasure2X3) {#setliningdepth}

```java
public final void setLiningDepth(IfcPositiveLengthMeasure2X3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcPositiveLengthMeasure2X3 |  |

### setLiningOffset(IfcLengthMeasure2X3) {#setliningoffset}

```java
public final void setLiningOffset(IfcLengthMeasure2X3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcLengthMeasure2X3 |  |

### setLiningThickness(IfcPositiveLengthMeasure2X3) {#setliningthickness}

```java
public final void setLiningThickness(IfcPositiveLengthMeasure2X3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcPositiveLengthMeasure2X3 |  |

### setShapeAspectStyle(IfcShapeAspect2X3) {#setshapeaspectstyle}

```java
public final void setShapeAspectStyle(IfcShapeAspect2X3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcShapeAspect2X3 |  |

### setThresholdDepth(IfcPositiveLengthMeasure2X3) {#setthresholddepth}

```java
public final void setThresholdDepth(IfcPositiveLengthMeasure2X3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcPositiveLengthMeasure2X3 |  |

### setThresholdOffset(IfcLengthMeasure2X3) {#setthresholdoffset}

```java
public final void setThresholdOffset(IfcLengthMeasure2X3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcLengthMeasure2X3 |  |

### setThresholdThickness(IfcPositiveLengthMeasure2X3) {#setthresholdthickness}

```java
public final void setThresholdThickness(IfcPositiveLengthMeasure2X3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcPositiveLengthMeasure2X3 |  |

### setTransomOffset(IfcLengthMeasure2X3) {#settransomoffset}

```java
public final void setTransomOffset(IfcLengthMeasure2X3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcLengthMeasure2X3 |  |

### setTransomThickness(IfcPositiveLengthMeasure2X3) {#settransomthickness}

```java
public final void setTransomThickness(IfcPositiveLengthMeasure2X3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcPositiveLengthMeasure2X3 |  |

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

* class [IfcPropertySetDefinition2X3](../ifcpropertysetdefinition2x3/)
* namespace [com.aspose.cad.fileformats.ifc.ifc2x3.entities](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/)
* assembly [Aspose.CAD](../../)

