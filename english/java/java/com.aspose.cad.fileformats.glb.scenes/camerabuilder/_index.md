---
title: "CameraBuilder Class"
linktitle: "CameraBuilder"
articleTitle: "CameraBuilder"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.glb.scenes.CameraBuilder class. Represents an camera object. Derived types are:` ` - CameraBuilder.Orthographic` ` - CameraBuilder..."
type: docs
weight: 20
url: "/java/com.aspose.cad.fileformats.glb.scenes/camerabuilder/"
keywords: "CameraBuilder, com.aspose.cad.fileformats.glb.scenes, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## CameraBuilder class

Represents an camera object.

Derived types are:`
`
- [`CameraBuilder.Orthographic`](../camerabuilder.orthographic/)`
`
- [`CameraBuilder.Perspective`](../camerabuilder.perspective/)`
`

```java
public abstract class CameraBuilder extends BaseBuilder
```

## Methods

| Name | Description |
| --- | --- |
| abstract [deepClone](#deepclone)() |  |
| [equals](#equals)(Object) |  |
| [getClass](#getclass)() |  |
| [getExtras](../../com.aspose.cad.fileformats.glb.geometry/basebuilder/#getextras)() | Returns the custom data of this object. |
| static [getLocalDirection](#getlocaldirection)() |  |
| [getMatrix_Rename_Namesake](#getmatrix_rename_namesake)() | Returns the projection matrix for the camera parameters. |
| [getName](../../com.aspose.cad.fileformats.glb.geometry/basebuilder/#getname)() | Returns the display text name, or null. |
| [getZFar](#getzfar)() | Returns the far plane distance in the Z axis. |
| [getZNear](#getznear)() | Returns the near plane distance in the Z axis. |
| [hashCode](#hashcode)() |  |
| [isValid](#isvalid)() | Returns a value indicating whether the camera parameters are correct. |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [setExtras](../../com.aspose.cad.fileformats.glb.geometry/basebuilder/#setextras)(JsonContent) | Sets the custom data of this object. |
| [setName](../../com.aspose.cad.fileformats.glb.geometry/basebuilder/#setname)(String) | Sets the display text name, or null. |
| [setZFar](#setzfar)(float) | Sets the far plane distance in the Z axis. |
| [setZNear](#setznear)(float) | Sets the near plane distance in the Z axis. |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

## Other Members

| Name | Description |
| --- | --- |
| class [Orthographic](../../com.aspose.cad.fileformats.glb.scenes/camerabuilder.orthographic) | `` |
| class [Perspective](../../com.aspose.cad.fileformats.glb.scenes/camerabuilder.perspective) | `` |

### deepClone() {#deepclone}

```java
public abstract CameraBuilder deepClone()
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

### getClass() {#getclass}

```java
public final Class getClass()
```

**Returns:** Class

### getLocalDirection() {#getlocaldirection}

```java
public static Vector3 getLocalDirection()
```

**Returns:** [Vector3](../../../com.aspose.cad.math/vector3/)

### getMatrix_Rename_Namesake() {#getmatrix_rename_namesake}

Returns the projection matrix for the camera parameters.

```java
public final Matrix4x4 getMatrix_Rename_Namesake()
```

**Returns:** the projection matrix for the camera parameters.

### getZFar() {#getzfar}

Returns the far plane distance in the Z axis.

```java
public final float getZFar()
```

**Returns:** the far plane distance in the Z axis.

### getZNear() {#getznear}

Returns the near plane distance in the Z axis.

```java
public final float getZNear()
```

**Returns:** the near plane distance in the Z axis.

### hashCode() {#hashcode}

```java
public int hashCode()
```

**Returns:** int

### isValid() {#isvalid}

Returns a value indicating whether the camera parameters are correct.

```java
public final boolean isValid()
```

**Returns:** a value indicating whether the camera parameters are correct.

### notify() {#notify}

```java
public final void notify()
```

### notifyAll() {#notifyall}

```java
public final void notifyAll()
```

### setZFar(float) {#setzfar}

Sets the far plane distance in the Z axis.

```java
public final void setZFar(float value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | float | the far plane distance in the Z axis. |

### setZNear(float) {#setznear}

Sets the near plane distance in the Z axis.

```java
public final void setZNear(float value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | float | the near plane distance in the Z axis. |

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

* class [BaseBuilder](../../com.aspose.cad.fileformats.glb.geometry/basebuilder/)
* namespace [com.aspose.cad.fileformats.glb.scenes](../../com.aspose.cad.fileformats.glb.scenes/)
* assembly [Aspose.CAD](../../)

