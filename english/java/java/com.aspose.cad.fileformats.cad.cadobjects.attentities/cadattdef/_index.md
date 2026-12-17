---
title: "CadAttDef Class"
linktitle: "CadAttDef"
articleTitle: "CadAttDef"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.cad.cadobjects.attentities.CadAttDef class. Class describing Cad AttributeDefinitions"
type: docs
weight: 20
url: "/java/com.aspose.cad.fileformats.cad.cadobjects.attentities/cadattdef/"
keywords: "CadAttDef, com.aspose.cad.fileformats.cad.cadobjects.attentities, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## CadAttDef class

Class describing Cad AttributeDefinitions

```java
public class CadAttDef extends CadXrecordObject implements com.aspose.ms.System.ICloneable, Cloneable
```

## Constructors

| Name | Description |
| --- | --- |
| [CadAttDef](#constructor)() | Initializes a new instance of the `CadAttDef` class. |

## Methods

| Name | Description |
| --- | --- |
| [deepClone](#deepclone)() | Clones current object |
| [equals](#equals)(Object) |  |
| [getAnnotationScales](../../com.aspose.cad.fileformats.cad.cadobjects/cadentitybase/#getannotationscales)() | Returns the distinct annotation scales bound to this entity. |
| [getApplicationCodesContainer](../../com.aspose.cad.fileformats.cad.cadobjects/cadobjectbase/#getapplicationcodescontainer)() | Returns the application defined codes container. |
| [getArea](../../com.aspose.cad.fileformats.cad.cadobjects/cadentitybase/#getarea)() | Returns the area of the entity. |
| [getAssocViewPortHandle](../../com.aspose.cad.fileformats.cad.cadobjects/cadentitybase/#getassocviewporthandle)() | Returns of the associated view port handle. |
| [getAttribute102Values](../../com.aspose.cad.fileformats.cad.cadobjects/cadobjectbase/#getattribute102values)() | Returns the attribute102 values. |
| [getAttributes](../../com.aspose.cad.fileformats.cad.cadobjects/cadobjectbase/#getattributes)() | Returns the attributes. |
| [getBounds](../../com.aspose.cad.fileformats.cad.cadobjects/cadentitybase/#getbounds)() | Minimal and maximal points of entity. Filled after GetBounds is called for CadImage. |
| [getChildObjects](../../com.aspose.cad.fileformats.cad.cadobjects/cadentitybase/#getchildobjects)() | Returns the child entities that make up the current entity. |
| [getChilds](../../com.aspose.cad.fileformats.cad.cadobjects/cadentitybase/#getchilds)() | Gets the collection of a nested entities. |
| [getClass](#getclass)() |  |
| [getColorHandle](../../com.aspose.cad.fileformats.cad.cadobjects/cadentitybase/#getcolorhandle)() | Returns the color handle. |
| [getColorId](../../com.aspose.cad.fileformats.cad.cadobjects/cadentitybase/#getcolorid)() | Returns the color id (ACI color) of the entity. |
| [getColorName](../../com.aspose.cad.fileformats.cad.cadobjects/cadentitybase/#getcolorname)() | Returns the name of the color. |
| [getColorValue](../../com.aspose.cad.fileformats.cad.cadobjects/cadentitybase/#getcolorvalue)() | Returns the true color value (RGB) of the entity. |
| [getCurrentAnnotationScale](../../com.aspose.cad.fileformats.cad.cadobjects.attentities/cadxrecordobject/#getcurrentannotationscale)() | Returns the current annotation scale. |
| [getDefaultString](#getdefaultstring)() | Returns the default string. |
| [getDefinitionTagString](../../com.aspose.cad.fileformats.cad.cadobjects.attentities/cadxrecordobject/#getdefinitiontagstring)() | Returns the definition tag string. |
| [getDuplicateRecordCloningFlag](../../com.aspose.cad.fileformats.cad.cadobjects.attentities/cadxrecordobject/#getduplicaterecordcloningflag)() | Returns the duplicate record cloning flag. |
| [getEmbeddedObjectsContainer](../../com.aspose.cad.fileformats.cad.cadobjects/cadobjectbase/#getembeddedobjectscontainer)() | Returns the embedded objects container. |
| [getEntmode](../../com.aspose.cad.fileformats.cad.cadobjects/cadentitybase/#getentmode)() | Returns the entity mode. |
| [getExtrusionDirection](#getextrusiondirection)() | Returns the extrusion direction. |
| [getFieldLength](#getfieldlength)() | Returns the field length. |
| [getFirstAlignment](#getfirstalignment)() | Returns the first alignment. |
| [getFlags](#getflags)() | Returns the flags. |
| [getGenerationFlag](#getgenerationflag)() | Returns the generation flag. |
| [getGroupHandle](../../com.aspose.cad.fileformats.cad.cadobjects/cadentitybase/#getgrouphandle)() | The group handle. |
| [getHardOwner](../../com.aspose.cad.fileformats.cad.cadobjects/cadownedobjectbase/#gethardowner)() | Returns the hard owner. |
| [getHardPointerIds](../../com.aspose.cad.fileformats.cad.cadobjects.attentities/cadxrecordobject/#gethardpointerids)() | Returns the hard pointer ids. |
| [getHorizontalAlignment](#gethorizontalalignment)() | Returns the horizontal alignment. |
| [getHyperlink](../../com.aspose.cad.fileformats.cad.cadobjects/cadentitybase/#gethyperlink)() | Returns a hyperlink to an entity and displays the hyperlink name or description (if one is specified). |
| [getId](#getid)() | Returns the id. |
| [getLType](../../com.aspose.cad.fileformats.cad.cadobjects/cadentitybase/#getltype)() | Returns a value the current linetype of the entity. |
| [getLayerName](../../com.aspose.cad.fileformats.cad.cadobjects/cadentitybase/#getlayername)() | Returns the name of the layer the entity belongs to. |
| [getLayoutTabName](../../com.aspose.cad.fileformats.cad.cadobjects/cadentitybase/#getlayouttabname)() | Returns the name of the layout tab. |
| [getLength](../../com.aspose.cad.fileformats.cad.cadobjects/cadentitybase/#getlength)() | Returns the length of the entity. |
| [getLineScale](../../com.aspose.cad.fileformats.cad.cadobjects/cadentitybase/#getlinescale)() | Returns the linetype scale factor of the entity. |
| [getLineTypeName](../../com.aspose.cad.fileformats.cad.cadobjects/cadentitybase/#getlinetypename)() | Returns the name of the line type based on the `LType` value. |
| [getLineWeight](../../com.aspose.cad.fileformats.cad.cadobjects/cadentitybase/#getlineweight)() | Returns the line weight for the entity. |
| [getLockPositionFlag](#getlockpositionflag)() | Returns the lock position flag. |
| [getMTextFlag](../../com.aspose.cad.fileformats.cad.cadobjects.attentities/cadxrecordobject/#getmtextflag)() | Returns the m text flag. |
| [getMaterial](../../com.aspose.cad.fileformats.cad.cadobjects/cadentitybase/#getmaterial)() | Returns the material. |
| [getMultiText](#getmultitext)() | Returns the multi text. |
| [getNumreactors](../../com.aspose.cad.fileformats.cad.cadobjects/cadownedobjectbase/#getnumreactors)() | The Numreactors. |
| [getObjectHandle](../../com.aspose.cad.fileformats.cad.cadobjects/cadobjectbase/#getobjecthandle)() | Returns the object handle. |
| [getObliqueAngle](#getobliqueangle)() | Returns the oblique angle. |
| [getPlotStyle](../../com.aspose.cad.fileformats.cad.cadobjects/cadentitybase/#getplotstyle)() | Returns the plot style. Returns the plot style handle. |
| [getPlotStyleFlag](../../com.aspose.cad.fileformats.cad.cadobjects/cadentitybase/#getplotstyleflag)() | Returns a value the current plot style of the entity. |
| [getPromptString](#getpromptstring)() | Returns the prompt string. |
| [getProxyBytesCount](../../com.aspose.cad.fileformats.cad.cadobjects/cadentitybase/#getproxybytescount)() | Returns the proxy bytes count. |
| [getProxyData](../../com.aspose.cad.fileformats.cad.cadobjects/cadentitybase/#getproxydata)() | Returns the proxy data. |
| [getReactors](../../com.aspose.cad.fileformats.cad.cadobjects/cadownedobjectbase/#getreactors)() | Get or sets the reactors handle. |
| [getRotationAngle](#getrotationangle)() | Returns the rotation angle. |
| [getScaleX](#getscalex)() | Returns the scale x. |
| [getSecondAlignment](#getsecondalignment)() | Returns the second alignment. |
| [getSecondaryAttributesOrAttributeDefinitionsNumber](../../com.aspose.cad.fileformats.cad.cadobjects.attentities/cadxrecordobject/#getsecondaryattributesorattributedefinitionsnumber)() | Returns the secondary attributes or attribute definitions number. |
| [getShadowMode](../../com.aspose.cad.fileformats.cad.cadobjects/cadentitybase/#getshadowmode)() | Returns the shadow mode. |
| [getSoftOwner](../../com.aspose.cad.fileformats.cad.cadobjects/cadownedobjectbase/#getsoftowner)() | Returns the soft owner. |
| [getSpaceMode](../../com.aspose.cad.fileformats.cad.cadobjects/cadentitybase/#getspacemode)() | Returns a value indicating which space the entity belongs to. |
| [getStorageFlag](../../com.aspose.cad.fileformats.cad.cadobjects/cadentitybase/#getstorageflag)() | Returns a value indicating that this entity has associated binary data in the data store. |
| [getStyleName](#getstylename)() | Returns the style name. |
| [getTextHeight](#gettextheight)() | Returns the text height. |
| [getThickness](#getthickness)() | Returns the thickness. |
| [getTransparency](../../com.aspose.cad.fileformats.cad.cadobjects/cadentitybase/#gettransparency)() | Returns the transparency value for the entity. |
| [getTypeName](#gettypename)() | Returns the name of the type. |
| [getUID](../../com.aspose.cad.fileformats.cad.cadobjects/cadobjectbase/#getuid)() | Identifier to use if object handle doesn't work. Done as method not to disturb FileComparer's property comparer |
| [getVersionNumber](#getversionnumber)() | Returns the version number. |
| [getVerticalJustification](#getverticaljustification)() | Returns the vertical justification. |
| [getVisible](../../com.aspose.cad.fileformats.cad.cadobjects/cadentitybase/#getvisible)() | Gets or sets a value indicating whether this [`CadEntityBase`](../../com.aspose.cad.fileformats.cad.cadobjects/cadentitybase/) is visible. |
| [getXDirMissingFlag](../../com.aspose.cad.fileformats.cad.cadobjects/cadentitybase/#getxdirmissingflag)() | Returns a value indicating that no XDictionary handle is stored for this entity. |
| [getXdataContainer](../../com.aspose.cad.fileformats.cad.cadobjects/cadobjectbase/#getxdatacontainer)() | Returns the xdata container. |
| [hashCode](#hashcode)() |  |
| [isAssocViewPortHandleSet](../../com.aspose.cad.fileformats.cad.cadobjects/cadentitybase/#isassocviewporthandleset)() | Returns a value indicating whether associated view port handle is set. |
| [isByLayer](../../com.aspose.cad.fileformats.cad.cadobjects/cadentitybase/#isbylayer)() | Returns a value indicating that the entity has linetype set by layer. |
| [isNoLinks](../../com.aspose.cad.fileformats.cad.cadobjects/cadentitybase/#isnolinks)() | Returns a value indicating that the entity has no links. |
| [isReallyLockedFlag](../../com.aspose.cad.fileformats.cad.cadobjects.attentities/cadxrecordobject/#isreallylockedflag)() | Returns the is really locked flag. |
| [isSoftOwnerSet](../../com.aspose.cad.fileformats.cad.cadobjects/cadownedobjectbase/#issoftownerset)() | Returns a value indicating whether soft owner is set. |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [setApplicationCodesContainer](../../com.aspose.cad.fileformats.cad.cadobjects/cadobjectbase/#setapplicationcodescontainer)(CadApplicationCodesContainer) | Sets the application defined codes container. |
| [setAttribute102Values](../../com.aspose.cad.fileformats.cad.cadobjects/cadobjectbase/#setattribute102values)(List&lt;CadCodeValue&gt;) | Sets the attribute102 values. |
| [setAttributes](../../com.aspose.cad.fileformats.cad.cadobjects/cadobjectbase/#setattributes)(List&lt;CadObjectAttribute&gt;) | Sets the attributes. |
| [setBounds](../../com.aspose.cad.fileformats.cad.cadobjects/cadentitybase/#setbounds)(List&lt;Cad3DPoint&gt;) | Minimal and maximal points of entity. Filled after GetBounds is called for CadImage. |
| [setByLayer](../../com.aspose.cad.fileformats.cad.cadobjects/cadentitybase/#setbylayer)(boolean) | Sets a value indicating that the entity has linetype set by layer. |
| [setChildObjects](../../com.aspose.cad.fileformats.cad.cadobjects/cadentitybase/#setchildobjects)(List&lt;CadEntityBase&gt;) | Sets the child entities that make up the current entity. |
| [setColorHandle](../../com.aspose.cad.fileformats.cad.cadobjects/cadentitybase/#setcolorhandle)(String) | Sets the color handle. |
| [setColorId](../../com.aspose.cad.fileformats.cad.cadobjects/cadentitybase/#setcolorid)(short) | Sets the color id (ACI color) of the entity. |
| [setColorName](../../com.aspose.cad.fileformats.cad.cadobjects/cadentitybase/#setcolorname)(String) | Sets the name of the color. |
| [setColorValue](../../com.aspose.cad.fileformats.cad.cadobjects/cadentitybase/#setcolorvalue)(Integer) | Sets the true color value (RGB) of the entity. |
| [setCurrentAnnotationScale](../../com.aspose.cad.fileformats.cad.cadobjects.attentities/cadxrecordobject/#setcurrentannotationscale)(Double) | Sets the current annotation scale. |
| [setDefaultString](#setdefaultstring)(String) | Sets the default string. |
| [setDefinitionTagString](../../com.aspose.cad.fileformats.cad.cadobjects.attentities/cadxrecordobject/#setdefinitiontagstring)(String) | Sets the definition tag string. |
| [setDuplicateRecordCloningFlag](../../com.aspose.cad.fileformats.cad.cadobjects.attentities/cadxrecordobject/#setduplicaterecordcloningflag)(Short) | Sets the duplicate record cloning flag. |
| [setEmbeddedObjectsContainer](../../com.aspose.cad.fileformats.cad.cadobjects/cadobjectbase/#setembeddedobjectscontainer)(CadEmbeddedObjectContainer) | Sets the embedded objects container. |
| [setEntmode](../../com.aspose.cad.fileformats.cad.cadobjects/cadentitybase/#setentmode)(byte) | Sets the entity mode |
| [setExtrusionDirection](#setextrusiondirection)(Cad3DPoint) | Sets the extrusion direction. |
| [setFieldLength](#setfieldlength)(short) | Sets the field length. |
| [setFirstAlignment](#setfirstalignment)(Cad3DPoint) | Sets the first alignment. |
| [setFlags](#setflags)(short) | Sets the flags. |
| [setGenerationFlag](#setgenerationflag)(short) | Sets the generation flag. |
| [setGroupHandle](../../com.aspose.cad.fileformats.cad.cadobjects/cadentitybase/#setgrouphandle)(String) | The group handle |
| [setHardOwner](../../com.aspose.cad.fileformats.cad.cadobjects/cadownedobjectbase/#sethardowner)(String) | Sets the hard owner. |
| [setHardPointerIds](../../com.aspose.cad.fileformats.cad.cadobjects.attentities/cadxrecordobject/#sethardpointerids)(List&lt;String&gt;) | Sets the hard pointer ids. |
| [setHorizontalAlignment](#sethorizontalalignment)(short) | Sets the horizontal alignment. |
| [setHyperlink](../../com.aspose.cad.fileformats.cad.cadobjects/cadentitybase/#sethyperlink)(String) | Sets a hyperlink to an entity and displays the hyperlink name or description (if one is specified). |
| [setId](#setid)(String) | Sets the id. |
| [setLType](../../com.aspose.cad.fileformats.cad.cadobjects/cadentitybase/#setltype)(byte) | Sets a value the current linetype of the entity. |
| [setLayerName](../../com.aspose.cad.fileformats.cad.cadobjects/cadentitybase/#setlayername)(String) | Sets the name of the layer the entity belongs to. |
| [setLayoutTabName](../../com.aspose.cad.fileformats.cad.cadobjects/cadentitybase/#setlayouttabname)(String) | Sets the name of the layout tab. |
| [setLineScale](../../com.aspose.cad.fileformats.cad.cadobjects/cadentitybase/#setlinescale)(double) | Sets the linetype scale factor of the entity. |
| [setLineTypeName](../../com.aspose.cad.fileformats.cad.cadobjects/cadentitybase/#setlinetypename)(String) | Sets the name of the line type based on the `LType` value. |
| [setLineWeight](../../com.aspose.cad.fileformats.cad.cadobjects/cadentitybase/#setlineweight)(short) | Sets the line weight for the entity. |
| [setLockPositionFlag](#setlockpositionflag)(short) | Sets the lock position flag. |
| [setMTextFlag](../../com.aspose.cad.fileformats.cad.cadobjects.attentities/cadxrecordobject/#setmtextflag)(Short) | Sets the m text flag. |
| [setMaterial](../../com.aspose.cad.fileformats.cad.cadobjects/cadentitybase/#setmaterial)(String) | Sets the material. |
| [setMultiText](#setmultitext)(CadMText) | Sets the multi text. |
| [setNoLinks](../../com.aspose.cad.fileformats.cad.cadobjects/cadentitybase/#setnolinks)(boolean) | Sets a value indicating that the entity has no links. |
| [setNumreactors](../../com.aspose.cad.fileformats.cad.cadobjects/cadownedobjectbase/#setnumreactors)(int) | The Numreactors |
| [setObjectHandle](../../com.aspose.cad.fileformats.cad.cadobjects/cadobjectbase/#setobjecthandle)(String) | Sets the object handle. |
| [setObliqueAngle](#setobliqueangle)(double) | Sets the oblique angle. |
| [setPlotStyle](../../com.aspose.cad.fileformats.cad.cadobjects/cadentitybase/#setplotstyle)(String) | Sets the plot style. Sets the plot style handle. |
| [setPlotStyleFlag](../../com.aspose.cad.fileformats.cad.cadobjects/cadentitybase/#setplotstyleflag)(byte) | Sets a value the current plot style of the entity |
| [setPromptString](#setpromptstring)(String) | Sets the prompt string. |
| [setProxyBytesCount](../../com.aspose.cad.fileformats.cad.cadobjects/cadentitybase/#setproxybytescount)(Integer) | Sets the proxy bytes count. |
| [setProxyData](../../com.aspose.cad.fileformats.cad.cadobjects/cadentitybase/#setproxydata)(byte[]) | Sets the proxy data. |
| [setReactors](../../com.aspose.cad.fileformats.cad.cadobjects/cadownedobjectbase/#setreactors)(List&lt;String&gt;) | Get or sets the reactors handle |
| [setReallyLockedFlag](../../com.aspose.cad.fileformats.cad.cadobjects.attentities/cadxrecordobject/#setreallylockedflag)(Short) | Sets the is really locked flag. |
| [setRotationAngle](#setrotationangle)(double) | Sets the rotation angle. |
| [setScaleX](#setscalex)(double) | Sets the scale x. |
| [setSecondAlignment](#setsecondalignment)(Cad3DPoint) | Sets the second alignment. |
| [setSecondaryAttributesOrAttributeDefinitionsNumber](../../com.aspose.cad.fileformats.cad.cadobjects.attentities/cadxrecordobject/#setsecondaryattributesorattributedefinitionsnumber)(Short) | Sets the secondary attributes or attribute definitions number. |
| [setShadowMode](../../com.aspose.cad.fileformats.cad.cadobjects/cadentitybase/#setshadowmode)(CadShadowMode) | Sets the shadow mode. |
| [setSoftOwner](../../com.aspose.cad.fileformats.cad.cadobjects/cadownedobjectbase/#setsoftowner)(String) | Sets the soft owner. |
| [setSpaceMode](../../com.aspose.cad.fileformats.cad.cadobjects/cadentitybase/#setspacemode)(CadEntitySpaceMode) | Sets a value indicating which space the entity belongs to. |
| [setStorageFlag](../../com.aspose.cad.fileformats.cad.cadobjects/cadentitybase/#setstorageflag)(boolean) | Sets a value indicating that this entity has associated binary data in the data store. |
| [setStyleName](#setstylename)(String) | Sets the style name. |
| [setTextHeight](#settextheight)(double) | Sets the text height. |
| [setThickness](#setthickness)(double) | Sets the thickness. |
| [setTransparency](../../com.aspose.cad.fileformats.cad.cadobjects/cadentitybase/#settransparency)(Integer) | Sets the transparency value for the entity. |
| [setUID](../../com.aspose.cad.fileformats.cad.cadobjects/cadobjectbase/#setuid)(String) | Sets |
| [setVersionNumber](#setversionnumber)(Short) | Sets the version number. |
| [setVerticalJustification](#setverticaljustification)(short) | Sets the vertical justification. |
| [setVisible](../../com.aspose.cad.fileformats.cad.cadobjects/cadentitybase/#setvisible)(short) | Sets a value indicating whether this [`CadEntityBase`](../../com.aspose.cad.fileformats.cad.cadobjects/cadentitybase/) is visible. |
| [setXDirMissingFlag](../../com.aspose.cad.fileformats.cad.cadobjects/cadentitybase/#setxdirmissingflag)(boolean) | Sets a value indicating that no XDictionary handle is stored for this entity. |
| [setXdataContainer](../../com.aspose.cad.fileformats.cad.cadobjects/cadobjectbase/#setxdatacontainer)(CadXdataContainer) | Sets the xdata container. |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### CadAttDef() {#constructor}

Initializes a new instance of the [`CadAttDef`](../cadattdef/) class.

### deepClone() {#deepclone}

Clones current object

```java
public final Object deepClone()
```

**Returns:** Clone of current object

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

### getDefaultString() {#getdefaultstring}

Returns the default string.

```java
public final String getDefaultString()
```

**Returns:** the default string.

### getExtrusionDirection() {#getextrusiondirection}

Returns the extrusion direction.

```java
public Cad3DPoint getExtrusionDirection()
```

**Returns:** the extrusion direction.

### getFieldLength() {#getfieldlength}

Returns the field length.

```java
public final short getFieldLength()
```

**Returns:** the field length.

### getFirstAlignment() {#getfirstalignment}

Returns the first alignment.

```java
public final Cad3DPoint getFirstAlignment()
```

**Returns:** the first alignment.

### getFlags() {#getflags}

Returns the flags.

```java
public final short getFlags()
```

**Returns:** the flags.

### getGenerationFlag() {#getgenerationflag}

Returns the generation flag.

```java
public final short getGenerationFlag()
```

**Returns:** the generation flag.

### getHorizontalAlignment() {#gethorizontalalignment}

Returns the horizontal alignment.

```java
public final short getHorizontalAlignment()
```

**Returns:** the horizontal alignment.

### getId() {#getid}

Returns the id.

```java
public final String getId()
```

**Returns:** the id.

### getLockPositionFlag() {#getlockpositionflag}

Returns the lock position flag.

```java
public final short getLockPositionFlag()
```

**Returns:** The lock position flag.

### getMultiText() {#getmultitext}

Returns the multi text.

```java
public final CadMText getMultiText()
```

**Returns:** The multi text.

### getObliqueAngle() {#getobliqueangle}

Returns the oblique angle.

```java
public final double getObliqueAngle()
```

**Returns:** the oblique angle.

### getPromptString() {#getpromptstring}

Returns the prompt string.

```java
public final String getPromptString()
```

**Returns:** the prompt string.

### getRotationAngle() {#getrotationangle}

Returns the rotation angle.

```java
public final double getRotationAngle()
```

**Returns:** the rotation angle.

### getScaleX() {#getscalex}

Returns the scale x.

```java
public final double getScaleX()
```

**Returns:** the scale x.

### getSecondAlignment() {#getsecondalignment}

Returns the second alignment.

```java
public final Cad3DPoint getSecondAlignment()
```

**Returns:** the second alignment.

### getStyleName() {#getstylename}

Returns the style name.

```java
public final String getStyleName()
```

**Returns:** the style name.

### getTextHeight() {#gettextheight}

Returns the text height.

```java
public final double getTextHeight()
```

**Returns:** the text height.

### getThickness() {#getthickness}

Returns the thickness.

```java
public final double getThickness()
```

**Returns:** the thickness.

### getTypeName() {#gettypename}

Returns the name of the type.

```java
public CadEntityTypeName getTypeName()
```

**Returns:** The name of the type.

### getVersionNumber() {#getversionnumber}

Returns the version number.

```java
public final Short getVersionNumber()
```

**Returns:** The version number.

### getVerticalJustification() {#getverticaljustification}

Returns the vertical justification.

```java
public final short getVerticalJustification()
```

**Returns:** the vertical justification.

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

### setDefaultString(String) {#setdefaultstring}

Sets the default string.

```java
public final void setDefaultString(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | The value to set. |

### setExtrusionDirection(Cad3DPoint) {#setextrusiondirection}

Sets the extrusion direction.

```java
public void setExtrusionDirection(Cad3DPoint value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Cad3DPoint | The value to set. |

### setFieldLength(short) {#setfieldlength}

Sets the field length.

```java
public final void setFieldLength(short value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | short | The value to set. |

### setFirstAlignment(Cad3DPoint) {#setfirstalignment}

Sets the first alignment.

```java
public final void setFirstAlignment(Cad3DPoint value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Cad3DPoint | The value to set. |

### setFlags(short) {#setflags}

Sets the flags.

```java
public final void setFlags(short value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | short | The value to set. |

### setGenerationFlag(short) {#setgenerationflag}

Sets the generation flag.

```java
public final void setGenerationFlag(short value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | short | The value to set. |

### setHorizontalAlignment(short) {#sethorizontalalignment}

Sets the horizontal alignment.

```java
public final void setHorizontalAlignment(short value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | short | The value to set. |

### setId(String) {#setid}

Sets the id.

```java
public final void setId(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | The value to set. |

### setLockPositionFlag(short) {#setlockpositionflag}

Sets the lock position flag.

```java
public final void setLockPositionFlag(short value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | short | The lock position flag. |

### setMultiText(CadMText) {#setmultitext}

Sets the multi text.

```java
public final void setMultiText(CadMText value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | CadMText | The multi text. |

### setObliqueAngle(double) {#setobliqueangle}

Sets the oblique angle.

```java
public final void setObliqueAngle(double value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | double | The value to set. |

### setPromptString(String) {#setpromptstring}

Sets the prompt string.

```java
public final void setPromptString(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | The value to set. |

### setRotationAngle(double) {#setrotationangle}

Sets the rotation angle.

```java
public final void setRotationAngle(double value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | double | The value to set. |

### setScaleX(double) {#setscalex}

Sets the scale x.

```java
public final void setScaleX(double value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | double | The value to set. |

### setSecondAlignment(Cad3DPoint) {#setsecondalignment}

Sets the second alignment.

```java
public final void setSecondAlignment(Cad3DPoint value)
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

### setTextHeight(double) {#settextheight}

Sets the text height.

```java
public final void setTextHeight(double value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | double | The value to set. |

### setThickness(double) {#setthickness}

Sets the thickness.

```java
public final void setThickness(double value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | double | The value to set. |

### setVersionNumber(Short) {#setversionnumber}

Sets the version number.

```java
public final void setVersionNumber(Short value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Short | The version number. |

### setVerticalJustification(short) {#setverticaljustification}

Sets the vertical justification.

```java
public final void setVerticalJustification(short value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | short | The value to set. |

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

* class [CadXrecordObject](../cadxrecordobject/)
* namespace [com.aspose.cad.fileformats.cad.cadobjects.attentities](../../com.aspose.cad.fileformats.cad.cadobjects.attentities/)
* assembly [Aspose.CAD](../../)

