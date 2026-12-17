---
title: "LightBuilder Class"
linktitle: "LightBuilder"
articleTitle: "LightBuilder"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.glb.scenes.LightBuilder class. Represents the base class light object. Derived types are:` ` - LightBuilder.Directional` ` - Light..."
type: docs
weight: 90
url: "/java/com.aspose.cad.fileformats.glb.scenes/lightbuilder/"
keywords: "LightBuilder, com.aspose.cad.fileformats.glb.scenes, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## LightBuilder class

Represents the base class light object.

Derived types are:`
`
- [`LightBuilder.Directional`](../lightbuilder.directional/)`
`
- [`LightBuilder.Point`](../lightbuilder.point/)`
`
- [`LightBuilder.Spot`](../lightbuilder.spot/)`
`

```java
public abstract class LightBuilder extends BaseBuilder
```

## Methods

| Name | Description |
| --- | --- |
| abstract [deepClone](#deepclone)() |  |
| [equals](#equals)(Object) |  |
| [getClass](#getclass)() |  |
| [getColor](#getcolor)() | Returns the RGB value for light's color in linear space. |
| [getExtras](../../com.aspose.cad.fileformats.glb.geometry/basebuilder/#getextras)() | Returns the custom data of this object. |
| [getIntensity](#getintensity)() | Returns the Brightness of light in.` ` The units that this is defined in depend on the type of light.` ` Point and spot lights use luminous intensity in candela (lm/sr) while directional lights use illuminance in lux (lm/m2) |
| static [getLocalDirection](#getlocaldirection)() |  |
| [getName](../../com.aspose.cad.fileformats.glb.geometry/basebuilder/#getname)() | Returns the display text name, or null. |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [setColor](#setcolor)(Vector3) | Sets the RGB value for light's color in linear space. |
| [setExtras](../../com.aspose.cad.fileformats.glb.geometry/basebuilder/#setextras)(JsonContent) | Sets the custom data of this object. |
| [setIntensity](#setintensity)(float) | Sets the Brightness of light in.` ` The units that this is defined in depend on the type of light.` ` Point and spot lights use luminous intensity in candela (lm/sr) while directional lights use illuminance in lux (lm/m2) |
| [setName](../../com.aspose.cad.fileformats.glb.geometry/basebuilder/#setname)(String) | Sets the display text name, or null. |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

## Other Members

| Name | Description |
| --- | --- |
| class [Directional](../../com.aspose.cad.fileformats.glb.scenes/lightbuilder.directional) | `` |
| class [Point](../../com.aspose.cad.fileformats.glb.scenes/lightbuilder.point) | `` |
| class [Spot](../../com.aspose.cad.fileformats.glb.scenes/lightbuilder.spot) | `` |

### deepClone() {#deepclone}

```java
public abstract LightBuilder deepClone()
```

**Returns:** [LightBuilder](../../../com.aspose.cad.fileformats.glb.scenes/lightbuilder/)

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

### getColor() {#getcolor}

Returns the RGB value for light's color in linear space.

```java
public final Vector3 getColor()
```

**Returns:** the RGB value for light's color in linear space.

### getIntensity() {#getintensity}

Returns the Brightness of light in.`
`
The units that this is defined in depend on the type of light.`
`
Point and spot lights use luminous intensity in candela (lm/sr)
while directional lights use illuminance in lux (lm/m2)

```java
public final float getIntensity()
```

**Returns:** the Brightness of light in. The units that this is defined in depend on the type of light. Point and spot lights use luminous intensity in candela (lm/sr) while directional lights use illuminance in lux (lm/m2).

### getLocalDirection() {#getlocaldirection}

```java
public static Vector3 getLocalDirection()
```

**Returns:** [Vector3](../../../com.aspose.cad.math/vector3/)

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

### setColor(Vector3) {#setcolor}

Sets the RGB value for light's color in linear space.

```java
public final void setColor(Vector3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Vector3 | the RGB value for light's color in linear space. |

### setIntensity(float) {#setintensity}

Sets the Brightness of light in.`
`
The units that this is defined in depend on the type of light.`
`
Point and spot lights use luminous intensity in candela (lm/sr)
while directional lights use illuminance in lux (lm/m2)

```java
public final void setIntensity(float value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | float | the Brightness of light in. The units that this is defined in depend on the type of light. Point and spot lights use luminous intensity in candela (lm/sr) while directional lights use illuminance in lux (lm/m2). |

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

