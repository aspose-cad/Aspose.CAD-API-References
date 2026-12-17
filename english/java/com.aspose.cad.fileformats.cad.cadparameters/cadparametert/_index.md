---
title: "CadParameterT Class"
linktitle: "CadParameterT"
articleTitle: "CadParameterT"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.cad.cadparameters.CadParameterT class. Parameter generic base class"
type: docs
weight: 80
url: "/java/com.aspose.cad.fileformats.cad.cadparameters/cadparametert/"
keywords: "CadParameterT, com.aspose.cad.fileformats.cad.cadparameters, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## CadParameterT class

Parameter generic base class

```java
public abstract class CadParameterT<T> extends CadParameter
```

## Constructors

| Name | Description |
| --- | --- |
| [CadParameterT](#constructor)(int) | Initializes a new instance of the `CadParameterltTgt` class. |
| [CadParameterT](#constructor_1)() | Initializes a new instance of the `CadParameterltTgt` class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getClass](#getclass)() |  |
| [getObjectValue](#getobjectvalue)() | Returns the value. |
| [getType](../../com.aspose.cad.fileformats.cad.cadparameters/cadparameter/#gettype)() | Returns the type. |
| [hashCode](#hashcode)() |  |
| [init](#init)(Object) | Initialize the specified value. |
| [init](../../com.aspose.cad.fileformats.cad.cadparameters/cadparameter/#init)(int, CadCodeValue) | Initialize the specified type. |
| [init](../../com.aspose.cad.fileformats.cad.cadparameters/cadparameter/#init)(int, Object) | Initialize the specified type. |
| abstract [init](../../com.aspose.cad.fileformats.cad.cadparameters/cadparameter/#init)(CadCodeValue) | Initialize the specified value. |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [setObjectValue](#setobjectvalue)(T) | Sets the value. |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### CadParameterT(int) {#constructor}

Initializes a new instance of the `CadParameterltTgt` class.

| Parameter | Type | Description |
| --- | --- | --- |
| type | int | The type of the parameter. |

### CadParameterT() {#constructor_1}

Initializes a new instance of the `CadParameterltTgt` class.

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

### getObjectValue() {#getobjectvalue}

Returns the value.

```java
public final T getObjectValue()
```

**Returns:** The value of the parameter.

### hashCode() {#hashcode}

```java
public int hashCode()
```

**Returns:** int

### init(Object) {#init}

Initialize the specified value.

```java
public void init(Object value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Object | The value of the parameter. |

### notify() {#notify}

```java
public final void notify()
```

### notifyAll() {#notifyall}

```java
public final void notifyAll()
```

### setObjectValue(T) {#setobjectvalue}

Sets the value.

```java
public final void setObjectValue(T value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | T | The value of the parameter. |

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

* class [CadParameter](../cadparameter/)
* namespace [com.aspose.cad.fileformats.cad.cadparameters](../../com.aspose.cad.fileformats.cad.cadparameters/)
* assembly [Aspose.CAD](../../)

