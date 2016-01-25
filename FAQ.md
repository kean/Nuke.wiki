### Caching
* [Is there some additional configuration needed to make the cache persist across app launches?](#cache_q01)
* [My app is offline and cached images are not showing](#cache_q02)

***

## Caching

##### <a name="cache_q01"></a>Is there some additional configuration needed to make cache persist across app launches?

No, there is no additional configuration required to make cache persist across app launched. However, you should make sure that your server provides proper HTTP cache control headers with each of the responses.
Nuke uses [`NSURLCache`](https://developer.apple.com/library/mac/documentation/Cocoa/Reference/Foundation/Classes/NSURLCache_Class/) as a persistent cache. `NSURLCache` is controlled entirely on the system framework level by [`NSURLSession`](https://developer.apple.com/library/mac/documentation/Cocoa/Conceptual/URLLoadingSystem/Concepts/CachePolicies.html#//apple_ref/doc/uid/20001843-BAJEAIEE), Nuke doesn't redefine any of the system behaviors regarding disk caching. *For more info see [Image Caching Guide](https://github.com/kean/Nuke/wiki/Image-Caching-Guide).*

##### <a name="cache_q02"></a>My app is offline and cached images are not showing

This is most certainly a misconfigured (in terms of your requirements) HTTP cache control issue. It means that either cached images are expired or that cache control prevents caching entirely. In both cases you (or your backend developers) should adjust cache control headers. *Fore more info see [Image Caching Guide](https://github.com/kean/Nuke/wiki/Image-Caching-Guide) and HTTP caching guides referenced there.*

If you don't have the control over the server you have another easy way out. You can force `NSURLSession` to always use cached results, regardless of age or expiration date. To do that you should start all requests with `NSURLRequestCachePolicy.ReturnCacheDataElseLoad` or `NSURLRequestCachePolicy.ReturnCacheDataDontLoad` request policy when your app is offline:

```swift
let request = ImageRequest(URLRequest: NSURLRequest(URL: <#URL#, cachePolicy: .ReturnCacheDataElseLoad, timeoutInterval: 360))
<#view#>.setImageWithRequest(request)
```

As an alternative you can *always* use one of those request policies, but that would effectively disable cache expiration and revalidation. An easy way to set request policy for all the requests would be to set global `requestCachePolicy` on your `NSURLSessionConfiguration`. *Fore more info see [Nuke Configuration Guide](https://github.com/kean/Nuke/wiki/Nuke-Configuration-Guide).*