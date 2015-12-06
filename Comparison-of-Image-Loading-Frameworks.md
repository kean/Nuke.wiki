# Nuke and [SDWebImage](https://github.com/rs/SDWebImage)

- Nuke is a [pipeline](#h_design) that uses multiple dependencies which can be injected in runtime, it's easy to test and customize
- Uses [NSURLSession](https://www.objc.io/issues/5-ios7/from-nsurlconnection-to-nsurlsession/) instead of NSURLConnection which is getting deprecated in iOS 9
- Optional [Alamofire](https://github.com/Alamofire/Alamofire) integration. Combine the power of both frameworks and don't worry about managing two separate networking stacks
- Optional [FLAnimatedImage](https://github.com/Flipboard/FLAnimatedImage) integration which handles animated images better than SDWebImage (doesn't decode all frames up front, etc)
- Has a first class API to resize loaded images to [fit displayed size](https://developer.apple.com/library/ios/qa/qa1708/_index.html)
- Image decompression and scaling in [a single step](https://github.com/kean/DFImageManager/issues/64) increases performance and reduces memory footprint
- [Intelligent preheating](https://github.com/kean/Nuke/wiki/Image-Preheating-Guide) of images close to the viewport
- Allows you to create, compose and apply image filters
- Allows you to create, compose and use custom image decoders
- It's minimalistic, has x3 times less SLOCs than SDWebImage
- Better designed API heavily inspired by Photos Kit, NSURLSession and Alamofire