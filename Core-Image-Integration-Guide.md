# Overview

[Core Image](https://developer.apple.com/library/mac/documentation/GraphicsImaging/Conceptual/CoreImaging/ci_intro/ci_intro.html) is an image processing (and more) framework from Apple. It's easy to use, however it requires some boilerplate. This guide covers some of this boilerplate and contains couple of examples of how you might use Core Image with Nuke. It doesn't cover Core Image basics.

# Applying Image Filters

### Creating `CIContext`

To apply filters and produce and output image we need a reusable instance of `CIContext` class:

```swift
let sharedContext = CIContext(options: [kCIContextPriorityRequestLow: true])
```

`kCIContextPriorityRequestLow` option is a new feature in iOS 8:

> If this value is true, use of the Core Image context from a background thread takes lower priority than GPU usage from the main thread, allowing your app to perform Core Image rendering without disturbing the frame rate of UI animations.

Also new in iOS 7 is the support for background renders. All background renders automatically use the slower Core Image CPU rendering path. There is no need to manually switch between GPU and CPU rendering paths when application enters background.

### Producing Images

And here's a simple example of how you might use `CIContext` to apply filters and produce output images:

```swift
extension UIImage {
    /**
     Applies closure with a filter to the image.
     */
    func nk_filter(context context: CIContext = sharedCIContext, closure: CoreImage.CIImage -> CoreImage.CIImage?) -> UIImage? {
        func inputImageForImage(image: Image) -> CoreImage.CIImage? {
            if let image = image.CGImage {
                return CoreImage.CIImage(CGImage: image)
            }
            if let image = image.CIImage {
                return image
            }
            return nil
        }
        guard let inputImage = inputImageForImage(self), outputImage = closure(inputImage) else {
            return nil
        }
        let imageRef = context.createCGImage(outputImage, fromRect: inputImage.extent)
        return UIImage(CGImage: imageRef, scale: self.scale, orientation: self.imageOrientation)
    }

    /**
     Applies filter to the image.

     - parameter context: Core Image context, uses shared context by default.
     - parameter filter: Image filter. Function automatically sets input image on the filter.
     */
    func nk_filter(context context: CIContext = sharedCIContext, filter: CIFilter?) -> UIImage? {
        guard let filter = filter else {
            return nil
        }
        return nk_filter(context: context) {
            filter.setValue($0, forKey: kCIInputImageKey)
            return filter.outputImage
        }
    }
}
```

# Performance Considerations

- Chaining multiple CIFilter objects is much more efficient then using ImageProcessorComposition to combine multiple instances of CoreImageFilter class.

# References

1. [Core Image Programming Guide](https://developer.apple.com/library/ios/documentation/GraphicsImaging/Conceptual/CoreImaging/ci_intro/ci_intro.html)
2. [Core Image Tutorial: Getting Started](http://www.raywenderlich.com/76285/beginning-core-image-swift)
3. [WWDC 2014 Session 514 - Advances in Core Image](http://asciiwwdc.com/2014/sessions/514)
4. [Core Image Shop](https://github.com/rFlex/CoreImageShop) - sample project that lets you experiment with Core Image filters