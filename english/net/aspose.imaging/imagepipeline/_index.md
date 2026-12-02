---
title: Class ImagePipeline
second_title: Aspose.Imaging for .NET API Reference
description: Aspose.Imaging.ImagePipeline class. Represents a deferred image processing pipeline
type: docs
weight: 10800
url: /net/aspose.imaging/imagepipeline/
---
## ImagePipeline class

Represents a deferred image processing pipeline.

```csharp
public sealed class ImagePipeline
```

## Constructors

| Name | Description |
| --- | --- |
| [ImagePipeline](imagepipeline/)() | The default constructor. |

## Properties

| Name | Description |
| --- | --- |
| [HasPendingChanges](../../aspose.imaging/imagepipeline/haspendingchanges/) { get; } | Gets a value indicating whether this pipeline has pending changes. |
| [IsApplying](../../aspose.imaging/imagepipeline/isapplying/) { get; } | Gets a value indicating whether this pipeline is currently applying pending changes. |
| [PendingCount](../../aspose.imaging/imagepipeline/pendingcount/) { get; } | Gets the number of pending changes. |

## Methods

| Name | Description |
| --- | --- |
| [ApplyPendingChanges](../../aspose.imaging/imagepipeline/applypendingchanges/)() | Applies all pending changes in the order they were added. Applied changes are removed from the pipeline. |
| [Blend](../../aspose.imaging/imagepipeline/blend/#blend_2)(RasterImage, RasterImage, BlendingMode, byte) | Adds a deferred blend operation. The overlay image is blended over the target image at point (0, 0). The result is written into the target image. |
| [Blend](../../aspose.imaging/imagepipeline/blend/#blend_3)(RasterImage, RasterImage, Point, byte) | Adds a deferred normal blend operation. The overlay image is blended over the target image at the specified origin. The result is written into the target image. |
| [Blend](../../aspose.imaging/imagepipeline/blend/#blend_1)(RasterImage, RasterImage, BlendingMode, Point, byte) | Adds a deferred blend operation. The whole overlay image is blended over the target image at the specified origin. The result is written into the target image. |
| [Blend](../../aspose.imaging/imagepipeline/blend/#blend)(RasterImage, RasterImage, BlendingMode, Point, Rectangle, byte) | Adds a deferred blend operation. The specified overlay area is blended over the target image at the specified origin. The result is written into the target image. |
| [ClearPendingChanges](../../aspose.imaging/imagepipeline/clearpendingchanges/)() | Removes all pending changes without applying them. |

## Remarks

The pipeline does not own image data and does not create snapshots of source images. Each pipeline step stores references to images passed to it. An `ImagePipeline` instance is not thread-safe. The actual image processing is performed only when [`ApplyPendingChanges`](./applypendingchanges/) is called. Source and target images must remain in the expected state until pending changes are applied. The result of every operation is written into the target image.

### See Also

* namespace [Aspose.Imaging](../../aspose.imaging/)
* assembly [Aspose.Imaging](../../)


