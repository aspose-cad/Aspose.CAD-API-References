---
title: "CadEntityBase Class"
linktitle: "CadEntityBase"
articleTitle: "CadEntityBase"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.cad.cadobjects.CadEntityBase class. The Cad base entity object."
type: docs
weight: 600
url: "/java/com.aspose.cad.fileformats.cad.cadobjects/cadentitybase/"
keywords: "CadEntityBase, com.aspose.cad.fileformats.cad.cadobjects, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## CadEntityBase class

The Cad base entity object.

```java
public abstract class CadEntityBase extends CadOwnedObjectBase implements IDrawingEntity, IMeasurableEntity
```

## Constructors

| Name | Description |
| --- | --- |
| [CadEntityBase](#constructor)() | Initializes a new instance of the `CadEntityBase` class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getAnnotationScales](#getannotationscales)() | Returns the distinct annotation scales bound to this entity. |
| [getApplicationCodesContainer](../../com.aspose.cad.fileformats.cad.cadobjects/cadobjectbase/#getapplicationcodescontainer)() | Returns the application defined codes container. |
| [getArea](#getarea)() | Returns the area of the entity. |
| [getAssocViewPortHandle](#getassocviewporthandle)() | Returns of the associated view port handle. |
| [getAttribute102Values](../../com.aspose.cad.fileformats.cad.cadobjects/cadobjectbase/#getattribute102values)() | Returns the attribute102 values. |
| [getAttributes](../../com.aspose.cad.fileformats.cad.cadobjects/cadobjectbase/#getattributes)() | Returns the attributes. |
| [getBounds](#getbounds)() | Minimal and maximal points of entity. Filled after GetBounds is called for CadImage. |
| [getChildObjects](#getchildobjects)() | Returns the child entities that make up the current entity. |
| [getChilds](#getchilds)() | Gets the collection of a nested entities. |
| [getClass](#getclass)() |  |
| [getColorHandle](#getcolorhandle)() | Returns the color handle. |
| [getColorId](#getcolorid)() | Returns the color id (ACI color) of the entity. |
| [getColorName](#getcolorname)() | Returns the name of the color. |
| [getColorValue](#getcolorvalue)() | Returns the true color value (RGB) of the entity. |
| [getEmbeddedObjectsContainer](../../com.aspose.cad.fileformats.cad.cadobjects/cadobjectbase/#getembeddedobjectscontainer)() | Returns the embedded objects container. |
| [getEntmode](#getentmode)() | Returns the entity mode. |
| [getGroupHandle](#getgrouphandle)() | The group handle. |
| [getHardOwner](../../com.aspose.cad.fileformats.cad.cadobjects/cadownedobjectbase/#gethardowner)() | Returns the hard owner. |
| [getHyperlink](#gethyperlink)() | Returns a hyperlink to an entity and displays the hyperlink name or description (if one is specified). |
| [getId](#getid)() | Returns the identifier. |
| [getLType](#getltype)() | Returns a value the current linetype of the entity. |
| [getLayerName](#getlayername)() | Returns the name of the layer the entity belongs to. |
| [getLayoutTabName](#getlayouttabname)() | Returns the name of the layout tab. |
| [getLength](#getlength)() | Returns the length of the entity. |
| [getLineScale](#getlinescale)() | Returns the linetype scale factor of the entity. |
| [getLineTypeName](#getlinetypename)() | Returns the name of the line type based on the `LType` value. |
| [getLineWeight](#getlineweight)() | Returns the line weight for the entity. |
| [getMaterial](#getmaterial)() | Returns the material. |
| [getNumreactors](../../com.aspose.cad.fileformats.cad.cadobjects/cadownedobjectbase/#getnumreactors)() | The Numreactors. |
| [getObjectHandle](../../com.aspose.cad.fileformats.cad.cadobjects/cadobjectbase/#getobjecthandle)() | Returns the object handle. |
| [getPlotStyle](#getplotstyle)() | Returns the plot style. Returns the plot style handle. |
| [getPlotStyleFlag](#getplotstyleflag)() | Returns a value the current plot style of the entity. |
| [getProxyBytesCount](#getproxybytescount)() | Returns the proxy bytes count. |
| [getProxyData](#getproxydata)() | Returns the proxy data. |
| [getReactors](../../com.aspose.cad.fileformats.cad.cadobjects/cadownedobjectbase/#getreactors)() | Get or sets the reactors handle. |
| [getShadowMode](#getshadowmode)() | Returns the shadow mode. |
| [getSoftOwner](../../com.aspose.cad.fileformats.cad.cadobjects/cadownedobjectbase/#getsoftowner)() | Returns the soft owner. |
| [getSpaceMode](#getspacemode)() | Returns a value indicating which space the entity belongs to. |
| [getStorageFlag](#getstorageflag)() | Returns a value indicating that this entity has associated binary data in the data store. |
| [getTransparency](#gettransparency)() | Returns the transparency value for the entity. |
| [getTypeName](#gettypename)() | Returns the name of the type. |
| [getUID](../../com.aspose.cad.fileformats.cad.cadobjects/cadobjectbase/#getuid)() | Identifier to use if object handle doesn't work. Done as method not to disturb FileComparer's property comparer |
| [getVisible](#getvisible)() | Gets or sets a value indicating whether this `CadEntityBase` is visible. |
| [getXDirMissingFlag](#getxdirmissingflag)() | Returns a value indicating that no XDictionary handle is stored for this entity. |
| [getXdataContainer](../../com.aspose.cad.fileformats.cad.cadobjects/cadobjectbase/#getxdatacontainer)() | Returns the xdata container. |
| [hashCode](#hashcode)() |  |
| [isAssocViewPortHandleSet](#isassocviewporthandleset)() | Returns a value indicating whether associated view port handle is set. |
| [isByLayer](#isbylayer)() | Returns a value indicating that the entity has linetype set by layer. |
| [isNoLinks](#isnolinks)() | Returns a value indicating that the entity has no links. |
| [isSoftOwnerSet](../../com.aspose.cad.fileformats.cad.cadobjects/cadownedobjectbase/#issoftownerset)() | Returns a value indicating whether soft owner is set. |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [setApplicationCodesContainer](../../com.aspose.cad.fileformats.cad.cadobjects/cadobjectbase/#setapplicationcodescontainer)(CadApplicationCodesContainer) | Sets the application defined codes container. |
| [setAttribute102Values](../../com.aspose.cad.fileformats.cad.cadobjects/cadobjectbase/#setattribute102values)(List&lt;CadCodeValue&gt;) | Sets the attribute102 values. |
| [setAttributes](../../com.aspose.cad.fileformats.cad.cadobjects/cadobjectbase/#setattributes)(List&lt;CadObjectAttribute&gt;) | Sets the attributes. |
| [setBounds](#setbounds)(List&lt;Cad3DPoint&gt;) | Minimal and maximal points of entity. Filled after GetBounds is called for CadImage. |
| [setByLayer](#setbylayer)(boolean) | Sets a value indicating that the entity has linetype set by layer. |
| [setChildObjects](#setchildobjects)(List&lt;CadEntityBase&gt;) | Sets the child entities that make up the current entity. |
| [setColorHandle](#setcolorhandle)(String) | Sets the color handle. |
| [setColorId](#setcolorid)(short) | Sets the color id (ACI color) of the entity. |
| [setColorName](#setcolorname)(String) | Sets the name of the color. |
| [setColorValue](#setcolorvalue)(Integer) | Sets the true color value (RGB) of the entity. |
| [setEmbeddedObjectsContainer](../../com.aspose.cad.fileformats.cad.cadobjects/cadobjectbase/#setembeddedobjectscontainer)(CadEmbeddedObjectContainer) | Sets the embedded objects container. |
| [setEntmode](#setentmode)(byte) | Sets the entity mode |
| [setGroupHandle](#setgrouphandle)(String) | The group handle |
| [setHardOwner](../../com.aspose.cad.fileformats.cad.cadobjects/cadownedobjectbase/#sethardowner)(String) | Sets the hard owner. |
| [setHyperlink](#sethyperlink)(String) | Sets a hyperlink to an entity and displays the hyperlink name or description (if one is specified). |
| [setId](#setid)(String) | Sets the identifier. |
| [setLType](#setltype)(byte) | Sets a value the current linetype of the entity. |
| [setLayerName](#setlayername)(String) | Sets the name of the layer the entity belongs to. |
| [setLayoutTabName](#setlayouttabname)(String) | Sets the name of the layout tab. |
| [setLineScale](#setlinescale)(double) | Sets the linetype scale factor of the entity. |
| [setLineTypeName](#setlinetypename)(String) | Sets the name of the line type based on the `LType` value. |
| [setLineWeight](#setlineweight)(short) | Sets the line weight for the entity. |
| [setMaterial](#setmaterial)(String) | Sets the material. |
| [setNoLinks](#setnolinks)(boolean) | Sets a value indicating that the entity has no links. |
| [setNumreactors](../../com.aspose.cad.fileformats.cad.cadobjects/cadownedobjectbase/#setnumreactors)(int) | The Numreactors |
| [setObjectHandle](../../com.aspose.cad.fileformats.cad.cadobjects/cadobjectbase/#setobjecthandle)(String) | Sets the object handle. |
| [setPlotStyle](#setplotstyle)(String) | Sets the plot style. Sets the plot style handle. |
| [setPlotStyleFlag](#setplotstyleflag)(byte) | Sets a value the current plot style of the entity |
| [setProxyBytesCount](#setproxybytescount)(Integer) | Sets the proxy bytes count. |
| [setProxyData](#setproxydata)(byte[]) | Sets the proxy data. |
| [setReactors](../../com.aspose.cad.fileformats.cad.cadobjects/cadownedobjectbase/#setreactors)(List&lt;String&gt;) | Get or sets the reactors handle |
| [setShadowMode](#setshadowmode)(CadShadowMode) | Sets the shadow mode. |
| [setSoftOwner](../../com.aspose.cad.fileformats.cad.cadobjects/cadownedobjectbase/#setsoftowner)(String) | Sets the soft owner. |
| [setSpaceMode](#setspacemode)(CadEntitySpaceMode) | Sets a value indicating which space the entity belongs to. |
| [setStorageFlag](#setstorageflag)(boolean) | Sets a value indicating that this entity has associated binary data in the data store. |
| [setTransparency](#settransparency)(Integer) | Sets the transparency value for the entity. |
| [setUID](../../com.aspose.cad.fileformats.cad.cadobjects/cadobjectbase/#setuid)(String) | Sets |
| [setVisible](#setvisible)(short) | Sets a value indicating whether this `CadEntityBase` is visible. |
| [setXDirMissingFlag](#setxdirmissingflag)(boolean) | Sets a value indicating that no XDictionary handle is stored for this entity. |
| [setXdataContainer](../../com.aspose.cad.fileformats.cad.cadobjects/cadobjectbase/#setxdatacontainer)(CadXdataContainer) | Sets the xdata container. |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### CadEntityBase() {#constructor}

Initializes a new instance of the [`CadEntityBase`](../cadentitybase/) class.

### equals(Object) {#equals}

```java
public boolean equals(Object arg0)
```

| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | Object |  |

**Returns:** boolean

### getAnnotationScales() {#getannotationscales}

Returns the distinct annotation scales bound to this entity.

```java
public final CadScale[] getAnnotationScales()
```

**Returns:** the resolved annotation scales, or an empty array when the entity is not annotative.

### getArea() {#getarea}

Returns the area of the entity.

```java
public final double getArea()
```

**Returns:** the area of the entity.

### getAssocViewPortHandle() {#getassocviewporthandle}

Returns of the associated view port handle.

```java
public final String getAssocViewPortHandle()
```

**Returns:** The the associated view port handle value.

### getBounds() {#getbounds}

Minimal and maximal points of entity. Filled after GetBounds is called for CadImage.

```java
public final List<Cad3DPoint> getBounds()
```

**Returns:** minimal and maximal points of entity. Filled after GetBounds is called for CadImage.

### getChildObjects() {#getchildobjects}

Returns the child entities that make up the current entity.

This collection is set if this entity is complex, such as `INSERT`, `POLYLINE`, etc.

```java
public final List<CadEntityBase> getChildObjects()
```

**Returns:** the child entities that make up the current entity.

### getChilds() {#getchilds}

Gets the collection of a nested entities.

```java
public final List<IDrawingEntity> getChilds()
```

**Returns:** [List](https://docs.oracle.com/javase/8/docs/api/java/util/List.html)<[IDrawingEntity](../../com.aspose.cad/idrawingentity/)>

### getClass() {#getclass}

```java
public final Class getClass()
```

**Returns:** Class

### getColorHandle() {#getcolorhandle}

Returns the color handle.

```java
public final String getColorHandle()
```

**Returns:** the color handle.

### getColorId() {#getcolorid}

Returns the color id (ACI color) of the entity.

```java
public final short getColorId()
```

**Returns:** An `int` value representing the entity ACI color value.

### getColorName() {#getcolorname}

Returns the name of the color.

Presented if a color from the Color Books has been selected for the entity.

```java
public final String getColorName()
```

**Returns:** The name of the color.

### getColorValue() {#getcolorvalue}

Returns the true color value (RGB) of the entity.

```java
public final Integer getColorValue()
```

**Returns:** An `int` value representing the entity RGB color value.

### getEntmode() {#getentmode}

Returns the entity mode.

```java
public final byte getEntmode()
```

**Returns:** The entity mode.

### getGroupHandle() {#getgrouphandle}

The group handle.

```java
public final String getGroupHandle()
```

**Returns:** the group handle.

### getHyperlink() {#gethyperlink}

Returns a hyperlink to an entity and displays the hyperlink name or description (if one is specified).

```java
public final String getHyperlink()
```

**Returns:** The hyperlink name or description (if one is specified).

### getId() {#getid}

Returns the identifier.

```java
public String getId()
```

**Returns:** The identifier.

### getLType() {#getltype}

Returns a value the current linetype of the entity.

This property is always 0 for versions earlier than `AC1015`.

```java
public final byte getLType()
```

**Returns:** 0 - ByLayer, 1 - ByBlock, 2 - Continuous, 3 - Set based on an `LTYPE` object.

### getLayerName() {#getlayername}

Returns the name of the layer the entity belongs to.

```java
public final String getLayerName()
```

**Returns:** The name of the layer.

### getLayoutTabName() {#getlayouttabname}

Returns the name of the layout tab.

```java
public final String getLayoutTabName()
```

**Returns:** The name of the layout tab.

### getLength() {#getlength}

Returns the length of the entity.

```java
public final double getLength()
```

**Returns:** the length of the entity.

### getLineScale() {#getlinescale}

Returns the linetype scale factor of the entity.

```java
public final double getLineScale()
```

**Returns:** The linetype scale factor.

### getLineTypeName() {#getlinetypename}

Returns the name of the line type based on the `LType` value.

```java
public final String getLineTypeName()
```

**Returns:** The name of the line type.

### getLineWeight() {#getlineweight}

Returns the line weight for the entity.

This property is always 0 for versions earlier than `AC1015`.

```java
public final short getLineWeight()
```

**Returns:** The line weight.

### getMaterial() {#getmaterial}

Returns the material.

```java
public final String getMaterial()
```

**Returns:** The material.

### getPlotStyle() {#getplotstyle}

Returns the plot style. Returns the plot style handle.

Present if the value of `PlotStyleFlag` is 3.

```java
public final String getPlotStyle()
```

**Returns:** The plot style handle.

### getPlotStyleFlag() {#getplotstyleflag}

Returns a value the current plot style of the entity.

This property is always 0 for versions earlier than `AC1015`.

```java
public final byte getPlotStyleFlag()
```

**Returns:** 0 - ByLayer, 1 - ByBlock, 3 - Set based on a `PLACEHOLDER` object.

### getProxyBytesCount() {#getproxybytescount}

Returns the proxy bytes count.

Equals null if this entity is not a Proxy Entity.

```java
public final Integer getProxyBytesCount()
```

**Returns:** The proxy bytes count in `ProxyData`.

### getProxyData() {#getproxydata}

Returns the proxy data.

This array is empty if this entity is not a Proxy Entity.

```java
public final byte[] getProxyData()
```

**Returns:** The proxy data.

### getShadowMode() {#getshadowmode}

Returns the shadow mode.

```java
public final CadShadowMode getShadowMode()
```

**Returns:** The shadow mode.

### getSpaceMode() {#getspacemode}

Returns a value indicating which space the entity belongs to.

```java
public final CadEntitySpaceMode getSpaceMode()
```

**Returns:** The [`CadEntitySpaceMode`](../../com.aspose.cad.fileformats.cad.cadconsts/cadentityspacemode/) value.

| Exception | Condition |
| --- | --- |
| [CadException](../../com.aspose.cad.cadexceptions.imageformats/cadexception/) | Space mode is not valid |

### getStorageFlag() {#getstorageflag}

Returns a value indicating that this entity has associated binary data in the data store.

This flag is always false for `AC1024` and earlier versions.

```java
public final boolean getStorageFlag()
```

**Returns:** if the entity has associated binary data.

### getTransparency() {#gettransparency}

Returns the transparency value for the entity.

```java
public final Integer getTransparency()
```

**Returns:** The transparency value.

### getTypeName() {#gettypename}

Returns the name of the type.

```java
public CadEntityTypeName getTypeName()
```

**Returns:** The name of the type.

### getVisible() {#getvisible}

Gets or sets a value indicating whether this [`CadEntityBase`](../cadentitybase/) is visible.

Value:
`true` if visible; otherwise, `false`.

```java
public short getVisible()
```

**Returns:** short

### getXDirMissingFlag() {#getxdirmissingflag}

Returns a value indicating that no XDictionary handle is stored for this entity.

This flag is always false for `AC1015` and earlier versions.

```java
public final boolean getXDirMissingFlag()
```

**Returns:** if the entity doesn't have an XDictionary handle.

### hashCode() {#hashcode}

```java
public int hashCode()
```

**Returns:** int

### isAssocViewPortHandleSet() {#isassocviewporthandleset}

Returns a value indicating whether associated view port handle is set.

```java
public final boolean isAssocViewPortHandleSet()
```

**Returns:** `true` if the associated viewport handle has a value; otherwise, `false`

### isByLayer() {#isbylayer}

Returns a value indicating that the entity has linetype set by layer.

This flag is always false, except for versions `AC1012` and `AC1014`.

```java
public final boolean isByLayer()
```

**Returns:** if the entity has a linetype set by layer.

### isNoLinks() {#isnolinks}

Returns a value indicating that the entity has no links.

For versions `AC1018` and later, this value is always true (links are not used).

```java
public final boolean isNoLinks()
```

**Returns:** if the entity has no links.

### notify() {#notify}

```java
public final void notify()
```

### notifyAll() {#notifyall}

```java
public final void notifyAll()
```

### setBounds(List&lt;Cad3DPoint&gt;) {#setbounds}

Minimal and maximal points of entity. Filled after GetBounds is called for CadImage.

```java
public final void setBounds(List<Cad3DPoint> value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | List<Cad3DPoint> | The value to set. |

### setByLayer(boolean) {#setbylayer}

Sets a value indicating that the entity has linetype set by layer.

if the entity has a linetype set by layer.

This flag is always false, except for versions [`CadAcadVersion.AC1012`](../../com.aspose.cad.fileformats.cad.cadconsts/cadacadversion/) and [`CadAcadVersion.AC1014`](../../com.aspose.cad.fileformats.cad.cadconsts/cadacadversion/).

```java
public final void setByLayer(boolean value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | boolean | a value indicating that the entity has linetype set by layer. if the entity has a linetype set by layer. This flag is always false, except for versions [`CadAcadVersion.AC1012`](../../com.aspose.cad.fileformats.cad.cadconsts/cadacadversion/) and [`CadAcadVersion.AC1014`](../../com.aspose.cad.fileformats.cad.cadconsts/cadacadversion/). |

### setChildObjects(List&lt;CadEntityBase&gt;) {#setchildobjects}

Sets the child entities that make up the current entity.

This collection is set if this entity is complex, such as `INSERT`, `POLYLINE`, etc.

```java
public final void setChildObjects(List<CadEntityBase> value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | List<CadEntityBase> | The value to set. |

### setColorHandle(String) {#setcolorhandle}

Sets the color handle.

```java
public final void setColorHandle(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | The value to set. |

### setColorId(short) {#setcolorid}

Sets the color id (ACI color) of the entity.

```java
public final void setColorId(short value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | short | An `int` value representing the entity ACI color value. |

### setColorName(String) {#setcolorname}

Sets the name of the color.

Presented if a color from the Color Books has been selected for the entity.

```java
public final void setColorName(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | The name of the color. |

### setColorValue(Integer) {#setcolorvalue}

Sets the true color value (RGB) of the entity.

```java
public final void setColorValue(Integer value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Integer | An `int` value representing the entity RGB color value. |

### setEntmode(byte) {#setentmode}

Sets the entity mode

```java
public final void setEntmode(byte value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | byte | The entity mode. |

### setGroupHandle(String) {#setgrouphandle}

The group handle

```java
public final void setGroupHandle(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | The value to set. |

### setHyperlink(String) {#sethyperlink}

Sets a hyperlink to an entity and displays the hyperlink name or description (if one is specified).

```java
public final void setHyperlink(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | The hyperlink name or description (if one is specified). |

### setId(String) {#setid}

Sets the identifier.

```java
public void setId(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | The identifier. |

### setLType(byte) {#setltype}

Sets a value the current linetype of the entity.

This property is always 0 for versions earlier than `AC1015`.

```java
public final void setLType(byte value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | byte | 0 - ByLayer, 1 - ByBlock, 2 - Continuous, 3 - Set based on an `LTYPE` object |

### setLayerName(String) {#setlayername}

Sets the name of the layer the entity belongs to.

```java
public final void setLayerName(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | The name of the layer. |

### setLayoutTabName(String) {#setlayouttabname}

Sets the name of the layout tab.

```java
public final void setLayoutTabName(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | The name of the layout tab. |

### setLineScale(double) {#setlinescale}

Sets the linetype scale factor of the entity.

```java
public final void setLineScale(double value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | double | The linetype scale factor. |

### setLineTypeName(String) {#setlinetypename}

Sets the name of the line type based on the `LType` value.

```java
public final void setLineTypeName(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | The name of the line type. |

### setLineWeight(short) {#setlineweight}

Sets the line weight for the entity.

This property is always 0 for versions earlier than `AC1015`.

```java
public final void setLineWeight(short value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | short | The line weight. |

### setMaterial(String) {#setmaterial}

Sets the material.

```java
public final void setMaterial(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | The material. |

### setNoLinks(boolean) {#setnolinks}

Sets a value indicating that the entity has no links.

if the entity has no links.

For versions [`CadAcadVersion.AC1018`](../../com.aspose.cad.fileformats.cad.cadconsts/cadacadversion/) and later, this value is always true (links are not used).

```java
public final void setNoLinks(boolean value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | boolean | a value indicating that the entity has no links. if the entity has no links. For versions [`CadAcadVersion.AC1018`](../../com.aspose.cad.fileformats.cad.cadconsts/cadacadversion/) and later, this value is always true (links are not used). |

### setPlotStyle(String) {#setplotstyle}

Sets the plot style. Sets the plot style handle.

Present if the value of `PlotStyleFlag` is 3.

```java
public final void setPlotStyle(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | The plot style handle. |

### setPlotStyleFlag(byte) {#setplotstyleflag}

Sets a value the current plot style of the entity

This property is always 0 for versions earlier than `AC1015`.

```java
public final void setPlotStyleFlag(byte value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | byte | 0 - ByLayer, 1 - ByBlock, 3 - Set based on a `PLACEHOLDER` object |

### setProxyBytesCount(Integer) {#setproxybytescount}

Sets the proxy bytes count.

Equals null if this entity is not a Proxy Entity.

```java
public final void setProxyBytesCount(Integer value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Integer | The proxy bytes count in `ProxyData`. |

### setProxyData(byte[]) {#setproxydata}

Sets the proxy data.

This array is empty if this entity is not a Proxy Entity

```java
public final void setProxyData(byte[] value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | byte[] | The proxy data. |

### setShadowMode(CadShadowMode) {#setshadowmode}

Sets the shadow mode.

```java
public final void setShadowMode(CadShadowMode value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | CadShadowMode | The shadow mode. |

### setSpaceMode(CadEntitySpaceMode) {#setspacemode}

Sets a value indicating which space the entity belongs to.

```java
public final void setSpaceMode(CadEntitySpaceMode value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | CadEntitySpaceMode | The [`CadEntitySpaceMode`](../../com.aspose.cad.fileformats.cad.cadconsts/cadentityspacemode/) value. |

| Exception | Condition |
| --- | --- |
| [CadException](../../com.aspose.cad.cadexceptions.imageformats/cadexception/) | Space mode is not valid |

### setStorageFlag(boolean) {#setstorageflag}

Sets a value indicating that this entity has associated binary data in the data store.

This flag is always false for `AC1024` and earlier versions.

```java
public final void setStorageFlag(boolean value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | boolean | if the entity has associated binary data. |

### setTransparency(Integer) {#settransparency}

Sets the transparency value for the entity.

```java
public final void setTransparency(Integer value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Integer | The transparency value. |

### setVisible(short) {#setvisible}

Sets a value indicating whether this [`CadEntityBase`](../cadentitybase/) is visible.

```java
public void setVisible(short value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | short | `true` if visible; otherwise, `false`. |

### setXDirMissingFlag(boolean) {#setxdirmissingflag}

Sets a value indicating that no XDictionary handle is stored for this entity.

This flag is always false for `AC1015` and earlier versions.

```java
public final void setXDirMissingFlag(boolean value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | boolean | if the entity doesn't have an XDictionary handle. |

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

* class [CadOwnedObjectBase](../cadownedobjectbase/)
* interface [IDrawingEntity](../../com.aspose.cad/idrawingentity/)
* interface [IMeasurableEntity](../../com.aspose.cad.measurement/imeasurableentity/)
* namespace [com.aspose.cad.fileformats.cad.cadobjects](../../com.aspose.cad.fileformats.cad.cadobjects/)
* assembly [Aspose.CAD](../../)

