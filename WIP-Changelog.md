> This is a collection of the current set of changes since the last release. Changes for previous versions are [attached to each release](https://github.com/mono/SkiaSharp/releases).

Preview Feed: https://nugetized.blob.core.windows.net/skiasharp-eap/index.json

Changes: https://github.com/mono/SkiaSharp/compare/v1.68.1...master

> Current prerelease: `1.68.1.1-preview.9`

## SkiaSharp

A cross-platform 2D graphics API for .NET platforms based on Google's Skia Graphics Library. It provides a comprehensive 2D API that can be used across mobile, server and desktop models to render images.

### Major Changes

This version adds several new members and types, but the core focus was on resolving some larger memory-related issues. This release hopes to fix several cases where incorrect memory usage resulted in a crash or undefined behavior.

 - Windows Nano Server support! Standard .NET Core containers here we come!


### Changes

 - Fixed some memory buffer overflow bugs when decoding some image files
 - Fix memory leak with allocations **[[@daltonks](https://github.com/daltonks)]**

### Maintainence

 - New logos!
 - Making the native build steps to be separate cake files so they can be run multiple times with different arguments. This is useful when building Win32 as both Win32 and Nano server, or Linux as default Linux and no-dependency Linux.
 - Using Ubuntu 16 and Clang 4.0 in a Docker container when building linux. As a result, we aren't building under the restricted Docker builds of DevOps.
 - Added some code checks, such as PoliCheck to make sure we are not using bad words, CredScan to make sure we haven't got saved passwords and Component Governance to make sure we are registered with the Big List™.

### Links

[NuGet][nuget-skiasharp] **|** [Code Diff][code-diff] **|** [Project][project] **|** [Milestone][milestone] **|** [Changelog][change-skiasharp] **|** [CI][ci] **|** [Release CI][release-ci]

## SkiaSharp.Views

A set of pre-prepared UI views, panels and surfaces for drawing. One of these views can be added to the view hierarchy, and then be used for drawing without the need for complex setup. There is also a set of extension methods for converting to/from SkiaSharp and native types.

### Changes

 - none so far

### Links

[NuGet][nuget-views] **|** [Changelog][change-views]

## SkiaSharp.Views.Forms

A set of pre-prepared views for Xamarin.Forms, for fully cross-platform drawing code. There are views for both CPU and GPU backends, along with extension methods for converting to/from SkiaSharp and Xamarin.Forms types. Currently available for iOS, Android, UWP, macOS (preview) and Tizen (preview).

### Changes

 - Fixed an issue where .NET Standard assemblies were being referenced instead of the platform specific assemblies

### Links

[NuGet][nuget-forms] **|** [Changelog][change-forms]

## HarfBuzzSharp

A library for text shaping, which is the process of converting Unicode text to glyph indices and positions.

### Changes

 - Fixed an issue when marshalling strings

### Links

[NuGet][nuget-harfbuzz] **|** [Changelog][change-harfbuzz]

## SkiaSharp.HarfBuzz _(preview)_

Support for text shaping using the HarfBuzz text shaping library. This package adds the `SKShaper` type that can shape a string, returning the codepoints and their positions.

This package also adds some extension methods to `SKCanvas` to make drawing shaped text easier. These methods include `DrawShapedText` and it's overloads.

### Changes

 - none so far

### Links

[NuGet][nuget-skiaharf] **|** [Changelog][change-skiaharf]

## Linux

Because we love everyone in the Linux world just as well as the Microsoft and the Xamarin worlds, we have also included some pre-built Linux native binaries in a new, separate package (see #312):

> `SkiaSharp.NativeAssets.Linux`

If you happen to be on an environment that does not have the ability to install any of the required dependencies, such as FontConfig, you can also try out the build that does not have any dependencies other that the core system libraries:

> `SkiaSharp.NativeAssets.Linux.NoDependencies`

At the current time, it just contains a Ubuntu 16.04 amd64 build that should work on most Debian-based Linux distributions. More builds can be requested by leaving a comment on #453.

If a specific platform is required, you can easily build your own binaries by [following this guide][build-linux].

## Samples

There are a large set of samples that show many different features of SkiaSharp. They are broken up into two main groups:

 - Basic - these are minimal samples that show just what is needed to use SkiaSharp
 - Gallery - these are comprehensive samples that show off new, or exciting features of SkiaSharp

All the samples that have been built and tested for this version of SkiaSharp can be downloaded in the "Assets" links.

[mono-skia]: https://github.com/mono/skia
[build-linux]: https://github.com/mono/SkiaSharp/wiki/Building-on-Linux
[code-diff]: https://github.com/mono/SkiaSharp/compare/v1.68.1...VERSION
[project]: https://github.com/mono/SkiaSharp/projects/ID
[milestone]: https://github.com/mono/SkiaSharp/milestone/ID
[nuget-skiasharp]: https://www.nuget.org/packages/SkiaSharp/VERSION
[nuget-views]: https://www.nuget.org/packages/SkiaSharp.Views/VERSION
[nuget-forms]: https://www.nuget.org/packages/SkiaSharp.Views.Forms/VERSION
[nuget-harfbuzz]: https://www.nuget.org/packages/HarfBuzzSharp/VERSION
[nuget-skiaharf]: https://www.nuget.org/packages/SkiaSharp.HarfBuzz/VERSION
[ci]: https://dev.azure.com/xamarin/public/_build/results?buildId=VERSION
[release-ci]: https://dev.azure.com/devdiv/DevDiv/_build/results?buildId=VERSION
[change-skiasharp]: changelogs/SkiaSharp/VERSION
[change-views]: changelogs/SkiaSharp.Views/VERSION
[change-forms]: changelogs/SkiaSharp.Views.Forms/VERSION
[change-harfbuzz]: changelogs/HarfBuzzSharp/VERSION
[change-skiaharf]: changelogs/SkiaSharp.HarfBuzz/VERSION
