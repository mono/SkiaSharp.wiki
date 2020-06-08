> This is a collection of the current set of changes since the last release. Changes for previous versions are [attached to each release](https://github.com/mono/SkiaSharp/releases).

Preview Feed: https://nugetized.blob.core.windows.net/skiasharp-eap/index.json

Changes: https://github.com/mono/SkiaSharp/compare/v1.68.3...master

> Current prerelease: `2.80.0-preview.3`

## SkiaSharp

A cross-platform 2D graphics API for .NET platforms based on Google's Skia Graphics Library. It provides a comprehensive 2D API that can be used across mobile, server and desktop models to render images.

### Changes

 - TODO

<!--
 - Added `SKColorF` for floating-point colors, and the various overloads for members
 - Added members to `SKCanvas` for more drawing options: `DrawAtlas`, `DrawPatch`, `DrawArc` and `DrawRoundRectDifference`
 - Added support for the improved Perlin noise shader
 - Added an overload for `SKImage.ToRasterImage()` to request that the pixel data be actually loaded
 - Added `ToTextureImage` to `SKImage` to copy a CPU-based raster image to the GPU
 - Added `ToShader()` to `SKBitmap`, `SKImage` and `SKPicture` to convert each to a `SKShader`
 - Added useful versions of the `SKMatrix` members: `Concat`, `PreConcat`, `PostConcat`
 - Added a whole bunch of members to `SKRegion` for the "quick" reject/contains
 - Added the various iterators to `SKRegion`
 - Fixed the issue where passing `null` for image filters threw an exception **[[@Ziriax](https://github.com/Ziriax)]**
 - Fixed the issue where passing `null` to `SKPathMeasure` threw an exception **[[@Ziriax](https://github.com/Ziriax)]**
 - Removed all use of reflection for a big performance boost **[[@Gillibald](https://github.com/Gillibald)]**
 - Added `IEquatable<T>` to all structs
 - Made all getters on structs `readonly`
 - Implemented equality operators on all structs
 - Added a few extra members and overloads to existing types
 - Added `[EditorBrowsable (EditorBrowsableState.Never)]` to all obsolete members to improve IntelliSense
 - Made use of array pools where possible
 - Multiple memory management improvements
 - Fixed several bugs relating to object lifetime and disposal
-->

### Maintainence

 - TODO

### Known Issues

 - Not quite an issue, but still something to be aware of: https://github.com/microsoft/microsoft-ui-xaml/issues/1446
   > API __CxxFrameHandler4 in vcruntime140_1_app.dll is not supported for this application type. libGLESv2.dll calls this API.  
   > API __CxxFrameHandler4 in vcruntime140_1_app.dll is not supported for this application type. libSkiaSharp.dll calls this API.

### Links

[NuGet][nuget-skiasharp] **|** [Code Diff][code-diff] **|** [Project][project] **|** [Milestone][milestone] **|** [Changelog][change-skiasharp] **|** [CI][ci] **|** [Release CI][release-ci]

## SkiaSharp.Views

A set of pre-prepared UI views, panels and surfaces for drawing. One of these views can be added to the view hierarchy, and then be used for drawing without the need for complex setup. There is also a set of extension methods for converting to/from SkiaSharp and native types.

### Changes

 - TODO

### Links

[NuGet][nuget-views] **|** [Changelog][change-views]

## SkiaSharp.Views.Forms

A set of pre-prepared views for Xamarin.Forms, for fully cross-platform drawing code. There are views for both CPU and GPU backends, along with extension methods for converting to/from SkiaSharp and Xamarin.Forms types. Currently available for iOS, Android, UWP, macOS (preview) and Tizen (preview).

### Changes

 - TODO

### Links

[NuGet][nuget-forms] **|** [Changelog][change-forms]

## HarfBuzzSharp

A library for text shaping, which is the process of converting Unicode text to glyph indices and positions.

### Changes

 - TODO

### Links

[NuGet][nuget-harfbuzz] **|** [Changelog][change-harfbuzz]

## SkiaSharp.HarfBuzz _(preview)_

Support for text shaping using the HarfBuzz text shaping library. This package adds the `SKShaper` type that can shape a string, returning the codepoints and their positions.

This package also adds some extension methods to `SKCanvas` to make drawing shaped text easier. These methods include `DrawShapedText` and it's overloads.

### Changes

 - TODO

### Links

[NuGet][nuget-skiaharf] **|** [Changelog][change-skiaharf]

## Additional Platforms

### Linux

Because we love everyone in the Linux world just as well as the Microsoft and the Xamarin worlds, we have also included some pre-built Linux native binaries in a new, separate package (see #312):

> `SkiaSharp.NativeAssets.Linux`

If you happen to be on an environment that does not have the ability to install any of the required dependencies, such as FontConfig, you can also try out the build that does not have any dependencies other that the core system libraries:

> `SkiaSharp.NativeAssets.Linux.NoDependencies`

At the current time, it just contains a Ubuntu 16.04 amd64 build that should work on most Debian-based Linux distributions. More builds can be requested by leaving a comment on #453.

If a specific platform is required, you can easily build your own binaries by [following this guide][build-linux].

### Windows Nano Server

We know the .NET Core containers are very cool to use, so we now have support for using the default Windows .NET Core Docker images (see #676):

> `SkiaSharp.NativeAssets.NanoServer`

It is not quite perfect just yet, so the app project needs a little help (see [NuGet/Home#8894](https://github.com/NuGet/Home/issues/8894)):

```xml
<PackageReference Include="SkiaSharp" ExcludeAssets="native" />
<PackageReference Include="SkiaSharp.NativeAssets.NanoServer" />
```

## Samples

There are a large set of samples that show many different features of SkiaSharp. They are broken up into two main groups:

 - Basic - these are minimal samples that show just what is needed to use SkiaSharp
 - Gallery - these are comprehensive samples that show off new, or exciting features of SkiaSharp

All the samples that have been built and tested for this version of SkiaSharp can be downloaded in the "Assets" links.

[mono-skia]: https://github.com/mono/skia
[build-linux]: https://github.com/mono/SkiaSharp/wiki/Building-on-Linux
[code-diff]: https://github.com/mono/SkiaSharp/compare/v1.68.3...v2.80.0-preview.3
[project]: https://github.com/mono/SkiaSharp/projects/28
[milestone]: https://github.com/mono/SkiaSharp/milestone/36
[nuget-skiasharp]: https://www.nuget.org/packages/SkiaSharp/2.80.0-preview.3
[nuget-views]: https://www.nuget.org/packages/SkiaSharp.Views/2.80.0-preview.3
[nuget-forms]: https://www.nuget.org/packages/SkiaSharp.Views.Forms/2.80.0-preview.3
[nuget-harfbuzz]: https://www.nuget.org/packages/HarfBuzzSharp/2.6.1.5-preview.3
[nuget-skiaharf]: https://www.nuget.org/packages/SkiaSharp.HarfBuzz/2.80.0-preview.3
[ci]: https://dev.azure.com/xamarin/public/_build/results?buildId=19988
[release-ci]: https://dev.azure.com/devdiv/DevDiv/_build/results?buildId=3788809
[change-skiasharp]: changelogs/SkiaSharp/2.80.0
[change-views]: changelogs/SkiaSharp.Views/2.80.0
[change-forms]: changelogs/SkiaSharp.Views.Forms/2.80.0
[change-harfbuzz]: changelogs/HarfBuzzSharp/2.6.1.5
[change-skiaharf]: changelogs/SkiaSharp.HarfBuzz/2.80.0
