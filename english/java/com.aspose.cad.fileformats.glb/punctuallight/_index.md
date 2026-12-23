---
title: "PunctualLight Class"
linktitle: "PunctualLight"
articleTitle: "PunctualLight"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.glb.PunctualLight class. A directional, point, or spot light."
type: docs
weight: 430
url: "/java/com.aspose.cad.fileformats.glb/punctuallight/"
keywords: "PunctualLight, com.aspose.cad.fileformats.glb, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## PunctualLight class

A directional, point, or spot light.

```java
public final class PunctualLight extends LogicalChildOfRoot
```

## Methods

| Name | Description |
| --- | --- |
| [_SetLogicalParent](../../com.aspose.cad.fileformats.glb/logicalchildofroot/#_setlogicalparent)(GlbData, int) |  |
| [_SetLogicalParent](../../com.aspose.cad.fileformats.glb.collections/ichildof/)(TParent, int) |  |
| [equals](#equals)(Object) |  |
| [getClass](#getclass)() |  |
| [getColor](#getcolor)() | Returns the RGB value for light's color in linear space. |
| [getExtension](../../com.aspose.cad.fileformats.glb/extraproperties/#getextension)(Class&lt;T&gt;) |  |
| [getExtensions](../../com.aspose.cad.fileformats.glb/extraproperties/#getextensions)() | Returns a collection of [`JsonSerializable`](../../com.aspose.cad.fileformats.glb.io/jsonserializable/) instances. |
| [getExtras](../../com.aspose.cad.fileformats.glb/extraproperties/#getextras)() | Returns the extras content of this instance. |
| [getInnerConeAngle](#getinnerconeangle)() | Returns the Angle, in radians, from centre of spotlight where falloff begins. Must be greater than or equal to 0 and less than outerConeAngle. |
| [getIntensity](#getintensity)() | Returns the Brightness of light in. The units that this is defined in depend on the type of light. point and spot lights use luminous intensity in candela (lm/sr) while directional lights use illuminance in lux (lm/m2) |
| [getLightType](#getlighttype)() | Returns the type of light. |
| static [getLocalDirection](#getlocaldirection)() | Returns the Local light direction. |
| [getLogicalIndex](../../com.aspose.cad.fileformats.glb/logicalchildofroot/#getlogicalindex)() | Returns the zero-based index of this object in the Logical resources of [`GlbData`](../glbdata/). |
| [getLogicalParent](../../com.aspose.cad.fileformats.glb/logicalchildofroot/#getlogicalparent)() | Returns the [`GlbData`](../glbdata/) instance that owns this object. |
| [getName](../../com.aspose.cad.fileformats.glb/logicalchildofroot/#getname)() | Returns the display text name, or null. |
| [getOuterConeAngle](#getouterconeangle)() | Returns Angle, in radians, from centre of spotlight where falloff ends. Must be greater than innerConeAngle and less than or equal to PI / 2.0. |
| [getRange](#getrange)() | Returns a Hint defining a distance cutoff at which the light's intensity may be considered to have reached zero. Supported only for point and spot lights. When undefined, range is assumed to be infinite. |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [removeExtensions](../../com.aspose.cad.fileformats.glb/extraproperties/#removeextensions)(T) |  |
| [removeExtensions](../../com.aspose.cad.fileformats.glb/extraproperties/#removeextensions)(Class&lt;T&gt;) |  |
| static [renameLogicalElements](../../com.aspose.cad.fileformats.glb/logicalchildofroot/#renamelogicalelements)(IGenericEnumerable&lt;T&gt;, String) | Renames all the unnamed and duplicate name items in the collection so all the items have a unique valid name. |
| [setColor](#setcolor)(Vector3) |  |
| [setColor](#setcolor_1)(Vector3, float) |  |
| [setColor](#setcolor_2)(Vector3, float, float) | Defines the light color, intensity and range for the current `PunctualLight`. |
| [setExtension](../../com.aspose.cad.fileformats.glb/extraproperties/#setextension)(T) |  |
| [setExtras](../../com.aspose.cad.fileformats.glb/extraproperties/#setextras)(JsonContent) | Sets the extras content of this instance. |
| [setIntensity](#setintensity)(float) | Sets the Brightness of light in. The units that this is defined in depend on the type of light. point and spot lights use luminous intensity in candela (lm/sr) while directional lights use illuminance in lux (lm/m2) |
| [setName](../../com.aspose.cad.fileformats.glb/logicalchildofroot/#setname)(String) | Sets the display text name, or null. |
| [setRange](#setrange)(float) | Sets a Hint defining a distance cutoff at which the light's intensity may be considered to have reached zero. Supported only for point and spot lights. When undefined, range is assumed to be infinite. |
| [setSpotCone](#setspotcone)(float, float) | Sets the cone angles for the [`PunctualLightType.Spot`](../punctuallighttype/) light. |
| [toString](#tostring)() |  |
| [useExtension](../../com.aspose.cad.fileformats.glb/extraproperties/#useextension)(Class&lt;T&gt;) |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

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
public Vector3 getColor()
```

**Returns:** the RGB value for light's color in linear space.

### getInnerConeAngle() {#getinnerconeangle}

Returns the Angle, in radians, from centre of spotlight where falloff begins.
Must be greater than or equal to 0 and less than outerConeAngle.

```java
public float getInnerConeAngle()
```

**Returns:** the Angle, in radians, from centre of spotlight where falloff begins. Must be greater than or equal to 0 and less than outerConeAngle.

### getIntensity() {#getintensity}

Returns the Brightness of light in. The units that this is defined in depend on the type of light.
point and spot lights use luminous intensity in candela (lm/sr) while directional
lights use illuminance in lux (lm/m2)

```java
public float getIntensity()
```

**Returns:** the Brightness of light in. The units that this is defined in depend on the type of light. point and spot lights use luminous intensity in candela (lm/sr) while directional lights use illuminance in lux (lm/m2).

### getLightType() {#getlighttype}

Returns the type of light.

```java
public PunctualLightType getLightType()
```

**Returns:** the type of light.

### getLocalDirection() {#getlocaldirection}

Returns the Local light direction.

For light types that have a direction (directional and spot lights),
the light's direction is defined as the 3-vector (0.0, 0.0, -1.0)

```java
public static Vector3 getLocalDirection()
```

**Returns:** the Local light direction. For light types that have a direction (directional and spot lights), the light's direction is defined as the 3-vector (0.0, 0.0, -1.0).

### getOuterConeAngle() {#getouterconeangle}

Returns Angle, in radians, from centre of spotlight where falloff ends.
Must be greater than innerConeAngle and less than or equal to PI / 2.0.

```java
public float getOuterConeAngle()
```

**Returns:** angle, in radians, from centre of spotlight where falloff ends. Must be greater than innerConeAngle and less than or equal to PI / 2.0.

### getRange() {#getrange}

Returns a Hint defining a distance cutoff at which the light's intensity may be considered
to have reached zero. Supported only for point and spot lights.
When undefined, range is assumed to be infinite.

```java
public float getRange()
```

**Returns:** a Hint defining a distance cutoff at which the light's intensity may be considered to have reached zero. Supported only for point and spot lights. When undefined, range is assumed to be infinite.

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

```java
public void setColor(Vector3 color)
```

| Parameter | Type | Description |
| --- | --- | --- |
| color | Vector3 |  |

### setColor(Vector3, float) {#setcolor_1}

```java
public void setColor(Vector3 color, float intensity)
```

| Parameter | Type | Description |
| --- | --- | --- |
| color | Vector3 |  |
| intensity | float |  |

### setColor(Vector3, float, float) {#setcolor_2}

Defines the light color, intensity and range for the current [`PunctualLight`](../punctuallight/).

```java
public void setColor(Vector3 color, float intensity, float range)
```

| Parameter | Type | Description |
| --- | --- | --- |
| color | Vector3 | RGB value for light's color in linear space. |
| intensity | float | Brightness of light in. The units that this is defined in depend on the type of light. point and spot lights use luminous intensity in candela (lm/sr) while directional lights use illuminance in lux (lm/m2) |
| range | float | Hint defining a distance cutoff at which the light's intensity may be considered to have reached zero. Supported only for point and spot lights. Must be > 0. When undefined, range is assumed to be infinite. |

### setIntensity(float) {#setintensity}

Sets the Brightness of light in. The units that this is defined in depend on the type of light.
point and spot lights use luminous intensity in candela (lm/sr) while directional
lights use illuminance in lux (lm/m2)

```java
public void setIntensity(float value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | float | the Brightness of light in. The units that this is defined in depend on the type of light. point and spot lights use luminous intensity in candela (lm/sr) while directional lights use illuminance in lux (lm/m2). |

### setRange(float) {#setrange}

Sets a Hint defining a distance cutoff at which the light's intensity may be considered
to have reached zero. Supported only for point and spot lights.
When undefined, range is assumed to be infinite.

```java
public void setRange(float value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | float | a Hint defining a distance cutoff at which the light's intensity may be considered to have reached zero. Supported only for point and spot lights. When undefined, range is assumed to be infinite. |

### setSpotCone(float, float) {#setspotcone}

Sets the cone angles for the [`PunctualLightType.Spot`](../punctuallighttype/) light.

```java
public void setSpotCone(float innerConeAngle, float outerConeAngle)
```

| Parameter | Type | Description |
| --- | --- | --- |
| innerConeAngle | float | Sets the Angle, in radians, from centre of spotlight where falloff begins. Must be greater than or equal to 0 and less than outerConeAngle. |
| outerConeAngle | float | Sets Angle, in radians, from centre of spotlight where falloff ends. Must be greater than innerConeAngle and less than or equal to PI / 2.0. |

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

* class [LogicalChildOfRoot](../logicalchildofroot/)
* namespace [com.aspose.cad.fileformats.glb](../../com.aspose.cad.fileformats.glb/)
* assembly [Aspose.CAD](../../)

