# Nuke and [SDWebImage](https://github.com/rs/SDWebImage)

- Nuke is a [pipeline](#h_design) that uses injectable dependencies, it's easy to test and customize
- Uses [NSURLSession](https://www.objc.io/issues/5-ios7/from-nsurlconnection-to-nsurlsession/) instead of NSURLConnection which is getting deprecated in iOS 9
- Install [Alamofire](https://github.com/Alamofire/Alamofire) plugin to combine the power of both frameworks. Or integrate your own networking code in minutes
- Optional [FLAnimatedImage](https://github.com/Flipboard/FLAnimatedImage) integration which handles animated images better than SDWebImage (doesn't decode all frames up front, etc)
- Doesn't reinvent caching, relies on [NSURLCache and HTTP cache](http://outscope.net/blog/image-caching)
- UI extensions are implemented as a trait, can be easily added to any class
- Has a first class API to resize loaded images to [fit displayed size](https://developer.apple.com/library/ios/qa/qa1708/_index.html)
- Image decompression and scaling in [a single step](https://github.com/kean/DFImageManager/issues/64) increases performance and reduces memory footprint
- [Intelligent preheating](http://outscope.net/blog/image-preheating) of images close to the viewport
- Allows you to create, compose and apply image filters
- Allows you to create, compose and use custom image decoders
- Better designed API heavily inspired by Photos Kit, NSURLSession and Alamofire