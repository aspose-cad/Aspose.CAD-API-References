---
title: "MaterialValue.Collection Class"
linktitle: "MaterialValue.Collection"
articleTitle: "MaterialValue.Collection"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.glb.materials.MaterialValue.Collection class."
type: docs
weight: 90
url: "/java/com.aspose.cad.fileformats.glb.materials/materialvalue.collection/"
keywords: "MaterialValue.Collection, com.aspose.cad.fileformats.glb.materials, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## MaterialValue.Collection class



```java
public static final class MaterialValue.Collection
```

## Methods

| Name | Description |
| --- | --- |
| static [areEqual](#areequal)(Collection, Collection) |  |
| [containsKey](#containskey)(KnownProperty) |  |
| [copyTo](#copyto)(Collection) |  |
| [equals](#equals)(Object) |  |
| [getByKnownProperty](#getbyknownproperty)(KnownProperty) |  |
| [getClass](#getclass)() |  |
| [getCombinedVector](#getcombinedvector)() | Combines multiple properties into a single Vector4 (as long as the combined number of floats is 4 or less) |
| [getCount](#getcount)() |  |
| [getKeys](#getkeys)() |  |
| [getValues](#getvalues)() |  |
| [get_Item](#get_item)(String) |  |
| [hashCode](#hashcode)() |  |
| [iterator](#iterator)() |  |
| [iterator_Rename_Namesake](#iterator_rename_namesake)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [reset](#reset)() |  |
| [setByKnownProperty](#setbyknownproperty)(KnownProperty, MaterialValue) |  |
| [setCombinedVector](#setcombinedvector)(Vector4) | Combines multiple properties into a single Vector4 (as long as the combined number of floats is 4 or less) |
| [set_Item](#set_item)(String, MaterialValue) |  |
| [toString](#tostring)() |  |
| [tryGetValue](#trygetvalue)(KnownProperty, MaterialValue[]) |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### areEqual(Collection, Collection) {#areequal}

```java
public static boolean areEqual(MaterialValue.Collection x, MaterialValue.Collection y)
```

| Parameter | Type | Description |
| --- | --- | --- |
| x | Collection |  |
| y | Collection |  |

**Returns:** boolean

### containsKey(KnownProperty) {#containskey}

```java
public boolean containsKey(KnownProperty key)
```

| Parameter | Type | Description |
| --- | --- | --- |
| key | KnownProperty |  |

**Returns:** boolean

### copyTo(Collection) {#copyto}

```java
public void copyTo(MaterialValue.Collection other)
```

| Parameter | Type | Description |
| --- | --- | --- |
| other | Collection |  |

### equals(Object) {#equals}

```java
public boolean equals(Object arg0)
```

| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | Object |  |

**Returns:** boolean

### getByKnownProperty(KnownProperty) {#getbyknownproperty}

```java
public MaterialValue getByKnownProperty(KnownProperty key)
```

| Parameter | Type | Description |
| --- | --- | --- |
| key | KnownProperty |  |

**Returns:** [MaterialValue](../../../com.aspose.cad.fileformats.glb.materials/materialvalue/)

### getClass() {#getclass}

```java
public final Class getClass()
```

**Returns:** Class

### getCombinedVector() {#getcombinedvector}

Combines multiple properties into a single Vector4
(as long as the combined number of floats is 4 or less)

```java
public Vector4 getCombinedVector()
```

**Returns:** combines multiple properties into a single Vector4 (as long as the combined number of floats is 4 or less).

### getCount() {#getcount}

```java
public int getCount()
```

**Returns:** int

### getKeys() {#getkeys}

```java
public com.aspose.ms.System.Collections.Generic.IGenericEnumerable<KnownProperty> getKeys()
```

**Returns:** IGenericEnumerable<[KnownProperty](../../../com.aspose.cad.fileformats.glb.materials/knownproperty/)>

### getValues() {#getvalues}

```java
public com.aspose.ms.System.Collections.Generic.IGenericEnumerable<MaterialValue> getValues()
```

**Returns:** IGenericEnumerable<[MaterialValue](../../../com.aspose.cad.fileformats.glb.materials/materialvalue/)>

### get_Item(String) {#get_item}

```java
public MaterialValue get_Item(String keyName)
```

| Parameter | Type | Description |
| --- | --- | --- |
| keyName | String |  |

**Returns:** [MaterialValue](../../../com.aspose.cad.fileformats.glb.materials/materialvalue/)

### hashCode() {#hashcode}

```java
public int hashCode()
```

**Returns:** int

### iterator() {#iterator}

```java
public com.aspose.ms.System.Collections.IEnumerator iterator()
```

**Returns:** IEnumerator

### iterator_Rename_Namesake() {#iterator_rename_namesake}

```java
public com.aspose.ms.System.Collections.Generic.IGenericEnumerator<com.aspose.ms.System.Collections.Generic.KeyValuePair<KnownProperty,MaterialValue>> iterator_Rename_Namesake()
```

**Returns:** IGenericEnumerator<KeyValuePair<[KnownProperty](../../../com.aspose.cad.fileformats.glb.materials/knownproperty/), [MaterialValue](../../../com.aspose.cad.fileformats.glb.materials/materialvalue/)>>

### notify() {#notify}

```java
public final void notify()
```

### notifyAll() {#notifyall}

```java
public final void notifyAll()
```

### reset() {#reset}

```java
public void reset()
```

### setByKnownProperty(KnownProperty, MaterialValue) {#setbyknownproperty}

```java
public void setByKnownProperty(KnownProperty key, MaterialValue value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| key | KnownProperty |  |
| value | MaterialValue |  |

### setCombinedVector(Vector4) {#setcombinedvector}

Combines multiple properties into a single Vector4
(as long as the combined number of floats is 4 or less)

```java
public void setCombinedVector(Vector4 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Vector4 | combines multiple properties into a single Vector4 (as long as the combined number of floats is 4 or less). |

### set_Item(String, MaterialValue) {#set_item}

```java
public void set_Item(String keyName, MaterialValue value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| keyName | String |  |
| value | MaterialValue |  |

### toString() {#tostring}

```java
public String toString()
```

**Returns:** [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html)

### tryGetValue(KnownProperty, MaterialValue[]) {#trygetvalue}

```java
public boolean tryGetValue(KnownProperty key, MaterialValue[] value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| key | KnownProperty |  |
| value | MaterialValue[] |  |

**Returns:** boolean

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

* class [MaterialValue](../materialvalue/)
* namespace [com.aspose.cad.fileformats.glb.materials](../../com.aspose.cad.fileformats.glb.materials/)
* assembly [Aspose.CAD](../../)

