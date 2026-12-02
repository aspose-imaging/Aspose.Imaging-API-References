---
title: ImageComparer.CreateDifferenceMask
second_title: Aspose.Imaging for .NET API Reference
description: ImageComparer method. Creates a difference mask image that highlights pixel differences between two raster images
type: docs
weight: 20
url: /net/aspose.imaging.comparers/imagecomparer/createdifferencemask/
---
## CreateDifferenceMask(RasterImage, RasterImage) {#createdifferencemask}

Creates a difference mask image that highlights pixel differences between two raster images.

```csharp
public static RasterImage CreateDifferenceMask(RasterImage image1, RasterImage image2)
```

| Parameter | Type | Description |
| --- | --- | --- |
| image1 | RasterImage | The first raster image to compare. Must have the same dimensions as the second image. |
| image2 | RasterImage | The second raster image to compare. Must have the same dimensions as the first image. |

### Return Value

A new [`RasterImage`](../../../aspose.imaging/rasterimage/) representing the difference mask. In the resulting image, pixels where the two input images differ are highlighted, typically in red or another contrasting color, while matching pixels are rendered in black or neutral tones.

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentException | Thrown when the images have different dimensions or sizes. |
| InvalidOperationException | Thrown when the images cannot be processed due to unsupported format or corrupted data. |

## Remarks

This method generates a visual representation of differences between two images, which can be useful for debugging, quality assurance, or image comparison analysis. The output image has the same dimensions as the input images and preserves the pixel format where possible.

### See Also

* class [RasterImage](../../../aspose.imaging/rasterimage/)
* class [ImageComparer](../)
* namespace [Aspose.Imaging.Comparers](../../imagecomparer/)
* assembly [Aspose.Imaging](../../../)

---

## CreateDifferenceMask(Stream, Stream) {#createdifferencemask_1}

Creates a difference mask image by loading images from binary streams.

```csharp
public static RasterImage CreateDifferenceMask(Stream stream1, Stream stream2)
```

| Parameter | Type | Description |
| --- | --- | --- |
| stream1 | Stream | The first stream containing image data. Must be readable and contain valid image data. |
| stream2 | Stream | The second stream containing image data. Must be readable and contain valid image data. |

### Return Value

A new [`RasterImage`](../../../aspose.imaging/rasterimage/) representing the difference mask, highlighting pixel differences between the two loaded images.

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentException | Thrown when one of the streams is null or does not support reading. |
| ArgumentException | Thrown when the loaded images have different dimensions. |
| IOException | Thrown when an I/O error occurs while reading from the streams. |
| InvalidOperationException | Thrown when the image data cannot be decoded or processed. |

## Remarks

Images are loaded from the streams. This method does not dispose the streams.

### See Also

* class [RasterImage](../../../aspose.imaging/rasterimage/)
* class [ImageComparer](../)
* namespace [Aspose.Imaging.Comparers](../../imagecomparer/)
* assembly [Aspose.Imaging](../../../)

---

## CreateDifferenceMask(string, string) {#createdifferencemask_2}

Creates a difference mask image by loading images from files.

```csharp
public static RasterImage CreateDifferenceMask(string fileName1, string fileName2)
```

| Parameter | Type | Description |
| --- | --- | --- |
| fileName1 | String | The full path to the first image file. The file must exist and contain valid image data. |
| fileName2 | String | The full path to the second image file. The file must exist and contain valid image data. |

### Return Value

A new [`RasterImage`](../../../aspose.imaging/rasterimage/) representing the difference mask, highlighting pixel differences between the two images loaded from files.

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentException | Thrown when one of the file paths is null or empty. |
| ArgumentException | Thrown when the loaded images have different dimensions. |
| FileNotFoundException | Thrown when one of the specified files does not exist. |
| UnauthorizedAccessException | Thrown when access to one of the files is denied. |
| IOException | Thrown when an I/O error occurs while reading from the files. |
| InvalidOperationException | Thrown when the image data cannot be decoded or processed. |

## Remarks

This method opens file streams in read-only mode and disposes them after loading images. It is suitable for comparing images stored on disk without manually managing streams.

### See Also

* class [RasterImage](../../../aspose.imaging/rasterimage/)
* class [ImageComparer](../)
* namespace [Aspose.Imaging.Comparers](../../imagecomparer/)
* assembly [Aspose.Imaging](../../../)


