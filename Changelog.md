# v2.0
### 2.0.1
 * Fix crash/OOM in DiskBasedCache (this was copied from [original commit on aosp volley](https://android.googlesource.com/platform/frameworks/volley/+/5bd5325bd61414480091b262204f1a45d57c1884%5E%21/#F0)).

### 2.0.0
 * Added [Volleyer](https://github.com/naver/volley-extensions/tree/master/volleyer) project.
 * Separated requests, caches, views, and volleyer to each sub project.
 * Updated jackson-databind from 2.2.1 to 2.2.2
 * Changed license's owner from Naver business Corp. to Naver Corp.
 * Changed scope of UniversalDiscCache from public to package.
 * Forced to use PrefixFileNameGenerator wrapper internally for all of AUIL disc caches.

# v1.0

### 1.1.1
* Fixed a bug where a cache entry that is got from UniversalDiscCache does not contain values such as ttl, softTtl
* Moved project site from "github.com/nhnopensource/volley-extensions" to "github.com/naver/volley-extensions"

### 1.1.0
* Added zoom related classes _(ZoomableNetworkImageView, ZoomInfo, ZoomableComponent, Zoomable,Restorable, and ...)_.
* Added MultiLevelSingleTapZoomNetworkImageView, and TwoLevelDoubleTapZoomNetworkImageView.
* Added examples of zoom views.
* Added findbugs plugin into pom.xml.
* Added 'custom views' section and 'Zoomable NetworkImageViews' section into readme.md
* Added a comment that warns to use UniversalDiscCache directly.
* Changed the top layout from RelativeLayout to LinearLayout in activity_main.xml of sample-demos app

### 1.0.0
* Uploaded into Maven Central.
* Changed the head of groupId from com.nhncorp to com.navercorp.
* Added improved DiskBasedCache which is a version of which has been fixed [the performance issue](http://stackoverflow.com/questions/20916478/performance-issue-with-volleys-diskbasedcache).
* Added Amazon RSS feed sample and Github JSON API sample.
* Removed old samples.
* Made pom settings for multi maven project.
* Added a dependency of mcxiaoke's [Volley mirror project](https://github.com/mcxiaoke/android-volley/).
* Set the `optional` property of Volley dependency to be false.
* Updated CacheHeader.
* Added StreamUtils, and called it from UniversalBaseDiscCache and CacheHeader.
* Added instructions for gradle users into README.md.
* Added javadoc package and source.
* Added cobertura-maven-plugin instead of clover plugin.
* Removed deploy.sh.

# v0.8
### 0.8-snapshot
 * Updated the version of robolectric to 2.2, and removed @Ignore code in `JacksonRequestIntegrationTest`.

# v0.7
### 0.7.13
 * Fixed the bug where `SimpleXML` causes a NoClassDefFoundError exception because `XMLStreamException` doesn't exist in Android SDK.
 
### 0.7.12
 * Depend on Robolectric 2.1.1, and ignore tests of `JacksonRequestIntegrationTest` because some tests need Robolectric 2.2.
 * Added README.md documentation.
 * Added deploy.sh for deploying artifacts into some temporary directory as a maven repository.

### 0.7.11
 * Added AUIL caches, JacksonRequest, Jackson2Request and SimpleXmlRequest.
 * Added the sample application.
 * Added test cases for the library.
 * Initial release for internal use.