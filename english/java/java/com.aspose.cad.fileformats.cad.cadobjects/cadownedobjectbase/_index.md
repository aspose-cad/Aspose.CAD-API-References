---
title: "CadOwnedObjectBase Class"
linktitle: "CadOwnedObjectBase"
articleTitle: "CadOwnedObjectBase"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.cad.cadobjects.CadOwnedObjectBase class. The Cad base owned object."
type: docs
weight: 1030
url: "/java/com.aspose.cad.fileformats.cad.cadobjects/cadownedobjectbase/"
keywords: "CadOwnedObjectBase, com.aspose.cad.fileformats.cad.cadobjects, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## CadOwnedObjectBase class

The Cad base owned object.

```java
public abstract class CadOwnedObjectBase extends CadObjectBase
```

## Constructors

| Name | Description |
| --- | --- |
| [CadOwnedObjectBase](#constructor)() | Initializes a new instance of the `CadOwnedObjectBase` class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getApplicationCodesContainer](../../com.aspose.cad.fileformats.cad.cadobjects/cadobjectbase/#getapplicationcodescontainer)() | Returns the application defined codes container. |
| [getAttribute102Values](../../com.aspose.cad.fileformats.cad.cadobjects/cadobjectbase/#getattribute102values)() | Returns the attribute102 values. |
| [getAttributes](../../com.aspose.cad.fileformats.cad.cadobjects/cadobjectbase/#getattributes)() | Returns the attributes. |
| [getClass](#getclass)() |  |
| [getEmbeddedObjectsContainer](../../com.aspose.cad.fileformats.cad.cadobjects/cadobjectbase/#getembeddedobjectscontainer)() | Returns the embedded objects container. |
| [getHardOwner](#gethardowner)() | Returns the hard owner. |
| [getNumreactors](#getnumreactors)() | The Numreactors. |
| [getObjectHandle](../../com.aspose.cad.fileformats.cad.cadobjects/cadobjectbase/#getobjecthandle)() | Returns the object handle. |
| [getReactors](#getreactors)() | Get or sets the reactors handle. |
| [getSoftOwner](#getsoftowner)() | Returns the soft owner. |
| [getStorageFlag](#getstorageflag)() | Returns a value indicating that this entity has associated binary data in the data store. |
| [getUID](../../com.aspose.cad.fileformats.cad.cadobjects/cadobjectbase/#getuid)() | Identifier to use if object handle doesn't work. Done as method not to disturb FileComparer's property comparer |
| [getXdataContainer](../../com.aspose.cad.fileformats.cad.cadobjects/cadobjectbase/#getxdatacontainer)() | Returns the xdata container. |
| [hashCode](#hashcode)() |  |
| [isSoftOwnerSet](#issoftownerset)() | Returns a value indicating whether soft owner is set. |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [setApplicationCodesContainer](../../com.aspose.cad.fileformats.cad.cadobjects/cadobjectbase/#setapplicationcodescontainer)(CadApplicationCodesContainer) | Sets the application defined codes container. |
| [setAttribute102Values](../../com.aspose.cad.fileformats.cad.cadobjects/cadobjectbase/#setattribute102values)(List&lt;CadCodeValue&gt;) | Sets the attribute102 values. |
| [setAttributes](../../com.aspose.cad.fileformats.cad.cadobjects/cadobjectbase/#setattributes)(List&lt;CadObjectAttribute&gt;) | Sets the attributes. |
| [setEmbeddedObjectsContainer](../../com.aspose.cad.fileformats.cad.cadobjects/cadobjectbase/#setembeddedobjectscontainer)(CadEmbeddedObjectContainer) | Sets the embedded objects container. |
| [setHardOwner](#sethardowner)(String) | Sets the hard owner. |
| [setNumreactors](#setnumreactors)(int) | The Numreactors |
| [setObjectHandle](../../com.aspose.cad.fileformats.cad.cadobjects/cadobjectbase/#setobjecthandle)(String) | Sets the object handle. |
| [setReactors](#setreactors)(List&lt;String&gt;) | Get or sets the reactors handle |
| [setSoftOwner](#setsoftowner)(String) | Sets the soft owner. |
| [setStorageFlag](#setstorageflag)(boolean) | Sets a value indicating that this entity has associated binary data in the data store. |
| [setUID](../../com.aspose.cad.fileformats.cad.cadobjects/cadobjectbase/#setuid)(String) | Sets |
| [setXdataContainer](../../com.aspose.cad.fileformats.cad.cadobjects/cadobjectbase/#setxdatacontainer)(CadXdataContainer) | Sets the xdata container. |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### CadOwnedObjectBase() {#constructor}

Initializes a new instance of the [`CadOwnedObjectBase`](../cadownedobjectbase/) class.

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

### getHardOwner() {#gethardowner}

Returns the hard owner.

```java
public final String getHardOwner()
```

**Returns:** the hard owner.

### getNumreactors() {#getnumreactors}

The Numreactors.

```java
public final int getNumreactors()
```

**Returns:** the Numreactors.

### getReactors() {#getreactors}

Get or sets the reactors handle.

```java
public final List<String> getReactors()
```

**Returns:** get or sets the reactors handle.

### getSoftOwner() {#getsoftowner}

Returns the soft owner.

```java
public final String getSoftOwner()
```

**Returns:** the soft owner.

### getStorageFlag() {#getstorageflag}

Returns a value indicating that this entity has associated binary data in the data store.

```java
public boolean getStorageFlag()
```

**Returns:** if the entity has associated binary data.

### hashCode() {#hashcode}

```java
public int hashCode()
```

**Returns:** int

### isSoftOwnerSet() {#issoftownerset}

Returns a value indicating whether soft owner is set.

```java
public final boolean isSoftOwnerSet()
```

**Returns:** a value indicating whether soft owner is set.

### notify() {#notify}

```java
public final void notify()
```

### notifyAll() {#notifyall}

```java
public final void notifyAll()
```

### setHardOwner(String) {#sethardowner}

Sets the hard owner.

```java
public final void setHardOwner(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | The value to set. |

### setNumreactors(int) {#setnumreactors}

The Numreactors

```java
public final void setNumreactors(int value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int | The value to set. |

### setReactors(List&lt;String&gt;) {#setreactors}

Get or sets the reactors handle

```java
public final void setReactors(List<String> value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | List<String> | The value to set. |

### setSoftOwner(String) {#setsoftowner}

Sets the soft owner.

```java
public final void setSoftOwner(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | The value to set. |

### setStorageFlag(boolean) {#setstorageflag}

Sets a value indicating that this entity has associated binary data in the data store.

```java
public void setStorageFlag(boolean value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | boolean | if the entity has associated binary data. |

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

* class [CadObjectBase](../cadobjectbase/)
* namespace [com.aspose.cad.fileformats.cad.cadobjects](../../com.aspose.cad.fileformats.cad.cadobjects/)
* assembly [Aspose.CAD](../../)

