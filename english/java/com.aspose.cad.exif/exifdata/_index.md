---
title: "ExifData Class"
linktitle: "ExifData"
articleTitle: "ExifData"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.exif.ExifData class. EXIF data container."
type: docs
weight: 20
url: "/java/com.aspose.cad.exif/exifdata/"
keywords: "ExifData, com.aspose.cad.exif, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## ExifData class

EXIF data container.

```java
public class ExifData extends TiffDataTypeController
```

## Constructors

| Name | Description |
| --- | --- |
| [ExifData](#constructor)() | Initializes a new instance of the `ExifData` class. |
| [ExifData](#constructor_1)(TiffDataType[]) | Initializes a new instance of the `ExifData` class with data from array. |
| [ExifData](#constructor_2)(TiffDataType[], TiffDataType[], TiffDataType[]) | Initializes a new instance of the `ExifData` class with data from array. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getApertureValue](#getaperturevalue)() | Returns the aperture value. |
| [getBodySerialNumber](#getbodyserialnumber)() | Returns camera body serial number. |
| [getBrightnessValue](#getbrightnessvalue)() | Returns the brightness value. |
| [getCFAPattern](#getcfapattern)() | Returns the CFA pattern. |
| [getCameraOwnerName](#getcameraownername)() | Returns camera owner name |
| [getClass](#getclass)() |  |
| [getColorSpace](#getcolorspace)() | Returns the color space. |
| [getCommonTags](#getcommontags)() | Returns tags, which belong to common section. This applies only to jpeg images, in tiff format tiffOptions are being used instead |
| [getComponentsConfiguration](#getcomponentsconfiguration)() | Returns the components configuration. |
| [getCompressedBitsPerPixel](#getcompressedbitsperpixel)() | Returns the compressed bits per pixel. |
| [getContrast](#getcontrast)() | Returns the contrast. |
| [getCustomRendered](#getcustomrendered)() | Returns the custom rendered. |
| [getDateTimeDigitized](#getdatetimedigitized)() | Returns the date time digitized. |
| [getDateTimeOriginal](#getdatetimeoriginal)() | Returns the date time original. |
| [getDeviceSettingDescription](#getdevicesettingdescription)() | Returns device settings description |
| [getDigitalZoomRatio](#getdigitalzoomratio)() | Returns the digital zoom ratio. |
| [getExifTags](#getexiftags)() | Returns tags which belong to EXIF section only. |
| [getExifVersion](#getexifversion)() | Returns the EXIF version. |
| [getExposureBiasValue](#getexposurebiasvalue)() | Returns the exposure bias value. |
| [getExposureIndex](#getexposureindex)() | Returns the exposure index. |
| [getExposureMode](#getexposuremode)() | Returns the exposure mode. |
| [getExposureProgram](#getexposureprogram)() | Returns the exposure program. |
| [getExposureTime](#getexposuretime)() | Returns the exposure time. |
| [getFNumber](#getfnumber)() | Returns the F-number. |
| [getFileSource](#getfilesource)() | Returns the file source type. |
| [getFlash](#getflash)() | Returns the flash. |
| [getFlashEnergy](#getflashenergy)() | Returns the flash energy. |
| [getFlashpixVersion](#getflashpixversion)() | Returns the flash pix version. |
| [getFocalLength](#getfocallength)() | Returns the focal length. |
| [getFocalLengthIn35MmFilm](#getfocallengthin35mmfilm)() | Returns the focal length in 35 mm film. |
| [getFocalPlaneResolutionUnit](#getfocalplaneresolutionunit)() | Returns the focal plane resolution unit. |
| [getFocalPlaneXResolution](#getfocalplanexresolution)() | Returns the focal plane x resolution. |
| [getFocalPlaneYResolution](#getfocalplaneyresolution)() | Returns the focal plane y resolution. |
| [getGPSAltitude](#getgpsaltitude)() | Returns the GPS altitude. |
| [getGPSAltitudeRef](#getgpsaltituderef)() | Returns the GPS altitude used as the reference altitude. |
| [getGPSAreaInformation](#getgpsareainformation)() | Returns the GPS area information. |
| [getGPSDOP](#getgpsdop)() | Returns the GPS DOP (data degree of precision). |
| [getGPSDateStamp](#getgpsdatestamp)() | Returns the GPS character string recording date and time information relative to UTC (Coordinated Universal Time). |
| [getGPSDestBearing](#getgpsdestbearing)() | Returns the GPS bearing to the destination point. |
| [getGPSDestBearingRef](#getgpsdestbearingref)() | Returns the GPS reference used for giving the bearing to the destination point. |
| [getGPSDestDistance](#getgpsdestdistance)() | Returns the GPS distance to the destination point. |
| [getGPSDestDistanceRef](#getgpsdestdistanceref)() | Returns the GPS unit used to express the distance to the destination point. |
| [getGPSDestLatitude](#getgpsdestlatitude)() | Returns the GPS latitude of the destination point. |
| [getGPSDestLatitudeRef](#getgpsdestlatituderef)() | Returns the GPS value which indicates whether the latitude of the destination point is north or south latitude. |
| [getGPSDestLongitude](#getgpsdestlongitude)() | Returns the GPS longitude of the destination point. |
| [getGPSDestLongitudeRef](#getgpsdestlongituderef)() | Returns the GPS value which indicates whether the longitude of the destination point is east or west longitude. |
| [getGPSDifferential](#getgpsdifferential)() | Returns a GPS value which indicates whether differential correction is applied to the GPS receiver. |
| [getGPSImgDirection](#getgpsimgdirection)() | Returns the GPS direction of the image when it was captured. |
| [getGPSImgDirectionRef](#getgpsimgdirectionref)() | Returns the GPS reference for giving the direction of the image when it is captured. |
| [getGPSLatitude](#getgpslatitude)() | Returns the GPS latitude. |
| [getGPSLatitudeRef](#getgpslatituderef)() | Returns the GPS latitude is north or south latitude. |
| [getGPSLongitude](#getgpslongitude)() | Returns the GPS longitude. |
| [getGPSLongitudeRef](#getgpslongituderef)() | Returns the GPS longitude is east or west longitude. |
| [getGPSMapDatum](#getgpsmapdatum)() | Returns the GPS geodetic survey data used by the GPS receiver. |
| [getGPSMeasureMode](#getgpsmeasuremode)() | Returns the GPS measurement mode. |
| [getGPSProcessingMethod](#getgpsprocessingmethod)() | Returns the GPS character string recording the name of the method used for location finding. |
| [getGPSSatellites](#getgpssatellites)() | Returns the GPS satellites used for measurements. |
| [getGPSSpeed](#getgpsspeed)() | Returns the speed of GPS receiver movement. |
| [getGPSSpeedRef](#getgpsspeedref)() | Returns the unit used to express the GPS receiver speed of movement. |
| [getGPSStatus](#getgpsstatus)() | Returns the status of the GPS receiver when the image is recorded. |
| [getGPSTags](#getgpstags)() | Returns tags, which belong to GPS section only. |
| [getGPSTimestamp](#getgpstimestamp)() | Returns the GPS time as UTC (Coordinated Universal Time). |
| [getGPSTrack](#getgpstrack)() | Returns direction of GPS receiver movement. |
| [getGPSTrackRef](#getgpstrackref)() | Returns the reference for giving the direction of GPS receiver movement. |
| [getGPSVersionID](#getgpsversionid)() | Returns the GPS version identifier. |
| [getGainControl](#getgaincontrol)() | Returns the degree of overall image gain adjustment. |
| [getGamma](#getgamma)() | Returns the gamma. |
| [getISOSpeed](#getisospeed)() | Returns ISO speed |
| [getISOSpeedLatitudeYYY](#getisospeedlatitudeyyy)() | Returns the ISO speed latitude yyy value of a camera or input device that is defined in ISO 12232. |
| [getISOSpeedLatitudeZZZ](#getisospeedlatitudezzz)() | Returns the ISO speed latitude zzz value of a camera or input device that is defined in ISO 12232. |
| [getImageUniqueID](#getimageuniqueid)() | Returns the image unique identifier. |
| [getLensMake](#getlensmake)() | Returns the maker of lens. |
| [getLensModel](#getlensmodel)() | Returns the lens model. |
| [getLensSerialNumber](#getlensserialnumber)() | Returns the lens serial number. |
| [getLensSpecification](#getlensspecification)() | Returns the lens specification |
| [getLightSource](#getlightsource)() | Returns the light source. |
| [getMake](#getmake)() | Returns the manufacturer of the recording equipment. |
| [getMakerNoteData](#getmakernotedata)() | Returns the maker note data. |
| [getMakerNoteRawData](#getmakernoterawdata)() | Returns the maker note raw data. |
| [getMakerNotes](#getmakernotes)() | Returns the maker notes. |
| [getMaxApertureValue](#getmaxaperturevalue)() | Returns the maximum aperture value. |
| [getMeteringMode](#getmeteringmode)() | Returns the metering mode. |
| [getOECF](#getoecf)() | Returns the Opto-Electric Conversion Function (OECF) specified in ISO 14524. |
| [getPhotographicSensitivity](#getphotographicsensitivity)() | Returns the photographic sensitivity. |
| [getPixelXDimension](#getpixelxdimension)() | Returns the pixel x dimension. |
| [getPixelYDimension](#getpixelydimension)() | Returns the pixel y dimension. |
| [getProperties](#getproperties)() | Returns all the EXIF tags (including common and GPS tags). |
| [getRecommendedExposureIndex](#getrecommendedexposureindex)() | Returns the recommended exposure index. |
| [getRelatedSoundFile](#getrelatedsoundfile)() | Returns the related sound file. |
| [getSaturation](#getsaturation)() | Returns the saturation. |
| [getSceneCaptureType](#getscenecapturetype)() | Returns the scene capture type. |
| [getSceneType](#getscenetype)() | Returns the scene type. |
| [getSensingMethod](#getsensingmethod)() | Returns the sensing method. |
| [getSensitivityType](#getsensitivitytype)() | Returns the sensitivity type. |
| [getSharpness](#getsharpness)() | Returns the sharpness. |
| [getShutterSpeedValue](#getshutterspeedvalue)() | Returns the shutter speed value. |
| [getSpatialFrequencyResponse](#getspatialfrequencyresponse)() | Returns the spatial frequency response. |
| [getSpectralSensitivity](#getspectralsensitivity)() | Returns the spectral sensitivity. |
| [getStandardOutputSensitivity](#getstandardoutputsensitivity)() | Returns standard output sensitivity |
| [getSubjectArea](#getsubjectarea)() | Returns the subject area. |
| [getSubjectDistance](#getsubjectdistance)() | Returns the subject distance. |
| [getSubjectDistanceRange](#getsubjectdistancerange)() | Returns the subject distance range. |
| [getSubjectLocation](#getsubjectlocation)() | Returns the subject location. |
| [getSubsecTime](#getsubsectime)() | Returns the fractions of seconds for the DateTime tag. |
| [getSubsecTimeDigitized](#getsubsectimedigitized)() | Returns the fractions of seconds for the DateTimeDigitized tag. |
| [getSubsecTimeOriginal](#getsubsectimeoriginal)() | Returns the fractions of seconds for the DateTimeOriginal tag. |
| [getUserComment](#getusercomment)() | Returns the user comment. |
| [getWhiteBalance](#getwhitebalance)() | Returns the white balance. |
| [getWhitePoint](#getwhitepoint)() | Returns the chromaticity of the white point of the image. |
| [hashCode](#hashcode)() |  |
| [isBigEndian](#isbigendian)() | Returns a value indicating whether the stream EXIF data created from is big endian. |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [removeTag](#removetag)(int) | Remove tag from container |
| [setApertureValue](#setaperturevalue)(TiffRational) | Sets the aperture value. |
| [setBigEndian](#setbigendian)(boolean) | Sets a value indicating whether the stream EXIF data created from is big endian. |
| [setBodySerialNumber](#setbodyserialnumber)(String) | Sets camera body serial number. |
| [setBrightnessValue](#setbrightnessvalue)(TiffSRational) | Sets the brightness value. |
| [setCFAPattern](#setcfapattern)(byte[]) | Sets the CFA pattern. |
| [setCameraOwnerName](#setcameraownername)(String) | Sets camera owner name |
| [setColorSpace](#setcolorspace)(int) | Sets the color space. |
| [setCommonTags](#setcommontags)(TiffDataType[]) | Sets tags, which belong to common section. This applies only to jpeg images, in tiff format tiffOptions are being used instead |
| [setComponentsConfiguration](#setcomponentsconfiguration)(byte[]) | Sets the components configuration. |
| [setCompressedBitsPerPixel](#setcompressedbitsperpixel)(TiffRational) | Sets the compressed bits per pixel. |
| [setContrast](#setcontrast)(int) | Sets the contrast. |
| [setCustomRendered](#setcustomrendered)(int) | Sets the custom rendered. |
| [setDateTimeDigitized](#setdatetimedigitized)(String) | Sets the date time digitized. |
| [setDateTimeOriginal](#setdatetimeoriginal)(String) | Sets the date time original. |
| [setDeviceSettingDescription](#setdevicesettingdescription)(byte[]) | Sets device settings description |
| [setDigitalZoomRatio](#setdigitalzoomratio)(TiffRational) | Sets the digital zoom ratio. |
| [setExifTags](#setexiftags)(TiffDataType[]) | Sets tags which belong to EXIF section only. |
| [setExifVersion](#setexifversion)(byte[]) | Sets the EXIF version. |
| [setExposureBiasValue](#setexposurebiasvalue)(TiffSRational) | Sets the exposure bias value. |
| [setExposureIndex](#setexposureindex)(TiffRational) | Sets the exposure index. |
| [setExposureMode](#setexposuremode)(int) | Sets the exposure mode. |
| [setExposureProgram](#setexposureprogram)(int) | Sets the exposure program. |
| [setExposureTime](#setexposuretime)(TiffRational) | Sets the exposure time. |
| [setFNumber](#setfnumber)(TiffRational) | Sets the F-number. |
| [setFileSource](#setfilesource)(byte) | Sets the file source type. |
| [setFlash](#setflash)(int) | Sets the flash. |
| [setFlashEnergy](#setflashenergy)(TiffRational) | Sets the flash energy. |
| [setFlashpixVersion](#setflashpixversion)(byte[]) | Sets the flash pix version. |
| [setFocalLength](#setfocallength)(TiffRational) | Sets the focal length. |
| [setFocalLengthIn35MmFilm](#setfocallengthin35mmfilm)(int) | Sets the focal length in 35 mm film. |
| [setFocalPlaneResolutionUnit](#setfocalplaneresolutionunit)(int) | Sets the focal plane resolution unit. |
| [setFocalPlaneXResolution](#setfocalplanexresolution)(TiffRational) | Sets the focal plane x resolution. |
| [setFocalPlaneYResolution](#setfocalplaneyresolution)(TiffRational) | Sets the focal plane y resolution. |
| [setGPSAltitude](#setgpsaltitude)(TiffRational) | Sets the GPS altitude. |
| [setGPSAltitudeRef](#setgpsaltituderef)(byte) | Sets the GPS altitude used as the reference altitude. |
| [setGPSAreaInformation](#setgpsareainformation)(byte[]) | Sets the GPS area information. |
| [setGPSDOP](#setgpsdop)(TiffRational) | Sets the GPS DOP (data degree of precision). |
| [setGPSDateStamp](#setgpsdatestamp)(String) | Sets the GPS character string recording date and time information relative to UTC (Coordinated Universal Time). |
| [setGPSDestBearing](#setgpsdestbearing)(TiffRational) | Sets the GPS bearing to the destination point. |
| [setGPSDestBearingRef](#setgpsdestbearingref)(String) | Sets the GPS reference used for giving the bearing to the destination point. |
| [setGPSDestDistance](#setgpsdestdistance)(TiffRational) | Sets the GPS distance to the destination point. |
| [setGPSDestDistanceRef](#setgpsdestdistanceref)(String) | Sets the GPS unit used to express the distance to the destination point. |
| [setGPSDestLatitude](#setgpsdestlatitude)(TiffRational[]) | Sets the GPS latitude of the destination point. |
| [setGPSDestLatitudeRef](#setgpsdestlatituderef)(String) | Sets the GPS value which indicates whether the latitude of the destination point is north or south latitude. |
| [setGPSDestLongitude](#setgpsdestlongitude)(TiffRational[]) | Sets the GPS longitude of the destination point. |
| [setGPSDestLongitudeRef](#setgpsdestlongituderef)(String) | Sets the GPS value which indicates whether the longitude of the destination point is east or west longitude. |
| [setGPSDifferential](#setgpsdifferential)(int) | Sets a GPS value which indicates whether differential correction is applied to the GPS receiver. |
| [setGPSImgDirection](#setgpsimgdirection)(TiffRational) | Sets the GPS direction of the image when it was captured. |
| [setGPSImgDirectionRef](#setgpsimgdirectionref)(String) | Sets the GPS reference for giving the direction of the image when it is captured. |
| [setGPSLatitude](#setgpslatitude)(TiffRational[]) | Sets the GPS latitude. |
| [setGPSLatitudeRef](#setgpslatituderef)(String) | Sets the GPS latitude is north or south latitude. |
| [setGPSLongitude](#setgpslongitude)(TiffRational[]) | Sets the GPS longitude. |
| [setGPSLongitudeRef](#setgpslongituderef)(String) | Sets the GPS longitude is east or west longitude. |
| [setGPSMapDatum](#setgpsmapdatum)(String) | Sets the GPS geodetic survey data used by the GPS receiver. |
| [setGPSMeasureMode](#setgpsmeasuremode)(String) | Sets the GPS measurement mode. |
| [setGPSProcessingMethod](#setgpsprocessingmethod)(byte[]) | Sets the GPS character string recording the name of the method used for location finding. |
| [setGPSSatellites](#setgpssatellites)(String) | Sets the GPS satellites used for measurements. |
| [setGPSSpeed](#setgpsspeed)(TiffRational) | Sets the speed of GPS receiver movement. |
| [setGPSSpeedRef](#setgpsspeedref)(String) | Sets the unit used to express the GPS receiver speed of movement. |
| [setGPSStatus](#setgpsstatus)(String) | Sets the status of the GPS receiver when the image is recorded. |
| [setGPSTags](#setgpstags)(TiffDataType[]) | Sets tags, which belong to GPS section only. |
| [setGPSTimestamp](#setgpstimestamp)(TiffRational[]) | Sets the GPS time as UTC (Coordinated Universal Time). |
| [setGPSTrack](#setgpstrack)(String) | Sets direction of GPS receiver movement. |
| [setGPSTrackRef](#setgpstrackref)(String) | Sets the reference for giving the direction of GPS receiver movement. |
| [setGPSVersionID](#setgpsversionid)(byte[]) | Sets the GPS version identifier. |
| [setGainControl](#setgaincontrol)(int) | Sets the degree of overall image gain adjustment. |
| [setGamma](#setgamma)(TiffRational) | Sets the gamma. |
| [setISOSpeed](#setisospeed)(long) | Sets ISO speed |
| [setISOSpeedLatitudeYYY](#setisospeedlatitudeyyy)(long) | Sets the ISO speed latitude yyy value of a camera or input device that is defined in ISO 12232. |
| [setISOSpeedLatitudeZZZ](#setisospeedlatitudezzz)(long) | Sets the ISO speed latitude zzz value of a camera or input device that is defined in ISO 12232. |
| [setImageUniqueID](#setimageuniqueid)(String) | Sets the image unique identifier. |
| [setLensMake](#setlensmake)(String) | Sets the maker of lens. |
| [setLensModel](#setlensmodel)(String) | Sets the lens model. |
| [setLensSerialNumber](#setlensserialnumber)(String) | Sets the lens serial number. |
| [setLensSpecification](#setlensspecification)(TiffRational[]) | Sets the lens specification |
| [setLightSource](#setlightsource)(int) | Sets the light source. |
| [setMake](#setmake)(String) | Sets the manufacturer of the recording equipment. |
| [setMakerNoteRawData](#setmakernoterawdata)(byte[]) | Sets the maker note raw data. |
| [setMaxApertureValue](#setmaxaperturevalue)(TiffRational) | Sets the maximum aperture value. |
| [setMeteringMode](#setmeteringmode)(int) | Sets the metering mode. |
| [setOECF](#setoecf)(byte[]) | Sets the Opto-Electric Conversion Function (OECF) specified in ISO 14524. |
| [setPhotographicSensitivity](#setphotographicsensitivity)(long) | Sets the photographic sensitivity. |
| [setPixelXDimension](#setpixelxdimension)(long) | Sets the pixel x dimension. |
| [setPixelYDimension](#setpixelydimension)(long) | Sets the pixel y dimension. |
| [setProperties](#setproperties)(TiffDataType[]) | Sets all the EXIF tags (including common and GPS tags). |
| [setRecommendedExposureIndex](#setrecommendedexposureindex)(long) | Sets the recommended exposure index. |
| [setRelatedSoundFile](#setrelatedsoundfile)(String) | Sets the related sound file. |
| [setSaturation](#setsaturation)(int) | Sets the saturation. |
| [setSceneCaptureType](#setscenecapturetype)(int) | Sets the scene capture type. |
| [setSceneType](#setscenetype)(byte) | Sets the scene type. |
| [setSensingMethod](#setsensingmethod)(int) | Sets the sensing method. |
| [setSensitivityType](#setsensitivitytype)(int) | Sets the sensitivity type. |
| [setSharpness](#setsharpness)(int) | Sets the sharpness. |
| [setShutterSpeedValue](#setshutterspeedvalue)(TiffSRational) | Sets the shutter speed value. |
| [setSpatialFrequencyResponse](#setspatialfrequencyresponse)(byte[]) | Sets the spatial frequency response. |
| [setSpectralSensitivity](#setspectralsensitivity)(String) | Sets the spectral sensitivity. |
| [setStandardOutputSensitivity](#setstandardoutputsensitivity)(long) | Sets standard output sensitivity |
| [setSubjectArea](#setsubjectarea)(int[]) | Sets the subject area. |
| [setSubjectDistance](#setsubjectdistance)(TiffRational) | Sets the subject distance. |
| [setSubjectDistanceRange](#setsubjectdistancerange)(int) | Sets the subject distance range. |
| [setSubjectLocation](#setsubjectlocation)(int[]) | Sets the subject location. |
| [setSubsecTime](#setsubsectime)(String) | Sets the fractions of seconds for the DateTime tag. |
| [setSubsecTimeDigitized](#setsubsectimedigitized)(String) | Sets the fractions of seconds for the DateTimeDigitized tag. |
| [setSubsecTimeOriginal](#setsubsectimeoriginal)(String) | Sets the fractions of seconds for the DateTimeOriginal tag. |
| [setUserComment](#setusercomment)(String) | Sets the user comment. |
| [setWhiteBalance](#setwhitebalance)(int) | Sets the white balance. |
| [setWhitePoint](#setwhitepoint)(TiffRational[]) | Sets the chromaticity of the white point of the image. |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### ExifData() {#constructor}

Initializes a new instance of the `ExifData` class.

### ExifData(TiffDataType[]) {#constructor_1}

Initializes a new instance of the `ExifData` class with data from array.

| Parameter | Type | Description |
| --- | --- | --- |
| exifdata | TiffDataType[] | Array of EXIF tags together with common and GPS tags. |

### ExifData(TiffDataType[], TiffDataType[], TiffDataType[]) {#constructor_2}

Initializes a new instance of the `ExifData` class with data from array.

| Parameter | Type | Description |
| --- | --- | --- |
| commonTags | TiffDataType[] | The common tags. |
| exifTags | TiffDataType[] | The EXIF tags. |
| gpsTags | TiffDataType[] | The GPS tags. |

### equals(Object) {#equals}

```java
public boolean equals(Object arg0)
```

| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | Object |  |

**Returns:** boolean

### getApertureValue() {#getaperturevalue}

Returns the aperture value.

The aperture value.

```java
public TiffRational getApertureValue()
```

**Returns:** the aperture value.

### getBodySerialNumber() {#getbodyserialnumber}

Returns camera body serial number.

The body serial number.

```java
public String getBodySerialNumber()
```

**Returns:** camera body serial number. The body serial number.

### getBrightnessValue() {#getbrightnessvalue}

Returns the brightness value.

The brightness value.

```java
public TiffSRational getBrightnessValue()
```

**Returns:** the brightness value.

### getCFAPattern() {#getcfapattern}

Returns the CFA pattern.

The CFA pattern.

```java
public byte[] getCFAPattern()
```

**Returns:** the CFA pattern.

### getCameraOwnerName() {#getcameraownername}

Returns camera owner name

The name of the camera owner.

```java
public String getCameraOwnerName()
```

**Returns:** camera owner name The name of the camera owner.

### getClass() {#getclass}

```java
public final Class getClass()
```

**Returns:** Class

### getColorSpace() {#getcolorspace}

Returns the color space.

The color space.

```java
public int getColorSpace()
```

**Returns:** the color space.

### getCommonTags() {#getcommontags}

Returns tags, which belong to common section. This applies only to jpeg images, in tiff format tiffOptions are being used instead

The common section tags.

```java
public TiffDataType[] getCommonTags()
```

**Returns:** tags, which belong to common section. This applies only to jpeg images, in tiff format tiffOptions are being used instead The common section tags.

### getComponentsConfiguration() {#getcomponentsconfiguration}

Returns the components configuration.

The components configuration.

```java
public byte[] getComponentsConfiguration()
```

**Returns:** the components configuration.

### getCompressedBitsPerPixel() {#getcompressedbitsperpixel}

Returns the compressed bits per pixel.

The compressed bits per pixel.

```java
public TiffRational getCompressedBitsPerPixel()
```

**Returns:** the compressed bits per pixel.

### getContrast() {#getcontrast}

Returns the contrast.

The contrast.

```java
public int getContrast()
```

**Returns:** the contrast.

### getCustomRendered() {#getcustomrendered}

Returns the custom rendered.

The custom rendered.

```java
public int getCustomRendered()
```

**Returns:** the custom rendered.

### getDateTimeDigitized() {#getdatetimedigitized}

Returns the date time digitized.

The date time digitized.

```java
public String getDateTimeDigitized()
```

**Returns:** the date time digitized.

### getDateTimeOriginal() {#getdatetimeoriginal}

Returns the date time original.

The date time original.

```java
public String getDateTimeOriginal()
```

**Returns:** the date time original.

### getDeviceSettingDescription() {#getdevicesettingdescription}

Returns device settings description

The device setting description.

```java
public byte[] getDeviceSettingDescription()
```

**Returns:** device settings description The device setting description.

### getDigitalZoomRatio() {#getdigitalzoomratio}

Returns the digital zoom ratio.

The digital zoom ratio.

```java
public TiffRational getDigitalZoomRatio()
```

**Returns:** the digital zoom ratio.

### getExifTags() {#getexiftags}

Returns tags which belong to EXIF section only.

The EXIF section tags.

```java
public TiffDataType[] getExifTags()
```

**Returns:** tags which belong to EXIF section only. The EXIF section tags.

### getExifVersion() {#getexifversion}

Returns the EXIF version.

The EXIF version.

```java
public byte[] getExifVersion()
```

**Returns:** the EXIF version.

### getExposureBiasValue() {#getexposurebiasvalue}

Returns the exposure bias value.

The exposure bias value.

```java
public TiffSRational getExposureBiasValue()
```

**Returns:** the exposure bias value.

### getExposureIndex() {#getexposureindex}

Returns the exposure index.

The index of the exposure.

```java
public TiffRational getExposureIndex()
```

**Returns:** the exposure index. The index of the exposure.

### getExposureMode() {#getexposuremode}

Returns the exposure mode.

The exposure mode.

```java
public int getExposureMode()
```

**Returns:** the exposure mode.

### getExposureProgram() {#getexposureprogram}

Returns the exposure program.

The exposure program.

```java
public int getExposureProgram()
```

**Returns:** the exposure program.

### getExposureTime() {#getexposuretime}

Returns the exposure time.

The exposure time.

```java
public TiffRational getExposureTime()
```

**Returns:** the exposure time.

### getFNumber() {#getfnumber}

Returns the F-number.

The F-number.

```java
public TiffRational getFNumber()
```

**Returns:** the F-number.

### getFileSource() {#getfilesource}

Returns the file source type.

The file source type.

```java
public byte getFileSource()
```

**Returns:** the file source type.

### getFlash() {#getflash}

Returns the flash.

The flash.

```java
public int getFlash()
```

**Returns:** the flash.

### getFlashEnergy() {#getflashenergy}

Returns the flash energy.

The flash energy.

```java
public TiffRational getFlashEnergy()
```

**Returns:** the flash energy.

### getFlashpixVersion() {#getflashpixversion}

Returns the flash pix version.

The flash pix version.

```java
public byte[] getFlashpixVersion()
```

**Returns:** the flash pix version.

### getFocalLength() {#getfocallength}

Returns the focal length.

The length of the focal.

```java
public TiffRational getFocalLength()
```

**Returns:** the focal length. The length of the focal.

### getFocalLengthIn35MmFilm() {#getfocallengthin35mmfilm}

Returns the focal length in 35 mm film.

The focal length in35 mm film.

```java
public int getFocalLengthIn35MmFilm()
```

**Returns:** the focal length in 35 mm film. The focal length in35 mm film.

### getFocalPlaneResolutionUnit() {#getfocalplaneresolutionunit}

Returns the focal plane resolution unit.

The focal plane resolution unit.

```java
public int getFocalPlaneResolutionUnit()
```

**Returns:** the focal plane resolution unit.

### getFocalPlaneXResolution() {#getfocalplanexresolution}

Returns the focal plane x resolution.

The focal plane x resolution.

```java
public TiffRational getFocalPlaneXResolution()
```

**Returns:** the focal plane x resolution.

### getFocalPlaneYResolution() {#getfocalplaneyresolution}

Returns the focal plane y resolution.

The focal plane y resolution.

```java
public TiffRational getFocalPlaneYResolution()
```

**Returns:** the focal plane y resolution.

### getGPSAltitude() {#getgpsaltitude}

Returns the GPS altitude.

The GPS altitude.

```java
public TiffRational getGPSAltitude()
```

**Returns:** the GPS altitude.

### getGPSAltitudeRef() {#getgpsaltituderef}

Returns the GPS altitude used as the reference altitude.

The GPS altitude used as the reference altitude.

```java
public byte getGPSAltitudeRef()
```

**Returns:** the GPS altitude used as the reference altitude.

### getGPSAreaInformation() {#getgpsareainformation}

Returns the GPS area information.

The GPS area information.

```java
public byte[] getGPSAreaInformation()
```

**Returns:** the GPS area information.

### getGPSDOP() {#getgpsdop}

Returns the GPS DOP (data degree of precision).

The GPS DOP (data degree of precision).

```java
public TiffRational getGPSDOP()
```

**Returns:** the GPS DOP (data degree of precision).

### getGPSDateStamp() {#getgpsdatestamp}

Returns the GPS character string recording date and time information relative to UTC (Coordinated Universal Time).

The GPS character string recording date and time information relative to UTC (Coordinated Universal Time).

```java
public String getGPSDateStamp()
```

**Returns:** the GPS character string recording date and time information relative to UTC (Coordinated Universal Time).

### getGPSDestBearing() {#getgpsdestbearing}

Returns the GPS bearing to the destination point.

The GPS bearing to the destination point.

```java
public TiffRational getGPSDestBearing()
```

**Returns:** the GPS bearing to the destination point.

### getGPSDestBearingRef() {#getgpsdestbearingref}

Returns the GPS reference used for giving the bearing to the destination point.

The GPS reference used for giving the bearing to the destination point.

```java
public String getGPSDestBearingRef()
```

**Returns:** the GPS reference used for giving the bearing to the destination point.

### getGPSDestDistance() {#getgpsdestdistance}

Returns the GPS distance to the destination point.

The GPS distance to the destination point.

```java
public TiffRational getGPSDestDistance()
```

**Returns:** the GPS distance to the destination point.

### getGPSDestDistanceRef() {#getgpsdestdistanceref}

Returns the GPS unit used to express the distance to the destination point.

The GPS unit used to express the distance to the destination point.

```java
public String getGPSDestDistanceRef()
```

**Returns:** the GPS unit used to express the distance to the destination point.

### getGPSDestLatitude() {#getgpsdestlatitude}

Returns the GPS latitude of the destination point.

The GPS latitude of the destination point.

```java
public TiffRational[] getGPSDestLatitude()
```

**Returns:** the GPS latitude of the destination point.

### getGPSDestLatitudeRef() {#getgpsdestlatituderef}

Returns the GPS value which indicates whether the latitude of the destination point is north or south latitude.

The GPS value which indicates whether the latitude of the destination point is north or south latitude.

```java
public String getGPSDestLatitudeRef()
```

**Returns:** the GPS value which indicates whether the latitude of the destination point is north or south latitude.

### getGPSDestLongitude() {#getgpsdestlongitude}

Returns the GPS longitude of the destination point.

The GPS longitude of the destination point.

```java
public TiffRational[] getGPSDestLongitude()
```

**Returns:** the GPS longitude of the destination point.

### getGPSDestLongitudeRef() {#getgpsdestlongituderef}

Returns the GPS value which indicates whether the longitude of the destination point is east or west longitude.

The GPS value which indicates whether the longitude of the destination point is east or west longitude.

```java
public String getGPSDestLongitudeRef()
```

**Returns:** the GPS value which indicates whether the longitude of the destination point is east or west longitude.

### getGPSDifferential() {#getgpsdifferential}

Returns a GPS value which indicates whether differential correction is applied to the GPS receiver.

The GPS value which indicates whether differential correction is applied to the GPS receiver.

```java
public int getGPSDifferential()
```

**Returns:** a GPS value which indicates whether differential correction is applied to the GPS receiver. The GPS value which indicates whether differential correction is applied to the GPS receiver.

### getGPSImgDirection() {#getgpsimgdirection}

Returns the GPS direction of the image when it was captured.

The GPS direction of the image when it was captured.

```java
public TiffRational getGPSImgDirection()
```

**Returns:** the GPS direction of the image when it was captured.

### getGPSImgDirectionRef() {#getgpsimgdirectionref}

Returns the GPS reference for giving the direction of the image when it is captured.

The GPS reference for giving the direction of the image when it is captured.

```java
public String getGPSImgDirectionRef()
```

**Returns:** the GPS reference for giving the direction of the image when it is captured.

### getGPSLatitude() {#getgpslatitude}

Returns the GPS latitude.

The GPS latitude.

```java
public TiffRational[] getGPSLatitude()
```

**Returns:** the GPS latitude.

### getGPSLatitudeRef() {#getgpslatituderef}

Returns the GPS latitude is north or south latitude.

The GPS latitude is north or south latitude.

```java
public String getGPSLatitudeRef()
```

**Returns:** the GPS latitude is north or south latitude.

### getGPSLongitude() {#getgpslongitude}

Returns the GPS longitude.

The GPS longitude.

```java
public TiffRational[] getGPSLongitude()
```

**Returns:** the GPS longitude.

### getGPSLongitudeRef() {#getgpslongituderef}

Returns the GPS longitude is east or west longitude.

The GPS longitude is east or west longitude.

```java
public String getGPSLongitudeRef()
```

**Returns:** the GPS longitude is east or west longitude.

### getGPSMapDatum() {#getgpsmapdatum}

Returns the GPS geodetic survey data used by the GPS receiver.

The GPS geodetic survey data used by the GPS receiver.

```java
public String getGPSMapDatum()
```

**Returns:** the GPS geodetic survey data used by the GPS receiver.

### getGPSMeasureMode() {#getgpsmeasuremode}

Returns the GPS measurement mode.

The GPS measurement mode.

```java
public String getGPSMeasureMode()
```

**Returns:** the GPS measurement mode.

### getGPSProcessingMethod() {#getgpsprocessingmethod}

Returns the GPS character string recording the name of the method used for location finding.

The GPS character string recording the name of the method used for location finding.

```java
public byte[] getGPSProcessingMethod()
```

**Returns:** the GPS character string recording the name of the method used for location finding.

### getGPSSatellites() {#getgpssatellites}

Returns the GPS satellites used for measurements.

The GPS satellites used for measurements.

```java
public String getGPSSatellites()
```

**Returns:** the GPS satellites used for measurements.

### getGPSSpeed() {#getgpsspeed}

Returns the speed of GPS receiver movement.

The speed of GPS receiver movement.

```java
public TiffRational getGPSSpeed()
```

**Returns:** the speed of GPS receiver movement.

### getGPSSpeedRef() {#getgpsspeedref}

Returns the unit used to express the GPS receiver speed of movement.

The unit used to express the GPS receiver speed of movement.

```java
public String getGPSSpeedRef()
```

**Returns:** the unit used to express the GPS receiver speed of movement.

### getGPSStatus() {#getgpsstatus}

Returns the status of the GPS receiver when the image is recorded.

The status of the GPS receiver when the image is recorded.

```java
public String getGPSStatus()
```

**Returns:** the status of the GPS receiver when the image is recorded.

### getGPSTags() {#getgpstags}

Returns tags, which belong to GPS section only.

The GPS tags.

```java
public TiffDataType[] getGPSTags()
```

**Returns:** tags, which belong to GPS section only. The GPS tags.

### getGPSTimestamp() {#getgpstimestamp}

Returns the GPS time as UTC (Coordinated Universal Time).

The GPS time as UTC (Coordinated Universal Time).

```java
public TiffRational[] getGPSTimestamp()
```

**Returns:** the GPS time as UTC (Coordinated Universal Time).

### getGPSTrack() {#getgpstrack}

Returns direction of GPS receiver movement.

The direction of GPS receiver movement.

```java
public String getGPSTrack()
```

**Returns:** direction of GPS receiver movement. The direction of GPS receiver movement.

### getGPSTrackRef() {#getgpstrackref}

Returns the reference for giving the direction of GPS receiver movement.

The reference for giving the direction of GPS receiver movement.

```java
public String getGPSTrackRef()
```

**Returns:** the reference for giving the direction of GPS receiver movement.

### getGPSVersionID() {#getgpsversionid}

Returns the GPS version identifier.

The GPS version identifier.

```java
public byte[] getGPSVersionID()
```

**Returns:** the GPS version identifier.

### getGainControl() {#getgaincontrol}

Returns the degree of overall image gain adjustment.

The degree of overall image gain adjustment.

```java
public int getGainControl()
```

**Returns:** the degree of overall image gain adjustment.

### getGamma() {#getgamma}

Returns the gamma.

The gamma value.

```java
public TiffRational getGamma()
```

**Returns:** the gamma. The gamma value.

### getISOSpeed() {#getisospeed}

Returns ISO speed

The ISO speed.

```java
public long getISOSpeed()
```

**Returns:** iSO speed The ISO speed.

### getISOSpeedLatitudeYYY() {#getisospeedlatitudeyyy}

Returns the ISO speed latitude yyy value of a camera or input device that is defined in ISO 12232.

The ISO speed latitude yyy value of a camera or input device that is defined in ISO 12232.

This tag shall not be recorded without ISOSpeed and ISOSpeedLatitudezzz

```java
public long getISOSpeedLatitudeYYY()
```

**Returns:** the ISO speed latitude yyy value of a camera or input device that is defined in ISO 12232. This tag shall not be recorded without ISOSpeed and ISOSpeedLatitudezzz.

### getISOSpeedLatitudeZZZ() {#getisospeedlatitudezzz}

Returns the ISO speed latitude zzz value of a camera or input device that is defined in ISO 12232.

The ISO speed latitude zzz value of a camera or input device that is defined in ISO 12232.

This tag shall not be recorded without ISOSpeed and ISOSpeedLatitudeyyy

```java
public long getISOSpeedLatitudeZZZ()
```

**Returns:** the ISO speed latitude zzz value of a camera or input device that is defined in ISO 12232. This tag shall not be recorded without ISOSpeed and ISOSpeedLatitudeyyy.

### getImageUniqueID() {#getimageuniqueid}

Returns the image unique identifier.

The image unique identifier.

```java
public String getImageUniqueID()
```

**Returns:** the image unique identifier.

### getLensMake() {#getlensmake}

Returns the maker of lens.

The lens maker.

```java
public String getLensMake()
```

**Returns:** the maker of lens. The lens maker.

### getLensModel() {#getlensmodel}

Returns the lens model.

The lens model.

```java
public String getLensModel()
```

**Returns:** the lens model.

### getLensSerialNumber() {#getlensserialnumber}

Returns the lens serial number.

The lens serial number.

```java
public String getLensSerialNumber()
```

**Returns:** the lens serial number.

### getLensSpecification() {#getlensspecification}

Returns the lens specification

The lens specification.

```java
public TiffRational[] getLensSpecification()
```

**Returns:** the lens specification The lens specification.

### getLightSource() {#getlightsource}

Returns the light source.

The light source.

```java
public int getLightSource()
```

**Returns:** the light source.

### getMake() {#getmake}

Returns the manufacturer of the recording equipment.

The manufacturer of the recording equipment.

```java
public String getMake()
```

**Returns:** the manufacturer of the recording equipment.

### getMakerNoteData() {#getmakernotedata}

Returns the maker note data.

The maker note data.

```java
public TiffDataType[] getMakerNoteData()
```

**Returns:** the maker note data.

### getMakerNoteRawData() {#getmakernoterawdata}

Returns the maker note raw data.

The maker note raw data.

```java
public byte[] getMakerNoteRawData()
```

**Returns:** the maker note raw data.

### getMakerNotes() {#getmakernotes}

Returns the maker notes.

The maker notes.

```java
public final com.aspose.imaging.exif.MakerNote[] getMakerNotes()
```

**Returns:** the maker notes.

### getMaxApertureValue() {#getmaxaperturevalue}

Returns the maximum aperture value.

The maximum aperture value.

```java
public TiffRational getMaxApertureValue()
```

**Returns:** the maximum aperture value.

### getMeteringMode() {#getmeteringmode}

Returns the metering mode.

The metering mode.

```java
public int getMeteringMode()
```

**Returns:** the metering mode.

### getOECF() {#getoecf}

Returns the Opto-Electric Conversion Function (OECF) specified in ISO 14524.

The Opto-Electric Conversion Function (OECF) specified in ISO 14524.

```java
public byte[] getOECF()
```

**Returns:** the Opto-Electric Conversion Function (OECF) specified in ISO 14524.

### getPhotographicSensitivity() {#getphotographicsensitivity}

Returns the photographic sensitivity.

The photographic sensitivity.

```java
public long getPhotographicSensitivity()
```

**Returns:** the photographic sensitivity.

### getPixelXDimension() {#getpixelxdimension}

Returns the pixel x dimension.

The pixel x dimension.

```java
public long getPixelXDimension()
```

**Returns:** the pixel x dimension.

### getPixelYDimension() {#getpixelydimension}

Returns the pixel y dimension.

The pixel y dimension.

```java
public long getPixelYDimension()
```

**Returns:** the pixel y dimension.

### getProperties() {#getproperties}

Returns all the EXIF tags (including common and GPS tags).

The EXIF tags (including common and GPS tags).

```java
public TiffDataType[] getProperties()
```

**Returns:** all the EXIF tags (including common and GPS tags). The EXIF tags (including common and GPS tags).

### getRecommendedExposureIndex() {#getrecommendedexposureindex}

Returns the recommended exposure index.

The recommended exposure index.

```java
public long getRecommendedExposureIndex()
```

**Returns:** the recommended exposure index.

### getRelatedSoundFile() {#getrelatedsoundfile}

Returns the related sound file.

The related sound file.

```java
public String getRelatedSoundFile()
```

**Returns:** the related sound file.

### getSaturation() {#getsaturation}

Returns the saturation.

The saturation.

```java
public int getSaturation()
```

**Returns:** the saturation.

### getSceneCaptureType() {#getscenecapturetype}

Returns the scene capture type.

The type of the scene capture.

```java
public int getSceneCaptureType()
```

**Returns:** the scene capture type. The type of the scene capture.

### getSceneType() {#getscenetype}

Returns the scene type.

The type of the scene.

```java
public byte getSceneType()
```

**Returns:** the scene type. The type of the scene.

### getSensingMethod() {#getsensingmethod}

Returns the sensing method.

The sensing method.

```java
public int getSensingMethod()
```

**Returns:** the sensing method.

### getSensitivityType() {#getsensitivitytype}

Returns the sensitivity type.

The type of the sensitivity.

```java
public int getSensitivityType()
```

**Returns:** the sensitivity type. The type of the sensitivity.

### getSharpness() {#getsharpness}

Returns the sharpness.

The sharpness.

```java
public int getSharpness()
```

**Returns:** the sharpness.

### getShutterSpeedValue() {#getshutterspeedvalue}

Returns the shutter speed value.

The shutter speed value.

```java
public TiffSRational getShutterSpeedValue()
```

**Returns:** the shutter speed value.

### getSpatialFrequencyResponse() {#getspatialfrequencyresponse}

Returns the spatial frequency response.

The spatial frequency response.

```java
public byte[] getSpatialFrequencyResponse()
```

**Returns:** the spatial frequency response.

### getSpectralSensitivity() {#getspectralsensitivity}

Returns the spectral sensitivity.

The spectral sensitivity.

```java
public String getSpectralSensitivity()
```

**Returns:** the spectral sensitivity.

### getStandardOutputSensitivity() {#getstandardoutputsensitivity}

Returns standard output sensitivity

The standard output sensitivity.

```java
public long getStandardOutputSensitivity()
```

**Returns:** standard output sensitivity The standard output sensitivity.

### getSubjectArea() {#getsubjectarea}

Returns the subject area.

The subject area.

```java
public int[] getSubjectArea()
```

**Returns:** the subject area.

### getSubjectDistance() {#getsubjectdistance}

Returns the subject distance.

The subject distance.

```java
public TiffRational getSubjectDistance()
```

**Returns:** the subject distance.

### getSubjectDistanceRange() {#getsubjectdistancerange}

Returns the subject distance range.

The subject distance range.

```java
public int getSubjectDistanceRange()
```

**Returns:** the subject distance range.

### getSubjectLocation() {#getsubjectlocation}

Returns the subject location.

The subject location.

```java
public int[] getSubjectLocation()
```

**Returns:** the subject location.

### getSubsecTime() {#getsubsectime}

Returns the fractions of seconds for the DateTime tag.

The fractions of seconds for the DateTime tag.

```java
public String getSubsecTime()
```

**Returns:** the fractions of seconds for the DateTime tag.

### getSubsecTimeDigitized() {#getsubsectimedigitized}

Returns the fractions of seconds for the DateTimeDigitized tag.

The fractions of seconds for the DateTimeDigitized tag.

```java
public String getSubsecTimeDigitized()
```

**Returns:** the fractions of seconds for the DateTimeDigitized tag.

### getSubsecTimeOriginal() {#getsubsectimeoriginal}

Returns the fractions of seconds for the DateTimeOriginal tag.

The fractions of seconds for the DateTimeOriginal tag.

```java
public String getSubsecTimeOriginal()
```

**Returns:** the fractions of seconds for the DateTimeOriginal tag.

### getUserComment() {#getusercomment}

Returns the user comment.

The user comment.

```java
public String getUserComment()
```

**Returns:** the user comment.

### getWhiteBalance() {#getwhitebalance}

Returns the white balance.

The white balance.

```java
public int getWhiteBalance()
```

**Returns:** the white balance.

### getWhitePoint() {#getwhitepoint}

Returns the chromaticity of the white point of the image.

The chromaticity of the white point of the image.

```java
public TiffRational[] getWhitePoint()
```

**Returns:** the chromaticity of the white point of the image.

### hashCode() {#hashcode}

```java
public int hashCode()
```

**Returns:** int

### isBigEndian() {#isbigendian}

Returns a value indicating whether the stream EXIF data created from is big endian.

`true` if the stream EXIF data created from is big endian; otherwise, `false`.

```java
public boolean isBigEndian()
```

**Returns:** a value indicating whether the stream EXIF data created from is big endian. `true` if the stream EXIF data created from is big endian; otherwise, `false`.

### notify() {#notify}

```java
public final void notify()
```

### notifyAll() {#notifyall}

```java
public final void notifyAll()
```

### removeTag(int) {#removetag}

Remove tag from container

```java
public void removeTag(int tagId)
```

| Parameter | Type | Description |
| --- | --- | --- |
| tagId | int | The tag identifier to remove. |

### setApertureValue(TiffRational) {#setaperturevalue}

Sets the aperture value.

The aperture value.

```java
public void setApertureValue(TiffRational value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | TiffRational | the aperture value. |

### setBigEndian(boolean) {#setbigendian}

Sets a value indicating whether the stream EXIF data created from is big endian.

`true` if the stream EXIF data created from is big endian; otherwise, `false`.

```java
public void setBigEndian(boolean value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | boolean | a value indicating whether the stream EXIF data created from is big endian. `true` if the stream EXIF data created from is big endian; otherwise, `false`. |

### setBodySerialNumber(String) {#setbodyserialnumber}

Sets camera body serial number.

The body serial number.

```java
public void setBodySerialNumber(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | camera body serial number. The body serial number. |

### setBrightnessValue(TiffSRational) {#setbrightnessvalue}

Sets the brightness value.

The brightness value.

```java
public void setBrightnessValue(TiffSRational value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | TiffSRational | the brightness value. |

### setCFAPattern(byte[]) {#setcfapattern}

Sets the CFA pattern.

The CFA pattern.

```java
public void setCFAPattern(byte[] value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | byte[] | the CFA pattern. |

### setCameraOwnerName(String) {#setcameraownername}

Sets camera owner name

The name of the camera owner.

```java
public void setCameraOwnerName(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | camera owner name The name of the camera owner. |

### setColorSpace(int) {#setcolorspace}

Sets the color space.

The color space.

```java
public void setColorSpace(int value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int | the color space. |

### setCommonTags(TiffDataType[]) {#setcommontags}

Sets tags, which belong to common section. This applies only to jpeg images, in tiff format tiffOptions are being used instead

The common section tags.

```java
public void setCommonTags(TiffDataType[] value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | TiffDataType[] | tags, which belong to common section. This applies only to jpeg images, in tiff format tiffOptions are being used instead The common section tags. |

### setComponentsConfiguration(byte[]) {#setcomponentsconfiguration}

Sets the components configuration.

The components configuration.

```java
public void setComponentsConfiguration(byte[] value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | byte[] | the components configuration. |

### setCompressedBitsPerPixel(TiffRational) {#setcompressedbitsperpixel}

Sets the compressed bits per pixel.

The compressed bits per pixel.

```java
public void setCompressedBitsPerPixel(TiffRational value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | TiffRational | the compressed bits per pixel. |

### setContrast(int) {#setcontrast}

Sets the contrast.

The contrast.

```java
public void setContrast(int value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int | the contrast. |

### setCustomRendered(int) {#setcustomrendered}

Sets the custom rendered.

The custom rendered.

```java
public void setCustomRendered(int value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int | the custom rendered. |

### setDateTimeDigitized(String) {#setdatetimedigitized}

Sets the date time digitized.

The date time digitized.

```java
public void setDateTimeDigitized(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | the date time digitized. |

### setDateTimeOriginal(String) {#setdatetimeoriginal}

Sets the date time original.

The date time original.

```java
public void setDateTimeOriginal(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | the date time original. |

### setDeviceSettingDescription(byte[]) {#setdevicesettingdescription}

Sets device settings description

The device setting description.

```java
public void setDeviceSettingDescription(byte[] value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | byte[] | device settings description The device setting description. |

### setDigitalZoomRatio(TiffRational) {#setdigitalzoomratio}

Sets the digital zoom ratio.

The digital zoom ratio.

```java
public void setDigitalZoomRatio(TiffRational value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | TiffRational | the digital zoom ratio. |

### setExifTags(TiffDataType[]) {#setexiftags}

Sets tags which belong to EXIF section only.

The EXIF section tags.

```java
public void setExifTags(TiffDataType[] value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | TiffDataType[] | tags which belong to EXIF section only. The EXIF section tags. |

### setExifVersion(byte[]) {#setexifversion}

Sets the EXIF version.

The EXIF version.

```java
public void setExifVersion(byte[] value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | byte[] | the EXIF version. |

### setExposureBiasValue(TiffSRational) {#setexposurebiasvalue}

Sets the exposure bias value.

The exposure bias value.

```java
public void setExposureBiasValue(TiffSRational value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | TiffSRational | the exposure bias value. |

### setExposureIndex(TiffRational) {#setexposureindex}

Sets the exposure index.

The index of the exposure.

```java
public void setExposureIndex(TiffRational value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | TiffRational | the exposure index. The index of the exposure. |

### setExposureMode(int) {#setexposuremode}

Sets the exposure mode.

The exposure mode.

```java
public void setExposureMode(int value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int | the exposure mode. |

### setExposureProgram(int) {#setexposureprogram}

Sets the exposure program.

The exposure program.

```java
public void setExposureProgram(int value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int | the exposure program. |

### setExposureTime(TiffRational) {#setexposuretime}

Sets the exposure time.

The exposure time.

```java
public void setExposureTime(TiffRational value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | TiffRational | the exposure time. |

### setFNumber(TiffRational) {#setfnumber}

Sets the F-number.

The F-number.

```java
public void setFNumber(TiffRational value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | TiffRational | the F-number. |

### setFileSource(byte) {#setfilesource}

Sets the file source type.

The file source type.

```java
public void setFileSource(byte value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | byte | the file source type. |

### setFlash(int) {#setflash}

Sets the flash.

The flash.

```java
public void setFlash(int value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int | the flash. |

### setFlashEnergy(TiffRational) {#setflashenergy}

Sets the flash energy.

The flash energy.

```java
public void setFlashEnergy(TiffRational value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | TiffRational | the flash energy. |

### setFlashpixVersion(byte[]) {#setflashpixversion}

Sets the flash pix version.

The flash pix version.

```java
public void setFlashpixVersion(byte[] value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | byte[] | the flash pix version. |

### setFocalLength(TiffRational) {#setfocallength}

Sets the focal length.

The length of the focal.

```java
public void setFocalLength(TiffRational value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | TiffRational | the focal length. The length of the focal. |

### setFocalLengthIn35MmFilm(int) {#setfocallengthin35mmfilm}

Sets the focal length in 35 mm film.

The focal length in35 mm film.

```java
public void setFocalLengthIn35MmFilm(int value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int | the focal length in 35 mm film. The focal length in35 mm film. |

### setFocalPlaneResolutionUnit(int) {#setfocalplaneresolutionunit}

Sets the focal plane resolution unit.

The focal plane resolution unit.

```java
public void setFocalPlaneResolutionUnit(int value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int | the focal plane resolution unit. |

### setFocalPlaneXResolution(TiffRational) {#setfocalplanexresolution}

Sets the focal plane x resolution.

The focal plane x resolution.

```java
public void setFocalPlaneXResolution(TiffRational value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | TiffRational | the focal plane x resolution. |

### setFocalPlaneYResolution(TiffRational) {#setfocalplaneyresolution}

Sets the focal plane y resolution.

The focal plane y resolution.

```java
public void setFocalPlaneYResolution(TiffRational value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | TiffRational | the focal plane y resolution. |

### setGPSAltitude(TiffRational) {#setgpsaltitude}

Sets the GPS altitude.

The GPS altitude.

```java
public void setGPSAltitude(TiffRational value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | TiffRational | the GPS altitude. |

### setGPSAltitudeRef(byte) {#setgpsaltituderef}

Sets the GPS altitude used as the reference altitude.

The GPS altitude used as the reference altitude.

```java
public void setGPSAltitudeRef(byte value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | byte | the GPS altitude used as the reference altitude. |

### setGPSAreaInformation(byte[]) {#setgpsareainformation}

Sets the GPS area information.

The GPS area information.

```java
public void setGPSAreaInformation(byte[] value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | byte[] | the GPS area information. |

### setGPSDOP(TiffRational) {#setgpsdop}

Sets the GPS DOP (data degree of precision).

The GPS DOP (data degree of precision).

```java
public void setGPSDOP(TiffRational value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | TiffRational | the GPS DOP (data degree of precision). |

### setGPSDateStamp(String) {#setgpsdatestamp}

Sets the GPS character string recording date and time information relative to UTC (Coordinated Universal Time).

The GPS character string recording date and time information relative to UTC (Coordinated Universal Time).

```java
public void setGPSDateStamp(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | the GPS character string recording date and time information relative to UTC (Coordinated Universal Time). |

### setGPSDestBearing(TiffRational) {#setgpsdestbearing}

Sets the GPS bearing to the destination point.

The GPS bearing to the destination point.

```java
public void setGPSDestBearing(TiffRational value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | TiffRational | the GPS bearing to the destination point. |

### setGPSDestBearingRef(String) {#setgpsdestbearingref}

Sets the GPS reference used for giving the bearing to the destination point.

The GPS reference used for giving the bearing to the destination point.

```java
public void setGPSDestBearingRef(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | the GPS reference used for giving the bearing to the destination point. |

### setGPSDestDistance(TiffRational) {#setgpsdestdistance}

Sets the GPS distance to the destination point.

The GPS distance to the destination point.

```java
public void setGPSDestDistance(TiffRational value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | TiffRational | the GPS distance to the destination point. |

### setGPSDestDistanceRef(String) {#setgpsdestdistanceref}

Sets the GPS unit used to express the distance to the destination point.

The GPS unit used to express the distance to the destination point.

```java
public void setGPSDestDistanceRef(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | the GPS unit used to express the distance to the destination point. |

### setGPSDestLatitude(TiffRational[]) {#setgpsdestlatitude}

Sets the GPS latitude of the destination point.

The GPS latitude of the destination point.

```java
public void setGPSDestLatitude(TiffRational[] value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | TiffRational[] | the GPS latitude of the destination point. |

### setGPSDestLatitudeRef(String) {#setgpsdestlatituderef}

Sets the GPS value which indicates whether the latitude of the destination point is north or south latitude.

The GPS value which indicates whether the latitude of the destination point is north or south latitude.

```java
public void setGPSDestLatitudeRef(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | the GPS value which indicates whether the latitude of the destination point is north or south latitude. |

### setGPSDestLongitude(TiffRational[]) {#setgpsdestlongitude}

Sets the GPS longitude of the destination point.

The GPS longitude of the destination point.

```java
public void setGPSDestLongitude(TiffRational[] value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | TiffRational[] | the GPS longitude of the destination point. |

### setGPSDestLongitudeRef(String) {#setgpsdestlongituderef}

Sets the GPS value which indicates whether the longitude of the destination point is east or west longitude.

The GPS value which indicates whether the longitude of the destination point is east or west longitude.

```java
public void setGPSDestLongitudeRef(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | the GPS value which indicates whether the longitude of the destination point is east or west longitude. |

### setGPSDifferential(int) {#setgpsdifferential}

Sets a GPS value which indicates whether differential correction is applied to the GPS receiver.

The GPS value which indicates whether differential correction is applied to the GPS receiver.

```java
public void setGPSDifferential(int value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int | a GPS value which indicates whether differential correction is applied to the GPS receiver. The GPS value which indicates whether differential correction is applied to the GPS receiver. |

### setGPSImgDirection(TiffRational) {#setgpsimgdirection}

Sets the GPS direction of the image when it was captured.

The GPS direction of the image when it was captured.

```java
public void setGPSImgDirection(TiffRational value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | TiffRational | the GPS direction of the image when it was captured. |

### setGPSImgDirectionRef(String) {#setgpsimgdirectionref}

Sets the GPS reference for giving the direction of the image when it is captured.

The GPS reference for giving the direction of the image when it is captured.

```java
public void setGPSImgDirectionRef(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | the GPS reference for giving the direction of the image when it is captured. |

### setGPSLatitude(TiffRational[]) {#setgpslatitude}

Sets the GPS latitude.

The GPS latitude.

```java
public void setGPSLatitude(TiffRational[] value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | TiffRational[] | the GPS latitude. |

### setGPSLatitudeRef(String) {#setgpslatituderef}

Sets the GPS latitude is north or south latitude.

The GPS latitude is north or south latitude.

```java
public void setGPSLatitudeRef(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | the GPS latitude is north or south latitude. |

### setGPSLongitude(TiffRational[]) {#setgpslongitude}

Sets the GPS longitude.

The GPS longitude.

```java
public void setGPSLongitude(TiffRational[] value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | TiffRational[] | the GPS longitude. |

### setGPSLongitudeRef(String) {#setgpslongituderef}

Sets the GPS longitude is east or west longitude.

The GPS longitude is east or west longitude.

```java
public void setGPSLongitudeRef(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | the GPS longitude is east or west longitude. |

### setGPSMapDatum(String) {#setgpsmapdatum}

Sets the GPS geodetic survey data used by the GPS receiver.

The GPS geodetic survey data used by the GPS receiver.

```java
public void setGPSMapDatum(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | the GPS geodetic survey data used by the GPS receiver. |

### setGPSMeasureMode(String) {#setgpsmeasuremode}

Sets the GPS measurement mode.

The GPS measurement mode.

```java
public void setGPSMeasureMode(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | the GPS measurement mode. |

### setGPSProcessingMethod(byte[]) {#setgpsprocessingmethod}

Sets the GPS character string recording the name of the method used for location finding.

The GPS character string recording the name of the method used for location finding.

```java
public void setGPSProcessingMethod(byte[] value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | byte[] | the GPS character string recording the name of the method used for location finding. |

### setGPSSatellites(String) {#setgpssatellites}

Sets the GPS satellites used for measurements.

The GPS satellites used for measurements.

```java
public void setGPSSatellites(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | the GPS satellites used for measurements. |

### setGPSSpeed(TiffRational) {#setgpsspeed}

Sets the speed of GPS receiver movement.

The speed of GPS receiver movement.

```java
public void setGPSSpeed(TiffRational value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | TiffRational | the speed of GPS receiver movement. |

### setGPSSpeedRef(String) {#setgpsspeedref}

Sets the unit used to express the GPS receiver speed of movement.

The unit used to express the GPS receiver speed of movement.

```java
public void setGPSSpeedRef(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | the unit used to express the GPS receiver speed of movement. |

### setGPSStatus(String) {#setgpsstatus}

Sets the status of the GPS receiver when the image is recorded.

The status of the GPS receiver when the image is recorded.

```java
public void setGPSStatus(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | the status of the GPS receiver when the image is recorded. |

### setGPSTags(TiffDataType[]) {#setgpstags}

Sets tags, which belong to GPS section only.

The GPS tags.

```java
public void setGPSTags(TiffDataType[] value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | TiffDataType[] | tags, which belong to GPS section only. The GPS tags. |

### setGPSTimestamp(TiffRational[]) {#setgpstimestamp}

Sets the GPS time as UTC (Coordinated Universal Time).

The GPS time as UTC (Coordinated Universal Time).

```java
public void setGPSTimestamp(TiffRational[] value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | TiffRational[] | the GPS time as UTC (Coordinated Universal Time). |

### setGPSTrack(String) {#setgpstrack}

Sets direction of GPS receiver movement.

The direction of GPS receiver movement.

```java
public void setGPSTrack(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | direction of GPS receiver movement. The direction of GPS receiver movement. |

### setGPSTrackRef(String) {#setgpstrackref}

Sets the reference for giving the direction of GPS receiver movement.

The reference for giving the direction of GPS receiver movement.

```java
public void setGPSTrackRef(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | the reference for giving the direction of GPS receiver movement. |

### setGPSVersionID(byte[]) {#setgpsversionid}

Sets the GPS version identifier.

The GPS version identifier.

```java
public void setGPSVersionID(byte[] value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | byte[] | the GPS version identifier. |

### setGainControl(int) {#setgaincontrol}

Sets the degree of overall image gain adjustment.

The degree of overall image gain adjustment.

```java
public void setGainControl(int value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int | the degree of overall image gain adjustment. |

### setGamma(TiffRational) {#setgamma}

Sets the gamma.

The gamma value.

```java
public void setGamma(TiffRational value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | TiffRational | the gamma. The gamma value. |

### setISOSpeed(long) {#setisospeed}

Sets ISO speed

The ISO speed.

```java
public void setISOSpeed(long value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | long | iSO speed The ISO speed. |

### setISOSpeedLatitudeYYY(long) {#setisospeedlatitudeyyy}

Sets the ISO speed latitude yyy value of a camera or input device that is defined in ISO 12232.

The ISO speed latitude yyy value of a camera or input device that is defined in ISO 12232.

This tag shall not be recorded without ISOSpeed and ISOSpeedLatitudezzz

```java
public void setISOSpeedLatitudeYYY(long value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | long | the ISO speed latitude yyy value of a camera or input device that is defined in ISO 12232. This tag shall not be recorded without ISOSpeed and ISOSpeedLatitudezzz. |

### setISOSpeedLatitudeZZZ(long) {#setisospeedlatitudezzz}

Sets the ISO speed latitude zzz value of a camera or input device that is defined in ISO 12232.

The ISO speed latitude zzz value of a camera or input device that is defined in ISO 12232.

This tag shall not be recorded without ISOSpeed and ISOSpeedLatitudeyyy

```java
public void setISOSpeedLatitudeZZZ(long value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | long | the ISO speed latitude zzz value of a camera or input device that is defined in ISO 12232. This tag shall not be recorded without ISOSpeed and ISOSpeedLatitudeyyy. |

### setImageUniqueID(String) {#setimageuniqueid}

Sets the image unique identifier.

The image unique identifier.

```java
public void setImageUniqueID(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | the image unique identifier. |

### setLensMake(String) {#setlensmake}

Sets the maker of lens.

The lens maker.

```java
public void setLensMake(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | the maker of lens. The lens maker. |

### setLensModel(String) {#setlensmodel}

Sets the lens model.

The lens model.

```java
public void setLensModel(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | the lens model. |

### setLensSerialNumber(String) {#setlensserialnumber}

Sets the lens serial number.

The lens serial number.

```java
public void setLensSerialNumber(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | the lens serial number. |

### setLensSpecification(TiffRational[]) {#setlensspecification}

Sets the lens specification

The lens specification.

```java
public void setLensSpecification(TiffRational[] value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | TiffRational[] | the lens specification The lens specification. |

### setLightSource(int) {#setlightsource}

Sets the light source.

The light source.

```java
public void setLightSource(int value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int | the light source. |

### setMake(String) {#setmake}

Sets the manufacturer of the recording equipment.

The manufacturer of the recording equipment.

```java
public void setMake(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | the manufacturer of the recording equipment. |

### setMakerNoteRawData(byte[]) {#setmakernoterawdata}

Sets the maker note raw data.

The maker note raw data.

```java
public void setMakerNoteRawData(byte[] value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | byte[] | the maker note raw data. |

### setMaxApertureValue(TiffRational) {#setmaxaperturevalue}

Sets the maximum aperture value.

The maximum aperture value.

```java
public void setMaxApertureValue(TiffRational value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | TiffRational | the maximum aperture value. |

### setMeteringMode(int) {#setmeteringmode}

Sets the metering mode.

The metering mode.

```java
public void setMeteringMode(int value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int | the metering mode. |

### setOECF(byte[]) {#setoecf}

Sets the Opto-Electric Conversion Function (OECF) specified in ISO 14524.

The Opto-Electric Conversion Function (OECF) specified in ISO 14524.

```java
public void setOECF(byte[] value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | byte[] | the Opto-Electric Conversion Function (OECF) specified in ISO 14524. |

### setPhotographicSensitivity(long) {#setphotographicsensitivity}

Sets the photographic sensitivity.

The photographic sensitivity.

```java
public void setPhotographicSensitivity(long value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | long | the photographic sensitivity. |

### setPixelXDimension(long) {#setpixelxdimension}

Sets the pixel x dimension.

The pixel x dimension.

```java
public void setPixelXDimension(long value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | long | the pixel x dimension. |

### setPixelYDimension(long) {#setpixelydimension}

Sets the pixel y dimension.

The pixel y dimension.

```java
public void setPixelYDimension(long value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | long | the pixel y dimension. |

### setProperties(TiffDataType[]) {#setproperties}

Sets all the EXIF tags (including common and GPS tags).

The EXIF tags (including common and GPS tags).

```java
public void setProperties(TiffDataType[] value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | TiffDataType[] | all the EXIF tags (including common and GPS tags). The EXIF tags (including common and GPS tags). |

### setRecommendedExposureIndex(long) {#setrecommendedexposureindex}

Sets the recommended exposure index.

The recommended exposure index.

```java
public void setRecommendedExposureIndex(long value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | long | the recommended exposure index. |

### setRelatedSoundFile(String) {#setrelatedsoundfile}

Sets the related sound file.

The related sound file.

```java
public void setRelatedSoundFile(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | the related sound file. |

### setSaturation(int) {#setsaturation}

Sets the saturation.

The saturation.

```java
public void setSaturation(int value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int | the saturation. |

### setSceneCaptureType(int) {#setscenecapturetype}

Sets the scene capture type.

The type of the scene capture.

```java
public void setSceneCaptureType(int value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int | the scene capture type. The type of the scene capture. |

### setSceneType(byte) {#setscenetype}

Sets the scene type.

The type of the scene.

```java
public void setSceneType(byte value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | byte | the scene type. The type of the scene. |

### setSensingMethod(int) {#setsensingmethod}

Sets the sensing method.

The sensing method.

```java
public void setSensingMethod(int value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int | the sensing method. |

### setSensitivityType(int) {#setsensitivitytype}

Sets the sensitivity type.

The type of the sensitivity.

```java
public void setSensitivityType(int value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int | the sensitivity type. The type of the sensitivity. |

### setSharpness(int) {#setsharpness}

Sets the sharpness.

The sharpness.

```java
public void setSharpness(int value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int | the sharpness. |

### setShutterSpeedValue(TiffSRational) {#setshutterspeedvalue}

Sets the shutter speed value.

The shutter speed value.

```java
public void setShutterSpeedValue(TiffSRational value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | TiffSRational | the shutter speed value. |

### setSpatialFrequencyResponse(byte[]) {#setspatialfrequencyresponse}

Sets the spatial frequency response.

The spatial frequency response.

```java
public void setSpatialFrequencyResponse(byte[] value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | byte[] | the spatial frequency response. |

### setSpectralSensitivity(String) {#setspectralsensitivity}

Sets the spectral sensitivity.

The spectral sensitivity.

```java
public void setSpectralSensitivity(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | the spectral sensitivity. |

### setStandardOutputSensitivity(long) {#setstandardoutputsensitivity}

Sets standard output sensitivity

The standard output sensitivity.

```java
public void setStandardOutputSensitivity(long value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | long | standard output sensitivity The standard output sensitivity. |

### setSubjectArea(int[]) {#setsubjectarea}

Sets the subject area.

The subject area.

```java
public void setSubjectArea(int[] value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int[] | the subject area. |

### setSubjectDistance(TiffRational) {#setsubjectdistance}

Sets the subject distance.

The subject distance.

```java
public void setSubjectDistance(TiffRational value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | TiffRational | the subject distance. |

### setSubjectDistanceRange(int) {#setsubjectdistancerange}

Sets the subject distance range.

The subject distance range.

```java
public void setSubjectDistanceRange(int value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int | the subject distance range. |

### setSubjectLocation(int[]) {#setsubjectlocation}

Sets the subject location.

The subject location.

```java
public void setSubjectLocation(int[] value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int[] | the subject location. |

### setSubsecTime(String) {#setsubsectime}

Sets the fractions of seconds for the DateTime tag.

The fractions of seconds for the DateTime tag.

```java
public void setSubsecTime(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | the fractions of seconds for the DateTime tag. |

### setSubsecTimeDigitized(String) {#setsubsectimedigitized}

Sets the fractions of seconds for the DateTimeDigitized tag.

The fractions of seconds for the DateTimeDigitized tag.

```java
public void setSubsecTimeDigitized(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | the fractions of seconds for the DateTimeDigitized tag. |

### setSubsecTimeOriginal(String) {#setsubsectimeoriginal}

Sets the fractions of seconds for the DateTimeOriginal tag.

The fractions of seconds for the DateTimeOriginal tag.

```java
public void setSubsecTimeOriginal(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | the fractions of seconds for the DateTimeOriginal tag. |

### setUserComment(String) {#setusercomment}

Sets the user comment.

The user comment.

```java
public void setUserComment(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | the user comment. |

### setWhiteBalance(int) {#setwhitebalance}

Sets the white balance.

The white balance.

```java
public void setWhiteBalance(int value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int | the white balance. |

### setWhitePoint(TiffRational[]) {#setwhitepoint}

Sets the chromaticity of the white point of the image.

The chromaticity of the white point of the image.

```java
public void setWhitePoint(TiffRational[] value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | TiffRational[] | the chromaticity of the white point of the image. |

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

* class [TiffDataTypeController](../tiffdatatypecontroller/)
* namespace [com.aspose.cad.exif](../../com.aspose.cad.exif/)
* assembly [Aspose.CAD](../../)

