---
title: "AnimatableProperty Class"
linktitle: "AnimatableProperty"
articleTitle: "AnimatableProperty"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.glb.animations.AnimatableProperty class. Represents a property value that can be animated using `ICurveSampler{T}`. `T`: The type ..."
type: docs
weight: 20
url: "/java/com.aspose.cad.fileformats.glb.animations/animatableproperty/"
keywords: "AnimatableProperty, com.aspose.cad.fileformats.glb.animations, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## AnimatableProperty class

Represents a property value that can be animated using `ICurveSampler{T}`.

`T`: The type of the value.

```java
public class AnimatableProperty<T>
```

## Constructors

| Name | Description |
| --- | --- |
| [AnimatableProperty](#constructor)() | Initializes a new instance of the AnimatableProperty class. |
| [AnimatableProperty](#constructor_1)(Class&lt;?&gt;) | Initializes a new instance of the AnimatableProperty class. |
| [AnimatableProperty](#constructor_2)(AnimatableProperty&lt;T&gt;) | Initializes a new instance of the AnimatableProperty class. |

## Methods

| Name | Description |
| --- | --- |
| [deepClone](#deepclone)() |  |
| [equals](#equals)(Object) |  |
| [getClass](#getclass)() |  |
| [getTracks](#gettracks)() |  |
| [getValue](#getvalue)() | Returns the default value of this instance. When animations are disabled, or there's no animation track available, this will be the returned value. |
| [getValueAt](#getvalueat)(String, float) | Evaluates the value of this `AnimatableProperty{T}` at a given `offset` for a given `track`. |
| [hashCode](#hashcode)() |  |
| [isAnimated](#isanimated)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [removeTrack](#removetrack)(String) | Removes the animation `track`. |
| [setTrack](#settrack)(String, ICurveSampler&lt;T&gt;) | Assigns an animation curve to a given track. |
| [setValue](#setvalue)(T) | Sets the default value of this instance. When animations are disabled, or there's no animation track available, this will be the returned value. |
| [setValue](#setvalue_1)(float...) |  |
| [toString](#tostring)() |  |
| [useTrackBuilder](#usetrackbuilder)(String) |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### AnimatableProperty() {#constructor}

Initializes a new instance of the AnimatableProperty class.

### AnimatableProperty(Class&lt;?&gt;) {#constructor_1}

Initializes a new instance of the AnimatableProperty class.

| Parameter | Type | Description |
| --- | --- | --- |
| valueType | Class<?> |  |

### AnimatableProperty(AnimatableProperty&lt;T&gt;) {#constructor_2}

Initializes a new instance of the AnimatableProperty class.

| Parameter | Type | Description |
| --- | --- | --- |
| other | AnimatableProperty<T> |  |

### deepClone() {#deepclone}

```java
public final AnimatableProperty<T> deepClone()
```

**Returns:** [AnimatableProperty](../../com.aspose.cad.fileformats.glb.animations/animatableproperty/)<T>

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

### getTracks() {#gettracks}

```java
public final com.aspose.ms.System.Collections.Generic.IGenericDictionary<String,ICurveSampler<T>> getTracks()
```

**Returns:** IGenericDictionary<[String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html), [ICurveSampler](../../com.aspose.cad.fileformats.glb.animations/icurvesampler/)<T>>

### getValue() {#getvalue}

Returns the default value of this instance.
When animations are disabled, or there's no animation track available, this will be the returned value.

```java
public final T getValue()
```

**Returns:** the default value of this instance. When animations are disabled, or there's no animation track available, this will be the returned value.

### getValueAt(String, float) {#getvalueat}

Evaluates the value of this `AnimatableProperty{T}` at a given `offset` for a given `track`.

```java
public final T getValueAt(String track, float offset)
```

| Parameter | Type | Description |
| --- | --- | --- |
| track | String | An animation track name, or null. |
| offset | float | A time offset within the given animation track. |

**Returns:** the evaluated value from the animation `track`, or the value from
[`AnimatableProperty.getValue()`](#getvalue) when no matching track exists

### hashCode() {#hashcode}

```java
public int hashCode()
```

**Returns:** int

### isAnimated() {#isanimated}

```java
public final boolean isAnimated()
```

**Returns:** boolean

### notify() {#notify}

```java
public final void notify()
```

### notifyAll() {#notifyall}

```java
public final void notifyAll()
```

### removeTrack(String) {#removetrack}

Removes the animation `track`.

```java
public final void removeTrack(String track)
```

| Parameter | Type | Description |
| --- | --- | --- |
| track | String | The name of the track. |

### setTrack(String, ICurveSampler&lt;T&gt;) {#settrack}

Assigns an animation curve to a given track.

```java
public final void setTrack(String track, ICurveSampler<T> curve)
```

| Parameter | Type | Description |
| --- | --- | --- |
| track | String | The name of the track. |
| curve | ICurveSampler<T> | A `ICurveSampler{T}` instance which also implements `IConvertibleCurve{T}`, or null to remove a track. |

### setValue(T) {#setvalue}

Sets the default value of this instance.
When animations are disabled, or there's no animation track available, this will be the returned value.

```java
public final void setValue(T value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | T | the default value of this instance. When animations are disabled, or there's no animation track available, this will be the returned value. |

### setValue(float...) {#setvalue_1}

```java
public final void setValue(float... elements)
```

| Parameter | Type | Description |
| --- | --- | --- |
| elements | float... |  |

### toString() {#tostring}

```java
public String toString()
```

**Returns:** [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html)

### useTrackBuilder(String) {#usetrackbuilder}

```java
public final CurveBuilder<T> useTrackBuilder(String track)
```

| Parameter | Type | Description |
| --- | --- | --- |
| track | String |  |

**Returns:** [CurveBuilder](../../com.aspose.cad.fileformats.glb.animations/curvebuilder/)<T>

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

* namespace [com.aspose.cad.fileformats.glb.animations](../../com.aspose.cad.fileformats.glb.animations/)
* assembly [Aspose.CAD](../../)

