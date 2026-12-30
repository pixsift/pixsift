# Pixsift

Pixsift is a web application for analyzing and preparing image datasets. It lets reviewers find images by their visual properties, inspect the measurements behind each match, and apply changes to a selected subset.

**Status** · Early development. The workflow below describes the first planned release.

## Dataset review

A dark image may be underexposed or deliberately lit. Pixsift flags measurable properties and leaves the decision to the reviewer.

For example, a reviewer looking for dark, low-contrast images can filter for a mean intensity below 60 and a standard deviation below 30 on an 8-bit grayscale image. The reviewer can inspect each histogram, exclude intentional silhouettes, and preview normalization on the remaining images.

## Workflow

1. **Import** a collection of JPEG or PNG images. Review any files that could not be decoded.
2. **Filter** by dimensions, brightness, contrast, or sharpness. Inspect the measurements behind each tag.
3. **Preview** cropping, resizing, grayscale conversion, intensity normalization, or Gaussian smoothing. Inspect Canny edge maps separately.
4. **Compare** the original and processed images alongside their histograms and measurements.
5. **Export** processed copies and a CSV manifest, or download the measurements alone. Original images remain unchanged.

## Measurements

| Property | Measurement |
| --- | --- |
| Brightness | Mean grayscale intensity |
| Contrast | Standard deviation of grayscale intensity |
| Sharpness | Variance of the Laplacian |
| Edge density | Fraction of pixels marked by the Canny edge detector |

Sharpness scores depend on texture and resolution. Comparing similar images makes these scores more useful for review.

## Project feedback

Use [GitHub Issues](https://github.com/pixsift/pixsift/issues) to suggest a change or report a problem. For image processing issues, include the image dimensions, processing settings, and expected result. Share only samples you have permission to publish.
