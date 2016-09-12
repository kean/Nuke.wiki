# Nuke 4 Migration Guide

Nuke 4 features **Swift 3 compatibility**, and has some great changes both in the API and under the hood. As a major release, it introduces several API-breaking changes.

This guide is provided in order to ease the transition of existing applications using Nuke 3.x to the latest APIs, as well as explain the design and structure of new and changed functionality.

## Requirements

- iOS 9.0, tvOS 9.0, macOS 10.11, watchOS 2.0
- Xcode 8
- Swift 3

> For those of you that would like to use Nuke on iOS 8.0 or macOS 10.9, please use the latest [tagged 3.x release](https://github.com/kean/Nuke/releases) which supports Swift 2.3.

## Overview

Nuke 4 has fully adopted the new **Swift 3** changes and conventions, including the new [API Design Guidelines](https://swift.org/documentation/api-design-guidelines/).

Nuke 3 was already a slim framework. Nuke 4 takes it a step further by simplifying and improving almost all of Nuke's components.

Here's just a few design principles adopted in Nuke 4:

- **Protocol-Oriented Programming.** Nuke 3 promised a lot of customization by providing a set of protocols for loading, caching, transforming images, etc. However, those protocols were vaguely defined and hard to implement in practice (`ImageLoading` protocol in particular). Protocols in Nuke 4 are much simpler and precise, often consisting of a single method.
- **Single Responsibility Principle.** For example, instead of packing preheating and deduplicating of equivalent requests in a single vague `ImageManager` class, they are now implemented as a separate classes (`Preheater`, `Deduplicator`). It makes core classes much easier to reason about.
- **Principle of Least Astonishment**. Nuke 3 had a several excessive protocols, classes and methods which are *all gone* now (`ImageTask`, `ImageResponseInfo`, `ImageManagerConfiguration` just to name a few). Those features are now implemented in a straightforward manner and are much easier to use.
- **Simple Async**. Image loading involves a lot of asynchronous code, managing it was a chore. Nuke 4 adopts two design patterns (**Promise** and **CancellationToken**) that solves some of those problems.

The adoption of those design principles resulted in a simpler, more testable, and concise code base (which is now under 850 slocs, compared to AlamofireImage's 1426, and Kingfisher's whopping 2357).

## Changes

Almost every API in Nuke has been modified in some way. It's impossible to document every single changes, so here's a list of some of the major changes (mostly the ones visible to the user).

### Basics

#### Drop `Image` Prefix

```swift
ImageRequest -> Request
ImageLoading -> Loading
ImageMemoryCaching -> Caching
ImageDataLoading -> DataLoading
ImageDiskCaching -> DataCaching
ImageDecompressor -> Decompressor
... etc
```

#### Loading Images into Targets

Instead of adding extensions to UI components Nuke now has a `Manager` class (similar to [Picasso](https://github.com/square/picasso)) which loads images into specific targets (see new `Target` protocol which replaces `ImageLoadingView` and `ImageDisplayingView` protocols).

```swift
// Nuke 3
let request = ImageRequest(URLRequest: NSURLRequest(NSURL(URL: "http://...")!))
imageView.nk_setImageWith(request)

// Nuke 4
let request = Request(urlRequest: URLRequest(url: URL(string: "http://...")!))
Nuke.loadImage(with: request), into: imageView)
```

#### Request

`ImageRequest` struct was renamed to `Request` and received some improvements.

Memory caching options were simplified to a single struct which is now nested in a `Request`.

```swift
// Nuke 3
public enum ImageRequestMemoryCachePolicy {
    case ReturnCachedImageElseLoad
    case ReloadIgnoringCachedImage
}

public struct ImageRequest {
    public var memoryCacheStorageAllowed = true
    public var memoryCachePolicy = ImageRequestMemoryCachePolicy.ReturnCachedImageElseLoad
}

// Nuke 4
public struct Request {
    public struct MemoryCacheOptions {
        public var readAllowed = true
        public var writeAllowed = true
    }

    public var memoryCacheOptions = MemoryCacheOptions()
}
```

Instead of providing a `shouldDecompressImage`, `contentMode`, `targetSize`  property `Request` now sets `Decompressor` as a default processor.

```swift
// Nuke 3
public struct ImageRequest {
    public var processor: ImageProcessing?

    public var targetSize: CGSize = ImageMaximumSize
    public var contentMode: ImageContentMode = .AspectFill
    public var shouldDecompressImage = true
}

// Nuke 4
public struct ImageRequest {
    public var processor: AnyProcessor? = AnyProcessor(Decompressor())
}
```

Adding processors is now easier.

```swift
// Nuke 3
request.processor = ImageProcessorComposition(ImageDecompressor(), ImageFilterGaussianBlur())

// Nuke 4
request.process(with: GaussianBlur())

// ImageFilterGaussianBlur/GaussianBlur is not shipped with a framework.
```

### Transformations

`Processing` protocol is now `Equatable`, `func isEquivalent(other: ImageProcessing) -> Bool` was removed. Nuke now uses [type erasure](http://www.russbishop.net/type-erasure) here and in some other places.

```swift
// Nuke 3
public protocol ImageProcessing {
    func process(image: Image) -> Image?
    func isEquivalent(other: ImageProcessing) -> Bool
}

// Nuke 4
public protocol Processing: Equatable {
    func process(_ image: Image) -> Image?
}
```

### Preheating

Preheating was moved from `ImageManager` to a separate `Preheater` class. You might create a preheater instance per screen.

```swift
// Nuke 3
let requests = [ImageRequest(URL: imageURL1), ImageRequest(URL: imageURL2)]
Nuke.startPreheatingImages(requests: requests)
Nuke.stopPreheatingImages(requests: requests)

// Nuke 4
let preheater = Preheater()
let requests = [Request(url: url1), Request(url: url2), ...]
preheater.startPreheating(for: requests)
preheater.stopPreheating(for: requests)
```