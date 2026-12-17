---
title: "Camera Class"
linktitle: "Camera"
articleTitle: "Camera"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.glb.Camera class. A camera's projection. A node MAY reference a camera to apply a transform to place the camera in the scene."
type: docs
weight: 130
url: "/java/com.aspose.cad.fileformats.glb/camera/"
keywords: "Camera, com.aspose.cad.fileformats.glb, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## Camera class

A camera's projection.
A node **MAY** reference a camera to apply a transform to place the camera in the scene.

```java
public final class Camera extends LogicalChildOfRoot
```

## Constructors

| Name | Description |
| --- | --- |
| [Camera](#constructor)() | Initializes a new instance of the Camera class. |

## Methods

| Name | Description |
| --- | --- |
| [_SetLogicalParent](../../com.aspose.cad.fileformats.glb/logicalchildofroot/#_setlogicalparent)(GlbData, int) |  |
| [_SetLogicalParent](../../com.aspose.cad.fileformats.glb.collections/ichildof/#_setlogicalparent)(TParent, int) |  |
| [equals](#equals)(Object) |  |
| [equals](#equals_1)(Object) |  |
| [getAsset](#getasset)() | Returns the asset. |
| [getClass](#getclass)() |  |
| [getClass](#getclass_1)() |  |
| [getExtension](../../com.aspose.cad.fileformats.glb/extraproperties/#getextension)(Class&lt;T&gt;) |  |
| [getExtensions](../../com.aspose.cad.fileformats.glb/extraproperties/#getextensions)() | Returns a collection of [`JsonSerializable`](../../com.aspose.cad.fileformats.glb.io/jsonserializable/) instances. |
| [getExtra](#getextra)() | Returns the extra. |
| [getExtras](../../com.aspose.cad.fileformats.glb/extraproperties/#getextras)() | Returns the extras content of this instance. |
| [getId](#getid)() | Returns the id. A text string containing the unique identifier of the camera element. This value must be unique within the instance document. Optional. |
| [getLogicalIndex](../../com.aspose.cad.fileformats.glb/logicalchildofroot/#getlogicalindex)() | Returns the zero-based index of this object in the Logical resources of [`GlbData`](../glbdata/). |
| [getLogicalParent](../../com.aspose.cad.fileformats.glb/logicalchildofroot/#getlogicalparent)() | Returns the [`GlbData`](../glbdata/) instance that owns this object. |
| [getMatrix](#getmatrix)() | Returns the projection matrix for the current `Settings`([`Camera.getSettings()`](./getsettings/)) |
| [getName](#getname)() | Returns the name. Optional. |
| [getOptics](#getoptics)() | Returns the optics. Describes the field of view and viewing frustum using canonical parameters. |
| [getSettings](#getsettings)() |  |
| [hashCode](#hashcode)() |  |
| [hashCode](#hashcode_1)() |  |
| [notify](#notify)() |  |
| [notify](#notify_1)() |  |
| [notifyAll](#notifyall)() |  |
| [notifyAll](#notifyall_1)() |  |
| [removeExtensions](../../com.aspose.cad.fileformats.glb/extraproperties/#removeextensions)(T) |  |
| [removeExtensions](../../com.aspose.cad.fileformats.glb/extraproperties/#removeextensions)(Class&lt;T&gt;) |  |
| static [renameLogicalElements](../../com.aspose.cad.fileformats.glb/logicalchildofroot/#renamelogicalelements)(IGenericEnumerable&lt;T&gt;, String) | Renames all the unnamed and duplicate name items in the collection so all the items have a unique valid name. |
| [setAsset](#setasset)(Asset) | Sets the asset. |
| [setExtension](../../com.aspose.cad.fileformats.glb/extraproperties/#setextension)(T) |  |
| [setExtra](#setextra)(Extra[]) | Sets the extra. |
| [setExtras](../../com.aspose.cad.fileformats.glb/extraproperties/#setextras)(JsonContent) | Sets the extras content of this instance. |
| [setId](#setid)(String) | Sets the id. A text string containing the unique identifier of the camera element. This value must be unique within the instance document. Optional. |
| [setName](#setname)(String) | Sets the name. Optional. |
| [setOptics](#setoptics)(CameraOptics) | Sets the optics. Describes the field of view and viewing frustum using canonical parameters. |
| [setOrthographicMode](#setorthographicmode)(float, float, float, float) | Configures this `Camera` to use Orthographic projection. |
| [setPerspectiveMode](#setperspectivemode)(Nullable&lt;Float&gt;, float, float, float) | Configures this `Camera` to use perspective projection. |
| [toString](#tostring)() |  |
| [toString](#tostring_1)() |  |
| [useExtension](../../com.aspose.cad.fileformats.glb/extraproperties/#useextension)(Class&lt;T&gt;) |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |
| [wait](#wait_3)() |  |
| [wait](#wait_4)(long) |  |
| [wait](#wait_5)(long, int) |  |

### Camera() {#constructor}

Initializes a new instance of the Camera class.

### equals(Object) {#equals}

```java
public boolean equals(Object arg0)
```

| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | Object |  |

**Returns:** boolean

### equals(Object) {#equals_1}

```java
public boolean equals(Object arg0)
```

| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | Object |  |

**Returns:** boolean

### getAsset() {#getasset}

Returns the asset.

```java
public final Asset getAsset()
```

**Returns:** the asset.

### getClass() {#getclass}

```java
public final Class getClass()
```

**Returns:** Class

### getClass() {#getclass_1}

```java
public final Class getClass()
```

**Returns:** Class

### getExtra() {#getextra}

Returns the extra.

```java
public final Extra[] getExtra()
```

**Returns:** the extra.

### getId() {#getid}

Returns the id. A text string containing the unique identifier of the camera element. This value must be unique within the instance document. Optional.

```java
public final String getId()
```

**Returns:** the id. A text string containing the unique identifier of the camera element. This value must be unique within the instance document. Optional.

### getMatrix() {#getmatrix}

Returns the projection matrix for the current `Settings`([`Camera.getSettings()`](./getsettings/))

```java
public Matrix4x4 getMatrix()
```

**Returns:** the projection matrix for the current `Settings`([`Camera.getSettings()`](./getsettings/)).

### getName() {#getname}

Returns the name. Optional.

```java
public final String getName()
```

**Returns:** the name. Optional.

### getOptics() {#getoptics}

Returns the optics. Describes the field of view and viewing frustum using canonical parameters.

```java
public final CameraOptics getOptics()
```

**Returns:** the optics. Describes the field of view and viewing frustum using canonical parameters.

### getSettings() {#getsettings}

```java
public ICamera getSettings()
```

**Returns:** [ICamera](../../../com.aspose.cad.fileformats.glb/icamera/)

### hashCode() {#hashcode}

```java
public int hashCode()
```

**Returns:** int

### hashCode() {#hashcode_1}

```java
public int hashCode()
```

**Returns:** int

### notify() {#notify}

```java
public final void notify()
```

### notify() {#notify_1}

```java
public final void notify()
```

### notifyAll() {#notifyall}

```java
public final void notifyAll()
```

### notifyAll() {#notifyall_1}

```java
public final void notifyAll()
```

### setAsset(Asset) {#setasset}

Sets the asset.

```java
public final void setAsset(Asset value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Asset | the asset. |

### setExtra(Extra[]) {#setextra}

Sets the extra.

```java
public final void setExtra(Extra[] value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Extra[] | the extra. |

### setId(String) {#setid}

Sets the id. A text string containing the unique identifier of the camera element. This value must be unique within the instance document. Optional.

```java
public final void setId(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | the id. A text string containing the unique identifier of the camera element. This value must be unique within the instance document. Optional. |

### setName(String) {#setname}

Sets the name. Optional.

```java
public final void setName(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | the name. Optional. |

### setOptics(CameraOptics) {#setoptics}

Sets the optics. Describes the field of view and viewing frustum using canonical parameters.

```java
public final void setOptics(CameraOptics value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | CameraOptics | the optics. Describes the field of view and viewing frustum using canonical parameters. |

### setOrthographicMode(float, float, float, float) {#setorthographicmode}

Configures this [`Camera`](../camera/) to use Orthographic projection.

```java
public void setOrthographicMode(float xmag, float ymag, float znear, float zfar)
```

| Parameter | Type | Description |
| --- | --- | --- |
| xmag | float | Magnification in the X axis. |
| ymag | float | Magnification in the Y axis. |
| znear | float | Distance to the near pane in the Z axis. |
| zfar | float | Distance to the far plane in the Z axis. |

### setPerspectiveMode(Nullable&lt;Float&gt;, float, float, float) {#setperspectivemode}

Configures this [`Camera`](../camera/) to use perspective projection.

```java
public void setPerspectiveMode(com.aspose.ms.System.Nullable<Float> aspectRatio, float yfov, float znear, float zfar)
```

| Parameter | Type | Description |
| --- | --- | --- |
| aspectRatio | Nullable<Float> | The aspect ratio between horizontal and vertical. (optional) |
| yfov | float | The vertical field of view, in radians. |
| znear | float | Distance to the near pane in the Z axis. |
| zfar | float | Distance to the far plane in the Z axis. |

### toString() {#tostring}

```java
public String toString()
```

**Returns:** [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html)

### toString() {#tostring_1}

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

### wait() {#wait_3}

```java
public final void wait()
```

### wait(long) {#wait_4}

```java
public final void wait(long arg0)
```

| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | long |  |

### wait(long, int) {#wait_5}

```java
public final void wait(long arg0, int arg1)
```

| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | long |  |
| arg1 | int |  |

### See Also

* class [LogicalChildOfRoot](../logicalchildofroot/)
* namespace [com.aspose.cad.fileformats.glb](../../com.aspose.cad.fileformats.glb/)
* assembly [Aspose.CAD](../../)

