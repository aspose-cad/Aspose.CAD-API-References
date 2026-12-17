---
title: "LightBuilder.Point Class"
linktitle: "LightBuilder.Point"
articleTitle: "LightBuilder.Point"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.glb.scenes.LightBuilder.Point class. ``"
type: docs
weight: 110
url: "/java/com.aspose.cad.fileformats.glb.scenes/lightbuilder.point/"
keywords: "LightBuilder.Point, com.aspose.cad.fileformats.glb.scenes, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## LightBuilder.Point class

``

```java
public static final class LightBuilder.Point extends LightBuilder
```

## Constructors

| Name | Description |
| --- | --- |
| [Point](#constructor)() | Initializes a new instance of the LightBuilder.Point class. |

## Methods

| Name | Description |
| --- | --- |
| [deepClone](#deepclone)() |  |
| [equals](#equals)(Object) |  |
| [getClass](#getclass)() |  |
| [getColor](../../com.aspose.cad.fileformats.glb.scenes/lightbuilder/#getcolor)() | Returns the RGB value for light's color in linear space. |
| [getExtras](../../com.aspose.cad.fileformats.glb.geometry/basebuilder/#getextras)() | Returns the custom data of this object. |
| [getIntensity](../../com.aspose.cad.fileformats.glb.scenes/lightbuilder/#getintensity)() | Returns the Brightness of light in.` ` The units that this is defined in depend on the type of light.` ` Point and spot lights use luminous intensity in candela (lm/sr) while directional lights use illuminance in lux (lm/m2) |
| static [getLocalDirection](../../com.aspose.cad.fileformats.glb.scenes/lightbuilder/#getlocaldirection)() |  |
| [getName](../../com.aspose.cad.fileformats.glb.geometry/basebuilder/#getname)() | Returns the display text name, or null. |
| [getRange](#getrange)() | Returns a Hint defining a distance cutoff at which the light's intensity may be considered to have reached zero.` ` Supported only for point and spot lights. Must be > 0.` ` When undefined, range is assumed to be infinite. |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [setColor](../../com.aspose.cad.fileformats.glb.scenes/lightbuilder/#setcolor)(Vector3) | Sets the RGB value for light's color in linear space. |
| [setExtras](../../com.aspose.cad.fileformats.glb.geometry/basebuilder/#setextras)(JsonContent) | Sets the custom data of this object. |
| [setIntensity](../../com.aspose.cad.fileformats.glb.scenes/lightbuilder/#setintensity)(float) | Sets the Brightness of light in.` ` The units that this is defined in depend on the type of light.` ` Point and spot lights use luminous intensity in candela (lm/sr) while directional lights use illuminance in lux (lm/m2) |
| [setName](../../com.aspose.cad.fileformats.glb.geometry/basebuilder/#setname)(String) | Sets the display text name, or null. |
| [setRange](#setrange)(float) | Sets a Hint defining a distance cutoff at which the light's intensity may be considered to have reached zero.` ` Supported only for point and spot lights. Must be > 0.` ` When undefined, range is assumed to be infinite. |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### Point() {#constructor}

Initializes a new instance of the LightBuilder.Point class.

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

