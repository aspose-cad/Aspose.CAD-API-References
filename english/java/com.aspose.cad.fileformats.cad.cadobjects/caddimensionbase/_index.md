---
title: "CadDimensionBase Class"
linktitle: "CadDimensionBase"
articleTitle: "CadDimensionBase"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.cad.cadobjects.CadDimensionBase class. The CadDimension class"
type: docs
weight: 520
url: "/java/com.aspose.cad.fileformats.cad.cadobjects/caddimensionbase/"
keywords: "CadDimensionBase, com.aspose.cad.fileformats.cad.cadobjects, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## CadDimensionBase class

The CadDimension class

```java
public class CadDimensionBase extends CadExtrudedEntityBase
```

## Constructors

| Name | Description |
| --- | --- |
| [CadDimensionBase](#constructor)() | Initializes a new instance of the `CadDimensionBase` class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getActualMeasurement](#getactualmeasurement)() | Returns the actual measurement. |
| [getAnnotationScales](../../com.aspose.cad.fileformats.cad.cadobjects/cadentitybase/#getannotationscales)() | Returns the distinct annotation scales bound to this entity. |
| [getApplicationCodesContainer](../../com.aspose.cad.fileformats.cad.cadobjects/cadobjectbase/#getapplicationcodescontainer)() | Returns the application defined codes container. |
| [getArea](../../com.aspose.cad.fileformats.cad.cadobjects/cadentitybase/#getarea)() | Returns the area of the entity. |
| [getArrowSize](#getarrowsize)() | Returns the size of the arrow. Evaluated by the size of solid (insert) entity that represents the arrow. The overall dimension scale factor is included. Setting of new size updates proper fields in the XData for dimension and changes the related solid (insert) objects. |
| [getAssocViewPortHandle](../../com.aspose.cad.fileformats.cad.cadobjects/cadentitybase/#getassocviewporthandle)() | Returns of the associated view port handle. |
| [getAttachmentType](#getattachmenttype)() | Returns the attachment type. |
| [getAttribute102Values](../../com.aspose.cad.fileformats.cad.cadobjects/cadobjectbase/#getattribute102values)() | Returns the attribute102 values. |
| [getAttributes](../../com.aspose.cad.fileformats.cad.cadobjects/cadobjectbase/#getattributes)() | Returns the attributes. |
| [getBlockName](#getblockname)() | Returns the block name. |
| [getBlockTranslationVector](#getblocktranslationvector)() | Returns the block translation vector. It was gotten from the old version CadDimensionBaseR12, because we have cases when block translation vector appears in new version CadDimensionBase |
| [getBounds](../../com.aspose.cad.fileformats.cad.cadobjects/cadentitybase/#getbounds)() | Minimal and maximal points of entity. Filled after GetBounds is called for CadImage. |
| [getChildObjects](../../com.aspose.cad.fileformats.cad.cadobjects/cadentitybase/#getchildobjects)() | Returns the child entities that make up the current entity. |
| [getChilds](../../com.aspose.cad.fileformats.cad.cadobjects/cadentitybase/#getchilds)() | Gets the collection of a nested entities. |
| [getClass](#getclass)() |  |
| [getColorHandle](../../com.aspose.cad.fileformats.cad.cadobjects/cadentitybase/#getcolorhandle)() | Returns the color handle. |
| [getColorId](../../com.aspose.cad.fileformats.cad.cadobjects/cadentitybase/#getcolorid)() | Returns the color id (ACI color) of the entity. |
| [getColorName](../../com.aspose.cad.fileformats.cad.cadobjects/cadentitybase/#getcolorname)() | Returns the name of the color. |
| [getColorValue](../../com.aspose.cad.fileformats.cad.cadobjects/cadentitybase/#getcolorvalue)() | Returns the true color value (RGB) of the entity. |
| [getDefinitionPoint](#getdefinitionpoint)() | Returns the definition point. |
| [getDimAssocHandle](#getdimassochandle)() | The Dim Assoc Handle. |
| [getDimensionTextLineSpacingFactor](#getdimensiontextlinespacingfactor)() | Returns the dimension text line spacing factor. |
| [getDimensionType](#getdimensiontype)() | Returns the dimension type. |
| [getEmbeddedObjectsContainer](../../com.aspose.cad.fileformats.cad.cadobjects/cadobjectbase/#getembeddedobjectscontainer)() | Returns the embedded objects container. |
| [getEntmode](../../com.aspose.cad.fileformats.cad.cadobjects/cadentitybase/#getentmode)() | Returns the entity mode. |
| [getExtrusionDirection](#getextrusiondirection)() | Returns the extrusion direction. |
| [getFlag1](#getflag1)() | The Flag1. |
| [getGroupHandle](../../com.aspose.cad.fileformats.cad.cadobjects/cadentitybase/#getgrouphandle)() | The group handle. |
| [getHardOwner](../../com.aspose.cad.fileformats.cad.cadobjects/cadownedobjectbase/#gethardowner)() | Returns the hard owner. |
| [getHorizontalDirection](#gethorizontaldirection)() | Returns the horizontal direction. |
| [getHyperlink](../../com.aspose.cad.fileformats.cad.cadobjects/cadentitybase/#gethyperlink)() | Returns a hyperlink to an entity and displays the hyperlink name or description (if one is specified). |
| [getId](../../com.aspose.cad.fileformats.cad.cadobjects/cadentitybase/#getid)() | Returns the identifier. |
| [getLType](../../com.aspose.cad.fileformats.cad.cadobjects/cadentitybase/#getltype)() | Returns a value the current linetype of the entity. |
| [getLayerName](../../com.aspose.cad.fileformats.cad.cadobjects/cadentitybase/#getlayername)() | Returns the name of the layer the entity belongs to. |
| [getLayoutTabName](../../com.aspose.cad.fileformats.cad.cadobjects/cadentitybase/#getlayouttabname)() | Returns the name of the layout tab. |
| [getLength](../../com.aspose.cad.fileformats.cad.cadobjects/cadentitybase/#getlength)() | Returns the length of the entity. |
| [getLineScale](../../com.aspose.cad.fileformats.cad.cadobjects/cadentitybase/#getlinescale)() | Returns the linetype scale factor of the entity. |
| [getLineTypeName](../../com.aspose.cad.fileformats.cad.cadobjects/cadentitybase/#getlinetypename)() | Returns the name of the line type based on the `LType` value. |
| [getLineWeight](../../com.aspose.cad.fileformats.cad.cadobjects/cadentitybase/#getlineweight)() | Returns the line weight for the entity. |
| [getMaterial](../../com.aspose.cad.fileformats.cad.cadobjects/cadentitybase/#getmaterial)() | Returns the material. |
| [getMiddleTextLocation](#getmiddletextlocation)() | Returns the middle text location. |
| [getNumreactors](../../com.aspose.cad.fileformats.cad.cadobjects/cadownedobjectbase/#getnumreactors)() | The Numreactors. |
| [getObjectHandle](../../com.aspose.cad.fileformats.cad.cadobjects/cadobjectbase/#getobjecthandle)() | Returns the object handle. |
| [getPlotStyle](../../com.aspose.cad.fileformats.cad.cadobjects/cadentitybase/#getplotstyle)() | Returns the plot style. Returns the plot style handle. |
| [getPlotStyleFlag](../../com.aspose.cad.fileformats.cad.cadobjects/cadentitybase/#getplotstyleflag)() | Returns a value the current plot style of the entity. |
| [getProxyBytesCount](../../com.aspose.cad.fileformats.cad.cadobjects/cadentitybase/#getproxybytescount)() | Returns the proxy bytes count. |
| [getProxyData](../../com.aspose.cad.fileformats.cad.cadobjects/cadentitybase/#getproxydata)() | Returns the proxy data. |
| [getReactors](../../com.aspose.cad.fileformats.cad.cadobjects/cadownedobjectbase/#getreactors)() | Get or sets the reactors handle. |
| [getShadowMode](../../com.aspose.cad.fileformats.cad.cadobjects/cadentitybase/#getshadowmode)() | Returns the shadow mode. |
| [getSoftOwner](../../com.aspose.cad.fileformats.cad.cadobjects/cadownedobjectbase/#getsoftowner)() | Returns the soft owner. |
| [getSpaceMode](../../com.aspose.cad.fileformats.cad.cadobjects/cadentitybase/#getspacemode)() | Returns a value indicating which space the entity belongs to. |
| [getStorageFlag](../../com.aspose.cad.fileformats.cad.cadobjects/cadentitybase/#getstorageflag)() | Returns a value indicating that this entity has associated binary data in the data store. |
| [getStyleName](#getstylename)() | Returns the style name. |
| [getText](#gettext)() | Returns the text. |
| [getTextLineSpacing](#gettextlinespacing)() | Returns the text line spacing. |
| [getTextRotationAngle](#gettextrotationangle)() | Returns the textRotationAngle angle. |
| [getTransparency](../../com.aspose.cad.fileformats.cad.cadobjects/cadentitybase/#gettransparency)() | Returns the transparency value for the entity. |
| [getTypeName](#gettypename)() | Returns the name of the type. |
| [getTypeOfDimension](#gettypeofdimension)() | Returns the type of dimension. |
| [getUID](../../com.aspose.cad.fileformats.cad.cadobjects/cadobjectbase/#getuid)() | Identifier to use if object handle doesn't work. Done as method not to disturb FileComparer's property comparer |
| [getVersionNumber](#getversionnumber)() | Returns the version number. |
| [getVisible](../../com.aspose.cad.fileformats.cad.cadobjects/cadentitybase/#getvisible)() | Gets or sets a value indicating whether this [`CadEntityBase`](../cadentitybase/) is visible. |
| [getXDirMissingFlag](../../com.aspose.cad.fileformats.cad.cadobjects/cadentitybase/#getxdirmissingflag)() | Returns a value indicating that no XDictionary handle is stored for this entity. |
| [getXdataContainer](../../com.aspose.cad.fileformats.cad.cadobjects/cadobjectbase/#getxdatacontainer)() | Returns the xdata container. |
| [hashCode](#hashcode)() |  |
| [isAssocViewPortHandleSet](../../com.aspose.cad.fileformats.cad.cadobjects/cadentitybase/#isassocviewporthandleset)() | Returns a value indicating whether associated view port handle is set. |
| [isByLayer](../../com.aspose.cad.fileformats.cad.cadobjects/cadentitybase/#isbylayer)() | Returns a value indicating that the entity has linetype set by layer. |
| [isNoLinks](../../com.aspose.cad.fileformats.cad.cadobjects/cadentitybase/#isnolinks)() | Returns a value indicating that the entity has no links. |
| [isSingleUse](#issingleuse)() | Returns a value indicating whether is single use. |
| [isSoftOwnerSet](../../com.aspose.cad.fileformats.cad.cadobjects/cadownedobjectbase/#issoftownerset)() | Returns a value indicating whether soft owner is set. |
| [isUserDimension](#isuserdimension)() | Returns a value indicating whether this instance is user dimension. |
| [isXOrdinate](#isxordinate)() | Returns a value indicating whether this instance is X ordinate. |
| [isYordinate](#isyordinate)() | Returns a value indicating whether this instance is yordinate. |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [setActualMeasurement](#setactualmeasurement)(double) | Sets the actual measurement. |
| [setApplicationCodesContainer](../../com.aspose.cad.fileformats.cad.cadobjects/cadobjectbase/#setapplicationcodescontainer)(CadApplicationCodesContainer) | Sets the application defined codes container. |
| [setArrowSize](#setarrowsize)(double) | Sets the size of the arrow. Evaluated by the size of solid (insert) entity that represents the arrow. The overall dimension scale factor is included. Setting of new size updates proper fields in the XData for dimension and changes the related solid (insert) objects. |
| [setAttachmentType](#setattachmenttype)(short) | Sets the attachment type. |
| [setAttribute102Values](../../com.aspose.cad.fileformats.cad.cadobjects/cadobjectbase/#setattribute102values)(List&lt;CadCodeValue&gt;) | Sets the attribute102 values. |
| [setAttributes](../../com.aspose.cad.fileformats.cad.cadobjects/cadobjectbase/#setattributes)(List&lt;CadObjectAttribute&gt;) | Sets the attributes. |
| [setBlockName](#setblockname)(String) | Sets the block name. |
| [setBlockTranslationVector](#setblocktranslationvector)(Cad3DPoint) | Sets the block translation vector. It was gotten from the old version CadDimensionBaseR12, because we have cases when block translation vector appears in new version CadDimensionBase |
| [setBounds](../../com.aspose.cad.fileformats.cad.cadobjects/cadentitybase/#setbounds)(List&lt;Cad3DPoint&gt;) | Minimal and maximal points of entity. Filled after GetBounds is called for CadImage. |
| [setByLayer](../../com.aspose.cad.fileformats.cad.cadobjects/cadentitybase/#setbylayer)(boolean) | Sets a value indicating that the entity has linetype set by layer. |
| [setChildObjects](../../com.aspose.cad.fileformats.cad.cadobjects/cadentitybase/#setchildobjects)(List&lt;CadEntityBase&gt;) | Sets the child entities that make up the current entity. |
| [setColorHandle](../../com.aspose.cad.fileformats.cad.cadobjects/cadentitybase/#setcolorhandle)(String) | Sets the color handle. |
| [setColorId](../../com.aspose.cad.fileformats.cad.cadobjects/cadentitybase/#setcolorid)(short) | Sets the color id (ACI color) of the entity. |
| [setColorName](../../com.aspose.cad.fileformats.cad.cadobjects/cadentitybase/#setcolorname)(String) | Sets the name of the color. |
| [setColorValue](../../com.aspose.cad.fileformats.cad.cadobjects/cadentitybase/#setcolorvalue)(Integer) | Sets the true color value (RGB) of the entity. |
| [setDefinitionPoint](#setdefinitionpoint)(Cad3DPoint) | Sets the definition point. |
| [setDimAssocHandle](#setdimassochandle)(String) | The Dim Assoc Handle |
| [setDimensionTextLineSpacingFactor](#setdimensiontextlinespacingfactor)(Double) | Sets the dimension text line spacing factor. |
| [setDimensionType](#setdimensiontype)(short) | Sets the dimension type. |
| [setEmbeddedObjectsContainer](../../com.aspose.cad.fileformats.cad.cadobjects/cadobjectbase/#setembeddedobjectscontainer)(CadEmbeddedObjectContainer) | Sets the embedded objects container. |
| [setEntmode](../../com.aspose.cad.fileformats.cad.cadobjects/cadentitybase/#setentmode)(byte) | Sets the entity mode |
| [setExtrusionDirection](#setextrusiondirection)(Cad3DPoint) | Sets the extrusion direction. |
| [setFlag1](#setflag1)(byte) | The Flag1 |
| [setGroupHandle](../../com.aspose.cad.fileformats.cad.cadobjects/cadentitybase/#setgrouphandle)(String) | The group handle |
| [setHardOwner](../../com.aspose.cad.fileformats.cad.cadobjects/cadownedobjectbase/#sethardowner)(String) | Sets the hard owner. |
| [setHorizontalDirection](#sethorizontaldirection)(Double) | Sets the horizontal direction. |
| [setHyperlink](../../com.aspose.cad.fileformats.cad.cadobjects/cadentitybase/#sethyperlink)(String) | Sets a hyperlink to an entity and displays the hyperlink name or description (if one is specified). |
| [setId](../../com.aspose.cad.fileformats.cad.cadobjects/cadentitybase/#setid)(String) | Sets the identifier. |
| [setLType](../../com.aspose.cad.fileformats.cad.cadobjects/cadentitybase/#setltype)(byte) | Sets a value the current linetype of the entity. |
| [setLayerName](../../com.aspose.cad.fileformats.cad.cadobjects/cadentitybase/#setlayername)(String) | Sets the name of the layer the entity belongs to. |
| [setLayoutTabName](../../com.aspose.cad.fileformats.cad.cadobjects/cadentitybase/#setlayouttabname)(String) | Sets the name of the layout tab. |
| [setLineScale](../../com.aspose.cad.fileformats.cad.cadobjects/cadentitybase/#setlinescale)(double) | Sets the linetype scale factor of the entity. |
| [setLineTypeName](../../com.aspose.cad.fileformats.cad.cadobjects/cadentitybase/#setlinetypename)(String) | Sets the name of the line type based on the `LType` value. |
| [setLineWeight](../../com.aspose.cad.fileformats.cad.cadobjects/cadentitybase/#setlineweight)(short) | Sets the line weight for the entity. |
| [setMaterial](../../com.aspose.cad.fileformats.cad.cadobjects/cadentitybase/#setmaterial)(String) | Sets the material. |
| [setMiddleTextLocation](#setmiddletextlocation)(Cad3DPoint) | Sets the middle text location. |
| [setNoLinks](../../com.aspose.cad.fileformats.cad.cadobjects/cadentitybase/#setnolinks)(boolean) | Sets a value indicating that the entity has no links. |
| [setNumreactors](../../com.aspose.cad.fileformats.cad.cadobjects/cadownedobjectbase/#setnumreactors)(int) | The Numreactors |
| [setObjectHandle](../../com.aspose.cad.fileformats.cad.cadobjects/cadobjectbase/#setobjecthandle)(String) | Sets the object handle. |
| [setPlotStyle](../../com.aspose.cad.fileformats.cad.cadobjects/cadentitybase/#setplotstyle)(String) | Sets the plot style. Sets the plot style handle. |
| [setPlotStyleFlag](../../com.aspose.cad.fileformats.cad.cadobjects/cadentitybase/#setplotstyleflag)(byte) | Sets a value the current plot style of the entity |
| [setProxyBytesCount](../../com.aspose.cad.fileformats.cad.cadobjects/cadentitybase/#setproxybytescount)(Integer) | Sets the proxy bytes count. |
| [setProxyData](../../com.aspose.cad.fileformats.cad.cadobjects/cadentitybase/#setproxydata)(byte[]) | Sets the proxy data. |
| [setReactors](../../com.aspose.cad.fileformats.cad.cadobjects/cadownedobjectbase/#setreactors)(List&lt;String&gt;) | Get or sets the reactors handle |
| [setShadowMode](../../com.aspose.cad.fileformats.cad.cadobjects/cadentitybase/#setshadowmode)(CadShadowMode) | Sets the shadow mode. |
| [setSoftOwner](../../com.aspose.cad.fileformats.cad.cadobjects/cadownedobjectbase/#setsoftowner)(String) | Sets the soft owner. |
| [setSpaceMode](../../com.aspose.cad.fileformats.cad.cadobjects/cadentitybase/#setspacemode)(CadEntitySpaceMode) | Sets a value indicating which space the entity belongs to. |
| [setStorageFlag](../../com.aspose.cad.fileformats.cad.cadobjects/cadentitybase/#setstorageflag)(boolean) | Sets a value indicating that this entity has associated binary data in the data store. |
| [setStyleName](#setstylename)(String) | Sets the style name. |
| [setText](#settext)(String) | Sets the text. |
| [setTextLineSpacing](#settextlinespacing)(Short) | Sets the text line spacing. |
| [setTextRotationAngle](#settextrotationangle)(double) | Sets the textRotationAngle angle. |
| [setTransparency](../../com.aspose.cad.fileformats.cad.cadobjects/cadentitybase/#settransparency)(Integer) | Sets the transparency value for the entity. |
| [setTypeOfDimension](#settypeofdimension)(int) | Sets the type of dimension. |
| [setUID](../../com.aspose.cad.fileformats.cad.cadobjects/cadobjectbase/#setuid)(String) | Sets |
| [setVersionNumber](#setversionnumber)(short) | Sets the version number. |
| [setVisible](../../com.aspose.cad.fileformats.cad.cadobjects/cadentitybase/#setvisible)(short) | Sets a value indicating whether this [`CadEntityBase`](../cadentitybase/) is visible. |
| [setXDirMissingFlag](../../com.aspose.cad.fileformats.cad.cadobjects/cadentitybase/#setxdirmissingflag)(boolean) | Sets a value indicating that no XDictionary handle is stored for this entity. |
| [setXdataContainer](../../com.aspose.cad.fileformats.cad.cadobjects/cadobjectbase/#setxdatacontainer)(CadXdataContainer) | Sets the xdata container. |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### CadDimensionBase() {#constructor}

Initializes a new instance of the [`CadDimensionBase`](../caddimensionbase/) class.

### equals(Object) {#equals}

```java
public boolean equals(Object arg0)
```

| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | Object |  |

**Returns:** boolean

### getActualMeasurement() {#getactualmeasurement}

Returns the actual measurement.

```java
public final double getActualMeasurement()
```

**Returns:** the actual measurement.

### getArrowSize() {#getarrowsize}

Returns the size of the arrow. Evaluated by the size of solid (insert) entity that represents the arrow. The overall dimension scale factor is included. Setting of new size updates proper fields in the XData for dimension and changes the related solid (insert) objects.

```java
public final double getArrowSize()
```

**Returns:** the size of the arrow. Evaluated by the size of solid (insert) entity that represents the arrow. The overall dimension scale factor is included. Setting of new size updates proper fields in the XData for dimension and changes the related solid (insert) objects.

### getAttachmentType() {#getattachmenttype}

Returns the attachment type.

```java
public final short getAttachmentType()
```

**Returns:** the attachment type.

### getBlockName() {#getblockname}

Returns the block name.

```java
public final String getBlockName()
```

**Returns:** the block name.

### getBlockTranslationVector() {#getblocktranslationvector}

Returns the block translation vector. It was gotten from the old version CadDimensionBaseR12, because we have cases when block translation vector appears in new version CadDimensionBase

```java
public final Cad3DPoint getBlockTranslationVector()
```

**Returns:** the block translation vector. It was gotten from the old version CadDimensionBaseR12, because we have cases when block translation vector appears in new version CadDimensionBase.

### getClass() {#getclass}

```java
public final Class getClass()
```

**Returns:** Class

### getDefinitionPoint() {#getdefinitionpoint}

Returns the definition point.

```java
public final Cad3DPoint getDefinitionPoint()
```

**Returns:** the definition point.

### getDimAssocHandle() {#getdimassochandle}

The Dim Assoc Handle.

```java
public final String getDimAssocHandle()
```

**Returns:** the Dim Assoc Handle.

### getDimensionTextLineSpacingFactor() {#getdimensiontextlinespacingfactor}

Returns the dimension text line spacing factor.

```java
public final Double getDimensionTextLineSpacingFactor()
```

**Returns:** the dimension text line spacing factor.

### getDimensionType() {#getdimensiontype}

Returns the dimension type.

```java
public final short getDimensionType()
```

**Returns:** the dimension type.

### getExtrusionDirection() {#getextrusiondirection}

Returns the extrusion direction.

```java
public Cad3DPoint getExtrusionDirection()
```

**Returns:** the extrusion direction.

### getFlag1() {#getflag1}

The Flag1.

```java
public final byte getFlag1()
```

**Returns:** the Flag1.

### getHorizontalDirection() {#gethorizontaldirection}

Returns the horizontal direction.

```java
public final Double getHorizontalDirection()
```

**Returns:** the horizontal direction.

### getMiddleTextLocation() {#getmiddletextlocation}

Returns the middle text location.

```java
public final Cad3DPoint getMiddleTextLocation()
```

**Returns:** the middle text location.

### getStyleName() {#getstylename}

Returns the style name.

```java
public final String getStyleName()
```

**Returns:** the style name.

### getText() {#gettext}

Returns the text.

```java
public final String getText()
```

**Returns:** the text.

### getTextLineSpacing() {#gettextlinespacing}

Returns the text line spacing.

```java
public final Short getTextLineSpacing()
```

**Returns:** the text line spacing.

### getTextRotationAngle() {#gettextrotationangle}

Returns the textRotationAngle angle.

```java
public final double getTextRotationAngle()
```

**Returns:** the textRotationAngle angle.

### getTypeName() {#gettypename}

Returns the name of the type.

```java
public CadEntityTypeName getTypeName()
```

**Returns:** The name of the type.

### getTypeOfDimension() {#gettypeofdimension}

Returns the type of dimension.

```java
public final int getTypeOfDimension()
```

**Returns:** The type of dimension.

### getVersionNumber() {#getversionnumber}

Returns the version number.

```java
public final short getVersionNumber()
```

**Returns:** The version number.

### hashCode() {#hashcode}

```java
public int hashCode()
```

**Returns:** int

### isSingleUse() {#issingleuse}

Returns a value indicating whether is single use.

```java
public final boolean isSingleUse()
```

**Returns:** a value indicating whether is single use.

### isUserDimension() {#isuserdimension}

Returns a value indicating whether this instance is user dimension.

```java
public final boolean isUserDimension()
```

**Returns:** `true` if this instance is user dimension; otherwise, `false`.

### isXOrdinate() {#isxordinate}

Returns a value indicating whether this instance is X ordinate.

```java
public final boolean isXOrdinate()
```

**Returns:** `true` if this instance is X ordinate; otherwise, `false`.

### isYordinate() {#isyordinate}

Returns a value indicating whether this instance is yordinate.

```java
public final boolean isYordinate()
```

**Returns:** `true` if this instance is yordinate; otherwise, `false`.

### notify() {#notify}

```java
public final void notify()
```

### notifyAll() {#notifyall}

```java
public final void notifyAll()
```

### setActualMeasurement(double) {#setactualmeasurement}

Sets the actual measurement.

```java
public final void setActualMeasurement(double value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | double | The value to set. |

### setArrowSize(double) {#setarrowsize}

Sets the size of the arrow. Evaluated by the size of solid (insert) entity that represents the arrow. The overall dimension scale factor is included. Setting of new size updates proper fields in the XData for dimension and changes the related solid (insert) objects.

```java
public final void setArrowSize(double value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | double | The value to set. |

### setAttachmentType(short) {#setattachmenttype}

Sets the attachment type.

```java
public final void setAttachmentType(short value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | short | The value to set. |

### setBlockName(String) {#setblockname}

Sets the block name.

```java
public final void setBlockName(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | The value to set. |

### setBlockTranslationVector(Cad3DPoint) {#setblocktranslationvector}

Sets the block translation vector. It was gotten from the old version CadDimensionBaseR12, because we have cases when block translation vector appears in new version CadDimensionBase

```java
public final void setBlockTranslationVector(Cad3DPoint value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Cad3DPoint | The value to set. |

### setDefinitionPoint(Cad3DPoint) {#setdefinitionpoint}

Sets the definition point.

```java
public final void setDefinitionPoint(Cad3DPoint value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Cad3DPoint | The value to set. |

### setDimAssocHandle(String) {#setdimassochandle}

The Dim Assoc Handle

```java
public final void setDimAssocHandle(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | The value to set. |

### setDimensionTextLineSpacingFactor(Double) {#setdimensiontextlinespacingfactor}

Sets the dimension text line spacing factor.

```java
public final void setDimensionTextLineSpacingFactor(Double value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Double | The value to set. |

### setDimensionType(short) {#setdimensiontype}

Sets the dimension type.

```java
public final void setDimensionType(short value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | short | The value to set. |

### setExtrusionDirection(Cad3DPoint) {#setextrusiondirection}

Sets the extrusion direction.

```java
public void setExtrusionDirection(Cad3DPoint value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Cad3DPoint | The value to set. |

### setFlag1(byte) {#setflag1}

The Flag1

```java
public final void setFlag1(byte value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | byte | The value to set. |

### setHorizontalDirection(Double) {#sethorizontaldirection}

Sets the horizontal direction.

```java
public final void setHorizontalDirection(Double value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Double | The value to set. |

### setMiddleTextLocation(Cad3DPoint) {#setmiddletextlocation}

Sets the middle text location.

```java
public final void setMiddleTextLocation(Cad3DPoint value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Cad3DPoint | The value to set. |

### setStyleName(String) {#setstylename}

Sets the style name.

```java
public final void setStyleName(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | The value to set. |

### setText(String) {#settext}

Sets the text.

```java
public final void setText(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | The value to set. |

### setTextLineSpacing(Short) {#settextlinespacing}

Sets the text line spacing.

```java
public final void setTextLineSpacing(Short value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Short | The value to set. |

### setTextRotationAngle(double) {#settextrotationangle}

Sets the textRotationAngle angle.

```java
public final void setTextRotationAngle(double value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | double | The value to set. |

### setTypeOfDimension(int) {#settypeofdimension}

Sets the type of dimension.

```java
public final void setTypeOfDimension(int value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int | The type of dimension. |

### setVersionNumber(short) {#setversionnumber}

Sets the version number.

```java
public final void setVersionNumber(short value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | short | The version number. |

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

* class [CadExtrudedEntityBase](../cadextrudedentitybase/)
* namespace [com.aspose.cad.fileformats.cad.cadobjects](../../com.aspose.cad.fileformats.cad.cadobjects/)
* assembly [Aspose.CAD](../../)

