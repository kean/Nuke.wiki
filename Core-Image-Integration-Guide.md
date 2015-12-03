# Overview

[Core Image](https://developer.apple.com/library/mac/documentation/GraphicsImaging/Conceptual/CoreImaging/ci_intro/ci_intro.html) is an image processing (and more) framework available in iOS SDK. It's easy to use, however it requires some boilerplate. This guide covers some of this boilerplate and contains couple examples of how you might use Core Image with Nuke.

# Applying Image Filters

```swift 
let sharedCIContext = CIContext(options: [kCIContextPriorityRequestLow: true])

extension UIImage {
    /**
     Applies closure with a filter to the image.

     Performance considerations Chaining multiple CIFilter objects is much more efficient then using ImageProcessorComposition to combine multiple instances of CoreImageFilter class. Avoid unnecessary texture transfers between the CPU and GPU.

     - parameter context: Core Image context, uses shared context by default.
     - parameter filter: Closure for applying image filter.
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



# References

1. [Core Image Programming Guide](https://developer.apple.com/library/ios/documentation/GraphicsImaging/Conceptual/CoreImaging/ci_intro/ci_intro.html)
2. [Core Image Tutorial: Getting Started](http://www.raywenderlich.com/76285/beginning-core-image-swift) - 
2. [Core Image Shop](https://github.com/rFlex/CoreImageShop) - sample project that lets you experiment with Core Image filters