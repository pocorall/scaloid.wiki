Scaloid is a library that simplifies your Android code. It makes your code easy to understand and maintain by [[leveraging Scala language|Appendix#faqs-about-scala-on-android]].

For example, the code block shown below:

```scala
val button = new Button(context)
button.setText("Greet")
button.setOnClickListener(new OnClickListener() {
  def onClick(v: View) {
    Toast.makeText(context, "Hello!", Toast.LENGTH_SHORT).show()
  }
})
layout.addView(button)
```

is reduced to:

```scala
SButton("Greet", toast("Hello!"))
```  


### Benefits
 * **Write elegant Android software**<br/>
   Scaloid provides a concise and type-safe way of writing Android application.
 * **Simple to use**<br/>
   Check our [[quick start guide|Installation#wiki-start]]
 * **Compatible with your legacy code**<br/>
   You can use both Scaloid and plain-old Java Android API. You can gradually improve your legacy code.
 * **Maintained actively**<br/>
   Scaloid is a [dogfooding](http://en.wikipedia.org/wiki/Eating_your_own_dog_food) software. This is originally created to be used for [my own](https://play.google.com/store/apps/details?id=com.soundcorset.client.android) [Android apps](https://play.google.com/store/apps/details?id=com.tocplus.client.android).

### Demos

If you want to see how Scaloid can be used in action, check a [Scala port of apidemos app](https://github.com/pocorall/scaloid-apidemos).

##### Need help using Scala language on your Android project?

There is an out-of-the-box solution. Just [fork this project](https://github.com/rohansingh/android-scala-test) and start your Scala-Android app.

 * [[FAQs about Scala on Android|Appendix#wiki-faq]]

## Features

 * [UI Layout without XML](#ui-layout-without-xml)
   * [Layout context](#layout-context)
   * [Styles for programmers](#styles-for-programmers)
 * [Implicit conversions](#implicit-conversions)
 * [Shorter representation without context object](#context-as-an-implicit-parameter)
 * [Shorter listeners](#enriched-implicit-classes)
 * [Asynchronous processing](#asynchronous-task-processing)
 * [Smarter logging](#logging)
 * [Improved getters/setters](#scala-getters-and-setters)
 * [Concise dialog builder](#class-alertdialogbuilder)

...and many other things! Check the [official Scaloid blog](http://blog.scaloid.org) for news and announcements.


## Let's make it together!

This software is licensed under the [Apache 2 license](http://www.apache.org/licenses/LICENSE-2.0.html).
If you have any idea to improve Scaloid, feel free to open issues or post patches.
If you want look into inside of Scaloid, this document would be helpful:

 * [Inside Scaloid](https://github.com/pocorall/scaloid/wiki/Inside-Scaloid)

### List of projects using Scaloid

* [Soundcorset metronome & tuner](http://blog.scaloid.org/2013/01/scaloid-powered-soundcorset-metronome.html)
* [SSH Beam](https://github.com/fxthomas/sshbeam)
* [Titan](https://github.com/DonnieWest/Titan)

**Share your experience of using Scaloid** by blogging about it and let me know the URL of the post and the name of your Android application via pocorall@gmail.com. Then I will add a link to your post here.