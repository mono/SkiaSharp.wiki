> This is a collection of the current set of changes since the last release. Changes for previous versions are [attached to each release](https://github.com/mono/SkiaSharp/releases).

Preview Feed: https://nugetized.blob.core.windows.net/skiasharp-eap/index.json

> Current prerelease: `-rc.170`

## Major Fixes

This version adds a few new members and types, but the core focus was on resolving some larger memory-related issues. This release hopes to fix several cases where incorrect memory usage resulted in a crash or undefined behavior.

 - Improved the performance and reliability of managed-native interop for delegates (removed an intermediate dictionary)
 - Fixed several issues with static instances of native objects being accidentally destroyed
 - Fixed several invalid memory operations in the managed-native interop
 - Switched to using Clang on Win32 for massive performance improvements

## SkiaSharp

 - Added a new NuGet package for Linux that does not require libfontconfig (`SkiaSharp.NativeAssets.Linux.NoDependencies`)
 - Improved the performance of the wrapped managed streams (removed an intermediate dictionary)
 - Added overloads and members that accept and return `Span<T>` in addition to the existing `byte[]` or `IntPtr`
 - Added bindings for `SKDrawable` and related operations
 - Added several APIs to enhance the features of colorspaces (`SKColorSpace` and related types and members)
 - Fixed an issue where the underlying stream of an open `SKDocument` would be destroyed before the document is closed
 - Fixed an issue where typefaces did not release managed streams
 - Additional APIs in a few places
 - Added bindings for `SKRunBuffer`, `SKHorizontalRunBuffer` and `SKPositionedRunBuffer` to greatly enhance the usefulness of `SKTextBlob` and `SKTextBlobBuilder`
 - Added bindings for creating a `SKShader` from a `SKPicture`
 - Resolved an issue where the incorrect version of the native library was copied into the output of a Full Framework Xamarin.Mac app

## SkiaSharp.Views

 - Split the SkiaSharp.Views package into separate ones for WPF, Windows Forms, GTK# 3 so that they can be used with .NET Core 3.0:
    - `SkiaSharp.Views.Gtk2` for GTK# 2
    - `SkiaSharp.Views.Gtk3` for GTK# 3
    - `SkiaSharp.Views.WPF` for WPF _(both .NET Framework and .NET Core)_
    - `SkiaSharp.Views.WindowsForms` for System.Windows.Forms _(both .NET Framework and .NET Core)_
    - `SkiaSharp.Views.Desktop.Common` _(base package for `SkiaSharp.Views.WPF` and `SkiaSharp.Views.WindowsForms`)_
 - Added initial support for GTK# 3 with `SKDrawingArea`

## SkiaSharp.Views.Forms

 - Initial support for WPF apps with Xamarin.Forms in the `SkiaSharp.Views.Forms.WPF` NuGet
 - Updated the version of Xamarin.Forms to v4.x
 - Added support for the mouse wheel on both `SKCanvasView` and `SKGLView`

## HarfBuzzSharp

 - Update HarfBuzzSharp to harfbuzz 2.6.1
 - Added many, many new harfbuzz new APIs to finally make a complete harfbuzz binding
 - Added overloads and members that accept and return `Span<T>` in addition to the existing `byte[]` or `IntPtr`
 - Resolved an issue where the incorrect version of the native library was copied into the output of a Full Framework Xamarin.Mac app

## Maintainence

 - Docs moved to a new repository [SkiaSharp-API-docs](https://github.com/mono/SkiaSharp-API-docs)
 - Improving the build scripts
 - The p/invoke layer is now generated along with most of the structs and enums
 - Using more modern code conventions to reduce complexity and boilerplate
 - Added more tests for corner cases
