---
title: "CadBlockTableObject Class"
linktitle: "CadBlockTableObject"
articleTitle: "CadBlockTableObject"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.cad.cadtables.CadBlockTableObject class. The Cad block table object."
type: docs
weight: 30
url: "/java/com.aspose.cad.fileformats.cad.cadtables/cadblocktableobject/"
keywords: "CadBlockTableObject, com.aspose.cad.fileformats.cad.cadtables, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## CadBlockTableObject class

The Cad block table object.

```java
public class CadBlockTableObject extends CadOwnedObjectBase
```

## Constructors

| Name | Description |
| --- | --- |
| [CadBlockTableObject](#constructor)() | Initializes a new instance of the `CadBlockTableObject` class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getApplicationCodesContainer](../../com.aspose.cad.fileformats.cad.cadobjects/cadobjectbase/#getapplicationcodescontainer)() | Returns the application defined codes container. |
| [getAttribute102Values](../../com.aspose.cad.fileformats.cad.cadobjects/cadobjectbase/#getattribute102values)() | Returns the attribute102 values. |
| [getAttributes](../../com.aspose.cad.fileformats.cad.cadobjects/cadobjectbase/#getattributes)() | Returns the attributes. |
| [getBitmapPreviewData](#getbitmappreviewdata)() | Returns the bitmap preview data. |
| [getBlockExplodability](#getblockexplodability)() | Returns the block explodability. |
| [getBlockInsertionUnits](#getblockinsertionunits)() | Returns the block insertion units. |
| [getBlockIsXRef](#getblockisxref)() | Returns the BlockIsXRef. |
| [getBlockName](#getblockname)() | Returns the name of the block. |
| [getBlockScalability](#getblockscalability)() | Returns the block scalability. |
| [getClass](#getclass)() |  |
| [getEmbeddedObjectsContainer](../../com.aspose.cad.fileformats.cad.cadobjects/cadobjectbase/#getembeddedobjectscontainer)() | Returns the embedded objects container. |
| [getHardOwner](../../com.aspose.cad.fileformats.cad.cadobjects/cadownedobjectbase/#gethardowner)() | Returns the hard owner. |
| [getHardPointerToLayout](#gethardpointertolayout)() | Returns the hard pointer to layout. |
| [getNumreactors](../../com.aspose.cad.fileformats.cad.cadobjects/cadownedobjectbase/#getnumreactors)() | The Numreactors. |
| [getObjectHandle](../../com.aspose.cad.fileformats.cad.cadobjects/cadobjectbase/#getobjecthandle)() | Returns the object handle. |
| [getOriginalBlockName](#getoriginalblockname)() | Name of the original dynamic block, or real block name if it's not originated from dynamic block |
| [getReactors](../../com.aspose.cad.fileformats.cad.cadobjects/cadownedobjectbase/#getreactors)() | Get or sets the reactors handle. |
| [getSoftOwner](../../com.aspose.cad.fileformats.cad.cadobjects/cadownedobjectbase/#getsoftowner)() | Returns the soft owner. |
| [getStorageFlag](../../com.aspose.cad.fileformats.cad.cadobjects/cadownedobjectbase/#getstorageflag)() | Returns a value indicating that this entity has associated binary data in the data store. |
| [getUID](../../com.aspose.cad.fileformats.cad.cadobjects/cadobjectbase/#getuid)() | Identifier to use if object handle doesn't work. Done as method not to disturb FileComparer's property comparer |
| [getXDataAppName](#getxdataappname)() | Returns the xdata app name. |
| [getXDataStringData](#getxdatastringdata)() | Returns the xdata string data. |
| [getXdataContainer](../../com.aspose.cad.fileformats.cad.cadobjects/cadobjectbase/#getxdatacontainer)() | Returns the xdata container. |
| [hasAttDefs](#hasattdefs)() | Specifies the HasAttDefs. |
| [hashCode](#hashcode)() |  |
| [isAnonymous](#isanonymous)() | Returns the Anonymous. |
| [isSoftOwnerSet](../../com.aspose.cad.fileformats.cad.cadobjects/cadownedobjectbase/#issoftownerset)() | Returns a value indicating whether soft owner is set. |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [setAnonymous](#setanonymous)(boolean) | Sets the Anonymous. |
| [setApplicationCodesContainer](../../com.aspose.cad.fileformats.cad.cadobjects/cadobjectbase/#setapplicationcodescontainer)(CadApplicationCodesContainer) | Sets the application defined codes container. |
| [setAttDefs](#setattdefs)(boolean) | Sets the HasAttDefs. |
| [setAttribute102Values](../../com.aspose.cad.fileformats.cad.cadobjects/cadobjectbase/#setattribute102values)(List&lt;CadCodeValue&gt;) | Sets the attribute102 values. |
| [setAttributes](../../com.aspose.cad.fileformats.cad.cadobjects/cadobjectbase/#setattributes)(List&lt;CadObjectAttribute&gt;) | Sets the attributes. |
| [setBitmapPreviewData](#setbitmappreviewdata)(byte[]) | Sets the bitmap preview data. |
| [setBlockExplodability](#setblockexplodability)(short) | Sets the block explodability. |
| [setBlockInsertionUnits](#setblockinsertionunits)(short) | Sets the block insertion units. |
| [setBlockIsXRef](#setblockisxref)(boolean) | Sets the BlockIsXRef. |
| [setBlockName](#setblockname)(String) | Sets the name of the block. |
| [setBlockScalability](#setblockscalability)(short) | Sets the block scalability. |
| [setEmbeddedObjectsContainer](../../com.aspose.cad.fileformats.cad.cadobjects/cadobjectbase/#setembeddedobjectscontainer)(CadEmbeddedObjectContainer) | Sets the embedded objects container. |
| [setHardOwner](../../com.aspose.cad.fileformats.cad.cadobjects/cadownedobjectbase/#sethardowner)(String) | Sets the hard owner. |
| [setHardPointerToLayout](#sethardpointertolayout)(String) | Sets the hard pointer to layout. |
| [setNumreactors](../../com.aspose.cad.fileformats.cad.cadobjects/cadownedobjectbase/#setnumreactors)(int) | The Numreactors |
| [setObjectHandle](../../com.aspose.cad.fileformats.cad.cadobjects/cadobjectbase/#setobjecthandle)(String) | Sets the object handle. |
| [setReactors](../../com.aspose.cad.fileformats.cad.cadobjects/cadownedobjectbase/#setreactors)(List&lt;String&gt;) | Get or sets the reactors handle |
| [setSoftOwner](../../com.aspose.cad.fileformats.cad.cadobjects/cadownedobjectbase/#setsoftowner)(String) | Sets the soft owner. |
| [setStorageFlag](../../com.aspose.cad.fileformats.cad.cadobjects/cadownedobjectbase/#setstorageflag)(boolean) | Sets a value indicating that this entity has associated binary data in the data store. |
| [setUID](../../com.aspose.cad.fileformats.cad.cadobjects/cadobjectbase/#setuid)(String) | Sets |
| [setXDataAppName](#setxdataappname)(String) | Sets the xdata app name. |
| [setXDataStringData](#setxdatastringdata)(String) | Sets the xdata string data. |
| [setXdataContainer](../../com.aspose.cad.fileformats.cad.cadobjects/cadobjectbase/#setxdatacontainer)(CadXdataContainer) | Sets the xdata container. |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### CadBlockTableObject() {#constructor}

Initializes a new instance of the [`CadBlockTableObject`](../cadblocktableobject/) class.

### equals(Object) {#equals}

```java
public boolean equals(Object arg0)
```

| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | Object |  |

**Returns:** boolean

### getBitmapPreviewData() {#getbitmappreviewdata}

Returns the bitmap preview data.

```java
public final byte[] getBitmapPreviewData()
```

**Returns:** The bitmap preview data.

### getBlockExplodability() {#getblockexplodability}

Returns the block explodability.

```java
public final short getBlockExplodability()
```

**Returns:** The block explodability.

### getBlockInsertionUnits() {#getblockinsertionunits}

Returns the block insertion units.

```java
public final short getBlockInsertionUnits()
```

**Returns:** The block insertion units.

### getBlockIsXRef() {#getblockisxref}

Returns the BlockIsXRef.

```java
public final boolean getBlockIsXRef()
```

**Returns:** the BlockIsXRef.

### getBlockName() {#getblockname}

Returns the name of the block.

```java
public final String getBlockName()
```

**Returns:** The name of the block.

### getBlockScalability() {#getblockscalability}

Returns the block scalability.

```java
public final short getBlockScalability()
```

**Returns:** The block scalability.

### getClass() {#getclass}

```java
public final Class getClass()
```

**Returns:** Class

### getHardPointerToLayout() {#gethardpointertolayout}

Returns the hard pointer to layout.

```java
public final String getHardPointerToLayout()
```

**Returns:** The hard pointer to layout.

### getOriginalBlockName() {#getoriginalblockname}

Name of the original dynamic block, or real block name if it's not originated from dynamic block

```java
public final String getOriginalBlockName()
```

**Returns:** name of the original dynamic block, or real block name if it's not originated from dynamic block.

### getXDataAppName() {#getxdataappname}

Returns the xdata app name.

```java
public final String getXDataAppName()
```

**Returns:** The Xdata application name "ACAD".

### getXDataStringData() {#getxdatastringdata}

Returns the xdata string data.

```java
public final String getXDataStringData()
```

**Returns:** The Xdata string data "DesignCenter Data".

### hasAttDefs() {#hasattdefs}

Specifies the HasAttDefs.

```java
public final boolean hasAttDefs()
```

**Returns:** boolean

### hashCode() {#hashcode}

```java
public int hashCode()
```

**Returns:** int

### isAnonymous() {#isanonymous}

Returns the Anonymous.

```java
public final boolean isAnonymous()
```

**Returns:** the Anonymous.

### notify() {#notify}

```java
public final void notify()
```

### notifyAll() {#notifyall}

```java
public final void notifyAll()
```

### setAnonymous(boolean) {#setanonymous}

Sets the Anonymous.

```java
public final void setAnonymous(boolean value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | boolean | the Anonymous. |

### setAttDefs(boolean) {#setattdefs}

Sets the HasAttDefs.

```java
public final void setAttDefs(boolean value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | boolean | the HasAttDefs. |

### setBitmapPreviewData(byte[]) {#setbitmappreviewdata}

Sets the bitmap preview data.

```java
public final void setBitmapPreviewData(byte[] value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | byte[] | The bitmap preview data. |

### setBlockExplodability(short) {#setblockexplodability}

Sets the block explodability.

```java
public final void setBlockExplodability(short value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | short | The block explodability. |

### setBlockInsertionUnits(short) {#setblockinsertionunits}

Sets the block insertion units.

```java
public final void setBlockInsertionUnits(short value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | short | The block insertion units. |

### setBlockIsXRef(boolean) {#setblockisxref}

Sets the BlockIsXRef.

```java
public final void setBlockIsXRef(boolean value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | boolean | The value to set. |

### setBlockName(String) {#setblockname}

Sets the name of the block.

```java
public final void setBlockName(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | The name of the block. |

### setBlockScalability(short) {#setblockscalability}

Sets the block scalability.

```java
public final void setBlockScalability(short value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | short | The block scalability. |

### setHardPointerToLayout(String) {#sethardpointertolayout}

Sets the hard pointer to layout.

```java
public final void setHardPointerToLayout(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | The hard pointer to layout. |

### setXDataAppName(String) {#setxdataappname}

Sets the xdata app name.

```java
public final void setXDataAppName(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | The Xdata application name "ACAD". |

### setXDataStringData(String) {#setxdatastringdata}

Sets the xdata string data.

```java
public final void setXDataStringData(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | The Xdata string data "DesignCenter Data". |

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

* class [CadOwnedObjectBase](../../com.aspose.cad.fileformats.cad.cadobjects/cadownedobjectbase/)
* namespace [com.aspose.cad.fileformats.cad.cadtables](../../com.aspose.cad.fileformats.cad.cadtables/)
* assembly [Aspose.CAD](../../)

