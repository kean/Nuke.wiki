# Overview

[Core Image](https://developer.apple.com/library/mac/documentation/GraphicsImaging/Conceptual/CoreImaging/ci_intro/ci_intro.html) is an image processing (and more) framework from Apple. It's easy to use but it requires some boilerplate code. This guide is a starting point for using Core Image with Nuke.

There are multiple ways to use Core Image. This only guide covers a case in which you apply image filters to the `UIImage` in a background and get `UIImage` back. It doesn't cover Core Image basics.

# Applying Filters

### Creating `CIFilter`

```swift
import CoreImage

### Creating `CIContext`

To apply a filter we need an instance of `CIContext` class:

```swift
let sharedCIContext = CIContext(options: [kCIContextPriorityRequestLow: true])
```

`kCIContextPriorityRequestLow` option is a new addition in iOS 8:

> If this value is true, use of the Core Image context from a background thread takes lower priority than GPU usage from the main thread, allowing your app to perform Core Image rendering without disturbing the frame rate of UI animations.

Also new in iOS 7 is the support for background renders. All background renders automatically use the slower Core Image CPU rendering path. There is no need to manually switch between GPU and CPU rendering paths when application enters background.

### Producing Images

And here's an example of how you might use `CIContext` to apply filters and produce output images:

```swift
extension UIImage {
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

# Creating Filters

Nuke defines `ImageProcessing` protocol. Here's an example of a blur filter that implements `ImageProcessing` protocol and uses our newly introduced functions that apply Core Image filters:

```swift
public class ImageFilterGaussianBlur: ImageProcessing {
    public let radius: Int
    public init(radius: Int = 8) {
        self.radius = radius
    }

    public func processImage(image: UIImage) -> UIImage? {
        return image.nk_filter(filter: CIFilter(name: "CIGaussianBlur", withInputParameters: ["inputRadius" : self.radius]))
    }
}

public func ==(lhs: ImageFilterGaussianBlur, rhs: ImageFilterGaussianBlur) -> Bool {
    return lhs.radius == rhs.radius
}
```

# Performance Considerations

- Chaining multiple CIFilter objects is much more efficient then using ImageProcessorComposition to combine multiple instances of CoreImageFilter class.

# References

1. [Core Image Programming Guide](https://developer.apple.com/library/ios/documentation/GraphicsImaging/Conceptual/CoreImaging/ci_intro/ci_intro.html)
2. [Core Image Filter Reference](https://developer.apple.com/library/prerelease/ios/documentation/GraphicsImaging/Reference/CoreImageFilterReference/index.html)
3. [Core Image Tutorial: Getting Started](http://www.raywenderlich.com/76285/beginning-core-image-swift)
4. [WWDC 2014 Session 514 - Advances in Core Image](http://asciiwwdc.com/2014/sessions/514)
5. [Core Image Shop](https://github.com/rFlex/CoreImageShop) - sample project that lets you experiment with Core Image filters