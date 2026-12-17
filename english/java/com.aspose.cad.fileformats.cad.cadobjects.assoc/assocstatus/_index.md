---
title: "AssocStatus Enum"
linktitle: "AssocStatus"
articleTitle: "AssocStatus"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.cad.cadobjects.assoc.AssocStatus enum. The status of AssocActions and AssocDependencies"
type: docs
weight: 40
url: "/java/com.aspose.cad.fileformats.cad.cadobjects.assoc/assocstatus/"
product_version: "26.10"
---
## AssocStatus enumeration

The status of AssocActions and AssocDependencies

```java
public enum AssocStatus extends Enum<AssocStatus>
```

### Values

| Name | Value | Description |
| --- | --- | --- |
| IsUpToDateAssocStatus |  | Everything is in sync |
| ChangedDirectlyAssocStatus |  | Explicitly changed (such as by the user). |
| ChangedTransitivelyAssocStatus |  | Changed indirectly due to something else changed. |
| ChangedNoDifferenceAssocStatus |  | No real change, only forces to evaluate. |
| FailedToEvaluateAssocStatus |  | Unable to evaluate AssocStatus |
| ErasedAssocStatus |  | Dependent-on object erased or action is to be erased. |
| SuppressedAssocStatus |  | Action evaluation suppressed, treated as if evaluated. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getClass](#getclass)() |  |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [toString](#tostring)() |  |
| static [valueOf](#valueof)(String) | Returns the enum constant of this type with the specified name. The string must match exactly an identifier used to declare an enum constant in this type. (Extraneous whitespace characters are not permitted.) |
| static [values](#values)() | Returns an array containing the constants of this enum type, in the order they are declared. This method may be used to iterate over the constants as follows: |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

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

### valueOf(String) {#valueof}

Returns the enum constant of this type with the specified name.
The string must match exactly an identifier used to declare an
enum constant in this type. (Extraneous whitespace characters are
not permitted.)

```java
public static AssocStatus valueOf(String name)
```

| Parameter | Type | Description |
| --- | --- | --- |
| name | String | the name of the enum constant to be returned. |

**Returns:** the enum constant with the specified name

| Exception | Condition |
| --- | --- |
| [IllegalArgumentException](https://docs.oracle.com/javase/8/docs/api/java/lang/IllegalArgumentException.html) | if this enum type has no constant with the specified name |
| [NullPointerException](https://docs.oracle.com/javase/8/docs/api/java/lang/NullPointerException.html) | if the argument is null |

### values() {#values}

Returns an array containing the constants of this enum type, in
the order they are declared. This method may be used to iterate
over the constants as follows:

```java
public static AssocStatus[] values()
```

**Returns:** an array containing the constants of this enum type, in the order they are declared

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

* namespace [com.aspose.cad.fileformats.cad.cadobjects.assoc](../../com.aspose.cad.fileformats.cad.cadobjects.assoc/)
* assembly [Aspose.CAD](../../)

