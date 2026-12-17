---
title: "TableStyleCellContent Class"
linktitle: "TableStyleCellContent"
articleTitle: "TableStyleCellContent"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.cad.cadobjects.tablestyle.TableStyleCellContent class. The TableStyleCellContent data"
type: docs
weight: 60
url: "/java/com.aspose.cad.fileformats.cad.cadobjects.tablestyle/tablestylecellcontent/"
keywords: "TableStyleCellContent, com.aspose.cad.fileformats.cad.cadobjects.tablestyle, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## TableStyleCellContent class

The TableStyleCellContent data

```java
public class TableStyleCellContent
```

## Constructors

| Name | Description |
| --- | --- |
| [TableStyleCellContent](#constructor)() | Initializes a new instance of the `TableStyleCellContent` class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getBackgroundColor](#getbackgroundcolor)() | The Background Color. |
| [getBlockScale](#getblockscale)() | The Block Scale. |
| [getBottomMargin](#getbottommargin)() | The Bottom Margin. |
| [getCellAlignment](#getcellalignment)() | The Cell Alignment: Top left = 1, Top center = 2, Top right = 3, Middle left = 4, Middle center = 5, Middle right = 6, Bottom left = 7, Bottom center = 8, Bottom right = 9 |
| [getCellBorders](#getcellborders)() | The Cell Borders. |
| [getCellStyleClass](#getcellstyleclass)() | The Cell Style Class, 1= data, 2 = label. The default value is label. |
| [getCellStyleId](#getcellstyleid)() | The Cell Style ID, 1 = title, 2 = header, 3 = data, 4 = table. Custom cell style ID’s are numbered starting at 101 |
| [getCellStyleName](#getcellstylename)() | The Cell Style Name. |
| [getCellStyleType](#getcellstyletype)() | Cell style type: Cell = 1, Row = 2, Column = 3, Formatted table data = 4, Table = 5 |
| [getClass](#getclass)() |  |
| [getContentColor](#getcontentcolor)() | The Content Color. |
| [getContentLayoutFlags](#getcontentlayoutflags)() | Content layout flags: Flow = 1, Stacked horizontal = 2, Stacked vertical = 4. |
| [getDataFlags](#getdataflags)() | The Data flags, 0 = no data, 1 = data is present. |
| [getHorizontalMargin](#gethorizontalmargin)() | The Horizontal Margin. |
| [getMarginFlag](#getmarginflag)() | The Margin Flag. |
| [getMarginHorizontalSpacing](#getmarginhorizontalspacing)() | The Margin Horizontal Spacing. |
| [getMarginVerticalSpacing](#getmarginverticalspacing)() | The Margin Vertical Spacing. |
| [getMergeFlags](#getmergeflags)() | The Merge flags, but may only for bits 0x8000 and 0x10000. |
| [getPropertyFlags](#getpropertyflags)() | The Property Flags. Contains property bit values for property Auto Scale only (0x100). |
| [getPropertyOverrideFlags1](#getpropertyoverrideflags1)() | The Property Override Flags1. |
| [getPropertyOverrideFlags2](#getpropertyoverrideflags2)() | The Property Override Flags2. |
| [getRightMargin](#getrightmargin)() | The Right Margin. |
| [getRotation](#getrotation)() | The Rotation. |
| [getTextHeight](#gettextheight)() | The Text Height. |
| [getTextStyleHandle](#gettextstylehandle)() | The TextStyle Handle. |
| [getUnknown1](#getunknown1)() | The Unknown1 parameter. |
| [getValueDataType](#getvaluedatatype)() | The Value Data Type. |
| [getValueFormatString](#getvalueformatstring)() | The Value Format String. |
| [getValueUnitType](#getvalueunittype)() | The Value Unit Type. |
| [getVerticalMargin](#getverticalmargin)() | The Vertical Margin. |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [setBackgroundColor](#setbackgroundcolor)(short) | The Background Color |
| [setBlockScale](#setblockscale)(double) | The Block Scale |
| [setBottomMargin](#setbottommargin)(double) | The Bottom Margin |
| [setCellAlignment](#setcellalignment)(int) | The Cell Alignment: Top left = 1, Top center = 2, Top right = 3, Middle left = 4, Middle center = 5, Middle right = 6, Bottom left = 7, Bottom center = 8, Bottom right = 9 |
| [setCellBorders](#setcellborders)(List&lt;TableStyleCellBorder&gt;) | The Cell Borders |
| [setCellStyleClass](#setcellstyleclass)(int) | The Cell Style Class, 1= data, 2 = label. The default value is label. |
| [setCellStyleId](#setcellstyleid)(int) | The Cell Style ID, 1 = title, 2 = header, 3 = data, 4 = table. Custom cell style ID’s are numbered starting at 101 |
| [setCellStyleName](#setcellstylename)(String) | The Cell Style Name |
| [setCellStyleType](#setcellstyletype)(int) | Cell style type: Cell = 1, Row = 2, Column = 3, Formatted table data = 4, Table = 5 |
| [setContentColor](#setcontentcolor)(short) | The Content Color |
| [setContentLayoutFlags](#setcontentlayoutflags)(int) | Content layout flags: Flow = 1, Stacked horizontal = 2, Stacked vertical = 4 |
| [setDataFlags](#setdataflags)(short) | The Data flags, 0 = no data, 1 = data is present |
| [setHorizontalMargin](#sethorizontalmargin)(double) | The Horizontal Margin |
| [setMarginFlag](#setmarginflag)(short) | The Margin Flag |
| [setMarginHorizontalSpacing](#setmarginhorizontalspacing)(double) | The Margin Horizontal Spacing |
| [setMarginVerticalSpacing](#setmarginverticalspacing)(double) | The Margin Vertical Spacing |
| [setMergeFlags](#setmergeflags)(int) | The Merge flags, but may only for bits 0x8000 and 0x10000. |
| [setPropertyFlags](#setpropertyflags)(int) | The Property Flags. Contains property bit values for property Auto Scale only (0x100). |
| [setPropertyOverrideFlags1](#setpropertyoverrideflags1)(int) | The Property Override Flags1 |
| [setPropertyOverrideFlags2](#setpropertyoverrideflags2)(int) | The Property Override Flags2 |
| [setRightMargin](#setrightmargin)(double) | The Right Margin |
| [setRotation](#setrotation)(double) | The Rotation |
| [setTextHeight](#settextheight)(double) | The Text Height |
| [setTextStyleHandle](#settextstylehandle)(String) | The TextStyle Handle |
| [setUnknown1](#setunknown1)(int) | The Unknown1 parameter |
| [setValueDataType](#setvaluedatatype)(int) | The Value Data Type |
| [setValueFormatString](#setvalueformatstring)(String) | The Value Format String |
| [setValueUnitType](#setvalueunittype)(int) | The Value Unit Type |
| [setVerticalMargin](#setverticalmargin)(double) | The Vertical Margin |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### TableStyleCellContent() {#constructor}

Initializes a new instance of the [`TableStyleCellContent`](../tablestylecellcontent/) class.

### equals(Object) {#equals}

```java
public boolean equals(Object arg0)
```

| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | Object |  |

**Returns:** boolean

### getBackgroundColor() {#getbackgroundcolor}

The Background Color.

```java
public final short getBackgroundColor()
```

**Returns:** the Background Color.

### getBlockScale() {#getblockscale}

The Block Scale.

```java
public final double getBlockScale()
```

**Returns:** the Block Scale.

### getBottomMargin() {#getbottommargin}

The Bottom Margin.

```java
public final double getBottomMargin()
```

**Returns:** the Bottom Margin.

### getCellAlignment() {#getcellalignment}

The Cell Alignment: Top left = 1, Top center = 2, Top right = 3, Middle left = 4, Middle center = 5,
Middle right = 6, Bottom left = 7, Bottom center = 8, Bottom right = 9

```java
public final int getCellAlignment()
```

**Returns:** the Cell Alignment: Top left = 1, Top center = 2, Top right = 3, Middle left = 4, Middle center = 5, Middle right = 6, Bottom left = 7, Bottom center = 8, Bottom right = 9.

### getCellBorders() {#getcellborders}

The Cell Borders.

```java
public final List<TableStyleCellBorder> getCellBorders()
```

**Returns:** the Cell Borders.

### getCellStyleClass() {#getcellstyleclass}

The Cell Style Class, 1= data, 2 = label. The default value is label.

```java
public final int getCellStyleClass()
```

**Returns:** the Cell Style Class, 1= data, 2 = label. The default value is label.

### getCellStyleId() {#getcellstyleid}

The Cell Style ID, 1 = title, 2 = header, 3 = data, 4 = table.
Custom cell style ID’s are numbered starting at 101

```java
public final int getCellStyleId()
```

**Returns:** the Cell Style ID, 1 = title, 2 = header, 3 = data, 4 = table. Custom cell style ID’s are numbered starting at 101.

### getCellStyleName() {#getcellstylename}

The Cell Style Name.

```java
public final String getCellStyleName()
```

**Returns:** the Cell Style Name.

### getCellStyleType() {#getcellstyletype}

Cell style type: Cell = 1, Row = 2, Column = 3, Formatted table data = 4, Table = 5

```java
public final int getCellStyleType()
```

**Returns:** cell style type: Cell = 1, Row = 2, Column = 3, Formatted table data = 4, Table = 5.

### getClass() {#getclass}

```java
public final Class getClass()
```

**Returns:** Class

### getContentColor() {#getcontentcolor}

The Content Color.

```java
public final short getContentColor()
```

**Returns:** the Content Color.

### getContentLayoutFlags() {#getcontentlayoutflags}

Content layout flags: Flow = 1, Stacked horizontal = 2, Stacked vertical = 4.

```java
public final int getContentLayoutFlags()
```

**Returns:** content layout flags: Flow = 1, Stacked horizontal = 2, Stacked vertical = 4.

### getDataFlags() {#getdataflags}

The Data flags, 0 = no data, 1 = data is present.

```java
public final short getDataFlags()
```

**Returns:** the Data flags, 0 = no data, 1 = data is present.

### getHorizontalMargin() {#gethorizontalmargin}

The Horizontal Margin.

```java
public final double getHorizontalMargin()
```

**Returns:** the Horizontal Margin.

### getMarginFlag() {#getmarginflag}

The Margin Flag.

```java
public final short getMarginFlag()
```

**Returns:** the Margin Flag.

### getMarginHorizontalSpacing() {#getmarginhorizontalspacing}

The Margin Horizontal Spacing.

```java
public final double getMarginHorizontalSpacing()
```

**Returns:** the Margin Horizontal Spacing.

### getMarginVerticalSpacing() {#getmarginverticalspacing}

The Margin Vertical Spacing.

```java
public final double getMarginVerticalSpacing()
```

**Returns:** the Margin Vertical Spacing.

### getMergeFlags() {#getmergeflags}

The Merge flags, but may only for bits 0x8000 and 0x10000.

```java
public final int getMergeFlags()
```

**Returns:** the Merge flags, but may only for bits 0x8000 and 0x10000.

### getPropertyFlags() {#getpropertyflags}

The Property Flags. Contains property bit values for property Auto Scale only (0x100).

```java
public final int getPropertyFlags()
```

**Returns:** the Property Flags. Contains property bit values for property Auto Scale only (0x100).

### getPropertyOverrideFlags1() {#getpropertyoverrideflags1}

The Property Override Flags1.

```java
public final int getPropertyOverrideFlags1()
```

**Returns:** the Property Override Flags1.

### getPropertyOverrideFlags2() {#getpropertyoverrideflags2}

The Property Override Flags2.

```java
public final int getPropertyOverrideFlags2()
```

**Returns:** the Property Override Flags2.

### getRightMargin() {#getrightmargin}

The Right Margin.

```java
public final double getRightMargin()
```

**Returns:** the Right Margin.

### getRotation() {#getrotation}

The Rotation.

```java
public final double getRotation()
```

**Returns:** the Rotation.

### getTextHeight() {#gettextheight}

The Text Height.

```java
public final double getTextHeight()
```

**Returns:** the Text Height.

### getTextStyleHandle() {#gettextstylehandle}

The TextStyle Handle.

```java
public final String getTextStyleHandle()
```

**Returns:** the TextStyle Handle.

### getUnknown1() {#getunknown1}

The Unknown1 parameter.

```java
public final int getUnknown1()
```

**Returns:** the Unknown1 parameter.

### getValueDataType() {#getvaluedatatype}

The Value Data Type.

```java
public final int getValueDataType()
```

**Returns:** the Value Data Type.

### getValueFormatString() {#getvalueformatstring}

The Value Format String.

```java
public final String getValueFormatString()
```

**Returns:** the Value Format String.

### getValueUnitType() {#getvalueunittype}

The Value Unit Type.

```java
public final int getValueUnitType()
```

**Returns:** the Value Unit Type.

### getVerticalMargin() {#getverticalmargin}

The Vertical Margin.

```java
public final double getVerticalMargin()
```

**Returns:** the Vertical Margin.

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

### setBackgroundColor(short) {#setbackgroundcolor}

The Background Color

```java
public final void setBackgroundColor(short value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | short | The value to set. |

### setBlockScale(double) {#setblockscale}

The Block Scale

```java
public final void setBlockScale(double value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | double | The value to set. |

### setBottomMargin(double) {#setbottommargin}

The Bottom Margin

```java
public final void setBottomMargin(double value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | double | The value to set. |

### setCellAlignment(int) {#setcellalignment}

The Cell Alignment: Top left = 1, Top center = 2, Top right = 3, Middle left = 4, Middle center = 5, Middle right = 6, Bottom left = 7, Bottom center = 8, Bottom right = 9

```java
public final void setCellAlignment(int value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int | The value to set. |

### setCellBorders(List&lt;TableStyleCellBorder&gt;) {#setcellborders}

The Cell Borders

```java
public final void setCellBorders(List<TableStyleCellBorder> value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | List<TableStyleCellBorder> | The value to set. |

### setCellStyleClass(int) {#setcellstyleclass}

The Cell Style Class, 1= data, 2 = label. The default value is label.

```java
public final void setCellStyleClass(int value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int | The value to set. |

### setCellStyleId(int) {#setcellstyleid}

The Cell Style ID, 1 = title, 2 = header, 3 = data, 4 = table. Custom cell style ID’s are numbered starting at 101

```java
public final void setCellStyleId(int value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int | The value to set. |

### setCellStyleName(String) {#setcellstylename}

The Cell Style Name

```java
public final void setCellStyleName(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | The value to set. |

### setCellStyleType(int) {#setcellstyletype}

Cell style type: Cell = 1, Row = 2, Column = 3, Formatted table data = 4, Table = 5

```java
public final void setCellStyleType(int value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int | The value to set. |

### setContentColor(short) {#setcontentcolor}

The Content Color

```java
public final void setContentColor(short value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | short | The value to set. |

### setContentLayoutFlags(int) {#setcontentlayoutflags}

Content layout flags: Flow = 1, Stacked horizontal = 2, Stacked vertical = 4

```java
public final void setContentLayoutFlags(int value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int | The value to set. |

### setDataFlags(short) {#setdataflags}

The Data flags, 0 = no data, 1 = data is present

```java
public final void setDataFlags(short value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | short | The value to set. |

### setHorizontalMargin(double) {#sethorizontalmargin}

The Horizontal Margin

```java
public final void setHorizontalMargin(double value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | double | The value to set. |

### setMarginFlag(short) {#setmarginflag}

The Margin Flag

```java
public final void setMarginFlag(short value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | short | The value to set. |

### setMarginHorizontalSpacing(double) {#setmarginhorizontalspacing}

The Margin Horizontal Spacing

```java
public final void setMarginHorizontalSpacing(double value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | double | The value to set. |

### setMarginVerticalSpacing(double) {#setmarginverticalspacing}

The Margin Vertical Spacing

```java
public final void setMarginVerticalSpacing(double value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | double | The value to set. |

### setMergeFlags(int) {#setmergeflags}

The Merge flags, but may only for bits 0x8000 and 0x10000.

```java
public final void setMergeFlags(int value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int | The value to set. |

### setPropertyFlags(int) {#setpropertyflags}

The Property Flags. Contains property bit values for property Auto Scale only (0x100).

```java
public final void setPropertyFlags(int value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int | The value to set. |

### setPropertyOverrideFlags1(int) {#setpropertyoverrideflags1}

The Property Override Flags1

```java
public final void setPropertyOverrideFlags1(int value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int | The value to set. |

### setPropertyOverrideFlags2(int) {#setpropertyoverrideflags2}

The Property Override Flags2

```java
public final void setPropertyOverrideFlags2(int value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int | The value to set. |

### setRightMargin(double) {#setrightmargin}

The Right Margin

```java
public final void setRightMargin(double value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | double | The value to set. |

### setRotation(double) {#setrotation}

The Rotation

```java
public final void setRotation(double value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | double | The value to set. |

### setTextHeight(double) {#settextheight}

The Text Height

```java
public final void setTextHeight(double value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | double | The value to set. |

### setTextStyleHandle(String) {#settextstylehandle}

The TextStyle Handle

```java
public final void setTextStyleHandle(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | The value to set. |

### setUnknown1(int) {#setunknown1}

The Unknown1 parameter

```java
public final void setUnknown1(int value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int | The value to set. |

### setValueDataType(int) {#setvaluedatatype}

The Value Data Type

```java
public final void setValueDataType(int value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int | The value to set. |

### setValueFormatString(String) {#setvalueformatstring}

The Value Format String

```java
public final void setValueFormatString(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | The value to set. |

### setValueUnitType(int) {#setvalueunittype}

The Value Unit Type

```java
public final void setValueUnitType(int value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int | The value to set. |

### setVerticalMargin(double) {#setverticalmargin}

The Vertical Margin

```java
public final void setVerticalMargin(double value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | double | The value to set. |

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

* namespace [com.aspose.cad.fileformats.cad.cadobjects.tablestyle](../../com.aspose.cad.fileformats.cad.cadobjects.tablestyle/)
* assembly [Aspose.CAD](../../)

