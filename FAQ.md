### Caching
* [Is there some additional configuration needed to make the cache persist across app launches?](#cache_q01)
* [My app is offline and cached images are not showing](#cache_q02)

***

## Caching

##### <a name="cache_q01"></a>Is there some additional configuration needed to make cache persist across app launches?

Nuke uses [`NSURLCache`](https://developer.apple.com/library/mac/documentation/Cocoa/Reference/Foundation/Classes/NSURLCache_Class/) as a persistent cache. `NSURLCache` is controlled entirely on the system framework level by [`NSURLSession`](https://developer.apple.com/library/mac/documentation/Cocoa/Conceptual/URLLoadingSystem/Concepts/CachePolicies.html#//apple_ref/doc/uid/20001843-BAJEAIEE), Nuke doesn't redefine any of the system behaviors regarding disk caching. There is no additional configuration required to make cache persist across app launched. However, you should make sure that HTTP caching is implemented properly by your server. For more info see [Image Caching Guide](https://github.com/kean/Nuke/wiki/Image-Caching-Guide).

If you don't have control over the sever with misconfigured HTTP caching you can force `NSURLSession` to always use cached results, regardless of age or expiration date. To do that you need to use `NSURLRequest.ReturnCacheDataElseLoad` request policy.

##### <a name="cache_q02"></a>My app is offline and cached images are not showing