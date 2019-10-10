> This is a collection of the current set of changes since the last release. Changes for previous versions are [attached to each release](https://github.com/mono/SkiaSharp/releases).

Preview Feed: https://nugetized.blob.core.windows.net/skiasharp-eap/index.json

> Current prerelease: `1.68.1-rc.153`

## Major Fixes

This version adds a few new members and types, but the core focus was on resolving some larger memory-related issues. This release hopes to fix several cases where incorrect memory usage resulted in a crash or undefined behavior.

 - Improved the performance and reliability of managed-native interop for delegates (removed an intermediate dictionary)
 - Fixed several issues with static instances of native objects being accidentally destroyed
 - Fixed several invalid memory operations in the managed-native interop

## SkiaSharp

 - Added a new NuGet package for Linux that does not require libfontconfig (`SkiaSharp.NativeAssets.Linux.NoDependencies`)
 - Improved the performance of the wrapped managed streams (removed an intermediate dictionary)
 - Updated the version of Xamarin.Forms to v4.x
 - Added overloads and members that accept and return `Span<T>` in addition to the existing `byte[]` or `IntPtr`
 - Added bindings for `SKDrawable` and related operations
 - Added several APIs to enhance the features of colorspaces (`SKColorSpace` and related types and members)
 - Fixed an issue where the underlying stream of an open `SKDocument` would be destroyed before the document is closed
 - Fixed an issue where typefaces did not release managed streams
 - Additional APIs in a few places
 - Added bindings for `SKRunBuffer` to greatly enhance the usefulness of `SKTextBlob`
 - Resolved an issue where the incorrect version of the native library was copied into the output of a Full Framework Xamarin.Mac app
 - Docs moved to a new repository [SkiaSharp-API-docs](https://github.com/mono/SkiaSharp-API-docs)
 - Split the SkiaSharp.Views package into separate ones for WPF, Windows Forms, GTK# 3 so that they can be used with .NET Core 3.0
 - Initial support for WPF apps with Xamarin.Forms

## HarfBuzzSharp

 - Update HarfBuzzSharp to harfbuzz 2.6.1
 - Added many, many new harfbuzz new APIs to finally make a complete harfbuzz binding
 - Added overloads and members that accept and return `Span<T>` in addition to the existing `byte[]` or `IntPtr`

## Maintainence

 - Improving the build scripts
 - Using more modern code conventions to reduce complexity and boilerplate
 - Added more tests for corner cases
