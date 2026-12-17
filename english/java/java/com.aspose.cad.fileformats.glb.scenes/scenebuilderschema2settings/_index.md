---
title: "SceneBuilderSchema2Settings Class"
linktitle: "SceneBuilderSchema2Settings"
articleTitle: "SceneBuilderSchema2Settings"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.glb.scenes.SceneBuilderSchema2Settings class. Defines configurable options for converting SceneBuilder to GlbImage Used by SceneBu..."
type: docs
weight: 160
url: "/java/com.aspose.cad.fileformats.glb.scenes/scenebuilderschema2settings/"
keywords: "SceneBuilderSchema2Settings, com.aspose.cad.fileformats.glb.scenes, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## SceneBuilderSchema2Settings class

Defines configurable options for converting [`SceneBuilder`](../scenebuilder/) to [`GlbImage`](../../com.aspose.cad.fileformats.glb/glbimage/)

Used by [`SceneBuilder.toGltf2(SceneBuilderSchema2Settings)`](../scenebuilder/togltf2/)

```java
public class SceneBuilderSchema2Settings extends com.aspose.ms.lang.Struct<SceneBuilderSchema2Settings> implements Cloneable
```

## Constructors

| Name | Description |
| --- | --- |
| [SceneBuilderSchema2Settings](#constructor)() | Initializes a new instance of the SceneBuilderSchema2Settings class. |

## Methods

| Name | Description |
| --- | --- |
| [Clone](#clone)() |  |
| [CloneTo](#cloneto)(SceneBuilderSchema2Settings) |  |
| [clone](#clone)() |  |
| [equals](#equals)(Object) |  |
| [getClass](#getclass)() |  |
| [getCompactVertexWeights](#getcompactvertexweights)() | if meshes have Skin Weights, defines the output vertex element format:` ` - `true`: Short` ` - `false`: Float` ` |
| static [getDefault](#getdefault)() |  |
| [getGpuMeshInstancingMinCount](#getgpumeshinstancingmincount)() | determines the mínimum number mesh instances required to enable Gpu mesh instancing. |
| [getMergeBuffers](#getmergebuffers)() | Merges all the Buffer objects into a single big buffer.` ` Default value is TRUE. |
| [getUseStridedBuffers](#getusestridedbuffers)() | When true, meshes will be created using strided vertices when possible. |
| static [getWithGpuInstancing](#getwithgpuinstancing)() |  |
| [hashCode](#hashcode)() |  |
| static [isEquals](#isequals)(SceneBuilderSchema2Settings, SceneBuilderSchema2Settings) |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [setCompactVertexWeights](#setcompactvertexweights)(boolean) | if meshes have Skin Weights, defines the output vertex element format:` ` - `true`: Short` ` - `false`: Float` ` |
| [setGpuMeshInstancingMinCount](#setgpumeshinstancingmincount)(int) | determines the mínimum number mesh instances required to enable Gpu mesh instancing. |
| [setMergeBuffers](#setmergebuffers)(boolean) | Merges all the Buffer objects into a single big buffer.` ` Default value is TRUE. |
| [setUseStridedBuffers](#setusestridedbuffers)(boolean) | When true, meshes will be created using strided vertices when possible. |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### SceneBuilderSchema2Settings() {#constructor}

Initializes a new instance of the SceneBuilderSchema2Settings class.

### Clone() {#clone}

```java
public SceneBuilderSchema2Settings Clone()
```

**Returns:** [SceneBuilderSchema2Settings](../../../com.aspose.cad.fileformats.glb.scenes/scenebuilderschema2settings/)

### CloneTo(SceneBuilderSchema2Settings) {#cloneto}

```java
public void CloneTo(SceneBuilderSchema2Settings that)
```

| Parameter | Type | Description |
| --- | --- | --- |
| that | SceneBuilderSchema2Settings |  |

### clone() {#clone}

```java
public Object clone()
```

**Returns:** [Object](https://docs.oracle.com/javase/8/docs/api/java/lang/Object.html)

### equals(Object) {#equals}

```java
public boolean equals(Object obj)
```

| Parameter | Type | Description |
| --- | --- | --- |
| obj | Object |  |

**Returns:** boolean

### getClass() {#getclass}

```java
public final Class getClass()
```

**Returns:** Class

### getCompactVertexWeights() {#getcompactvertexweights}

if meshes have Skin Weights, defines the output vertex element format:`
`
- `true`: Short`
`
- `false`: Float`
`

```java
public final boolean getCompactVertexWeights()
```

**Returns:** if meshes have Skin Weights, defines the output vertex element format: - `true`: Short - `false`: Float.

### getDefault() {#getdefault}

```java
public static SceneBuilderSchema2Settings getDefault()
```

**Returns:** [SceneBuilderSchema2Settings](../../../com.aspose.cad.fileformats.glb.scenes/scenebuilderschema2settings/)

### getGpuMeshInstancingMinCount() {#getgpumeshinstancingmincount}

determines the mínimum number mesh instances required to enable Gpu mesh instancing.

Set to `int.MaxValue` to disable gpu instancing.

If set to a small value like 10, any mesh instance collection smaller than this will be instantiated
using individual nodes, otherwise it will use Gpu Instancing extension.

```java
public final int getGpuMeshInstancingMinCount()
```

**Returns:** determines the mínimum number mesh instances required to enable Gpu mesh instancing. Set to `int.MaxValue` to disable gpu instancing. If set to a small value like 10, any mesh instance collection smaller than this will be instantiated using individual nodes, otherwise it will use Gpu Instancing extension.

### getMergeBuffers() {#getmergebuffers}

Merges all the Buffer objects into a single big buffer.`
`
Default value is TRUE.

```java
public final boolean getMergeBuffers()
```

**Returns:** merges all the Buffer objects into a single big buffer. Default value is TRUE.

### getUseStridedBuffers() {#getusestridedbuffers}

When true, meshes will be created using strided vertices when possible.

this option is not taken into account by meshes with morph targets.

```java
public final boolean getUseStridedBuffers()
```

**Returns:** when true, meshes will be created using strided vertices when possible. this option is not taken into account by meshes with morph targets.

### getWithGpuInstancing() {#getwithgpuinstancing}

```java
public static SceneBuilderSchema2Settings getWithGpuInstancing()
```

**Returns:** [SceneBuilderSchema2Settings](../../../com.aspose.cad.fileformats.glb.scenes/scenebuilderschema2settings/)

### hashCode() {#hashcode}

```java
public int hashCode()
```

**Returns:** int

### isEquals(SceneBuilderSchema2Settings, SceneBuilderSchema2Settings) {#isequals}

```java
public static boolean isEquals(SceneBuilderSchema2Settings obj1, SceneBuilderSchema2Settings obj2)
```

| Parameter | Type | Description |
| --- | --- | --- |
| obj1 | SceneBuilderSchema2Settings |  |
| obj2 | SceneBuilderSchema2Settings |  |

**Returns:** boolean

### notify() {#notify}

```java
public final void notify()
```

### notifyAll() {#notifyall}

```java
public final void notifyAll()
```

### setCompactVertexWeights(boolean) {#setcompactvertexweights}

if meshes have Skin Weights, defines the output vertex element format:`
`
- `true`: Short`
`
- `false`: Float`
`

```java
public final void setCompactVertexWeights(boolean value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | boolean | if meshes have Skin Weights, defines the output vertex element format: - `true`: Short - `false`: Float. |

### setGpuMeshInstancingMinCount(int) {#setgpumeshinstancingmincount}

determines the mínimum number mesh instances required to enable Gpu mesh instancing.

Set to `int.MaxValue` to disable gpu instancing.

If set to a small value like 10, any mesh instance collection smaller than this will be instantiated
using individual nodes, otherwise it will use Gpu Instancing extension.

```java
public final void setGpuMeshInstancingMinCount(int value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int | determines the mínimum number mesh instances required to enable Gpu mesh instancing. Set to `int.MaxValue` to disable gpu instancing. If set to a small value like 10, any mesh instance collection smaller than this will be instantiated using individual nodes, otherwise it will use Gpu Instancing extension. |

### setMergeBuffers(boolean) {#setmergebuffers}

Merges all the Buffer objects into a single big buffer.`
`
Default value is TRUE.

```java
public final void setMergeBuffers(boolean value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | boolean | merges all the Buffer objects into a single big buffer. Default value is TRUE. |

### setUseStridedBuffers(boolean) {#setusestridedbuffers}

When true, meshes will be created using strided vertices when possible.

this option is not taken into account by meshes with morph targets.

```java
public final void setUseStridedBuffers(boolean value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | boolean | when true, meshes will be created using strided vertices when possible. this option is not taken into account by meshes with morph targets. |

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

* namespace [com.aspose.cad.fileformats.glb.scenes](../../com.aspose.cad.fileformats.glb.scenes/)
* assembly [Aspose.CAD](../../)

