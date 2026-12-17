---
title: "TextureTransform Class"
linktitle: "TextureTransform"
articleTitle: "TextureTransform"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.glb.TextureTransform class. glTF extension that enables shifting and scaling UV coordinates on a per-texture basis"
type: docs
weight: 530
url: "/java/com.aspose.cad.fileformats.glb/texturetransform/"
keywords: "TextureTransform, com.aspose.cad.fileformats.glb, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## TextureTransform class

glTF extension that enables shifting and scaling UV coordinates on a per-texture basis

```java
public final class TextureTransform extends ExtraProperties
```

## Constructors

| Name | Description |
| --- | --- |
| [TextureTransform](#constructor)() | Initializes a new instance of the TextureTransform class. |
| [TextureTransform](#constructor_1)(TextureInfo) | Initializes a new instance of the TextureTransform class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getClass](#getclass)() |  |
| [getExtension](../../com.aspose.cad.fileformats.glb/extraproperties/#getextension)(Class&lt;T&gt;) |  |
| [getExtensions](../../com.aspose.cad.fileformats.glb/extraproperties/#getextensions)() | Returns a collection of [`JsonSerializable`](../../com.aspose.cad.fileformats.glb.io/jsonserializable/) instances. |
| [getExtras](../../com.aspose.cad.fileformats.glb/extraproperties/#getextras)() | Returns the extras content of this instance. |
| [getMatrix](#getmatrix)() |  |
| [getOffset](#getoffset)() |  |
| [getRotation](#getrotation)() |  |
| [getScale](#getscale)() |  |
| [getTextureCoordinateOverride](#gettexturecoordinateoverride)() | Returns a value that overrides `TextureInfo.TextureCoordinate`(`TextureInfo.getTextureCoordinate()`/`TextureInfo.setTextureCoordinate(int)`) if supplied, and if this extension is supported. |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [removeExtensions](../../com.aspose.cad.fileformats.glb/extraproperties/#removeextensions)(T) |  |
| [removeExtensions](../../com.aspose.cad.fileformats.glb/extraproperties/#removeextensions)(Class&lt;T&gt;) |  |
| [setExtension](../../com.aspose.cad.fileformats.glb/extraproperties/#setextension)(T) |  |
| [setExtras](../../com.aspose.cad.fileformats.glb/extraproperties/#setextras)(JsonContent) | Sets the extras content of this instance. |
| [setOffset](#setoffset)(Vector2) |  |
| [setRotation](#setrotation)(float) |  |
| [setScale](#setscale)(Vector2) |  |
| [setTextureCoordinateOverride](#settexturecoordinateoverride)(Nullable&lt;Integer&gt;) | Sets a value that overrides `TextureInfo.TextureCoordinate`(`TextureInfo.getTextureCoordinate()`/`TextureInfo.setTextureCoordinate(int)`) if supplied, and if this extension is supported. |
| [toString](#tostring)() |  |
| [useExtension](../../com.aspose.cad.fileformats.glb/extraproperties/#useextension)(Class&lt;T&gt;) |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### TextureTransform() {#constructor}

Initializes a new instance of the TextureTransform class.

### TextureTransform(TextureInfo) {#constructor_1}

Initializes a new instance of the TextureTransform class.

| Parameter | Type | Description |
| --- | --- | --- |
| parent | TextureInfo |  |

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

### getMatrix() {#getmatrix}

```java
public Matrix3x2 getMatrix()
```

**Returns:** [Matrix3x2](../../../com.aspose.cad.math/matrix3x2/)

### getOffset() {#getoffset}

```java
public Vector2 getOffset()
```

**Returns:** [Vector2](../../../com.aspose.cad.math/vector2/)

### getRotation() {#getrotation}

```java
public float getRotation()
```

**Returns:** float

### getScale() {#getscale}

```java
public Vector2 getScale()
```

**Returns:** [Vector2](../../../com.aspose.cad.math/vector2/)

### getTextureCoordinateOverride() {#gettexturecoordinateoverride}

Returns a value that overrides `TextureInfo.TextureCoordinate`(`TextureInfo.getTextureCoordinate()`/`TextureInfo.setTextureCoordinate(int)`) if supplied, and if this extension is supported.

```java
public com.aspose.ms.System.Nullable<Integer> getTextureCoordinateOverride()
```

**Returns:** a value that overrides `TextureInfo.TextureCoordinate`(`TextureInfo.getTextureCoordinate()`/`TextureInfo.setTextureCoordinate(int)`) if supplied, and if this extension is supported.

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

### setOffset(Vector2) {#setoffset}

```java
public void setOffset(Vector2 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Vector2 |  |

### setRotation(float) {#setrotation}

```java
public void setRotation(float value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | float |  |

### setScale(Vector2) {#setscale}

```java
public void setScale(Vector2 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Vector2 |  |

### setTextureCoordinateOverride(Nullable&lt;Integer&gt;) {#settexturecoordinateoverride}

Sets a value that overrides `TextureInfo.TextureCoordinate`(`TextureInfo.getTextureCoordinate()`/`TextureInfo.setTextureCoordinate(int)`) if supplied, and if this extension is supported.

```java
public void setTextureCoordinateOverride(com.aspose.ms.System.Nullable<Integer> value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Nullable<Integer> | a value that overrides `TextureInfo.TextureCoordinate`(`TextureInfo.getTextureCoordinate()`/`TextureInfo.setTextureCoordinate(int)`) if supplied, and if this extension is supported. |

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

