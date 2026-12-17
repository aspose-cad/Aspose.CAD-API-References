---
title: "Projection Class"
linktitle: "Projection"
articleTitle: "Projection"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.glb.transforms.Projection class. Utility class to calculate camera matrices"
type: docs
weight: 60
url: "/java/com.aspose.cad.fileformats.glb.transforms/projection/"
keywords: "Projection, com.aspose.cad.fileformats.glb.transforms, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## Projection class

Utility class to calculate camera matrices

```java
public final class Projection
```

## Constructors

| Name | Description |
| --- | --- |
| [Projection](#constructor)() | Initializes a new instance of the Projection class. |

## Methods

| Name | Description |
| --- | --- |
| static [createOrthographicMatrix](#createorthographicmatrix)(float, float, float, float) | Calculates an orthographic projection matrix. |
| static [createPerspectiveMatrix](#createperspectivematrix)(float, float, float) |  |
| static [createPerspectiveMatrix](#createperspectivematrix_1)(float, float, float, float) | Calculates a perspective projection matrix. |
| [equals](#equals)(Object) |  |
| [getClass](#getclass)() |  |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### Projection() {#constructor}

Initializes a new instance of the Projection class.

### createOrthographicMatrix(float, float, float, float) {#createorthographicmatrix}

Calculates an orthographic projection matrix.

```java
public static Matrix4x4 createOrthographicMatrix(float xmag, float ymag, float znear, float zfar)
```

| Parameter | Type | Description |
| --- | --- | --- |
| xmag | float | Magnification in the X axis. |
| ymag | float | Magnification in the Y axis. |
| znear | float | Distance to the near pane in the Z axis. |
| zfar | float | Distance to the far plane in the Z axis. |

**Returns:** A projection matrix

### createPerspectiveMatrix(float, float, float) {#createperspectivematrix}

```java
public static Matrix4x4 createPerspectiveMatrix(float aspectRatio, float yfov, float znear)
```

| Parameter | Type | Description |
| --- | --- | --- |
| aspectRatio | float |  |
| yfov | float |  |
| znear | float |  |

**Returns:** [Matrix4x4](../../../com.aspose.cad.math/matrix4x4/)

### createPerspectiveMatrix(float, float, float, float) {#createperspectivematrix_1}

Calculates a perspective projection matrix.

```java
public static Matrix4x4 createPerspectiveMatrix(float aspectRatio, float yfov, float znear, float zfar)
```

| Parameter | Type | Description |
| --- | --- | --- |
| aspectRatio | float | The aspect ratio between horizontal and vertical. (optional) |
| yfov | float | The vertical field of view, in radians. |
| znear | float | Distance to the near pane in the Z axis. |
| zfar | float | Distance to the far plane in the Z axis. Optionally, this value can be positive infinity |

**Returns:** A projection matrix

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

* namespace [com.aspose.cad.fileformats.glb.transforms](../../com.aspose.cad.fileformats.glb.transforms/)
* assembly [Aspose.CAD](../../)

