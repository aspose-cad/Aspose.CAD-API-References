---
title: "TechniquePhong Class"
linktitle: "TechniquePhong"
articleTitle: "TechniquePhong"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.collada.fileparser.elements.TechniquePhong class. The technique PHONG. Produces a shaded surface where the specular reflection is ..."
type: docs
weight: 1250
url: "/java/com.aspose.cad.fileformats.collada.fileparser.elements/techniquephong/"
keywords: "TechniquePhong, com.aspose.cad.fileformats.collada.fileparser.elements, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## TechniquePhong class

The technique PHONG.
Produces a shaded surface where the specular reflection is shaded according the PHONG BRDF approximation.

```java
public class TechniquePhong extends ColladaElement
```

## Constructors

| Name | Description |
| --- | --- |
| [TechniquePhong](#constructor)() | Initializes a new instance of the TechniquePhong class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getAmbient](#getambient)() | Returns the ambient. Declares the amount of ambient light emitted from the surface of this object. |
| [getClass](#getclass)() |  |
| [getDiffuse](#getdiffuse)() | Returns the diffuse. Declares the amount of light diffusely reflected from the surface of this object. |
| [getEmission](#getemission)() | Returns the emission. Declares the amount of light emitted from the surface of this object. |
| [getIndexOfRefraction](#getindexofrefraction)() | Returns the index of refraction. Declares the index of refraction for perfectly refracted light as a single scalar index. |
| [getReflective](#getreflective)() | Returns the reflective. Declares the color of a perfect mirror reflection. |
| [getReflectivity](#getreflectivity)() | Returns the reflectivity. Declares the amount of perfect mirror reflection to be added to the reflected light as a value between 0.0 and 1.0. |
| [getShininess](#getshininess)() | Returns the shininess. Declares the specular or roughness of the specular reflection lobe. |
| [getSpecular](#getspecular)() | Returns the specular. Declares the color of light specular reflected from the surface of this object. |
| [getTransparency](#gettransparency)() | Returns the transparency. Declares the amount of perfectly refracted light added to the reflected color as a scalar value between 0.0 and 1.0. |
| [getTransparent](#gettransparent)() | Returns the transparent. Declares the color of perfectly refracted light. |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [setAmbient](#setambient)(FxCommonColorOrTexture) | Sets the ambient. Declares the amount of ambient light emitted from the surface of this object. |
| [setDiffuse](#setdiffuse)(FxCommonColorOrTexture) | Sets the diffuse. Declares the amount of light diffusely reflected from the surface of this object. |
| [setEmission](#setemission)(FxCommonColorOrTexture) | Sets the emission. Declares the amount of light emitted from the surface of this object. |
| [setIndexOfRefraction](#setindexofrefraction)(FxCommonFloatOrParameter) | Sets the index of refraction. Declares the index of refraction for perfectly refracted light as a single scalar index. |
| [setReflective](#setreflective)(FxCommonColorOrTexture) | Sets the reflective. Declares the color of a perfect mirror reflection. |
| [setReflectivity](#setreflectivity)(FxCommonFloatOrParameter) | Sets the reflectivity. Declares the amount of perfect mirror reflection to be added to the reflected light as a value between 0.0 and 1.0. |
| [setShininess](#setshininess)(FxCommonFloatOrParameter) | Sets the shininess. Declares the specular or roughness of the specular reflection lobe. |
| [setSpecular](#setspecular)(FxCommonColorOrTexture) | Sets the specular. Declares the color of light specular reflected from the surface of this object. |
| [setTransparency](#settransparency)(FxCommonFloatOrParameter) | Sets the transparency. Declares the amount of perfectly refracted light added to the reflected color as a scalar value between 0.0 and 1.0. |
| [setTransparent](#settransparent)(FxCommonTransparent) | Sets the transparent. Declares the color of perfectly refracted light. |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### TechniquePhong() {#constructor}

Initializes a new instance of the TechniquePhong class.

### equals(Object) {#equals}

```java
public boolean equals(Object arg0)
```

| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | Object |  |

**Returns:** boolean

### getAmbient() {#getambient}

Returns the ambient. Declares the amount of ambient light emitted from the surface of this object.

```java
public final FxCommonColorOrTexture getAmbient()
```

**Returns:** the ambient. Declares the amount of ambient light emitted from the surface of this object.

### getClass() {#getclass}

```java
public final Class getClass()
```

**Returns:** Class

### getDiffuse() {#getdiffuse}

Returns the diffuse. Declares the amount of light diffusely reflected from the surface of this object.

```java
public final FxCommonColorOrTexture getDiffuse()
```

**Returns:** the diffuse. Declares the amount of light diffusely reflected from the surface of this object.

### getEmission() {#getemission}

Returns the emission. Declares the amount of light emitted from the surface of this object.

```java
public final FxCommonColorOrTexture getEmission()
```

**Returns:** the emission. Declares the amount of light emitted from the surface of this object.

### getIndexOfRefraction() {#getindexofrefraction}

Returns the index of refraction. Declares the index of refraction for perfectly refracted light as a single scalar index.

```java
public final FxCommonFloatOrParameter getIndexOfRefraction()
```

**Returns:** the index of refraction. Declares the index of refraction for perfectly refracted light as a single scalar index.

### getReflective() {#getreflective}

Returns the reflective. Declares the color of a perfect mirror reflection.

```java
public final FxCommonColorOrTexture getReflective()
```

**Returns:** the reflective. Declares the color of a perfect mirror reflection.

### getReflectivity() {#getreflectivity}

Returns the reflectivity. Declares the amount of perfect mirror reflection to be added to the reflected light as a value between 0.0 and 1.0.

```java
public final FxCommonFloatOrParameter getReflectivity()
```

**Returns:** the reflectivity. Declares the amount of perfect mirror reflection to be added to the reflected light as a value between 0.0 and 1.0.

### getShininess() {#getshininess}

Returns the shininess. Declares the specular or roughness of the specular reflection lobe.

```java
public final FxCommonFloatOrParameter getShininess()
```

**Returns:** the shininess. Declares the specular or roughness of the specular reflection lobe.

### getSpecular() {#getspecular}

Returns the specular. Declares the color of light specular reflected from the surface of this object.

```java
public final FxCommonColorOrTexture getSpecular()
```

**Returns:** the specular. Declares the color of light specular reflected from the surface of this object.

### getTransparency() {#gettransparency}

Returns the transparency. Declares the amount of perfectly refracted light added to the reflected color as a scalar value between 0.0 and 1.0.

```java
public final FxCommonFloatOrParameter getTransparency()
```

**Returns:** the transparency. Declares the amount of perfectly refracted light added to the reflected color as a scalar value between 0.0 and 1.0.

### getTransparent() {#gettransparent}

Returns the transparent. Declares the color of perfectly refracted light.

```java
public final FxCommonTransparent getTransparent()
```

**Returns:** the transparent. Declares the color of perfectly refracted light.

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

### setAmbient(FxCommonColorOrTexture) {#setambient}

Sets the ambient. Declares the amount of ambient light emitted from the surface of this object.

```java
public final void setAmbient(FxCommonColorOrTexture value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | FxCommonColorOrTexture | the ambient. Declares the amount of ambient light emitted from the surface of this object. |

### setDiffuse(FxCommonColorOrTexture) {#setdiffuse}

Sets the diffuse. Declares the amount of light diffusely reflected from the surface of this object.

```java
public final void setDiffuse(FxCommonColorOrTexture value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | FxCommonColorOrTexture | the diffuse. Declares the amount of light diffusely reflected from the surface of this object. |

### setEmission(FxCommonColorOrTexture) {#setemission}

Sets the emission. Declares the amount of light emitted from the surface of this object.

```java
public final void setEmission(FxCommonColorOrTexture value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | FxCommonColorOrTexture | the emission. Declares the amount of light emitted from the surface of this object. |

### setIndexOfRefraction(FxCommonFloatOrParameter) {#setindexofrefraction}

Sets the index of refraction. Declares the index of refraction for perfectly refracted light as a single scalar index.

```java
public final void setIndexOfRefraction(FxCommonFloatOrParameter value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | FxCommonFloatOrParameter | the index of refraction. Declares the index of refraction for perfectly refracted light as a single scalar index. |

### setReflective(FxCommonColorOrTexture) {#setreflective}

Sets the reflective. Declares the color of a perfect mirror reflection.

```java
public final void setReflective(FxCommonColorOrTexture value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | FxCommonColorOrTexture | the reflective. Declares the color of a perfect mirror reflection. |

### setReflectivity(FxCommonFloatOrParameter) {#setreflectivity}

Sets the reflectivity. Declares the amount of perfect mirror reflection to be added to the reflected light as a value between 0.0 and 1.0.

```java
public final void setReflectivity(FxCommonFloatOrParameter value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | FxCommonFloatOrParameter | the reflectivity. Declares the amount of perfect mirror reflection to be added to the reflected light as a value between 0.0 and 1.0. |

### setShininess(FxCommonFloatOrParameter) {#setshininess}

Sets the shininess. Declares the specular or roughness of the specular reflection lobe.

```java
public final void setShininess(FxCommonFloatOrParameter value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | FxCommonFloatOrParameter | the shininess. Declares the specular or roughness of the specular reflection lobe. |

### setSpecular(FxCommonColorOrTexture) {#setspecular}

Sets the specular. Declares the color of light specular reflected from the surface of this object.

```java
public final void setSpecular(FxCommonColorOrTexture value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | FxCommonColorOrTexture | the specular. Declares the color of light specular reflected from the surface of this object. |

### setTransparency(FxCommonFloatOrParameter) {#settransparency}

Sets the transparency. Declares the amount of perfectly refracted light added to the reflected color as a scalar value between 0.0 and 1.0.

```java
public final void setTransparency(FxCommonFloatOrParameter value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | FxCommonFloatOrParameter | the transparency. Declares the amount of perfectly refracted light added to the reflected color as a scalar value between 0.0 and 1.0. |

### setTransparent(FxCommonTransparent) {#settransparent}

Sets the transparent. Declares the color of perfectly refracted light.

```java
public final void setTransparent(FxCommonTransparent value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | FxCommonTransparent | the transparent. Declares the color of perfectly refracted light. |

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

* class [ColladaElement](../colladaelement/)
* namespace [com.aspose.cad.fileformats.collada.fileparser.elements](../../com.aspose.cad.fileformats.collada.fileparser.elements/)
* assembly [Aspose.CAD](../../)

