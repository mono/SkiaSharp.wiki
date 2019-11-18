> This is a collection of the current set of changes since the last release. Changes for previous versions are [attached to each release](https://github.com/mono/SkiaSharp/releases).

Preview Feed: https://nugetized.blob.core.windows.net/skiasharp-eap/index.json

Changes: https://github.com/mono/SkiaSharp/compare/v1.68.0...master

> Current prerelease: `-rc.172`

## Major Fixes

This version adds several new members and types, but the core focus was on resolving some larger memory-related issues. This release hopes to fix several cases where incorrect memory usage resulted in a crash or undefined behavior.

 - Improved the performance and reliability of managed-native interop for delegates (removed an intermediate dictionary)
 - Fixed several issues with static instances of native objects being accidentally destroyed
 - Fixed several invalid memory operations in the managed-native interop
 - Improved the performance vastly by switching to using Clang on Win32

## SkiaSharp

 - Added a new NuGet package for Linux that does not require libfontconfig (`SkiaSharp.NativeAssets.Linux.NoDependencies`)
 - Improved the performance of the wrapped managed streams (removed an intermediate dictionary)
 - Added overloads and members that accept and return `Span<T>` in addition to the existing `byte[]` or `IntPtr`
 - Added bindings for `SKDrawable` and related operations **[[@charlenni](https://github.com/charlenni)]**
 - Added several APIs to enhance the features of colorspaces (`SKColorSpace` and related types and members)
 - Fixed an issue where the underlying stream of an open `SKDocument` would be destroyed before the document is closed
 - Fixed an issue where typefaces did not release managed streams
 - Added more members to `SKRegion` **[[@vexx32x](https://github.com/vexx32x)]**
 - Added more members to `SKPaint` and `SKMatrix` **[[@MarchingCube](https://github.com/MarchingCube)]**
 - Additional APIs in a few places
 - Added bindings for `SKRunBuffer`, `SKHorizontalRunBuffer` and `SKPositionedRunBuffer` to greatly enhance the usefulness of `SKTextBlob` and `SKTextBlobBuilder`
 - Added bindings for creating a `SKShader` from a `SKPicture` **[[@alexandrvslv](https://github.com/alexandrvslv)]**
 - Resolved an issue where the incorrect version of the native library was copied into the output of a Full Framework Xamarin.Mac app

## SkiaSharp.Views

 - Split the SkiaSharp.Views package into separate ones for WPF, Windows Forms, GTK# 3 so that they can be used with .NET Core 3.0:
    - `SkiaSharp.Views.Gtk2` for GTK# 2
    - `SkiaSharp.Views.Gtk3` for GTK# 3
    - `SkiaSharp.Views.WPF` for WPF _(both .NET Framework and .NET Core)_
    - `SkiaSharp.Views.WindowsForms` for System.Windows.Forms _(both .NET Framework and .NET Core)_
    - `SkiaSharp.Views.Desktop.Common` _(base package for `SkiaSharp.Views.WPF` and `SkiaSharp.Views.WindowsForms`)_
 - Added initial support for GTK# 3 with `SKDrawingArea`
 - Fixed an issue with convertion from a `System.Drawing.Bitmap` to `SKPixmap` **[[@Odirb](https://github.com/Odirb)]**

## SkiaSharp.Views.Forms

 - Initial support for WPF apps with Xamarin.Forms in the `SkiaSharp.Views.Forms.WPF` NuGet
 - Updated the version of Xamarin.Forms to v4.x
 - Added support for the mouse wheel on both `SKCanvasView` and `SKGLView` **[[@charlenni](https://github.com/charlenni)]**

## HarfBuzzSharp

 - Update HarfBuzzSharp to harfbuzz 2.6.1 **[[@Gillibald](https://github.com/Gillibald)]**
 - Added many, many new harfbuzz new APIs to finally make a complete harfbuzz binding **[[@Gillibald](https://github.com/Gillibald)]**
 - Added overloads and members that accept and return `Span<T>` in addition to the existing `byte[]` or `IntPtr` **[[@Gillibald](https://github.com/Gillibald)]**
 - Resolved an issue where the incorrect version of the native library was copied into the output of a Full Framework Xamarin.Mac app

## Maintainence

 - Docs moved to a new repository [SkiaSharp-API-docs](https://github.com/mono/SkiaSharp-API-docs)
 - Improving the build scripts **[[@danien](https://github.com/danien)]**
 - The p/invoke layer is now generated along with most of the structs and enums
 - Using more modern code conventions to reduce complexity and boilerplate
 - Added more tests for corner cases
 - Other docs changes **[[@HankiDesign](https://github.com/HankiDesign)]**
