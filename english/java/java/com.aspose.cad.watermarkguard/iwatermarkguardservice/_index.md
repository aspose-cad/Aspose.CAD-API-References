---
title: "IWatermarkGuardService Interface"
linktitle: "IWatermarkGuardService"
articleTitle: "IWatermarkGuardService"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.watermarkguard.IWatermarkGuardService interface. Configures watermark embedding and validation for a loaded drawing. Setting an embed value sc..."
type: docs
weight: 20
url: "/java/com.aspose.cad.watermarkguard/iwatermarkguardservice/"
product_version: "26.10"
---
## IWatermarkGuardService interface

Configures watermark embedding and validation for a loaded drawing.

Setting an embed value schedules the operation; the watermark is written when the
drawing is saved. Setting a validation value schedules validation, which is completed
when [`IWatermarkGuardService.validationStatus()`](./validationstatus/) is requested. Text and image operations are mutually
exclusive: setting one clears the other operation of the same kind.

The following Java example embeds a text watermark and then validates it:

```java
public interface IWatermarkGuardService
```

## Methods

| Name | Description |
| --- | --- |
| embeddingStatus() | Returns the state of the most recent watermark embedding operation. A configured watermark remains WatermarkingStatus.PENDING until the drawing is saved. |
| getImageToEmbed() | Returns the image stream currently scheduled for embedding. |
| getImageToValidate() | Returns the image stream currently scheduled for validation. |
| getTextToEmbed() | Returns the text currently scheduled for embedding. |
| getTextToValidate() | Returns the text currently scheduled for validation. |
| setImageToEmbed(InputStream) | Schedules an image watermark for embedding on the next save operation. Configuring an image clears a text watermark that was previously scheduled. |
| setImageToValidate(InputStream) | Schedules validation of an image watermark in the loaded drawing. Call [`IWatermarkGuardService.validationStatus()`](./validationstatus/) to run the validation and obtain its result. Configuring an image clears a text watermark that was previously scheduled for validation. |
| setTextToEmbed(String) | Schedules a text watermark for embedding on the next save operation. Configuring text clears an image watermark that was previously scheduled. |
| setTextToValidate(String) | Schedules validation of a text watermark in the loaded drawing. Call [`IWatermarkGuardService.validationStatus()`](./validationstatus/) to run the validation and obtain its result. Configuring text clears an image watermark that was previously scheduled for validation. |
| validationStatus() | Runs a pending validation operation and returns its state. If no text or image was scheduled, the previously recorded state is returned unchanged. |

### See Also

* namespace [com.aspose.cad.watermarkguard](../../com.aspose.cad.watermarkguard/)
* assembly [Aspose.CAD](../../)

