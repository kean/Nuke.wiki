# What is Preheating

**Preheating** is one of the most effective ways to improve user experience in applications that display collections of images. Preheating is a way to anticipate user actions and load images that might soon appear on the display. Loaded images are stored in persistent and/or memory caches. 

Efficient image preheating implementation should:
 1. Determine which images to preheat and when to stop preheating them
 2. Guarantee that preheat requests do not interfere with normal (non-preheating) requests
 3. Use a single load tasks for multiple equivalent requests 
 4. Implement caching properly
 5. Carefully manage system resources

Fortunately, `Nuke` provides everything to do just that.

# Preheating and Collection Views

The most common way to display collections of images in iOS is a `UICollectionView` with a `UICollectionViewFlowLayout`. The first step is to determine which images in a collection view to preheat and when to stop preheating them. That's where `ImageCollectionViewPreheatingController` comes into play.

Collection view has a viewport (portion of the content that is visible on the screen) and two scroll directions (vertical and horizontal). In order to determine which images to preheat the `ImageCollectionViewPreheatingController` calculates a preheat window (`CGRect`) which is marginally larger than the viewport. It then asks collection view layout for the index paths of items in the preheat window.

<img src="https://cloud.githubusercontent.com/assets/1567433/6522209/53bb0e4e-c386-11e4-98f0-e00f1fe847cc.png" width="200">

Preheat window gets updated when the user scrolls the content. Its only necessary to update preheat window if the change in content offset is significant. Whenever preheat window changes the preheat controller tells its delegate about the change and provides two arrays of index paths (for items that were added and removed from preheat window). The delegate is supposed to start preheating images for items at added index paths and stop preheating images for removed items.

# Preheating in Nuke

`Nuke` provides a set of self-explanatory methods for image preheating:
```swift
func startPreheatingImages(requests: [ImageRequest])
func stopPreheatingImages(requests: [ImageRequest])
public func stopPreheatingImages()
```

When you call `startPreheatingImages` for requests method, Nuke starts to load image data and cache decoded & processed images for the given requests. At any time afterward, you can create image tasks with equivalent requests. Nuke caches images with the exact target size, content mode, and filters provided in image requests. If you later request an image with, for instance, a different target size Nuke might have to generate a new image, but would still be able to use cached image data.

`Nuke` does its best to guarantee that preheating tasks never interfere with normal (non-preheating) tasks. Preheating tasks don't start executing until there are no outstanding non-preheating tasks. There is also a limit of concurrent preheating tasks.

Cache implementation is also crucial for preheating. `Nuke` does its best to implement image caching properly. For more info about caching see [Image Caching Guide](https://github.com/kean/Nuke/wiki/Image-Caching-Guide).

# Preheating Example

Here is an example of how you might implement preheating in you application using `Nuke` and `ImageCollectionViewPreheatingController`.

```swift
class PreheatingDemoViewController: UICollectionViewController, ImageCollectionViewPreheatingControllerDelegate {
    var preheatController: ImageCollectionViewPreheatingController?

    override func viewDidAppear(animated: Bool) {
        super.viewDidAppear(animated)
        
        self.preheatController = ImageCollectionViewPreheatingController(collectionView: self.collectionView!)
        self.preheatController?.delegate = self
        self.preheatController?.updatePreheatRect()
    }
    
    override func viewDidDisappear(animated: Bool) {
        super.viewDidDisappear(animated)
        
        // Resets preheat rect and stop preheating images via delegate call.
        self.preheatController?.resetPreheatRect()
        self.preheatController = nil
    }

    // MARK: ImageCollectionViewPreheatingControllerDelegate
    
    func collectionViewPreheatingController(controller: ImageCollectionViewPreheatingController, didUpdateWithAddedIndexPaths addedIndexPaths: [NSIndexPath], removedIndexPaths: [NSIndexPath]) {
        func requestForIndexPaths(indexPaths: [NSIndexPath]) -> [ImageRequest] {
            return indexPaths.map { return self.imageRequestWithURL(self.photos[$0.row]) }
        }
        Nuke.startPreheatingImages(requestForIndexPaths(addedIndexPaths))
        Nuke.stopPreheatingImages(requestForIndexPaths(removedIndexPaths))
    }

    func imageRequestWithURL(URL: NSURL) -> ImageRequest {
        func imageTargetSize() -> CGSize {
            let size = (self.collectionViewLayout as! UICollectionViewFlowLayout).itemSize
            let scale = UIScreen.mainScreen().scale
            return CGSize(width: size.width * scale, height: size.height * scale);
        }
        return ImageRequest(URL: URL, targetSize: imageTargetSize(), contentMode: .AspectFill)
    }
}
```

# Credits

The idea was inspired by Apple's Photos framework [sample](https://developer.apple.com/library/ios/samplecode/UsingPhotosFramework/Introduction/Intro.html).