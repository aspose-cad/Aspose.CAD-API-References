---
title: "TreeNode Class"
linktitle: "TreeNode"
articleTitle: "TreeNode"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.dgn.v8.model.tree.TreeNode class."
type: docs
weight: 30
url: "/java/com.aspose.cad.fileformats.dgn.v8.model.tree/treenode/"
keywords: "TreeNode, com.aspose.cad.fileformats.dgn.v8.model.tree, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## TreeNode class



```java
public class TreeNode
```

## Constructors

| Name | Description |
| --- | --- |
| [TreeNode](#constructor)() | Creates a TreeNode object. |
| [TreeNode](#constructor_1)(String) | Creates a TreeNode object. |
| [TreeNode](#constructor_2)(String, TreeNode[]) | Creates a TreeNode object. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getClass](#getclass)() |  |
| [getFirstNode](#getfirstnode)() | The first child node of this node. |
| [getFullPath](#getfullpath)() | Returns the full path of this node. The path consists of the labels of each of the nodes from the root to this node, each separated by the pathSeparator. |
| [getLastNode](#getlastnode)() | The last child node of this node. |
| [getLevel](#getlevel)() | This denotes the depth of nesting of the TreeNode. |
| [getName](#getname)() | The name for the tree node - useful for indexing. |
| [getNextNode](#getnextnode)() | The next sibling node. |
| [getNodeCount](#getnodecount)(boolean) | Returns number of child nodes. |
| [getNodes](#getnodes)() |  |
| [getParent](#getparent)() | Retrieves parent node. |
| [getPrevNode](#getprevnode)() | The previous sibling node. |
| [getTag](#gettag)() |  |
| [getText](#gettext)() | The label text for the tree node |
| [getTree](#gettree)() | Return the TreeView control this node belongs to. |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [remove](#remove)() | Remove this node from the TreeView control. Child nodes are also removed from the TreeView, but are still attached to this node. |
| [setName](#setname)(String) | The name for the tree node - useful for indexing. |
| [setTag](#settag)(Object) |  |
| [setText](#settext)(String) | The label text for the tree node |
| [toString](#tostring)() | Returns the label text for the tree node |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### TreeNode() {#constructor}

Creates a TreeNode object.

### TreeNode(String) {#constructor_1}

Creates a TreeNode object.

| Parameter | Type | Description |
| --- | --- | --- |
| text | String |  |

### TreeNode(String, TreeNode[]) {#constructor_2}

Creates a TreeNode object.

| Parameter | Type | Description |
| --- | --- | --- |
| text | String |  |
| children | TreeNode[] |  |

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

### getFirstNode() {#getfirstnode}

The first child node of this node.

```java
public final TreeNode getFirstNode()
```

**Returns:** the first child node of this node.

### getFullPath() {#getfullpath}

Returns the full path of this node.
The path consists of the labels of each of the nodes from the root to this node,
each separated by the pathSeparator.

```java
public final String getFullPath()
```

**Returns:** the full path of this node. The path consists of the labels of each of the nodes from the root to this node, each separated by the pathSeparator.

### getLastNode() {#getlastnode}

The last child node of this node.

```java
public final TreeNode getLastNode()
```

**Returns:** the last child node of this node.

### getLevel() {#getlevel}

This denotes the depth of nesting of the TreeNode.

```java
public final int getLevel()
```

**Returns:** this denotes the depth of nesting of the TreeNode.

### getName() {#getname}

The name for the tree node - useful for indexing.

```java
public final String getName()
```

**Returns:** the name for the tree node - useful for indexing.

### getNextNode() {#getnextnode}

The next sibling node.

```java
public final TreeNode getNextNode()
```

**Returns:** the next sibling node.

### getNodeCount(boolean) {#getnodecount}

Returns number of child nodes.

```java
public final int getNodeCount(boolean includeSubTrees)
```

| Parameter | Type | Description |
| --- | --- | --- |
| includeSubTrees | boolean |  |

**Returns:** number of child nodes.

### getNodes() {#getnodes}

```java
public final TreeNodeCollection getNodes()
```

**Returns:** [TreeNodeCollection](../../../com.aspose.cad.fileformats.dgn.v8.model.tree/treenodecollection/)

### getParent() {#getparent}

Retrieves parent node.

```java
public final TreeNode getParent()
```

**Returns:** retrieves parent node.

### getPrevNode() {#getprevnode}

The previous sibling node.

```java
public final TreeNode getPrevNode()
```

**Returns:** the previous sibling node.

### getTag() {#gettag}

```java
public final Object getTag()
```

**Returns:** [Object](https://docs.oracle.com/javase/8/docs/api/java/lang/Object.html)

### getText() {#gettext}

The label text for the tree node

```java
public final String getText()
```

**Returns:** the label text for the tree node.

### getTree() {#gettree}

Return the TreeView control this node belongs to.

```java
public final Tree getTree()
```

**Returns:** return the TreeView control this node belongs to.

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

### remove() {#remove}

Remove this node from the TreeView control. Child nodes are also removed from the
TreeView, but are still attached to this node.

```java
public final void remove()
```

### setName(String) {#setname}

The name for the tree node - useful for indexing.

```java
public final void setName(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | the name for the tree node - useful for indexing. |

### setTag(Object) {#settag}

```java
public final void setTag(Object value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Object |  |

### setText(String) {#settext}

The label text for the tree node

```java
public final void setText(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | the label text for the tree node. |

### toString() {#tostring}

Returns the label text for the tree node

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

