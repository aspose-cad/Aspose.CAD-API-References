---
title: "CgmFile Class"
linktitle: "CgmFile"
articleTitle: "CgmFile"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.cgm.CgmFile class. CGM image class."
type: docs
weight: 20
url: "/java/com.aspose.cad.fileformats.cgm/cgmfile/"
keywords: "CgmFile, com.aspose.cad.fileformats.cgm, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## CgmFile class

CGM image class.

```java
public class CgmFile
```

## Methods

| Name | Description |
| --- | --- |
| [applyValues](#applyvalues)(CgmFile) | Copies the current meta information |
| [containsConsumableNumber](#containsconsumablenumber)(String) | Determines whether CGM contains a specific consumable number text |
| [containsFigureItemText](#containsfigureitemtext)(String) | Determines whether CGM contains a specific figure item text. |
| [containsTextElement](#containstextelement)(String) | Determines whether any text element equals the specified text. |
| [containsTorqueTextToFigItem](#containstorquetexttofigitem)(String, String) | Determines whether the torque text ("20 Nm (177 lb-in)" exists nearby the figure item) |
| [equals](#equals)(Object) |  |
| [getClass](#getclass)() |  |
| [getColourIndexPrecision](#getcolourindexprecision)() | Returns the current reading colour index precision. |
| [getColourModel](#getcolourmodel)() | Returns the current reading colour model. |
| [getColourPrecision](#getcolourprecision)() | Returns the current reading colour precision. |
| [getColourSelectionMode](#getcolourselectionmode)() | Returns the current reading colour selecion mode. |
| [getColourValueExtentMaximumColorValueRGB](#getcolourvalueextentmaximumcolorvaluergb)() | Returns the current reading MaximumColorValueRGB. |
| [getColourValueExtentMinimumColorValueRGB](#getcolourvalueextentminimumcolorvaluergb)() | Returns the current reading MinimumColorValueRGB. |
| [getCommands](#getcommands)() | The read CGM commands. |
| [getDeviceViewportSpecificationMode](#getdeviceviewportspecificationmode)() | Returns the current reading DeviceViewportSpecificationMode. |
| [getEdgeWidthSpecificationMode](#getedgewidthspecificationmode)() | Returns the current reading EdgeWidthSpecificationMode. |
| [getFigureItemTexts](#getfigureitemtexts)(boolean) | Returns all texts of the figure items. |
| [getGraphicName](#getgraphicname)() | Returns the title of the illustration. |
| [getIndexPrecision](#getindexprecision)() | Returns the current reading Index Precision. |
| [getInformation](#getinformation)(TextCommand) |  |
| [getIntegerPrecision](#getintegerprecision)() | Returns the current reading integer Precision. |
| [getInteriorStyleSpecificationMode](#getinteriorstylespecificationmode)() | Returns the current reading interior style SpecificationMode. |
| [getLineWidthSpecificationMode](#getlinewidthspecificationmode)() | Returns the current reading LineWidthSpecificationMode. |
| [getMarkerSizeSpecificationMode](#getmarkersizespecificationmode)() | Returns the current reading MarkerSizeSpecificationMode. |
| [getMessages](#getmessages)() | Any messages occured while reading or writing the file. |
| [getMetaTitle](#getmetatitle)() | Returns the title. |
| [getName](#getname)() | Returns the name of the file. |
| [getNamePrecision](#getnameprecision)() | Returns the current reading name Precision. |
| [getRealPrecision](#getrealprecision)() | Returns the current reading real Precision. |
| [getRealPrecisionProcessed](#getrealprecisionprocessed)() | Returns the current reading real Precision processed flag. |
| [getRectangles](#getrectangles)() | Returns all found rectangles. |
| [getRestrictedTextType](#getrestrictedtexttype)() | Returns the current reading RestrictedTextType. |
| [getVDCIntegerPrecision](#getvdcintegerprecision)() | Returns the current reading vdc integer Precision. |
| [getVDCRealPrecision](#getvdcrealprecision)() | Returns the current reading vdc real Precision. |
| [getVDCType](#getvdctype)() | Returns the current reading VDC Type. |
| [hashCode](#hashcode)() |  |
| [isWrittenDownToUp](#iswrittendowntoup)(TextCommand) | Determines whether text is rotated 90 dec counterwise |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [resetMetaDefinitions](#resetmetadefinitions)() | Resets settings like VDCRealPrecision or ColourModel |
| [setColourIndexPrecision](#setcolourindexprecision)(int) | Sets the current reading colour index precision |
| [setColourModel](#setcolourmodel)(int) | Sets the current reading colour model |
| [setColourPrecision](#setcolourprecision)(int) | Sets the current reading colour precision |
| [setColourSelectionMode](#setcolourselectionmode)(Type) | Sets the current reading colour selecion mode |
| [setColourValueExtentMaximumColorValueRGB](#setcolourvalueextentmaximumcolorvaluergb)(int[]) | Sets the current reading MaximumColorValueRGB |
| [setColourValueExtentMinimumColorValueRGB](#setcolourvalueextentminimumcolorvaluergb)(int[]) | Sets the current reading MinimumColorValueRGB |
| [setDeviceViewportSpecificationMode](#setdeviceviewportspecificationmode)(Mode) | Sets the current reading DeviceViewportSpecificationMode |
| [setEdgeWidthSpecificationMode](#setedgewidthspecificationmode)(SpecificationMode) | Sets the current reading EdgeWidthSpecificationMode |
| [setIndexPrecision](#setindexprecision)(int) | Sets the current reading Index Precision |
| [setIntegerPrecision](#setintegerprecision)(int) | Sets the current reading integer Precision |
| [setInteriorStyleSpecificationMode](#setinteriorstylespecificationmode)(SpecificationMode) | Sets the current reading interior style SpecificationMode |
| [setLineWidthSpecificationMode](#setlinewidthspecificationmode)(SpecificationMode) | Sets the current reading LineWidthSpecificationMode |
| [setMarkerSizeSpecificationMode](#setmarkersizespecificationmode)(SpecificationMode) | Sets the current reading MarkerSizeSpecificationMode |
| [setNamePrecision](#setnameprecision)(int) | Sets the current reading name Precision |
| [setRealPrecision](#setrealprecision)(Precision) | Sets the current reading real Precision |
| [setRealPrecisionProcessed](#setrealprecisionprocessed)(boolean) | Sets the current reading real Precision processed flag |
| [setRestrictedTextType](#setrestrictedtexttype)(int) | Sets the current reading RestrictedTextType |
| [setVDCIntegerPrecision](#setvdcintegerprecision)(int) | Sets the current reading vdc integer Precision |
| [setVDCRealPrecision](#setvdcrealprecision)(Precision) | Sets the current reading vdc real Precision |
| [setVDCType](#setvdctype)(Type) | Sets the current reading VDC Type |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### applyValues(CgmFile) {#applyvalues}

Copies the current meta information

```java
public final void applyValues(CgmFile file)
```

| Parameter | Type | Description |
| --- | --- | --- |
| file | CgmFile | The cgm file to copy from |

### containsConsumableNumber(String) {#containsconsumablenumber}

Determines whether CGM contains a specific consumable number text

```java
public final boolean containsConsumableNumber(String textToCheck)
```

| Parameter | Type | Description |
| --- | --- | --- |
| textToCheck | String | The text to check. |

**Returns:** boolean

### containsFigureItemText(String) {#containsfigureitemtext}

Determines whether CGM contains a specific figure item text.

```java
public final boolean containsFigureItemText(String textToCheck)
```

| Parameter | Type | Description |
| --- | --- | --- |
| textToCheck | String | The text to check. |

**Returns:** boolean

### containsTextElement(String) {#containstextelement}

Determines whether any text element equals the specified text.

```java
public final boolean containsTextElement(String text)
```

| Parameter | Type | Description |
| --- | --- | --- |
| text | String | The text. |

**Returns:** boolean

### containsTorqueTextToFigItem(String, String) {#containstorquetexttofigitem}

Determines whether the torque text ("20 Nm (177 lb-in)" exists nearby the figure item)

```java
public final boolean containsTorqueTextToFigItem(String torqueText, String figureItemNumber)
```

| Parameter | Type | Description |
| --- | --- | --- |
| torqueText | String | The torque text. |
| figureItemNumber | String | The figure item number. |

**Returns:** `true` if [contains torque text to fig item] [the specified torque text]; otherwise, `false`.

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

### getColourIndexPrecision() {#getcolourindexprecision}

Returns the current reading colour index precision.

```java
public final int getColourIndexPrecision()
```

**Returns:** the current reading colour index precision.

### getColourModel() {#getcolourmodel}

Returns the current reading colour model.

```java
public final int getColourModel()
```

**Returns:** the current reading colour model.

### getColourPrecision() {#getcolourprecision}

Returns the current reading colour precision.

```java
public final int getColourPrecision()
```

**Returns:** the current reading colour precision.

### getColourSelectionMode() {#getcolourselectionmode}

Returns the current reading colour selecion mode.

```java
public final ColourSelectionMode.Type getColourSelectionMode()
```

**Returns:** the current reading colour selecion mode.

### getColourValueExtentMaximumColorValueRGB() {#getcolourvalueextentmaximumcolorvaluergb}

Returns the current reading MaximumColorValueRGB.

```java
public final int[] getColourValueExtentMaximumColorValueRGB()
```

**Returns:** the current reading MaximumColorValueRGB.

### getColourValueExtentMinimumColorValueRGB() {#getcolourvalueextentminimumcolorvaluergb}

Returns the current reading MinimumColorValueRGB.

```java
public final int[] getColourValueExtentMinimumColorValueRGB()
```

**Returns:** the current reading MinimumColorValueRGB.

### getCommands() {#getcommands}

The read CGM commands.

```java
public final List<Command> getCommands()
```

**Returns:** the read CGM commands.

### getDeviceViewportSpecificationMode() {#getdeviceviewportspecificationmode}

Returns the current reading DeviceViewportSpecificationMode.

```java
public final DeviceViewportSpecificationMode.Mode getDeviceViewportSpecificationMode()
```

**Returns:** the current reading DeviceViewportSpecificationMode.

### getEdgeWidthSpecificationMode() {#getedgewidthspecificationmode}

Returns the current reading EdgeWidthSpecificationMode.

```java
public final SpecificationMode getEdgeWidthSpecificationMode()
```

**Returns:** the current reading EdgeWidthSpecificationMode.

### getFigureItemTexts(boolean) {#getfigureitemtexts}

Returns all texts of the figure items.

```java
public final List<String> getFigureItemTexts(boolean ignoreColor)
```

| Parameter | Type | Description |
| --- | --- | --- |
| ignoreColor | boolean | the ignoreColor. |

**Returns:** all texts of the figure items.

### getGraphicName() {#getgraphicname}

Returns the title of the illustration.

```java
public final String getGraphicName()
```

**Returns:** the title of the illustration.

### getIndexPrecision() {#getindexprecision}

Returns the current reading Index Precision.

```java
public final int getIndexPrecision()
```

**Returns:** the current reading Index Precision.

### getInformation(TextCommand) {#getinformation}

```java
public final TextInformation getInformation(TextCommand command)
```

| Parameter | Type | Description |
| --- | --- | --- |
| command | TextCommand |  |

**Returns:** [TextInformation](../../../com.aspose.cad.fileformats.cgm.classes/textinformation/)

### getIntegerPrecision() {#getintegerprecision}

Returns the current reading integer Precision.

```java
public final int getIntegerPrecision()
```

**Returns:** the current reading integer Precision.

### getInteriorStyleSpecificationMode() {#getinteriorstylespecificationmode}

Returns the current reading interior style SpecificationMode.

```java
public final SpecificationMode getInteriorStyleSpecificationMode()
```

**Returns:** the current reading interior style SpecificationMode.

### getLineWidthSpecificationMode() {#getlinewidthspecificationmode}

Returns the current reading LineWidthSpecificationMode.

```java
public final SpecificationMode getLineWidthSpecificationMode()
```

**Returns:** the current reading LineWidthSpecificationMode.

### getMarkerSizeSpecificationMode() {#getmarkersizespecificationmode}

Returns the current reading MarkerSizeSpecificationMode.

```java
public final SpecificationMode getMarkerSizeSpecificationMode()
```

**Returns:** the current reading MarkerSizeSpecificationMode.

### getMessages() {#getmessages}

Any messages occured while reading or writing the file.

```java
public final com.aspose.ms.System.Collections.Generic.IGenericEnumerable<Message> getMessages()
```

**Returns:** any messages occured while reading or writing the file.

### getMetaTitle() {#getmetatitle}

Returns the title.

```java
public final String getMetaTitle()
```

**Returns:** the title.

### getName() {#getname}

Returns the name of the file.

```java
public final String getName()
```

**Returns:** the name of the file.

### getNamePrecision() {#getnameprecision}

Returns the current reading name Precision.

```java
public final int getNamePrecision()
```

**Returns:** the current reading name Precision.

### getRealPrecision() {#getrealprecision}

Returns the current reading real Precision.

```java
public final Precision getRealPrecision()
```

**Returns:** the current reading real Precision.

### getRealPrecisionProcessed() {#getrealprecisionprocessed}

Returns the current reading real Precision processed flag.

```java
public final boolean getRealPrecisionProcessed()
```

**Returns:** the current reading real Precision processed flag.

### getRectangles() {#getrectangles}

Returns all found rectangles.

```java
public final List<CgmRectangle> getRectangles()
```

**Returns:** all found rectangles.

### getRestrictedTextType() {#getrestrictedtexttype}

Returns the current reading RestrictedTextType.

```java
public final int getRestrictedTextType()
```

**Returns:** the current reading RestrictedTextType.

### getVDCIntegerPrecision() {#getvdcintegerprecision}

Returns the current reading vdc integer Precision.

```java
public final int getVDCIntegerPrecision()
```

**Returns:** the current reading vdc integer Precision.

### getVDCRealPrecision() {#getvdcrealprecision}

Returns the current reading vdc real Precision.

```java
public final Precision getVDCRealPrecision()
```

**Returns:** the current reading vdc real Precision.

### getVDCType() {#getvdctype}

Returns the current reading VDC Type.

```java
public final VdcType.Type getVDCType()
```

**Returns:** the current reading VDC Type.

### hashCode() {#hashcode}

```java
public int hashCode()
```

**Returns:** int

### isWrittenDownToUp(TextCommand) {#iswrittendowntoup}

Determines whether text is rotated 90 dec counterwise

```java
public final boolean isWrittenDownToUp(TextCommand command)
```

| Parameter | Type | Description |
| --- | --- | --- |
| command | TextCommand | The command. |

**Returns:** determines whether text is rotated 90 dec counterwise.

### notify() {#notify}

```java
public final void notify()
```

### notifyAll() {#notifyall}

```java
public final void notifyAll()
```

### resetMetaDefinitions() {#resetmetadefinitions}

Resets settings like VDCRealPrecision or ColourModel

```java
public final void resetMetaDefinitions()
```

### setColourIndexPrecision(int) {#setcolourindexprecision}

Sets the current reading colour index precision

```java
public final void setColourIndexPrecision(int value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int | The value to set. |

### setColourModel(int) {#setcolourmodel}

Sets the current reading colour model

```java
public final void setColourModel(int value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int | The value to set. |

### setColourPrecision(int) {#setcolourprecision}

Sets the current reading colour precision

```java
public final void setColourPrecision(int value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int | The value to set. |

### setColourSelectionMode(Type) {#setcolourselectionmode}

Sets the current reading colour selecion mode

```java
public final void setColourSelectionMode(ColourSelectionMode.Type value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Type | The value to set. |

### setColourValueExtentMaximumColorValueRGB(int[]) {#setcolourvalueextentmaximumcolorvaluergb}

Sets the current reading MaximumColorValueRGB

```java
public final void setColourValueExtentMaximumColorValueRGB(int[] value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int[] | The value to set. |

### setColourValueExtentMinimumColorValueRGB(int[]) {#setcolourvalueextentminimumcolorvaluergb}

Sets the current reading MinimumColorValueRGB

```java
public final void setColourValueExtentMinimumColorValueRGB(int[] value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int[] | The value to set. |

### setDeviceViewportSpecificationMode(Mode) {#setdeviceviewportspecificationmode}

Sets the current reading DeviceViewportSpecificationMode

```java
public final void setDeviceViewportSpecificationMode(DeviceViewportSpecificationMode.Mode value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Mode | The value to set. |

### setEdgeWidthSpecificationMode(SpecificationMode) {#setedgewidthspecificationmode}

Sets the current reading EdgeWidthSpecificationMode

```java
public final void setEdgeWidthSpecificationMode(SpecificationMode value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | SpecificationMode | The value to set. |

### setIndexPrecision(int) {#setindexprecision}

Sets the current reading Index Precision

```java
public final void setIndexPrecision(int value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int | The value to set. |

### setIntegerPrecision(int) {#setintegerprecision}

Sets the current reading integer Precision

```java
public final void setIntegerPrecision(int value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int | The value to set. |

### setInteriorStyleSpecificationMode(SpecificationMode) {#setinteriorstylespecificationmode}

Sets the current reading interior style SpecificationMode

```java
public final void setInteriorStyleSpecificationMode(SpecificationMode value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | SpecificationMode | The value to set. |

### setLineWidthSpecificationMode(SpecificationMode) {#setlinewidthspecificationmode}

Sets the current reading LineWidthSpecificationMode

```java
public final void setLineWidthSpecificationMode(SpecificationMode value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | SpecificationMode | The value to set. |

### setMarkerSizeSpecificationMode(SpecificationMode) {#setmarkersizespecificationmode}

Sets the current reading MarkerSizeSpecificationMode

```java
public final void setMarkerSizeSpecificationMode(SpecificationMode value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | SpecificationMode | The value to set. |

### setNamePrecision(int) {#setnameprecision}

Sets the current reading name Precision

```java
public final void setNamePrecision(int value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int | The value to set. |

### setRealPrecision(Precision) {#setrealprecision}

Sets the current reading real Precision

```java
public final void setRealPrecision(Precision value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Precision | The value to set. |

### setRealPrecisionProcessed(boolean) {#setrealprecisionprocessed}

Sets the current reading real Precision processed flag

```java
public final void setRealPrecisionProcessed(boolean value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | boolean | The value to set. |

### setRestrictedTextType(int) {#setrestrictedtexttype}

Sets the current reading RestrictedTextType

```java
public final void setRestrictedTextType(int value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int | The value to set. |

### setVDCIntegerPrecision(int) {#setvdcintegerprecision}

Sets the current reading vdc integer Precision

```java
public final void setVDCIntegerPrecision(int value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int | The value to set. |

### setVDCRealPrecision(Precision) {#setvdcrealprecision}

Sets the current reading vdc real Precision

```java
public final void setVDCRealPrecision(Precision value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Precision | The value to set. |

### setVDCType(Type) {#setvdctype}

Sets the current reading VDC Type

```java
public final void setVDCType(VdcType.Type value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Type | The value to set. |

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

* namespace [com.aspose.cad.fileformats.cgm](../../com.aspose.cad.fileformats.cgm/)
* assembly [Aspose.CAD](../../)

