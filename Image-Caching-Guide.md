# Overview

Caching is a crucial way to improve performance in mobile environment. Many third-party libraries are trying to reinvent caching. `Nuke` doesn't, it relies on HTTP cache as defined in [HTTP specification](https://tools.ietf.org/html/rfc7234) and an excellent caching implementation provided by Foundation. If you are trying to implement your own HTTP caching methodology you are probably doing it wrong.

# Image Caching and `NSURLCache`

> The NSURLCache class implements the caching of responses to URL load requests by mapping NSURLRequest objects to NSCachedURLResponse objects. It provides a composite in-memory and on-disk cache.

NSURLCache fits perfectly in URL loading system and has everything that we might need:

* It has a persistent storage that is managed by the system
* It stores response metadata (`NSURLResponse`) alongside response data
* `NSURLCache` is used automatically by Foundation URL loading system, including `NSURLSession`
* `NSURLSession` caching is completely transparent to the user. You never have to deal with status code 304 (not modified) or anything like that.

According to the [Apple documentation](https://developer.apple.com/library/ios/documentation/Foundation/Reference/NSURLSessionDataDelegate_protocol/index.html#//apple_ref/occ/intfm/NSURLSessionDataDelegate/URLSession:dataTask:willCacheResponse:completionHandler:), as a rule, responses are cached only when all of the following are true:
> - The request is for an HTTP or HTTPS URL (or your own custom networking protocol that supports caching).
- The request was successful (with a status code in the 200–299 range).
- The provided response came from the server, rather than out of the cache.
- The session configuration’s cache policy allows caching.
- The provided `NSURLRequest` object's cache policy (if applicable) allows caching.
- The cache-related headers in the server’s response (if present) allow caching.
- The response size is small enough to reasonably fit within the cache. (For example, if you provide a disk cache, the response must be no larger than about 5% of the disk cache size.)

Make sure to comply with those rules!

The downside of `NSURLCache` is that its in-memory cache is not very useful because it stores instances of `NSCachedURLResponse` class. What we need a memory cache with decompressed images ready for display. We also might want to create different versions of original images by resizing them and adjusting them if other ways. Those images should go into memory cache too and that's where `NSCache` comes into play.

# Image Caching and `NSCache`

`NSCache` is a `Foundation` class that provides in-memory caching. `Nuke` uses instance of `NSCache` class to store decompressed (and processed) images.

Starting with iOS 7 `NSCache` will no longer remove cached objects automatically unless you explicitly set either its `totalCostLimit` or `countLimit`. The total cost limit is more flexible than the count limit. However, it also requires clients to provide a reasonable cost with which to associate the cached objects, or else `NSCache` won't be able to remove cached objects properly.

The obvious total cost limit is the number of bytes in memory that are available for caching. The total cost limit may be computed as a proportion of available memory:
```objective-c
NSProcessInfo *info = [NSProcessInfo processInfo];
CGFloat ratio = info.physicalMemory <= (1024 * 1024 * 512 /* 512 Mb */) ? 0.12 : 0.20;
NSUInteger totalCostLimit = (NSUInteger)MAX(1024 * 1024 * 50 /* 50 Mb */, info.physicalMemory * ratio);
```
Now lets compute a cost for `UIImage` object. Most of the space taken by `UIImage` is a bitmap which is a good indicator of how much memory is going to be used:
```objective-c
CGImageRef imageRef = image.CGImage;
NSUInteger bytesPerPixel = CGImageGetBitsPerPixel(imageRef) / 8;
NSUInteger cost = CGImageGetWidth(imageRef) * CGImageGetHeight(imageRef) * bytesPerPixel;
```

This configuration will provide arguably the best `NSCache` performance. Memory cache will hold a lot of images while still being under the certain limit. `Nuke` will also immediately dispose of all the memory cached images when you receive a memory warning.

The downside of a separate memory cache is that it doesn't have any revalidation mechanisms. It's fine for most use cases, because `NSCache` evicts objects rather frequently. If you need more control over memory cache revalidation `Nuke` has some tools for you (see `ImageMemoryCache` for more info).

# Image Caching and `NSURLSession`

`NSURLSession` is a huge improvement for the Foundation URL loading system. It's main advantages over 'NSURLConnection` considering image fetching/caching are:
* The ability to provide per session cache, cache policy, request options and other parameters rather than sharing them across the app.
* The application no longer have to provide its own way of limiting a number of concurrent connections. You can now simply set `HTTPMaximumConnectionsPerHost` property of the `NSURLSessionConfiguration`. The `HTTPMaximumConnectionsPerHost` property only limits the number of HTTP connections and not the number of concurrent session tasks (`NSURLSessionTask`). Given that, if there is a cached response in `NSURLCache` and the protocol cache policy states that it can be served to the application without revalidation it would be served immediately, no matter how many HTTP connections are opened at the moment.

# References
1. [RFC 7234. HTTP/1.1 Caching](https://tools.ietf.org/html/rfc7234)
2. [URL Loading System Programming Guide. Understanding cache control.](https://developer.apple.com/library/mac/documentation/Cocoa/Conceptual/URLLoadingSystem/Concepts/CachePolicies.html#//apple_ref/doc/uid/20001843-BAJEAIEE)
3. Beginners HTTP caching [guide #1](http://betterexplained.com/articles/how-to-optimize-your-site-with-http-caching/) and beginners HTTP caching [guide #2](https://developers.google.com/web/fundamentals/performance/optimizing-content-efficiency/http-caching?hl=en).