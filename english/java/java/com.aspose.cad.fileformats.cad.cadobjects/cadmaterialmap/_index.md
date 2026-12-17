---
title: "CadMaterialMap Class"
linktitle: "CadMaterialMap"
articleTitle: "CadMaterialMap"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.cad.cadobjects.CadMaterialMap class. Represents a material component map that defines the texture source and controls how it is pr..."
type: docs
weight: 930
url: "/java/com.aspose.cad.fileformats.cad.cadobjects/cadmaterialmap/"
keywords: "CadMaterialMap, com.aspose.cad.fileformats.cad.cadobjects, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## CadMaterialMap class

Represents a material component map that defines the texture source and controls how it is projected, tiled, and transformed on an object surface.

```java
public class CadMaterialMap
```

## Constructors

| Name | Description |
| --- | --- |
| [CadMaterialMap](#constructor)() | Initializes a new instance of the `CadMaterialMap` class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getAutoTransform](#getautotransform)() | Automatic transform mode of the mapper. Multiple values can be combined using a logical OR. |
| [getBlendFactor](#getblendfactor)() | Blend factor for the image map, between 0.0 and 1.0. |
| [getClass](#getclass)() |  |
| [getFileName](#getfilename)() | Path to the image file used as the map source. |
| [getProjection](#getprojection)() | Mapping projection used when the map is applied to a surface. |
| [getSource](#getsource)() | Data source of the material map. |
| [getTiling](#gettiling)() | Tiling method applied when the map is projected onto a surface. |
| [getTransformMatrix](#gettransformmatrix)() | Transform matrix of the mapper, stored as a flat list of 16 values. |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [setAutoTransform](#setautotransform)(Byte) | Automatic transform mode of the mapper. Multiple values can be combined using a logical OR. |
| [setBlendFactor](#setblendfactor)(Double) | Blend factor for the image map, between 0.0 and 1.0. |
| [setFileName](#setfilename)(String) | Path to the image file used as the map source. |
| [setProjection](#setprojection)(CadMaterialMapProjection) | Mapping projection used when the map is applied to a surface. |
| [setSource](#setsource)(CadMaterialMapSource) | Data source of the material map. |
| [setTiling](#settiling)(CadMaterialMapTiling) | Tiling method applied when the map is projected onto a surface. |
| [setTransformMatrix](#settransformmatrix)(List&lt;Double&gt;) | Transform matrix of the mapper, stored as a flat list of 16 values. |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

## Fields

| Name | Description |
| --- | --- |
| static IDENTITY_MATRIX | Identity transform matrix: no rotation, no scaling, no translation. Used as a fallback when `TransformMatrix`([`CadMaterialMap.getTransformMatrix()`](./gettransformmatrix/)/[`CadMaterialMap.setTransformMatrix(java.util.List)`](./settransformmatrix/)) does not contain exactly 16 values. |

### CadMaterialMap() {#constructor}

Initializes a new instance of the [`CadMaterialMap`](../cadmaterialmap/) class.

### equals(Object) {#equals}

```java
public boolean equals(Object arg0)
```

| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | Object |  |

**Returns:** boolean

### getAutoTransform() {#getautotransform}

Automatic transform mode of the mapper. Multiple values can be combined using a logical OR.

```java
public final Byte getAutoTransform()
```

**Returns:** automatic transform mode of the mapper. Multiple values can be combined using a logical OR.

### getBlendFactor() {#getblendfactor}

Blend factor for the image map, between 0.0 and 1.0.

```java
public final Double getBlendFactor()
```

**Returns:** blend factor for the image map, between 0.0 and 1.0.

### getClass() {#getclass}

```java
public final Class getClass()
```

**Returns:** Class

### getFileName() {#getfilename}

Path to the image file used as the map source.

```java
public final String getFileName()
```

**Returns:** path to the image file used as the map source.

### getProjection() {#getprojection}

Mapping projection used when the map is applied to a surface.

```java
public final CadMaterialMapProjection getProjection()
```

**Returns:** mapping projection used when the map is applied to a surface.

### getSource() {#getsource}

Data source of the material map.

```java
public final CadMaterialMapSource getSource()
```

**Returns:** data source of the material map.

### getTiling() {#gettiling}

Tiling method applied when the map is projected onto a surface.

```java
public final CadMaterialMapTiling getTiling()
```

**Returns:** tiling method applied when the map is projected onto a surface.

### getTransformMatrix() {#gettransformmatrix}

Transform matrix of the mapper, stored as a flat list of 16 values.

```java
public final List<Double> getTransformMatrix()
```

**Returns:** transform matrix of the mapper, stored as a flat list of 16 values.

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

### setAutoTransform(Byte) {#setautotransform}

Automatic transform mode of the mapper. Multiple values can be combined using a logical OR.

```java
public final void setAutoTransform(Byte value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Byte | The value to set. |

### setBlendFactor(Double) {#setblendfactor}

Blend factor for the image map, between 0.0 and 1.0.

```java
public final void setBlendFactor(Double value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Double | The value to set. |

### setFileName(String) {#setfilename}

Path to the image file used as the map source.

```java
public final void setFileName(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | The value to set. |

### setProjection(CadMaterialMapProjection) {#setprojection}

Mapping projection used when the map is applied to a surface.

```java
public final void setProjection(CadMaterialMapProjection value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | CadMaterialMapProjection | The value to set. |

### setSource(CadMaterialMapSource) {#setsource}

Data source of the material map.

```java
public final void setSource(CadMaterialMapSource value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | CadMaterialMapSource | The value to set. |

### setTiling(CadMaterialMapTiling) {#settiling}

Tiling method applied when the map is projected onto a surface.

```java
public final void setTiling(CadMaterialMapTiling value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | CadMaterialMapTiling | The value to set. |

### setTransformMatrix(List&lt;Double&gt;) {#settransformmatrix}

Transform matrix of the mapper, stored as a flat list of 16 values.

```java
public final void setTransformMatrix(List<Double> value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | List<Double> | The value to set. |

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

* namespace [com.aspose.cad.fileformats.cad.cadobjects](../../com.aspose.cad.fileformats.cad.cadobjects/)
* assembly [Aspose.CAD](../../)

