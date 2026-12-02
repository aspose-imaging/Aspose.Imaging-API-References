---
title: ImageComparer.Compare
second_title: Aspose.Imaging for .NET API Reference
description: ImageComparer method. Compares two raster images using the specified comparer options
type: docs
weight: 10
url: /net/aspose.imaging.comparers/imagecomparer/compare/
---
## Compare(RasterImage, RasterImage, IImageComparerOptions) {#compare}

Compares two raster images using the specified comparer options.

```csharp
public static IImageComparerResult Compare(RasterImage image1, RasterImage image2, 
    IImageComparerOptions comparerOptions)
```

| Parameter | Type | Description |
| --- | --- | --- |
| image1 | RasterImage | The first raster image to compare. |
| image2 | RasterImage | The second raster image to compare. |
| comparerOptions | IImageComparerOptions | The options that control the comparison algorithm. |

### Return Value

The comparison result. PSNR returns [`PsnrComparerResult`](../../psnrcomparerresult/); others expose similarity 0-100.

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentException | Thrown when the images have different dimensions. |
| ArgumentOutOfRangeException | Thrown when an unsupported comparer option is provided. |

### See Also

* interface [IImageComparerResult](../../iimagecomparerresult/)
* class [RasterImage](../../../aspose.imaging/rasterimage/)
* interface [IImageComparerOptions](../../../aspose.imaging.comparers.options/iimagecompareroptions/)
* class [ImageComparer](../)
* namespace [Aspose.Imaging.Comparers](../../imagecomparer/)
* assembly [Aspose.Imaging](../../../)

---

## Compare(Stream, Stream, IImageComparerOptions) {#compare_1}

Compares two raster images loaded from the provided streams using the specified comparer options.

```csharp
public static IImageComparerResult Compare(Stream stream1, Stream stream2, 
    IImageComparerOptions comparerOptions)
```

| Parameter | Type | Description |
| --- | --- | --- |
| stream1 | Stream | The first stream to compare. For decoded comparers the stream must contain valid image data. |
| stream2 | Stream | The second stream to compare. For decoded comparers the stream must contain valid image data. |
| comparerOptions | IImageComparerOptions | The options that control the comparison algorithm. |

### Return Value

The comparison result. PSNR returns [`PsnrComparerResult`](../../psnrcomparerresult/); others expose similarity 0-100.

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentException | Thrown when the loaded images have different dimensions. |
| ArgumentOutOfRangeException | Thrown when an unsupported comparer option is provided. |
| IOException | Thrown when an I/O error occurs while reading from the streams. |
| ArgumentException | Thrown when one of the streams is null or does not support reading. |

## Remarks

With [`BinaryComparerOptions`](../../../aspose.imaging.comparers.options/binarycompareroptions/) the streams are compared as raw bytes and are not loaded as images. Otherwise images are loaded from the streams. This method does not dispose the streams.

### See Also

* interface [IImageComparerResult](../../iimagecomparerresult/)
* interface [IImageComparerOptions](../../../aspose.imaging.comparers.options/iimagecompareroptions/)
* class [ImageComparer](../)
* namespace [Aspose.Imaging.Comparers](../../imagecomparer/)
* assembly [Aspose.Imaging](../../../)

---

## Compare(string, string, IImageComparerOptions) {#compare_2}

Compares two raster images loaded from files using the specified comparer options.

```csharp
public static IImageComparerResult Compare(string fileName1, string fileName2, 
    IImageComparerOptions comparerOptions)
```

| Parameter | Type | Description |
| --- | --- | --- |
| fileName1 | String | The full path to the first file to compare. |
| fileName2 | String | The full path to the second file to compare. |
| comparerOptions | IImageComparerOptions | The options that control the comparison algorithm. |

### Return Value

The comparison result. PSNR returns [`PsnrComparerResult`](../../psnrcomparerresult/); others expose similarity 0-100.

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentException | Thrown when the loaded images have different dimensions. |
| ArgumentOutOfRangeException | Thrown when an unsupported comparer option is provided. |
| FileNotFoundException | Thrown when one of the specified files does not exist. |
| UnauthorizedAccessException | Thrown when access to one of the files is denied. |

## Remarks

Opens the files in read-only mode and disposes the file streams. With [`BinaryComparerOptions`](../../../aspose.imaging.comparers.options/binarycompareroptions/) file bytes are compared without decoding images.

### See Also

* interface [IImageComparerResult](../../iimagecomparerresult/)
* interface [IImageComparerOptions](../../../aspose.imaging.comparers.options/iimagecompareroptions/)
* class [ImageComparer](../)
* namespace [Aspose.Imaging.Comparers](../../imagecomparer/)
* assembly [Aspose.Imaging](../../../)


