---
title: "Cache Class"
linktitle: "Cache"
articleTitle: "Cache"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.Cache class. Contains cache settings."
type: docs
weight: 40
url: "/java/com.aspose.cad/cache/"
keywords: "Cache, com.aspose.cad, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## Cache class

Contains cache settings.

```java
public class Cache
```

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| static [getAllocatedDiskBytesCount](#getallocateddiskbytescount)() | Returns the allocated disk bytes count. |
| static [getAllocatedMemoryBytesCount](#getallocatedmemorybytescount)() | Returns the allocated in-memory bytes count. |
| static [getCacheFolder](#getcachefolder)() | Returns the cache folder. |
| static [getCacheType](#getcachetype)() | Returns the cache scheme used. |
| [getClass](#getclass)() |  |
| static [getExactReallocateOnly](#getexactreallocateonly)() | Returns a value indicating whether reallocation should be exact or not. If reallocation is non exact the performance should be higher. |
| static [getMaxDiskSpaceForCache](#getmaxdiskspaceforcache)() | Returns the maximum available disk space for cache. The value specified is megabytes count. |
| static [getMaxMemoryForCache](#getmaxmemoryforcache)() | Returns the maximum available memory for cache in memory. The value specified is megabytes count. |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| static [setCacheFolder](#setcachefolder)(String) | Sets the cache folder. |
| static [setCacheType](#setcachetype)(CacheType) | Sets the cache scheme used. |
| static [setDefaults](#setdefaults)() | Sets the `Cache` settings to defaults. |
| static [setExactReallocateOnly](#setexactreallocateonly)(boolean) | Sets a value indicating whether reallocation should be exact or not. If reallocation is non exact the performance should be higher. |
| static [setMaxDiskSpaceForCache](#setmaxdiskspaceforcache)(int) | Sets the maximum available disk space for cache. The value specified is megabytes count. |
| static [setMaxMemoryForCache](#setmaxmemoryforcache)(int) | Sets the maximum available memory for cache in memory. The value specified is megabytes count. |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

## Fields

| Name | Description |
| --- | --- |
| static Reallocated |  |

### equals(Object) {#equals}

```java
public boolean equals(Object arg0)
```

| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | Object |  |

**Returns:** boolean

### getAllocatedDiskBytesCount() {#getallocateddiskbytescount}

Returns the allocated disk bytes count.

```java
public static long getAllocatedDiskBytesCount()
```

**Returns:** The allocated disk bytes count.

### getAllocatedMemoryBytesCount() {#getallocatedmemorybytescount}

Returns the allocated in-memory bytes count.

```java
public static long getAllocatedMemoryBytesCount()
```

**Returns:** The allocated in-memory bytes count.

### getCacheFolder() {#getcachefolder}

Returns the cache folder.

```java
public static String getCacheFolder()
```

**Returns:** The cache folder.

### getCacheType() {#getcachetype}

Returns the cache scheme used.

```java
public static CacheType getCacheType()
```

**Returns:** The cache scheme used.

### getClass() {#getclass}

```java
public final Class getClass()
```

**Returns:** Class

### getExactReallocateOnly() {#getexactreallocateonly}

Returns a value indicating whether reallocation should be exact or not. If reallocation is non exact the performance should be higher.

The exact reallocation will perform reallocation of additional memory only up to the upper limit specified. When passing upper limit for in-memory during reallocation the cached data will be copied to disk if possible. When passing upper limit for disk memory during reallocation the appropriate exception is thrown. The performance should be higher if this option is turned off as no additional copying will be performed if possible, however this may also lead to pass upper limits specified for memory or disk.

```java
public static boolean getExactReallocateOnly()
```

**Returns:** `true` if reallocation is exact; otherwise, `false`.

### getMaxDiskSpaceForCache() {#getmaxdiskspaceforcache}

Returns the maximum available disk space for cache. The value specified is megabytes count.

Value of 0 will consume all available memory and serves as no upper limit.

```java
public static int getMaxDiskSpaceForCache()
```

**Returns:** The maximum available disk space for cache.

### getMaxMemoryForCache() {#getmaxmemoryforcache}

Returns the maximum available memory for cache in memory. The value specified is megabytes count.

Value of 0 will consume all available memory and serves as no upper limit.

```java
public static int getMaxMemoryForCache()
```

**Returns:** The maximum memory for cache.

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

### setCacheFolder(String) {#setcachefolder}

Sets the cache folder.

```java
public static void setCacheFolder(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | The cache folder. |

### setCacheType(CacheType) {#setcachetype}

Sets the cache scheme used.

```java
public static void setCacheType(CacheType value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | CacheType | The cache scheme used. |

### setDefaults() {#setdefaults}

Sets the `Cache` settings to defaults.

```java
public static void setDefaults()
```

### setExactReallocateOnly(boolean) {#setexactreallocateonly}

Sets a value indicating whether reallocation should be exact or not. If reallocation is non exact the performance should be higher.

The exact reallocation will perform reallocation of additional memory only up to the upper limit specified. When passing upper limit for in-memory during reallocation the cached data will be copied to disk if possible. When passing upper limit for disk memory during reallocation the appropriate exception is thrown. The performance should be higher if this option is turned off as no additional copying will be performed if possible, however this may also lead to pass upper limits specified for memory or disk.

```java
public static void setExactReallocateOnly(boolean value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | boolean | `true` if reallocation is exact; otherwise, `false`. |

### setMaxDiskSpaceForCache(int) {#setmaxdiskspaceforcache}

Sets the maximum available disk space for cache. The value specified is megabytes count.

Value of 0 will consume all available memory and serves as no upper limit.

```java
public static void setMaxDiskSpaceForCache(int value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int | The maximum available disk space for cache. |

### setMaxMemoryForCache(int) {#setmaxmemoryforcache}

Sets the maximum available memory for cache in memory. The value specified is megabytes count.

Value of 0 will consume all available memory and serves as no upper limit.

```java
public static void setMaxMemoryForCache(int value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int | The maximum memory for cache. |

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

* namespace [com.aspose.cad](../../com.aspose.cad/)
* assembly [Aspose.CAD](../../)

