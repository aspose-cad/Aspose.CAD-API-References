---
title: "StepCollections Class"
linktitle: "StepCollections"
articleTitle: "StepCollections"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.stp.helpers.StepCollections class. Useful collections for simplification of iterating through STP data."
type: docs
weight: 20
url: "/java/com.aspose.cad.fileformats.stp.helpers/stepcollections/"
keywords: "StepCollections, com.aspose.cad.fileformats.stp.helpers, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## StepCollections class

Useful collections for simplification of iterating through STP data.

```java
public final class StepCollections
```

## Constructors

| Name | Description |
| --- | --- |
| [StepCollections](#constructor)(StpImage) | Initializes a new instance of the StepCollections class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getClass](#getclass)() |  |
| [getIndirectModels](#getindirectmodels)() | Optional indirect models refereces collection. |
| [getLogicalModels](#getlogicalmodels)() | Logical models relationship information collection. |
| [getStyles](#getstyles)() | Styles collection. |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### StepCollections(StpImage) {#constructor}

Initializes a new instance of the StepCollections class.

| Parameter | Type | Description |
| --- | --- | --- |
| image | StpImage |  |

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

### getIndirectModels() {#getindirectmodels}

Optional indirect models refereces collection.

```java
public com.aspose.ms.System.Collections.Generic.Dictionary<StepRepresentationItem,com.aspose.ms.System.Collections.Generic.List<StepRepresentationItem>> getIndirectModels()
```

**Returns:** optional indirect models refereces collection.

### getLogicalModels() {#getlogicalmodels}

Logical models relationship information collection.

[Dictionary of nodes (Key: Node, Value: Dictionary of parent nodes)]
|_[Dictionary of parent nodes (Key: Parent node, Value: Hash table of transformations)]
|_[Hash table of transformations]

```java
public com.aspose.ms.System.Collections.Generic.Dictionary<StepRepresentationItem,com.aspose.ms.System.Collections.Generic.Dictionary<StepRepresentationItem,HashSet<StepRepresentationItem>>> getLogicalModels()
```

**Returns:** logical models relationship information collection. [Dictionary of nodes (Key: Node, Value: Dictionary of parent nodes)] |_[Dictionary of parent nodes (Key: Parent node, Value: Hash table of transformations)] |_[Hash table of transformations].

### getStyles() {#getstyles}

Styles collection.

```java
public com.aspose.ms.System.Collections.Generic.Dictionary<StepRepresentationItem,StepStyle> getStyles()
```

**Returns:** styles collection.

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

* namespace [com.aspose.cad.fileformats.stp.helpers](../../com.aspose.cad.fileformats.stp.helpers/)
* assembly [Aspose.CAD](../../)

