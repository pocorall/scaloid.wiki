- [[List of projects using Scaloid|Appendix#list-of-projects-using-scaloid]]
- [[Roadmap|Appendix#roadmap]]
- [[Why Scala rather than Xtend?|Appendix#why-scala-rather-than-xtend]]
- [[Why Scala rather than JRuby?|Appendix#why-scala-rather-than-jruby]]
- [[FAQs about Scala on Android|Appendix#faqs-about-scala-on-android]]

## List of projects using Scaloid

* [Soundcorset metronome & tuner](http://blog.scaloid.org/2013/01/scaloid-powered-soundcorset-metronome.html)
* [SSH Beam](https://github.com/fxthomas/sshbeam)
* [Titan](https://github.com/DonnieWest/Titan)
* [PonyNote](https://github.com/Moredread/PonyNote)
* [Mocka](https://github.com/fxthomas/mocka)
* [Scaloid player](https://github.com/arussel/scaloid-player)
* [Parse-scaloid](https://github.com/jhedev/parse-scaloid)
* [ScaloidChat](https://github.com/TokyoScalaDevelopers/ScaloidChat)
* [ScaloidCalculator](https://github.com/TokyoScalaDevelopers/ScaloidCalculator)
* [Android MusicPlayer](https://github.com/firefoxmmx2/Android_MusicPlayer)
* [Free tether](https://github.com/thypon/free-tether)
* [Douban android client](https://github.com/jinntrance/douban-android)

**Share your experience of using Scaloid** by blogging about it and let me know the URL of the post and the name of your Android application via pocorall@gmail.com. Then I will add a link to your post here.

## Roadmap

* **Cover full Android API versions** <br/>
  Currently, only API level 8 is supported. Scaloid may not be compiled with below that API level, and new features introduced above that level are not covered.
  Some of the features to be covered are:
  1. Fragment
  1. New system services
  1. Action bar

* **Build an example Android app** <br/>
  Finish a [Scala port of apidemos app](https://github.com/pocorall/scaloid-apidemos) and try another.
* **Build a dedicated website**
* **Write a complete API document**
* **Write the Beginner's guide**
* **Build an example of laying out multiple UI**
* **Write a converter that turns an XML layout into a Scaloid code** <br/>
  [A simple web application](http://layout.scaloid.org) is demonstrated. Providing this functionality as an Eclipse or Intellij plugin would also be great.
* **WYSIWYG layout builder**
* **Cover full listener shortcuts**
* **Cover OpenGL ES and renderscript**
* **Automatically unregister SensorEventListener onStop()**
* **Support Google services** <br/>
  Including Google Cloud Messaging (GCM)
* **Google glass?**
* **iOS??**

## FAQs about Scaloid

##### I can't use Scaloid because it does not provide a functionality X.
You can always use plain-old Android API with Java language within your Scaloid project.
If some feature of Scaloid is missing, buggy, or if you don't understand how to do it, don't worry, you have always a workaround.

##### Why Scala rather than Xtend?

Xtend natively supports 1) converting Java bean style getter/setters into the assignment style 2) automatically shorten the clutters when calling one-method callback interface by converting it into closure-like style. Because these are language features, Xtend users can enjoy these features without any wrapper library. We hope that Scala also adopt these benefits soon.

However, We think that Scala is a better alternative for Android platform, because Scala is mature than Xtend and has these advanced features:

* **Implicit conversion** <br/>
  Check [implicit conversions](Basics#implicit-conversions) section to see how Scaloid leverage it.

* **Implicit parameter** <br/>
  Hiding some common values (e.g. [context object](Basics#context-as-an-implicit-parameter), [tag for logging](Basics#logging), and [layout context](UI-Layout-without-XML#layout-context)) from the parameter list is possible by the Scala's implicit parameters.

* **Advanced type system** <br/>
  Scaloid [layout parameter](UI-Layout-without-XML#layout-context) is simple, intuitive, and type-safe.

* **Traits** <br/>
  Many useful features such as [automatic unregistering receivers](Basics#trait-unregisterreceiver) are implemented as traits which permits multiple inheritance.

##### Why Scala rather than JRuby?

* **Type-safety**

* **Runtime performance** (and your precious battery)<br/>
  See a [benchmark](http://shootout.alioth.debian.org/)


## FAQs about Scala on Android

Because programming in Scala on Android is not a widely known practice yet, many people asks me basic questions about it. Here are some frequently asked questions:

##### How big is the compiled apk?
For Scala + Android projects, using [proguard](http://proguard.sourceforge.net/) is mandatory. After the library is reduced by proguard, overhead caused by the Scala standard library is about several hundred kilobytes, although it depends on how much you used the library in your code.

##### How much slow the application?
According to a [benchmark](http://shootout.alioth.debian.org/), runtime performance of Scala is a little worse than that of Java. However, because most of the code using Scaloid is writing UI and core logic, these performance difference is nearly not noticeable. Still, the display will consume most of the battery life, not Scala.

##### How much slow the compilation?
Clean rebuild of compile-proguard-package-deploy takes some time (30~70 secs approx). However, if you set up incremental build, the build time becomes a matter of few seconds. Please refer to [tips for faster development iteration](https://github.com/pocorall/hello-scaloid-sbt#tips-for-faster-development-iteration).

##### Is it hard to setup a Scala + Android project?
It's not hard. There is a [maven project template](https://github.com/pocorall/hello-scaloid-maven) and a [sbt project template](https://github.com/pocorall/hello-scaloid-sbt).