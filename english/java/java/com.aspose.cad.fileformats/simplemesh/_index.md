---
title: "SimpleMesh Class"
linktitle: "SimpleMesh"
articleTitle: "SimpleMesh"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.SimpleMesh class. The simplest mesh structure for interoperation."
type: docs
weight: 40
url: "/java/com.aspose.cad.fileformats/simplemesh/"
keywords: "SimpleMesh, com.aspose.cad.fileformats, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## SimpleMesh class

The simplest mesh structure for interoperation.

```java
public class SimpleMesh extends com.aspose.ms.lang.Struct<SimpleMesh> implements Cloneable
```

## Constructors

| Name | Description |
| --- | --- |
| [SimpleMesh](#constructor)() | Initializes a new instance of the SimpleMesh class. |
| [SimpleMesh](#constructor_1)(List&lt;Float&gt;, List&lt;Integer&gt;) | Initializes a new instance of the SimpleMesh class. |

## Methods

| Name | Description |
| --- | --- |
| [Clone](#clone)() |  |
| [CloneTo](#cloneto)(SimpleMesh) |  |
| [clone](#clone)() |  |
| static [encodeEndOfPolygon](#encodeendofpolygon)(int) | Encodes the end of polygon in Mesh. |
| [equals](#equals)(Object) |  |
| [getClass](#getclass)() |  |
| [hashCode](#hashcode)() |  |
| static [isEquals](#isequals)(SimpleMesh, SimpleMesh) |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

## Fields

| Name | Description |
| --- | --- |
| PolygonVerticesIndices |  |
| Vertices |  |

### SimpleMesh() {#constructor}

Initializes a new instance of the SimpleMesh class.

### SimpleMesh(List&lt;Float&gt;, List&lt;Integer&gt;) {#constructor_1}

Initializes a new instance of the SimpleMesh class.

| Parameter | Type | Description |
| --- | --- | --- |
| vertices | List<Float> |  |
| polygonVerticesIndices | List<Integer> |  |

### Clone() {#clone}

```java
public SimpleMesh Clone()
```

**Returns:** [SimpleMesh](../../../com.aspose.cad.fileformats/simplemesh/)

### CloneTo(SimpleMesh) {#cloneto}

```java
public void CloneTo(SimpleMesh that)
```

| Parameter | Type | Description |
| --- | --- | --- |
| that | SimpleMesh |  |

### clone() {#clone}

```java
public Object clone()
```

**Returns:** [Object](https://docs.oracle.com/javase/8/docs/api/java/lang/Object.html)

### encodeEndOfPolygon(int) {#encodeendofpolygon}

Encodes the end of polygon in Mesh.

```java
public static int encodeEndOfPolygon(int idx)
```

| Parameter | Type | Description |
| --- | --- | --- |
| idx | int | The index. |

**Returns:** The resulting index.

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

### hashCode() {#hashcode}

```java
public int hashCode()
```

**Returns:** int

### isEquals(SimpleMesh, SimpleMesh) {#isequals}

```java
public static boolean isEquals(SimpleMesh obj1, SimpleMesh obj2)
```

| Parameter | Type | Description |
| --- | --- | --- |
| obj1 | SimpleMesh |  |
| obj2 | SimpleMesh |  |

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

* namespace [com.aspose.cad.fileformats](../../com.aspose.cad.fileformats/)
* assembly [Aspose.CAD](../../)

