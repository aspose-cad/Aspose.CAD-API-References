---
title: "TransformChainBuilder Class"
linktitle: "TransformChainBuilder"
articleTitle: "TransformChainBuilder"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.glb.scenes.TransformChainBuilder class."
type: docs
weight: 180
url: "/java/com.aspose.cad.fileformats.glb.scenes/transformchainbuilder/"
keywords: "TransformChainBuilder, com.aspose.cad.fileformats.glb.scenes, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## TransformChainBuilder class



```java
public final class TransformChainBuilder extends com.aspose.ms.lang.Struct<TransformChainBuilder> implements Cloneable
```

## Constructors

| Name | Description |
| --- | --- |
| [TransformChainBuilder](#constructor)() | Initializes a new instance of the TransformChainBuilder class. |
| [TransformChainBuilder](#constructor_1)(AffineTransform) | Initializes a new instance of the TransformChainBuilder class. |
| [TransformChainBuilder](#constructor_2)(NodeBuilder) | Initializes a new instance of the TransformChainBuilder class. |
| [TransformChainBuilder](#constructor_3)(NodeBuilder, AffineTransform) | Initializes a new instance of the TransformChainBuilder class. |

## Methods

| Name | Description |
| --- | --- |
| [Clone](#clone)() |  |
| [CloneTo](#cloneto)(TransformChainBuilder) |  |
| [clone](#clone)() |  |
| [equals](#equals)(Object) |  |
| [getChild](#getchild)() |  |
| [getClass](#getclass)() |  |
| [getParent](#getparent)() |  |
| [hashCode](#hashcode)() |  |
| static [isEquals](#isequals)(TransformChainBuilder, TransformChainBuilder) |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [toString](#tostring)() |  |
| static [to_TransformChainBuilder](#to_transformchainbuilder)(NodeBuilder) |  |
| static [to_TransformChainBuilder](#to_transformchainbuilder_1)(AffineTransform) |  |
| static [to_TransformChainBuilder](#to_transformchainbuilder_2)(Matrix4x4) |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### TransformChainBuilder() {#constructor}

Initializes a new instance of the TransformChainBuilder class.

### TransformChainBuilder(AffineTransform) {#constructor_1}

Initializes a new instance of the TransformChainBuilder class.

| Parameter | Type | Description |
| --- | --- | --- |
| transform | AffineTransform |  |

### TransformChainBuilder(NodeBuilder) {#constructor_2}

Initializes a new instance of the TransformChainBuilder class.

| Parameter | Type | Description |
| --- | --- | --- |
| node | NodeBuilder |  |

### TransformChainBuilder(NodeBuilder, AffineTransform) {#constructor_3}

Initializes a new instance of the TransformChainBuilder class.

| Parameter | Type | Description |
| --- | --- | --- |
| parent | NodeBuilder |  |
| child | AffineTransform |  |

### Clone() {#clone}

```java
public TransformChainBuilder Clone()
```

**Returns:** [TransformChainBuilder](../../../com.aspose.cad.fileformats.glb.scenes/transformchainbuilder/)

### CloneTo(TransformChainBuilder) {#cloneto}

```java
public void CloneTo(TransformChainBuilder that)
```

| Parameter | Type | Description |
| --- | --- | --- |
| that | TransformChainBuilder |  |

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

### getChild() {#getchild}

```java
public com.aspose.ms.System.Nullable<AffineTransform> getChild()
```

**Returns:** Nullable<[AffineTransform](../../../com.aspose.cad.fileformats.glb.transforms/affinetransform/)>

### getClass() {#getclass}

```java
public final Class getClass()
```

**Returns:** Class

### getParent() {#getparent}

```java
public final NodeBuilder getParent()
```

**Returns:** [NodeBuilder](../../../com.aspose.cad.fileformats.glb.scenes/nodebuilder/)

### hashCode() {#hashcode}

```java
public int hashCode()
```

**Returns:** int

### isEquals(TransformChainBuilder, TransformChainBuilder) {#isequals}

```java
public static boolean isEquals(TransformChainBuilder obj1, TransformChainBuilder obj2)
```

| Parameter | Type | Description |
| --- | --- | --- |
| obj1 | TransformChainBuilder |  |
| obj2 | TransformChainBuilder |  |

**Returns:** boolean

### notify() {#notify}

```java
public final void notify()
```

### notifyAll() {#notifyall}

```java
public final void notifyAll()
```

### toString() {#tostring}

```java
public String toString()
```

**Returns:** [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html)

### to_TransformChainBuilder(NodeBuilder) {#to_transformchainbuilder}

```java
public static TransformChainBuilder to_TransformChainBuilder(NodeBuilder node)
```

| Parameter | Type | Description |
| --- | --- | --- |
| node | NodeBuilder |  |

**Returns:** [TransformChainBuilder](../../../com.aspose.cad.fileformats.glb.scenes/transformchainbuilder/)

### to_TransformChainBuilder(AffineTransform) {#to_transformchainbuilder_1}

```java
public static TransformChainBuilder to_TransformChainBuilder(AffineTransform transform)
```

| Parameter | Type | Description |
| --- | --- | --- |
| transform | AffineTransform |  |

**Returns:** [TransformChainBuilder](../../../com.aspose.cad.fileformats.glb.scenes/transformchainbuilder/)

### to_TransformChainBuilder(Matrix4x4) {#to_transformchainbuilder_2}

```java
public static TransformChainBuilder to_TransformChainBuilder(Matrix4x4 transform)
```

| Parameter | Type | Description |
| --- | --- | --- |
| transform | Matrix4x4 |  |

**Returns:** [TransformChainBuilder](../../../com.aspose.cad.fileformats.glb.scenes/transformchainbuilder/)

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

