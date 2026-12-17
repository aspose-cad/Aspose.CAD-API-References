---
title: "ChannelBuilder Class"
linktitle: "ChannelBuilder"
articleTitle: "ChannelBuilder"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.glb.materials.ChannelBuilder class. Represents a material channel at MaterialBuilder."
type: docs
weight: 30
url: "/java/com.aspose.cad.fileformats.glb.materials/channelbuilder/"
keywords: "ChannelBuilder, com.aspose.cad.fileformats.glb.materials, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## ChannelBuilder class

Represents a material channel at [`MaterialBuilder`](../materialbuilder/).

```java
public class ChannelBuilder
```

## Methods

| Name | Description |
| --- | --- |
| static [areEqualByContent](#areequalbycontent)(ChannelBuilder, ChannelBuilder) |  |
| [equals](#equals)(Object) |  |
| [getClass](#getclass)() |  |
| static [getContentComparer](#getcontentcomparer)() | Returns an equality comparer that deep compares the internal fields and collections. |
| static [getContentHashCode](#getcontenthashcode)(ChannelBuilder) |  |
| [getKey](#getkey)() | Returns the `ChannelBuilder` name. It must be a name of [`KnownChannel`](../knownchannel/). |
| [getParameter](#getparameter)() | Deprecated. Use .Parameters[KnownProperty] or .Parameters.CombinedVector |
| [getParameters](#getparameters)() | Returns the collection of parameters of this channel |
| [getTexture](#gettexture)() |  |
| [getValidTexture](#getvalidtexture)() |  |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [removeTexture](#removetexture)() |  |
| [setParameter](#setparameter)(Vector4) | Deprecated. Use .Parameters[KnownProperty] or .Parameters.CombinedVector |
| [toString](#tostring)() |  |
| [useTexture](#usetexture)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### areEqualByContent(ChannelBuilder, ChannelBuilder) {#areequalbycontent}

```java
public static boolean areEqualByContent(ChannelBuilder x, ChannelBuilder y)
```

| Parameter | Type | Description |
| --- | --- | --- |
| x | ChannelBuilder |  |
| y | ChannelBuilder |  |

**Returns:** boolean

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

### getContentComparer() {#getcontentcomparer}

Returns an equality comparer that deep compares the internal fields and collections.

```java
public static com.aspose.ms.System.Collections.Generic.IGenericEqualityComparer<ChannelBuilder> getContentComparer()
```

**Returns:** an equality comparer that deep compares the internal fields and collections.

### getContentHashCode(ChannelBuilder) {#getcontenthashcode}

```java
public static int getContentHashCode(ChannelBuilder x)
```

| Parameter | Type | Description |
| --- | --- | --- |
| x | ChannelBuilder |  |

**Returns:** int

### getKey() {#getkey}

Returns the [`ChannelBuilder`](../channelbuilder/) name. It must be a name of [`KnownChannel`](../knownchannel/).

```java
public final KnownChannel getKey()
```

**Returns:** the [`ChannelBuilder`](../channelbuilder/) name. It must be a name of [`KnownChannel`](../knownchannel/).

### getParameter() {#getparameter}

Deprecated. Use .Parameters[KnownProperty] or .Parameters.CombinedVector

```java
public final Vector4 getParameter()
```

**Returns:** the [`ChannelBuilder`](../channelbuilder/) parameter. Its meaning differs depending on the value of `Key`([`ChannelBuilder.getKey()`](./getkey/)).

Returns the [`ChannelBuilder`](../channelbuilder/) parameter.

Its meaning differs depending on the value of `Key`([`ChannelBuilder.getKey()`](./getkey/)).

### getParameters() {#getparameters}

Returns the collection of parameters of this channel

```java
public final MaterialValue.Collection getParameters()
```

**Returns:** the collection of parameters of this channel.

### getTexture() {#gettexture}

```java
public final TextureBuilder getTexture()
```

**Returns:** [TextureBuilder](../../../com.aspose.cad.fileformats.glb.materials/texturebuilder/)

### getValidTexture() {#getvalidtexture}

```java
public final TextureBuilder getValidTexture()
```

**Returns:** [TextureBuilder](../../../com.aspose.cad.fileformats.glb.materials/texturebuilder/)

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

### removeTexture() {#removetexture}

```java
public final void removeTexture()
```

### setParameter(Vector4) {#setparameter}

Deprecated. Use .Parameters[KnownProperty] or .Parameters.CombinedVector

```java
public final void setParameter(Vector4 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Vector4 | the `ChannelBuilder` parameter. Its meaning differs depending on the value of `Key`([`ChannelBuilder.getKey()`](./getkey/)). |

Sets the [`ChannelBuilder`](../channelbuilder/) parameter.

Its meaning differs depending on the value of `Key`([`ChannelBuilder.getKey()`](./getkey/)).

### toString() {#tostring}

```java
public String toString()
```

**Returns:** [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html)

### useTexture() {#usetexture}

```java
public final TextureBuilder useTexture()
```

**Returns:** [TextureBuilder](../../../com.aspose.cad.fileformats.glb.materials/texturebuilder/)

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

* namespace [com.aspose.cad.fileformats.glb.materials](../../com.aspose.cad.fileformats.glb.materials/)
* assembly [Aspose.CAD](../../)

