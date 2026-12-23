---
title: "CadObjectBase Class"
linktitle: "CadObjectBase"
articleTitle: "CadObjectBase"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.cad.cadobjects.CadObjectBase class. Base class for Cad objects"
type: docs
weight: 980
url: "/java/com.aspose.cad.fileformats.cad.cadobjects/cadobjectbase/"
keywords: "CadObjectBase, com.aspose.cad.fileformats.cad.cadobjects, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## CadObjectBase class

Base class for Cad objects

```java
public abstract class CadObjectBase implements ICadObjectContainer
```

## Constructors

| Name | Description |
| --- | --- |
| [CadObjectBase](#constructor)() | Initializes a new instance of the CadObjectBase class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getApplicationCodesContainer](#getapplicationcodescontainer)() | Returns the application defined codes container. |
| [getAttribute102Values](#getattribute102values)() | Returns the attribute102 values. |
| [getAttributes](#getattributes)() | Returns the attributes. |
| [getClass](#getclass)() |  |
| [getEmbeddedObjectsContainer](#getembeddedobjectscontainer)() | Returns the embedded objects container. |
| [getObjectHandle](#getobjecthandle)() | Returns the object handle. |
| [getUID](#getuid)() | Identifier to use if object handle doesn't work. Done as method not to disturb FileComparer's property comparer |
| [getXdataContainer](#getxdatacontainer)() | Returns the xdata container. |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [setApplicationCodesContainer](#setapplicationcodescontainer)(CadApplicationCodesContainer) | Sets the application defined codes container. |
| [setAttribute102Values](#setattribute102values)(List&lt;CadCodeValue&gt;) | Sets the attribute102 values. |
| [setAttributes](#setattributes)(List&lt;CadObjectAttribute&gt;) | Sets the attributes. |
| [setEmbeddedObjectsContainer](#setembeddedobjectscontainer)(CadEmbeddedObjectContainer) | Sets the embedded objects container. |
| [setObjectHandle](#setobjecthandle)(String) | Sets the object handle. |
| [setUID](#setuid)(String) | Sets |
| [setXdataContainer](#setxdatacontainer)(CadXdataContainer) | Sets the xdata container. |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### CadObjectBase() {#constructor}

Initializes a new instance of the CadObjectBase class.

### equals(Object) {#equals}

```java
public boolean equals(Object arg0)
```

| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | Object |  |

**Returns:** boolean

### getApplicationCodesContainer() {#getapplicationcodescontainer}

Returns the application defined codes container.

```java
public final CadApplicationCodesContainer getApplicationCodesContainer()
```

**Returns:** The application defined codes container.

### getAttribute102Values() {#getattribute102values}

Returns the attribute102 values.

```java
public final List<CadCodeValue> getAttribute102Values()
```

**Returns:** The attribute102 values.

### getAttributes() {#getattributes}

Returns the attributes.

```java
public final List<CadObjectAttribute> getAttributes()
```

**Returns:** The attributes.

### getClass() {#getclass}

```java
public final Class getClass()
```

**Returns:** Class

### getEmbeddedObjectsContainer() {#getembeddedobjectscontainer}

Returns the embedded objects container.

```java
public final CadEmbeddedObjectContainer getEmbeddedObjectsContainer()
```

**Returns:** the embedded objects container.

### getObjectHandle() {#getobjecthandle}

Returns the object handle.

```java
public final String getObjectHandle()
```

**Returns:** The object handle.

### getUID() {#getuid}

Identifier to use if object handle doesn't work. Done as method not to disturb FileComparer's property comparer

```java
public final String getUID()
```

**Returns:** identifier to use if object handle doesn't work. Done as method not to disturb FileComparer's property comparer.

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

### setApplicationCodesContainer(CadApplicationCodesContainer) {#setapplicationcodescontainer}

Sets the application defined codes container.

```java
public final void setApplicationCodesContainer(CadApplicationCodesContainer value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | CadApplicationCodesContainer | The application defined codes container. |

### setAttribute102Values(List&lt;CadCodeValue&gt;) {#setattribute102values}

Sets the attribute102 values.

```java
public final void setAttribute102Values(List<CadCodeValue> value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | List<CadCodeValue> | The attribute102 values. |

### setAttributes(List&lt;CadObjectAttribute&gt;) {#setattributes}

Sets the attributes.

```java
public final void setAttributes(List<CadObjectAttribute> value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | List<CadObjectAttribute> | The attributes. |

### setEmbeddedObjectsContainer(CadEmbeddedObjectContainer) {#setembeddedobjectscontainer}

Sets the embedded objects container.

```java
public final void setEmbeddedObjectsContainer(CadEmbeddedObjectContainer value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | CadEmbeddedObjectContainer | The value to set. |

### setObjectHandle(String) {#setobjecthandle}

Sets the object handle.

```java
public final void setObjectHandle(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | The object handle. |

### setUID(String) {#setuid}

Sets

```java
public final void setUID(String id)
```

| Parameter | Type | Description |
| --- | --- | --- |
| id | String |  |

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

* interface [ICadObjectContainer](../icadobjectcontainer/)
* namespace [com.aspose.cad.fileformats.cad.cadobjects](../../com.aspose.cad.fileformats.cad.cadobjects/)
* assembly [Aspose.CAD](../../)

