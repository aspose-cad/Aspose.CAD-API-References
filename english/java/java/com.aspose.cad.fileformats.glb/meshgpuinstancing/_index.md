---
title: "MeshGpuInstancing Class"
linktitle: "MeshGpuInstancing"
articleTitle: "MeshGpuInstancing"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.glb.MeshGpuInstancing class. glTF extension defines instance attributes for a node with a mesh."
type: docs
weight: 360
url: "/java/com.aspose.cad.fileformats.glb/meshgpuinstancing/"
keywords: "MeshGpuInstancing, com.aspose.cad.fileformats.glb, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## MeshGpuInstancing class

glTF extension defines instance attributes for a node with a mesh.

```java
public class MeshGpuInstancing extends ExtraProperties
```

## Methods

| Name | Description |
| --- | --- |
| [clearAccessors](#clearaccessors)() |  |
| [equals](#equals)(Object) |  |
| [getAccessor](#getaccessor)(String) |  |
| [getAccessors](#getaccessors)() |  |
| [getClass](#getclass)() |  |
| [getCount](#getcount)() | Returns a value indicating the number of instances to draw. |
| [getExtension](../../com.aspose.cad.fileformats.glb/extraproperties/#getextension)(Class&lt;T&gt;) |  |
| [getExtensions](../../com.aspose.cad.fileformats.glb/extraproperties/#getextensions)() | Returns a collection of [`JsonSerializable`](../../com.aspose.cad.fileformats.glb.io/jsonserializable/) instances. |
| [getExtras](../../com.aspose.cad.fileformats.glb/extraproperties/#getextras)() | Returns the extras content of this instance. |
| [getLocalMatrix](#getlocalmatrix)(int) |  |
| [getLocalTransform](#getlocaltransform)(int) |  |
| [getLocalTransforms](#getlocaltransforms)() |  |
| [getLogicalParent](#getlogicalparent)() |  |
| [getVisualParent](#getvisualparent)() |  |
| [getWorldMatrix](#getworldmatrix)(int) |  |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [removeExtensions](../../com.aspose.cad.fileformats.glb/extraproperties/#removeextensions)(T) |  |
| [removeExtensions](../../com.aspose.cad.fileformats.glb/extraproperties/#removeextensions)(Class&lt;T&gt;) |  |
| [setAccessor](#setaccessor)(String, Accessor) |  |
| [setExtension](../../com.aspose.cad.fileformats.glb/extraproperties/#setextension)(T) |  |
| [setExtras](../../com.aspose.cad.fileformats.glb/extraproperties/#setextras)(JsonContent) | Sets the extras content of this instance. |
| [toString](#tostring)() |  |
| [useExtension](../../com.aspose.cad.fileformats.glb/extraproperties/#useextension)(Class&lt;T&gt;) |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### clearAccessors() {#clearaccessors}

```java
public final void clearAccessors()
```

### equals(Object) {#equals}

```java
public boolean equals(Object arg0)
```

| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | Object |  |

**Returns:** boolean

### getAccessor(String) {#getaccessor}

```java
public final Accessor getAccessor(String attributeKey)
```

| Parameter | Type | Description |
| --- | --- | --- |
| attributeKey | String |  |

**Returns:** [Accessor](../../../com.aspose.cad.fileformats.glb/accessor/)

### getAccessors() {#getaccessors}

```java
public final com.aspose.ms.System.Collections.Generic.IGenericDictionary<String,Accessor> getAccessors()
```

**Returns:** IGenericDictionary<[String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html), [Accessor](../../../com.aspose.cad.fileformats.glb/accessor/)>

### getClass() {#getclass}

```java
public final Class getClass()
```

**Returns:** Class

### getCount() {#getcount}

Returns a value indicating the number of instances to draw.

```java
public final int getCount()
```

**Returns:** a value indicating the number of instances to draw.

### getLocalMatrix(int) {#getlocalmatrix}

```java
public final Matrix4x4 getLocalMatrix(int index)
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int |  |

**Returns:** [Matrix4x4](../../../com.aspose.cad.math/matrix4x4/)

### getLocalTransform(int) {#getlocaltransform}

```java
public final AffineTransform getLocalTransform(int index)
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int |  |

**Returns:** [AffineTransform](../../../com.aspose.cad.fileformats.glb.transforms/affinetransform/)

### getLocalTransforms() {#getlocaltransforms}

```java
public final com.aspose.ms.System.Collections.Generic.IGenericEnumerable<AffineTransform> getLocalTransforms()
```

**Returns:** IGenericEnumerable<[AffineTransform](../../../com.aspose.cad.fileformats.glb.transforms/affinetransform/)>

### getLogicalParent() {#getlogicalparent}

```java
public final JsonSerializable getLogicalParent()
```

**Returns:** [JsonSerializable](../../../com.aspose.cad.fileformats.glb.io/jsonserializable/)

### getVisualParent() {#getvisualparent}

```java
public final JsonSerializable getVisualParent()
```

**Returns:** [JsonSerializable](../../../com.aspose.cad.fileformats.glb.io/jsonserializable/)

### getWorldMatrix(int) {#getworldmatrix}

```java
public final Matrix4x4 getWorldMatrix(int index)
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int |  |

**Returns:** [Matrix4x4](../../../com.aspose.cad.math/matrix4x4/)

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

### setAccessor(String, Accessor) {#setaccessor}

```java
public final void setAccessor(String attributeKey, Accessor accessor)
```

| Parameter | Type | Description |
| --- | --- | --- |
| attributeKey | String |  |
| accessor | Accessor |  |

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

* class [ExtraProperties](../extraproperties/)
* namespace [com.aspose.cad.fileformats.glb](../../com.aspose.cad.fileformats.glb/)
* assembly [Aspose.CAD](../../)

