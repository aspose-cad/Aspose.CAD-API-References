---
title: "CadXRecord Class"
linktitle: "CadXRecord"
articleTitle: "CadXRecord"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.cad.cadobjects.CadXRecord class. Class describing CadXRecord"
type: docs
weight: 1460
url: "/java/com.aspose.cad.fileformats.cad.cadobjects/cadxrecord/"
keywords: "CadXRecord, com.aspose.cad.fileformats.cad.cadobjects, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## CadXRecord class

Class describing CadXRecord

```java
public class CadXRecord extends CadBaseObject
```

## Constructors

| Name | Description |
| --- | --- |
| [CadXRecord](#constructor)() | Initializes a new instance of the `CadXRecord` class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getApplicationCodesContainer](../../com.aspose.cad.fileformats.cad.cadobjects/cadobjectbase/#getapplicationcodescontainer)() | Returns the application defined codes container. |
| [getAttribute102Values](../../com.aspose.cad.fileformats.cad.cadobjects/cadobjectbase/#getattribute102values)() | Returns the attribute102 values. |
| [getAttributes](../../com.aspose.cad.fileformats.cad.cadobjects/cadobjectbase/#getattributes)() | Returns the attributes. |
| [getBinaryData310](#getbinarydata310)() | Returns the binary data 310. |
| [getBinaryData311](#getbinarydata311)() | Returns the binary data 311. |
| [getChildObjects](../../com.aspose.cad.fileformats.cad.cadobjects/cadbaseobject/#getchildobjects)() | Returns the child objects. |
| [getClass](#getclass)() |  |
| [getDuplicateCloningFlag](#getduplicatecloningflag)() | Returns the duplicate cloning flag. |
| [getEmbeddedObjectsContainer](../../com.aspose.cad.fileformats.cad.cadobjects/cadobjectbase/#getembeddedobjectscontainer)() | Returns the embedded objects container. |
| [getHardOwner](../../com.aspose.cad.fileformats.cad.cadobjects/cadownedobjectbase/#gethardowner)() | Returns the hard owner. |
| [getNumreactors](../../com.aspose.cad.fileformats.cad.cadobjects/cadownedobjectbase/#getnumreactors)() | The Numreactors. |
| [getObjectHandle](../../com.aspose.cad.fileformats.cad.cadobjects/cadobjectbase/#getobjecthandle)() | Returns the object handle. |
| [getObjects](#getobjects)() | Returns the objects. Xrecord objects are used to store and manage arbitrary data. They are composed of DXF group codes with �normal object� groups(that is, non-xdata group codes), ranging from 1 through 369 for supported ranges.This object is similar in concept to xdata but is not limited by size or order. |
| [getReactors](../../com.aspose.cad.fileformats.cad.cadobjects/cadownedobjectbase/#getreactors)() | Get or sets the reactors handle. |
| [getSoftOwner](../../com.aspose.cad.fileformats.cad.cadobjects/cadownedobjectbase/#getsoftowner)() | Returns the soft owner. |
| [getStorageFlag](../../com.aspose.cad.fileformats.cad.cadobjects/cadownedobjectbase/#getstorageflag)() | Returns a value indicating that this entity has associated binary data in the data store. |
| [getTypeName](../../com.aspose.cad.fileformats.cad.cadobjects/cadbaseobject/#gettypename)() | Returns the name of the type. |
| [getUID](../../com.aspose.cad.fileformats.cad.cadobjects/cadobjectbase/#getuid)() | Identifier to use if object handle doesn't work. Done as method not to disturb FileComparer's property comparer |
| [getXdataContainer](../../com.aspose.cad.fileformats.cad.cadobjects/cadobjectbase/#getxdatacontainer)() | Returns the xdata container. |
| [hashCode](#hashcode)() |  |
| [isSoftOwnerSet](../../com.aspose.cad.fileformats.cad.cadobjects/cadownedobjectbase/#issoftownerset)() | Returns a value indicating whether soft owner is set. |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [setApplicationCodesContainer](../../com.aspose.cad.fileformats.cad.cadobjects/cadobjectbase/#setapplicationcodescontainer)(CadApplicationCodesContainer) | Sets the application defined codes container. |
| [setAttribute102Values](../../com.aspose.cad.fileformats.cad.cadobjects/cadobjectbase/#setattribute102values)(List&lt;CadCodeValue&gt;) | Sets the attribute102 values. |
| [setAttributes](../../com.aspose.cad.fileformats.cad.cadobjects/cadobjectbase/#setattributes)(List&lt;CadObjectAttribute&gt;) | Sets the attributes. |
| [setBinaryData310](#setbinarydata310)(byte[]) | Sets the binary data 310. |
| [setBinaryData311](#setbinarydata311)(byte[]) | Sets the binary data 311. |
| [setChildObjects](../../com.aspose.cad.fileformats.cad.cadobjects/cadbaseobject/#setchildobjects)(List&lt;CadObjectBase&gt;) | Sets the child objects. |
| [setDuplicateCloningFlag](#setduplicatecloningflag)(short) | Sets the duplicate cloning flag. |
| [setEmbeddedObjectsContainer](../../com.aspose.cad.fileformats.cad.cadobjects/cadobjectbase/#setembeddedobjectscontainer)(CadEmbeddedObjectContainer) | Sets the embedded objects container. |
| [setHardOwner](../../com.aspose.cad.fileformats.cad.cadobjects/cadownedobjectbase/#sethardowner)(String) | Sets the hard owner. |
| [setNumreactors](../../com.aspose.cad.fileformats.cad.cadobjects/cadownedobjectbase/#setnumreactors)(int) | The Numreactors |
| [setObjectHandle](../../com.aspose.cad.fileformats.cad.cadobjects/cadobjectbase/#setobjecthandle)(String) | Sets the object handle. |
| [setObjects](#setobjects)(List&lt;CadCodeValue&gt;) | Sets the objects. Xrecord objects are used to store and manage arbitrary data. They are composed of DXF group codes with �normal object� groups(that is, non-xdata group codes), ranging from 1 through 369 for supported ranges.This object is similar in concept to xdata but is not limited by size or order. |
| [setReactors](../../com.aspose.cad.fileformats.cad.cadobjects/cadownedobjectbase/#setreactors)(List&lt;String&gt;) | Get or sets the reactors handle |
| [setSoftOwner](../../com.aspose.cad.fileformats.cad.cadobjects/cadownedobjectbase/#setsoftowner)(String) | Sets the soft owner. |
| [setStorageFlag](../../com.aspose.cad.fileformats.cad.cadobjects/cadownedobjectbase/#setstorageflag)(boolean) | Sets a value indicating that this entity has associated binary data in the data store. |
| [setUID](../../com.aspose.cad.fileformats.cad.cadobjects/cadobjectbase/#setuid)(String) | Sets |
| [setXdataContainer](../../com.aspose.cad.fileformats.cad.cadobjects/cadobjectbase/#setxdatacontainer)(CadXdataContainer) | Sets the xdata container. |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### CadXRecord() {#constructor}

Initializes a new instance of the [`CadXRecord`](../cadxrecord/) class.

### equals(Object) {#equals}

```java
public boolean equals(Object arg0)
```

| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | Object |  |

**Returns:** boolean

### getBinaryData310() {#getbinarydata310}

Returns the binary data 310.

```java
public final byte[] getBinaryData310()
```

**Returns:** The binary data 310.

### getBinaryData311() {#getbinarydata311}

Returns the binary data 311.

```java
public final byte[] getBinaryData311()
```

**Returns:** The binary data 311.

### getClass() {#getclass}

```java
public final Class getClass()
```

**Returns:** Class

### getDuplicateCloningFlag() {#getduplicatecloningflag}

Returns the duplicate cloning flag.

```java
public final short getDuplicateCloningFlag()
```

**Returns:** The duplicate cloning flag.

### getObjects() {#getobjects}

Returns the objects. Xrecord objects are used to store and manage arbitrary data. They are composed of DXF group codes with �normal object� groups(that is, non-xdata group codes), ranging from 1 through 369 for supported ranges.This object is similar in concept to xdata but is not limited by size or order.

```java
public final List<CadCodeValue> getObjects()
```

**Returns:** The objects.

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

### setBinaryData310(byte[]) {#setbinarydata310}

Sets the binary data 310.

```java
public final void setBinaryData310(byte[] value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | byte[] | The binary data 310. |

### setBinaryData311(byte[]) {#setbinarydata311}

Sets the binary data 311.

```java
public final void setBinaryData311(byte[] value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | byte[] | The binary data 311. |

### setDuplicateCloningFlag(short) {#setduplicatecloningflag}

Sets the duplicate cloning flag.

```java
public final void setDuplicateCloningFlag(short value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | short | The duplicate cloning flag. |

### setObjects(List&lt;CadCodeValue&gt;) {#setobjects}

Sets the objects. Xrecord objects are used to store and manage arbitrary data. They are composed of DXF group codes with �normal object� groups(that is, non-xdata group codes), ranging from 1 through 369 for supported ranges.This object is similar in concept to xdata but is not limited by size or order.

```java
public final void setObjects(List<CadCodeValue> value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | List<CadCodeValue> | The objects. |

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

* class [CadBaseObject](../cadbaseobject/)
* namespace [com.aspose.cad.fileformats.cad.cadobjects](../../com.aspose.cad.fileformats.cad.cadobjects/)
* assembly [Aspose.CAD](../../)

