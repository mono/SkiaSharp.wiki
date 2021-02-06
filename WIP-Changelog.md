> This is a collection of the current set of changes since the last release. Changes for previous versions are [attached to each release](https://github.com/mono/SkiaSharp/releases).

Preview Feed: https://nugetized.blob.core.windows.net/skiasharp-eap/index.json

Changes: https://github.com/mono/SkiaSharp/compare/v2.80.2...master

> Current prerelease: `2.80.2-preview.24`

## SkiaSharp

A cross-platform 2D graphics API for .NET platforms based on Google's Skia Graphics Library. It provides a comprehensive 2D API that can be used across mobile, server and desktop models to render images.

### Changes

 - Added support for serializing and deserializing `SKPicture`
 - Added support for creating Metal surfaces and contexts on iOS and macOS
 - Exposed the API for creating an ANGLE `GRGlInterface`
 - Added overloads for `GRContext` construction that allow for better control using the `GRContextOptions` parameter
 - Fixed incorrect processing of Exif SubIFD which resulted in incorrectly rotated images
 - Fixed font loading on iOS
 - Improved memory management when copying streams internally
 - Added support for a wider range of Emscripten versions
 - Updated MSBuild.Sdk.Extras to support .NET 5
 - Improved support for older VS versions
 - Updated Tizen tooling and compilers

### Known Issues

 - Not quite an issue, but still something to be aware of: [microsoft/microsoft-ui-xaml#1446](https://github.com/microsoft/microsoft-ui-xaml/issues/1446)
   > API __CxxFrameHandler4 in vcruntime140_1_app.dll is not supported for this application type. libGLESv2.dll calls this API.  
   > API __CxxFrameHandler4 in vcruntime140_1_app.dll is not supported for this application type. libSkiaSharp.dll calls this API.

### Links

[NuGet][nuget-skiasharp] **|** [Code Diff][code-diff] **|** [Project][project] **|** [Milestone][milestone] **|** [Changelog][change-skiasharp] **|** [CI][ci] **|** [Release CI][release-ci]

## SkiaSharp.Views

A set of pre-prepared UI views, panels and surfaces for drawing. One of these views can be added to the view hierarchy, and then be used for drawing without the need for complex setup. There is also a set of extension methods for converting to/from SkiaSharp and native types.

### Changes

 - Added a new `SKMetalView` for iOS and macOS that is powered by the Metal graphics engine
 - Fixed a crash in WPF when the view would try and get the view rendered size when it wasn't yet rendered

### Links

[NuGet][nuget-views] **|** [Changelog][change-views]

## SkiaSharp.Views.Forms

A set of pre-prepared views for Xamarin.Forms, for fully cross-platform drawing code. There are views for both CPU and GPU backends, along with extension methods for converting to/from SkiaSharp and Xamarin.Forms types. Currently available for iOS, Android, UWP, macOS (preview) and Tizen (preview).

### Changes

 - None yet.

### Links

[NuGet][nuget-forms] **|** [Changelog][change-forms]

## SkiaSharp.Views.Uno

A set of pre-prepared views for Uno Platform, for fully cross-platform drawing code. Current support is just a CPU surface for Android, iOS and macOS, with WASM support under way in a PR (#1333). GPU surfaces are also coming soon.

### Changes

 - Added support for Uno Platform v3+

### Links

[NuGet][nuget-uno] **|** [Changelog][change-uno]

## HarfBuzzSharp

A library for text shaping, which is the process of converting Unicode text to glyph indices and positions.

### Changes

 - All p/invokes are now generated using a tool
 - Added support for WASM

### Links

[NuGet][nuget-harfbuzz] **|** [Changelog][change-harfbuzz]

## SkiaSharp.HarfBuzz _(preview)_

Support for text shaping using the HarfBuzz text shaping library. This package adds the `SKShaper` type that can shape a string, returning the codepoints and their positions.

This package also adds some extension methods to `SKCanvas` to make drawing shaped text easier. These methods include `DrawShapedText` and it's overloads.

### Changes

 - None yet.

### Links

[NuGet][nuget-skiaharf] **|** [Changelog][change-skiaharf]

## SkiaSharp.Vulkan.SharpVk _(preview)_

Because working with pointers is not nice, especially when you have an already perfectly good Vulkan API from [SharpVk][sharpvk], we have a package that provides a way to use that library with our library.

### Changes

 - None yet.

### Links

[NuGet][nuget-skiasvk] **|** [Changelog][change-skiasvk]

## Additional Platforms

### Linux

Because we love everyone in the Linux world just as well as the Microsoft and the Xamarin worlds, we have also included some pre-built Linux native binaries in a new, separate package (see [#312](https://github.com/mono/SkiaSharp/pull/312)):

> `SkiaSharp.NativeAssets.Linux`

If you happen to be on an environment that does not have the ability to install any of the required dependencies, such as FontConfig, you can also try out the build that does not have any dependencies other that the core system libraries:

> `SkiaSharp.NativeAssets.Linux.NoDependencies`

At the current time, these packages support several platforms/architectures/distributions.

The base platforms are:
 - Debian x64, ARM and ARM64
 - Alpine x64

However, these binaries are known to work on many other platforms:
 - Red Hat Enterprise Linux
 - CentOS
 - Raspberry Pi
 - Many Musl distributions
 - Most Debian-based distros

More builds can be requested by leaving a comment on [#453](https://github.com/mono/SkiaSharp/pull/453), but you can easily build your own binaries by [following this guide][build-linux].

[NuGet][nuget-linux]

### Windows Nano Server

We know the .NET Core containers are very cool to use, so we now have support for using the default Windows .NET Core Docker images (see [#676](https://github.com/mono/SkiaSharp/pull/676)):

> `SkiaSharp.NativeAssets.NanoServer`

It is not quite perfect just yet, so the app project needs a little help (see [NuGet/Home#8894](https://github.com/NuGet/Home/issues/8894)):

```xml
<PackageReference Include="SkiaSharp" ExcludeAssets="native" />
<PackageReference Include="SkiaSharp.NativeAssets.NanoServer" />
```

[NuGet][nuget-nano]

### Web Assembly (WASM)

Because the .NET platform and tooling for web assembly is still evolving, we can't yet commit to a final packaging format. However, this does not mean that we cannot at least help get you started.

To do this, we have pre-built a native static library for WASM that can be manually linked, or linked using a framework tooling such as Uno. This library can be found in a new package that provides a path to the actual static library ([#1389](https://github.com/mono/SkiaSharp/pull/1389)):

> `SkiaSharp.NativeAssets.WebAssembly`

[NuGet][nuget-wasm]

## Samples

There are a large set of samples that show many different features of SkiaSharp. They are broken up into two main groups:

 - Basic - these are minimal samples that show just what is needed to use SkiaSharp
 - Gallery - these are comprehensive samples that show off new, or exciting features of SkiaSharp

All the samples that have been built and tested for this version of SkiaSharp can be downloaded in the "Assets" links.

[mono-skia]: https://github.com/mono/skia
[build-linux]: https://github.com/mono/SkiaSharp/wiki/Building-on-Linux
[code-diff]: https://github.com/mono/SkiaSharp/compare/v1.68.1...v2.80.2
[project]: https://github.com/mono/SkiaSharp/projects/37
[milestone]: https://github.com/mono/SkiaSharp/milestone/38
[nuget-skiasharp]: https://www.nuget.org/packages/SkiaSharp/2.80.2
[nuget-views]: https://www.nuget.org/packages/SkiaSharp.Views/2.80.2
[nuget-forms]: https://www.nuget.org/packages/SkiaSharp.Views.Forms/2.80.2
[nuget-harfbuzz]: https://www.nuget.org/packages/HarfBuzzSharp/2.6.1.7
[nuget-skiaharf]: https://www.nuget.org/packages/SkiaSharp.HarfBuzz/2.80.2
[nuget-skiasvk]: https://www.nuget.org/packages/SkiaSharp.Vulkan.SharpVk/2.80.2
[nuget-linux]: https://www.nuget.org/packages/SkiaSharp.NativeAssets.Linux/2.80.2
[nuget-nano]: https://www.nuget.org/packages/SkiaSharp.NativeAssets.NanoServer/2.80.2
[nuget-wasm]: https://www.nuget.org/packages/SkiaSharp.NativeAssets.WebAssembly/2.80.2
[nuget-uno]: https://www.nuget.org/packages/SkiaSharp.Views.Uno/2.80.2
[ci]: https://dev.azure.com/xamarin/public/_build/results?buildId=
[release-ci]: https://dev.azure.com/devdiv/DevDiv/_build/results?buildId=4055992
[change-skiasharp]: changelogs/SkiaSharp/2.80.2
[change-views]: changelogs/SkiaSharp.Views/2.80.2
[change-forms]: changelogs/SkiaSharp.Views.Forms/2.80.2
[change-harfbuzz]: changelogs/HarfBuzzSharp/2.6.1.7
[change-skiaharf]: changelogs/SkiaSharp.HarfBuzz/2.80.2
[change-skiasvk]: changelogs/SkiaSharp.Vulkan.SharpVk/2.80.2
[change-uno]: changelogs/SkiaSharp.Views.Uno/2.80.2
[change-skia]: https://github.com/mono/SkiaSharp/wiki/Native-Changelogs
[sharpvk]: https://github.com/FacticiusVir/SharpVk
