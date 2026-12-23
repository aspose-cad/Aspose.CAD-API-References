---
title: "RuntimeOptions Class"
linktitle: "RuntimeOptions"
articleTitle: "RuntimeOptions"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.glb.runtime.RuntimeOptions class."
type: docs
weight: 80
url: "/java/com.aspose.cad.fileformats.glb.runtime/runtimeoptions/"
keywords: "RuntimeOptions, com.aspose.cad.fileformats.glb.runtime, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## RuntimeOptions class



```java
public class RuntimeOptions
```

## Constructors

| Name | Description |
| --- | --- |
| [RuntimeOptions](#constructor)() | Initializes a new instance of the RuntimeOptions class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getClass](#getclass)() |  |
| [getExtrasConverterCallback](#getextrasconvertercallback)() | Returns the custom extras converter. |
| [getGpuMeshInstancing](#getgpumeshinstancing)() | Returns a value indicating whether GPU instancing is enabled or disabled. |
| [getIsolateMemory](#getisolatememory)() | `true` if we want to copy buffers data instead of sharing it. |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [setExtrasConverterCallback](#setextrasconvertercallback)(Converter&lt;ExtraProperties,Object&gt;) | Sets the custom extras converter. |
| [setGpuMeshInstancing](#setgpumeshinstancing)(MeshInstancing) | Sets a value indicating whether GPU instancing is enabled or disabled. |
| [setIsolateMemory](#setisolatememory)(boolean) | `true` if we want to copy buffers data instead of sharing it. |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### RuntimeOptions() {#constructor}

Initializes a new instance of the RuntimeOptions class.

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

### getExtrasConverterCallback() {#getextrasconvertercallback}

Returns the custom extras converter.

```java
public final com.aspose.ms.System.Converter<ExtraProperties,Object> getExtrasConverterCallback()
```

**Returns:** the custom extras converter.

### getGpuMeshInstancing() {#getgpumeshinstancing}

Returns a value indicating whether GPU instancing is enabled or disabled.

When true, if a gltf mesh has gpu instancing elements, they will be converted`
`
internally to the runtime as `InstancedDrawableTemplate` elements.

```java
public final MeshInstancing getGpuMeshInstancing()
```

**Returns:** a value indicating whether GPU instancing is enabled or disabled. When true, if a gltf mesh has gpu instancing elements, they will be converted internally to the runtime as `InstancedDrawableTemplate` elements.

### getIsolateMemory() {#getisolatememory}

`true` if we want to copy buffers data instead of sharing it.

If we want to create a runtime representation of the model, so the garbage collector will release the source model,
we have to set this to true, so we will not use any reference to the source model.

```java
public final boolean getIsolateMemory()
```

**Returns:** `true` if we want to copy buffers data instead of sharing it. If we want to create a runtime representation of the model, so the garbage collector will release the source model, we have to set this to true, so we will not use any reference to the source model.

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

### setExtrasConverterCallback(Converter&lt;ExtraProperties,Object&gt;) {#setextrasconvertercallback}

Sets the custom extras converter.

```java
public final void setExtrasConverterCallback(com.aspose.ms.System.Converter<ExtraProperties,Object> value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Converter<ExtraProperties,Object> | the custom extras converter. |

### setGpuMeshInstancing(MeshInstancing) {#setgpumeshinstancing}

Sets a value indicating whether GPU instancing is enabled or disabled.

When true, if a gltf mesh has gpu instancing elements, they will be converted`
`
internally to the runtime as `InstancedDrawableTemplate` elements.

```java
public final void setGpuMeshInstancing(MeshInstancing value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | MeshInstancing | a value indicating whether GPU instancing is enabled or disabled. When true, if a gltf mesh has gpu instancing elements, they will be converted internally to the runtime as `InstancedDrawableTemplate` elements. |

### setIsolateMemory(boolean) {#setisolatememory}

`true` if we want to copy buffers data instead of sharing it.

If we want to create a runtime representation of the model, so the garbage collector will release the source model,
we have to set this to true, so we will not use any reference to the source model.

```java
public final void setIsolateMemory(boolean value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | boolean | `true` if we want to copy buffers data instead of sharing it. If we want to create a runtime representation of the model, so the garbage collector will release the source model, we have to set this to true, so we will not use any reference to the source model. |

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

* namespace [com.aspose.cad.fileformats.glb.runtime](../../com.aspose.cad.fileformats.glb.runtime/)
* assembly [Aspose.CAD](../../)

