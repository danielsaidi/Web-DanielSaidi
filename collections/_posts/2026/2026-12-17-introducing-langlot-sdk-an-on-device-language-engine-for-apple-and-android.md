---
title:  Introducing Langlot SDK - an on-device language engine for Apple and Android
date:   2026-12-17 06:00:00 +0100
tags:   sdks keyboard

assets: /assets/blog/26/1217/
image: /assets/blog/26/1217/image.jpg
image-show: 0

kankoda: https://kankoda.com
product: https://kankoda.com/sdks/langlot
post: https://kankoda.com/blog/2026/12/17/langlot-sdk-on-device-word-prediction-and-autocorrection-for-apple-and-android
github: https://github.com/Kankoda/Langlot
github-android: https://github.com/Kankoda/Langlot-Android
docs: https://kankoda.github.io/Langlot/
started: https://kankoda.github.io/Langlot/documentation/langlot/getting-started-article
license: https://kankoda.gumroad.com/l/langlot
keyboardkit: https://keyboardkit.com
keyboards: /blog/2026/11/24/some-thoughts-following-the-last-crazy-weekend-of-custom-keyboards
langlot-research: https://langlotresearch.com
---

Say hello to [Langlot]({{page.product}}), a word prediction and autocorrection SDK for all major Apple platforms, as well as for Android. It runs fully on-device, and is something I've wanted to build for a very long time.

This post is my personal take on why Langlot exists and why I'm excited about it. For a full overview of the release, check out the [release post]({{page.post}}) on the Kankoda blog.


## Why I built it

I've built [KeyboardKit]({{page.keyboardkit}}) for 10+ years, and autocomplete has always been one of the hardest parts to get right. Users expect it to just work, but custom keyboards don't get much help from the platform.

On Apple platforms, the native options are limited and fragile. As I wrote in my [custom keyboards post]({{page.keyboards}}), a trick that made `UITextChecker` provide next word prediction stopped working in iOS 16, and Greek and Hungarian autocomplete stopped working in iOS 27.

Keyboard extensions also have a strict memory cap, so you can't just throw a large language model at the problem. Apple Foundation Models is promising, but far from capable enough.

I have therefore been wanting to build an engine that is fast, memory-conservative, on-device, and that behaves the same way on every platform and OS version. [Langlot]({{page.product}}) is the much desired result.


## What it is

[Langlot]({{page.product}}) is a word prediction and autocorrection SDK form Apple and Android, that builds on a core engine from [Langlot Research]({{page.langlot-research}}), a language technology company here in Stockholm.

Anders at Langlot Research is a language expert that has been working with language technologies for years. He had a company that was acquired by Apple, and spent some years working for them.

After selling his last company Oribi to TextHelp, Anders started working on a new language engine. That engine is what became Langlot Core, and is the core engine that powers the Langlot SDK.


## What it does

[Langlot]({{page.product}}) suggests word completions as you type, detects and fixes typos, and predicts the next word before you start typing it. It supports 27 languages and regional variants, with more on the way.

Langlot works by downloading language files from a central repository. These files are downloaded on demand, as the users selects that language. 

Once downloaded, Langlot works fully on-device. The engine is fast, memory-conservative and fully private. Nothing the user types never leaves the device.


## How to use it

Langlot is available for both Apple platforms and Android from day one. [Langlot for Apple]({{page.github}}) supports iOS, macOS, tvOS, watchOS, and visionOS, while [Langlot for Android]({{page.github-android}}) supports Android 7.0 and later.

The two SDKs have very similar APIs, which makes it easy to share logic and mental models across platforms. On Apple platforms, getting predictions is just a few lines of code.

To use Langlot, you must first register your license, which you can obtains from [the Langlot website]({{page.product}}):

```swift
try await Langlot.registerLicense(...)
```

Once a license is registered, you can create a Langlot engine instance and set the language to use:

```swift
let langlot = Langlot()
try await langlot.setLanguage(.englishUS)
```

With the engine in place, you can now perform fast, low-memory predictions with one line of code:

```swift
let candidates = try langlot.predict("helo")
```

The prediction result contains candidates, where each shows which text to insert, how much before the text cursor to delete, whether it is an autocorrection, etc.


## Getting started

The [online documentation]({{page.docs}}) has a [getting-started guide]({{page.started}}) and detailed articles, and both repositories have a demo app that lets you try every supported language.


## What does it cost?

Like my other commercial SDKs, Langlot requires a license. You can start for free with English, and sign up for the early bird Starter plan to unlocks all languages and unlimited operations. 

You can read more and compare all plans on the [product website]({{page.product}}).


## Conclusion

Langlot is the engine I always wished I had when building custom keyboards, and I'm really proud of this first version. If you're building a keyboard, a chat app, a note-taking app, or anything else where people type, I hope you'll [give it a try]({{page.license}}).

Big thanks to Anders at [Langlot Research]({{page.langlot-research}}) for building this amazing tool, and for partnering up with my company [Kankoda]({{page.kankoda}}) to release Apple and Android SDKs on top of it.
