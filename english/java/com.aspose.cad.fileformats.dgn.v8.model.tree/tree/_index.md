---
title: "Tree Class"
linktitle: "Tree"
articleTitle: "Tree"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.dgn.v8.model.tree.Tree class. Displays a hierarchical list of items, or nodes. Each node includes a caption and an optional bitmap..."
type: docs
weight: 20
url: "/java/com.aspose.cad.fileformats.dgn.v8.model.tree/tree/"
keywords: "Tree, com.aspose.cad.fileformats.dgn.v8.model.tree, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## Tree class

Displays a hierarchical list of items, or nodes. Each
node includes a caption and an optional bitmap. The user can select a node. If
it has sub-nodes, the user can collapse or expand the node.

```java
public class Tree
```

## Constructors

| Name | Description |
| --- | --- |
| [Tree](#constructor)() | Creates a TreeView control |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getClass](#getclass)() |  |
| [getNodeCount](#getnodecount)(boolean) | Returns count of nodes at root, optionally including all subtrees. |
| [getNodes](#getnodes)() | The collection of nodes associated with this TreeView control |
| [getPathSeparator](#getpathseparator)() | The delimeter string used by TreeNode.getFullPath(). |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [setPathSeparator](#setpathseparator)(String) | The delimeter string used by TreeNode.getFullPath(). |
| [toString](#tostring)() | Returns a string representation for this control. |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

## Fields

| Name | Description |
| --- | --- |
| Root |  |

### Tree() {#constructor}

Creates a TreeView control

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

### getNodeCount(boolean) {#getnodecount}

Returns count of nodes at root, optionally including all subtrees.

```java
public final int getNodeCount(boolean includeSubTrees)
```

| Parameter | Type | Description |
| --- | --- | --- |
| includeSubTrees | boolean |  |

**Returns:** count of nodes at root, optionally including all subtrees.

### getNodes() {#getnodes}

The collection of nodes associated with this TreeView control

```java
public final TreeNodeCollection getNodes()
```

**Returns:** the collection of nodes associated with this TreeView control.

### getPathSeparator() {#getpathseparator}

The delimeter string used by TreeNode.getFullPath().

```java
public final String getPathSeparator()
```

**Returns:** the delimeter string used by TreeNode.getFullPath().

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

### setPathSeparator(String) {#setpathseparator}

The delimeter string used by TreeNode.getFullPath().

```java
public final void setPathSeparator(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | the delimeter string used by TreeNode.getFullPath(). |

### toString() {#tostring}

Returns a string representation for this control.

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

* namespace [com.aspose.cad.fileformats.dgn.v8.model.tree](../../com.aspose.cad.fileformats.dgn.v8.model.tree/)
* assembly [Aspose.CAD](../../)

