---
title: "BindMaterial Class"
linktitle: "BindMaterial"
articleTitle: "BindMaterial"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.collada.fileparser.elements.BindMaterial class. The bind material. Bind a specific material to a piece of geometry, binding varyin..."
type: docs
weight: 70
url: "/java/com.aspose.cad.fileformats.collada.fileparser.elements/bindmaterial/"
keywords: "BindMaterial, com.aspose.cad.fileformats.collada.fileparser.elements, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## BindMaterial class

The bind material.
[Bind](../bind/) a specific material to a piece of geometry, binding varying and uniform parameters at the same time.

```java
public class BindMaterial extends ColladaElement
```

## Constructors

| Name | Description |
| --- | --- |
| [BindMaterial](#constructor)() | Initializes a new instance of the BindMaterial class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getClass](#getclass)() |  |
| [getExtra](#getextra)() | Returns the extra. The extra element may appear any number of times. |
| [getParameter](#getparameter)() | Returns the parameter. The bind_material element may contain any number of parameter elements. |
| [getTechnique](#gettechnique)() | Returns the technique. This element may contain any number of non-common profile techniques. |
| [getTechniqueCommon](#gettechniquecommon)() | Returns the technique common. The technique_common element specifies the bind_material information for the common profile which all COLLADA implementations need to support. |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [setExtra](#setextra)(Extra[]) | Sets the extra. The extra element may appear any number of times. |
| [setParameter](#setparameter)(Parameter[]) | Sets the parameter. The bind_material element may contain any number of parameter elements. |
| [setTechnique](#settechnique)(Technique[]) | Sets the technique. This element may contain any number of non-common profile techniques. |
| [setTechniqueCommon](#settechniquecommon)(InstanceMaterialGeometry[]) | Sets the technique common. The technique_common element specifies the bind_material information for the common profile which all COLLADA implementations need to support. |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### BindMaterial() {#constructor}

Initializes a new instance of the BindMaterial class.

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

### getExtra() {#getextra}

Returns the extra. The extra element may appear any number of times.

```java
public final Extra[] getExtra()
```

**Returns:** the extra. The extra element may appear any number of times.

### getParameter() {#getparameter}

Returns the parameter. The bind_material element may contain any number of parameter elements.

```java
public final Parameter[] getParameter()
```

**Returns:** the parameter. The bind_material element may contain any number of parameter elements.

### getTechnique() {#gettechnique}

Returns the technique. This element may contain any number of non-common profile techniques.

```java
public final Technique[] getTechnique()
```

**Returns:** the technique. This element may contain any number of non-common profile techniques.

### getTechniqueCommon() {#gettechniquecommon}

Returns the technique common. The technique_common element specifies the bind_material information for the common profile which all COLLADA implementations need to support.

```java
public final InstanceMaterialGeometry[] getTechniqueCommon()
```

**Returns:** the technique common. The technique_common element specifies the bind_material information for the common profile which all COLLADA implementations need to support.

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

### setExtra(Extra[]) {#setextra}

Sets the extra. The extra element may appear any number of times.

```java
public final void setExtra(Extra[] value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Extra[] | the extra. The extra element may appear any number of times. |

### setParameter(Parameter[]) {#setparameter}

Sets the parameter. The bind_material element may contain any number of parameter elements.

```java
public final void setParameter(Parameter[] value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Parameter[] | the parameter. The bind_material element may contain any number of parameter elements. |

### setTechnique(Technique[]) {#settechnique}

Sets the technique. This element may contain any number of non-common profile techniques.

```java
public final void setTechnique(Technique[] value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Technique[] | the technique. This element may contain any number of non-common profile techniques. |

### setTechniqueCommon(InstanceMaterialGeometry[]) {#settechniquecommon}

Sets the technique common. The technique_common element specifies the bind_material information for the common profile which all COLLADA implementations need to support.

```java
public final void setTechniqueCommon(InstanceMaterialGeometry[] value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | InstanceMaterialGeometry[] | the technique common. The technique_common element specifies the bind_material information for the common profile which all COLLADA implementations need to support. |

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

