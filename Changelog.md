# v1.0
### v1.0.0
* Uploaded into Maven Central
* Changed the head of groupId from com.nhncorp to com.navercorp
* Added improved DiskBasedCache which is a version of which has been fixed [the performance issue](http://stackoverflow.com/questions/20916478/performance-issue-with-volleys-diskbasedcache).
* Added Amazon RSS feed sample and Github JSON API sample
* Removed old samples
* Made pom settings for multi maven project
* Added a dependency of mcxiaoke's [Volley mirror project](https://github.com/mcxiaoke/android-volley/)
* Set the `optional` property of Volley dependency to be false
* Updated CacheHeader
* Added StreamUtils, and called it from UniversalBaseDiscCache and CacheHeader
* Added instructions for gradle users into README.md
* Added javadoc package and source
* Added cobertura-maven-plugin instead of clover plugin

# v0.8
### v0.8-snapshot
 * Updated the version of robolectric to 2.2

# v0.7
### v0.7.13
 * Fixed the bug where `SimpleXML` causes a NoClassDefFoundError exception because `XMLStreamException` doesn't exist in Android SDK
 * 
### v0.7.12
 * Depended on Robolectric 2.1.1 and Ignore tests of `JacksonRequestIntegrationTest` because some tests need Robolectric 2.2