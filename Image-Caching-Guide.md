# Overview

Caching is a crucial way to improve performance in mobile environment. Many third-party libraries try to reinvent it. [Nuke](https://github.com/kean/Nuke) does not, it relies on [HTTP caching](https://tools.ietf.org/html/rfc7234) and [NSURLCache](https://developer.apple.com/library/mac/documentation/Cocoa/Reference/Foundation/Classes/NSURLCache_Class/). 

Why HTTP caching? It's an industry standard that fits the needs of most users. HTTP provides all kinds of tools for caching: `Cache-Control`, `Last-Modified`, `ETag`, etc. And chances are that your server already supports it.

In addition to on-disk cache Nuke has a separate in-memory cache for fast access to decompressed images that are ready for display.

# HTTP Caching

In order to enable HTTP caching your server should attach proper cache headers to each response specifying the desired cache behaviour.

HTTP cache is quite flexible. It allows server to:

- Set restrictions on what responses are cacheable
- Set an expiration age for responses either using `max-age` (part of composite [`Cache-Control`](http://condor.depaul.edu/dmumaugh/readings/handouts/SE435/HTTP/node24.html) header) or `Expires`
- Provide validators (`ETag`, `Last-Modified`) that are used to check expired stale with the server
- Force revalidation on each request

Here's a simple example of what you should look for in HTTP response headers:
```
HTTP/1.1 200 OK
Cache-Control: public, max-age=3600
Last-Modified: Mon, 25 Jan 2015 17:45:57 GMT
ETag: "686897696a7c876b7e"
```

This means that the response is cacheable and it's not going to require validation for 1 hour. When the response becomes *stale*, your application needs to validate it by making a *conditional* request using the `If-Modified-Since` and/or `If-None-Match` headers. If the response is still *fresh* the server will return status code `304 Not Modified` to instruct the client to use cached data, or it would return `200 OK` with changed data otherwise.

*I can't possibly cover even a fraction of this topic here. For more info about HTTP caching see some [guides from the references](#references).*

# NSURLCache

> The NSURLCache class implements the caching of responses to URL load requests by mapping NSURLRequest objects to NSCachedURLResponse objects. It provides a composite in-memory and on-disk cache.

NSURLCache is part of Foundation's [URL Loading System](https://developer.apple.com/library/mac/documentation/Cocoa/Conceptual/URLLoadingSystem/URLLoadingSystem.html#//apple_ref/doc/uid/10000165i). Requests loaded through either `NSURLSession` or `NSURLConnection` (deprecated in iOS 9) go through `NSURLCache`.

URL Loading System already has everything we need for on-disk caching:

* It has a persistent storage managed by the system
* It's hip to cache control
* It handles revalidation transparently, you never have to deal with status code [304 (not modified)](http://www.codeproject.com/Articles/866319/HTTP-Not-Modified-An-Introduction)

According to the [Apple documentation](https://developer.apple.com/library/ios/documentation/Foundation/Reference/NSURLSessionDataDelegate_protocol/index.html#//apple_ref/occ/intfm/NSURLSessionDataDelegate/URLSession:dataTask:willCacheResponse:completionHandler:), as a rule, responses are cached only when all of the following are true:
> - The request is for an HTTP or HTTPS URL (or your own custom networking protocol that supports caching).
- The request was successful (with a status code in the 200–299 range).
- The provided response came from the server, rather than out of the cache.
- The session configuration’s cache policy allows caching.
- The provided `NSURLRequest` object's cache policy (if applicable) allows caching.
- The cache-related headers in the server’s response (if present) allow caching.
- The response size is small enough to reasonably fit within the cache. (For example, if you provide a disk cache, the response must be no larger than about 5% of the disk cache size.)

Make sure to comply with those rules!

# NSURLSession

`NSURLSession` is a huge improvement for the Foundation's URL Loading System. It has many advantages over `NSURLConnection`. It has an ability to provide per session cache, cache policy, request options and other parameters rather than sharing them across the app.

TODO: The application no longer have to provide its own way of limiting a number of concurrent connections. You can now simply set `HTTPMaximumConnectionsPerHost` property of the `NSURLSessionConfiguration`. The `HTTPMaximumConnectionsPerHost` property only limits the number of HTTP connections and not the number of concurrent session tasks (`NSURLSessionTask`). Given that, if there is a cached response in `NSURLCache` and the protocol cache policy states that it can be served to the application without revalidation it would be served immediately, no matter how many HTTP connections are opened at the moment.

# Controlling Caching

There are multiple ways to control caching within the application. Here's an incomplete list of what you can do:

- Set a custom `NSURLCache` per `NSURLSession`. You can change cache's memory and disk capacity. You can also store, read and remove cached responses directly from `NSURLCache`.
- Use a custom request cache policy ([`NSURLRequestCachePolicy`](https://developer.apple.com/library/ios/documentation/Cocoa/Reference/Foundation/Classes/NSURLRequest_Class/#//apple_ref/c/tdef/NSURLRequestCachePolicy)) either per `NSURLRequest` or `NSURLSession`. This might be useful in situations when you don't have control over the server, or when your app is offline and you want to [show expired images](https://github.com/kean/Nuke/wiki/FAQ#my-app-is-offline-and-cached-images-are-not-showing) without revalidation.
- Prevent caching of specific URLs or modify cached responses by implementing `URLSessionSession(_:dataTask:willCacheResponse:completionHandler:)` from `NSURLSessionDataDelegate`. Note that this method is called only if the `NSURLProtocol` handling the request decides to cache the response.

# Memory Cache

The downside of `NSURLCache` is that its in-memory cache is not very useful for us because it stores instances of `NSCachedURLResponse` class which contain unprocessed `NSData`. We don't want to pollute our precious RAM with that. What we need is a memory cache with decompressed images ready for display.

`NSCache` is a `Foundation` class that provides in-memory caching. This class is very straightforward to use, however it has some caveats. 

Starting with iOS 7 `NSCache` will no longer remove cached objects automatically unless you explicitly set either its `totalCostLimit` or `countLimit`. The total cost limit is more flexible than the count limit. However, it also requires clients to provide a reasonable cost with which to associate the cached objects, or else `NSCache` won't be able to remove cached objects properly.

The obvious total cost limit is the number of bytes in memory that are available for caching. The total cost limit may be computed as a proportion of available memory:
```swift
let physicalMemory = Double(NSProcessInfo.processInfo().physicalMemory)
let ratio = physicalMemory <= (1024 * 1024 * 512 /* 512 Mb */) ? 0.1 : 0.2
let limit = physicalMemory * ratio
return limit > Double(Int.max) ? Int.max : Int(limit)
```
Now lets compute a cost for `UIImage` object. Most of the space taken by `UIImage` is a bitmap which is a good indicator of how much memory is going to be used:
```swift
let imageRef = image.CGImage
let bits = CGImageGetWidth(imageRef) * CGImageGetHeight(imageRef) * CGImageGetBitsPerPixel(imageRef)
let cost = bits / 8 // Cost in bytes
```

This configuration will provide arguably the best `NSCache` performance. Memory cache will hold a lot of images while still being under the certain limit. `Nuke` will also immediately dispose of all the memory cached images when you receive a memory warning.

The downside of a separate memory cache is that it doesn't have any revalidation mechanisms. It's fine for most use cases, because `NSCache` evicts objects rather frequently. If you need more control over memory cache revalidation `Nuke` has some tools for you (see `ImageMemoryCache` for more info).

# <a name="references"></a>References

1. [Increasing Application Performance with HTTP Cache Headers](https://devcenter.heroku.com/articles/increasing-application-performance-with-http-cache-headers)
2. [RFC 7234. HTTP/1.1 Caching](https://tools.ietf.org/html/rfc7234)
3. [URL Loading System Programming Guide. Understanding cache control.](https://developer.apple.com/library/mac/documentation/Cocoa/Conceptual/URLLoadingSystem/Concepts/CachePolicies.html#//apple_ref/doc/uid/20001843-BAJEAIEE)
4. [A Guide to HTTP Cache Control](https://www.keycdn.com/blog/a-guide-to-http-cache-headers/)
5. [Better Explained: How To Optimize Your Site With HTTP Caching](http://betterexplained.com/articles/how-to-optimize-your-site-with-http-caching/)
6. [Google Developers: HTTP caching](https://developers.google.com/web/fundamentals/performance/optimizing-content-efficiency/http-caching?hl=en)
7. [Cache-Control HTTP Headers](http://condor.depaul.edu/dmumaugh/readings/handouts/SE435/HTTP/node24.html)
8. [Wikipedia: Web Cache](https://en.wikipedia.org/wiki/Web_cache)