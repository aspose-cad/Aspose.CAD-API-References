---
title: "CameraBuilder.Perspective Class"
linktitle: "CameraBuilder.Perspective"
articleTitle: "CameraBuilder.Perspective"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.glb.scenes.CameraBuilder.Perspective class. ``"
type: docs
weight: 40
url: "/java/com.aspose.cad.fileformats.glb.scenes/camerabuilder.perspective/"
keywords: "CameraBuilder.Perspective, com.aspose.cad.fileformats.glb.scenes, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## CameraBuilder.Perspective class

``

```java
public static final class CameraBuilder.Perspective extends CameraBuilder
```

## Constructors

| Name | Description |
| --- | --- |
| [Perspective](#constructor)(Nullable&lt;Float&gt;, float, float) | Initializes a new instance of the CameraBuilder.Perspective class. |
| [Perspective](#constructor_1)(Nullable&lt;Float&gt;, float, float, float) | Initializes a new instance of the CameraBuilder.Perspective class. |

## Methods

| Name | Description |
| --- | --- |
| [deepClone](#deepclone)() |  |
| [equals](#equals)(Object) |  |
| [getAspectRatio](#getaspectratio)() | Returns the aspect ratio between horizontal window size and vertical window size. |
| [getClass](#getclass)() |  |
| [getExtras](../../com.aspose.cad.fileformats.glb.geometry/basebuilder/#getextras)() | Returns the custom data of this object. |
| static [getLocalDirection](../../com.aspose.cad.fileformats.glb.scenes/camerabuilder/#getlocaldirection)() |  |
| [getMatrix_Rename_Namesake](../../com.aspose.cad.fileformats.glb.scenes/camerabuilder/#getmatrix_rename_namesake)() | Returns the projection matrix for the camera parameters. |
| [getName](../../com.aspose.cad.fileformats.glb.geometry/basebuilder/#getname)() | Returns the display text name, or null. |
| [getVerticalFOV](#getverticalfov)() | Returns the vertical field of view, in radians |
| [getZFar](../../com.aspose.cad.fileformats.glb.scenes/camerabuilder/#getzfar)() | Returns the far plane distance in the Z axis. |
| [getZNear](../../com.aspose.cad.fileformats.glb.scenes/camerabuilder/#getznear)() | Returns the near plane distance in the Z axis. |
| [hashCode](#hashcode)() |  |
| [isValid](../../com.aspose.cad.fileformats.glb.scenes/camerabuilder/#isvalid)() | Returns a value indicating whether the camera parameters are correct. |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [setAspectRatio](#setaspectratio)(Nullable&lt;Float&gt;) | Sets the aspect ratio between horizontal window size and vertical window size. |
| [setExtras](../../com.aspose.cad.fileformats.glb.geometry/basebuilder/#setextras)(JsonContent) | Sets the custom data of this object. |
| [setName](../../com.aspose.cad.fileformats.glb.geometry/basebuilder/#setname)(String) | Sets the display text name, or null. |
| [setVerticalFOV](#setverticalfov)(float) | Sets the vertical field of view, in radians |
| [setZFar](../../com.aspose.cad.fileformats.glb.scenes/camerabuilder/#setzfar)(float) | Sets the far plane distance in the Z axis. |
| [setZNear](../../com.aspose.cad.fileformats.glb.scenes/camerabuilder/#setznear)(float) | Sets the near plane distance in the Z axis. |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### Perspective(Nullable&lt;Float&gt;, float, float) {#constructor}

Initializes a new instance of the CameraBuilder.Perspective class.

| Parameter | Type | Description |
| --- | --- | --- |
| aspectRatio | Nullable<Float> |  |
| fovy | float |  |
| znear | float |  |

### Perspective(Nullable&lt;Float&gt;, float, float, float) {#constructor_1}

Initializes a new instance of the CameraBuilder.Perspective class.

| Parameter | Type | Description |
| --- | --- | --- |
| aspectRatio | Nullable<Float> |  |
| fovy | float |  |
| znear | float |  |
| zfar | float |  |

### deepClone() {#deepclone}

```java
public CameraBuilder deepClone()
```

**Returns:** [CameraBuilder](../../../com.aspose.cad.fileformats.glb.scenes/camerabuilder/)

### equals(Object) {#equals}

```java
public boolean equals(Object arg0)
```

| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | Object |  |

**Returns:** boolean

### getAspectRatio() {#getaspectratio}

Returns the aspect ratio between horizontal window size and vertical window size.

```java
public com.aspose.ms.System.Nullable<Float> getAspectRatio()
```

**Returns:** the aspect ratio between horizontal window size and vertical window size.

### getClass() {#getclass}

```java
public final Class getClass()
```

**Returns:** Class

### getVerticalFOV() {#getverticalfov}

Returns the vertical field of view, in radians

```java
public float getVerticalFOV()
```

**Returns:** the vertical field of view, in radians.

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

### setAspectRatio(Nullable&lt;Float&gt;) {#setaspectratio}

Sets the aspect ratio between horizontal window size and vertical window size.

```java
public void setAspectRatio(com.aspose.ms.System.Nullable<Float> value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Nullable<Float> | the aspect ratio between horizontal window size and vertical window size. |

### setVerticalFOV(float) {#setverticalfov}

Sets the vertical field of view, in radians

```java
public void setVerticalFOV(float value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | float | the vertical field of view, in radians. |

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

* class [CameraBuilder](../camerabuilder/)
* class [CameraBuilder](../camerabuilder/)
* namespace [com.aspose.cad.fileformats.glb.scenes](../../com.aspose.cad.fileformats.glb.scenes/)
* assembly [Aspose.CAD](../../)

