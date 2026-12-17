---
title: "TreeNodeCollection Class"
linktitle: "TreeNodeCollection"
articleTitle: "TreeNodeCollection"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.dgn.v8.model.tree.TreeNodeCollection class."
type: docs
weight: 40
url: "/java/com.aspose.cad.fileformats.dgn.v8.model.tree/treenodecollection/"
keywords: "TreeNodeCollection, com.aspose.cad.fileformats.dgn.v8.model.tree, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## TreeNodeCollection class



```java
public class TreeNodeCollection implements com.aspose.ms.System.Collections.IList
```

## Methods

| Name | Description |
| --- | --- |
| [add](#add)(String) | Creates a new child node under this node. Child node is positioned after siblings. |
| [add](#add_1)(String, String) | Creates a new child node under this node. Child node is positioned after siblings. |
| [add](#add_2)(String, String, int) | Creates a new child node under this node. Child node is positioned after siblings. |
| [add](#add_3)(String, String, String) | Creates a new child node under this node. Child node is positioned after siblings. |
| [add](#add_4)(String, String, String, String) | Creates a new child node under this node. Child node is positioned after siblings. |
| [add](#add_5)(TreeNode) | Adds a new child node to this node. Child node is positioned after siblings. |
| [addItem](#additem)(Object) |  |
| [addRange](#addrange)(TreeNode[]) |  |
| [clear](#clear)() | Remove all nodes from the tree view. |
| [contains](#contains)(TreeNode) |  |
| [contains](#contains_1)(Object) |  |
| [containsKey](#containskey)(String) | Returns true if the collection contains an item with the specified key, false otherwise. |
| [copyTo](#copyto)(Array, int) |  |
| [equals](#equals)(Object) |  |
| [find](#find)(String, boolean) |  |
| [getClass](#getclass)() |  |
| [getSyncRoot](#getsyncroot)() |  |
| [get_Item](#get_item)(int) |  |
| [get_ItemByIndex](#get_itembyindex)(int) |  |
| [get_ItemByKey](#get_itembykey)(String) | Retrieves the child control with the specified key. |
| [hashCode](#hashcode)() |  |
| [indexOf](#indexof)(TreeNode) |  |
| [indexOf](#indexof_1)(Object) |  |
| [indexOfKey](#indexofkey)(String) | The zero-based index of the first occurrence of value within the entire CollectionBase, if found; otherwise, -1. |
| [insert](#insert)(int, TreeNode) | Inserts a new child node on this node. Child node is positioned as specified by index. |
| [insert](#insert_1)(int, String) | Inserts a new child node on this node. Child node is positioned as specified by index. |
| [insert](#insert_2)(int, String, String) | Inserts a new child node on this node. Child node is positioned as specified by index. |
| [insertItem](#insertitem)(int, Object) |  |
| [isFixedSize](#isfixedsize)() |  |
| [isReadOnly](#isreadonly)() |  |
| [isSynchronized](#issynchronized)() |  |
| [iterator](#iterator)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [remove](#remove)(TreeNode) |  |
| [removeAt](#removeat)(int) |  |
| [removeByKey](#removebykey)(String) | Removes the child control with the specified key. |
| [removeItem](#removeitem)(Object) |  |
| [set_Item](#set_item)(int, Object) |  |
| [set_ItemByIndex](#set_itembyindex)(int, TreeNode) |  |
| [size](#size)() |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### add(String) {#add}

Creates a new child node under this node. Child node is positioned after siblings.

```java
public TreeNode add(String text)
```

| Parameter | Type | Description |
| --- | --- | --- |
| text | String |  |

**Returns:** [TreeNode](../../../com.aspose.cad.fileformats.dgn.v8.model.tree/treenode/)

### add(String, String) {#add_1}

Creates a new child node under this node. Child node is positioned after siblings.

```java
public TreeNode add(String key, String text)
```

| Parameter | Type | Description |
| --- | --- | --- |
| key | String |  |
| text | String |  |

**Returns:** [TreeNode](../../../com.aspose.cad.fileformats.dgn.v8.model.tree/treenode/)

### add(String, String, int) {#add_2}

Creates a new child node under this node. Child node is positioned after siblings.

```java
public TreeNode add(String key, String text, int imageIndex)
```

| Parameter | Type | Description |
| --- | --- | --- |
| key | String |  |
| text | String |  |
| imageIndex | int |  |

**Returns:** [TreeNode](../../../com.aspose.cad.fileformats.dgn.v8.model.tree/treenode/)

### add(String, String, String) {#add_3}

Creates a new child node under this node. Child node is positioned after siblings.

```java
public TreeNode add(String key, String text, String imageKey)
```

| Parameter | Type | Description |
| --- | --- | --- |
| key | String |  |
| text | String |  |
| imageKey | String |  |

**Returns:** [TreeNode](../../../com.aspose.cad.fileformats.dgn.v8.model.tree/treenode/)

### add(String, String, String, String) {#add_4}

Creates a new child node under this node. Child node is positioned after siblings.

```java
public TreeNode add(String key, String text, String imageKey, String selectedImageKey)
```

| Parameter | Type | Description |
| --- | --- | --- |
| key | String |  |
| text | String |  |
| imageKey | String |  |
| selectedImageKey | String |  |

**Returns:** [TreeNode](../../../com.aspose.cad.fileformats.dgn.v8.model.tree/treenode/)

### add(TreeNode) {#add_5}

Adds a new child node to this node. Child node is positioned after siblings.

```java
public int add(TreeNode node)
```

| Parameter | Type | Description |
| --- | --- | --- |
| node | TreeNode |  |

**Returns:** int

### addItem(Object) {#additem}

```java
public final int addItem(Object node)
```

| Parameter | Type | Description |
| --- | --- | --- |
| node | Object |  |

**Returns:** int

### addRange(TreeNode[]) {#addrange}

```java
public void addRange(TreeNode[] nodes)
```

| Parameter | Type | Description |
| --- | --- | --- |
| nodes | TreeNode[] |  |

### clear() {#clear}

Remove all nodes from the tree view.

```java
public void clear()
```

### contains(TreeNode) {#contains}

```java
public final boolean contains(TreeNode node)
```

| Parameter | Type | Description |
| --- | --- | --- |
| node | TreeNode |  |

**Returns:** boolean

### contains(Object) {#contains_1}

```java
public final boolean contains(Object node)
```

| Parameter | Type | Description |
| --- | --- | --- |
| node | Object |  |

**Returns:** boolean

### containsKey(String) {#containskey}

Returns true if the collection contains an item with the specified key, false otherwise.

```java
public boolean containsKey(String key)
```

| Parameter | Type | Description |
| --- | --- | --- |
| key | String |  |

**Returns:** boolean

### copyTo(Array, int) {#copyto}

```java
public final void copyTo(com.aspose.ms.System.Array dest, int index)
```

| Parameter | Type | Description |
| --- | --- | --- |
| dest | Array |  |
| index | int |  |

### equals(Object) {#equals}

```java
public boolean equals(Object arg0)
```

| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | Object |  |

**Returns:** boolean

### find(String, boolean) {#find}

```java
public final TreeNode[] find(String key, boolean searchAllChildren)
```

| Parameter | Type | Description |
| --- | --- | --- |
| key | String |  |
| searchAllChildren | boolean |  |

**Returns:** [TreeNode](../../../com.aspose.cad.fileformats.dgn.v8.model.tree/treenode/)[]

### getClass() {#getclass}

```java
public final Class getClass()
```

**Returns:** Class

### getSyncRoot() {#getsyncroot}

```java
public final Object getSyncRoot()
```

**Returns:** [Object](https://docs.oracle.com/javase/8/docs/api/java/lang/Object.html)

### get_Item(int) {#get_item}

```java
public final Object get_Item(int index)
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int |  |

**Returns:** [Object](https://docs.oracle.com/javase/8/docs/api/java/lang/Object.html)

### get_ItemByIndex(int) {#get_itembyindex}

```java
public TreeNode get_ItemByIndex(int index)
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int |  |

**Returns:** [TreeNode](../../../com.aspose.cad.fileformats.dgn.v8.model.tree/treenode/)

### get_ItemByKey(String) {#get_itembykey}

Retrieves the child control with the specified key.

```java
public TreeNode get_ItemByKey(String key)
```

| Parameter | Type | Description |
| --- | --- | --- |
| key | String |  |

**Returns:** retrieves the child control with the specified key.

### hashCode() {#hashcode}

```java
public int hashCode()
```

**Returns:** int

### indexOf(TreeNode) {#indexof}

```java
public final int indexOf(TreeNode node)
```

| Parameter | Type | Description |
| --- | --- | --- |
| node | TreeNode |  |

**Returns:** int

### indexOf(Object) {#indexof_1}

```java
public final int indexOf(Object node)
```

| Parameter | Type | Description |
| --- | --- | --- |
| node | Object |  |

**Returns:** int

### indexOfKey(String) {#indexofkey}

The zero-based index of the first occurrence of value within the entire CollectionBase, if found; otherwise, -1.

```java
public int indexOfKey(String key)
```

| Parameter | Type | Description |
| --- | --- | --- |
| key | String |  |

**Returns:** int

### insert(int, TreeNode) {#insert}

Inserts a new child node on this node. Child node is positioned as specified by index.

```java
public void insert(int index, TreeNode node)
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int |  |
| node | TreeNode |  |

### insert(int, String) {#insert_1}

Inserts a new child node on this node. Child node is positioned as specified by index.

```java
public TreeNode insert(int index, String text)
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int |  |
| text | String |  |

**Returns:** [TreeNode](../../../com.aspose.cad.fileformats.dgn.v8.model.tree/treenode/)

### insert(int, String, String) {#insert_2}

Inserts a new child node on this node. Child node is positioned as specified by index.

```java
public TreeNode insert(int index, String key, String text)
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int |  |
| key | String |  |
| text | String |  |

**Returns:** [TreeNode](../../../com.aspose.cad.fileformats.dgn.v8.model.tree/treenode/)

### insertItem(int, Object) {#insertitem}

```java
public final void insertItem(int index, Object node)
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int |  |
| node | Object |  |

### isFixedSize() {#isfixedsize}

```java
public final boolean isFixedSize()
```

**Returns:** boolean

### isReadOnly() {#isreadonly}

```java
public final boolean isReadOnly()
```

**Returns:** boolean

### isSynchronized() {#issynchronized}

```java
public final boolean isSynchronized()
```

**Returns:** boolean

### iterator() {#iterator}

```java
public final com.aspose.ms.System.Collections.IEnumerator<TreeNode> iterator()
```

**Returns:** IEnumerator<[TreeNode](../../../com.aspose.cad.fileformats.dgn.v8.model.tree/treenode/)>

### notify() {#notify}

```java
public final void notify()
```

### notifyAll() {#notifyall}

```java
public final void notifyAll()
```

### remove(TreeNode) {#remove}

```java
public final void remove(TreeNode node)
```

| Parameter | Type | Description |
| --- | --- | --- |
| node | TreeNode |  |

### removeAt(int) {#removeat}

```java
public void removeAt(int index)
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int |  |

### removeByKey(String) {#removebykey}

Removes the child control with the specified key.

```java
public void removeByKey(String key)
```

| Parameter | Type | Description |
| --- | --- | --- |
| key | String |  |

### removeItem(Object) {#removeitem}

```java
public final void removeItem(Object node)
```

| Parameter | Type | Description |
| --- | --- | --- |
| node | Object |  |

### set_Item(int, Object) {#set_item}

```java
public final void set_Item(int index, Object value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int |  |
| value | Object |  |

### set_ItemByIndex(int, TreeNode) {#set_itembyindex}

```java
public void set_ItemByIndex(int index, TreeNode value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int |  |
| value | TreeNode |  |

### size() {#size}

```java
public final int size()
```

**Returns:** int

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

* namespace [com.aspose.cad.fileformats.dgn.v8.model.tree](../../com.aspose.cad.fileformats.dgn.v8.model.tree/)
* assembly [Aspose.CAD](../../)

