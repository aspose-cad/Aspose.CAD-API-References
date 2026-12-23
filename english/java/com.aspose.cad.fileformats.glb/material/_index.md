---
title: "Material Class"
linktitle: "Material"
articleTitle: "Material"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.glb.Material class. The material appearance of a primitive."
type: docs
weight: 330
url: "/java/com.aspose.cad.fileformats.glb/material/"
keywords: "Material, com.aspose.cad.fileformats.glb, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## Material class

The material appearance of a primitive.

```java
public final class Material extends LogicalChildOfRoot
```

## Constructors

| Name | Description |
| --- | --- |
| [Material](#constructor)() | Initializes a new instance of the Material class. |

## Methods

| Name | Description |
| --- | --- |
| [_SetLogicalParent](../../com.aspose.cad.fileformats.glb/logicalchildofroot/#_setlogicalparent)(GlbData, int) |  |
| [_SetLogicalParent](../../com.aspose.cad.fileformats.glb.collections/ichildof/)(TParent, int) |  |
| [equals](#equals)(Object) |  |
| [equals](#equals_1)(Object) |  |
| [findChannel](#findchannel)(String) | Finds an instance of [`MaterialChannel`](../materialchannel/) |
| [getAlpha](#getalpha)() | Returns the [`AlphaMode`](../alphamode/). |
| [getAlphaCutoff](#getalphacutoff)() | Returns the `AlphaCutoff`([`Material.getAlphaCutoff()`](#getalphacutoff)/[`Material.setAlphaCutoff(float)`](#setalphacutoff)) value.` ` It needs to be used in combination with `Alpha`([`Material.getAlpha()`](#getalpha)/[`Material.setAlpha(AlphaMode)`](#setalpha)) = [`AlphaMode.MASK`](../alphamode/). |
| [getAsset](#getasset)() | Returns the asset. The material element may contain an asset element. |
| [getChannels](#getchannels)() | Returns a collection of [`MaterialChannel`](../materialchannel/) elements available in this `Material` instance. |
| [getClass](#getclass)() |  |
| [getClass](#getclass_1)() |  |
| [getDoubleSided](#getdoublesided)() | Returns a value indicating whether this `Material` will render as Double Sided.` ` Default value: `false` |
| [getExtension](../../com.aspose.cad.fileformats.glb/extraproperties/#getextension)(Class&lt;T&gt;) |  |
| [getExtensions](../../com.aspose.cad.fileformats.glb/extraproperties/#getextensions)() | Returns a collection of [`JsonSerializable`](../../com.aspose.cad.fileformats.glb.io/jsonserializable/) instances. |
| [getExtra](#getextra)() | Returns the extra. The extra element may appear any number of times. |
| [getExtras](../../com.aspose.cad.fileformats.glb/extraproperties/#getextras)() | Returns the extras content of this instance. |
| [getId](#getid)() | Returns the id. The id attribute is a text string containing the unique identifier of this element. This value must be unique within the instance document. Optional attribute. |
| [getIndexOfRefraction](#getindexofrefraction)() | Returns the index of refraction. |
| [getInstanceEffect](#getinstanceeffect)() | Returns the instance effect. The material must instance an effect. |
| [getLogicalIndex](../../com.aspose.cad.fileformats.glb/logicalchildofroot/#getlogicalindex)() | Returns the zero-based index of this object in the Logical resources of [`GlbData`](../glbdata/). |
| [getLogicalParent](../../com.aspose.cad.fileformats.glb/logicalchildofroot/#getlogicalparent)() | Returns the [`GlbData`](../glbdata/) instance that owns this object. |
| [getName](#getname)() | Returns the name. The name attribute is the text string name of this element. Optional attribute. |
| [getUnlit](#getunlit)() | Returns a value indicating whether this `Material` instance has Unlit extension. |
| [hashCode](#hashcode)() |  |
| [hashCode](#hashcode_1)() |  |
| [initializePBRMetallicRoughness](#initializepbrmetallicroughness)(String...) | Initializes this `Material` instance with PBR Metallic Roughness attributes. |
| [initializePBRSpecularGlossiness](#initializepbrspecularglossiness)() |  |
| [initializePBRSpecularGlossiness](#initializepbrspecularglossiness_1)(boolean) | Initializes this `Material` instance with PBR Specular Glossiness attributes. |
| [initializeUnlit](#initializeunlit)() | Initializes this `Material` instance with Unlit attributes. |
| [notify](#notify)() |  |
| [notify](#notify_1)() |  |
| [notifyAll](#notifyall)() |  |
| [notifyAll](#notifyall_1)() |  |
| [removeExtensions](../../com.aspose.cad.fileformats.glb/extraproperties/#removeextensions)(T) |  |
| [removeExtensions](../../com.aspose.cad.fileformats.glb/extraproperties/#removeextensions)(Class&lt;T&gt;) |  |
| static [renameLogicalElements](../../com.aspose.cad.fileformats.glb/logicalchildofroot/#renamelogicalelements)(IGenericEnumerable&lt;T&gt;, String) | Renames all the unnamed and duplicate name items in the collection so all the items have a unique valid name. |
| [setAlpha](#setalpha)(AlphaMode) | Sets the [`AlphaMode`](../alphamode/). |
| [setAlphaCutoff](#setalphacutoff)(float) | Sets the `AlphaCutoff`([`Material.getAlphaCutoff()`](#getalphacutoff)/[`Material.setAlphaCutoff(float)`](#setalphacutoff)) value.` ` It needs to be used in combination with `Alpha`([`Material.getAlpha()`](#getalpha)/[`Material.setAlpha(AlphaMode)`](#setalpha)) = [`AlphaMode.MASK`](../alphamode/). |
| [setAsset](#setasset)(Asset) | Sets the asset. The material element may contain an asset element. |
| [setDoubleSided](#setdoublesided)(boolean) | Sets a value indicating whether this `Material` will render as Double Sided.` ` Default value: `false` |
| [setExtension](../../com.aspose.cad.fileformats.glb/extraproperties/#setextension)(T) |  |
| [setExtra](#setextra)(Extra[]) | Sets the extra. The extra element may appear any number of times. |
| [setExtras](../../com.aspose.cad.fileformats.glb/extraproperties/#setextras)(JsonContent) | Sets the extras content of this instance. |
| [setId](#setid)(String) | Sets the id. The id attribute is a text string containing the unique identifier of this element. This value must be unique within the instance document. Optional attribute. |
| [setIndexOfRefraction](#setindexofrefraction)(float) | Sets the index of refraction. |
| [setInstanceEffect](#setinstanceeffect)(InstanceEffect) | Sets the instance effect. The material must instance an effect. |
| [setName](#setname)(String) | Sets the name. The name attribute is the text string name of this element. Optional attribute. |
| [toString](#tostring)() |  |
| [toString](#tostring_1)() |  |
| [useExtension](../../com.aspose.cad.fileformats.glb/extraproperties/#useextension)(Class&lt;T&gt;) |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |
| [wait](#wait_3)() |  |
| [wait](#wait_4)(long) |  |
| [wait](#wait_5)(long, int) |  |

### Material() {#constructor}

Initializes a new instance of the Material class.

### equals(Object) {#equals}

```java
public boolean equals(Object arg0)
```

| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | Object |  |

**Returns:** boolean

### equals(Object) {#equals_1}

```java
public boolean equals(Object arg0)
```

| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | Object |  |

**Returns:** boolean

### findChannel(String) {#findchannel}

Finds an instance of [`MaterialChannel`](../materialchannel/)

```java
public com.aspose.ms.System.Nullable<MaterialChannel> findChannel(String channelKey)
```

| Parameter | Type | Description |
| --- | --- | --- |
| channelKey | String | The channel key. Currently, these values are used: - "Normal" - "Occlusion" - "Emissive" - When material is `MaterialPBRMetallicRoughness`: - "BaseColor" - "MetallicRoughness" - When material is `MaterialPBRSpecularGlossiness`: - "Diffuse" - "SpecularGlossiness" |

**Returns:** A [`MaterialChannel`](../materialchannel/) structure. or null if it does not exist

### getAlpha() {#getalpha}

Returns the [`AlphaMode`](../alphamode/).

```java
public AlphaMode getAlpha()
```

**Returns:** the [`AlphaMode`](../alphamode/).

### getAlphaCutoff() {#getalphacutoff}

Returns the `AlphaCutoff`([`Material.getAlphaCutoff()`](#getalphacutoff)/[`Material.setAlphaCutoff(float)`](#setalphacutoff)) value.`
`
It needs to be used in combination with `Alpha`([`Material.getAlpha()`](#getalpha)/[`Material.setAlpha(AlphaMode)`](#setalpha)) = [`AlphaMode.MASK`](../alphamode/).

```java
public float getAlphaCutoff()
```

**Returns:** the `AlphaCutoff`([`Material.getAlphaCutoff()`](#getalphacutoff)/[`Material.setAlphaCutoff(float)`](#setalphacutoff)) value. It needs to be used in combination with `Alpha`([`Material.getAlpha()`](#getalpha)/[`Material.setAlpha(AlphaMode)`](#setalpha)) = [`AlphaMode.MASK`](../alphamode/).

### getAsset() {#getasset}

Returns the asset. The material element may contain an asset element.

```java
public final Asset getAsset()
```

**Returns:** the asset. The material element may contain an asset element.

### getChannels() {#getchannels}

Returns a collection of [`MaterialChannel`](../materialchannel/) elements available in this [`Material`](../material/) instance.

```java
public com.aspose.ms.System.Collections.Generic.IGenericEnumerable<MaterialChannel> getChannels()
```

**Returns:** a collection of [`MaterialChannel`](../materialchannel/) elements available in this [`Material`](../material/) instance.

### getClass() {#getclass}

```java
public final Class getClass()
```

**Returns:** Class

### getClass() {#getclass_1}

```java
public final Class getClass()
```

**Returns:** Class

### getDoubleSided() {#getdoublesided}

Returns a value indicating whether this [`Material`](../material/) will render as Double Sided.`
`
Default value: `false`

```java
public boolean getDoubleSided()
```

**Returns:** a value indicating whether this [`Material`](../material/) will render as Double Sided. Default value: `false`.

### getExtra() {#getextra}

Returns the extra. The extra element may appear any number of times.

```java
public final Extra[] getExtra()
```

**Returns:** the extra. The extra element may appear any number of times.

### getId() {#getid}

Returns the id. The id attribute is a text string containing the unique identifier of this element. This value must be unique within the instance document. Optional attribute.

```java
public final String getId()
```

**Returns:** the id. The id attribute is a text string containing the unique identifier of this element. This value must be unique within the instance document. Optional attribute.

### getIndexOfRefraction() {#getindexofrefraction}

Returns the index of refraction.

The index of refraction (IOR) is a measured physical number usually in the range between 1 and 2
that determines how much the path of light is bent, or refracted, when entering a material.
It also influences the ratio between reflected and transmitted light, calculated from the Fresnel equations.

This property backs KHR_Materials_IOR extension.

```java
public float getIndexOfRefraction()
```

**Returns:** the index of refraction. The index of refraction (IOR) is a measured physical number usually in the range between 1 and 2 that determines how much the path of light is bent, or refracted, when entering a material. It also influences the ratio between reflected and transmitted light, calculated from the Fresnel equations. This property backs KHR_Materials_IOR extension.

### getInstanceEffect() {#getinstanceeffect}

Returns the instance effect. The material must instance an effect.

```java
public final InstanceEffect getInstanceEffect()
```

**Returns:** the instance effect. The material must instance an effect.

### getName() {#getname}

Returns the name. The name attribute is the text string name of this element. Optional attribute.

```java
public final String getName()
```

**Returns:** the name. The name attribute is the text string name of this element. Optional attribute.

### getUnlit() {#getunlit}

Returns a value indicating whether this [`Material`](../material/) instance has Unlit extension.

```java
public boolean getUnlit()
```

**Returns:** a value indicating whether this [`Material`](../material/) instance has Unlit extension.

### hashCode() {#hashcode}

```java
public int hashCode()
```

**Returns:** int

### hashCode() {#hashcode_1}

```java
public int hashCode()
```

**Returns:** int

### initializePBRMetallicRoughness(String...) {#initializepbrmetallicroughness}

Initializes this [`Material`](../material/) instance with PBR Metallic Roughness attributes.

```java
public void initializePBRMetallicRoughness(String... extensionNames)
```

| Parameter | Type | Description |
| --- | --- | --- |
| extensionNames | String... | Extension names. Current valid names are: "ClearCoat", "Transmission", "Sheen" |

### initializePBRSpecularGlossiness() {#initializepbrspecularglossiness}

```java
public void initializePBRSpecularGlossiness()
```

### initializePBRSpecularGlossiness(boolean) {#initializepbrspecularglossiness_1}

Initializes this [`Material`](../material/) instance with PBR Specular Glossiness attributes.

```java
public void initializePBRSpecularGlossiness(boolean useFallback)
```

| Parameter | Type | Description |
| --- | --- | --- |
| useFallback | boolean | true to add a PBRMetallicRoughness fallback material. |

### initializeUnlit() {#initializeunlit}

Initializes this [`Material`](../material/) instance with Unlit attributes.

```java
public void initializeUnlit()
```

### notify() {#notify}

```java
public final void notify()
```

### notify() {#notify_1}

```java
public final void notify()
```

### notifyAll() {#notifyall}

```java
public final void notifyAll()
```

### notifyAll() {#notifyall_1}

```java
public final void notifyAll()
```

### setAlpha(AlphaMode) {#setalpha}

Sets the [`AlphaMode`](../alphamode/).

```java
public void setAlpha(AlphaMode value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | AlphaMode | the [`AlphaMode`](../alphamode/). |

### setAlphaCutoff(float) {#setalphacutoff}

Sets the `AlphaCutoff`([`Material.getAlphaCutoff()`](#getalphacutoff)/[`Material.setAlphaCutoff(float)`](#setalphacutoff)) value.`
`
It needs to be used in combination with `Alpha`([`Material.getAlpha()`](#getalpha)/[`Material.setAlpha(AlphaMode)`](#setalpha)) = [`AlphaMode.MASK`](../alphamode/).

```java
public void setAlphaCutoff(float value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | float | the `AlphaCutoff`([`Material.getAlphaCutoff()`](#getalphacutoff)/[`Material.setAlphaCutoff(float)`](#setalphacutoff)) value. It needs to be used in combination with `Alpha`([`Material.getAlpha()`](#getalpha)/[`Material.setAlpha(AlphaMode)`](#setalpha)) = [`AlphaMode.MASK`](../alphamode/). |

### setAsset(Asset) {#setasset}

Sets the asset. The material element may contain an asset element.

```java
public final void setAsset(Asset value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Asset | the asset. The material element may contain an asset element. |

### setDoubleSided(boolean) {#setdoublesided}

Sets a value indicating whether this [`Material`](../material/) will render as Double Sided.`
`
Default value: `false`

```java
public void setDoubleSided(boolean value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | boolean | a value indicating whether this `Material` will render as Double Sided. Default value: `false`. |

### setExtra(Extra[]) {#setextra}

Sets the extra. The extra element may appear any number of times.

```java
public final void setExtra(Extra[] value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Extra[] | the extra. The extra element may appear any number of times. |

### setId(String) {#setid}

Sets the id. The id attribute is a text string containing the unique identifier of this element. This value must be unique within the instance document. Optional attribute.

```java
public final void setId(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | the id. The id attribute is a text string containing the unique identifier of this element. This value must be unique within the instance document. Optional attribute. |

### setIndexOfRefraction(float) {#setindexofrefraction}

Sets the index of refraction.

The index of refraction (IOR) is a measured physical number usually in the range between 1 and 2
that determines how much the path of light is bent, or refracted, when entering a material.
It also influences the ratio between reflected and transmitted light, calculated from the Fresnel equations.

This property backs KHR_Materials_IOR extension.

```java
public void setIndexOfRefraction(float value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | float | the index of refraction. The index of refraction (IOR) is a measured physical number usually in the range between 1 and 2 that determines how much the path of light is bent, or refracted, when entering a material. It also influences the ratio between reflected and transmitted light, calculated from the Fresnel equations. This property backs KHR_Materials_IOR extension. |

### setInstanceEffect(InstanceEffect) {#setinstanceeffect}

Sets the instance effect. The material must instance an effect.

```java
public final void setInstanceEffect(InstanceEffect value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | InstanceEffect | the instance effect. The material must instance an effect. |

### setName(String) {#setname}

Sets the name. The name attribute is the text string name of this element. Optional attribute.

```java
public final void setName(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | the name. The name attribute is the text string name of this element. Optional attribute. |

### toString() {#tostring}

```java
public String toString()
```

**Returns:** [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html)

### toString() {#tostring_1}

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

### wait() {#wait_3}

```java
public final void wait()
```

### wait(long) {#wait_4}

```java
public final void wait(long arg0)
```

| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | long |  |

### wait(long, int) {#wait_5}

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

