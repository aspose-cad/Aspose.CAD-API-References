---
title: "CadBlockEntity Class"
linktitle: "CadBlockEntity"
articleTitle: "CadBlockEntity"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.cad.cadobjects.CadBlockEntity class. The Cad block entity."
type: docs
weight: 350
url: "/java/com.aspose.cad.fileformats.cad.cadobjects/cadblockentity/"
keywords: "CadBlockEntity, com.aspose.cad.fileformats.cad.cadobjects, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## CadBlockEntity class

The Cad block entity.

```java
public class CadBlockEntity
```

## Constructors

| Name | Description |
| --- | --- |
| [CadBlockEntity](#constructor)() | Initializes a new instance of the `CadBlockEntity` class. |

## Methods

| Name | Description |
| --- | --- |
| [addEntity](#addentity)(CadEntityBase) | Adds the entity. |
| [equals](#equals)(Object) |  |
| [getAttDefs](#getattdefs)() | Returns the attribute definitions |
| [getAttribute6](#getattribute6)() | Returns the attribute6. |
| [getAttribute71](#getattribute71)() | Returns the attribute 71. |
| [getBasePoint](#getbasepoint)() | Returns the base point. |
| [getBlockAttribute370](#getblockattribute370)() | Returns the block attribute 370. |
| [getBlockAttribute420](#getblockattribute420)() | Returns the block attribute 420. |
| [getBlockAttribute48](#getblockattribute48)() | Returns the block attribute48. |
| [getBlockAttribute62](#getblockattribute62)() | Returns the block attribute 62. |
| [getBlockHandle](#getblockhandle)() | Returns the handle. |
| [getBlockModelSegregated](#getblockmodelsegregated)() | Returns a value indicating whether [model segregated]. |
| [getCadBlockNameEntity](#getcadblocknameentity)() | Associated block name entity. |
| [getCadBlockTableObject](#getcadblocktableobject)() | Associated block table object. |
| [getCadEndBlockNameEntity](#getcadendblocknameentity)() | Associated end block name entity. |
| [getClass](#getclass)() |  |
| [getDescription](#getdescription)() | Returns the description. |
| [getEndBlockAttribute370](#getendblockattribute370)() | Returns the end block attribute 370. |
| [getEndBlockAttribute420](#getendblockattribute420)() | Returns the block attribute 420. |
| [getEndBlockAttribute48](#getendblockattribute48)() | Returns the end block attribute 48. |
| [getEndBlockAttribute6](#getendblockattribute6)() | Returns the end block attribute 6. |
| [getEndBlockAttribute62](#getendblockattribute62)() | Returns the end block attribute 62. |
| [getEndBlockHandle](#getendblockhandle)() | Returns the handle2. |
| [getEndBlockLayerName](#getendblocklayername)() | Returns the end name of the block layer. |
| [getEndBlockModelSegregated](#getendblockmodelsegregated)() | Returns a value indicating whether [end block model segregated]. |
| [getEntities](#getentities)() | Returns the entities. |
| [getFlags](#getflags)() | Returns the flags. |
| [getLayerName](#getlayername)() | Returns the layer. |
| [getName](#getname)() | Returns the name. |
| [getOriginalBlockName](#getoriginalblockname)() | Name of the original dynamic block, or real block name if it's not originated from dynamic block |
| [getSoftOwner](#getsoftowner)() | Returns the soft owner. |
| [getXRefPathName](#getxrefpathname)() | Returns the XRef path. |
| [getXdataContainer](#getxdatacontainer)() | Returns the xdata container. |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [setAttribute6](#setattribute6)(String) | Sets the attribute6. |
| [setAttribute71](#setattribute71)(Short) | Sets the attribute 71. |
| [setBasePoint](#setbasepoint)(Cad3DPoint) | Sets the base point. |
| [setBlockAttribute370](#setblockattribute370)(Short) | Sets the block attribute 370. |
| [setBlockAttribute420](#setblockattribute420)(Integer) | Sets the block attribute 420. |
| [setBlockAttribute48](#setblockattribute48)(Double) | Sets the block attribute48. |
| [setBlockAttribute62](#setblockattribute62)(Short) | Sets the block attribute 62. |
| [setBlockHandle](#setblockhandle)(String) | Sets the handle. |
| [setBlockModelSegregated](#setblockmodelsegregated)(boolean) | Sets a value indicating whether [model segregated]. |
| [setCadBlockNameEntity](#setcadblocknameentity)(CadEntityBase) | Associated block name entity |
| [setCadBlockTableObject](#setcadblocktableobject)(CadBlockTableObject) | Associated block table object |
| [setCadEndBlockNameEntity](#setcadendblocknameentity)(CadEntityBase) | Associated end block name entity. |
| [setDescription](#setdescription)(String) | Sets the description. |
| [setEndBlockAttribute370](#setendblockattribute370)(Short) | Sets the end block attribute 370. |
| [setEndBlockAttribute420](#setendblockattribute420)(Integer) | Sets the block attribute 420. |
| [setEndBlockAttribute48](#setendblockattribute48)(Double) | Sets the end block attribute 48. |
| [setEndBlockAttribute6](#setendblockattribute6)(String) | Sets the end block attribute 6. |
| [setEndBlockAttribute62](#setendblockattribute62)(Short) | Sets the end block attribute 62. |
| [setEndBlockHandle](#setendblockhandle)(String) | Sets the handle2. |
| [setEndBlockLayerName](#setendblocklayername)(String) | Sets the end name of the block layer. |
| [setEndBlockModelSegregated](#setendblockmodelsegregated)(boolean) | Sets a value indicating whether [end block model segregated]. |
| [setEntities](#setentities)(List&lt;CadEntityBase&gt;) | Sets the entities. |
| [setFlags](#setflags)(short) | Sets the flags. |
| [setLayerName](#setlayername)(String) | Sets the layer. |
| [setName](#setname)(String) | Sets the name. |
| [setSoftOwner](#setsoftowner)(String) | Sets the soft owner. |
| [setXRefPathName](#setxrefpathname)(String) | Sets the XRef path. |
| [setXdataContainer](#setxdatacontainer)(CadXdataContainer) | Sets the xdata container. |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### CadBlockEntity() {#constructor}

Initializes a new instance of the [`CadBlockEntity`](../cadblockentity/) class.

### addEntity(CadEntityBase) {#addentity}

Adds the entity.

```java
public final void addEntity(CadEntityBase entityObject)
```

| Parameter | Type | Description |
| --- | --- | --- |
| entityObject | CadEntityBase | The entity object. |

### equals(Object) {#equals}

```java
public boolean equals(Object arg0)
```

| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | Object |  |

**Returns:** boolean

### getAttDefs() {#getattdefs}

Returns the attribute definitions

```java
public final com.aspose.ms.System.Collections.Generic.Dictionary<String,CadAttDef> getAttDefs()
```

**Returns:** the attribute definitions.

### getAttribute6() {#getattribute6}

Returns the attribute6.

```java
public final String getAttribute6()
```

**Returns:** The attribute6.

### getAttribute71() {#getattribute71}

Returns the attribute 71.

```java
public final Short getAttribute71()
```

**Returns:** The attribute 71.

### getBasePoint() {#getbasepoint}

Returns the base point.

```java
public final Cad3DPoint getBasePoint()
```

**Returns:** the base point.

### getBlockAttribute370() {#getblockattribute370}

Returns the block attribute 370.

```java
public final Short getBlockAttribute370()
```

**Returns:** The block attribute 370.

### getBlockAttribute420() {#getblockattribute420}

Returns the block attribute 420.

```java
public final Integer getBlockAttribute420()
```

**Returns:** The block attribute 420.

### getBlockAttribute48() {#getblockattribute48}

Returns the block attribute48.

```java
public final Double getBlockAttribute48()
```

**Returns:** The block attribute48.

### getBlockAttribute62() {#getblockattribute62}

Returns the block attribute 62.

```java
public final Short getBlockAttribute62()
```

**Returns:** The block attribute 62.

### getBlockHandle() {#getblockhandle}

Returns the handle.

```java
public final String getBlockHandle()
```

**Returns:** the handle.

### getBlockModelSegregated() {#getblockmodelsegregated}

Returns a value indicating whether [model segregated].

```java
public final boolean getBlockModelSegregated()
```

**Returns:** `true` if [model segregated]; otherwise, `false`.

### getCadBlockNameEntity() {#getcadblocknameentity}

Associated block name entity.

```java
public final CadEntityBase getCadBlockNameEntity()
```

**Returns:** associated block name entity.

### getCadBlockTableObject() {#getcadblocktableobject}

Associated block table object.

```java
public final CadBlockTableObject getCadBlockTableObject()
```

**Returns:** associated block table object.

### getCadEndBlockNameEntity() {#getcadendblocknameentity}

Associated end block name entity.

```java
public final CadEntityBase getCadEndBlockNameEntity()
```

**Returns:** associated end block name entity.

### getClass() {#getclass}

```java
public final Class getClass()
```

**Returns:** Class

### getDescription() {#getdescription}

Returns the description.

```java
public final String getDescription()
```

**Returns:** The description.

### getEndBlockAttribute370() {#getendblockattribute370}

Returns the end block attribute 370.

```java
public final Short getEndBlockAttribute370()
```

**Returns:** The end block attribute 370.

### getEndBlockAttribute420() {#getendblockattribute420}

Returns the block attribute 420.

```java
public final Integer getEndBlockAttribute420()
```

**Returns:** The block attribute 420.

### getEndBlockAttribute48() {#getendblockattribute48}

Returns the end block attribute 48.

```java
public final Double getEndBlockAttribute48()
```

**Returns:** The end block attribute 48.

### getEndBlockAttribute6() {#getendblockattribute6}

Returns the end block attribute 6.

```java
public final String getEndBlockAttribute6()
```

**Returns:** The end block attribute 6.

### getEndBlockAttribute62() {#getendblockattribute62}

Returns the end block attribute 62.

```java
public final Short getEndBlockAttribute62()
```

**Returns:** The end block attribute 62.

### getEndBlockHandle() {#getendblockhandle}

Returns the handle2.

```java
public final String getEndBlockHandle()
```

**Returns:** The handle2.

### getEndBlockLayerName() {#getendblocklayername}

Returns the end name of the block layer.

```java
public final String getEndBlockLayerName()
```

**Returns:** The end name of the block layer.

### getEndBlockModelSegregated() {#getendblockmodelsegregated}

Returns a value indicating whether [end block model segregated].

```java
public final boolean getEndBlockModelSegregated()
```

**Returns:** `true` if [end block model segregated]; otherwise, `false`.

### getEntities() {#getentities}

Returns the entities.

```java
public final List<CadEntityBase> getEntities()
```

**Returns:** the entities.

### getFlags() {#getflags}

Returns the flags.

```java
public final short getFlags()
```

**Returns:** the flags.

### getLayerName() {#getlayername}

Returns the layer.

```java
public final String getLayerName()
```

**Returns:** The layer.

### getName() {#getname}

Returns the name.

```java
public final String getName()
```

**Returns:** the name.

### getOriginalBlockName() {#getoriginalblockname}

Name of the original dynamic block, or real block name if it's not originated from dynamic block

```java
public final String getOriginalBlockName()
```

**Returns:** name of the original dynamic block, or real block name if it's not originated from dynamic block.

### getSoftOwner() {#getsoftowner}

Returns the soft owner.

```java
public final String getSoftOwner()
```

**Returns:** The soft owner (the same for Block and EndBlock)

### getXRefPathName() {#getxrefpathname}

Returns the XRef path.

```java
public final String getXRefPathName()
```

**Returns:** The XRef path.

### getXdataContainer() {#getxdatacontainer}

Returns the xdata container.

```java
public final CadXdataContainer getXdataContainer()
```

**Returns:** The xdata container.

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

### setAttribute6(String) {#setattribute6}

Sets the attribute6.

```java
public final void setAttribute6(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | The attribute6. |

### setAttribute71(Short) {#setattribute71}

Sets the attribute 71.

```java
public final void setAttribute71(Short value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Short | The attribute 71. |

### setBasePoint(Cad3DPoint) {#setbasepoint}

Sets the base point.

```java
public final void setBasePoint(Cad3DPoint value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Cad3DPoint | The value to set. |

### setBlockAttribute370(Short) {#setblockattribute370}

Sets the block attribute 370.

```java
public final void setBlockAttribute370(Short value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Short | The block attribute 370. |

### setBlockAttribute420(Integer) {#setblockattribute420}

Sets the block attribute 420.

```java
public final void setBlockAttribute420(Integer value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Integer | The block attribute 420. |

### setBlockAttribute48(Double) {#setblockattribute48}

Sets the block attribute48.

```java
public final void setBlockAttribute48(Double value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Double | The block attribute48. |

### setBlockAttribute62(Short) {#setblockattribute62}

Sets the block attribute 62.

```java
public final void setBlockAttribute62(Short value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Short | The block attribute 62. |

### setBlockHandle(String) {#setblockhandle}

Sets the handle.

```java
public final void setBlockHandle(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | The value to set. |

### setBlockModelSegregated(boolean) {#setblockmodelsegregated}

Sets a value indicating whether [model segregated].

```java
public final void setBlockModelSegregated(boolean value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | boolean | `true` if [model segregated]; otherwise, `false`. |

### setCadBlockNameEntity(CadEntityBase) {#setcadblocknameentity}

Associated block name entity

```java
public final void setCadBlockNameEntity(CadEntityBase value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | CadEntityBase | The value to set. |

### setCadBlockTableObject(CadBlockTableObject) {#setcadblocktableobject}

Associated block table object

```java
public final void setCadBlockTableObject(CadBlockTableObject value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | CadBlockTableObject | The value to set. |

### setCadEndBlockNameEntity(CadEntityBase) {#setcadendblocknameentity}

Associated end block name entity.

```java
public final void setCadEndBlockNameEntity(CadEntityBase value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | CadEntityBase | associated end block name entity. |

### setDescription(String) {#setdescription}

Sets the description.

```java
public final void setDescription(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | The description. |

### setEndBlockAttribute370(Short) {#setendblockattribute370}

Sets the end block attribute 370.

```java
public final void setEndBlockAttribute370(Short value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Short | The end block attribute 370. |

### setEndBlockAttribute420(Integer) {#setendblockattribute420}

Sets the block attribute 420.

```java
public final void setEndBlockAttribute420(Integer value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Integer | The block attribute 420. |

### setEndBlockAttribute48(Double) {#setendblockattribute48}

Sets the end block attribute 48.

```java
public final void setEndBlockAttribute48(Double value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Double | The end block attribute 48. |

### setEndBlockAttribute6(String) {#setendblockattribute6}

Sets the end block attribute 6.

```java
public final void setEndBlockAttribute6(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | The end block attribute 6. |

### setEndBlockAttribute62(Short) {#setendblockattribute62}

Sets the end block attribute 62.

```java
public final void setEndBlockAttribute62(Short value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Short | The end block attribute 62. |

### setEndBlockHandle(String) {#setendblockhandle}

Sets the handle2.

```java
public final void setEndBlockHandle(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | The handle2. |

### setEndBlockLayerName(String) {#setendblocklayername}

Sets the end name of the block layer.

```java
public final void setEndBlockLayerName(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | The end name of the block layer. |

### setEndBlockModelSegregated(boolean) {#setendblockmodelsegregated}

Sets a value indicating whether [end block model segregated].

```java
public final void setEndBlockModelSegregated(boolean value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | boolean | `true` if [end block model segregated]; otherwise, `false`. |

### setEntities(List&lt;CadEntityBase&gt;) {#setentities}

Sets the entities.

```java
public final void setEntities(List<CadEntityBase> value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | List<CadEntityBase> | The value to set. |

### setFlags(short) {#setflags}

Sets the flags.

```java
public final void setFlags(short value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | short | The value to set. |

### setLayerName(String) {#setlayername}

Sets the layer.

```java
public final void setLayerName(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | The layer. |

### setName(String) {#setname}

Sets the name.

```java
public final void setName(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | The value to set. |

### setSoftOwner(String) {#setsoftowner}

Sets the soft owner.

```java
public final void setSoftOwner(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | The soft owner (the same for Block and EndBlock) |

### setXRefPathName(String) {#setxrefpathname}

Sets the XRef path.

```java
public final void setXRefPathName(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | The XRef path. |

### setXdataContainer(CadXdataContainer) {#setxdatacontainer}

Sets the xdata container.

```java
public final void setXdataContainer(CadXdataContainer value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | CadXdataContainer | The xdata container. |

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

* namespace [com.aspose.cad.fileformats.cad.cadobjects](../../com.aspose.cad.fileformats.cad.cadobjects/)
* assembly [Aspose.CAD](../../)

