---
title: "LightBuilder.Spot Class"
linktitle: "LightBuilder.Spot"
articleTitle: "LightBuilder.Spot"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.glb.scenes.LightBuilder.Spot class. ``"
type: docs
weight: 120
url: "/java/com.aspose.cad.fileformats.glb.scenes/lightbuilder.spot/"
keywords: "LightBuilder.Spot, com.aspose.cad.fileformats.glb.scenes, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## LightBuilder.Spot class

``

```java
public static final class LightBuilder.Spot extends LightBuilder
```

## Constructors

| Name | Description |
| --- | --- |
| [Spot](#constructor)() | Initializes a new instance of the LightBuilder.Spot class. |

## Methods

| Name | Description |
| --- | --- |
| [deepClone](#deepclone)() |  |
| [equals](#equals)(Object) |  |
| [getClass](#getclass)() |  |
| [getColor](../../com.aspose.cad.fileformats.glb.scenes/lightbuilder/#getcolor)() | Returns the RGB value for light's color in linear space. |
| [getExtras](../../com.aspose.cad.fileformats.glb.geometry/basebuilder/#getextras)() | Returns the custom data of this object. |
| [getInnerConeAngle](#getinnerconeangle)() | Returns the Angle, in radians, from centre of spotlight where falloff begins.` ` Must be greater than or equal to 0 and less than outerConeAngle. |
| [getIntensity](../../com.aspose.cad.fileformats.glb.scenes/lightbuilder/#getintensity)() | Returns the Brightness of light in.` ` The units that this is defined in depend on the type of light.` ` Point and spot lights use luminous intensity in candela (lm/sr) while directional lights use illuminance in lux (lm/m2) |
| static [getLocalDirection](../../com.aspose.cad.fileformats.glb.scenes/lightbuilder/#getlocaldirection)() |  |
| [getName](../../com.aspose.cad.fileformats.glb.geometry/basebuilder/#getname)() | Returns the display text name, or null. |
| [getOuterConeAngle](#getouterconeangle)() | Returns Angle, in radians, from centre of spotlight where falloff ends.` ` Must be greater than innerConeAngle and less than or equal to PI / 2.0. |
| [getRange](#getrange)() | Returns a Hint defining a distance cutoff at which the light's intensity may be considered to have reached zero.` ` Supported only for point and spot lights. Must be > 0.` ` When undefined, range is assumed to be infinite. |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [setColor](../../com.aspose.cad.fileformats.glb.scenes/lightbuilder/#setcolor)(Vector3) | Sets the RGB value for light's color in linear space. |
| [setExtras](../../com.aspose.cad.fileformats.glb.geometry/basebuilder/#setextras)(JsonContent) | Sets the custom data of this object. |
| [setInnerConeAngle](#setinnerconeangle)(float) | Sets the Angle, in radians, from centre of spotlight where falloff begins.` ` Must be greater than or equal to 0 and less than outerConeAngle. |
| [setIntensity](../../com.aspose.cad.fileformats.glb.scenes/lightbuilder/#setintensity)(float) | Sets the Brightness of light in.` ` The units that this is defined in depend on the type of light.` ` Point and spot lights use luminous intensity in candela (lm/sr) while directional lights use illuminance in lux (lm/m2) |
| [setName](../../com.aspose.cad.fileformats.glb.geometry/basebuilder/#setname)(String) | Sets the display text name, or null. |
| [setOuterConeAngle](#setouterconeangle)(float) | Sets Angle, in radians, from centre of spotlight where falloff ends.` ` Must be greater than innerConeAngle and less than or equal to PI / 2.0. |
| [setRange](#setrange)(float) | Sets a Hint defining a distance cutoff at which the light's intensity may be considered to have reached zero.` ` Supported only for point and spot lights. Must be > 0.` ` When undefined, range is assumed to be infinite. |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### Spot() {#constructor}

Initializes a new instance of the LightBuilder.Spot class.

### deepClone() {#deepclone}

```java
public LightBuilder deepClone()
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

### getInnerConeAngle() {#getinnerconeangle}

Returns the Angle, in radians, from centre of spotlight where falloff begins.`
`
Must be greater than or equal to 0 and less than outerConeAngle.

```java
public float getInnerConeAngle()
```

**Returns:** the Angle, in radians, from centre of spotlight where falloff begins. Must be greater than or equal to 0 and less than outerConeAngle.

### getOuterConeAngle() {#getouterconeangle}

Returns Angle, in radians, from centre of spotlight where falloff ends.`
`
Must be greater than innerConeAngle and less than or equal to PI / 2.0.

```java
public float getOuterConeAngle()
```

**Returns:** angle, in radians, from centre of spotlight where falloff ends. Must be greater than innerConeAngle and less than or equal to PI / 2.0.

### getRange() {#getrange}

Returns a Hint defining a distance cutoff at which the
light's intensity may be considered to have reached zero.`
`
Supported only for point and spot lights. Must be > 0.`
`
When undefined, range is assumed to be infinite.

```java
public float getRange()
```

**Returns:** a Hint defining a distance cutoff at which the light's intensity may be considered to have reached zero. Supported only for point and spot lights. Must be > 0. When undefined, range is assumed to be infinite.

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

### setInnerConeAngle(float) {#setinnerconeangle}

Sets the Angle, in radians, from centre of spotlight where falloff begins.`
`
Must be greater than or equal to 0 and less than outerConeAngle.

```java
public void setInnerConeAngle(float value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | float | the Angle, in radians, from centre of spotlight where falloff begins. Must be greater than or equal to 0 and less than outerConeAngle. |

### setOuterConeAngle(float) {#setouterconeangle}

Sets Angle, in radians, from centre of spotlight where falloff ends.`
`
Must be greater than innerConeAngle and less than or equal to PI / 2.0.

```java
public void setOuterConeAngle(float value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | float | angle, in radians, from centre of spotlight where falloff ends. Must be greater than innerConeAngle and less than or equal to PI / 2.0. |

### setRange(float) {#setrange}

Sets a Hint defining a distance cutoff at which the
light's intensity may be considered to have reached zero.`
`
Supported only for point and spot lights. Must be > 0.`
`
When undefined, range is assumed to be infinite.

```java
public void setRange(float value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | float | a Hint defining a distance cutoff at which the light's intensity may be considered to have reached zero. Supported only for point and spot lights. Must be > 0. When undefined, range is assumed to be infinite. |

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

* class [LightBuilder](../lightbuilder/)
* class [LightBuilder](../lightbuilder/)
* namespace [com.aspose.cad.fileformats.glb.scenes](../../com.aspose.cad.fileformats.glb.scenes/)
* assembly [Aspose.CAD](../../)

