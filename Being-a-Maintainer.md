Maintaining skia and SkiaSharp is typically a straight forward process, but sometimes things get a bit complex if APIs change drastically.

## Update Cadence

We at most update once or twice a year (typically). This is to avoid potential update issues because Google commits fast and rolls back often.

Google updates regularly and it is not really a "versioned" system with major/minor and support. It is a moving head with "stabilization" branches every month or so. Google is free to add, edit, remove and totally rework any API at will as Skia is a public project but still more an internal dependency of Android and Chromium.

Sometimes we can make things better by upstreaming some fixes, or sending CR. But, because we are slow to update, they often take time to reach us and we have to patch our version.

The versions of skia are Chromium release based and we need to make sure we don't surpass the stable Chromium as that is still under development:

* Latest: Canary
* Latest-1: Dev
* Latest-2: Beta
* Latest-3: Stable


## Updating Native Skia

Updating native Skia is usually the simplest but may get complex. There are often merge conflicts, but this is more because Google edits several branches in parallel. Usually in tests and/or infrastructure.

> We do not offer any API or ABI support or backwards compatibility in the most cases.

The general process would be:
* Read the changelog to see what might break/change
* Merge the desired version into a branch from our current versions
* Fix any issues and get it to compile
* Identify lost/changed features
* Start the .NET SkiaSharp update

An update in native Skia can sometimes be very quick if they didn't break anything, but sometimes it is complex with APIs being split and moved around.

An easy example would be they moved a method or reanmed a type. The compiler would complain and we can fix. The changelog will call this out, but the compiler and static assertions will fail the build.

A more complex example would be when they split SkPaint into SkPaint and SkFont. After the change, we had to create a new, composite paint object so we would not break everyone.


## Updating .NET SkiaSharp

Because we have SkiaSharp wrapping the native Skia, we usually have less effort here as we can "fix" any breaks.

The general process would be:
* Update the native Skia
* Update the implementation of the .NET methods to use any new/changed native APIs

Originally we would want to add all the cool APIs, but since Google iterates often and APIs come, change, vanish frequently, we have to be careful. We do have one benefit of lagging behind, we can check a few versions ahead of us to see if the API is there or what the form is.

I have found this helpful since there was an API added, but the final form was different. This allowed me to ensure the .NET SkiaSharp API was the future form, but still wrapped the current native API. When we eventually bumped a few months later, we did not have to change the .NET API at all.


## Releasing Updates

We would like to get releases out as fast as possible as previews since this is the best way for people to test. We do have some core users who will often update and give us immediate feedback. 

I found that notifying folks like Uno, Avalonia, Telerik and Syncfusion will give some really good initial feedback as they have a comprehensive set of controls. I do also want to call out Nick from https://github.com/taublast/DrawnUi who is a great tester of SkiaSharp and his projects pretty much use the latest cool features while being significantly performance minded.

## Compliance

Typically Google is good as this is their product and they have to be compliant. However, it is good to keep an ye on native Skia's DEPS file to see if anything was added.

I want a doc that I can share with others to say "be a maintainer with us. Here's the work to keep this relevant. Google makes X releases a year. We compare the APIs, bind new APIs. Each release historically takes Y hours over Z days. We ship a preview first, and notify people like Telerik to get feedback. We rarely hit a problem and so it goes out in 2 weeks. Risks like compliance, security issues...never happen. We ship when we want. Issues, we get a few and they are usually not severe...can solve some in a few hours. The worse issue we've had in the past 5 years was _____ and it took a week to resolve."